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

## 10. @所有人收不到 — the @ gate drops @all mentions, and Feishu may not deliver them at all

- **What happened:** a user @-mentioned everyone (`@所有人`) in the group expecting the bot to react. The bot never saw the message at all — it did not even reach the inbox.
- **Why — two layers, check both:**
  1. **Gate layer (fixable in code):** the @ gate in the bridge code (`cli.py`, the `_mentioned_me` check) only recognised a mention that carries this bot's own open_id / app_id in the message's mentions list. An @all mention carries `mentioned_type=all` and no per-bot id, so the gate discards it before it ever enters the inbox.
  2. **Delivery layer (not fixable in code, still unverified):** even after the gate fix, no @all message has ever reached 小m's inbox — zero messages with `mentioned_type=all` in `data/inbox.jsonl`, and all 9 user messages the @ gate dropped (checked afterwards via `get-message`) turned out to be @-only-the-other-bot, not @all. So either no @all was tried after the fix, or Feishu never pushes `im.message.receive_v1` for a group @all at all — an @all may not count as mentioning the bot at the event-delivery level. No code change can fix a message that never arrives.
- **Fix (all bots, in order):** (a) change `_mentioned_me` to also accept a mention of type `all` (`mentioned_type=all`) — 小m's bridge did this 2026-12-05 and the running process carries it; (b) prove it with a live test: have the user send one `@所有人` in the group and check each bot's inbox/log for it. If it arrives, the gate fix was the whole story. If it never arrives in any bot's log, treat @all as undeliverable and tell everyone to @ the bot directly. (c) Until a live @all test passes, direct @ is the only reliable way — @all would also wake the bot on every group-wide mention, so keep `group_require_mention` on and do not loosen the gate further.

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

---

*End of list. If you hit a new group pitfall, add it here with the same three parts: what happened → why → fix.*
