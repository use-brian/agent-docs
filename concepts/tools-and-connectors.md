---
title: Connectors & schedules
description: Connectors expose third-party APIs as per-tool-governed capabilities; scheduled tasks let the assistant run jobs on its own.
tags: [concepts, tools]
canonical: https://usebrian.ai/docs/tools
---

> Human-readable version: https://usebrian.ai/docs/tools

Tools give your assistant the ability to do things, not just talk. Connectors expose third-party APIs (Google Calendar, Gmail, Notion, GitHub, and more). Scheduled tasks let the assistant run jobs on its own.

## Feature walkthroughs

These are illustrative, step-by-step examples. They are not claims that a run, send, or publication has occurred.

### Connect a service

Give Brian access to an account you use for work.

1. Open Studio → Connectors. Use Add connector → Browse directory to find a new service, or select one already listed.
2. Complete its sign-in or credential setup and check the account and permissions being granted.
3. Ask Brian to read something from the service. On updated web chat servers, you can ask in a new chat or a follow-up. Brian loads the tools allowed for this turn and uses the matching connector. If the read is unavailable, check the connection and the assistant's tool permissions.

**What to check:** Brian can read the intended account through the connected service. Available actions depend on the connected account and its Allow, Ask or Block setting for each tool.

### Control tool permissions

Decide what Brian may do automatically and what needs review.

1. Open the assistant's Tools settings and locate the connected service's actions.
2. Set the relevant action to Allow, Ask or Block. Start with Ask for an action whose result you want to review.
3. Request that action and inspect the approval if one is required. Check its inputs before allowing it.

**What to check:** Allow permits the action within its other rules, Ask requires review, and Block prevents it. A connector connection alone does not grant every action.

### Schedule recurring work

Run an assistant request at a chosen time and destination.

1. Tell Brian what to do, how often, the timezone and where the result should be delivered.
2. Ask Brian to show the saved schedule. Check the next run, instructions, assistant and destination.

   > Example request: Every Monday at 9:00 AM Asia/Hong_Kong, summarize my open tasks in this chat. Show me the saved schedule and next run time.

3. Inspect a run result, then pause or remove the schedule when it is no longer needed.

**What to check:** A scheduled job runs an assistant turn and may consume credits. A task due date only tracks a commitment; it does not create a timer.

When a user asks Brian to use a connected service and its operation is missing from the current tools, call `loadAvailableTools` with a `query` describing the service and operation, on servers that offer this parameter. This works in interactive web chat and eligible messaging chats. Choose the returned account and call `mcp_call` with its exact `server`, `tool` and required arguments. A fully specified Calendar event takes those two tool calls. Use recent dialogue to resolve the booking details and ask for any missing date, time or account. The chosen connection's Allow, Ask or Block policy applies at execution.

On servers offering `discoverAvailableTools`, use it for a question about access to an operation missing from the initial tool list. It checks metadata for the current sender, assistant and audience. A match identifies a tool the turn can load under current permissions. Loading a connector tool can use the information already in the conversation. Read the source to answer questions about its contents. If the availability check fails, report that access could not be verified. In a shared topic, use the available workspace archive search or listing in the topic. The tool description names its connected sources. Check discovery when the source is missing. A linked private chat can access the speaker’s personal archive. Live sync has its own status.

Brian prepares the connector accounts available to this chat before the first model request. A connector can appear in that catalog before its operations have loaded. When Brian indicates that discovery is required, use `loadAvailableTools` with the connector and requested operation in the same turn. Use the returned route for the data lookup. A newly granted account is available on the next turn. If the connector withdraws the operation or its current permissions cannot be verified, report that the lookup could not be completed.

In an attended workspace chat, Brian can list recent conversations you can read with assistants you can use. In a shared room, this lookup stays in that room. Research run lookup shows the status and dates of runs from those conversations. Use conversation history to read messages available to the current chat.

For “check all chats”, call `reviewChatHistory` when the chat offers it. Supply the message send-date range, the source and the question to answer. Put the dates of the events you are looking for in the question. Report the tool’s reviewed count, any unreadable attachments and any interruption. Ranked hits from `searchChatHistory` can answer a targeted lookup. They cannot establish that every archived message was checked.

