# Core-change proposal: let plugins set and read chat titles (Host API 1.12)

Date: 2026-12-29. Upstream: `stablyai/orca` at `50ec9b0253b38adff279c4fa2043d477b55c25ba`.
This is a written proposal only; no PR was opened for it (per owner instruction).

## Why

`agentSession.rename` already exists inside Orca and does the hard part: it stores a
chat's one name in the session record, surfaces it in tabs, Session History and
phones, and marks it as named by a person so automatic naming leaves it alone
(`src/main/runtime/rpc/methods/structured-sessions/conversation/structured-agent-session-rename.ts:1-2,38-70`;
`src/main/runtime/agent-session/records/agent-session-record-conversation-name.ts:84-93`).
Plugins cannot call it. Host API 1 is additive only
(`docs/reference/plugin-host-api.md:445-449`), so this is a small additive method plus
one capability, not a breaking change.

The goal (smart chat titles from real context, quiet rename suggestion on topic
change) needs two abilities:

1. **Write** a chat title safely (this proposal's small, required piece).
2. **Read** enough context to generate the title (a second, privacy-sensitive piece;
   see §5).

## Change A — capability `agent:write`

New capability kind in `src/shared/plugins/capabilities/plugin-capabilities.ts`:

- Add `'agent:write'` to `PLUGIN_CAPABILITY_KINDS` (lines 16-32).
- Add `PLUGIN_CAPABILITY_SINCE['agent:write'] = PLUGIN_HOST_API_1_12_SINCE`.
- Consent copy in `PLUGIN_CAPABILITY_DESCRIPTIONS` (lines 78-111):
  `'Rename your chats; a chat title you set by hand is never replaced.'`

Why a new capability: no existing capability covers writing a chat/session.
`workspace:write` is scoped to sidebar workspaces
(`plugin-capabilities.ts:81-82`), and `agent:read` is "Get notified when agent status
changes" (`plugin-capabilities.ts:83`). The capability gate, manifest enum and docs
are generated from this one list, so adding it there covers both manifest and SDK.

## Change B — host method `agent.renameSession` (host API 1.12)

### Signature

```ts
// src/shared/plugins/workers/plugin-host-api-agent-titles.ts (new file)
export const PLUGIN_AGENT_TITLE_NAME_MAX = AGENT_SESSION_CONVERSATION_NAME_MAX_LENGTH // 200

const agentRenameSessionParams = lazyZodSchema(() =>
  z.strictObject({
    /** Same id schema `agent.resume` and `agent.listSessions` use. */
    sessionId: pluginAgentSessionIdSchema,
    /** Trimmed and normalized by the host; 1..200 after normalization. */
    name: z.string().min(1).max(PLUGIN_AGENT_TITLE_NAME_MAX),
    /**
     * Optional optimistic guard: if given and the chat's current name differs, the
     * call changes nothing and fails with `conflict`. Recommended for retries and
     * for a suggestion the person accepted.
     */
    expectedName: z.string().max(PLUGIN_AGENT_TITLE_NAME_MAX).nullable().optional()
  })
)

const agentRenameSessionResult = lazyZodSchema(() =>
  z.object({
    name: z.string().max(PLUGIN_AGENT_TITLE_NAME_MAX).nullable(),
    applied: z.boolean(),
    /** Present when applied is false: the chat was named by hand. */
    reason: z.enum(['user-named']).optional()
  })
)

export const PLUGIN_AGENT_TITLE_API = {
  'agent.renameSession': spec({
    summary:
      "Renames a chat session in its tab, sidebar, Session History and paired phones, as renaming it by hand does. A chat whose title a person set is never changed; returns applied: false with reason 'user-named'.",
    since: 12,
    scope: 'any-workspace',
    capability: 'agent:write',
    mutation: true,
    surfaces: WORKER_ONLY,
    params: agentRenameSessionParams,
    result: agentRenameSessionResult
  })
}
```

- Method name is a suggestion; `chat.rename` or `agent.setSessionTitle` would also
  fit. `agent.renameSession` matches the internal RPC's intent. It is **worker only**
  (same as `workspace.rename`), so a sandboxed panel asks its own worker through
  `plugin.request`.
- Since minor: `12` is the next minor after the current 1.11
  (`docs/reference/plugin-host-api.md:5,453-466`). Add
  `src/shared/plugins/workers/plugin-host-api-1-12.ts` exporting
  `PLUGIN_HOST_API_1_12_SINCE = '<the release that ships it>'` following
  `plugin-host-api-1-11.ts:1-3`, and append it to `PLUGIN_HOST_API_MINOR_SINCE` in
  `src/shared/plugins/workers/plugin-host-api-releases.ts:20-33`.

### Files a maintainer would touch

| File | Change |
| --- | --- |
| `src/shared/plugins/capabilities/plugin-capabilities.ts` | Change A (`agent:write` kind, since, consent copy) |
| `src/shared/plugins/workers/plugin-host-api-agent-titles.ts` (new) | params/result schemas and `spec` above |
| `src/shared/plugins/workers/plugin-host-api.ts` | import and spread `PLUGIN_AGENT_TITLE_API` at line 121-290 (next to `...PLUGIN_WORKER_ACTIONS_API`) |
| `src/shared/plugins/workers/plugin-host-api-1-12.ts` (new) + `plugin-host-api-releases.ts` | release floor for minor 12 |
| `src/main/runtime/rpc/methods/structured-sessions/conversation/structured-agent-session-rename.ts` | extract the session-id/host resolution and the `setUserConversationName` call into a shared helper (or export a `renameChatForPlugin` helper) so the RPC and the plugin binding share one path |
| `src/main/plugins/workers/host-api/plugin-host-agent-title-bindings.ts` (new) | handler for `agent.renameSession` |
| `src/main/plugins/workers/host-api/plugin-host-method-bindings.ts` | spread the new handlers at line 284 (next to `...PLUGIN_AGENT_HISTORY_HANDLERS`) |
| `src/main/plugins/workers/host-api/plugin-agent-history.ts` + `plugin-host-agent-history-bindings.ts` + `src/shared/plugins/workers/plugin-host-api-agent-history.ts` | optional §4 read field (`titleSource`) |
| generated: `docs/reference/plugin-host-api.md`, `docs/reference/plugin-manifest.md`, `docs/schemas/plugins/orca-plugin.v2.schema.json`, `plugin-host-typings` (`resources/plugins/types/orca-host.d.ts`), `plugin-host-api-reference-doc.ts` output | run `pnpm generate:plugin-schemas` (do not hand-edit) |
| tests: `src/main/plugins/workers/host-api/*.test.ts` (new `plugin-host-agent-title-bindings.test.ts`), `src/shared/plugins/**` schema/spec tests, `src/main/plugins/plugin-service*.test.ts` method-list fixtures | cover happy path, user-named refusal, expectedName conflict, unknown session |

### Handler behavior (reuses existing rename path)

```
handler(params, ctx):
  sessionId = resolve live session id through the same `readAgentSessionRecordStore()`
              + `lineageLiveSession` step as the RPC (structured-agent-session-rename.ts:45-50)
  host = requireRenameStructuredHost(ctx, sessionId)   // same gate as the RPC (line 63)
  record = store.getConversation/record(sessionId)
  if (record.conversationNameSource === 'user')        // hand-set title
      return { name: record.conversationName ?? null, applied: false, reason: 'user-named' }
  if (params.expectedName !== undefined && (record.conversationName ?? null) !== params.expectedName)
      throw PluginHostCallError('conflict', 'the chat title changed since it was read')
  result = host.mutations.setUserConversationName(sessionId, params.name, 'rename')
  return { name: result.name, applied: result.applied }
```

Notes:

- Refusing when `conversationNameSource === 'user'` is the single rule that satisfies
  "never auto-rename a title the user set by hand." The plugin cannot opt in; if the
  person wants a suggestion from a plugin, they click Apply and the plugin still
  cannot replace a hand-typed name. (If maintainers prefer, a separate
  `overrideUserNamed: true` param could be added later as an additive change.)
- The write lands as `setUserConversationName(..., 'rename')`, so it gets the same
  normalization (`normalizeAgentSessionConversationName`, 200-char cap,
  `src/shared/agent-session/conversation-naming/agent-session-conversation-name.ts:6,20-45`),
  the same live tab/history/phone publication, and the same protection from later
  automatic naming (source `'user'`). Mutation is audit-logged as
  `plugin:<publisher>.<id>` automatically (`plugin-host-api.md:7`).
- The `agent.renameSession` write marks the chat as user-named. A second plugin call
  is therefore refused too; that is deliberate and safe, at the cost of not letting
  a plugin iterate on its own title. If maintainers want plugins to update their own
  title, a `conversationNameSource: 'plugin'` value would be needed (touches
  `agent-session-record.ts:163`, `agent-session-conversation-name.ts:76-78`,
  `agent-session-record-command.ts:174` and the shown-name helpers); we suggest not
  doing that in the first patch.

## Change C (optional, small) — read the current title source

A plugin must know whether the title is hand-set before offering a suggestion.
Cheapest additive change: add one optional field to `agent.listSessions` rows
(`src/shared/plugins/workers/plugin-host-api-agent-history.ts:30-53`):

- `titleSource: 'user' | 'auto'` (nullable when unknown), with
  `extendedSince: { titleSource: 12 }` on the spec.
- Compute it in `plugin-host-agent-history-bindings.ts:89-107` (`publicSession`)
  or in the handler loop at `:110-140` from the live record store:
  `readAgentSessionRecordStore()?.getConversation(sessionId)?.conversationNameSource === 'user' ? 'user' : 'auto'`.
  (`aiVault.listSessions` rows already carry `conversationName` for Orca chats —
  `src/main/ai-vault/structured-sessions/history-row-ownership-lookup.ts:149` — so
  the alternative is to project the source there. Either way it is one field.)

## §5. Read side for "titles from real context" — maintainer decision needed

The write method alone lets a plugin rename a chat (e.g. from a right-sidebar panel
or a command) but not generate a title from the conversation. A plugin has no way to
read chat prompts today: `agent.listSessions` "never gives the conversation or file
paths" (`docs/reference/plugin-host-api.md:55,380`;
`plugin-agent-history.ts:15-24`), and `agent.prompt.before` explicitly excludes
prompts a person submits (`plugin-host-api.md:418`); Orca reads the first prompt
internally in `structured-chat-naming-runtime.ts:74-83`.

