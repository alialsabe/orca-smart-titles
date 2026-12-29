# HANDOFF — Orca Smart Titles

## Exact next action

1. Push this repo to `github.com/alialsabe/orca-smart-titles` (public, MIT) with a
   first commit and tag (e.g. `v0.1.0` for the research note, **not** a plugin
   release; see DECISIONS.md about not adding the `orca-plugin` topic yet).
2. Send PROPOSAL.md's summary to Orca maintainers as feedback (issue/discussion on
   `stablyai/orca` or the community channel); **no PR for this task**.
3. If a maintainer accepts the API addition, rebuild the task as a plugin repo:
   add `orca-plugin.json` (id `smart-titles`, execution `trusted-worker`), then run
   the desktop validation flow below, then add `orca-plugin` topic and version tag.

## Commands to verify this repo

```sh
# on any machine with the Orca CLI (offline; no plugin code runs)
git clone https://github.com/alialsabe/orca-smart-titles && cd orca-smart-titles
orca plugin validate . ; echo "exit=$?"     # expect exit 1, "no orca-plugin.json or orca-catalog.json"
orca plugin list --json ; echo "exit=$?"   # on headless: runtime_error plugin service unavailable

# re-read upstream at the pinned commit
git clone --depth 1 --filter=blob:none --sparse https://github.com/stablyai/orca /tmp/orca
cd /tmp/orca && git sparse-checkout set docs/reference src && git fetch --depth 1 origin 50ec9b0253b38adff279c4fa2043d477b55c25ba
```

## Commands a user runs on desktop Orca once a plugin exists

- `orca plugin validate <dir>` → exit 0 with valid result (warnings allowed);
  exit 2 = `plugin_invalid`.
- `orca plugin dev load <dir>` → first time exits 3 `approval_required` with the
  `--approve <fingerprint>` command; or run `orca plugin dev watch <dir>` and answer
  `y` to Approve and load?; prints logs, `↻ reloaded`, status changes.
- `orca plugin check <dir>` → renders each components panel once and reports static
  host-call issues; exit 0 when ok.
- `orca plugin open <plugin-key> --panel <id>` → opens the panel in the right
  sidebar; `orca plugin shot <plugin-key>` saves `.orca/shots/<key>-<panel>.png`.

## Open decisions

- Maintainer: accept `agent.renameSession` + `agent:write` (host API 1.12)?
- Maintainer: prompt-context read via naming-runtime hook vs. bounded
  `chat.prompt.submitted` event vs. none (privacy invariant in `agent.listSessions`)?
- Owner: whether to open a discussion/issue now or wait for maintainer channel
  preference.

## Known gaps / follow-ups

- No desktop Orca test was possible here; plugin code was never executed.
- Validation output saved in `VALIDATE.txt` is for a docs-only folder (no manifest).
- Planning folder `/home/ubuntu/projects/orca-smart-titles-planning` had no
  STATE/HANDOFF at start (folder did not exist); upstream sparse clone is kept there
  for evidence checks, not part of the published repo.