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

## Message limits to design around

- The bridge receives text, rich text (post), images, files, voice, and video; it sends text (simple Markdown), images, and files.
- It cannot send voice bubbles, stickers, or interactive cards, and it cannot receive merged-forward or card messages.

## If something is uncertain

Feishu's console and permission names change. Anything in these docs that you cannot confirm in the current Feishu open-platform console is marked "verify against current Feishu docs" — check it there instead of guessing.
