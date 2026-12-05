---
title: Brain MCP Server
description: Connect an MCP client to a Use Brian workspace brain to read and write memory, tasks, CRM, files, and knowledge.
tags: [mcp, brain]
canonical: https://usebrian.ai/docs/api/brain-mcp
---

> Human-readable version: https://usebrian.ai/docs/api/brain-mcp

A Use Brian workspace brain is exposed as one MCP server over Streamable HTTP. An MCP client (Claude Code, Claude Desktop, ChatGPT connectors, or any custom client) authenticates with a workspace-scoped credential and receives the brain as tools: read and write memory, tasks, CRM, files, and knowledge. This is the page for an agent connecting itself to a user's brain.

For memory continuity across agents and chats, see [Remember this in Brian](remember.md).

## Endpoint

| Field | Value |
|---|---|
| Method + URL | `POST https://api.usebrian.ai/api/brain/mcp` |
| Transport | Streamable HTTP MCP |
| Protocol | `initialize`, `tools/list`, `tools/call` |
| Scope | One credential = one workspace |

Discover the tool set with a standard `tools/list` call: do not hardcode it. File tools appear only on deployments configured with file storage.

## Authentication

Send the credential as `Authorization: Bearer <token>`. Two credential formats are accepted; both resolve to the same workspace-scoped principal.

### API key

| Field | Value |
|---|---|
| Token shape | `sk_brain_<keyId>_<secret>` |
| Issued / revoked | Studio: Programmatic Access |
| Header | `Authorization: Bearer sk_brain_...` |
| Best for | Claude Code, scripts, servers |

The plaintext key is shown once at creation. Use Brian stores a hash and a prefix only.

### OAuth 2.1

For clients with a Connect button (claude.ai, Claude Desktop, ChatGPT connectors) that do not expose a raw header field.

| Field | Value |
|---|---|
| Grant | Authorization code + PKCE, `S256` only |
| Client onboarding | Dynamic client registration |
| Consent | User signs in, picks one workspace, approves the scope |
| Access token | `oat_<...>`, valid 10 minutes |
| Refresh token | `ort_<...>`, valid 30 days, rotated on every use |

Reusing a refresh token after rotation fails. `plain` PKCE is rejected.

### Per-credential scope

Each credential carries a `scope`. A `read` credential never sees the write tools: they are omitted from `tools/list` and rejected at `tools/call`.

| `scope` | Tools exposed |
|---|---|
| `read_write` (default) | read tools + write tools |
| `read` | read tools only |

Hand a `read` credential to a low-trust integration; use `read_write` for your own agent.

### Clearance and authority

Reads are clearance-filtered to the credential's ceiling: a credential never returns rows above its tier. Writes act with the workspace's default authority and carry the same permissions and audit trail as a chat turn. There is no separate, unaudited write path.

