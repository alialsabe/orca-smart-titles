# Draft post: "Orca can rename a workspace from a plugin — its chats it cannot"

Angle for an open-source write-up (not published anywhere yet).

## Hook

We set out to build a small Orca plugin that gives chats real titles from their
content and quietly suggests a rename when the topic drifts. After reading the
plugin source at commit `50ec9b0`, the honest result is: Orca's plugin API 1.11 lets
a plugin rename a *workspace* (`workspace.rename`, `workspace:write`, host API 1.5),
but has no method, capability or minor for renaming a *chat or agent session*. The
runtime RPC that does it, `agentSession.rename`, is internal. There is also no
plugin way to read the prompt text, because `agent.listSessions` deliberately never
returns the conversation and `agent.prompt.before` never fires for prompts a person
types.

So instead of shipping a plugin that only looks like it renames, we published the
research and a small core change that would unlock it.

## The interesting details

- Orca already auto-names native chats from the first prompt by default
  (`nativeChatAutoName: true`) and auto-names workspaces from the first agent
  message. The missing piece is plugin access, not the feature idea.
- Manual titles are protected in the record layer: a name saved as
  `conversationNameSource: "user"` is skipped by every automatic namer. That makes a
  "never overwrite a hand-set title" rule easy to enforce at the API boundary.
- The internal rename path already has optimistic concurrency (`expectedName`) and
  refuses stale writes. Exposing it as a worker-only host method with a new
  `agent:write` capability is about 100–150 lines including tests.
- A left-sidebar comment is not possible today either: `sidebarCards` is reserved
  and must stay `[]`; the right-sidebar panel plus status bar / notification are the
  quiet surfaces a plugin actually has.

## Call to action

- Read `FEASIBILITY.md` and `PROPOSAL.md` in `alialsabe/orca-smart-titles`.
- If you maintain Orca: would you accept `agent.renameSession` + `agent:write`, and
  which read surface (hook into the existing naming generator vs. bounded prompt
  event) fits your privacy rules?
- If you build plugins: share what you would do with a supported chat rename method.

## Tone notes

Plain language, quote the actual `file:line` from upstream, link the repo and the
pinned commit, invite maintainer feedback instead of demanding a feature. No PR was
opened; this is a proposal for discussion.