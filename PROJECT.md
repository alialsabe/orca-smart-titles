# PROJECT — Orca Smart Titles

## Scope

Research-then-build project for a community Orca plugin that gives chats/agent
sessions titles from their real context and a quiet rename suggestion when the topic
diverges. Task outcome: research first; if the plugin host API cannot set a chat
title, stop and publish a feasibility note plus a small core-change proposal.

## Canonical locations

- Published repository: https://github.com/alialsabe/orca-smart-titles (this repo)
- Research checkout (not published): `/home/ubuntu/projects/orca-smart-titles-planning/upstream`
  — sparse clone of `github.com/stablyai/orca` at commit
  `50ec9b0253b38adff279c4fa2043d477b55c25ba` (2026-12-29T13:05:38Z)
- Local Orca CLI used for offline checks: Orca 1.4.310 at
  `/home/ubuntu/.config/orca/cli/bin/orca` (no change made to it or its data)

## Architecture / status

- **No plugin is shipped.** The repo is a research artifact: README, FEASIBILITY.md,
  PROPOSAL.md, POST.md, validation output and context pack.
- Host API 1.11 (Orca 1.4.328 floor) has no method, capability or minor that writes a
  chat/agent-session title. `workspace.rename` (workspace:write, since 1.5) renames
  only a sidebar workspace.
- Chat titles are written internally by `agentSession.rename` (runtime RPC) and
  exposed to people through the session menu and `orca chat rename`; not to plugins.
- Plugins also cannot read chat prompts (`agent.listSessions` never returns the
  conversation; `agent.prompt.before` never sees prompts a person types).

## Active work

None; waiting for maintainer feedback on PROPOSAL.md (method `agent.renameSession`,
capability `agent:write`, host API 1.12) and a privacy decision on the read side.

## Links

- Upstream plugin docs: `docs/reference/plugin-host-api.md`, `plugin-manifest.md`,
  `plugin-authoring.md`, `plugin-catalog.md`, `plugin-listing-policy.md`
- Listing flow for a future plugin: validate, commit+push, tag, add `orca-plugin`
  topic, check `https://orca.dev/plugins/<owner>/<repo>`
- Reserved points: `sidebarCards` must stay `[]` until defined.