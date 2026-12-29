# Feasibility note: smart chat titles as an Orca plugin

Date: 2026-12-29 (UTC)
Upstream: `github.com/stablyai/orca`, default branch `main`, commit
`50ec9b0253b38adff279c4fa2043d477b55c25ba` (2026-12-29T13:05:38Z).
Local CLI: Orca 1.4.310. Docs read from that checkout:
`docs/reference/plugin-authoring.md`, `plugin-host-api.md`, `plugin-manifest.md`,
`plugin-catalog.md`, `plugin-listing-policy.md`, plus `src/shared/plugins/**` and
`src/main/plugins/**`, `src/main/runtime/**`, `src/cli/**`.

Claim tags used below: **[verified in source]** means I read the file at the commit
above; **[verified locally]** means I ran the command on this machine; **[not
verified]** means it needs a desktop Orca or a maintainer answer.

---

## 1. Question (a): can a plugin set the title of a chat / agent session?

**Answer: no, not through the Orca plugin host API.** No host method, capability or
host API minor exists for it as of host API 1.11 (Orca 1.4.328 floor for 1.11).

Evidence:

1. Host API version and frozen additive rule:
   - `docs/reference/plugin-host-api.md:5`: "Host API 1.11 (\"pluginApi\": 1\")."
   - `src/shared/plugins/workers/plugin-host-api.ts:36-43`: the method table "is the
     single source of truth for the capability gate, which surfaces (worker, panel,
     editor) may call what, the generated reference and the plugin SDK" and is
     "Frozen within major 1: additive only."
2. The **complete** host method list in `src/shared/plugins/workers/plugin-host-api.ts:121-290`
   has 42 methods: `workspace.readContext`, `terminal.sendText`, `notifications.show`,
   `storage.get/set/delete/keys`, `secrets.get/set/delete/protection`,
   `settings.get/set`, `shell.openExternal`, `files.saveAs`, `plugin.request`,
   `agents.list`, `events.subscribe`, `statusBar.update`, `appearance.read/apply`,
   `workspace.list`, `project.list`, `workspace.open`, `workspace.rename`,
   `terminal.create/read/list/focus/close`, `agent.launch/resume/listSessions`,
   `editor.open/readTypography`, `commands.run`, `project.setHidden`,
   `workspace.create`, `automation.list/create/update/delete`. None of them sets a
   chat or agent-session title.
3. The only rename method is **workspace** rename:
   - `src/shared/plugins/workers/plugin-host-api-workspace-methods.ts:313-322`:
     `'workspace.rename': spec({ summary: "Renames a workspace in Orca's sidebar, as
     renaming it by hand does; the name stays until it is renamed again.", since: 5,
     scope: 'any-workspace', capability: 'workspace:write', mutation: true, surfaces:
     WORKER_ONLY, ... })`.
   - Params are `{ workspaceId: string; name: string }` (`plugin-host-api-workspace-methods.ts:190-197`;
     `docs/reference/plugin-host-api.md:250-256`).
   - Binding: `src/main/plugins/workers/host-api/plugin-host-workspace-method-bindings.ts:158-190`
     calls `folderWorkspace.update` or `worktree.set` (and cancels a pending automatic
     workspace rename). It never touches a chat session's `conversationName`.
   - Capability list `src/shared/plugins/capabilities/plugin-capabilities.ts:16-32`
     has 15 kinds; `workspace:write` is described as "Open and rename your
     workspaces..." (`plugin-capabilities.ts:81-82`). There is no chat/session write
     capability.
4. Chat/session titles are renamed by an **internal runtime RPC**, not exposed to
   plugins:
   - `src/main/runtime/rpc/methods/structured-sessions/conversation/structured-agent-session-rename.ts:1-2`:
     "`agentSession.rename` — the user names a chat. The host saves it as the chat's
     one name, the field Session History, tabs and phones read, and the status feed
     carries it to every client."
   - Same file `:38-42`: method `agentSession.rename`, `permission: 'workspace'`,
     `callers: { phone: 'execution-host', teammate: MEMBER_SCOPED }`; `:61-65` calls
     `host.mutations.setUserConversationName(sessionId, params.name, ...)`.
   - Params (`src/shared/rpc-contract/structured-agent-session/structured-agent-session-rename-params.ts:16-22`):
     `name` (1..4096), optional `legacyAlias`, `expectedName`, `expectedNameSource`.
   - Result (`src/shared/rpc-contract/structured-agent-session/agent-session-rpc-results.ts:134`):
     `{ name: string | null; applied: boolean }`.
   - The `agentSession.*` namespace is not in the plugin host API; the plugin host
     docs say "The raw runtime-RPC registry is never exposed" (`plugin-host-api.ts:32-34`).