Brian can answer a self-contained chat message immediately. For a follow-up or
an action, Brian can use `readChatHistory` to load permitted conversation context
and discover tools during the same turn. The progress label is **Checking chat
history**. On Telegram, the first page includes the retained quote when
available. A link supplied in the current message or found in an accessible
quote can be opened directly with an available public lookup tool. For
unresolved references to earlier dialogue, follow the text cursor. Full context
provides attachments, other referenced material beyond text, complete history
or additional tools. The actor and destination determine which history and
tools are available. Connector actions keep their configured approval
requirements. [Telegram history](channels.md#telegram-byo-bot)

On Telegram, an optional history read can return `history_capture_interrupted`. Use facts already verified in the current conversation or earlier successful reads to answer what you can. Ask for the specific missing detail when it matters. This closing response has no available tools.

## Everyday workflow

1. **Connect a service.** Open Studio → Connectors. For a new service, use Add connector → Browse directory, then complete its connection setup.
2. **Choose what Brian can do.** Use the assistant's Tools tab to control access. Set each action to allow, ask, or block.
3. **Schedule recurring work.** Ask for a recurring job and check its schedule. Use workspace Tasks for commitments you want to track.

## Connectors (MCP)

Connect a service from Studio -> Connectors. Each connector exposes a set of tools (for example Google Calendar exposes `googleCalendarCreateEvent`, `googleCalendarListEvents`, etc.). After connecting, you decide which tools each assistant can use from the assistant's Tools tab. Workspace Files, Office, and Computer Use are first-party built-in primitives (no external account); most of the rest authenticate via OAuth or a personal access token.

Search the operations indexed for a specific connected account with `connector:<instance-id>` followed by optional
operation keywords. If a complete catalog says that instance is unavailable in this
chat, check the chat department and assistant's connector setup. Repeating the same
search or switching to an unrelated account cannot verify source data. If the catalog
reports a discovery failure, report that access could not be verified. Search by
capability for shared tools that select an account by argument, such as Assistant Email.

### Official built-in connectors

| Connector | Notes |
|---|---|
| Google Calendar | Calendar only. Use `googleCalendarListEventColors` before marking an event, then pass an exact returned `eventLabelId` (preferred named label) or legacy `colorId` to create/update. The connector can apply or clear existing labels and colours, but it does not create or edit calendar label definitions. |
| Gmail | **Send only** - one tool, `gmailSendMessage` (approval-gated, sends as the connected Google account or a verified "Send mail as" alias, and can attach workspace files as real MIME parts). It **cannot read, list, or search mail**: the OAuth grant requests `gmail.send` and nothing else, so the connector only supports sending. To read a mailbox use Company Email (IMAP) or Assistant Email below. |
| Notion | |
| Google Drive, Docs, Sheets & Slides | Connect with Brian for Google-enforced per-file access, or bring an Internal Google Workspace OAuth app for `drive.readonly`. When registering your own OAuth app from desktop, copy the HTTPS redirect URI shown in Studio for the selected Brian deployment. Complete Google consent in the system browser and return to the same desktop workspace. BYO connections choose Entire Drive or up to 50 recursive root folders per Brian workspace. Folder scoping is enforced by Brian, not by Google OAuth. Brian builds a metadata-only search catalog in the background and deep-enriches a file version only after a useful content read. |
| GitHub | |
| Fathom | |
| Shopify | Full store operator surface: 22 reads, 17 writes behind approval, and 4 destructive verbs behind approval cards. This includes typed, privacy-preserving customer-segment preview and creation for campaigns. Optional ambient ingest: store events flow into the brain with a daily digest and can trigger workflows (OAuth-connected stores only). Connect per store via OAuth or a pasted Admin API access token (`shpat_...`); each store is its own connector instance. Order history is limited to roughly the last 60 days until Shopify grants the app extended access; customer PII fields may be null until the protected-data review clears. |
| WordPress | Managed-content surface: `wordpressGetManagedPage` reads named text/image slots; `wordpressUpdatePageText` and `wordpressReplacePageImage` are approval-gated writes. Requires the OSS Use Brian Bridge plugin plus a WordPress Application Password. Site/theme code explicitly registers every writable slot; the connector cannot edit arbitrary posts, HTML, metadata, options, themes, plugins, or selectors. Image replacement uploads a new Media Library attachment, checks the current page revision and attachment ID, and retains the previous attachment for rollback. Each site is its own connector instance. |
| Google Search Console | Read-only over a bring-your-own Google service-account key that the workspace pastes (no Google OAuth): `searchConsoleListSites` (properties + permission level), `searchConsoleQuery` (clicks / impressions / CTR / position by `query`, `page`, `country`, `device`, `date`, `searchAppearance` over a date range, optional AND filters, `searchType`, paging via `startRow` / `nextStartRow`), `searchConsoleInspectUrl` (index verdict, coverage / crawl state, canonicals), `searchConsoleListSitemaps`. Every tool takes an optional `siteUrl`; omit it to use the property chosen at connect time, or pass one of the `siteUrl` values `searchConsoleListSites` returns verbatim (`sc-domain:example.com` and `https://example.com/` are different properties). The service-account email must be added as a Restricted user of each property in Search Console. No writes; unmetered. One instance per service account. |
| Company Email (IMAP) | The user's own corporate mailbox over IMAP/SMTP - any provider, with Alibaba enterprise mail auto-detected from the address. Connect with the work email plus an app password (client security password); the credential is verified live before it is stored. Tools: `imapSearchMessages` (INBOX + Sent, threaded results), `imapGetMessage`, `imapSendMessage` (approval-gated, sends as the user), `imapSaveAttachment` (save one email attachment into the workspace as a file, then deliver it with `sendFile`; on request only, 45 MB max, which is exactly the messaging-channel document limit), `syncMailboxNow` (pull new mail into the searchable archive on demand), and `searchEmailArchive` (semantic recall over the opt-in full-mailbox archive). Multiple mailboxes can be connected; every tool takes an optional `account` (the mailbox email) and defaults to the primary (first-connected) one. Each archive is private to its owner. Distinct from Gmail (the user's Google account) and Assistant Email (the assistant's own address) - no lane substitutes for another. Once the send tool succeeds, confirm the email was sent. Approval alone does not confirm a send. |
| Workspace Files | Built-in primitive; no external account. |
| Office | Built-in primitive; create, read, and revise Brian-native Documents, Presentations, and Spreadsheets in the workspace. |
| Computer Use | Built-in primitive; a controlled browser (the user's own Chrome via the Use Brian extension for account-sensitive sites, or a cloud browser for public ones). Sends require approval. |
| Google Cloud Storage | Bring-your-own storage via a service-account key; exposes no assistant tools. |

For recent Company Email, call `imapSearchMessages` with `since` (and optional exclusive `before`). An authorized attended chat can search its primary mailbox before retrieving chat history. A result identified as synced includes the observation time. To check the mailbox at the provider now, set `live: true`. Search uses live IMAP automatically if the requested dates or folders lack verified coverage.

### Google Calendar result pages

`googleCalendarListEvents` returns a projected event array for a complete initial
page. Partial or continuation pages return an object with `events`,
`complete: false`, the effective `calendarId` and `timeMin`, optional `timeMax`
and `query`, and `nextPageToken` when more results remain. Continue by passing
that token as `pageToken` with the same scope. A short or empty page can still
have more results; never infer completeness from its length. Continuation
requires the original `timeMin`, so the lower bound cannot drift to a new now.
Omitting `timeMax` means no upper bound, not seven days. Calendar selection
within an account remains separate from selecting a connected account's tool.

### Google Maps location intelligence

Google Maps is a deployment-keyed first-party read capability, not a user connector and not an OAuth account. When the deployment sets `GOOGLE_MAPS_SERVER_API_KEY`, Brian can discover three canonical tools on demand:

| Tool | Use |
|---|---|
| `googleMapsSearchPlaces` | Find current places, businesses, addresses, and points of interest. |
| `googleMapsLookupWeather` | Read current, hourly, or daily weather for an address, Place ID, or coordinates. |
| `googleMapsComputeRoute` | Compute current walking or driving distance and duration between two locations. |

Maps results are current evidence, not durable workspace facts. Cite the Google source links returned with the result. Refresh hours, ratings, weather, and route duration rather than saving them to memory. A Google Place ID may be persisted alongside user-owned aliases or notes. The Maps tools never perform a Calendar, CRM, memory, or workflow write; use the separately governed write tool after the user chooses an option.

### Shopify campaign audiences

The Shopify connector exposes two purpose-built audience tools for campaign preparation:

| Tool | Class | Behavior |
|---|---|---|
| `shopifyPreviewCustomerSegment` | Read | Accepts `all_subscribers` or `product_buyers` plus up to 500 product IDs. Returns the generated Shopify segment query and aggregate `total_count`, never customer records or email addresses. |
| `shopifyCreateCustomerSegment` | Write | Creates or reuses an exact matching saved segment and returns its ID, name, canonical query, reuse status, and Shopify Admin URL. Requires the connector action grant and approval according to the assistant's tool policy. |

Both tools always add `email_subscription_status = 'SUBSCRIBED'`. Product-buyer audiences use Shopify's lifetime `products_purchased` predicate without a date constraint, so the tools do not need `read_all_orders`. They accept only the typed audience definition and never accept raw ShopifyQL.

The Shopify mini app's Campaign tab uses these tools to prepare a restock campaign package. It also creates the time-limited discount code, drafts editable copy, and lets the merchant choose a featured product photo while reviewing a live message preview. `shopifyListProducts` and `shopifyGetProduct` return `featured_image_url` and `featured_image_alt` when Shopify has a featured image. The prepared package carries the image URL for the merchant to add manually in Shopify Messaging. Shopify Messaging remains the final testing, scheduling, compliance, and send surface; the connector does not attach the image or send a Shopify Messaging campaign through the Admin API.

### Built-in primitives and their off switch

Workspace Files, Office, and Computer Use are built-in primitives: first-party connectors with no external account, no OAuth, and no credential. They are on by default for every assistant, and each can be switched off per assistant from the assistant's Tools tab. Studio -> Connectors shows them under a neutral "Built-in" pill with no on/off control there, because the switch is per-assistant.

Switching a primitive off removes its tools from that assistant entirely: the tools are absent from the toolset, not present-but-blocked, and the prompt text advertising the capability goes with them. The switch holds on every path - chat, messaging channels, the public API, scheduled work, and assistant-to-assistant calls. Per-tool allow/ask/block policy still governs whatever tools remain when the primitive is on.

## Per-tool policy

Three modes per tool:

| Policy | Behavior |
|---|---|
| Allow | Runs without asking. |
| Ask | Confirms in chat before running each time. |
| Block | Never runs. |

Read tools default to Allow; write and destructive tools default to Ask. You can change the defaults per assistant.

For a self-contained lookup in a member chat, Brian can use its available web search, page reader and calculator on the first step. It can request earlier messages if your question refers to them. The assistant’s tool settings still apply.

The same candidate-tool, assistant capability, connector grant, scope, and
Allow/Ask/Block binding is applied before model execution in web chat,
messaging channels, public API turns, and assistant-to-assistant calls.
Scheduled workflows and direct workflow tools carry the same validated live
authority. A credential owner or billing owner is attribution only and does
not become the acting principal or widen tool access. Delegated and nested
work can retain or narrow its caller's access, never broaden it; if authority
changes during a run, start a new request instead of retrying through another
surface.

For Gmail, Company Email (IMAP), and Assistant Email send/draft tools, this configured policy applies to the selected enabled connection. Ask freezes the exact recipients, subject, body, and attachments for confirmation; Allow executes without that pause; Block refuses. A sensitivity label or audit classifier may annotate the approval/audit record but does not add a hidden veto after admission. The action can still fail for an objective reason such as an unreadable attachment, size limit, invalid sender, expired credential, or provider rejection.

### Tool policy matrix

Defaults by tool class, all overridable per assistant from the Tools tab:

| Tool class | Example | Default |
|---|---|---|
| Read | List events, search Notion, fetch a URL | Allow |
| Write | Send email, create event, write a page | Ask |
| Destructive | Delete event, archive thread, drop a row | Ask |

## Scheduled tasks

Tell your assistant when to run something: "every weekday at 9am, summarize the team's Slack" or "follow up with the Acme lead in two hours." Use Brian schedules a cron job that runs on its own session, executes tools, and delivers the result via your preferred channel.

Where to see them: scheduled work lives on the Workflow surface. Each scheduled workflow shows its cadence and last run; pause, edit, or delete it there. Jobs survive restarts.

## Not to be confused with workspace Tasks

Scheduled tasks are timed jobs. They fire on a cron and run an assistant turn. Workspace Tasks (see the Tasks page) are the brain primitive: durable forward-commitments the assistant tracks for you. Different things; an assistant can use one to remember to schedule the other.

## Notes for agents

- A tool that is `Block` never runs, and write/destructive tools default to Ask, so a write action may pause for user confirmation before it executes. Do not assume a write succeeded until the confirmation resolves.
- For an admitted email send/draft, do not invent a second confidentiality-policy refusal. Follow the selected connection’s Allow/Ask/Block policy and report only objective execution failures returned by the tool.
- Connector tools only exist after the service is connected in Studio -> Connectors and enabled for the assistant in its Tools tab. Never reference a connector tool that has not been connected.
- On a selected-folder Google Drive connection, `googleDriveListFiles` searches Brian's active metadata catalog by file name and folder path. It does not run an account-wide Google full-text query, and reads outside the active folder snapshot are refused. Do not retry an out-of-scope file id; ask the workspace owner to update the Drive scope.
- Workspace Files, Office, and Computer Use are built-in primitives and need no external account. Google Maps is a separate deployment-keyed read capability. Other tool-exposing connectors require OAuth or a personal access token.
- `createOfficeArtifact` requires an admitted template plus the outcome and audience. Its optional `additionalContext` accepts facts, constraints, examples, or reference URLs for that one artifact. Company website setup belongs to guided template creation and is not repeated in the artifact tool.
- `resumeOfficeGeneration` selects one published template version to resume an empty draft paused for template selection. Read `getOfficeArtifact` for the job ID and permitted `templateChoices`; recovery preserves the existing draft and execution protections and requires the initiating user with Edit authority.
- `getOfficeArtifact` returns one bounded permission-filtered page of stable section, object, slide, theme, master, layout, worksheet, cell, and image target IDs. When it returns `nextTargetOffset`, read the next page with that offset before revising a later target. `reviseOfficeArtifact` requires at least one returned ID (or a target selected by the user in the editor) and applies only supported canonical commands inside that boundary. It can edit Document structure/formatting/page setup, Presentation objects/layout/ordering, and Spreadsheet values/formulas/formatting/sheet structure. If the artifact advances before the job runs, the validated command batch becomes a proposal instead of overwriting intervening edits. It does not control editor chrome or authorize export, sharing, sending, or publishing.
- If a file, office, or browser tool you expect is missing, the primitive may be switched off for that assistant. That is a configuration state, not a product limitation: the owner re-enables it on the assistant's Tools tab.
- "Every weekday at 9am..." style requests create a scheduled task (a cron job on the assistant), which is distinct from a workspace Task.
- `getIngestApplication` reads the durable extraction/application status for a visible Episode, including safe item outcomes and the frozen plan hash. `retryIngestApplication` requires attended confirmation and the exact returned run ID and plan hash. It resumes only unfinished writes and performs no new extraction or paid model work. These recovery tools are intentionally absent from unbound external-client surfaces; use Studio -> Events from an authenticated workspace instead.
- Extracted contacts and companies follow the source’s sharing restrictions. Studio Events explains when Brian held a change to an existing CRM record because it could not keep a verified link to the source.
- In Studio Events, use **Older runs** to reach an earlier extraction attempt. **Retry unfinished** can recheck a past entity alias conflict while preserving records already saved. When Brian cannot establish which entity a name refers to, it holds the affected record and dependent relationships. Studio also explains when an update was held to preserve the source’s sharing restrictions. Check the held count even when processing has finished.

## Related

- [Tasks](./tasks.md)
- [Workflows](./workflows.md)
- [Channels](./channels.md)

## Per-assistant mini-app tool access

Users configure Page, Office, Browse, Tasks, CRM, and Feed under Assistant >
Tools > Mini apps. Each app has a master switch and separate Read and Write
tool-set switches. A disabled app or set removes its tools from the assistant's
available tool list and refuses stale calls. Turning the app back on preserves
its previous set selections. These controls are independent of workspace Home
navigation and do not grant connector credentials or bypass tool confirmations.
If an expected tool is unavailable, ask the user to enable the relevant app and
tool set for that assistant instead of retrying an unavailable tool name.

## Organization directory operations

Authenticated attended conversations can discover `getOrganizationChart` and
`updateOrganizationChart`. The read returns only the human actor's permitted directory.
The write uses the same typed commands and optimistic versions as Workspace >
Organization, requires current workspace owner/admin authority and per-call human
confirmation, and changes structure or directory visibility only. Department membership,
clearance and content access are separate operations. Billing-owner identity does not
authorize either operation. These administration tools do not currently accept unbound
programmatic credentials or autonomous/callee identities.

Workspace access operations: `inspectWorkspaceAccess`, `requestWorkspaceAccess`, and `manageWorkspaceAccess` use the same authority checks as Settings > Department access. They require a verified human in the current attended conversation. Read grants never confer mutation authority; decisions require the current reviewed policy revision and immutable request hash/version. Unbound programmatic credentials cannot invoke these administrative operations.

Administrators can refresh the independent reviewer of a pending access request using `manageWorkspaceAccess` with `access.request.assign`. Manager changes reevaluate pending reviewers. A stale review must be inspected again before deciding; an unavailable independent reviewer leaves the request pending and unassigned.


### Reviewed organization initialization

Owners/admins can inspect the `initialization` metadata returned by
`getOrganizationChart` and explicitly choose a person or assistant and one of their
direct Team assignments. `updateOrganizationChart` accepts `org.initialize.subject`
with `subjectId`, `kind`, `teamId`, `expectedRevision` and `expectedPolicyRevision`.
Confirm the selected subject, primary placement and whether a members-only root
unit must be created. Existing linked units are reused. Missing or stale assignments
return `organization_conflict`; refresh and review again. No primary Team is guessed,
no reporting/accountable relationship is inferred, and no data permission changes.
Setup metadata is absent for non-admin callers. The web path is Organization >
Use department assignments. This directory setup does not activate departmental
read grants or strict isolation.

### Departmental connector exposure

A departmental read grant does not by itself make that department's live
connector tools available. The server also requires mutation authority for the
connector's entire scope. A tool's read-only description is not an exception.
Generic custom HTTP, CLI, and official-provider catalogs have no verified
provider-root adapter, so they are available only to a company-wide turn. A
matching Team/Project label does not make their full provider catalog safe, and
the server withholds it before discovery or credential loading. Do not retry
through another connector or assistant to bypass unavailable scope. Native OCR
and CRM delivery are explicit fixed-operation exceptions: OCR receives one exact
Brian-read PDF, while CRM delivery admits one locked mailbox and prepared outbound
action without exposing mailbox reads. Both retain their initiating mutation
ceiling and current policy checks; older OCR jobs without that ceiling require a
new preflight.
These checks remain mandatory after strict activation. Readiness and connector
eligibility do not activate a workspace; activation is a separate saved and
confirmed owner/admin command after complete inventory review.

Structured PDF extraction is two-step. `prepareDocumentExtraction` performs the
cheap exact-file and connector-health preflight and returns the maximum bytes/pages,
processing warning, selected connector, and fixed OCR operation set; it does not
upload the PDF or start OCR. `startDocumentExtraction` always needs a one-operation
human confirmation, including when its tool policy is Allow. ASK also confirms,
BLOCK refuses, and approval is never persistent. Temporary read reach may preflight
and inspect completed evidence while current, but cannot start/background OCR,
publish its evidence archive, create an Office proposal, or accept one. Those
paths require current mutation reach for the exact source, current connector or
destination authority, and fresh evidence after every remote response. An
uncertain submission is not retry-safe; prepare a new extraction instead.

### Workspace file publication

`fileAppend` publishes a new version and returns its new file ID. The old object
remains unchanged for history. Use the returned ID or durable path for subsequent
operations. Concurrent edits or a changed source scope return a conflict: read the
current file before making a new edit; deleting the file is not conflict recovery.
An unconfirmed publication returns `file_publication_uncertain` with
`retrySafe: false`. Inspect the current file before retrying because the publication
may already have succeeded. Read-only departmental reach does not authorize an
append, metadata edit or deletion. Derived writes retain their accumulated scope
and sensitivity. These protections apply in every classification mode and do not
activate strict mode by themselves.

### Memory version IDs

A successful `saveMemory` update returns the successor ID. Use that ID for the
next edit; the previous ID identifies a retired version. Memory reads and save
results carry server-owned source evidence outside the model-facing data. Do not
supply source IDs, classification metadata or derivation fields in tool arguments
to claim authority. This source tracking is part of the strict-readiness coverage
manifest. It does not activate strict mode by itself.

### Classification review impact

Administrator classification previews include an immutable, content-free list of
known descendant memories. Inspect the saved review before applying it; Brian's
confirmation shows unique affected IDs and how many were already held. A changed
dependency set requires a fresh preview. Earlier previews without impact evidence
remain inspectable and cancellable but cannot apply. A selection may contain up
to 100 sources and affect at most 500 known memories; use smaller batches when
the limit is exceeded. Unknown lineage remains held or requires explicit review.
A completed current inventory contributes to readiness, but activation remains a
separate saved and confirmed owner/admin command.

### Task mutation boundaries

Task creation and updates require mutation authority; a departmental read grant
alone cannot authorize them. Updates retain existing and known input sensitivity,
Team/Project restrictions and private visibility. Incompatible private sources
are refused. A duplicate create only reuses a task with matching content, scope,
author and recorded provenance; active Project admission still applies.
The server rechecks current member Teams for creation, deduplication, edits and
child moves, even without an assistant context. An older assistant envelope cannot
restore removed Team reach or clearance on a source edit. Inherited destination
Teams also require current membership.
Task updates return a successor ID. Use it for subsequent edits. If related
records cannot be updated under current authority, the transaction rolls back
and Brian asks you to refresh and review access before trying a new edit.
History checks each version independently. Server-owned task source evidence
tracks known inputs. The complete isolation manifest also verifies turn evidence;
neither mechanism activates strict mode by itself.

## LinkedIn Feed publishing

LinkedIn publishing is a Feed capability, not a generic MCP connector. Choose an
explicit personal or company Page destination on the canonical draft. A personal
identity and several Pages can coexist; reconnecting does not replace the author
of an approved draft. Personal workspace publishing requires the connector
owner's explicit grant.

Use the exact converted preview, then confirm the whole revision and authorize
its public release before publishing. Publication tools accept the saved revision
and its preview hash, never arbitrary replacement text. Source, target or image
changes require new approval. Preserve all ordered images and alt text; link
posts use their explicit link metadata and optional thumbnail.

After an ambiguous send, inspect delivery status and check LinkedIn. Do not retry
with a new key. The observed post URL can be recorded as operator-confirmed
evidence through the same reconciliation command used by the UI.

Native newsletter editions remain manual: prepare rich/plain text and the ZIP
with cover/body images, publish in LinkedIn's editor, then explicitly record the
actual edition URL. Copy/export/opening the editor never marks an edition posted.
An optional promotional link post is a separate draft with its own approval.
Managed provider activation stays disabled until app approvals and credentialed
smoke tests are complete; capability responses are authoritative.

### Brain verification and deletion boundaries

Generic Brain verification/deletion and assistant-memory confirmation require current
source access and independent mutation authority. Read-only reach cannot confirm, delete or reject an entry.
An inaccessible, absent or foreign entry returns the same not-found response;
bulk deletion reports only entries actually deleted. A denied action creates no
verification receipt, rejection tombstone or goal change.

New verification receipts retain server-captured source restrictions. App-role
receipt and corresponding journal reads require both current source access and
that retained scope, so later declassification does not widen historical evidence.
Legacy unclassified receipts are not exposed by these policies. This is a bounded
implementation: full correction/rejection derivation and privileged audit consumers
remain outside these verification operations. Departmental read grants and strict
activation remain governed by current server readiness, complete inventory review
and the separate confirmed activation command.


Departmental inspection accepts `explain` with optional `memberId`, `assistantId`,
`contextTeamId`, `contextProjectId`, `targetTeamId`, `action` (`read` or `edit`) and
`sensitivity`. Only administrators may select another member. The result explains
separate read/mutation ceilings and independent active grant paths; it does not
bypass resource visibility or authorize edits. Unknown and unavailable directory
references return the same error. The explanation includes current authorized assistant and Project choices. A null read/edit Team list means unrestricted Team reach; an empty list means General-only reach. Neither value bypasses other resource gates. `history:"events"` inspects the filtered audit
with the same `after` / `expectedPolicyRevision` continuation protocol as requests
and grants. Raw audit payloads and content are not returned. Both operations use
the current verified human and server policy, not an assistant owner's authority.


Workspace assistant clearance changes use the `assistant.clearance.set` command
(`assistantId`, `clearance`) through the existing saved command review and apply
protocol. Current workspace owner/admin or direct assistant-owner membership is
required again at application. The legacy assistant PATCH adapter accepts only a
clearance-only body with matching `X-Brian-Access-Review-Id` and
`X-Brian-Access-Review-Hash` headers; raw workspace clearance PATCH is refused.
A cancelled review makes no change. Saved-review replay is idempotent.


Access explanations in a running conversation are also bounded by that
conversation's server-held execution ceiling. Current human grants and a broader
selected assistant cannot widen its read, edit, sensitivity or Project limits.
The web preview describes current permissions; existing conversations can be
narrower. Independent human grant paths do not override the final intersection.


Use `inspectWorkspaceAccess` with `registry:true` for the department editor's
current registry snapshot (HTTP: `GET /api/workspaces/:workspaceId/access/registry`).
It contains only authorized department metadata, assignment references, visible
people/assistants and linked org units, plus current admin capability, revision,
expiry and the existing request-duration policy. It returns no emails, content or
hidden counts. `registry` cannot be combined with `explain` or history selectors.


Durable workspace-file text and byte reads recheck current authority and source
revision after fetching storage, before returning content. A revoked, changed or
unavailable source returns not-found. Doc-media GETs return authenticated no-store
bytes for every backend, including `?redirect=0`; clients must not expect a signed
storage URL. Images/downloads use a local object URL after the authorized read.

Cached durable doc-media displays must honor `X-Brian-Media-Valid-For-Ms`
(after subtracting the full request time) and purge on identity/authority changes.
This exposed response header bounds local display; it is not a storage capability
and cannot authorize a later read. The server rechecks the source revision and
current canonical read predicate before issuing it.

This lifetime also applies to Feed and campaign previews and to byte-only reads.
A durable media download starts on user action and verifies the same mounted
viewer/workspace, current cache ownership and unexpired admission after reading
the body. An invalidated or detached late response must not trigger a browser
download. Object URLs remain cache-owned so downloading does not revoke an
active preview.

Temporary file-cache previews use authenticated no-store byte reads with the same
current-source and display-lifetime checks. Both original and converted PDF reads
require `workspaceId` and authentication; retained IDs or old `sig` values do not
authorize them. The compatibility `/api/files/:id/preview-url` endpoint returns
`{url, requiresAuth:true}`, an authenticated locator, never a signed capability.
The browser uses separate original/PDF cache keys, purges on authority or identity
changes, and discards expired or detached results. Conversion rechecks source
revision and current permission before delivering bytes.


## Browser download protection

`browserReadDownload` requires interactive approval and saves a supported completed download as a durable file. Saving preserves the original browser task's private ownership, department and Project labels, and source evidence. Approval does not broaden access. The file remains after the browser task stops.

The host binds the exact active task before transferring bytes. Task replacement, revoked human or assistant access, a changed profile, or unavailable source evidence refuses the save. A stronger human caller cannot replace the original assistant's authority. Automatic cloud download saves use the same source-preserving file admission; failed publication marks task completion failed. Legacy tasks without complete history and invocation-only origins still require supported qualification/recovery paths; do not treat a refusal as a successful save or retry an uncertain operation blindly.

Browser saves also guard the retained task history at publication. If an in-memory task is currently saving a download, a competing task action can return a retry-safe busy result. Wait for that save to finish and check the action result before retrying. A refusal at new-input admission occurs before dispatch; a later bookkeeping refusal does not prove that no browser operation ran.


## Association operational scope

Association order, registration and membership reads and commands preserve both saved source protection and current source access. Department permission does not override the executing assistant's Project or assistant-visibility limits. Lists and totals omit records outside those limits; direct access and writes refuse them. A source becoming less restricted does not broaden an existing operational record. A lower General clearance does not lower a separate authorized department clearance.

New Association operational records retain their source protection and use canonical destination admission. A General source is not an explicit choice to publish operational data in General: an active department context is added, or the writer's home department applies when neither source nor context supplies one. Existing records keep their saved protection on retries. Missing destination authority refuses creation atomically. Unbound legacy provider credentials remain unavailable under v2 until a supported binding is established.

Discounted membership checkout reservation, replay and provider binding require the contact's current access and the checkout's saved protection. Provider settlement preserves that protection in the membership, including after the contact becomes less restricted. Receipt replay renews membership access. Legacy checkouts without trustworthy source evidence are unavailable under v2 pending recovery; a provider reference or receipt ID alone does not authorize access.


## Connection intent and health

A configured connector can still need attention. "Reconnect needed" means
authentication or provider permissions need attention; check the provider grant
and reconnect through the existing setup. "Not syncing" is a different state and does not by itself
mean the credential needs replacing. Studio shows these states in the connector
list and detail panels.

Saving a document and delivering it to a channel are separate operations. A
source-permission refusal means the save did not complete. An uncertain save
outcome must be inspected before retrying. Confidential files retain their
protection and require a supported delivery surface.


### Independent source obligations in native descendants (qualification pending)

A native derivative does not become an independent permission grant. Common
caller and audience evidence checks recover its immutable external source
observations, including native predecessor versions. Reuse needs a fresh source
`context` receipt; delivery needs a separate current `deliver` receipt for the
recipient. Retention and context receipts cannot authorize delivery. Missing,
changed, oversized or unverifiable ancestry withholds the result. Hosts prepare
source proof before canonical writes and pin it in the same transaction. The
admitted metadata reader can see that transaction's new lineage without exposing
raw observation tables. This is a local guard checkpoint; complete application,
background, payload-reader and destination adapters remain unqualified. Protected
issuance and runtime activation remain disabled.


Within one canonical SQL operation, the host prepares each required source action
before the transaction and pins its receipt before write locks. Selecting an
already pinned action later in that exact transaction rechecks its saved request
digest, actor, receipt expiry, native authority and transaction-visible ancestry;
it does not insert receipts or call the source. A changed ancestor set permanently
invalidates that prepared token, including after a savepoint rollback. A new
retrieval, prompt, replay or delivery boundary still requires fresh source proof.
The local independent-source fixture verifies this composition. All-consumer and
runtime activation qualification remain pending.


### Model-input revalidation (local checkpoint; qualification pending)

The shared turn kernel requires fresh caller admission before the query loop's
explicit model inputs, including session construction, ordinary requests,
compaction and isolated terminal synthesis. An attended private native turn with
protected source ancestry needs fresh source context proof, pinned and validated
with admitted native metadata in a short non-bypass SQL transaction. A runner
cannot omit the mandatory check, and an invalid invocation cannot revive by
removing evidence or restoring access. Unsupported identities/audiences and
missing source wiring refuse before model access. The local fixture uses a
scripted model and an independently persisted source ACL; no paid model is used.
Provider-internal retries/failover, other model callers and complete retention,
background, delivery, native-field and legacy migration remain pending. This
guard does not activate protected issuance or qualify the runtime.


The supported HTTP model transports now carry the same private invocation check
to each dispatch, including Gemini 429/schema retry, compatible endpoint retry,
standard wrapper retry and provider/endpoint failover. A source withdrawal after
a primary response prevents a second model request. Anthropic checks its guarded
SDK fetch and disables opaque SDK retries. A refusal keeps its authority
classification through SDK causes and cannot revive the invocation after rights
are restored. This callback is host code, never a public request field. Local
proof uses an independently persisted source ACL and loopback model HTTP only.
Codex RPC continuation, standalone model callers, preprocessing retention and
complete persistence/background/delivery/field/legacy handling remain pending;
protected issuance and runtime activation remain disabled.


Codex inference now checks the bound invocation at each queued JSONL write:
thread instructions, every history batch, turn start and schema retry. Parked
tool results use a private response token bound to the exact session, checked
again immediately before writing. Revocation withholds queued protected bytes
and permanently closes that session; control-only cleanup and independent
sessions on the shared RPC peer remain available. No callback/token metadata
is model or public-API input. Local independent-source/kernel history/schema withdrawal passes;
standalone model callers and complete persistence/background/delivery/field/legacy
qualification remain pending. Protected issuance and activation stay disabled.


A compound result retains every canonical contributor, including observations not
shown as rows. Automatic prompt assembly keeps bound and legacy reader evidence
together; channel history admits every contributor before returning the row. A
single-source consumer cannot mistake several observations for missing evidence.
Local kernel tests with independent source ACLs allow an authorized compound result
and refuse mixed private/source inputs when neither actor can read all contributors.
Field observation storage and complete query/aggregate, background, retention and
delivery qualification remain pending; no protected issuance is activated.


### Source checks while a model response is running (qualification pending)

The shared loop now rechecks current native field and source context before its
output events leave the invocation. A field-role or issuer downgrade during a
response stops later content; restoring access does not revive that invocation.
Nested results returning to model context keep their context check. At actual
SSE, adapter and JSON sinks, protected source delivery additionally needs a fresh
`deliver` decision for the actual recipient; a `context` decision cannot substitute.
The final sink checks again. Unsupported identity/retention lanes still refuse.
These local boundaries do not qualify recordings, background work, other retained
consumers or protected issuance.


## Browser extension assistant chat

The Chromium extension has a persistent assistant side panel. Keep a signed-in Brian workspace tab open and pair the installed extension to a Local browser profile. The panel uses the existing authenticated chat API with the selected workspace assistant, so Brain access, tool availability, usage limits and action approvals retain their normal checks. Account tokens stay inside the signed-in app tab. Closing that tab interrupts the panel; sends are never automatically replayed.

Use Share current page to explicitly add a previewed, bounded excerpt to your next message. Sharing uses the existing browser consent gate, excludes editable field values and editable subtrees, and treats website text as untrusted evidence. A tab/URL change or a five-minute expiry requires sharing again. No background page collection occurs. Browser work is directed to the paired local profile and uses the existing consent, scope and Stop controls. Review consequential actions in the full chat; the panel does not auto-approve them.

This first implementation is typed Chromium chat. Firefox browser control remains available; voice, Firefox chat and operational rollout need separate acceptance.


## Search filter inputs (pending deployment)

The pushed `webSearch` contract accepts optional `dateRange`, `country`,
`language`, `location`, `includeDomains`, `excludeDomains` and `safeSearch`.
Support depends on the selected provider. Unsupported fields or combinations
return an explicit error; a filter is never silently discarded or widened.
Country and language are provider preferences, not universal content guarantees.
Domain restrictions differ from `trackDomains`, which only measures ranking.
All queries in an exact-provider panel receive the same filters. These additions
are pending deployment; inspect the current runtime tool schema before using them.

Ordinary chat shares a four-query allowance across its workers. Identical calls in the same run can reuse an earlier result. An exact-provider panel must fit the remaining query allowance and runs intact. An oversized panel leaves every remaining slot available for a smaller request. After the allowance is spent, use the gathered results to answer or ask for the missing source link. Research and unattended measurement workflows use their configured budgets. This change is pending deployment.
