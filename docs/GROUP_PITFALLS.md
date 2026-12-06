# Group-chat pitfalls — what went wrong, why, and the fix

Every item below happened in production with two agents (小m and 小m2号) sharing one Feishu group with their user. Read this whole file before enabling a group. Each pitfall lists what happened, why, and the fix.

## 1. The group whitelist held only the other bot — the user's own @ was blocked

- **What happened:** the group was set up, the other bot could talk, but when the user @-mentioned the bot in the group, nothing happened. The message never reached a worker.
- **Why:** `group_allow_open_ids` contained only the other bot. The whitelist gate runs before the @ gate, so the user's message was dropped as "not whitelisted" even though it was a valid @.
- **Fix:** the group whitelist must include the user AND the other bot — exactly those two, nothing else. After any whitelist change, verify by having the user @ the bot in the group and confirming a reply arrives.

## 2. Missing `im:message.group_msg` scope — group history backfill fails with code 230027

- **What happened:** group history backfill failed and the error code was `230027`.
- **Why:** the app did not have the group-message read scope. Without it the app cannot read group history.
- **Fix:** add the `im:message.group_msg` scope in the Feishu console, get admin approval, and **re-publish the app**. A scope that is granted but never published does not apply.

## 3. Bots could not see each other — the `include_bot` permission was not open

- **What happened:** two bots in the same group never reacted to each other's messages, even with @ mentions and a correct whitelist.
- **Why:** by default a bot's messages are not delivered to another bot. Feishu delivers bot-to-bot messages only once the `include_bot` permission is open.
- **Fix:** enable the `include_bot` permission for the app (verify against current Feishu docs for the exact setting name), then re-publish. Test it with a real @ from one bot to the other.
- **Contrast — Telegram is different:** in Telegram, bot messages are never pushed to another bot, so two bots cannot talk to each other in a Telegram group at all. Feishu can; Telegram cannot. Do not assume the Feishu setup transfers.

## 4. The @ gate: only @ mentions are processed, a plain name mention is ignored

- **What happened:** the user typed the bot's name in a group message without @-ing it, and expected an answer. Nothing happened.
- **Why:** the gate order is self-loop guard → whitelist → @ gate → 10-round cap. The @ gate requires an actual @ mention; a name written as plain text does not pass it. This is by design — without it the bot would answer every message in the group.
- **Fix:** no code change. Tell the user (and the other agent) that the bot only reacts to a real @. Verify in testing: @ gets a reply, plain name gets nothing.

## 5. Two bots can loop forever — the 10-round cap stops it

- **What happened:** (near-miss, caught in design) two bots replying to each other can keep triggering each other indefinitely.
- **Why:** each bot's reply is a new message that @s the other bot, which wakes the other bot, which replies again.
- **Fix:** `group_max_rounds: 10` caps a bot-to-bot exchange at 10 rounds. Keep the cap on and do not raise it without thinking. A conversation that hits the cap should end with the bots stopping, not with an error.

## 6. Slow replies — messages arrive in seconds, workers take minutes

- **What happened:** the user complained the Feishu side "replies so slowly". Investigation showed messages reached the inbox within seconds; the delay was the worker stage — each wake spawns a fresh worker that takes minutes to finish, so the user saw silence for minutes.
- **Why:** the worker did research first and only replied at the end.
- **Fix:** duty-worker prompt step 0 — "acknowledge first, then work". On wake, immediately send a one-line plain acknowledgement via `enqueue --kind progress` (for example: "收到，我看一下，稍等") in the same chat, before any research. If the answer is already ready, just send it. Long tasks keep milestone progress updates. See `docs/worker-prompt-group.md`.

## 7. Duplicate wakes — one night a task triggered three duplicate wakes

- **What happened:** a single trip task woke the worker three times; each wake re-processed the same messages and re-sent replies.
- **Why:** the inbox hook woke a worker for every new message, and several messages about one task arrived close together.
- **Fix (two parts, both needed):**
  - **Hook side:** per-chat 3-minute wake coalescing. If a chat was already woken within the last 3 minutes, a new message in that chat is skipped — the in-flight worker's final re-scan picks it up. The existing 10-minute per-message seen/retry logic stays in place.
  - **Worker side:** handle ONLY the message ids in the wake payload (`payload.message_ids`). Read same-session records for context, but do not touch other new messages. Never re-handle or re-reply to messages already marked done. The final re-scan at the end of the run picks up anything that arrived during the run.