5. User-visible chat rename today comes from the session menu / tab rename and from
   the CLI command `orca chat rename` (`src/cli/specs/chat.ts:6-17`,
   `src/cli/agents/chat.ts:12-31` calls `agentSession.rename`).
6. `commands.run`'s `tab.rename` action is **not** a programmatic rename: it runs
   Orca's built-in "Rename active tab" UI action on the active terminal/editor tab
   (`src/renderer/src/app-shell/app-commands/app-command-handlers.ts:201-215` →
   `requestTerminalTabRename(tabId)`; label "Rename active tab" in
   `src/renderer/src/components/settings/shortcuts/keybinding-title-copy.ts:79`). It
   takes no title parameter and needs the person to type.
7. `agent.listSessions` is read-only titles of past agent sessions, since host API
   1.9, capability `history:read`, `mutation: false`
   (`src/shared/plugins/workers/plugin-host-api-agent-history.ts:63-76`;
   `docs/reference/plugin-host-api.md:55,378-384`).
8. `terminal.create` takes an optional `title` only for a new terminal that the
   plugin opens (`plugin-host-api-workspace-methods.ts:199-205`); it is a terminal tab
   title, not an existing chat's title, and `terminal.create` is intended for
   terminals, not chat sessions.

### The CLI loophole (why we did not build on it)

A plugin worker is a Node process and the Orca CLI is first on its `PATH` /
`ORCA_CLI_COMMAND` (`docs/reference/plugin-authoring.md:231-233`). In principle a
worker could spawn `orca chat rename --session <id> --name '<title>'`
(`src/cli/specs/chat.ts:6-17`) and that command would call `agentSession.rename`.

We did **not** ship a plugin around this because:

- It bypasses the plugin capability/consent model; no capability describes it and
  `orca plugin validate` cannot review it as a host method call.
- It marks the chat name as `conversationNameSource: 'user'`
  (`src/main/runtime/agent-session/records/agent-session-record-conversation-name.ts:84-93`),
  which disables Orca's own automatic naming for that chat
  (`src/main/native-chat/conversation-naming/structured-chat-provider-name.ts:75-87`;
  `agent-session-record-command.ts:172-180`).
- It still cannot read the chat context, so it could only be a rename button with a
  title the user typed or a guess from `agent.listSessions` titles (which are often
  the first words of the first message — the problem we set out to fix).
- It is a fragile CLI/UI convention, not a plugin API contract.

---

## 2. Question (b): non-interrupting suggestion surfaces available today

All **[verified in source/docs]**:

