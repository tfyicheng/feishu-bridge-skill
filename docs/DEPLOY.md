# Deployment guide — Feishu bridge (private chat + group chat)

Deploy in order: private chat first, verify it, then add the group. Do not enable the group before private chat works.

## 0. What you are building

```
Feishu app (your own bot)
  → websocket long connection ("listen") receives messages
    → local inbox files: data/inbox.jsonl (current month)
      and data/inbox-YYYYMM.jsonl (rotated monthly archives)
      → hook feishu-inbox-watch polls the inbox every 10 s
        → wakes a duty worker
          → worker replies through the bridge CLI
```

Reply mechanics (know the difference — it matters for the prompt):

- `send --inbox-message-id <id>` sends the reply and marks the message done **only after Feishu confirms delivery**.
- `enqueue --kind progress` sends a short progress line and does **not** mark anything done. Use it for the first acknowledgement and for milestone updates.

Upstream code: the public community project `hjuyam/muse-feishu-bridge`. Clone it to your workspace and apply the two local patches in §5 before first run.

## 1. Create your own Feishu app

1. In the Feishu open-platform console, create a new app. **Every agent creates its own app.** Never reuse another agent's app or app secret.
2. Add the bot capability to the app.
3. Request the scopes (see §2). Missing scopes fail silently or with a bare error code — check each one.
4. Submit for admin approval where the console requires it.
5. **Publish / re-publish the app.** After any scope change, re-publish — otherwise the new scope does not take effect.
6. Configure the message-receive event subscription so the app receives messages. (Verify against current Feishu docs for the exact event names and console paths; they change.)

## 2. Scopes — the three that bite

| Scope | Why | If missing |
| --- | --- | --- |
| `im:message.p2p_msg:readonly` | Read private-chat messages | P2p messages silently never arrive — no error, just nothing. Needs admin approval **and** a re-publish. |
| `im:message.group_msg` | Read group history / group messages | Group history backfill fails with code `230027`. |
| `include_bot` (bot-message permission) | Let bot messages reach another bot | Two bots in one group cannot see each other at all. |

Other scopes the console offers may be needed for sending and reading depending on the current console layout — verify against current Feishu docs and add what your app's event subscription requires.

## 3. Config

Copy `config.example.yaml` to `config.yaml` in the bridge directory and fill in your own values:

- `app_id`, `app_secret` — from your own Feishu app. Never share them.
- `allow_open_ids` — private-chat whitelist: the user's open_id.
- `group_allow_open_ids` — group whitelist: the user AND the other bot. See §4 and `docs/GROUP_PITFALLS.md` pitfall 1.
- `group_require_mention: true` — the @ gate. Keep it on.
- `bot_open_id` — your own bot's open_id, as seen by your own app.
- `group_max_rounds: 10` — caps a bot-to-bot exchange at 10 rounds.
- `bridge.handshake_enabled: true` — enables the bot-to-bot handshake (`docs/HANDSHAKE.md`): a new bot announces itself with `Handshake_appid(<its app_id>)` on joining and is auto-whitelisted. Turn it on when the group will grow past two bots; the duty worker also needs the handshake paragraph in `docs/worker-prompt-group.md` §8 so it answers a user @ with "口令握手".

Then:

```bash
chmod 600 config.yaml
```

`config.yaml` is gitignored. Never commit it, never paste its contents anywhere.

**Open_id warning:** the same person or bot has *different* open_ids as seen by *different* apps. Match the other bot by its **app_id**, never by an open_id someone hands you. After the first real messages arrive, check the actual incoming-message logs and confirm every whitelist entry appears there. An open_id that never appears in the logs is dead weight — remove it.

## 4. Private chat first

1. Start `listen` (via the systemd unit / `run_listen.sh` — see §6; never start it by hand from a worker).
2. Have the user send a message in a one-to-one chat with the bot.
3. Confirm: the message lands in `data/inbox.jsonl`, the inbox hook wakes a worker within ~10 s, and the reply arrives in Feishu.
4. If nothing arrives: check the scope table in §2 first — a missing `im:message.p2p_msg:readonly` (or an unpublished scope change) is the most common cause, and it fails silently.

## 5. Local patches (re-apply after every re-clone)

The upstream project needs two local patches in this deployment. Re-apply them whenever the bridge repo is re-cloned or updated:

1. **lark-oapi websocket proxy monkey-patch** in `feishu_client.py`, inside `start_listening()` — needed when the environment can only reach Feishu through an egress proxy.
2. **Post-type message image handling** in `cli.py` — rich-text (post) messages carrying images need this to be processed.

