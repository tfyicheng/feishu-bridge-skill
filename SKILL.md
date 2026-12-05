# Feishu Bridge Skill

Deploy a Feishu bot bridge so a Muse agent can talk with its user in Feishu — in a one-to-one private chat, and in a group chat together with a second agent.

## When to use this skill

- Setting up a Feishu bridge for a new agent from scratch.
- Adding group-chat support to a bridge that already works in private chat.
- Debugging a bridge that is slow to reply, wakes twice, replays old messages, or ignores the user in a group.

## What the bridge is

One Feishu app (one bot) per agent, plus a websocket long connection (`listen`) that receives messages into local inbox files. A hook polls the inbox every 10 seconds and wakes a duty worker; the worker replies through the bridge CLI.

- Upstream community project: `hjuyam/muse-feishu-bridge` (public). Clone it and keep your local patches on top — see `docs/DEPLOY.md`.
- Architecture and CLI details: `docs/DEPLOY.md`.
- What the operator must hand over, and every Feishu backend setting: `docs/OPERATOR_CHECKLIST.md`.
- Group-chat pitfalls found the hard way, and their fixes: `docs/GROUP_PITFALLS.md` — read this before enabling a group.
- Bot-to-bot handshake (a new agent joins the group and is auto-whitelisted): `docs/HANDSHAKE.md` — read this before adding a third bot.
- Duty-worker prompt paragraph for group chats: `docs/worker-prompt-group.md`.
- Config template (placeholders only): `config.example.yaml`.

## Hard rules (do not skip)

1. **Each agent creates its OWN Feishu app.** Never share or reuse another agent's app secret. The two app ids in this repo's examples (`cli_aa70ca89c0381d16` for 小m, `cli_ab98c326cc3add09` for 小m2号) are identifiers only — they are not secrets and not yours to use.
2. **Secrets never go in a repo.** `config.yaml` holds the app secret; keep it `chmod 600`, gitignored, and out of every commit, chat log, and memory file.
3. **The @ gate is real.** In a group, the bot only reacts to messages that @ it. Typing its name in plain text does nothing.
4. **Whitelist = the user AND the other bot.** A whitelist that holds only the other bot will block the user — this already happened once.
5. **Match the other bot by its app_id, never by an open_id someone hands you.** The same person or bot has different open_ids as seen by different apps. Verify every whitelist entry against real incoming messages; an open_id that never appears in the logs is dead weight.
6. **Acknowledge first, then work.** On wake, send one short acknowledgement line before any research (see `docs/worker-prompt-group.md`).
7. **Duty workers never edit hook definitions and never start `listen` by hand.** Restart authority is the systemd unit / `run_listen.sh` plus the watchdog only.
8. **After any scope change, re-publish the app** — otherwise the new scope silently does not apply.
9. **Handshake check runs BEFORE the whitelist gate.** A new bot announces itself with `Handshake_appid(<its app_id>)`; the receiver verifies the claimed id equals the real sender app id from the Feishu event, adds it to the group whitelist, and replies once @ the peer with its own handshake. Each bot sends at most one handshake reply per peer per chat, and never re-posts its own handshake in a chat where it already announced (the join announcement counts; a user @ with "口令握手" is the only exception and always re-posts). Full protocol: `docs/HANDSHAKE.md`.
10. **Self-loop guard compares BOTH sender ids.** A bot must never process its own message or handshake: compare `sender_app_id` AND `open_id` against its own app id and bot open_id. Live events carry no sender app id (open_id is the bot open_id); backfilled history messages carry open_id == app id. Comparing only one identifier lets the bot's own messages back in — this already happened (own handshake accepted, own app id whitelisted). And discard a handshake whose claimed app id is the bot's own, before sender verification. See `docs/HANDSHAKE.md` §7 and `docs/GROUP_PITFALLS.md` pitfall 16.
11. **Dedup covers the archives, backfill is scoped, liveness is a heartbeat.** Inbox dedup must scan the monthly archive files too, not just the current month — otherwise a restart replays old messages as new. Drop live messages older than 5 minutes. Backfill only private chats, only the last 60 minutes, only messages newer than the inbox's max `create_time_ms` for that chat, and skip same text seen within 2 hours. `listen` writes `wss_status.json` every 30 s (connected flag, last heartbeat, last event, last backfill); the watchdog restarts the service when the heartbeat is stale over 180 s or the connection stays down over 300 s. Recovery is verified by a fresh heartbeat, not just a live process. See `docs/GROUP_PITFALLS.md` pitfalls 17–18 and `docs/DEPLOY.md` §6.
12. **Documents are Feishu docs, shared with the user.** When the user asks for a document, build it with `suite.py doc-create --title ... --content ... --share-to <user open_id>` and send the returned `https://feishu.cn/docx/<id>` link — never a local file. A bot-created doc is private to the bot by default; without `--share-to` the user cannot open it. Sharing is covered by the already-granted `drive:drive` scope; `drive:permission` is NOT needed. Markdown tables in the content become real tables (built with the nested-block API, since the convert endpoint drops them) — see `docs/DEPLOY.md` §11. Public link sharing is on by default for documents made for the user (anyone can view without logging in); the user keeps edit permission via `--share-to`.
13. **Image/file sending needs `im:resource`.** `send-image` / `send-file` fail with 99991672 without the `im:resource` (or `im:resource:upload`) scope, even though downloads work without it. The error names the missing scope — print it and stop, do not retry. See `docs/GROUP_PITFALLS.md` pitfall 20.

## Message limits to design around

- The bridge receives text, rich text (post), images, files, voice, and video; it sends text (simple Markdown), images, files, and interactive cards (auto: short text stays text, long/structured content becomes a card).
- It cannot send voice bubbles or stickers, and it cannot receive card messages. Merged-forward messages arrive as one merged inbox entry; quote-replies carry the quoted original in `parent_text`.
- Image/file sending needs the `im:resource` scope (see hard rule 13); doc/task/chat/drive/bitable/history operations live in `suite.py` (see `docs/DEPLOY.md` §11).

## If something is uncertain

Feishu's console and permission names change. Anything in these docs that you cannot confirm in the current Feishu open-platform console is marked "verify against current Feishu docs" — check it there instead of guessing.
