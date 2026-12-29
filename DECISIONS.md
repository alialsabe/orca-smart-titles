# DECISIONS — Orca Smart Titles

Append-only, newest first.

- 2026-12-29 — **Stop the plugin build path.** Task step 2 applies: Host API 1.11
  cannot set a chat or agent-session title, and plugins cannot read chat prompts.
  Do not ship a plugin that only pretends to rename.
- 2026-12-29 — **Do not ship the `orca chat rename` CLI shell-out hack.** A plugin
  worker could spawn the CLI, but it bypasses capability consent, marks the title as
  user-named (blocking automatic naming), still cannot read context, and is not a
  plugin API contract. Documented in FEASIBILITY.md instead.
- 2026-12-29 — **Publish the research repo, not a plugin listing.** Repo
  `alialsabe/orca-smart-titles` holds README, FEASIBILITY.md, PROPOSAL.md, POST.md,
  validation output and context pack. Since no `orca-plugin.json` ships, do **not**
  add the `orca-plugin` topic and do not create a plugin release tag; a topic/tag
  would imply a loadable plugin and confuse the Orca plugin directory.
- 2026-12-29 — **No PR to stablyai/orca for this piece.** Owner asked to publish a
  community repo and tagged/listed state per listing steps, and explicitly said not
  to open a PR to stablyai/orca for this task. The proposal is a document for
  discussion.
- 2026-12-29 — **Core change shape.** Primary proposal: additive host method
  `agent.renameSession` (worker-only, capability `agent:write`, host API minor 12),
  reusing the internal `agentSession.rename` / setUserConversationName path, refusing
  `conversationNameSource === 'user'`. Optional read field: `agent.listSessions`
  row `titleSource`. Prompt-context read stays a separate maintainer privacy call
  (hook into existing naming runtime preferred over a general prompt event).
- 2026-12-29 — **Future plugin rules if the API lands.** Offline heuristic default
  (no network, no keys); optional LLM only as a user-filled setting; never read keys
  from the machine; no paid calls; never auto-rename a hand-set title; suggestions
  surface in the right-sidebar panel / optionally status bar / notification, never
  taking focus or blocking an agent.
- 2026-12-29 — **Naming if built later.** Manifest id `smart-titles`, no `publisher`
  field (derived `alialsabe`), `engines.orca` >= the release floor of the method used
  (`plugin-manifest.md:18`), install key `alialsabe.smart-titles`.