# CLAIMS — Orca Smart Titles

Live claim lock + INTEL. Locks expire after 45 min if not renewed.

| Claim ID | Scope | Owner | claimed_at (UTC) | expires_at (UTC) | Status |
| --- | --- | --- | --- | --- | --- |
| c1 | Research + docs repo `orca-smart-titles` | Right Hand (Hermes) | 2026-12-29T13:08Z | 2026-12-29T13:53Z | released |

## Released claim c1

- tried: sparse clone of stablyai/orca at 50ec9b0, read plugin docs + shared/main
  plugin host API code, checked CLI rename paths, wrote README/FEASIBILITY/PROPOSAL/
  POST + context pack.
- failed: `orca plugin list --json` on headless runtime → `runtime_error` (plugin
  service unavailable); no desktop Orca available to load/check a plugin.
- next: push repo, ask maintainers about the proposed `agent.renameSession` +
  `agent:write` method and the prompt-read question.
- evidence: `FEASIBILITY.md`, `PROPOSAL.md`, `VALIDATE.txt`, upstream commit
  `50ec9b0253b38adff279c4fa2043d477b55c25ba`.

## INTEL

- `orca plugin validate` works offline on this headless machine (no plugin service needed).
- `orca plugin list --json` needs the running Orca app; on this box it returns
  `runtime_error: Plugin service is not available on this runtime`.
- Full plugin host API method list is the table in
  `src/shared/plugins/workers/plugin-host-api.ts:121-290` (spreads e.g.
  `PLUGIN_WORKER_ACTIONS_API`, `PLUGIN_AGENT_HISTORY_API`).
- `agentSession.rename` internal RPC result: `{ name: string | null; applied: boolean }`
  (`src/shared/rpc-contract/structured-agent-session/agent-session-rpc-results.ts:134`).
- `orca chat rename` CLI works via the running app and calls `agentSession.rename`
  (`src/cli/specs/chat.ts:6-17`, `src/cli/agents/chat.ts:12-31`).
- Upstream plugin docs are generated from `src/shared/plugins` by
  `pnpm generate:plugin-schemas`; never hand-edit generated docs.