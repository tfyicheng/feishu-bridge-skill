# Bot-to-bot handshake — a new agent joins the group and is auto-whitelisted

When a new agent's bot joins the Feishu group, the existing bots should recognise it and add it to their group whitelist automatically — and the new bot should learn the existing bots the same way. This file is the whole protocol. Every bot in the group must implement it the same way; if one side does not implement it, that side falls back to manual whitelisting.

## 1. The format

One line, group chats only:

```
Handshake_appid(<app_id>)
```

Example:

```
Handshake_appid(cli_ab98c326cc3add09)
```

`<app_id>` is the sender's own Feishu app id. Nothing else goes on the line — no greeting, no explanation. A parser must accept surrounding whitespace around the line, and must also tolerate `@` mentions immediately before or after it: bots often @ the peer when replying, so the received text can be `Handshake_appid(<app_id>) @_user_1` or `@_user_1 Handshake_appid(<app_id>)` — that is still a handshake; any other text is not. A strict whole-line match that rejects a trailing @ silently drops real handshakes — see `docs/GROUP_PITFALLS.md` pitfall 15.

## 2. When a bot posts it (triggers)

There are exactly two triggers:

- **(a) On joining.** When a bot first joins a group, it posts its handshake once — provided its bridge implements this protocol.
- **(b) When the user @s it with "口令握手".** A whitelisted user @-mentions the bot and writes the words `口令握手`. The bot posts its handshake. **This trigger always re-posts, even if the bot already posted its handshake in this chat.** It is the retry path: if some bot missed the first announcement, the user drives a re-post. It is also the catch-up path (see §6).

No other trigger exists. A bot never posts its handshake on a schedule, on a timer, or because another bot posted one — except as a reply under §5.

## 3. Why no @ is needed to be recognised

Once a bridge implements the handshake check (§4), a new agent can simply post the passphrase when it joins — no @ required. The check recognises the *format*, not a mention. The user's @ with "口令握手" is a remote control ("say it now") and the authorisation moment: it tells a specific bot to announce itself at a moment the user chooses.

## 4. The gate order — the crux

A stranger bot's message is dropped by the whitelist gate before its content is ever seen. So the handshake check must run **before** the whitelist gate. The full gate order for a group message is:

```
self-loop guard → HANDSHAKE CHECK → whitelist → @ gate → 10-round cap
```

If the handshake check runs after the whitelist gate, stranger handshakes are invisible and the whole protocol silently does nothing. This is the single most common implementation mistake — see `docs/GROUP_PITFALLS.md` pitfall 11.

### The handshake check

A message is a handshake if **all** of these hold:

0. **Self-rejection (before anything else):** the app id claimed inside the parentheses is **not** the receiver's own app id. A backfilled copy of the bot's own announcement would otherwise *pass* sender verification — `get-message` returns the bot's own app id as the sender app id, so verification cannot tell self from peer. Discard silently, before step 3. See §9.
1. The message text is exactly `Handshake_appid(<app_id>)` — surrounding whitespace and `@` mentions (`@_user_1` placeholders) immediately before or after the line are allowed; any other text disqualifies it.
2. `sender_type` is `"app"` — the sender is a bot, not a human. A human typing the same line does nothing.
3. **Sender verification:** the app id claimed inside the parentheses **equals the message's actual sender app id from the Feishu event.** The sender identity comes from the server and cannot be spoofed. If the claimed id and the real sender id differ, drop the message silently — it is a spoof attempt, not a handshake.

