---
title: Memory & knowledge
description: Memory holds per-(user, assistant) facts about you; the knowledge base holds per-workspace facts the assistant can look up.
tags: [concepts, memory]
canonical: https://usebrian.ai/docs/memory
---

> Human-readable version: https://usebrian.ai/docs/memory

Two systems handle long-term context. Memory holds facts about you. The knowledge base holds facts about the world that the assistant should be able to look up.

## Memory

Memory is per (user, assistant). The assistant extracts patterns from what you say ("we're based in Hong Kong," "we invoice net-30," "the Q3 launch ships Sept 18") and stores them. On every turn, a curated summary of relevant memories is included in the system prompt.

### How a memory is shaped

| Facet | What it holds |
|---|---|
| Preference | Stable facts about how you work ("prefers markdown", "invoices net-30"). Surfaced first when retrieval is relevant. |
| Context | Situational facts the assistant has observed ("Q3 launch ships Sept 18", "Acme renewal closes this Friday"). Most rows live here. |
| Provenance | Every row points back to the episode that produced it (the chat turn, voice memo, or connector event), so any belief traces to its source. |

### Your controls

Every memory is editable. Settings -> Privacy -> Memories shows all stored memories: search, edit, or delete one-by-one or wholesale. Asking the assistant "forget that" works too.

Canonical person reads may expose read-only `profile.*` values as `{value: originalJsonValue}` or null when absent. The separate `profile.extra` field contains only disjoint additional attributes and requires its own current field permission. Display name remains distinct from the stored profile name. These codecs add no create/patch permission or new authority; old observations stay immutable and are held when their codec revision is no longer current.

### Download the workspace's visible memories