| Surface | How a plugin uses it | Non-interrupting? | Limits |
| --- | --- | --- | --- |
| Right-sidebar panel | `contributes.panels` (manifest `plugin-manifest.md:33,62-73`); opens in Orca's right sidebar (`plugin-authoring.md:541-543,633-634`), `sandboxed-ui` execution profile | Yes: a tab in the right sidebar; does not take keyboard focus or block an agent | Not the left sidebar, not an inline comment; the page closes when another tab is picked unless `whenHidden: "keep"` (`plugin-authoring.md:117-126`) |
| Desktop/phone notification | `notifications.show` (`plugin-host-api.md:17,74-80`), capability `notifications:show`, surfaces worker/panel/editor, since 1.0 | Yes: passive OS notification; no action button API | Text only, title max 120 chars, body max 1000; prefixed with the plugin id (`src/main/runtime/push/notifications/runtime-mobile-notification-controller.ts:256-271`); suppressed when the user turned notifications off (`src/main/plugins/runtime/plugin-runtime-binding.ts:99-104`) |
| Status bar item | `contributes.statusBarItems` (`plugin-manifest.md:48,222-234`) + `statusBar.update` (`plugin-host-api.md:33,202-208`), worker only, since 1.2 | Yes: status bar text/tooltip; press runs a plugin command | Desktop only; `text` <= 64 chars, `tooltip` <= 256; lasts until Orca restarts; needs a plugin command id to be clickable |
| Panel-local events | `orca.panels.post(name, data)` from worker; panel `plugin.on(name, ...)` / `plugin.request` (`plugin-authoring.md:277-301`) | Yes: updates only the plugin's own open panels | Only while a panel of this plugin is open; `plugin.request` default timeout 30 s |
| Host events to worker | `contributes.events`: `workspace.created`, `workspace.removed`, `agent.status.changed`, `workspace.changed`, `editor.typography.changed` (`plugin-host-api.md:394-404`; `plugin-manifest.md:35,87-93`) | Yes: passive callbacks; worker stays alive for hooks/events/status bar | `workspace.changed` gives workspace context and terminal titles; `agent.status.changed` gives state, terminalId, sessionId, paneKey; neither carries chat prompt text or the chat's saved title |
| Panel event subscriptions | `events.subscribe` (`plugin-host-api.md:32,194-200`) with the event's read capability | Yes: `orca.on(event, ...)` in panel | Same events/caps as above |
| Commands and keybindings | `contributes.commands` (`plugin-manifest.md:75-85`), `keybindings` | User-triggered only | Command palette / shortcut / menu; a command can run a built-in action (`commands.run`) |
| Hooks | `contributes.hooks`: `terminal.send`, `workspace.create.before/after`, `agent.launch.before`, `agent.prompt.before`, `agent.tool.before/after`, `editor.save.before` (`plugin-host-api.md:406-421`) | Yes: observe/rewrite before an action | `agent.prompt.before` only sees prompts Orca submits (launch, orchestration, issue/task, `orca terminal send`); "A prompt a person submits is never hooked" (`plugin-host-api.md:418`) |
| Left-sidebar card (`sidebarCards`) | Reserved; "must be empty until their format is defined" (`plugin-manifest.md:54,275,284`; `plugin-authoring.md:817`) | N/A | Cannot be used by a plugin today |

There is no toast/banner API, no "inline suggestion on a chat tab" API, and no
clickable action on a `notifications.show` notification. A suggestion today can be
shown in the plugin's right-sidebar panel (with an Apply button once a write method
exists), optionally echoed as a status bar item or desktop notification.

---

## 3. Context access: can a plugin read the chat to make a smart title?

**No.** **[verified in source]**

- `agent.listSessions` `docs/reference/plugin-host-api.md:55`: "never gives the
  conversation or file paths, though a title can be the start of its first message."
  The host projection keeps only title/agent/workspace/branch/times/counts
  (`src/main/plugins/workers/host-api/plugin-agent-history.ts:15-24,79-100`;
  `plugin-host-agent-history-bindings.ts:89-107`).
- `agents.list` returns per-agent `{ terminalId, title, agent, state, ... }` where
  `title` is the terminal/pane title, not a chat transcript
  (`plugin-host-api-panel-methods.ts:94`; `plugin-host-api.md:31,186-192`).
- `workspace.readContext` returns `{ workspaceId, branch, displayName, terminals }`
  only (`plugin-host-api.md:15,58-64`).
- `terminal.read` reads terminal output, not chat transcripts (`plugin-host-api.md:41,266-272`).
- `agent.prompt.before` explicitly excludes prompts a person submits
  (`plugin-host-api.md:418`), which is how people normally start a chat.
- No hook or event delivers a chat prompt. Orca itself reads the first prompt
  internally for its naming runtime (`src/main/runtime/agent-session/naming/structured-chat-naming-runtime.ts:74-83`),
  not through a plugin API.

So even if a write method existed tomorrow, a plugin still could not build a title
from the conversation without a new read/hook surface.

---

## 4. Overlap with Orca's built-in naming

**[verified in source]**

- Native chat auto-naming is **on by default**: `nativeChatAutoName: hostSwitch(true)`
  (`src/shared/settings/host-owned-settings.ts:168`), with a Settings UI
  (`src/renderer/src/components/settings/chat/ChatNamingSetting.tsx:70-94`).
- The naming runtime reads the first prompt, checks for Orca-context openings, and
  generates a name using the user's configured text-generation agent/recipe
  (`structured-chat-naming-runtime.ts:74-79,103+`; `structured-chat-provider-name.ts:75-87`;
  recipe id `conversationName` in `ChatNamingSetting.tsx:119-120`).
- Workspaces also auto-rename from the first agent message in some cases:
  `src/main/agent-hooks/first-work/first-work-workspace-title-rename.ts:14,72`
  (`generateBranchNameFromContext`), and `workspace.rename` cancels that pending
  automatic rename (`plugin-host-workspace-method-bindings.ts:160-174`).
