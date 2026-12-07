# Novels-Twines Platform Architecture

Status: proposed implementation plan  
Last updated: 2026-12-07

This document defines the boundaries between the public website, the application API/database, and the published content repository. It is the implementation baseline for Creator Studio and the controlled publishing workflow. It does not imply that production infrastructure has been provisioned.

## 1. System boundaries

| System | Owns | Must not own |
| --- | --- | --- |
| `Creative-NovelS` (front-end) | Public browsing, novel reader, reader preferences, account UI, Creator Studio UI | Service credentials, role decisions, authoritative publishing state |
| `Novels-Twines-Backend` (API) | Authentication verification, authorization, drafts, review workflow, user data, audit records, publishing orchestration | Browser secrets or unrestricted client-selected role changes |
| `Novels-Twines-Content` (content repository) | Public novel metadata, published episode manuscripts, public catalogue and story assets | User passwords, private drafts, private account data |

### Source-of-truth rule

- Published manuscripts and public catalogue files remain canonical in the Content repository during the first publishing-system release.
- Private drafts, creator applications, review decisions, user profiles and audit events belong in PostgreSQL.
- The database may keep a searchable metadata projection of published novels and episodes, but that projection must be rebuildable from the Content repository.
- Do not silently write published content to both PostgreSQL and GitHub as independent sources of truth.

The current static reader can continue loading public content from the Content repository while the API and Creator Studio are developed.

## 2. Existing implementation

The API currently provides:
- Supabase access-token verification.
- Application profiles with `READER`, `CREATOR` and `ADMIN` roles.
- Creator application submission and Admin approval/rejection.
- A process-level health endpoint.

The public website currently reads the catalogue and Markdown episode files directly from the Content repository. Its sign-in control is still a placeholder and is not connected to Supabase. Creator approval does not yet grant content-writing or publishing endpoints.

## 3. Proposed application data model

Keep Supabase Auth as the identity provider. Use the application database for authorization and publishing workflow records.

### Existing `User`

Retain the current application role and creator-application status. Never accept role values from a browser request. Admin provisioning remains an operator-controlled action.

### Planned entities

| Entity | Key fields | Purpose |
| --- | --- | --- |
| `NovelWorkspace` | id, ownerUserId, contentNovelId, title, status, createdAt, updatedAt | Author's managed novel workspace and stable link to public content |
| `EpisodeDraft` | id, novelWorkspaceId, authorUserId, episodeNumber, title, summary, markdown, status, version, updatedAt | Private manuscript draft and revision history |
| `EditorialReview` | id, episodeDraftId, reviewerUserId, decision, notes, createdAt | Editorial decisions and feedback |
| `PublicationRecord` | id, episodeDraftId, contentPath, repositoryCommitSha, publishedAt, publishedByUserId | Traceable record of a successful Content-repository publication |
| `AuditEvent` | id, actorUserId, action, resourceType, resourceId, metadata, createdAt | Security and editorial audit trail |

Use foreign keys, unique constraints and indexes for owner, novel, episode number, status and publication identifiers. Use explicit enums for workflow states. Avoid storing Supabase passwords or access tokens in these tables.

### Episode workflow states

`DRAFT → SUBMITTED → IN_REVIEW → APPROVED → PUBLISHED`

Additional transitions:
- `SUBMITTED → DRAFT` when an editor requests changes.
- `IN_REVIEW → REJECTED` with an editorial reason.
- `APPROVED → DRAFT` only through an audited withdrawal/revision action before publication.
- `PUBLISHED` is immutable as a publication record; corrections create a new draft version and a new publication commit.

Only an authorized Creator can edit their own draft. Editors/Admins can review. Only the publishing service can mark a draft as published after verifying the GitHub commit and resulting content path.

## 4. API contract roadmap

All protected endpoints require `Authorization: Bearer <Supabase access token>`. The API derives the user identity from the verified token and application profile.

### Account
- `GET /api/auth/me` — current application profile.
- Supabase Auth client-side sign-in/sign-up flows will be integrated in the front-end using only the project URL and publishable/anon key.

### Creator workspace
- `GET /api/creator/novels` — list workspaces owned by the Creator.
- `POST /api/creator/novels` — create a workspace.
- `GET /api/creator/novels/:novelId/episodes` — list drafts and statuses for an owned workspace.
- `POST /api/creator/novels/:novelId/episodes` — create a draft.
- `GET /api/creator/episodes/:episodeId` — read an owned draft.
- `PATCH /api/creator/episodes/:episodeId` — update an owned draft with optimistic version checking.
- `POST /api/creator/episodes/:episodeId/submit` — submit a draft for editorial review.