In a paid hosted workspace, open **Brain → Export memories** and select Markdown
or CSV. The export includes the memories you can currently read across assistants
and projects. A connected agent can open this dialog with the format preselected
using the hosted OAuth `exportMemories` action. [Brain MCP](../mcp/brain-mcp.md#read-tools)

## Knowledge base

The KB is per-workspace, not per-user. Use it for facts the assistant should know (proposal voting rules, product specs, FAQ answers). The assistant has `searchKnowledge`, `browseKnowledge`, `readKnowledgeEntry`, and `addKnowledgeEntry` tools to retrieve and append. Connect a GitHub repo from Studio -> Knowledge to sync markdown docs automatically.

Knowledge search matches titles, summaries, tags and entry bodies. When a request supplies its own search terms and the tool is available, call it directly. Call `readChatHistory` when you need to resolve a reference to earlier messages. Knowledge search returns short results with the entry path and an available source label. Use the entry ID to read the full article. If the search fails during verification, report the failure and leave the underlying fact unconfirmed. Only a completed search can establish that it found no matches.

In an approved Telegram group, Brian can share a native search result when the current group approval covers all the evidence behind the reply. This also applies to an empty result. If Brian withholds a reply, a workspace member can ask in their linked direct message to use their individual access.

Each connected repository has its own paths. For example, two repositories can both contain `README.md`. Use the entry ID from search or browse to read or update the intended file. To narrow a search or browse request, pass its connected source UUID as `sourceId`, or `null` for manual entries. Manual entries can also share a path with a repository file.

Repository write errors after dispatch can carry `retrySafe: false` and `operationMayHaveExecuted: true` in tool-result metadata. Do not retry these writes blindly. Check the source first: the write may have landed, or a confirmed source write may still be missing from the local search mirror. A failed mirror does not undo a repository commit.

### Validate a local knowledge base

The `@use-brian/brian-kb` CLI reads a local directory without changing it.
Use `kb lint --json ./team-kb` for JSON output, `--quiet` for errors only,
and `--strict` to fail on warnings too. These boolean flags can appear before
or after the directory. Omitting the directory selects the current directory;
pass an explicit path when validating a different KB.

### Frontmatter strings and line endings

Single- and double-quoted scalar values stay strings, including `"true"`, `"123"`,
`"001"` and `""`. Unquoted boolean and numeric values retain their existing type
inference. LF and CRLF frontmatter are accepted without discarding fields, and
extracted body line endings are preserved. This is a supported YAML subset;
quoting does not enable full YAML syntax or escape interpolation.

### Sensitivity tiers

Each KB entry is tagged `public`, `internal`, or `confidential`. A synced entry takes its tier from an explicit valid `sensitivity:` frontmatter value (`public`, `internal`, or `confidential`); an absent or invalid value is not an explicit tier and gets the source's configured default (Studio -> Knowledge -> Clearance; `internal` unless changed). Explicit frontmatter always wins, so if you author markdown in a synced KB repo, stamp `sensitivity:` yourself whenever the source default is not what you mean. Changing a source's default re-syncs the whole source and re-stamps only the entries without an explicit tier.

The assistant's clearance gates what it can read across every channel, including the public API. To expose only public KB to API consumers, set the assistant's clearance to public; for an internal integration, use an assistant with the matching clearance.

### Self-maintaining sources

A synced source can run a maintenance agent (Studio -> Knowledge -> Self-maintain) that watches for drift and proposes KB updates. It is suggestion-first: every proposed write parks in the Approvals inbox, and nothing lands in the KB without a human approving it.

## How knowledge enters the brain

Ingestion runs in four stages: Conversation (every channel feeds the same pipeline; voice notes are transcribed on arrival) -> Extract (a background pass distils stable facts from each turn; mentions of yourself become identity candidates, mentions of others become entity candidates) -> Consolidate (a light pass dedups near-duplicates against existing memory and KB; a deep pass synthesises narratives, prunes stale rows, and adjusts confidence) -> Land (each row lands with tags, source, and a pointer to its episode).

### Durable application and recovery

Extraction success and application success are separate. A successful extraction freezes a normalized plan before derived entities, edges, memories, tasks, and finalization receipts are applied. Each item records a durable outcome, so a partial database or policy failure is visible instead of being mislabeled as a complete learning pass.

Studio -> Events shows incomplete application work. An authorized owner or administrator can confirm a retry there. Retry resumes only pending or retryable failed items from the same frozen plan; it does not rerun extraction, classifiers, embeddings, provider probes, or paid model work, and already-applied items are not written again. Held and rejected items remain intentional outcomes. Archived source episodes stay archived. Older episodes without a ledger are reported as `legacy_untracked`, never assumed complete.

## How the brain answers

Every turn fans in identity, relevant memories, knowledge base, tools and connectors, and the recent session, then composes one prompt (system prompt + selected context + tool catalogue + your turn). The model runs at the Standard / Pro / Max tier set in the chat header, or at a metered pay-per-use model profile when the workspace picked one (metered picks always pass an estimate-and-confirm step and bill 5 credits plus actual model cost). Background work (extraction, embedding, classifiers) always runs Standard. The reply streams back to your channel and the loop begins again at Extract.

## Under the surface

Memory and KB are the two surfaces you see in chat. Beneath them sits the brain (entities, edges, episodes, plus tasks, CRM rows, and files), which is what the assistant actually retrieves over.

## Notes for agents

- Memory is keyed to (user, assistant): the same person talking to two assistants accumulates two separate memory sets.
- The KB is workspace-scoped: any member's assistants can search the same entries, subject to the assistant's clearance.
- Clearance gates KB reads on every channel including the public API. An assistant set to `public` clearance cannot read `internal` or `confidential` entries.
- To append durable workspace facts programmatically, use `addKnowledgeEntry` (KB), not memory writes; memory is auto-extracted from conversation.

## Related

- [Brain (entities & episodes)](./brain.md)
- [Assistants](./assistants.md)
- [Workspaces & sharing](./workspaces.md)

When a member assistant derives a memory from canonical sources supplied by its caller, saveMemory preserves their restrictions and source links. A requested personal note stays personal even when the source is shared knowledge. A source change can withhold its dependent memories until review; stale source evidence is not permission to retry a write automatically. This applies to sources the current producer can identify and does not certify complete provenance across every input type.

### Learning from scoped corrections

Correction reflection uses versioned memory and brain verification receipts. It
keeps personal, assistant, clearance, department and project restrictions, and
separates incompatible audiences into different model batches. Editing a receipt
or its target can hold previously learned patterns until reviewed or regenerated
from current evidence. Whole-turn negative feedback keeps the exact assistant turn,
its initiating message, tool/read inputs and recalled memories in the same versioned
lineage. Procedural skill proposals likewise require a persisted canonical transcript
window, partition model inputs by the exact audience and preserve that evidence for
approval-time revalidation. Legacy receipts and unclassified skill inputs are withheld.
Workflow-origin procedural review remains unavailable until workflow definitions and
step outputs expose canonical scope receipts. This does not enable strict departmental
activation.

Retraction and soft-deletion reasons now use versioned correction receipts for
reflection. Learned patterns retain the saved and current target audience;
receipt/source changes or erasure invalidate their descendants. Older correction
receipts without saved scope are excluded, and snapshot/detail blobs are not
model inputs. Strict departmental isolation remains disabled until the complete
rollout barrier is met.

Department grant execution now carries separate read and mutation ceilings. A
read-only grant can support an audience-protected derived memory without enabling
source edits or live connector mutation. Canonical source RLS rechecks current
member permissions, including grant expiry/revocation, even for human reads. The
context picker can expose granted Teams without importing their foreign bundles.
This is still behind the incomplete departmental rollout gate; do not assume all
legacy endpoints or delivery/replay paths have completed acceptance.

The assistant Memory API carries the viewer's read and mutation ceilings through
edits, scope changes, verification and deletion. Read-only department access does
not authorize source changes. Pending-review lists and counts use the viewer's
scope before pagination. Personal scope changes retain the workspace partition;
workspace IDs are not a privacy toggle. Complete departmental activation remains
subject to the documented readiness barrier.

Department management commands now cover Team creation, metadata/archive,
read-package edits, membership and assistant audiences. Legacy Team and
page-sharing membership endpoints use the same service. Ordinary membership
changes preserve the current access mode; explicitly activating assigned mode
requires an administrator and complete departmental readiness. Read-package edits
change the ordinary membership package, including its existing mutation authority;
they are distinct from approved temporary read-only requests. The Settings
readiness display cannot treat v1 context checks alone as departmental readiness.

Person permission review is available in Settings > Department access > People.
`inspectWorkspaceAccess` returns a person's clearance, stored Team mode and separate
current read/membership reach only to that person or an administrator. Broad legacy
reach and owner/admin authority are displayed explicitly. `member.access.set` uses
the same canonical service for the UI and native tool, requires the reviewed policy
revision, and changes only an ordinary member's clearance and Team mode. It rejects
stale reviews, privileged targets and returning to legacy mode. Transitioning to
assigned mode requires complete departmental readiness. An unavailable release
keeps that transition blocked; the form is not evidence of strict isolation.

Department access tools now take an intent containing `command`, the inspected
`expectedPolicyRevision`, and a UUID `idempotencyKey`. Preserve the exact intent
when retrying. Confirmation prepares an immutable server review; execution consumes
that review and cannot create one silently. Web clients prepare at
`POST /api/workspaces/:workspaceId/access/command-review`, then apply
`{type: "access.command.apply", reviewId, payloadHash}` through `/access/commands`.
Reviews expire after fifteen minutes. Policy changes require a new review. A retry
of an applied review returns current filtered access without repeating its changes;
it does not replay an old privileged response. The legacy Team/assistant configuration and Team-kind page-sharing membership
adapters require the same saved review: attach `X-Brian-Access-Review-Id` and
`X-Brian-Access-Review-Hash` from the confirmed review. The shared CORS allowlist
accepts both headers. The route target, operation and body must match the saved
command; mismatch returns `access_review_changed` (409), including on replay.
Missing/malformed proof returns `access_review_required` (409). Omitted membership
`activateAssigned` is equivalent to false. Ordinary sharing-group membership
retains its existing contract. These adapters never prepare or confirm implicitly.

Retrying confirmation for an already-applied intent returns a receipt-only notice,
without replaying old permission details. Confirmation and execution both retain
the original intent identity, so a lost response does not require a new mutation.


Organization mutations now use the same saved-review lifecycle with a separate
intent: `{command, expectedRevision, expectedPolicyRevision, idempotencyKey}`.
Read `getOrganizationChart` for the chart revision and administrator-only
`initialization.policyRevision`. `updateOrganizationChart` prepares that intent
for per-call confirmation and execution consumes its existing review. For HTTP,
prepare at `POST /api/workspaces/:workspaceId/org-chart/command-review`, inspect
the exact unit/placement effects, and apply `{type:"org.command.apply",reviewId,
payloadHash}` at `/access/commands`. Raw `org.*` commands at the application
endpoint return `access_review_required` (409). Both revisions, current administrator
authority and the structural effects are rechecked. Stale revisions or changed
effects require a new review. Keep the original intent/receipt for uncertain-result
retries: a committed retry returns only the current filtered chart, and repeated
confirmation returns a receipt notice without old privileged effects. Organization
placement, reporting and accountability do not grant departmental data access.

Department access overview now returns the newest 50 authorized requests/grants
and independent `nextRequestCursor` / `nextGrantCursor` values. Continue with
`GET /api/workspaces/:workspaceId/access/requests` or `/access/grants`, passing
`after` and `expectedPolicyRevision` together; omit both to restart. Native
`inspectWorkspaceAccess` uses `{history:"requests"|"grants",after,expectedPolicyRevision}`
for the same service. Each page includes its policy revision, validity duration
and next cursor, without a total. Authorization precedes cursor lookup and limit.
A stale revision or unknown/inaccessible cursor returns `access_history_changed`
(409): discard the page and inspect the newest records. A grant history does not
become visible merely because the actor requested access for another beneficiary.
Old-request confirmation uses a direct authorized lookup rather than the overview
window. Mutation confirmation and application retain their saved-review contract.

### Native manual capture outcomes

Capture availability depends on the current surface and its governing capture
rule or workflow. A source or field holding response is not proof of an empty
knowledge base. Missing original execution authority holds a model-authored
manual update; it cannot fall back to human-authored admission. When the native
manual-capture path reports that a create or body replacement may have committed,
do not repeat it. Inspect the existing entry through a current
authorized read before deciding whether another write is needed. This guidance
does not enable a runtime profile that remains unqualified.


Source-backed assistant writes require the original initiating execution and complete consumed evidence. Missing or withdrawn caller, source or destination write authority blocks dispatch. Mirror publication preserves those source obligations; a local rollback cannot undo a source commit. Focused disposable PostgreSQL 18 tests under actual `app_user` verify repository create/update admission, immutable observation preservation, native-only worker refresh and post-effect uncertainty with fictional source I/O. Real provider operation and broader runtime/profile acceptance remain separate gates.

Repository updates preserve original observations through an immutable revision before changing the mirror head. A confirmed source write followed by failed mirror publication still requires reconciliation before any retry.

Automatic repository refresh can reconcile native-only published ancestry under current source-worker authority, bounded by the source binding and current member/field/query rights. Every original immutable observation remains attached. Refresh preserves those exact identities and versions in the canonical publication evidence. Prior-version capture validation completes before the mutable mirror head advances. Unsupported or external-protected ancestry stays held; refreshing never fabricates the initiating editor or authorizes blind retry after an uncertain repository effect.

### Source-backed Memory reads and relationship holds

Supported native member Memory point, search and index reads check current source
and field permission before returning results. An explicit released snapshot can
remain readable after ordinary source access is withdrawn, while its original
audience, release lifetime and revocation checks still apply. Do not treat an
earlier result or an empty search as lasting permission.

A protected Memory save can succeed while relationship links are held. Follow
the returned relationship status: an unlinked save does not establish a graph
edge. A protected CRM note anchor can be unavailable even when an ordinary
unlinked Memory save is supported. These paths do not certify source-backed
updates, background learning, graph propagation or recovery of unknown legacy
ancestry; do not bypass an unavailable path by copying its identifiers elsewhere.

### Original-authority Memory writes

Attended Memory create, successor updates and explicit Memory-to-Memory links
retain the original caller execution and complete current field/source evidence.
An update creates a new immutable successor; stale versions or withdrawn rights
refuse without a partial successor. A primary save may succeed while a requested
relationship is refused or uncertain. Follow the returned outcome, check an
uncertain relationship, and never repeat the primary save to retry its edge.
Background producers and other graph or collection paths need separate proof.

### Native correction uncertainty

An attended Memory retraction uses the original current authority and complete
reason evidence. If the correction may have committed but confirmation is
unavailable, do not repeat it. The acknowledgement does not grant access to the
invalidated Memory body or to a historical correction receipt.

### Current audit history

Historical Memory output is a current, permission-checked audit view. It does not
make withdrawn facts or their old read observations current again. Independent
source withdrawal, later holds and current field/role loss can refuse history.
Do not treat an empty result as permission to ignore a stale original input.


### Gradual learning (gated rollout)

Deployments with `BRIAN_MEMORY_LEARNING_V1=1` distinguish tentative candidates from
established memory. New admission is off by default pending qualification; once
metadata exists, disabling admission does not disable eligibility checks.
Existing unassessed memories keep their compatibility behavior.

A one-off request belongs in the current conversation. A source-verified durable
personal instruction can establish immediately. An inferred personal preference
requires at least three distinct observations across two independent source
groups within 30 days, without unresolved contradictions, or explicit human
confirmation. Retrieval and useful recalls do not count as evidence.

Use the tool schema available on that deployment. When `saveMemory` exposes
`learning`, it accepts intent, the actual current-user quote, bounded applicability
and optional validity timestamps. Message identity, speaker and evidence receipts
are supplied and checked by the host. External/machine text cannot impersonate a
human observation. `memory_source_mismatch` refuses unsupported attribution;
`memory_evidence_replayed` refuses resurrection of a forgotten observation.

Candidates are inspectable in Brain review and through `getMemory` with `review`
where that schema is available. Review does not bypass access checks or confirm
a preference. Ordinary retrieval excludes tentative, retired, expired and
nonmatching memories. Missing context does not satisfy a Project, task, operation
or activity constraint. Summaries retain source restrictions and evidence floors.

For learned-memory corrections, use the supported Brain review/confirmation path
or an available confirmed `updateBrainEntry` operation. Its `memoryLearning` patch
can change applicability and explicit UTC validity; it cannot grant visibility.
Do not retry a refused ordinary update as a duplicate create. Use successor IDs
returned by successful versioned edits. Semantic expiry is separate from version
history and stops applying at its exclusive upper timestamp.

Qualification is incomplete: the ordinary chat path following a memory-index
read can still be refused with `scope_source_changed`. This also reproduces on
the pre-change writer. Keep admission disabled until the source-publication
contract and complete live journey are qualified; do not work around the refusal.