Two possible small additions, both requiring a privacy decision by a maintainer:

**Option 1 — title-generator hook into Orca's existing naming (preferred).**
- `contributes.hooks` gains `agent.conversationName.before` (or a new
  `agent.title.suggest`).
- Event: `{ sessionId: string; workspaceId: string | null; agent: string;
  firstPrompt: string /* <= 2000 chars, normalized */; messageIndex: number }`;
  `next` may change `{ title: string }`; returning nothing passes.
- Orca's naming runtime (`structured-chat-naming-runtime.ts:103+`) calls the hook
  chain before its built-in generator, and uses the returned title through the
  existing `compareAndSetConversationName` path (which already skips a user-named
  chat). This keeps prompt text inside Orca's own naming flow and makes a community
  offline heuristic (or an opt-in user-configured LLM) a drop-in replacement.
- Capability: hooks take no capability today. Reading prompt text is new
  exposure, so either gate this hook on a new `chat:read` capability in the hook
  spec/consent copy, or keep the payload to a short bounded preview.

**Option 2 — observe prompts as an event.**
- New worker event `chat.prompt.submitted` in `contributes.events` with
  `{ workspaceId, sessionId, agent, messageIndex, text /* <= 2000 chars */ }`,
  capability `chat:read`, emitted from the structured-chat send path for chat
  prompts (including person-typed ones). This also enables "topic changed later"
  suggestions on every turn; it is the bigger privacy change and should ship only
  with explicit consent copy, a bounded preview and an off switch.

