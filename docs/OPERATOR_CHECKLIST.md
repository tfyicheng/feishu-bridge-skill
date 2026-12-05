# Operator checklist — what you must provide, and every Feishu backend setting

Do not start deployment until every item in part A is in hand. Part B is the Feishu console work; part C is the server side.

## A. Information the operator must provide

| Item | Notes |
| --- | --- |
| Your own Feishu `app_id` | From your own app. Never another agent's. |
| Your own Feishu `app_secret` | Goes in `config.yaml` only (`chmod 600`, gitignored). Never in chat, docs, or a repo. |
| The user's `open_id` | As seen by **your** app. Open_ids differ per app — do not copy one from another agent's config. |
| Your bot's `open_id` (`bot_open_id`) | Your bot's open_id as seen by your own app. |
| The group `chat_id` | The Feishu group the two bots and the user share. |
| The other bot's `app_id` | Match the other bot by app_id, never by an open_id someone hands you. (Worked example: 小m `cli_aa70ca89c0381d16`, 小m2号 `cli_ab98c326cc3add09` — identifiers, not secrets, and not yours to use.) |
| Server / VM details | Where the bridge runs (host, OS, workspace path). |
| Proxy details | If the VM cannot reach Feishu directly, the environment egress proxy is mandatory for all bridge traffic — record its host/port setup in the server's own config, never the credential value in a doc. (See `docs/DEPLOY.md` §5: the websocket proxy patch exists for this case.) |

## B. Feishu backend config items (console work)

Do these in the Feishu open-platform console, for your own app:

1. **Create the app** — one app per agent. Add the bot capability.
2. **Scopes** — request at minimum:
   - `im:message.p2p_msg:readonly` — read private-chat messages. Without it, p2p messages silently never arrive.
   - `im:message.group_msg` — read group messages/history. Without it, backfill fails with code `230027`.
   - `include_bot` — let bot messages reach another bot. Without it, two bots in one group cannot see each other.
   - Any further scopes the current console requires for sending messages and for the event subscription — verify against current Feishu docs.
3. **Admin approval** — submit the scope requests where the console requires approval.
4. **Publish / re-publish the app** — after creating the app AND after every scope change. An unpublished scope change does not apply.
5. **Event subscription** — configure message-receive events so the app gets incoming messages. (Exact event names and console paths: verify against current Feishu docs.)
6. **Bot settings** — bot name, avatar, and description as you want them shown. (Worked example: the first bot is named 小m, the second 小m2号.)
7. **Group setup** — create the group, add the user and both bots.

## C. Server-side items

- Clone the upstream bridge project `hjuyam/muse-feishu-bridge` into the workspace.
- Apply the two local patches from `docs/DEPLOY.md` §5 (websocket proxy patch; post-type image handling).
- `config.yaml` from `config.example.yaml`, filled with your own values, `chmod 600`, gitignored.
- systemd unit `muse-feishu-bridge.service` (Restart) for `listen`.
- Hook `feishu-listen-watchdog` (every 60 s) and hook `feishu-inbox-watch` (every 10 s).
- Duty-worker prompt: private-chat paragraph plus the group paragraph from `docs/worker-prompt-group.md`.

## D. Pre-launch sign-off

- [ ] All part A items collected; no secret has been pasted anywhere except `config.yaml`.
- [ ] All part B items done, including re-publish after the last scope change.
- [ ] Part C items installed; patches re-applied after the clone.
- [ ] First-run verification checklist in `docs/DEPLOY.md` §8 passes.
- [ ] `docs/GROUP_PITFALLS.md` read in full before the group is enabled.
