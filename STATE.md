# STATE — Orca Smart Titles

_Updated: 2026-12-29 13:15 UTC; branch `main`; HEAD is the docs-only snapshot tagged `v0.1.0` (see `git log -1`)._

- Published repo: https://github.com/alialsabe/orca-smart-titles (public, MIT).
- Task state: research complete; **no plugin built** per task step 2 (API cannot set
  chat/session titles on Host API 1.11).
- Upstream pinned: `stablyai/orca` `50ec9b0253b38adff279c4fa2043d477b55c25ba`;
  local CLI Orca 1.4.310.
- Verified: no host method/capability/minor renames a chat title; only
  `workspace.rename` (workspace:write, since 1.5). Chat rename is internal RPC
  `agentSession.rename` + CLI `orca chat rename`.
- Verified: plugins cannot read chat prompts (`agent.listSessions` titles only;
  `agent.prompt.before` excludes person-typed prompts).
- Verified: surprising surfaces are right-sidebar panel, `notifications.show`,
  status bar item, panel-local events, host events (`workspace.changed`,
  `agent.status.changed`); `sidebarCards` is reserved and must stay empty.
- Verified: upstream already auto-names native chats (`nativeChatAutoName: true`) and
  folder workspaces from first agent message.
- Validation: `orca plugin validate .` → exit 1 "no orca-plugin.json or
  orca-catalog.json" (`VALIDATE.txt`). `orca plugin list --json` → `runtime_error:
  Plugin service is not available on this runtime`.
- Not verified: nothing was loaded/checked/tested in a desktop Orca.
- Delivered docs: README.md, FEASIBILITY.md, PROPOSAL.md, POST.md, context pack.
- Blocker/decision: maintainer acceptance of `agent.renameSession` + `agent:write`;
  privacy choice for prompt reading (hook into naming runtime vs. bounded event).
- No secret read or printed; no paid API call; no global config or Orca install edit.
- Next action: push repo, then ask maintainers (issue/discussion, not a PR).