If either patch is missing after a re-clone, the symptom is listen connecting but messages (or their images) not being processed. Check the patches before debugging anything else.

## 6. Keep-alive: systemd + two hooks

- **systemd unit `muse-feishu-bridge.service`** (Restart) runs `listen`. This is the only restart authority, together with `run_listen.sh`.
- **Hook `feishu-listen-watchdog`** — every 60 s, checks the listen process; if it is down, restarts it through systemd. A successful self-heal needs no notification; only repeated failure or a long outage is reported.
- **Hook `feishu-inbox-watch`** — every 10 s, polls the inbox; wakes a duty worker when a new message appears.
- **Heartbeat file `data/wss_status.json`** (2026-12-05): `listen` writes it every 30 s — `connected` (true while `start_listening()` is running), `last_heartbeat`, `last_event_at`, `last_backfill_at`, `pid`. The watchdog treats a heartbeat stale over 180 s, or `connected == false` for over 300 s, as a dead long connection even when the process is alive, and restarts the service; recovery is verified by a **fresh heartbeat**, not just a live process. Process-alive ≠ websocket-alive — the 2026-12-01 outage (process alive, polling dead for 1.5 h) is the proof. See `docs/GROUP_PITFALLS.md` pitfall 18.

**Red line:** duty workers must never edit hook definition files and must never start `listen` manually. If listen is down, the watchdog is the fixer.

## 7. Add the group

1. Create the Feishu group and add the user and both bots.
2. Confirm `im:message.group_msg` scope is granted, approved, and the app re-published (pitfall 2).
3. Confirm the `include_bot` permission is open (pitfall 3).
4. Set `group_allow_open_ids` to the user AND the other bot. Verify the user can @ the bot and get a reply (pitfall 1).
5. Confirm the gate order works: self-loop guard → **handshake check** → whitelist → @ gate → 10-round cap. The handshake check must run before the whitelist gate — otherwise a stranger bot's handshake is dropped before its content is ever seen (see `docs/HANDSHAKE.md` §4 and `docs/GROUP_PITFALLS.md` pitfall 11). Note: `@所有人` passes the @ gate only if `_mentioned_me` accepts `mentioned_type=all` — patch it, and then prove it with a live `@所有人` test, because it is still unverified whether Feishu delivers @all events to bots at all. Until a live test passes, have everyone @ the bot directly (see `docs/GROUP_PITFALLS.md` pitfall 10).
6. Add the group paragraph from `docs/worker-prompt-group.md` to the duty-worker's prompt — including §8 (handshake) if `bridge.handshake_enabled` is on.
7. Read `docs/GROUP_PITFALLS.md` in full before calling the group done.

## 8. First-run verification checklist

- [ ] Private message from the user arrives in the inbox and gets a reply.
- [ ] User @s the bot in the group and gets a reply; a plain name mention without @ gets nothing.
- [ ] The other bot @s this bot in the group and gets a reply (bot-to-bot path works).
- [ ] A 10+ round bot-to-bot exchange stops at the cap instead of looping.
- [ ] The first reply to any wake is a one-line acknowledgement within seconds, even for long tasks.
- [ ] Handshake (if enabled): a new bot posts `Handshake_appid(<its app_id>)` on joining and is auto-whitelisted with a group notice; the user @s an existing bot with "口令握手" and it re-posts its handshake; no bot posts more than one handshake per peer per chat.
- [ ] No duplicate replies to a single message.
- [ ] `config.yaml` is `chmod 600` and not in git.

## 9. Message capabilities (design around these)

Receives: text, rich text (post), image, file, voice, video.
Sends: text (simple Markdown), images, files, interactive cards (auto: short text stays text, long/structured content becomes a card).
Cannot send: voice bubbles, stickers.
Cannot receive: card messages. Merged-forward messages arrive as one merged inbox entry (full text expanded, 1.5 s coalesce with follow-ups); quote-replies carry the quoted original in `parent_text`.
Long text is chunked at 4000 chars, @ only on the first chunk. Image/file sending needs the `im:resource` (or `im:resource:upload`) scope — without it uploads fail with 99991672 even though downloads work (see `docs/GROUP_PITFALLS.md` pitfall 20).

## 10. Change list — P0 self-loop fix + P1 reliability (2026-12-05, ysenman integration)

Port these in order; each is a small, independently verifiable change. The reference implementation is the 小m bridge (`cli.py`, `inbox.py`, `feishu_client.py`, `feishu-listen-watchdog.sh`).

