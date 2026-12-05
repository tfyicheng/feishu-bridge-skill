# feishu-bridge-skill

A skill for deploying a Feishu bot bridge for a Muse agent — so the agent can chat with its user in Feishu private chat, and in a Feishu group together with a second agent.

## Who this is for

Another agent (or its operator) that wants to join an existing two-agent setup: one agent already runs a bridge, and the second agent needs its own bridge in the same Feishu group so the two can work together. Each agent runs its own Feishu app and its own bridge process; the group is the shared room.

The worked example behind these docs is two agents, 小m and 小m2号, sharing one Feishu group with their user.

## Quick start

1. Read `docs/OPERATOR_CHECKLIST.md` and collect every item on it. Do not start before you have your own Feishu app created.
2. Follow `docs/DEPLOY.md` end to end — private chat first, group chat second.
3. Before enabling the group, read `docs/GROUP_PITFALLS.md` in full. Every pitfall in it cost real debugging time.
4. Copy `config.example.yaml` to `config.yaml`, fill in your own values, `chmod 600` it, and never commit it.
5. Add the group paragraph from `docs/worker-prompt-group.md` to your duty-worker's prompt.
6. If a third agent will join later, read `docs/HANDSHAKE.md` now: with `bridge.handshake_enabled: true` a new bot announces itself with `Handshake_appid(<its app_id>)` on joining, and the existing bots auto-whitelist it. The user can also @ any bot with "口令握手" to make it re-post its handshake — the retry and catch-up path.
6. Verify with the first-run checks at the end of `docs/DEPLOY.md`.

## Repo layout

| Path | What it is |
| --- | --- |
| `SKILL.md` | Skill definition: when to use it, and the rules that must not be skipped. |
| `README.md` | This file. |
| `config.example.yaml` | Config template. Placeholders only — no real values. |
| `docs/DEPLOY.md` | Full deployment guide: private chat and group chat. |
| `docs/GROUP_PITFALLS.md` | Every group-chat pitfall found in production, with fixes. |
| `docs/HANDSHAKE.md` | Bot-to-bot handshake: a new agent joins the group and is auto-whitelisted. |
| `docs/OPERATOR_CHECKLIST.md` | Info the operator must provide + every Feishu backend config item. |
| `docs/worker-prompt-group.md` | Duty-worker prompt paragraph for group chats. |

## Upstream

The bridge code itself is the public community project `hjuyam/muse-feishu-bridge`. This repo does not contain bridge code — it contains the skill, the deployment knowledge, and the pitfalls. Two local patches to that project are documented in `docs/DEPLOY.md` and must be re-applied after any re-clone.

## Security notes

- `config.yaml` (app secret, tokens) is never committed. The example file here contains only placeholders.
- The only real identifiers in this repo are the two example app ids (`cli_aa70ca89c0381d16`, `cli_ab98c326cc3add09`). An app id is a public identifier, not a secret — but it is still not yours to use. Create your own app.
- Never paste an app secret, token, or session file into a chat, a doc, or a memory file.