### Editorial
- `GET /api/editorial/queue` — list submissions available to an Editor/Admin.
- `GET /api/editorial/episodes/:episodeId` — read a submitted manuscript.
- `POST /api/editorial/episodes/:episodeId/decision` — request changes, reject, or approve with a required note where appropriate.

### Publishing
- `POST /api/publishing/episodes/:episodeId/publish` — publish an approved draft through a restricted GitHub App integration.
- `GET /api/publishing/episodes/:episodeId/status` — return publication status and commit reference.

These are proposed routes, not currently implemented endpoints. Keep responses versionable and use consistent JSON error codes.

## 5. Publishing workflow

1. Creator edits and saves a private draft in the API/database.
2. Creator submits a specific draft version.
3. Editor reviews that exact version and either requests changes, rejects, or approves it.
4. The publishing service validates the approved version and its metadata.
5. The service writes the episode Markdown and updates the relevant novel metadata/catalogue in the Content repository using a GitHub App installation token with the minimum required repository permissions.
6. The service verifies the resulting commit SHA and content paths.
7. The API creates a PublicationRecord and marks that version as published.
8. The public website reads the published catalogue and episode file from the Content repository.

Publishing must be idempotent. Store the approved draft version and GitHub commit SHA so retries cannot accidentally publish duplicate or newer unapproved content. If the GitHub write succeeds but the database update fails, a retry must reconcile against the existing commit/path before attempting another write.

Do not use a personal access token in browser code. Do not grant the publishing integration broader permissions than required to write to the Content repository.

## 6. Security requirements

- Browser configuration may contain only the Supabase project URL and publishable/anon key.
- Supabase service-role keys, database credentials and GitHub App private keys stay in the backend secret manager.
- Enforce ownership checks on every Creator workspace and draft endpoint.
- Enforce role checks on editorial and publishing endpoints.
- Validate and size-limit Markdown, metadata and uploaded assets.
- Sanitize rendered Markdown and disallow unsafe HTML/script execution in the reader.
- Rate-limit authentication-adjacent, submission and publishing endpoints.
- Record review and publishing actions in an append-only audit trail.
- Use optimistic concurrency/version checks to prevent silent draft overwrites.
- Configure Supabase email confirmation, redirect allow-list, password policy and abuse protections before production.

## 7. Front-end integration sequence

1. Add environment-based public Supabase configuration; never hard-code secrets.
2. Connect sign-in, registration, sign-out and session restoration.
3. Connect `GET /api/auth/me` and display the verified application role.
4. Show Creator application status and submit the existing application endpoint.
5. Build Creator Studio screens against the draft API only after the API contract and schema are implemented.
6. Add preview using the same Markdown renderer and typography as the public reader.
7. Add review and publication status screens only after their server-side permissions are enforced.

The static public reader remains available to guests.

## 8. Delivery phases

### Phase 0 — Architecture and contracts
- Agree on system ownership and source-of-truth boundaries.
- Finalize database schema, endpoint request/response contracts and publishing failure handling.
- Confirm production hosting, Supabase project and GitHub App ownership.

### Phase 1 — Creator workspace
- Add workspace/draft/review/audit schema and migrations.
- Implement Creator CRUD with ownership and version checks.
- Add tests for role and ownership boundaries.

### Phase 2 — Editorial workflow
- Add review queue, decisions and audit records.
- Add Editor role and provisioning process.
- Test every allowed and forbidden state transition.

### Phase 3 — Controlled publication
- Configure a least-privilege GitHub App.
- Implement validation, catalogue updates, commit verification and idempotent retries.
- Test failure recovery before enabling production publishing.

### Phase 4 — Front-end integration
- Connect Supabase authentication.
- Build Creator Studio and editorial screens.
- Run end-to-end tests from draft through publication and public reading.

## 9. Decisions required before production implementation

- Confirm the production Supabase project and backend hosting provider.
- Confirm whether the initial publishing integration will use a GitHub App owned by the organization.
- Confirm who may act as Editor and how Editors are provisioned.
- Confirm the first release supports Markdown text only or also image uploads.
- Confirm whether novel workspaces are open to all approved Creators or require Admin assignment.

Until these are confirmed, do not deploy migrations to a production database or enable public publishing.