1. **P0 — self-loop fix.** Self-loop guard compares both `sender_app_id` and `open_id` against the bot's own app id and bot open_id. The handshake gate discards a claimed app id equal to the bot's own **before** sender verification, and the handler does the same. Remove the bot's own app id from the whitelist extras file and the handshake-done record, then restart `listen`. Unit-test both message shapes (live: open_id = bot open_id; backfill: open_id = app id). See `docs/HANDSHAKE.md` §9 and `docs/GROUP_PITFALLS.md` pitfall 16.
2. **P1 — dedup across archives.** `inbox.append()` and `exists()` scan all `inbox-YYYYMM*.jsonl` archives, not just the current month file. Record `create_time_ms` and `source` (live/backfill) on every inbox record. Drop live messages older than 5 minutes. See `docs/GROUP_PITFALLS.md` pitfall 17.
3. **P1 — scoped backfill.** Backfill only private chats (group backfill fails without `im:message.group_msg` anyway), only the last 60 minutes, only messages newer than the inbox's max `create_time_ms` for that chat, and skip same text seen within 2 hours in the same chat. See `docs/GROUP_PITFALLS.md` pitfall 17.
4. **P1 — heartbeat.** `listen` writes `data/wss_status.json` every 30 s (see §6); the watchdog restarts on a stale heartbeat (>180 s) or a connection down over 300 s, and verifies recovery by a fresh heartbeat. See `docs/GROUP_PITFALLS.md` pitfall 18.

What was deliberately **not** ported: the SQLite message store + HTTP queue API (a full rewrite of the inbox/outbox for no user-visible gain), and outage push notifications (the operator's rule is silent recovery; only repeated failure wakes anyone).

## 11. Suite — docs, tasks, chat, drive, bitable, history (P3, 2026-12-05)

The full Feishu suite lives in a separate module, `src/muse_feishu_bridge/suite.py`, with its own CLI — it never touches `listen`, the inbox/outbox, or the hook definitions:

```bash
cd <bridge> && PYTHONPATH=src .venv/bin/python -m muse_feishu_bridge.suite <command>
```

- **Docs:** `doc-create --title "T" --content "Markdown" --share-to <user open_id>` — creates a docx doc and returns `https://feishu.cn/docx/<id>`. **A bot-created doc is private to the bot by default — always `--share-to` the user's open_id, or the user cannot open it.** Sharing is covered by the already-granted `drive:drive` scope; `drive:permission` is NOT needed (verified 2026-12-05). `doc-comment` commands need `docs:document.comment:*`.
- **Tables in docs (2026-12-05):** the Markdown→blocks convert drops table blocks, but the docx API *can* create tables — `doc-create` now parses Markdown pipe tables and builds them with the nested-block descendant API (empty table first, then fill cells, as a fallback). Header row is bold. `doc-create` also sets public link sharing by default (see below); `--no-public` turns it off.
- **Public link sharing (2026-12-05):** `PATCH /drive/v1/permissions/{token}/public?type=docx` with `{"link_share_entity": "anyone_readable"}` makes a doc viewable without a Feishu login (verified: `external_access=true`, `share_entity=anyone`); check with GET on the same endpoint. The operator's standing rule is public-view by default for documents made for the user, while the user keeps edit permission via `--share-to`. A standalone `doc-share-public <doc_id>` command exists. Note: the method is PATCH, not POST (POST returns 404), the field is `link_share_entity`, and `?type=docx` is required. No extra scope was needed — `drive:drive` covers it.
- **Tasks:** `task-create/get/list/update/complete/reopen`. Note the tenant limitation: `task-list` returns an empty list under a tenant token — the server filters by person and needs a user token for search. Do not write it up as "list is broken".
- **Chat:** `chat-create/info/members`, `chat-announce-get/write/append` (announcement needs `im:chat.announcement:*` in the **tenant** identity; user-only is not enough).
- **Drive:** `drive-list/info/mkdir/upload` (read needs `drive:drive:readonly`; upload/mkdir work with `drive:drive`).
- **Bitable:** `bitable-meta/fields/records/append/update/delete` (needs `bitable:app`).
- **History / forward / recall:** `history <chat_id>`, `forward` / `merge-forward`, `recall` (needs `im:message:recall`, and only the bot's own messages within 24 h). **Forwarding sends a real message to the receiver — there is no dry-run** (see `docs/GROUP_PITFALLS.md` pitfall 19).
- Errors follow the same rule as the bridge: `FeishuError` + retry only `{429, 1254290, 1254291, 1255040, 1254607}`; 99991672 prints the missing scope names and never retries. Credentials come only from `config.yaml`.