- A manual rename wins: names saved with `conversationNameSource: "user"` are skipped
  by automatic naming (`structured-chat-provider-name.ts:75-87`) and by the
  name-if-current record command (`agent-session-record-command.ts:172-180`); the
  `legacy-alias` write refuses to replace a user's name
  (`agent-session-record-conversation-name.ts:66-70`).

This matters for the proposal: the gap is not "Orca has no smart titles"; it is
"plugins cannot take part in or add to chat titling, and cannot set chat titles."

---

## 5. Validation and runtime limits on this machine

**[verified locally]**

- `orca plugin validate .` in a folder with no manifest exits 1 and prints:
  `… has no orca-plugin.json or orca-catalog.json` (verbatim output in `VALIDATE.txt`).
- `orca plugin list --json` exits 1 with
  `{"ok": false, "error": {"code": "runtime_error", "message": "Plugin service is not available on this runtime"}}`.
- `orca plugin validate` is offline and never runs plugin code
  (`orca plugin validate --help`; `docs/reference/plugin-authoring.md:718-735`).
- `orca plugin check`, `orca plugin test` and `orca plugin dev load` were not run:
  they need an Orca desktop host or plugin worker service; on this headless runtime
  that service is absent (`plugin list` above). Nothing was loaded in a real desktop
  Orca. **[not verified]**

Commands a user would run on desktop Orca once a plugin exists (per
`docs/reference/plugin-authoring.md:508-535,649-663,698-735`):

1. `orca plugin validate <plugin-dir>` — should exit 0 and print a valid result
   (warnings allowed, e.g. deprecated `publisher`); exit 2 means `plugin_invalid`.
2. `orca plugin dev load <plugin-dir>` — without approval, should exit 3 and print
   `approval_required` plus the `--approve <fingerprint>` command; re-run with
   `--approve <fingerprint>` from a terminal and answer `y`, or load with
   `orca plugin dev watch <plugin-dir>`. Then Orca lists it under development folders.
3. `orca plugin check <plugin-dir>` — should render each components panel once and
   print per-panel results and any static host-call issues; exits 0 when ok.
4. `orca plugin open <plugin-key> --panel <id>` — should open the plugin panel in
   Orca's right sidebar; `orca plugin shot <plugin-key>` should save a PNG of it.
5. `orca plugin dev emit <plugin-dir> workspace.changed --data '{...}'` — should
   print `{ pluginKey, event, delivered: { worker, panels } }` after the worker and
   open panels receive it.

Their exact success text can vary by release; only the exit codes are stable per
`docs/reference/plugin-authoring.md:732-735,846-847`.

---

## 6. Listing requirements checked (so the next step is ready)

**[verified in docs]**

- Repo owner is the publisher; leave `publisher` out; manifest id must not start with
  `orca-` and must not be `orca`-prefixed; `engines.orca` >= 1.4.246 without
  `publisher` (`plugin-manifest.md:18`; `plugin-catalog.md:123-126`;
  `plugin-authoring.md:28-45`).
- Listing steps for a real plugin: validate passes, commit + push, push a version tag
  `vX.Y.Z`, add GitHub topic `orca-plugin`, check
  `https://orca.dev/plugins/<owner>/<repo>` (`plugin-authoring.md:737-744`).
- Directory/listing policy: free, no paywalls, no tracking, no impersonation, safe
  code (`plugin-listing-policy.md:7-35`).
- Planned/reserved points: `sidebarCards` must be `[]` until defined
  (`plugin-manifest.md:54,275,284`).

---

## 7. Verdict

- A chat-title-setting plugin is **not possible** on Host API 1.11 without either an
  unsupported CLI shell-out or a core change. We chose to stop rather than ship a
  fake or a hack.
- The smallest missing piece is a guarded writer for chat titles
  (`agentSession.rename` already exists internally). The missing piece for "smart"
  titles from real context is a narrow, consent-gated read of the chat's first prompt
  or a plugin hook into Orca's existing naming generator. See [PROPOSAL.md](PROPOSAL.md).
- Until a maintainer decides, the useful work is: publish this note, ask for the
  small API addition, and keep the plugin design ready (`alialsabe.smart-titles`,
  manifest id `smart-titles`, offline heuristic default, optional user-supplied LLM
  setting, never overwrite a hand-set title).