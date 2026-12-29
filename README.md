# Orca Smart Titles

**Status: research note, not a working plugin (2026-12-29).**

Goal of the project: give Orca chats and agent sessions titles made from their real
context, instead of the first words of the first prompt, plus a quiet rename
suggestion when the topic changes later.

After reading Orca's plugin docs and host API source (`stablyai/orca` at commit
`50ec9b0253b38adff279c4fa2043d477b55c25ba`, Orca 1.4.310), the plugin host API
(1.11) **cannot set the title of a chat or agent session**. The only rename a plugin
can do is `workspace.rename`, which renames a workspace in the sidebar, not a chat.
There is also no plugin method to read a chat's prompt text, so a plugin could not
generate a title from the real conversation even if it could write one.

So this repository does not ship a plugin that pretends to rename. It holds:

- **[FEASIBILITY.md](FEASIBILITY.md)** — what the plugin API can and cannot do today,
  with `file:line` quotes from upstream.
- **[PROPOSAL.md](PROPOSAL.md)** — a small, additive core change (new host method,
  capability and schema) that would let a plugin set chat titles safely, plus the
  read-side question a maintainer has to decide.
- **[POST.md](POST.md)** — a draft open-source post angle about the gap.
- Project context files: `PROJECT.md`, `STATE.md`, `DECISIONS.md`, `HANDOFF.md`,
  `RULES.md`, `CLAIMS.md`, and `VALIDATE.txt` (verbatim `orca plugin validate` output).

## Short answer

| Question | Answer (verified from source) |
| --- | --- |
| Can a plugin set a chat / agent session title? | **No.** Host API 1.11 has 42 methods; none writes a chat or session title. |
| Can a plugin rename anything else? | Yes: `workspace.rename` (capability `workspace:write`, since host API 1.5) renames the sidebar workspace name. |
| How does Orca rename chat titles today? | Internal runtime RPC `agentSession.rename` (not in the plugin API), used by the chat menu, the desktop UI and `orca chat rename`; stored as the chat's `conversationName` with `conversationNameSource: "user"`. |
| Can a plugin read the prompt to make a smart title? | **No.** `agent.listSessions` returns titles only, "never the conversation"; `agent.prompt.before` hooks only Orca-submitted prompts, never a prompt a person types. |
| Non-interrupting suggestion surfaces today | Right-sidebar panel (`contributes.panels`), desktop/phone notification (`notifications.show`), status bar item (`contributes.statusBarItems` + `statusBar.update`), panel events (`orca.panels.post` / `plugin.request`), host events (`workspace.changed`, `agent.status.changed`), commands/keybindings. A left-sidebar card (`sidebarCards`) is reserved and must stay empty. |

## What upstream already does

Orca already auto-names native chats from the first prompt by default
(`nativeChatAutoName: true`, Settings → Chat naming) and auto-renames workspaces from
the first agent message using a generation agent. Any future plugin work should sit
beside that, not duplicate it. See FEASIBILITY.md for details and citations.

## Validation status

No `orca-plugin.json` is shipped here, so `orca plugin validate .` reports that this
folder has no plugin or catalog (`VALIDATE.txt`). The plugin host service is not
available on this headless machine (`orca plugin list --json` returns
`runtime_error: Plugin service is not available on this runtime`), so nothing was
loaded, checked or test-rendered in a real desktop Orca. Nothing here was tested in a
desktop Orca.

## License

MIT — see [LICENSE](LICENSE).