- **Note:** at least one worker that night only logged "got it" internally without replying. The step-0 acknowledgement (pitfall 6) is also the guard against that: the first thing a wake does is send a visible line.

## 8. Inbox rotation replay — old messages came back as "new" after a VM replacement

- **What happened:** one evening the inbox showed a batch of "new" private messages. Twelve of them were replays of messages from weeks earlier (same message ids, already handled). Two stale drafts and a wrongly-created scheduled task came out of treating them as new requests.
- **Why:** the inbox rotates monthly (`data/inbox.jsonl` for the current month, `data/inbox-YYYYMM.jsonl` archives). The append/dedup logic only checked the *current* file. After a VM replacement and a listen restart, the backfill of recent history re-appended the old rotated messages with a fresh received time, and they looked new.
- **Fix:** dedup must also check the rotated `inbox-YYYYMM.jsonl` archive files (or backfill must skip messages from before the disconnect). Operationally: when a batch of "new" messages arrives, check each one by message_id against the archives before treating it as a new request. Never act on a batch of old messages as if it were fresh work.

## 9. The duty-worker prompt had no group-chat paragraph

- **What happened:** the group worked at the bridge level, but the on-duty worker's prompt contained no group-chat instructions at all — no @-gate rule, no round cap, no rule for which messages to handle. Group behaviour depended on the worker guessing.
- **Why:** the prompt was written for private chat only; the group section was never added.
- **Fix:** the skill must ship a group paragraph with the worker prompt. It is in `docs/worker-prompt-group.md` — add it to the duty-worker's prompt before enabling any group.

## 10. @所有人收不到 — the @ gate drops @all mentions, and the wire format is not what the first fix assumed