If maintainers prefer neither, the honest fallback is: plugins can rename chats (with
Change B) but cannot make context-based smart titles; Orca's built-in
`nativeChatAutoName` + `conversationName` recipe remains the only smart titling
path.

## Size and tests

- Changes A + B + C: about 100–150 lines of source plus tests, one generated-docs
  refresh. One small PR.
- Regression tests (repro-first per fleet protocol): a test that **fails on `main`**
  (`agent.renameSession` is `unknown_method`; `titleSource` absent) and **passes after**:
  1. rename applies for a host-chosen title and is visible through
     `agent.listSessions` / record store;
  2. rename is refused with `reason: 'user-named'` after a hand rename
     (`setUserConversationName(..., 'rename')`);
  3. `expectedName` mismatch throws `conflict` and changes nothing;
  4. unknown session fails with `action_failed`;
  5. validation (`orca plugin validate`) warns a plugin calling the proposed method
     until it is frozen, per `docs/reference/plugin-authoring.md:718-730`.

## What the plugin would be once this lands (kept ready, not shipped)

- Repo `github.com/alialsabe/orca-smart-titles`, publisher `alialsabe`, manifest id
  `smart-titles` (no `orca-` prefix, no `publisher` field, `engines.orca` >= the
  release floor of the method used), execution `trusted-worker`, capabilities
  `agent:read`, `agent:write`, `storage:own`, `settings:own` (plus the read
  capability if §5 lands).
- Right-sidebar panel shows the current chat title and a suggestion, with Apply /
  Dismiss buttons; a status bar item can show one pending suggestion; a desktop
  notification is off by default. Nothing blocks a prompt or steals focus.
- Title generation: default offline heuristic (no network, no keys); optional LLM
  path only as a user-filled setting (never a key read from the machine), no paid
  calls.
- Never writes over a `titleSource: 'user'` title; all writes pass `expectedName`.