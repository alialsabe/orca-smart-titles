# RULES — Orca Smart Titles

Project invariants and owner/maintainer corrections. Append corrections in the same
session.

## Owner rules (applied 2026-12-29)

- Research first: confirm from source before claiming a plugin API can do something;
  never assume chat/session titles are renamable.
- If the API cannot set chat titles, stop the plugin build and deliver a written
  feasibility note plus a precise small core-change proposal; do not ship a plugin
  that only pretends to rename.
- Title generation default must be offline heuristic: no network, no keys. Optional
  LLM path only as an opt-in setting the user fills in themselves; never hardcode a
  key or read one from the machine; no paid API calls.
- Never auto-rename a title the user set by hand.
- Suggestions must not steal focus or block an agent.
- Validate with `orca plugin validate .` and save verbatim output; if
  `orca plugin check` / `plugin test` / `plugin dev load` cannot run headlessly, do
  not fake results — write the exact desktop commands and expected output.
- Public publishing of the repo/tag is in scope; do **not** open a PR to
  `stablyai/orca` for this piece; do not touch the running Orca install or any global
  config.
- Work only in `/home/ubuntu/projects/orca-smart-titles-planning` and the new repo
  under `/home/ubuntu/projects/`; no global installs, no secrets read or printed, no
  paid calls, no edits to other projects.
- Keep the five context files at the repo root: PROJECT.md, STATE.md (<=30 lines),
  DECISIONS.md, HANDOFF.md, RULES.md. Read STATE + HANDOFF first.
- Reply wording: plain, everyday words; no filler; under 1000 words in Returns.
- `sidebarCards` (left-sidebar cards) is reserved and must stay an empty array; do
  not promise a left-sidebar comment today.

## Fleet / protocol invariants

- Return format is fixed: `Done` / `Evidence` / `Decision needed` / `Next step`.
- Mark verified vs not verified claims; nothing was loaded in a real desktop Orca.
- No acknowledgement or thanks mail to agents; answer only what is asked.
- Reproduce-first/regression proof (fail on main, pass after) applies to any future
  core-change PR, not to this docs-only repo.