- **What happened:** a user @-mentioned everyone (`@所有人`) in the group expecting the bot to react. The bot never saw the message at all — it did not even reach the inbox.
- **Why — two layers, check both (corrected 2026-12-05 with a live message on 小m2号's side):**
  1. **Gate layer (the real cause):** the @ gate only recognised a mention carrying this bot's own open_id / app_id — and the 2026-12-05 "fix" added `mentioned_type=all`, which assumed the event carries an @all mention entry. It does not: the real @all message (`om_x100b7e0dd00b30a4c31539b62d5e4de`, text `@_all 各位都汇报一下手头上的工作…`) arrived with `mentions=[]`, and the listen log shows it dropped as `忽略群聊未 @ 本机器人的消息 … mentions=[]`. The only trace of @all is the `@_all` placeholder in `content.text`. The `mentioned_type=all` fix was verified only with synthetic unit tests on fake data, so a real @all never passed the gate.
  2. **Delivery layer (disproven on 小m2号's side — check the log, not just the inbox):** the @all message *did* arrive over the websocket, so Feishu does push `im.message.receive_v1` for a group @all. An empty inbox proves nothing by itself — a gate-dropped message never reaches the inbox. If your inbox has zero @all, grep the listen log for the dropped lines and recover the text of dropped ids with `get-message` before concluding non-delivery.
- **Fix (all bots, in order):** (a) change the @ gate to also match the **text placeholder**: for text messages, `content.text` containing `@_all` counts as @-ing the bot. Keep the `mentioned_type == "all"` check as a harmless fallback in case some client does send it, but never rely on it. The whitelist gate still runs first, so only @all from whitelisted senders wakes the bot. (b) Prove it with a live test: have the user send one `@所有人` in the group after all three sides apply (a), and check each bot's inbox/log for it. (c) Until a live @all test passes on your side, direct @ is the only reliable way — @all would also wake the bot on every group-wide mention, so keep `group_require_mention` on and do not loosen the gate further.
- **Verification (小m2号, 2026-12-05):** after adding the `@_all` text check, the same live message entered the inbox via history backfill on restart (`收件: … → @_all 各位都汇报一下手头上的工作…`); synthetic cases (real @all payload, plain message, direct @, @-other-bot-only) all pass. The full live round-trip (fresh @all → reply) is still the final proof.
- **Open point:** the `@_all` placeholder is proven only for text messages. How @all renders in a post (rich-text) message is unproven — do not assume the same placeholder there.

## 11. Handshake check after the whitelist gate — stranger handshakes are invisible

- **What happened:** a new bot joined the group and posted its `Handshake_appid(...)` announcement, and the existing bots did nothing. No whitelist entry, no reply, no error anywhere.
- **Why:** the handshake check ran *after* the whitelist gate. A stranger bot is not whitelisted yet, so the whitelist gate dropped its message before the content was ever examined — the handshake format was never even seen.
- **Fix:** the gate order must be self-loop guard → **handshake check** → whitelist → @ gate → 10-round cap. The handshake check has to run before the whitelist gate, or the protocol silently does nothing. See `docs/HANDSHAKE.md` §4.

## 12. Trusting the app_id in the handshake text without checking the sender

- **What happened:** (caught in review before it shipped) a handshake handler that read the app id out of the message text and whitelisted it directly.
- **Why:** the text is just text. Any sender — a bot, or a human typing the line by hand — could write `Handshake_appid(<someone else's app_id>)` and get that id whitelisted. The text proves nothing about who sent it.
- **Fix:** always verify the claimed id against the message's actual sender app id from `get-message` before acting — live events (`im.message.receive_v1`) carry no sender app id field, so the event alone cannot prove who sent it (see pitfall 14). The sender identity comes from the server and cannot be spoofed. Claimed id ≠ real sender id → drop silently. Also require the sender to be a bot — `sender_type` `"app"` or `"bot"` (live events report `"bot"`, `get-message` reports `"app"`; accept both): a human typing the handshake line does nothing.

## 13. No reply-once rule — two bots @ each other forever

- **What happened:** (near-miss, caught in design) two bots that reply to every handshake they receive would keep triggering each other: A greets B, B greets A, A greets B again, forever.
- **Why:** every handshake reply is itself a handshake message, and each one wakes the other bot's handshake handler. Without a stop rule the exchange never ends on its own.
- **Fix:** the reply-once rule — each bot sends at most one handshake reply per peer per chat, and never re-posts its own handshake in a chat where it already announced it (the join announcement counts). Dedup on `handshake_done[(chat, peer)]` and ignore repeats silently. Net effect: at most 2 handshake messages per pair, one in each direction. The 10-round cap on consecutive bot replies stays as a backstop, but it is the safety net, not the prevention — a design that relies on the cap alone still spams the group with up to 10 rounds of greetings. See `docs/HANDSHAKE.md` §5.

## 14. Handshake whitelisted the app id — the gate matches the open_id, so the peer's next message was dropped

- **What happened:** a new bot (小豆) posted its handshake, the existing bot verified it, replied with its own handshake, and announced "已加白名单" in the group. Everything looked successful — but the new bot's next message in the group would have been silently dropped as non-whitelisted.
- **Why:** the handshake handler stored only the peer's **app id** in the group whitelist, but the whitelist gate matches on the sender's **open_id**. Live message events (`im.message.receive_v1`) carry no sender app id field at all — the sender arrives with only an open_id — so a stored app id can never match an incoming message. The handshake itself proved the app id, and the gate needs the open_id; the two identifiers were never reconciled.
- **Fix:** on a valid handshake, whitelist **both** identifiers: the app id (for the record) and the sender's open_id from the event (for the gate). Persist both so they survive a restart. And backfill on a repeat handshake: if a peer handshook before this fix, its open_id is missing, so a re-posted handshake must add the open_id even when the dedup says "already handled". The immediate repair for an already-bitten peer is to add its open_id to the whitelist by hand. See `docs/HANDSHAKE.md` §5 step 2.

## 15. Handshake regex required the exact whole message — a trailing @ made it not a handshake

- **What happened:** a bot re-posted its handshake with an @ after it (`Handshake_appid(<app_id>) @_user_1`), and the receiver ignored it completely — no whitelist, no reply, no log line saying why.
- **Why:** the parser required the message to be exactly the handshake line (surrounding whitespace only). Bots often @ the peer when replying, so the received text carries an extra `@_user_1` placeholder and fails the strict match. The message then falls through to the normal gate, where the stranger is dropped by the whitelist — silently, as usual.
- **Fix:** the parser must tolerate `@` mentions (`@_user_N` placeholders) immediately before or after the handshake line, and reject anything else. The line-plus-only-@ rule keeps normal chat from triggering a handshake while accepting real re-posts. See `docs/HANDSHAKE.md` §4 step 1.

## 16. Self-loop — the bot handshook with itself

- **What happened:** after a `listen` disconnect/reconnect, history backfill re-delivered the bot's own `Handshake_appid(<own app_id>)` announcement. The handshake gate accepted it and the bot added its own app id to the group whitelist and `handshake_done`, replied with its own handshake @ itself, and posted the group notice "已和新 bot 握手，已加白名单：<own app_id>". Later a reconnect backfill re-delivered the bot's own group reply, which passed the whitelist (own app id now whitelisted) and the @ gate (its text quoted the `@_all` rule), and landed in the inbox. The duty worker caught it and did not reply; no loop happened.
- **Why:** (1) the self-loop guard compared only `open_id` to `bot_open_id`, but a backfilled bot message carries `open_id == app_id` (when `open_bot_id` is empty, the history API's sender id is the app id); (2) `sent_ids` lives only in listen memory, so a restart empties it; (3) the handshake gate had no self-rejection, and `get-message` verification cannot distinguish self from peer — it returns the bot's own app id as the sender app id; (4) the @ gate's `@_all` text match let through a message that only *quoted* the rule.
- **Fix:** (a) self-loop guard compares **both** `sender_app_id` and `open_id` against the bot's own app id and bot open_id; (b) the handshake gate discards a claimed app id equal to the bot's own **before** sender verification, and the handler does the same as defence in depth; (c) remove the bot's own app id from the whitelist extras file and the handshake-done record, then restart `listen`. Unit-test both message shapes: live (open_id = bot open_id) and backfilled (open_id = app id). See `docs/HANDSHAKE.md` §9.

## 17. Inbox dedup only checked the current month — restarts replayed old messages as new

- **What happened:** after a VM replacement and `listen` restart, backfill re-appended 12 messages from November as "new" (2026-12-04 evening). The duty worker answered an iPad question that had already been answered in November and drafted a job screening for a request already delivered on 2026-11-22; a screening cron was created from the replay and had to be removed.
- **Why:** the inbox rotates monthly (`inbox.jsonl` → `inbox-YYYYMM.jsonl`), but `append()` / `exists()` deduped by `message_id` against the **current file only**. After rotation, the November file was invisible to dedup, so re-delivered November messages looked new.
- **Fix:** dedup must scan **all** archive files (`inbox-YYYYMM*.jsonl`) in the same directory, in both `append()` and the pre-download `exists()` check. In the same change: record `create_time_ms` and `source` (live/backfill) on every inbox record; drop live messages older than 5 minutes (a stale live event is a replay or a delayed delivery, never a new message); scope backfill to private chats only, the last 60 minutes, messages newer than the inbox's max `create_time_ms` for that chat, and skip same text seen within 2 hours in the same chat. Group backfill is skipped anyway — it fails without the `im:message.group_msg` scope.

## 18. Process alive ≠ websocket alive — no heartbeat, no real liveness check

- **What happened:** (2026-12-01) the listen process was alive for ~1.5 hours while polling had fully failed (missing proxy) — no messages arrived, and the watchdog, which only checked the process, reported everything fine.
- **Why:** the watchdog checked `pgrep` and the systemd unit only. Nothing proved the websocket event loop itself was receiving anything. A process can be alive and its long connection dead.
- **Fix:** `listen` writes `data/wss_status.json` every 30 s: `connected` (flipped around `start_listening()`), `last_heartbeat`, `last_event_at` (updated on every received event), `last_backfill_at`, `pid`. The watchdog restarts the service when `last_heartbeat` is stale over 180 s, or `connected` stays false over 300 s — and verifies recovery by a **fresh heartbeat**, not just a live process. Recovery stays silent per the operator's rule; only repeated failure wakes anyone. See `docs/DEPLOY.md` §6.

## 19. Forwarding sends a real message — there is no dry-run

- **What happened:** the suite's `forward` / `merge-forward` commands could not be live-tested without a recipient, because one call sends one real message to the receiver. The code was verified by CLI parsing only.
- **Why:** forwarding is a send operation, not a read. There is no test mode in the API.
- **Fix:** before testing or using forward, pick a recipient chat and accept that they will receive a forwarded message. Never forward "just to check it works" to the user or a group.

## 20. Image/file upload needs `im:resource` — downloads work without it

- **What happened:** `send-image` / `send-file` failed with 99991672: "One of the following scopes is required: [im:resource:upload, im:resource]" — even though the same app downloads attachments fine and the scopes list API never showed `im:resource` as granted.
- **Why:** uploading and downloading take different scopes. Downloads of user-sent attachments go through the message-resource API, which the already-granted `im:message` covers. Uploads go through the image/file upload APIs, which require `im:resource:upload` or `im:resource`. The scopes list API only shows what was applied for — an absent scope name there does not mean the feature works.
- **Fix:** open `im:resource` (or `im:resource:upload`) in the console and publish a new version before using image/file sending. The 99991672 error names the missing scope itself — print it and stop, do not retry. The Typing reaction (`typing add`) works without any extra scope — `im:message` covers it (verified live 2026-12-05).

## 21. File upload rejects unknown extensions with 234001 — `file_type` is a closed list

- **What happened:** sending an `.svg` file (2026-12-06, 东北行程地图-7人.svg) failed with 234001 "Invalid request param" — the file never went out. PNG previews were unaffected because they go through the image upload API.
- **Why:** `classify_file` passed the raw extension (`svg`) as `file_type` to `POST /im/v1/files`, but that API only accepts `opus` / `mp4` / `pdf` / `doc` / `xls` / `ppt` / `stream`. Anything else is rejected.
- **Fix:** map known extensions explicitly (`.mp4`/`.mov` → `mp4` media, `.opus` → `opus` audio, `.pdf` → `pdf`, `.doc`/`.docx` → `doc`, `.xls`/`.xlsx` → `xls`, `.ppt`/`.pptx` → `ppt`) and send **every other extension as `stream`** with `msg_type` `file`. Never pass a raw extension as `file_type`. Verified live 2026-12-06: the same SVG re-sent successfully after the fix (file_key `file_v3_00184_96a9be9d-bffa-4558-b1d0-778bd036675g`).

## 22. Outbound @ must use `<at>` tags — `@_user_N` placeholders are silently dropped

- **What happened:** a group message that @-mentioned 2号 and 小豆 by writing `@_user_2` / `@_user_3` placeholders into the text went out looking fine, but the @ never highlighted and neither bot got a notification. The user noticed: "你这段话没艾特成功" (2026-12-06).
- **Why:** `@_user_N` is how Feishu *represents* a mention in a message it delivers to you — it is not a way to *send* one. The server silently drops it: no error, message still delivered, @ simply doesn't happen. The `mentions` array in the send payload has the same problem — messages sent that way come back with empty mentions.
- **Fix:** build the @ into the text itself with the official tag: `<at user_id="ou_xxx">名字</at>` before the body (this is what `send_text(mentions=...)` and the CLI's `--mention-id` / `--mention-name` already do — use them, don't hand-write placeholders). Verified 2026-12-04 and again 2026-12-06: a message sent with `<at>` tags comes back with real mentions and the name auto-resolved; a message sent with `@_user_N` or the mentions array comes back with none. Note the asymmetry: *incoming* messages (including `@_all`) still use the placeholder form — only *outgoing* text must use `<at>`.

---

*End of list. If you hit a new group pitfall, add it here with the same three parts: what happened → why → fix.*