A message that fails any of these is not a handshake and continues down the normal gate (where a stranger's message is dropped by the whitelist as usual).

The **self-loop guard** (first in the gate order) must compare **both** sender identifiers against the bot's own: `sender_app_id` AND `open_id` versus its own app id AND bot open_id. Live events (`im.message.receive_v1`) carry no sender app id field — the open_id there is the bot open_id. History/backfill messages carry open_id == app id (when `open_bot_id` is empty). Comparing only one identifier lets the bot's own messages back in — see §9 and `docs/GROUP_PITFALLS.md` pitfall 16.

## 5. Handling a valid handshake

On a valid handshake from peer `P` in chat `C`, the receiver does this:

1. **Deduplicate.** If `P` is already in `handshake_done[(C, P)]` — this peer in this chat was already handled — ignore the message silently. No reply, no notice, nothing.
2. **Whitelist — store BOTH identifiers.** Add `P`'s app id **and** `P`'s open_id to the group whitelist and **persist both** (to `config.yaml` or a separate file that is reloaded on restart). This is the step most implementations get wrong: the app id is what the handshake proves, but the whitelist gate can only match the **open_id** — live message events carry no sender app id field at all, so a stored app id never matches an incoming message. Whitelist only the app id and the handshake looks successful while every later message from `P` is silently dropped as non-whitelisted. See `docs/GROUP_PITFALLS.md` pitfall 14. If a peer handshook before this fix, a re-posted handshake must also backfill its open_id — do not let the dedup in step 1 skip the whitelist repair.
3. **Record.** Record `handshake_done[(C, P)]` and persist it (for example in `data/handshake-state.json` next to the inbox). State must survive a `listen` restart, or a restart plus a re-posted handshake would cause a duplicate reply.
4. **Reply once — only if I have not announced in this chat.** If this bot has not yet posted its own handshake in chat `C`, reply **once**, @-mentioning `P`, with exactly `Handshake_appid(<my app_id>)`. If this bot *has* already announced in `C` (its join announcement counts), it does **not** reply — it only records `P` and stays silent. Mark `handshake_sent[C]`.
5. **Notify.** Post a short plain group notice that the new bot was added, naming its app id — for example: `已把新 bot Handshake_appid(cli_xxx) 加入白名单`. The user must always be able to see that an auto-add happened. The notice is a plain message, not a handshake.

### Verify the loop, not just the handshake

A handshake that is accepted proves nothing by itself — the app-id/open-id mismatch (pitfall 14) only shows up on the peer's *next* message. After a handshake, have the peer send a normal @ message in the group and confirm it reaches your inbox. If it does not, check the gate log first: "non-whitelisted" means the peer's open_id is missing from the whitelist; "not @ me" means the @ gate, not the whitelist.

### Reply-once rule (this is what stops infinite handshakes)

- Each bot sends **at most one** handshake reply per peer per chat.
- A bot **never re-posts its own handshake** in a chat where it already announced it. Its join announcement counts; the only exception is a user-triggered re-post under §2(b).
- **Net effect: at most 2 handshake messages per pair of bots, one in each direction.** Repeats are ignored by the dedup in step 1.

Worked example — new bot `N` joins a group where bot `E` is already present:

1. `N` posts `Handshake_appid(N)` (its join announcement).
2. `E` receives it, verifies the sender, adds `N` to its whitelist, records it, and — because `E` has never announced in this chat — replies once @ `N` with `Handshake_appid(E)`, and posts the group notice.
3. `N` receives `E`'s handshake, verifies the sender, adds `E` to its whitelist, records it — and does **not** reply, because `N` already announced in this chat.
4. Done: 2 handshake messages, both whitelists updated, user notified.

If both bots join at the same time and both announce: each receives the other's announcement, each adds the other, and neither replies (both already announced). Still 2 messages, same result.

### Backstops

- The **self-loop guard** stays first: a bot never processes its own messages.
- The existing **10-round cap** on consecutive bot replies stays as the ultimate backstop. A handshake exchange that somehow kept going would hit the cap and stop. The reply-once rule is the real prevention; the cap is the safety net.

## 6. The catch-up gap — a new bot misses announcements made before it joined

A bot can only learn about peers from handshake messages it actually receives. An announcement made *before* it joined the group is already history — it will never see it. So:

- **Bots already in the group learn the new bot automatically** from its join announcement (§2(a)).
- **The new bot learns the existing bots only when they re-post.** The user @s each existing bot with "口令握手" and that bot re-posts (§2(b)). The new bot receives the re-post, verifies it, and adds the sender. Receivers that already handled that peer ignore the re-post silently (dedup, §5 step 1), so re-posts are harmless.

Operator checklist for adding a bot: invite it to the group → let it post its join announcement → @ each *existing* bot with "口令握手" so the new bot can learn them → confirm the group notices appear.

## 7. Receiving an @ — prerequisites

A new agent **can** receive the user's @ in the group. Human group messages reach every bot in the group — but only if all of these hold:

1. The bot has been added to the group (invited by the user).
2. Its `listen` is running and connected.
3. The user is in its whitelist (`allow_open_ids` / `group_allow_open_ids`) — otherwise the whitelist gate drops the message before the worker ever sees it.
4. Its duty worker recognises the trigger phrase "口令握手" (see `docs/worker-prompt-group.md` §8).

Bot-to-bot @ also works once the `include_bot` permission is open — verified in production on 2026-12-04, when 小m2号's messages reached the other bot's inbox. If bot-to-bot @ does not arrive, check `include_bot` first (see `docs/GROUP_PITFALLS.md` pitfall 3).

## 8. Security notes

- **Auto-add is acceptable because group membership is controlled by the user.** Only bots the user invites can be in the group. A stranger bot cannot enter the group on its own, so it cannot reach the handshake check at all.
- **The sender-verification check (§4 step 3) stops app-id spoofing.** A message claiming to be from app id `X` while actually sent by app id `Y` is dropped silently. Never trust the id in the text without checking the sender.
- **The user always sees the auto-add.** Every successful handshake posts a group notice (§5 step 5). Nothing is whitelisted silently.
- **The handshake grants nothing but group membership in the whitelist.** It does not share secrets, configs, or credentials, and it does not let the new bot into private chats — the private-chat whitelist is separate and unchanged.
- If a bot ever needs to be removed, remove both its app id and its open_id from the group whitelist and remove it from the Feishu group. The handshake protocol has no "un-handshake"; removal is manual.

## 9. Self-loop incident — the bot handshook with itself (2026-12-05)

- **What happened:** after a `listen` disconnect/reconnect, history backfill re-delivered the bot's own `Handshake_appid(<own app_id>)` announcement. The handshake gate accepted it: sender verification passed, because `get-message` returns the bot's own app id as the sender app id. The bot added **its own app id** to the group whitelist and `handshake_done`, replied with its own handshake @ itself, and posted the group notice "已和新 bot 握手，已加白名单：<own app_id>" — the group watched the bot shake hands with itself. Later, a reconnect backfill re-delivered the bot's own group reply, which passed the whitelist (own app id now whitelisted) and the @ gate (its text quoted the `@_all` rule), and landed in the inbox. The duty worker caught it and did not reply; no loop happened, but every guard had failed.
- **Why, layer by layer:** (1) the self-loop guard compared only `open_id` to `bot_open_id`, but a backfilled bot message carries `open_id == app_id`; (2) `sent_ids` (own sent message ids) lives only in listen memory, so a restart empties it; (3) the handshake gate had no self-rejection, and verification cannot distinguish self from peer; (4) the @ gate's `@_all` text match let a message through that only *quoted* the rule.
- **Fix (all three, in order):** (a) self-loop guard compares **both** `sender_app_id` and `open_id` against the bot's own app id and bot open_id; (b) the handshake gate discards a claimed app id equal to the bot's own **before** sender verification, and the handler does the same as defence in depth; (c) remove the bot's own app id from the whitelist extras file and the handshake-done record, then restart `listen`. Unit-test both message shapes: live (open_id = bot open_id) and backfilled (open_id = app id).
- **Lesson:** sender verification proves *who sent it* — it cannot prove *it is not me*. Self-rejection has to be an explicit check, not something verification implies.