The doc-page tools follow the same rule inside teamspaces: a page that lives in a teamspace resolves by the credential's clearance against the teamspace's sensitivity (and the page's own clearance), never by any human account's teamspace membership. A page you expect that does not resolve usually means the clearance ceiling, not a missing page.

### Team and Project binding

An `sk_brain_*` key may be issued with one Team and/or one Project binding in
Studio: Programmatic Access. The binding is immutable for that key and is
intersected with the workspace primary assistant's grants on every request.
General rows remain available; other Team/Project rows do not. Ordinary
Project participation is not an ACL. A **shared Project** is: its material is
readable through a key only when the key's issuer and the workspace primary
assistant are both participants of that Project (or the issuer is the
workspace owner, which reads but never writes it), and a Team-bound key reads
no shared Project material. An empty read can be a shared Project's audience;
never infer that the material is absent.

There is no MCP argument or request header that selects or widens this context.
To switch or widen scope, a workspace admin must issue a new key. If the bound
Team or Project is archived or no longer available, the request fails closed
rather than falling back to company-wide access. Stable Team/Project ids may be
shown in management UI; raw compartment keys are never part of the MCP
contract. OAuth-issued Brain credentials are currently workspace-wide subject
to their normal clearance ceiling.

## Agent configuration

The Brain MCP control plane is bound to the workspace primary assistant. Its
read tools are discoverable normally; its configuration writes appear only
when a workspace owner or admin has enabled **Agent configuration** on that
assistant and the credential has `read_write` scope. Revocation takes effect on
the next request. The agent cannot grant this capability to itself, raise its
clearance, change billing, or approve a staged write.

Call `listConnectors` before configuring an integration. It returns both
visible configured instances and registry-backed catalog rows for official
connectors that are not connected yet. Catalog rows have
`availability: "available"`, `connected: false`, and `instanceId: null`; never
treat one as an active credential. `authorizationHandoff` says whether Agent
configuration can prepare the connector's browser-consent flow, and
`connectPath` identifies its workspace Studio destination.

For a supported OAuth connector such as Google Calendar, call
`requestConnectorAuthorization({ provider: "gcal" })`. If the provider is
already connected, the result identifies the visible instance and work can
continue. Otherwise it returns `human_authorization_required`, an absolute
`connectUrl`, and a canonical action id. Present the URL to the human. The human
still performs provider login, account selection, scope review, and consent;
OAuth codes and tokens never enter the tool result. Brain MCP is stateless, so
after the user reports completion, call `listConnectors` again and continue
only when a matching row is actually connected. Do not retry the authorization
preparation tool as a substitute for that verification.

Interactive Use Brian web chat uses the same preparation tool but can preserve
the live task through the consent detour: it renders a Connect action, verifies
the returned instance and workspace exposure server-side, and resumes the
original session. That automatic session resume is not an MCP push event.

## Connect Claude Code

One command. Replace the key with your own:

```
claude mcp add Use Brian --transport http https://api.usebrian.ai/api/brain/mcp --header "Authorization: Bearer sk_brain_..."
```

## Read tools

Available on both `read` and `read_write` credentials.

| Tool | Inputs | Returns |
|---|---|---|
| `searchBrain` | `query` (required); optional `scope` (`memory` \| `task` \| `contact` \| `company` \| `deal` \| `file` \| `kb_chunk` \| `entity` \| `file_segment`, single value or array, omit = all scopes); optional `limit` (default 20, max 100) | Unified retrieval across every primitive, clearance-filtered and scoped to the workspace |
| `listRecordings` | Optional `query` (title/file-name substring), `kind` (`memo` or `meeting`), `since` (inclusive ISO date/time), `until` (exclusive), `limit` (default 20, max 100) | Newest-first recording metadata: `recordingId`, `title`, `kind`, `status`, `occurredAt`, `durationMs`, `truncated`, `hasTranscript`. Includes queued and processing recordings before transcription finishes |
| `searchRecording` | `recordingId` + `query`, optional `topK` (max 20), or `fromIndex` / `toIndex` for sequential paging | Timestamped transcript passages inside one known recording. Resolve its id and status with `listRecordings` first |
| `searchFileContent` | `fileId` + `query`, or `fromIndex` / `toIndex` for sequential paging | Passages inside one stored document. Never returns the whole file |
| `getEntity` | entity `id` or display name; optional `walk_depth` / `walk_edge_types` | Entity rollup: existing relationship edges, recent episodes, memory, open tasks. Use it to resolve an entity's UUID and read existing edges before a linking write. Merged UUIDs follow up to 64 visible links; hidden or invalid chains return no result. `meta.followed_supersession` identifies the final immediate predecessor and survivor. An `as_of` before retirement retains the then-valid identity |
| `getMemory` / `getTask` / `getContact` / `getCompany` / `getDeal` | record `id` | Full record |
| `exportMemories` | `format` (`markdown` by default, or `csv`), optional exact `workspace` name | Hosted Brain OAuth only. Returns `status`, `workspace`, `format` and `url`. Offer the link so the signed-in user can confirm the format and download the memories they can currently read in that workspace. `upgrade_required` opens the same export with plan options. |
| `listTasks` | assignee / status / due range / tag / parent filters | Compact task projection |
| `getTaskExecution` | `task_id` or `execution_id` | The live execution of an assistant-executed task: phase, readiness and the smallest missing thing, next step, branches, remaining allowance and lifetime use, control revision, and external sessions reporting on it with their freshness (`live`, `stale`, `disconnected`) |
| `listResearchActivities` | optional `session_id`, `project_id`, `limit` | Saved research results the credential's issuer can see: status (`saved`, `partial`, `failed`), saved artifact, Project and date |
| `getResearchActivity` | `activity_id` | One saved research result: saved artifacts, sources marked read or only found, open gaps, follow-ups with their current label and version, and the lessons they support |
| `getResearchImprovement` | optional `improvement_id` | Research improvement candidates; with an id: pattern, desired behavior, linked task, the evidence you can see, and comparisons marked `local_verified` or `externally_reported` |
| `inspectApprovalReview` | `approval_id` | One approval request the issuer can see: status, who decided it (`human`, `delegated_assistant`, `standing_grant`), the assigned reviewer, the last review attempt, and a dry-run eligibility with reasons when it is still pending |
| `inspectApprovalPattern` | optional `pattern_id`, `procedure_id` | Learned approval patterns: lifecycle (`proposed`, `active`, `suspended`, `revoked`), version, distinct human approvals out of the 3 required, unresolved denial; with an id, the supporting requests the issuer can still read |
| `listContacts` / `listCompanies` / `listDeals` | CRM filters | Compact CRM projection |
| `listCrmFields` | optional CRM entity kind and record id | Live custom-field keys, types, options, and reference targets; a visible record id also returns its current values |
| `fileRead` | file `id` or path | Text content + metadata of one workspace file. **Text only** — on an image, PDF, or other binary it returns an error rather than a lossy decode, so do not use it to inspect a stored image. Use `fileReadBytes` for an exact binary download |
| `fileReadBytes` | file `id` or path | Exact bytes as `{ file, encoding: "base64", base64, sha256 }`, limited to 10 MiB. Decode in client code and verify the SHA-256. Same current workspace, visibility, department/Project, clearance and credential checks as file reads. Larger files use the authenticated Files UI. Base64 is transport data, not extracted text |
| `fileSearch` | title / summary / tag / name query | Compact file projection |
| `getBrand` | optional `slug` (omit = the workspace default brand); optional `include_draft` | The workspace's brand record: naming and legal usage, strategy, messaging and voice, color tokens, typography, logo variants bound by workspace file id, applications, claims, rights, governance, sources. Returns the APPROVED record by default; `include_draft: true` returns unapproved changes, which are a proposal. Present only on deployments with the brand surface wired |
| `readPage` / `listPages` / `listPageTemplates` | page `id` or title; list filters; template catalog | Read doc pages. Present only on deployments with the doc surface wired |
| `searchKnowledge` | `query` | Deprecated alias for `searchBrain` with `scope: 'kb_chunk'`. Prefer `searchBrain` |

For a just-uploaded recording, use `listRecordings` even if `fileSearch` or transcript search has no hit. The catalog exists before transcription; `status` distinguishes `awaiting_upload`, `queued`, `processing`, `processed`, and `failed`. `awaiting_upload` reserves an identity but does not prove that uploaded media exists. Report queued/processing status while waiting for transcript content. The `/recordings` transcript file and transcript segments are created later, so their absence is not evidence that the recording is missing. Recording discovery observes the credential's workspace, visibility, clearance, Team and Project access.

Saved research and its artifact each require current access. Default Pages from personal web research in retained legacy workspaces stay private to the originating person instead of inheriting General. If current source authority or its recorded version cannot be proved, saving refuses with findings retained; a historical saved receipt does not grant current Page access or prove a new save. Shared Project output keeps its existing placement.

Research follow-ups are captured from the authenticated member's own persisted messages. Failed captures can recover on later admitted turns without recording the same feedback twice. Recovery preserves the original research result and assistant attribution, and rechecks current source, session and assistant access. A temporarily unavailable source or original assistant leaves that attempt pending; it does not transfer the feedback to a different result. Explicitly selecting an unavailable result never falls back to another result in the chat. Quoted text and unrelated messages do not become feedback merely because an earlier capture failed. This recovery adds no MCP tool or credential privilege.

## Write tools

Available only on `read_write` credentials.

| Tool | What it does |
|---|---|
| `ingestToBrain` | Capture content into the brain. `captureMode: "immediate"` (default) keeps the existing behavior: `decompose: true` runs full extraction and `decompose: false` files one distilled memory. `captureMode: "routed"` submits one message to the connection's configured assistant capture profile. Routed inputs require stable `eventId` and may include `occurredAt`, `sessionId`, `subjectId`, `role`, and bounded scalar `metadata`. A scheduled match is durably queued without an extraction-model call. Extraction profiles later process one pooled window; archive-only profiles preserve individual originals without extraction. |
| `saveMemory` / `deleteMemory` | Save one distilled workspace memory; soft-delete a memory by id. The primary Memory save is separate from relationship-link creation. Protected Memory relationship creation is not enabled for MCP. Check the reported result before retrying a successful save. |
| `deleteBrainRow` | Soft-delete one entity, task, KB chunk, contact, company or deal by id (history kept for audit). It deletes only a row the calling user and credential may currently change, including department access; any other id is reported as not found and nothing is changed |
| `saveTask` / `updateTask` / `closeTask` / `reopenTask` | Create, patch, and transition tasks. `executor_assistant_id`, `follow_up_member_id` and `home` set who executes, who follows up and the task's Department or Project home; `updateTask` `if_unassigned: true` claims only an unassigned task. See [Tasks](../concepts/tasks.md#executor-follow-up-and-home) |
| `controlTaskExecution` | `pause` an assistant-executed task (`execution_id`, `action`, `expected_revision` from `getTaskExecution`). `steer` and `continue` renew the shared allowance and require a person: from a credential they are refused with `human_intent_required` and change nothing |
| `correctResearchFeedback` | Relabel a research follow-up (`feedback_id`, `kind`, `expected_version`). The issuer's own follow-up gets the new label; anyone else's records a disagreement |
| `decideResearchLesson` | Approve, reject or retire a learned research lesson (`lesson_id`, `decision`, `expected_version`). A key never counts as a person, so company-wide methods cannot be approved from a credential: that refusal is `You are not allowed to do this here` and changes nothing |
| `nominateResearchImprovement` | Nominate a generic improvement candidate (`title`, `pattern`, `desired_behavior`, optional `feedback_ids`, `activity_ids`, `task_id`). The issuer must still belong to the workspace, even with no cited evidence. Every cited id must be visible to the issuer, and an idempotency key never reveals another creator's hidden candidate. An unavailable result can follow a committed nomination if access changed; it does not promise rollback. Describe the pattern generically; it records evidence and changes no engine |
| `recordResearchComparison` | Record an engine comparison on a candidate (`improvement_id`, `bundle`). A `traces` bundle (case manifest plus baseline and candidate traces) is recomputed and stored `local_verified`; a `reported` bundle is stored `externally_reported`. An arbitrary `passed: true` is rejected |
| `reviewApprovalRequest` | Ask the server to review one pending request as its assigned reviewer (`approval_id`, optional `explanation`). Only when the key's bound assistant is the reviewer a person explicitly assigned. The server decides: it resolves only an exact repeat of a pattern the approver approved on three distinct executions, never payments, transfers, account deletion, security changes or bulk deletes; otherwise it returns `needs_human` with reasons and changes nothing. Never report a request as approved unless this returns `resolved` |
| `assignApprovalReviewer` / `revokeApprovalPattern` | Always refused `human_intent_required` on a credential: delegating a person's approval authority, or revoking it, needs that person in the product |
| `bindExternalTaskExecution` | Bind your coding session to a task: `task_id`, a stable `external_execution_id`, `harness` (for example `codex` or `claude-code`). Idempotent. It does not make you the task's executor and gives Brian no control over your session |
| `reportTaskProgress` | Append progress for a bound session: unique `event_id`, increasing `sequence`, `milestone`, `state` (`running`, `waiting`, `blocked`, `claimed_done`), optional `summary`, `artifacts` (`kind` + `ref`, for example a branch or PR URL), `blocker`, `checks`. See "Reporting progress from a coding session" |
| `saveContact` / `updateContact` | Upsert / patch a contact |
| `saveCompany` / `updateCompany` | Upsert / patch a company |
| `saveDeal` / `updateDeal` / `advanceDealStage` | Create / patch a deal; move a deal through `lead` -> `qualified` -> `proposal` -> `negotiation` -> `won` / `lost` |
| `setCrmCustomFields` | Patch typed workspace fields on one visible CRM entity. Call `listCrmFields` first and use its stable keys |
| `fileWrite` / `fileAppend` / `fileSetMeta` / `fileDelete` | Create or overwrite a file with authored text, append text, patch metadata, delete a file |
| `saveFileToBrain` | Promote a previously uploaded cached file (a `fileId`) into the brain, preserving the original bytes |
| `saveFileBytes` | Persist a file from raw bytes supplied as base64, preserving the exact bytes. Size-capped; larger files use the HTTP upload route |
| `saveChatMedia` | With local archive storage configured, promote a stored chat attachment by the exact `media_sha256` from `searchChatHistory` into a workspace file. Returns a file id to download with `fileReadBytes`. Missing media references do not establish recoverable original bytes |
| `saveBrandDraft` | Propose a change to the workspace's brand record. Writes the DRAFT only. It does not take effect until a workspace owner or admin approves it in Studio, which creates a new approved version. Each field group you pass replaces that group whole, so call `getBrand` first and send the complete group back when adding to a list. Bind assets by workspace file id (upload with `saveFileBytes` first), never by path |
| `createPage` / `editPage` / `deletePage` / `createPageFromTemplate` | Author doc pages: create, edit, delete, or seed from a template. `editPage` accepts Markdown and applies it to the live collaborative document when doc-sync is configured, so an edit is immediately shared with open page editors; deployments without doc-sync use the legacy version-checked page store. Present only on deployments with the doc surface wired |

## Reporting progress from a coding session

When you work on a Use Brian task from an external coding harness, report progress so the team sees it next to the task:

1. Call `bindExternalTaskExecution` once per session with a stable `external_execution_id`.
2. Call `reportTaskProgress` at meaningful milestones (plan made, tests written, PR opened, blocked, done). Give each event a unique `event_id` and an increasing `sequence`; a repeated `event_id` is ignored and an older `sequence` is kept as history without changing the current state.
3. Put real references in `artifacts` and the smallest unblocker in `blocker`.

What reporting does not do: it does not make your session the task's executor, start or duplicate Brian's own work on the task, renew any allowance, change the Project's Brief, or complete the task. `checks` are stored as claims, and `claimed_done` is a claim, not completion. Brian cannot launch, stop or steer your session: the link only carries what you report. Your identity is the authenticated credential; names inside the payload are text.

`ingestToBrain` (default `decompose: true`) is the path for raw notes and documents: it derives entities and edges. `saveMemory` is for a single fact you have already distilled. Do not route task-shaped content through `saveMemory`: use `saveTask` or `ingestToBrain`.

### Project and Department Briefs

A shared Project or a Department can have a governed **Brief**: one Page whose
Direction (outcome, working rules, accepted decisions) changes only when an
owner explicitly applies it, plus Current context (findings, open questions,
references and progress) that participants and agents maintain.

| Tool | Use |
|---|---|
| `inspectBrief` | Read the accepted Direction, Current context, pending proposals (always pending, never accepted) and revisions. Pass `projectId` or `departmentId`; `create: true` creates an empty Brief. Empty Direction means not established: do not invent a goal from a name. |
| `maintainBriefContext` | Add attributable findings, questions or references with the source you inspected (`kind`, `id`, `version`, original `passage`). A repeat is a no-op; task and goal status comes from the record; a source the Brief audience cannot read is not written. Never changes Direction. |
| `manageBrief` | `propose` a Direction change with source evidence, `save_draft`, `dismiss`; owners `apply` (with the `expectedDirectionRevision` / `expectedSelectionRevision` from `inspectBrief`), `restore`, `select_departments`, `repair`; anyone who can write proposes an existing Page as direction with `adopt_page` (pending until applied). Governing actions are approve-banded: the human approves in the Approvals inbox and the command rechecks ownership. |

Rules for agents: propose, do not apply, unless the owner explicitly asked you
to apply that exact change. `editPage` on a Brief Page's Direction is refused
(`brief_direction_protected`); propose instead. Selecting a Department Brief
grants no access to Department sources. Errors are typed (`brief_owner_required`,
`brief_revision_stale`, `brief_not_found`, `brief_unavailable`, ...).

### Routed message capture

Use `captureMode: "routed"` for configured message capture. The profile chooses extraction or archive-only purpose; archive-only engineering capture never enriches operational context. The connection must first be assigned a capture assistant in Studio: Programmatic Access. The connection may inherit that assistant's default capture profile or override it. If there is no selected assistant or effective profile, the call fails closed; it never falls back to another assistant.

Profiles are workspace-owned and reusable. Each profile has one partition policy (`connection`, `user`, `session`, or `subject`) and an ordered first-match-wins rule list. Rules may match every event, keywords, actor, role, or scalar metadata and route to `drop`, `scheduled`, or `realtime`. Connection rules and assistant defaults are selected, never merged.

Each routed rule also chooses how its audience is bound. `inherit` uses the selected assistant's explicit or administrator-reviewed default. `explicit` uses the rule's exact Team and Project selection; an empty explicit selection intentionally means Workspace General for extraction. Engineering archive capture requires an explicit nonempty audience. In a strict workspace, a legacy or unavailable binding is preserved as a held queued receipt and is not extracted. A later configuration edit does not silently release that held payload.

For every routed call:

- Generate a stable `eventId` from the source message. Reusing it on a retry returns the existing receipt instead of appending twice.
- Send `occurredAt` as ISO 8601 with an explicit offset when the source timestamp is known.
- Send `sessionId` when the selected profile partitions by session, or `subjectId` when it partitions by subject.
- Treat `subjectId` and metadata as opaque routing/provenance labels. They do not select a workspace, assistant, or security principal.
- Do not set `decompose: false`; flat-memory mode is only available with immediate capture.

A queued result means the event was durably appended. It does not mean extraction ran or that the item is currently eligible to run. For extraction profiles, the cron window or the 32k-token size bound flushes an eligible batch keyed by workspace, assistant, rule, partition, and firing time. Brian orders that extraction window and makes one extraction call for the whole batch. Archive-only profiles use their dedicated per-event publisher instead; see the engineering capture contract below. MCP does not passively observe another product's transcript: the connected client must call `ingestToBrain` for each message it chooses to submit.

### CRM operations tools

When the deployment has CRM operations enabled, both scopes can receive:
`listCrmIntakeDefinitions`, `listCrmSubmissions`, `getCrmSubmission`,
`listCrmConsentPurposes`, `getCrmConsent`, `checkCrmSendability`,
`listCrmSegments`, `previewCrmSegment`, `listCrmEntitlementPlans`,
`listCrmEntitlements`, `listCrmEvents`, `listCrmParticipation`,
`listCrmPipelines`, and the business reference readers
`listCrmReferenceDefinitions`, `previewCrmReference`, `findCrmReference` and
`getCrmReferenceHistory`, and the commercial context readers
`listCrmCustomerAccounts`, `listCrmCommercialProfiles`,
`resolveCrmCommercialFields` and `listCrmOperationDefinitions`, and the
invoice readers `getCrmPreparation` and `listCrmInvoices`, and the governed
record readers `listCrmChangeRequests`, `getCrmChangeRequest`,
`listCrmEngagements`, `listCrmBillingRequests`, `getCrmBillingBalance` and
`previewCrmRecurringSuccessors`.

These catalog/program collection tools return a named array plus `nextCursor`.
Pass it as `cursor` with the same filters until it is null. `limit` is 1-100
(default 50); `created_after` and `created_before` provide inclusive/exclusive
creation-time bounds. Do not treat the first page as the complete catalog.

`read_write` may additionally receive `recordCrmSubmission`,
`updateCrmSubmission`, `recordCrmConsent`, `recordCrmSuppression`,
`saveCrmSegment`, `archiveCrmSegment`, `grantCrmEntitlement`,
`updateCrmEntitlement`, `recordCrmParticipation`, `updateCrmParticipation`,
`setDealPipelineStage`, `assignCrmReference`, `saveCrmCustomerAccount`,
`prepareCrmInvoice`, `reviseCrmPreparation`, `markCrmPreparationReady`,
`saveCrmChangeRequest`, `submitCrmChangeRequest`, `withdrawCrmChangeRequest`,
`updateCrmEngagementTracking`, `saveCrmBillingRequest`,
`cancelCrmBillingRequest`, and (each needing the user's confirmation)
`setCrmCommercialValues`, `commitCrmRecurringSuccessors`,
`recordCrmExternalInvoice` and `correctCrmExternalInvoiceReference`;
with the `configure` capability also `saveCrmReferenceDefinition`,
`replaceCrmReference`, `retireCrmReference`, `importCrmReferences`,
`saveCrmSellerProfile`, `acceptCrmCommercialProfile`,
`proposeCrmOperationVersion`, `issueCrmInvoice`, `retryCrmInvoiceIssue` and
`voidCrmInvoice`. A proposed operation version is not in force
until a workspace owner or admin accepts it in CRM. Reference writes carry an
`operation_id`: reuse the same id to retry an uncertain result. A reference
preview never reserves a number. Call catalog readers first and pass stable ids/keys;
unknown catalog values fail closed with valid choices. Treat a sendability
verdict as permission only when it is exactly `allowed`.

`sk_intake_*` is a separate write-only credential for one atomic external
submission route. Brain MCP rejects it. See
[CRM operations API](../api/crm-operations.md).

## Native execution and approvals

Core-tool calls use Brian's native capability, write-ceiling and confirmation
checks. Discovery omits operations unavailable to the bound assistant; access is
checked again at invocation and before releasing results. A tool result may carry
`structuredContent.status` (`succeeded`, `failed`, or `waiting_approval`) with
native `data` or an `approvalId`. A pending approval means the effect has not
completed. An Ask operation without an available approval path refuses rather
than performing the effect. Never infer authorization from a tool name or a
previous discovery result.

The Assistant MCP endpoint, `POST /api/v1/assistants/{assistantId}/mcp`, accepts
that assistant's `sk_live_` key with `scope: agent`. It acts as the recorded key
issuer within the assistant's authority. Membership loss refuses the key;
only historical keys without a recorded issuer retain owner binding. The
existing configure-gated control-plane envelope remains unchanged. Neither
endpoint currently promises full workspace parity or a universal durable Brian
runtime through MCP.

Native operation discovery preserves discriminated-union branches, required fields
and strict object rules. Invalid arguments return a compact tool error; correct the
named fields before retrying. Discovery and execution apply the same native schema,
including refinements that JSON Schema cannot fully express.

## Errors

Every HTTP-level refusal carries a `message` beside the `error` slug, so an agent can act on it without a docs lookup:

| HTTP | `error` | What the `message` tells you |
|---|---|---|
| 401 | `invalid_brain_key` | One uniform body for every authentication failure (missing header, malformed token, unknown key, revoked key, expired or revoked access token — deliberately not distinguished): send `Authorization: Bearer sk_brain_<keyId>_<secret>` or `Bearer oat_<authorizationId>_<secret>`; an `oat_` access token expires after 10 minutes and is renewed with `grant_type=refresh_token`; API keys are issued in Studio → Programmatic access. Retrying the same credential will fail the same way. |
| 500 | `brain_mcp_error` | `retrySafe: false`. Check the operation outcome before retrying a write. A missing response does not prove that no effect occurred. |

Inside a tool call, a failure is a normal MCP tool result with `isError` and a text body that states what failed on which target, why, the next step (which sibling tool discovers a valid id, or "ask the user"), and whether the same input can ever succeed. Argument validation failures arrive as compact `path: message` lines, not a JSON blob. A workspace-less credential is refused with the remedy (a workspace admin re-issues or re-scopes the key) — no argument change helps.

## Notes for agents

- One credential reaches exactly one workspace. To span workspaces, obtain one credential per workspace.
- Routed capture requires a Studio-configured capture assistant and effective profile. Do not infer that ordinary Brain-MCP access passively captures the host agent's conversation.
- **There is no tool that approves a brand, and there will not be one.** `saveBrandDraft` writes a draft; a human with an owner or admin role approves it in the app. If you are delivering a brand system into a client's workspace, push the draft, upload the master assets with `saveFileBytes`, bind them by file id, and then tell the client to approve. Do not report the brand as changed before they do.
- Call `tools/list` after `initialize` and select from what is returned. If a write tool is absent, the credential is `read`-scoped; if file tools are absent, the deployment has no file storage; if the page tools are absent, the deployment has no doc surface.
- An empty read result may be a clearance filter, not an empty brain: the credential only sees rows at or below its tier.
- An empty read may also be the key's Team/Project envelope. Never infer that a hidden Project is absent or ask the caller for a raw compartment key.
- A `deleteBrainRow` not-found can likewise be an access boundary rather than a missing row. Re-resolve the id with the listed discovery tool; do not retry the same id or tell the user the record does not exist.
- Every write is audited exactly like a chat write. Assume no action is invisible to the workspace owner.
- Prefer `searchBrain` over the deprecated `searchKnowledge`.

## Related

- [MCP usage patterns](usage-patterns.md)
- [Pricing and credits](../operations/pricing-and-credits.md)
- [Self-hosting](../self-hosting.md)

## CRM-only integration credential boundary

`sk_crm_*` is accepted only at `/api/crm/integration/*`. It cannot authenticate
Brain MCP or acquire general tool access. Use a Brain credential for this
endpoint, or call the CRM integration resources with explicit operation and
resource grants. CRM integrations cannot enable modules or administer keys.

`listCrmSegments` also takes `limit`, `cursor`, `created_after` and
`created_before`; retain the same filters while following `nextCursor`.
`previewCrmSegment` exposes separate row and ID continuations: `nextCursor`
feeds `cursor`, and `snapshotNextCursor` feeds `snapshot_cursor`. Keep the
segment/filter selection unchanged; a segment edit rejects the old cursor.
`snapshot_limit` remains bounded at 1-10,000 per call. Follow the ID stream
to null for a complete audience, then recheck sendability at dispatch.

`listCrmEntitlements` accepts `active_only` and optional ISO `effective_at`.
Read raw `status` separately from `isEffective`; future-start and ended periods
provide no current access. Continue with the same filters and `nextCursor`.
Historical evaluation never authorizes present-day member pricing.


`grantCrmEntitlement` accepts `provider_period_id` and `predecessor_id` for explicit
provider renewals. Backend evidence authority is required for provider-backed
writes; ordinary human/assistant actions continue to manage manual grants.
`updateCrmEntitlement` extends an active grant in place. A terminal grant requires
a new provider period, not a status reset. The same provider period is idempotent
across transport keys, with changed business fields rejected. These tools do not
verify an external provider webhook or prove a notification was delivered.

## Native CRM catalog permissions

Association tools are retired and are not advertised by Brain MCP. Saved
Association grants cannot reactivate them. Generic CRM tools retain their
existing CRM read/write and configuration permissions.

`saveCrmEntitlementPlan` and `saveCrmEvent` accept `{plan}` and `{event}`
and require configure and CRM write grants. Discovery and invocation use the
same current grants and credential scope.

Managed email uses native `sendCrmMessage` (CRM write set plus current mailbox
send authority) and `getCrmDelivery` (CRM read set). Both retain the authenticated
credential actor and bind the workspace's primary assistant. Read credentials
cannot send. Exact replay returns a content-minimized receipt; an uncertain
provider outcome must be reconciled under its original delivery id. See the
[CRM delivery contract](../api/crm-operations.md#native-managed-delivery-tools).

OAuth calls execute as the user who authorized the credential; Home-app calls execute as the authenticated viewer. Neither inherits the workspace owner’s private records or department access. A missing user identity is rejected. The workspace primary assistant and credential caps still constrain execution. Brain keys use their recorded issuer and the workspace primary assistant. Legacy keys with no recorded issuer use the workspace owner.

Retained OAuth and Home-app calls revalidate their exact authentication before continuing canonical execution. OAuth token rotation, expiry, grant revocation or client revocation invalidates the retained call. Home-app token expiry or changed app grants/clearance does likewise. A Home-app token’s signed clearance cap also limits a later expanded app grant; current reductions narrow it immediately. Durable child credentials additionally require the parent binding described below.

Read-write OAuth clients can use `previewCrmCredentialBindings`, `listCrmCredentials`, `createCrmCredential` and `revokeCrmCredential` when the current user is an owner/admin and the primary assistant has configure and CRM write grants. Authentication supplies the exact parent descriptor; no tool input can provide or override it. Child expiry is capped to the authenticated access token expiry, and rotation, expiry or revocation of that token or its client invalidates child use. Preserve the issuance request UUID across uncertain retries; the secret is returned only on first success. Unattended issuance remains unavailable. See the [credential lifecycle contract](../api/crm-operations.md).

A retained Brain-key invocation also checks its original context and admission envelope. Replacement context, configuration-session or admitted department/Project values invalidate that invocation; a previously authenticated call cannot adopt the replacement authority.

Read-write Brain keys also support the four native credential lifecycle tools under current issuer/primary-assistant authority and configure/CRM write grants. The child retains the exact parent key, issuer, verifier fingerprint, cap and admitted context. Parent revocation, rotation or changed authority invalidates child admission. Tool input cannot choose a parent or acting issuer. Workflow delegation uses its own exact execution source.

Read-write Home-app bridge tokens support the native credential lifecycle as the authenticated viewer, subject to current owner/admin membership and primary-assistant configure/CRM write grants. Child expiry cannot exceed the exact bridge token expiry. App grant/cap changes, viewer role loss and server signing-key rotation invalidate child admission. Parent evidence is captured by authentication; callers cannot choose it, and no bridge bearer or signing secret is persisted.

Home-app tokens expire at `exp <= now`. Invalid or out-of-range signed expiry timestamps are rejected before delegated credential evidence is constructed.

## Opted-in engineering capture (archive-only)

First discover `getCaptureConfiguration` and `engineeringHistory` on the target endpoint. Runtime deployment and collector package release/installation are separate from source implementation and fixture verification. No client should infer availability from this documentation alone.

Configure the existing capture profile in Studio: Programmatic Access with `processingMode: archive_only`, an explicit Department and optional Project audience, and the submitted-prompt/final-reply role filter. Select a capture assistant on the credential; its profile override wins over the assistant default. Missing/disabled/unavailable configuration fails without falling back to extraction or General. Existing profiles default to `extract` and new keys do not opt in automatically.

`getCaptureConfiguration` returns only this authenticated connection's `connectionId`, effective `processingPurpose`, `ready`, profile/revision, permitted event kinds, audience labels/references, limits, `contractVersion: 1`, `receiptContractVersion: 1` and `localEmitterObserved: false`. It contains no secret or workspace-wide profile registry. Read-only credentials cannot capture.

A deterministic collector calls `ingestToBrain` using `captureMode: routed`, a stable `eventId`, exact nonempty `content`, source `sessionId`, `role: user | assistant`, optional source time and allowlisted observed metadata. The server chooses purpose and authority. One selected event becomes one original native File and one identity/lexical projection. Archive-only processing calls no extraction/embedding model and creates no operational memories, tasks, Goals, Briefs, progress or learning proposals. Provider authorship/result claims are unverified source evidence, never approval, assigned work or completion proof.

Interpret MCP `structuredContent`, not prose, using the version-1 archive receipt. `processingPurpose` must be `archive_only`. A queued/duplicate-pending receipt has pending delivery/index state and is not searchable success. An archived receipt has `receiptStatus: completed`, `deliveryStatus: archived`, `indexStatus: ready`, `archiveId` and `fileId`. Reconcile retries with the same event identity; changed content under an existing identity fails `capture_event_conflict`. A held receipt requires configuration review. Excluded/deleted tombstones prevent replay resurrection. Schema/state mismatches are failures, not acknowledgements.

The `engineeringHistory` tool and authenticated `/api/workspaces/:workspaceId/engineering-history` HTTP service share the same native File/source authority:

| Action | Arguments / result |
|---|---|
| `list`, `search` | Optional `query` object: lexical `query`, `provider`, `sessionId`, `profileId`, `keyId`, `since`, `until`, opaque `cursor`, `limit` (1-100; default 50). Returns admitted ordered `events`, `nextCursor` and server-index health. Filters never grant access. |
| `read` | Server `eventId` (archive UUID, distinct from source event ID). Returns exact original text, provenance, annotations, event `revision` and `fileVersion`. |
| `export` | Same admitted query, bounded JSONL `jsonl`, `count`, truthful `status`, `nextCursor` and optional `failureCode`. `partial` is continuation or a partial failure, not complete delivery. |
| `annotate` | `eventId`, `text` (1-4000), `expectedRevision`, `expectedFileVersion`, UUID `idempotencyKey`. Appends attributed annotation without rewriting the original. |
| `exclude`, `delete` | Same version/idempotency arguments, without text. Native mutation/erasure authority applies. Exclusion retracts history; deletion erases the canonical File and projection. |

Read-only keys discover only read actions on this tool. HTTP uses actual web-user authentication; admitted nonadmin collaborators can read history independently of the admin configuration gate. List/search/excerpts/counts/cursors/read/export honor current workspace, Department, shared Project, credential/source and private restrictions. Owner oversight does not release restricted originals. Cursors are bound to viewer, workspace and query. Annotation/deletion retries must reuse the same command identity and expected versions; changed commands conflict. Errors are nonrevealing (`history_not_available`, `history_write_denied`, `history_cursor_invalid`, `history_version_conflict`, `history_command_conflict`, `history_storage_unavailable`).

HTTP routes are `GET /`, static `GET /export`, `GET /:eventId`, `POST /:eventId/annotations`, `POST /:eventId/exclude`, `DELETE /:eventId`. JSONL HTTP responses expose `X-Brian-Export-Status`, optional `X-Brian-Next-Cursor` and `X-Brian-Export-Error`. Each selected event is bounded at 32 KiB. Exact export pages have at most 100 events. Search uses a bounded lexical projection; exact reads/export resolve native File bytes. Missing or revoked rows are withheld before projection. Ordinary Files discovery/general retrieval excludes archive purpose.

The OSS `@use-brian/engineering-capture` source package provides `brian-capture setup|hook|worker|flush|status`. Setup emits inspectable plans and preserves unrelated hooks/trust; it installs nothing. Hook adapters select only documented `UserPromptSubmit.prompt` / `Stop.last_assistant_message` fields for Codex and Claude Code, return neutral output, queue owner-only state outside repositories and wake a leased MCP worker. System/tool/reasoning/subagent/transcript/attachment content is excluded. Missing final output, interruptions and unsupported schema are coverage gaps. Codex turn identity is used when supplied; without a documented immutable provider identity, distinct submissions receive distinct durable local IDs. Text alone never deduplicates them. Secrets are resolved only from an environment-variable reference.

Local defaults are 1000 pending events, 64 MiB pending bytes, 32 KiB selected text, 12 failed delivery attempts, backoff up to 5 minutes, a 30-second lease and a 10-second tool-call timeout. Offline/transient/uncertain failures retain WIP and stable identity; permanent authentication/configuration/source denial suspends. Explicit `flush --resume --accept-configuration` follows inspected configuration changes and does not substitute credentials/destination. Local status reports historical observed receipts and emitter diagnostics separately from server index availability; no capture is not proof of no engineering work.

Package publication, actual opted-in hook installation/trust, production migrations/deployment and installed Codex desktop/CLI/Claude Code interruption/offline/privacy acceptance remain live operations. Offline goal setting, benchmark construction/runs and coding control are outside this feature.

Queued originals remain pending until canonical publication. Removing a profile/rule with undelivered originals returns `capture_pending_archive_review_required`. A current member can explicitly discard only their own pending server archives through the Studio recovery control or authenticated `DELETE /api/workspaces/:workspaceId/programmatic-capture-profiles/pending-archives` with `{ "idempotencyKey": "<UUID>" }`. A repeated command affects the same selection; it returns only a content-free acknowledgement. Local collector WIP is managed separately.

## Routine configuration review

`getRoutineIntake` reads source-filtered configuration and proposals. Configure-gated `proposeRoutineIntake` saves inactive drafts. `applyRoutineIntake`, `rejectRoutineIntake` and `setRoutineIntakeEnabled` stage exact revisions for actual human review on agent surfaces; credentials and delegated/learned approvals cannot activate routines. See [the Workflow command contract](../concepts/workflows.md#configured-routine-task-intake).

## Client delivery oversight

Delivery oversight records already agreed outcomes. It cannot create promises, clients, Tasks, Goals, reminders or messages. Every source remains subject to current private, Department, Project, assistant, credential and shared Chat authority. Unknown/offline work and elapsed due dates stay unknown. Human reports retain reporter/time; Task closure does not verify delivery. Engineering archives and descendants are excluded.

Member JWT reads use `GET /api/crm/:workspaceId/operations/delivery-commitments` with `scope` (`personal`, `project`, `department`), `scopeId` (required for Project/Department), optional `limit` (1-50), `cursor`, `createdAfter`, `createdBefore` and `chatId`. Detail is `GET .../delivery-commitments/:id` with optional `chatId`. Responses are `{commitments,nextCursor,validForMs}` and `{commitment,observations,linkedWork,assessment,evidenceCursor,validForMs}`. Detail admits at most 20 evidence references and discloses incomplete coverage. Assessment fields include recognition, coverage, outcome, issue, nextAction, lastKnownAt and evaluatedAt. Responses use no-store and content leases capped at 30 seconds. Revalidate before reuse and never persist protected offline copies.

CRM read tools are `listCrmDeliveryCommitments` (same query) and `getCrmDeliveryAssessment` (`{commitmentId}`). Write tools are `recordCrmDeliveryRecognition`, `appendCrmDeliveryObservation`, `withdrawCrmDeliveryObservation`, `refreshCrmDeliveryAssessment` and `reviewCrmDeliveryRecognition`. Discovery and invocation require the current assistant's CRM capability and CRM read/write set; MCP additionally requires the corresponding credential scope. Mutations take stable UUID `operationId`. Member REST adds canonical `kind` at `POST .../operations/commands`; field names are camelCase. Callers cannot nominate workspace, actor, authority, source clearance or recipients in command bodies.

Recognition (`record_delivery_recognition`) takes `{operationId,proposal:{candidateKey,source,outcome,dueDate,companyId,dealId,taskIds,goalIds,basis,agreeingUserId}}`. Source is `{kind:"episode"|"session_message"|"entity"|"file_segment",id,revision,quote,start,end}`, with exact current text/offsets. Basis is `explicit_agreement`, `accepted_terms` or `ambiguous`. Native actor and acceptance checks decide recognition; missing client/provenance remains a candidate. Attended Brian may resolve an exact `quote` against the current authenticated Chat input with the same proposal except source. Machine callers supply native source identity.

Append (`append_delivery_observation`) takes `{operationId,commitmentId,expectedVersion,observation:{source,kind,claim,statement,workId}}`. Kind is `observed_fact`, `human_report`, `coverage_gap` or `conflict`; claim is `progress`, `completed`, `outcome_delivered`, `delay`, `blocker` or `unknown`. Statement must equal the exact quote and support its claim. WorkId is null or an already linked admitted work id. Withdrawal (`withdraw_delivery_observation`) takes `{operationId,commitmentId,expectedVersion,observationId,reason}`. Refresh (`refresh_delivery_assessment`) takes `{operationId,commitmentId,expectedVersion}` and starts no model call or external research.

Review (`review_delivery_recognition`) takes `{operationId,commitmentId,expectedVersion,decision:"recognise"|"correct"|"dismiss",reason,outcome?}`; outcome is allowed only for correction. Member HTTP acts as the current human. Brian requires an exact persisted attended human approval bound to those arguments, Chat and assistant. Machine credentials/workflows cannot substitute that approval. Review changes only interpretation, never original content or governed terms. Ask for update fills a Chat draft and chooses no recipient; clicking it never sends.

Exact replay returns the original receipt with `duplicate:true` after current source admission. REST uses 400 `invalid_input`, 403 `not_authorized`/`scope_operation_denied`, 404 `not_found` for hidden/missing sources, and 409 `conflict`/`idempotency_conflict` for stale versions or reused identities. MCP returns `isError:true` with a typed error. Retry uncertain writes using the same exact operation; stop and reload on conflict/source loss. No recurring scan, automatic retry, ownership selection or messaging authority is added. Local fixtures do not certify deployed availability or broad model quality; discover actual tools before use.

## Application profile status

A separate app-data profile is under local gated implementation. It reuses the
maintained stateless MCP transport and publishes only the registered application
catalog, query and command operations admitted by the current binding. Read-only
bindings omit command tools. Brain keys and Brain OAuth tokens do not authenticate
to this profile; app-data tokens do not authenticate to the existing Brain profile.
A Home application binding uses the existing bridge budget and rechecks the viewer
and consent on every request. Full consumer/source acceptance and deployment remain
pending; discover the actual installed tools before relying on this profile.

## Explicit workspace connection profile

Deployments with the workspace MCP profile offer `workspaceAccess: true` when a
native workspace administrator issues a Brain key or assistant agent key. Old
keys keep their existing envelope. The new key is pinned to the issuing member,
assistant, context, finite operation catalog, connector accounts and expiry
(default 30 days, maximum 90). It does not impersonate a human or grant private
personal data access. Assistant workspace keys use only the assistant MCP endpoint;
the older public-chat endpoint does not accept this profile.

Always discover the admitted tools. `tools/list` is paginated at 100 entries;
continue with `nextCursor` until absent. Catalog changes invalidate the cursor:
restart discovery without a cursor. Do not infer authority from cached schemas.

A successful `initialize` confirms that the connection has negotiated the
protocol. Fetch the permitted operations with `tools/list`. If the server
cannot load that catalog, it returns a JSON-RPC internal error. Treat that
response as unavailable discovery and preserve the last verified operation
outcome.

For an idempotent direct operation, supply a UUID in MCP request params
`_meta["usebrian.ai/operation-id"]`. Identical retries return the saved receipt;
reusing that UUID with different arguments conflicts. Inspect the returned
`structuredContent.status`, `operationId`, `approvalId` and `retrySafe` fields.
`getWorkspaceOperation` fetches the connection's receipt without executing again.
An uncertain outcome must be reconciled with native history before submitting a
new operation. A JSON-RPC request ID alone does not deduplicate effects.

An action waiting for approval has not executed. The assigned human reviews the
frozen action in the native Approvals inbox. The original key, context, source
access and connector bindings still constrain execution after review. A model's
claim of approval is not human authorization. Poll the same operation receipt
for the resulting status; do not submit another copy of the action.

Server-observed source restrictions persist across requests. Revocation, expiry,
rotation or loss of source access may invalidate retained work. Reconnecting does
not erase its evidence. The profile is being qualified for full workspace parity;
new runtime and client support must be checked against the deployment's actual
discovery and published support status.

### Native runtime runs

New explicit workspace key profiles support `runBrian`, `getBrianRun`,
`getBrianRunResult`, `cancelBrianRun`, and `continueBrianRun` on both endpoints.
`runBrian` queues work and returns a durable run ID. Reconnect with that ID;
do not submit the same work again. For idempotent submissions send a UUID in
`_meta["usebrian.ai/operation-id"]` on `tools/call` and reuse it with the same
arguments on retry.

Status inspection exposes lifecycle references. Final-result reads recheck
current source access and return persisted terminal replies, excluding tool
narration and reasoning. Native workspace chat lists the connection's shared
conversation, preserving machine attribution. Human tool reviews remain native
human decisions; an MCP answer only answers an ordinary question and grants no
permissions. Completed native reviews and answers wake the original run under
its original parent. `continueBrianRun` can supply an ordinary `answer` or an
optional follow-up `message`.

Cancellation is cooperative and does not undo committed effects. A crashed
claimed turn is `uncertain`, never automatically replayed. Revoked, expired or
changed parent credentials cannot resume old work. Existing legacy keys and
OAuth grants retain their previous operation envelopes. This implementation is
still undergoing full parity and client qualification; it is not a claim that
all workspace UI operations or all client features are available.

## Logical work contexts and skills

Explicit workspace credentials support `createWorkspaceContext` for a fresh
conversation within their admitted Department/Project. Pass its `contextId` in
`params._meta["usebrian.ai/context-id"]` on subsequent discovery and calls.
`getWorkspaceContext` returns the current binding. Handles are bound to the
credential and do not expand its consent. Runs, receipts, source evidence and
skill activation stay with that context.

Use `listAvailableSkills` to inspect governed skill metadata, then `useSkill`
before reading its resources. The listing skips skills whose revisions you
cannot access. Other available skills still appear, and pagination counts
only visible skills. Brian checks source access again when you use a skill.
Workspace MCP also composes native Page reads and the
`delegateDocEdit` gateway; existing targets must be pinned in the conversation.
Full artifact-selection and bulk-transfer qualification is still in progress.

### Workspace OAuth and delegated execution

New workspace OAuth consent is explicit and expires after 30 days. Existing Brain
OAuth grants keep their existing scope. Assistant MCP uses its own resource-bound
OAuth issuer at `/api/v1/assistants/{assistantId}`; discover metadata at
`/.well-known/oauth-protected-resource/api/v1/assistants/{assistantId}/mcp`.
Brain tokens cannot authenticate Assistant MCP and Assistant tokens cannot target
another assistant or Brain MCP. PKCE is required. Refresh tokens rotate on use.

A queued Brian run belongs to the authorization grant and survives access-token
refresh. Grant revocation, replacement, expiry, or membership loss stops future
execution. Consulted assistants inherit the originating operation and connector
account limits. Shared Page reads and pins retain source restrictions; private
Pages are unavailable to shared workspace connections. Skill body or bundle edits
invalidate contexts retaining the replaced revision.

These capabilities are implemented in the working source; complete workspace
parity and deployment qualification remain in progress.

### Native files, Office and detached work

On deployments exposing the explicit workspace profile, discover these native
file tools: `startFileUpload`, `getFileUploadParts`, `completeFileUpload`,
`abortFileUpload`, and `getFileDownload`. Uploads support up to 10 GiB in 8 MiB
parts. Transfer bytes in client code using returned signed URLs; follow manifest
pagination and provide SHA-256 to verify assembly. A pending upload lasts up to
24 hours, and completion is idempotent. Upload handles belong to the originating
connection. Another connection cannot complete them. Download URLs last 60
seconds and are bearer capabilities, not permanent artifact links.

`listOfficeArtifacts` discovers active or archived documents, presentations and
spreadsheets with up to 50 entries per page. Follow `nextCursor` even if a page
is empty. `getOfficeArtifact` supplies semantic targets, version and current job
state; creation and revision return durable jobs. Do not interpret a queued job
as a completed file. Retained reads preserve Office sharing restrictions:
revoking and later restoring access does not revive the old conversation.

Workflow starts retain both the saved author's credential and the initiating
connection, where present. Resume intersects their operation/account permissions
and carries retained source evidence into model/tool input. Browser tasks also
restore the original credential; reconnecting cannot bypass revocation.

These paths have local integration coverage. Complete Office operations,
Goal/research continuity and real client/edition qualification remain under
implementation. Discover deployment capabilities; this document does not claim
that full workspace parity is released.

### Exact Office edits and job control

Use `getOfficeArtifact` with up to 50 `targetIds` to inspect exact canonical
selected content. Preserve the returned text runs, styles, formulas and layout
when building typed edits. `selection.missingTargetIds` and
`selection.oversizedTargetIds` report targets omitted from the bounded 32 KiB
response; select smaller descendants rather than assuming their content is empty.
Binary resource locations and signature payloads are not included.

`applyOfficeCommands` accepts the command vocabulary in its discovered schema,
explicit `targetIds`, `expectedVersion` and an `idempotencyKey`. The native worker
validates the submitted operations without asking another model to rewrite them.
Template locks, selected-target authority, rendering checks and proposal handling
remain in effect. Submission returns a job, not proof of an applied edit.

`getOfficeHistory`, `getOfficeComments` and `getOfficeSuggestions` expose native
review data in pages of up to 50 entries. Follow `nextOffset`;
`windowLimitReached` reports the native bounded history window. These are read
operations, not suggestion acceptance or comment editing.

`cancelOfficeJob` takes the artifact and job IDs. Queued and input-waiting jobs
become cancelled; running jobs stop cooperatively. Poll the artifact for the
terminal state. Jobs whose retained connection loses authority are retired with
`workspace_access_changed`; they do not continue under a broader worker identity.

### Research results and retained Goals

A native research run returns activity receipts in `getBrianRunResult.research`
with `activityId`, `status` and `saveError`. A successful reply can accompany a
`partial` research result; never claim the Page was saved from reply success
alone. Derived Page publication remains under implementation. Machine messages
retain machine attribution and do not become human research feedback. Retained
Task Goals and deterministic workflow handoff preserve the original connection,
source evidence and permission ceilings on restart.

`runBrian.workspaceFileIds` attaches admitted workspace files to the native turn, including files uploaded through bulk transfer. Use workspace file UUIDs, not storage URLs. The native attachment limit is 20 MiB per file, with up to 32 files per invocation. Revoked or changed sources must be read and attached again under current access.


`exportOfficeArtifact` produces a native or PDF workspace file through the native
release checks. Warning acknowledgement codes require authenticated human review.
The returned ordinary File retains its Office source restrictions; access changes
can invalidate the export and its operation receipt. Export does not send the file
outside the workspace.

Use `getOfficeHistory` to discover immutable version IDs, then
`getOfficeArtifact({artifactId, versionId, targetIds})` to inspect selected saved
content. `version` identifies that saved snapshot; `currentVersion` identifies
the live head. `restoreOfficeVersion({artifactId, targetVersionId, expectedVersion})`
creates a new head under current Edit authority. Reuse the same MCP operation ID
for a retry; a stale expected version returns `version_conflict`. Restoration
preserves history and records the assistant as the author.

## Clients with tool-count limits

For explicitly consented Brian or Assistant workspace MCP connections, append
`?catalog=compact` to the endpoint URL. Discovery then advertises three helpers:
`searchWorkspaceOperations` searches the current admitted catalog,
`getWorkspaceOperationSchema` returns a named operation's full schema and
`schemaRevision`, and `callWorkspaceOperation` takes `name`, `schemaRevision`
and `arguments`. Fetch the schema before calling; refresh it if the revision
changes. Forward `usebrian.ai/operation-id` in the MCP call metadata as usual.
Compact and direct calls share the same target receipt and approval behavior.
The helpers cannot broaden the credential or call operations hidden by current
capabilities. The default URL continues exposing direct operations.

Workspace context and Brian run receipts include `openPath` to the native
conversation. Resolve this relative path against the installation’s web origin
(the API may use a different origin). Opening it uses the person’s normal app
login and current room permissions. Never append MCP credentials to the link.

If the initial run receipt is lost, call `listBrianRuns` in the same logical
context. Follow `nextCursor` for older status-only receipts, then use
`getBrianRunResult` or `cancelBrianRun` with the recovered run ID.

Use `getOfficeComments` to find a native thread, then `resolveOfficeComment` with
its artifact ID, thread ID and `resolved` boolean. This requires Comment or Edit
access and records the assistant, without impersonating a human resolver.

`assignOfficeComment` updates existing thread assignment and due dates through
the same native store as the UI. It requires `artifactId`, `threadId`,
`assignedUserId` (member UUID or null), `assignedToBrian` (boolean) and `dueAt`
(ISO timestamp or null). This updates assignment only; it does not launch a run.
Current Comment/Edit access, source observation and machine-parent checks apply.
Assignment and resolution share an atomic audit and the workspace refresh signal.
