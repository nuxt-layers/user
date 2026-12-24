# User public contract

| Item | Value |
|---|---|
| Package | `@nuxt-layers/user` |
| Capability | `UserAdministration`, contract version `1` |
| Contract | **`1.0.0-target`**: the specification User is built from |
| Implementation | **None.** No export, component, route or resource described here exists yet |
| Verification | None |
| Design authority | The User conceptual design (entry *User design* in [RESOURCES.md](RESOURCES.md)) |

User is a presentation layer for Nuxt 4: a group administration workspace for finding members, managing membership and invitations, reviewing access and following governed changes. It presents information and operations owned by IAM capabilities. It grants nothing, decides nothing and stores nothing.

The words **must**, **must not** and **may** are binding. "Source" means the capability that owns a fact or an operation.

## Contents

1. [Responsibilities](#1-responsibilities)
2. [Installation and composition](#2-installation-and-composition)
3. [Configuration](#3-configuration)
4. [Sources: what the host supplies](#4-sources-what-the-host-supplies)
5. [Context, state and results](#5-context-state-and-results)
6. [Views, components and routes](#6-views-components-and-routes)
7. [Behaviour](#7-behaviour)
8. [Errors and diagnostics](#8-errors-and-diagnostics)
9. [Security, privacy and isolation](#9-security-privacy-and-isolation)
10. [Messages, help, theme and accessibility](#10-messages-help-theme-and-accessibility)
11. [Consumed contracts](#11-consumed-contracts)
12. [Substitutes for consumers](#12-substitutes-for-consumers)
13. [Verification and acceptance](#13-verification-and-acceptance)
14. [Compatibility and versioning](#14-compatibility-and-versioning)
15. [Implementation status and open reconciliation](#15-implementation-status-and-open-reconciliation)

## 1. Responsibilities

**User owns** the presentation of group administration: transient view state, interaction validation, accessible feedback, safe navigation, interpretation of source results, and its own messages, help topics and presentation errors.

**User does not own**, and must not reproduce:

| Responsibility | Owner |
|---|---|
| Principals, standing, tenants, groups, memberships, invitations, join requests, ownership, group governance | Identity |
| Credentials, sign-in, sessions, assurance, recovery, step-up | Authentication |
| Permissions, roles, grants, effective access, access changes and access review | Authorisation |
| Names, personal attributes, contact verification, disclosure, profile rights, locale and time zone preference | Profile |
| Multi-owner claims, closure and rights cases | IAM Integration with the source owners |
| Approval procedures and decisions | Workflow and the responsible domain owner |
| Widgets; semantic theme | UI; Theme Manager |
| Reports; accountable evidence; diagnostic intake | Reporting; Audit; Logging |
| Product routes, branding, feature selection, provider bindings | Host |

User has no database, business API, HTTP endpoint, server route, domain event, queue, scheduler, cache across requests, permission or role of its own. It offers no bulk operation, user deletion, credential reset, impersonation, identity import, tenant provisioning, service credential administration or break-glass function. It never infers identity from matching contact details.

People managing their own account are sent to the owner's self-service screens. The one exception is the caller's own membership of the selected group (pause, resume, leave), which is offered in context.

A host may use the IAM owners' own screens and not adopt User. No IAM capability depends on User.

## 2. Installation and composition

### 2.1 Requirements

| Requirement | Value |
|---|---|
| Runtime | Nuxt 4 with Vue; Node as recorded in `toolchain.json` |
| Layers extended by User | `@nuxt-layers/ui`; Theme Manager's semantic presentation styles |
| Libraries | Error Normalisation (`normaliseError`), Clock |
| Selected by the host | Identity, Authentication and Authorisation; Profile for named mode |
| Infrastructure | None beyond the host's web runtime (`infrastructure-requirements.json` is empty) |

User has no package dependency on Identity, Authentication, Authorisation, Profile, IAM Integration, Audit, Reporting, Logging or Configuration. It reaches them only through the sources in §4. A host must not rely on transitive `extends` to bind a provider.

### 2.2 Public entry points

| Entry point | Content |
|---|---|
| `.` | The Nuxt layer: components, composables, pages, module options |
| `./contracts` | Types, schemas, constants, pure helpers and the error catalogue of this document; its only run-time import is `zod`, with type-only imports from Vue and Clock |
| `./adapters` | `createUserSources`, which maps the source owners' published clients to §4; imports only `./contracts` |
| `./capability` | The capability declaration (`capability.json`) |
| `./presentation` | Message keys, the `en-GB` messages and the semantic class vocabulary used |
| `./tailwind.css` | Class sources for the host's style build |
| `./i18n/*`, `./help/*` | Message and help resource contributions |

Nothing else is public. Component markup, styles, internal composables and state layout may change in any release.

### 2.3 Composition

The host extends the layer and makes one call in a client plugin:

```ts
// nuxt.config.ts
export default defineNuxtConfig({ extends: ['@nuxt-layers/user'], user: { peopleMode: 'named' } })
```

```ts
// app/plugins/user.client.ts
import { createUserSources } from '@nuxt-layers/user/adapters'

export default defineNuxtPlugin(() => {
  composeUser({
    installationId: useRuntimeConfig().public.installationId as string,
    sources: createUserSources({
      authentication: useAuthentication(), identity: useIdentity(), authorisation: useAuthorisation(),
      profile: useProfile(), profileNames: useProfileNames(), forgetProfileNames, request: $fetch,
      invitationAudiences: 'iam-integration',        // omit without IAM Integration
    }),
  })
})
```

The complete capability-specific wiring, adapters included, must not exceed 50 lines (ADR-0012).

```ts
composeUser(composition: UserComposition): UserHandle   // auto-imported; client only
useUser(): UserHandle                                   // the composed instance

interface UserComposition {
  installationId: string                                 // 1–128 characters
  sources: UserSources                                   // §4
  context?: () => { groupId?: Id }                       // host selection; a request, never authority
  preferences?: () => { locale?: string, timeZone?: string }   // resolved by the host from Profile or defaults
  settings?: Partial<UserSettings>                       // overrides module options, §3
}

interface UserHandle {
  readonly readiness: Readonly<Ref<UserReadiness>>
  readonly context: Readonly<Ref<UserContext | null>>
  selectContext(groupId: Id): Promise<UserViewState>
  clearContext(): void
  refresh(section?: UserSectionId): Promise<void>
  declareViews(): UserViewDeclaration[]
  dispose(): void
}

type UserReadiness =
  | { status: 'disabled' }
  | { status: 'ready' }
  | { status: 'limited', unavailable: UserFeature[] }        // optional bindings absent
  | { status: 'unavailable', missing: (keyof UserSources)[] } // a required binding is absent or incompatible

type UserFeature = 'name-search' | 'member-filters' | 'invitation-issue' | 'configuration' | 'activity' | 'reports'
  | 'diagnostics' | 'embedded-access-review' | 'embedded-change' | 'embedded-reauthentication'
```

`composeUser` validates settings, route collisions, required sources and resource declarations. It throws `user.binding-unavailable` when called twice in one application, on the server, or with invalid settings. A missing required source gives `unavailable` readiness, registers no protected view content and never falls back to sample data. Registration grants no permission.

## 3. Configuration

Module options under `user:` in `nuxt.config`, validated at build and again by `composeUser`. Invalid values refuse composition.

| Setting | Type and default | Constraint |
|---|---|---|
| `presentation` | boolean, `true` | `false` registers no views, routes or components |
| `pages.enabled` | boolean, `true` | `false` keeps embeddable components and registers no routes |
| `pages.paths` | `Partial<Record<UserViewId, string>>`, §6.2 | Unique absolute internal paths; `member` keeps `:membershipId`; no external URL |
| `pageSize` | integer, `25` | 1–100, never above a source's limit |
| `peopleMode` | `'named'` or `'structural'`, `'named'` | `named` requires the `people` source; `structural` offers no name search and shows neutral labels |
| `activity.enabled` | boolean, `false` | Requires the `activity` source |
| `reports.enabled` | boolean, `false` | Requires the `reports` source |

Precedence, lowest first: these defaults, module options, `composeUser` `settings`, then an effective revision from the `configuration` source, which may supply only `pageSize`, `activity.enabled` and `reports.enabled`. Where Configuration is used, the keys are `user.page-size`, `user.activity-enabled` and `user.reports-enabled`. A preference cannot enable a disabled feature or exceed a source limit. An invalid effective revision is rejected and the previous valid values remain.

Locale and time zone are not User settings. They come from `preferences`, else the host's and Clock's defaults, else `en-GB` and `UTC`.

No security policy, permission, credential, retention rule or secret is configurable.

## 4. Sources: what the host supplies

A source is User's receiving port for one owner. Sources are structural: an owner's published client, or `createUserSources`, or a substitute may satisfy them. Each type below that mirrors an owner record is a **consumption projection**: the fields User reads. The owner's contract governs their meaning. A response that does not satisfy the projection is `user.projection-invalid`; unknown extra fields are ignored and never rendered.

```ts
type Id = string                       // source identifier, opaque to User
type Instant = string                  // UTC, ISO 8601

type AuthenticationRequirement = { minimumLevel?: 'aal1' | 'aal2', phishingResistant?: boolean, maxAuthenticationAgeSeconds?: number }

type SourceResult<T> =
  | { ok: true, value: T, coverage: 'complete' | 'partial' | 'unknown',
      observedAt?: Instant, revision?: string, nextCursor?: string }
  | { ok: false, failure: SourceFailure }

interface SourceFailure {
  owner: 'identity' | 'authentication' | 'authorisation' | 'profile' | 'other'
  code: string                                        // the owner's code, unchanged
  category: 'unauthenticated' | 'forbidden' | 'insufficient-assurance' | 'validation' | 'conflict'
    | 'procedure-required' | 'rate-limited' | 'not-found' | 'unavailable' | 'unknown'
  messageKey?: string
  reason?: string
  certainty: 'no-effect' | 'committed' | 'unknown'
  requirement?: AuthenticationRequirement             // Authentication's shape; adapters map others to it
  retryAfterSeconds?: number
  statusReference?: string
}

type ActionResult<T = undefined> = {
  outcome: 'confirmed' | 'pending' | 'refused' | 'uncertain'
  sourceStatus?: string                               // the owner's own word
  value?: T
  failure?: SourceFailure
  statusReference?: string
}

type Read = { signal: AbortSignal }
type Page = { cursor?: string, limit: number }
```

A source must not throw for an expected refusal. A thrown value is treated as `unavailable` with certainty `unknown` for a write and `no-effect` for a read.

### 4.1 Interface

```ts
interface UserSources {
  session: SessionSource                       // required (Authentication)
  identity: IdentitySource                     // required (Identity)
  access: AccessSource                         // required (Authorisation)
  people?: PeopleSource                        // required when peopleMode is 'named' (Profile)
  invitationDelivery?: InvitationDeliverySource // required to issue invitations
  clock?: ClockPort                            // Clock's provider port; system clock otherwise, for display only
  configuration?: ConfigurationSource
  activity?: ActivitySource                    // Audit
  reports?: ReportsSource                      // Reporting
  diagnostics?: DiagnosticsSource              // host-mediated Logging
  allowedActions?: (target: ActionTarget, read: Read) => Promise<SourceResult<UserActionId[]>>
  views?: {
    accessReview?: Component                   // props { groupId }; emits changed, error
    change?: Component                         // props { changeId }; emits changed, error
    reauthenticate?: Component                 // AuthenticationReauthenticate, or one with its props and events (§11.1)
  }
}
```

### 4.2 Session

```ts
interface SessionSource {
  current(): UserSession
  subscribe(listener: (session: UserSession) => void): () => void
}
type UserSession =
  | { state: 'loading' }
  | { state: 'signed-out' }
  | { state: 'signed-in', principalId: Id, generation: string, assurance: 'aal1' | 'aal2' | null }
```

`generation` must change whenever the signed-in principal or session changes. It is compared for equality only. It is never a bearer credential.

### 4.3 Identity

```ts
type MembershipState = 'active' | 'paused' | 'suspended' | 'ended'
type MemberFilter = 'kind' | 'state' | 'standing' | 'effective-interval' | 'owner'
type MemberSort = 'started' | 'created' | 'state' | 'reference'
type Standing = 'reserved' | 'active' | 'paused' | 'suspended' | 'closure-pending' | 'closed' | 'retired'

interface MembershipRow {
  membershipId: Id, identityId: Id, groupId: Id, revision: number
  kind: 'member' | 'guest', state: MembershipState, owner: boolean
  startsAt: Instant, endsAt: Instant | null, endedAt: Instant | null
  endReason: string | null, reasonCode: string | null, createdAt: Instant
  standing: Standing | null                    // principal standing; null means not disclosed, never active
}

interface MemberQuery extends Page {
  groupId: Id
  kinds?: ('member' | 'guest')[], states?: MembershipState[], standings?: Standing[]
  effectiveFrom?: Instant, effectiveTo?: Instant, owner?: boolean
  sort: MemberSort, direction: 'asc' | 'desc'
}

interface IdentitySource {
  readonly memberFilters: readonly MemberFilter[]   // applied before pagination; a conforming source declares all
  readonly memberSorts: readonly MemberSort[]       // a conforming source declares all
  self(read: Read): Promise<SourceResult<{
    principalId: Id
    groups: { groupId: Id, tenantId: Id, name?: string, kind: 'personal' | 'standard',
              membershipId?: Id, state: string, effectiveStatus: string, owner: boolean }[]
  }>>
  group(groupId: Id, read: Read): Promise<SourceResult<{
    groupId: Id, tenantId: Id | null, name: string | null, state: string, revision: number
    memberCount?: number, ownerCount?: number, tenantName?: string }>>
  members(query: MemberQuery, read: Read): Promise<SourceResult<MembershipRow[]>>
  member(membershipId: Id, read: Read): Promise<SourceResult<MembershipRow>>
  memberAction(command: MemberCommand): Promise<ActionResult>
  invitations(query: Page & { groupId: Id, state?: InvitationRow['state'] }, read: Read): Promise<SourceResult<InvitationRow[]>>
  invite(command: InviteCommand): Promise<ActionResult<{ invitationId: Id, expiresAt: Instant, requiresConfirmation: boolean }>>
  revokeInvitation(command: Cmd & { invitationId: Id, reasonCode: string }): Promise<ActionResult>
  decideAcceptance(command: Cmd & { invitationId: Id, decision: 'confirm' | 'refuse' }): Promise<ActionResult>
  joinRequests(query: Page & { groupId: Id, state?: JoinRequestRow['state'] }, read: Read): Promise<SourceResult<JoinRequestRow[]>>
  decideJoinRequest(command: Cmd & { joinRequestId: Id, decision: 'accept' | 'refuse' }): Promise<ActionResult>
  changes(query: Page & { scope: GroupScope }, read: Read): Promise<SourceResult<ChangeRow[]>>
  change(changeId: Id, read: Read): Promise<SourceResult<ChangeRow>>
  cancelChange(command: Cmd & { changeId: Id }): Promise<ActionResult>
  executeChange(command: Cmd & { changeId: Id, requestDigest: string }): Promise<ActionResult>
  objectToChange(command: Cmd & { changeId: Id, reasonCode: string, evidenceRef: IdentityRef }): Promise<ActionResult>
  operationStatus(requestId: string, read: Read): Promise<ActionResult>
}

interface Cmd { requestId: string, expected?: Record<string, number> }
type GroupScope = { kind: 'group', tenantId: Id, groupId: Id }
type IdentityRef = { owner: string, type: string, id: string, scope: unknown, version?: string }   // Identity's `Ref`

type MemberCommand = Cmd & { membershipId: Id } & (
  | { action: 'pause' | 'resume' | 'leave' }
  | { action: 'suspend' | 'restore' | 'remove', reasonCode: string }
  | { action: 'schedule', startsAt: Instant, endsAt: Instant | null })

interface InvitationRow {
  invitationId: Id, groupId: Id, revision: number
  kind: 'bound-principal' | 'registration', membershipKind: 'member' | 'guest'
  inviteeIdentityId: Id | null, invitedBy: Id, createdAt: Instant, expiresAt: Instant
  membershipStartsAt: Instant | null, membershipEndsAt: Instant | null
  state: 'issued' | 'accepted-pending' | 'accepted' | 'declined' | 'revoked' | 'expired'
  delivery?: 'queued' | 'handed-off' | 'delivered' | 'failed' | 'unknown'   // only where the source reports it
}
type InviteCommand = Cmd & { groupId: Id, kind: 'member' | 'guest', inviteeIdentityId?: Id,
  membershipStartsAt?: Instant, membershipEndsAt?: Instant, delivery: { audienceRef: IdentityRef } }

interface JoinRequestRow {
  joinRequestId: Id, groupId: Id, identityId: Id, revision: number, createdAt: Instant, expiresAt: Instant
  state: 'pending' | 'accepted' | 'refused' | 'withdrawn' | 'expired'
}
interface ChangeRow {
  changeId: Id, operation: string, scope: GroupScope | { kind: string }, requesterId: Id
  requestDigest: string, input: Record<string, unknown>, createdAt: Instant, expiresAt: Instant, revision: number
  state: 'requested' | 'held' | 'applied' | 'rejected' | 'cancelled' | 'expired'
}
```

A conforming source meets the membership query of §11.1. One declaring fewer filters or sorts gives `limited` readiness (`member-filters`) and does not meet acceptance.

Identity has no approve or reject operation. A change that needs a decision is decided by the external procedure; User shows its status, and offers execute, cancel or objection where the caller may use them.

### 4.4 Authorisation

`AccessSource` passes Authorisation's published browser values through without reinterpretation.

```ts
interface AccessSource {
  assignments(query: Page & { groupId: Id, principalId?: Id }, read: Read): Promise<SourceResult<AssignmentRow[]>>
  grants(query: Page & { groupId: Id, principalId?: Id }, read: Read): Promise<SourceResult<GrantRow[]>>
  groupAccess(query: Page & { groupId: Id }, read: Read): Promise<SourceResult<unknown[]>>
  roles(query: Page & { tenantId: Id }, read: Read): Promise<SourceResult<{ id: Id, name: string, revision: number, state: 'active' | 'retired' }[]>>
  changes(query: Page & { groupId: Id }, read: Read): Promise<SourceResult<AccessChangeRow[]>>
  change(changeId: Id, read: Read): Promise<SourceResult<AccessChangeRow>>
  requestChange(intent: AccessIntent): Promise<ActionResult>
  executeChange(command: AccessCommand & { changeId: Id, digest: Digest }): Promise<ActionResult>
  cancelChange(command: AccessCommand & { changeId: Id }): Promise<ActionResult>
  commandStatus(commandId: string, read: Read): Promise<ActionResult>
}

type AccessCommand = { commandId: string, expected: { owner: string, kind: string, id: string, revision: number | string }[] }
type AccessIntent = AccessCommand & { reasonCode: string, reference?: string } & { target:
  | { kind: 'role.assign', principalId: Id, roleId: Id, roleRevision: number,
      assignmentScope: 'group' | 'group-and-descendants', expiresAt: Instant | null, eligible: boolean }
  | { kind: 'role.unassign', assignmentId: Id } }
type Digest = { version: 1, profile: string, value: string }

interface AssignmentRow { id: Id, principalId: Id, roleId: Id, revision: number,
  assignmentScope: 'group' | 'group-and-descendants' | 'installation', validFrom: Instant, expiresAt: Instant | null,
  eligible: boolean, activeUntil: Instant | null, state: 'active' | 'eligible' | 'restricted' | 'revoked' | 'expired',
  membershipRef?: Id }
interface GrantRow { id: Id, grantee: { kind: 'principal', principalId: Id } | { kind: 'group', groupId: Id },
  resource: { owner: Id, type: Id, id: Id }, permissions: string[], validFrom: Instant, expiresAt: Instant,
  state: 'active' | 'restricted' | 'revoked' | 'expired', purpose: string }
interface AccessChangeRow { id: Id, commandId: string, requesterId: Id, beneficiaryId?: Id, risk: string,
  digest: Digest, intent: { target: { kind: string } & Record<string, unknown> }, expiresAt: Instant, committedAt?: Instant,
  procedureRef?: Id, state: 'recorded' | 'committed' | 'refused' | 'cancelled' | 'expired' }
```

User builds only `role.assign` and `role.unassign` intents. Grants, group default roles, role definitions, eligible-role activation and confirmation, access reviews and cross-tenant sharing are Authorisation's own screens: embedded through `views` where bound, otherwise reached by navigation (§6.3).

### 4.5 People (Profile)

```ts
type DisplayLabel = { kind: 'name', value: string } | { kind: 'pseudonym', number: number }
  | { kind: 'former-member' } | { kind: 'hidden' }

interface PeopleSource {
  readonly nameFilters: readonly MemberFilter[]   // structural filters the name query accepts; may be empty
  labels(query: { groupId: Id, principalIds: Id[] /* 1–100 distinct */ }, read: Read): Promise<SourceResult<Record<Id, DisplayLabel>>>
  findByName(query: { groupId: Id, prefix: string /* 2–100 */, sort: 'membership' | 'joined-ascending' | 'joined-descending',
    filters?: Pick<MemberQuery, 'kinds' | 'states' | 'standings' | 'effectiveFrom' | 'effectiveTo' | 'owner'>,
    pageSize: number, cursor?: string }, read: Read): Promise<SourceResult<{ membershipId: Id, principalId: Id, label: DisplayLabel }[]>>
  person(query: { groupId: Id, principalId: Id }, read: Read): Promise<SourceResult<{ label: DisplayLabel, attributes: { key: string, label: string, value: string }[] }>>
  forget(): void
}
```

Labels are requested with Profile's `administration` purpose and the selected group. `attributes` holds only what Profile discloses to the caller. `createUserSources` implements `findByName` with `useProfile().groupMemberNames`, or with `request` on `POST /api/profile/group-member-names` where the client lacks that method (§11.1). A conforming source declares every filter in `nameFilters`.

### 4.6 Other sources

```ts
interface InvitationDeliverySource {
  prepareAudience(input: { groupId: Id, requestId: string } & ({ inviteeIdentityId: Id } | { destination: string })):
    Promise<ActionResult<{ audienceRef: IdentityRef }>>
}
interface ConfigurationSource {
  effective(read: Read): Promise<SourceResult<{ pageSize?: number, activityEnabled?: boolean, reportsEnabled?: boolean }>>
}
interface ActivitySource {
  events(query: Page & { groupId: Id, subjectId?: Id, from?: Instant, to?: Instant, action?: string }, read: Read):
    Promise<SourceResult<{ reference: string, source: string, action: string, outcome: string, occurredAt: Instant, actorId?: Id }[]>>
}
interface ReportsSource {
  reports(query: { groupId: Id }, read: Read): Promise<SourceResult<{ id: string, title: string, href: string /* internal path */ }[]>>
}
interface DiagnosticsSource { submit(diagnostic: UserDiagnostic): void }
```

`destination` is the only contact value User ever handles. It is passed to `prepareAudience` and nowhere else, and is discarded as soon as that call settles. The source is provided by the composition that owns recipient resolution and delivery: `createUserSources` supplies it for IAM Integration (§11.1), or the host supplies an equivalent binding. User never sends a message, resolves a recipient or handles a token. Without this source, invitation issue is unavailable and User says so; listing, revoking and deciding remain.

`allowedActions` is optional. Without it, User offers an action when the source record's state permits it, the source decides, and a `forbidden` answer removes that action until the next refresh. A shown control is never evidence of permission.

```ts
type UserActionId = 'invite' | 'revoke-invitation' | 'decide-acceptance' | 'decide-join-request'
  | 'pause' | 'resume' | 'leave' | 'suspend' | 'restore' | 'remove' | 'schedule'
  | 'assign-role' | 'unassign-role' | 'cancel-change' | 'execute-change' | 'object-to-change'
type ActionTarget = { groupId: Id } & ({ membershipId?: Id, invitationId?: Id, joinRequestId?: Id, changeId?: Id })
```

## 5. Context, state and results

```ts
interface UserContext { installationId: string, sessionGeneration: string, groupId: Id, tenantId: Id }

type UserViewState = 'unselected' | 'loading' | 'ready' | 'confirmed-empty' | 'limited'
  | 'stale' | 'denied' | 'signed-out' | 'unavailable'
type UserFormState = 'editing' | 'submitting' | 'pending-source' | 'confirmed' | 'refused' | 'uncertain'
type UserSectionId = 'overview' | 'people' | 'member' | 'invitations' | 'access' | 'governance' | 'activity'
```

### 5.1 Context selection

- A workspace shows exactly one tenant and group. Every membership of the caller is presented separately.
- The selection is, in order: `selectContext`, the route's `group` query parameter, `context()`, or the only eligible group. With several eligible groups and none of these, the state is `unselected` and the person chooses. A pending action is never moved to another group.
- A group identifier from a route or host is untrusted: the source authorises it. A group the caller cannot use is `denied`, whether or not it exists.
- With no eligible group the state is `confirmed-empty`, with owner navigation for joining or creating a group. A signed-out visitor sees only sign-in navigation.
- `personal` groups are not offered.
- Ownership, standing, tenant membership and access are never inferred from a name, a role label or a parent group.

### 5.2 State meaning

| State | Meaning |
|---|---|
| `confirmed-empty` | The source answered with complete coverage and nothing |
| `limited` | A named source is missing or coverage is partial or unknown |
| `stale` | Shown facts are older than a change User knows of, pending a re-read |
| `denied` | The source refused |
| `unavailable` | The source could not answer |

Unknown or suppressed totals are never shown as zero. Counts name their scope and observation time, or say that they count the loaded page only.

### 5.3 Outcomes

| Owner answer | `ActionResult.outcome` |
|---|---|
| Identity `applied` | `confirmed` |
| Identity `accepted`, `held` | `pending` |
| Identity `rejected`, `cancelled` | `refused` |
| Identity `uncertain` | `uncertain` |
| Authorisation `committed`, `unchanged` | `confirmed` |
| Authorisation `awaiting-procedure` | `pending` |
| Authorisation `refused`, `conflict`, `expired`, `cancelled` | `refused` |
| Authorisation `uncertain` | `uncertain` |
| A lost response after submission | `uncertain` |

Only `confirmed` is shown as done. An approved procedure is not a completed change. A delivery hand-off is not receipt, acceptance or membership.

## 6. Views, components and routes

### 6.1 Components

| Component | Props | Purpose |
|---|---|---|
| `UserWorkspace` | `groupId?: Id`, `section?: UserSectionId` | The complete workspace: header, section navigation and sections |
| `UserOverview` | `groupId?: Id` | Group summary and outstanding tasks |
| `UserPeople` | `groupId?: Id` | Member directory |
| `UserMember` | `membershipId: Id`, `groupId?: Id` | One membership |
| `UserInvitations` | `groupId?: Id`, `tab?: 'invitations' \| 'join-requests'` | Invitations and join requests |
| `UserAccess` | `groupId?: Id` | Assignments, grants, changes and review |
| `UserGovernance` | `groupId?: Id` | Identity and Authorisation change queues |
| `UserActivity` | `groupId?: Id` | Evidence and report links |

An omitted `groupId` uses the composed context. A supplied one selects it under §5.1.

| Event | Payload | When |
|---|---|---|
| `select` | `{ groupId: Id }` | The person chose a group |
| `navigate` | `UserTarget` | A view wants to move; unhandled targets follow the routes |
| `outcome` | `{ action: UserActionId, outcome: ActionResult['outcome'], statusReference?: string }` | A submission settled |
| `error` | `UserError` | A presentation failure occurred |

```ts
type UserTarget =
  | { view: UserViewId, groupId: Id, membershipId?: Id, tab?: string }
  | { owner: 'authentication' | 'identity' | 'authorisation' | 'profile' | 'iam-integration', task: UserOwnerTask, groupId?: Id, id?: Id }
type UserViewId = 'overview' | 'people' | 'member' | 'invitations' | 'access' | 'governance' | 'activity'
type UserOwnerTask = 'sign-in' | 'step-up' | 'account' | 'join-group' | 'group' | 'change'
  | 'group-access' | 'access-review' | 'access-change' | 'rights-case'
```

Slot `handoff`, with `{ target }`, replaces the default owner link. No payload contains a name, destination, filter text or token.

### 6.2 Routes

| View ID | Default path | Shown when the caller can read |
|---|---|---|
| `overview` | `/admin/users` | The group, or any section below |
| `people` | `/admin/users/people` | Memberships |
| `member` | `/admin/users/people/:membershipId` | That membership |
| `invitations` | `/admin/users/invitations` | Invitations or join requests |
| `access` | `/admin/users/access` | Assignments, grants or access changes |
| `governance` | `/admin/users/governance` | Identity or Authorisation changes |
| `activity` | `/admin/users/activity` | Activity or reports, when enabled |

The selected group is the `group` query parameter. The join request tab is `tab=join-requests`. No other data appears in a URL.

```ts
interface UserViewDeclaration {
  id: UserViewId, path: string | null, component: string, messageKey: string, helpContext: string
}
```

`declareViews()` returns the views for the host's menu. The host owns placement, global chrome, the context selector and the single Help entry. Section visibility follows the source's answer to that section's first read. When the overview is refused, the first permitted section in table order opens; when none is permitted, a no-access view is shown. A delegate with only invitation or review authority reaches that section without directory access.

### 6.3 Owner navigation

| Task | Default destination |
|---|---|
| `sign-in`; `step-up`; `account` | Authentication `/sign-in`; `/mfa`; `/account/security` |
| `join-group`; `group`; `change` | Identity `/account/groups`; `/groups/:groupId`; `/changes/:changeId` |
| `group-access`; `access-review`; `access-change` | Authorisation `/groups/:groupId/access`; `/access-review`; `/access-changes/:changeId` |
| `rights-case` | IAM Integration, only where the host supplies the `handoff` slot |

A return path, where the owner accepts one, is an internal path on the same origin checked with the owner's safe-redirect rule. It carries no draft.

## 7. Behaviour

### 7.1 Directory

- Default query: all current memberships the caller may see, sorted by `started` descending (`created` descending from a non-conforming source). The source breaks ties by opaque identifier. Former members appear only when expressly selected and the source discloses them.
- Filters and sorts apply to the whole authorised group before pagination. Different fields combine with AND, values of one field with OR.
- Only filters in `identity.memberFilters` and sorts in `identity.memberSorts` are rendered. An unsupported one passed programmatically is `user.input-invalid`. User never filters or sorts one page and presents it as the group.
- Exact reference search reads one membership by its identifier.
- Name search (named mode) trims the prefix, requires 2–100 characters and calls `findByName`. The owner decides matching and locale handling. Matching memberships are then read individually, at most four at a time. Name search combines with the structural filters in `people.nameFilters`, applied by the source. A filter not in that list is cleared when a name is searched, and the interface says so. Name sorting is not offered.
- Undisclosable names are absent from matches and hidden matches are not counted. Equal names stay distinct and are told apart by membership facts or reference.
- If name search fails, its result is unavailable or explicitly partial. It is never replaced by searching the loaded page. Structural mode keeps reference and structural filtering and explains why name search is absent.
- There is no tenant-wide, global or cross-group directory, no index and no search of contact details, sign-in identifiers or past names.
- Labels: `name` shows its value; `pseudonym`, `former-member` and `hidden` show localised neutral text; an unavailable label shows an opaque reference. A name is never derived from a contact address.
- Service identities are not people: they are never listed with people or offered human recovery actions.
- Paging is by cursor, one page at a time, with previous and continue only. There are no row checkboxes.

### 7.2 Member detail

Shows the membership, permitted Profile facts, assignments, grants and pending changes for the selected group. Sections load independently; a failed optional section does not block the membership summary. Assignments, grants and pending changes are presented separately, each with provenance, scope and effective and expiry times as supplied. A role label is not proof of current access, and User never synthesises a permission list. Other memberships of the person are not shown.

### 7.3 Membership actions

| Action | Offered for | Requires |
|---|---|---|
| `pause` | The caller's own `active` membership | |
| `resume` | The caller's own `paused` membership | |
| `leave` | The caller's own current membership | Confirmation |
| `suspend` | Another's `active` or `paused` membership | Reason code, confirmation |
| `restore` | Another's `suspended` membership | Reason code |
| `remove` | Another's current membership | Reason code, confirmation |
| `schedule` | Another's current membership | Start, optional end after start |

Resume never lifts a suspension. A last-owner refusal is shown with navigation to the owner's governance screen; assigning a role is never offered as a transfer of ownership. After a confirmed action the membership and its access are read again; anything that cannot be read is unknown.

### 7.4 Invitations and join requests

- The invitation form takes member or guest; an existing principal by exact reference, or a destination; and an optional membership interval, end after start. There is no contact lookup.
- Submission calls `prepareAudience`, then `invite`, under one user action. If preparation is refused, nothing is issued. If either outcome is uncertain, User reconciles through `operationStatus` before offering anything further.
- No token or undisclosed destination is shown. Issue, delivery, acceptance, confirmation, decline, revocation and expiry are shown as separate facts, each only when the source reports it.
- A replacement requires revoking a still-valid invitation first. Retry of delivery is offered only if the owner publishes it. Nothing is resent automatically.
- Revoke and refuse need confirmation; revoke needs a reason code.
- A join request is decided only while `pending` and freshly read. Deciding returns to the queue at the next item in the original order.

### 7.5 Access changes

Role assignment from member detail prefills and locks the group and beneficiary. The form collects role, assignment scope, eligibility, expiry, reason code and an optional justification reference, never free text. The person reviews the effect and submits once. `pending` shows the change in the Changes section; only `confirmed` shows effect. Cross-tenant, critical and default-role changes and exceptional recovery are reached on owner screens.

### 7.6 Governance

Identity and Authorisation queues are separate, labelled by source, with no combined total. Each item shows the source's requester, beneficiary, type, proposed effect, state, expiry and digest where supplied. Cancel is offered to the requester; execute passes the digest the person inspected; objection is offered where Identity permits it. A change in the digest or facts forces a new review. Approval and rejection happen in the owning procedure; User offers navigation to it where the host supplies it and otherwise states that the decision is made elsewhere.

### 7.7 Step-up

On `insufficient-assurance`, User shows `views.reauthenticate` with the failure's `requirement`, or navigates to the `step-up` task with a safe return path. In place, it keeps the action, target, form values and scope in memory. After returning, it re-reads the target, shows changed facts and requires a new explicit submission. After full navigation no draft is restored. Cancelling changes nothing.

### 7.8 Submission, idempotency and recovery

- Each intent gets one new UUID as `requestId` or `commandId`. Resubmitting the same unchanged intent reuses it; changed input gets a new one.
- One mutation per form is outstanding; repeated activation is ignored.
- Writes are never retried automatically. Reads may be retried by the person, respecting `retryAfterSeconds`.
- `expected` revisions and digests are sent as last read. On `conflict` User re-reads and requires review.
- `uncertain` is shown as such, with a status check by the same identifier. A new identifier is never used to resolve it. Transport failure is never read as rollback, and a diagnostic receipt is never read as success.
- Leaving a view aborts its reads. It does not cancel submitted work, and User says so when a submission is outstanding.
- Unsaved input is confirmed before voluntary navigation. Sign-out, revocation and group change clear it at once.

### 7.9 Refresh and concurrency

User re-reads on entry, explicit refresh, return from an owner task or step-up, focus restoration and any invalidation hint from the host (`refresh`). It does not poll while hidden or signed out. No subscription is needed for correctness.

Every request belongs to an installation, session generation, group, request generation and purpose. A response whose values no longer match is discarded. A change of session generation or group, a sign-out, a revocation or `dispose` immediately clears projections, selections, drafts, cursors, dialogs and name caches (`people.forget()`), and aborts reads. A positive permission answer is never carried to a later action. Several tabs or people may edit one resource; the source is the concurrency authority.

### 7.10 Bounds and time

| Bound | Value |
|---|---|
| Rows rendered per page | at most 100; default 25 |
| Labels per batch | at most 100 distinct |
| Name prefix | 2–100 characters after trimming |
| Search debounce | 300 ms; Enter or Search applies at once; filter and sort changes reset the cursor |
| Concurrent reads per workspace | 4 |
| Wait before `user.read-timeout` | 15 s; the source is not assumed cancelled |

Stricter source limits prevail. Instants are source UTC values formatted through Clock in the viewer's locale and zone. Schedule inputs state their zone; an ambiguous or non-existent local time must be resolved by the person before submission. The browser clock never decides authority or expiry. A time that cannot be formatted is shown as unavailable.

## 8. Errors and diagnostics

Source refusals keep their owner code and message key. User defines only presentation failures, projected with Error Normalisation:

```ts
interface UserError { code: UserErrorCode, messageKey: string, field?: string, correlationId?: string }
```

| Code | Category | Meaning and effect | Retry | Message key |
|---|---|---|---|---|
| `user.context-invalid` | `invalid` | Missing or invalid group; no source mutation | conditional | `user.error.contextInvalid` |
| `user.context-changed` | `conflict` | Session or group changed; obsolete response discarded | conditional | `user.error.contextChanged` |
| `user.input-invalid` | `invalid` | Form or parameter invalid; not submitted | conditional | `user.error.inputInvalid` |
| `user.binding-unavailable` | `unavailable` | Required source or view missing or incompatible | conditional | `user.error.bindingUnavailable` |
| `user.projection-invalid` | `unavailable` | Malformed source value; affected information withheld | conditional | `user.error.projectionInvalid` |
| `user.read-timeout` | `unavailable` | Read exceeded the wait limit; nothing written | conditional | `user.error.readTimeout` |
| `user.outcome-unknown` | `unavailable` | Write outcome unconfirmed; reconcile at source | no | `user.error.outcomeUnknown` |
| `user.presentation-failed` | `internal` | A view failed; it is isolated and may be reloaded | unknown | `user.error.presentationFailed` |

The catalogue (`schemaVersion` 1, source `user`) is exported from `./contracts`.

| Source category | Presentation |
|---|---|
| `unauthenticated` | Clear protected state; offer sign-in |
| `forbidden`, `not-found` | One safe refusal that does not reveal existence |
| `insufficient-assurance` | Step-up (§7.7) |
| `validation` | Field correction |
| `conflict` | Re-read and review |
| `procedure-required` | Explain that an external procedure is needed; show its change where one exists |
| `rate-limited` | Wait for the stated interval |
| `unavailable`, `unknown` | Generic safe message; uncertain writes stay uncertain |

No raw exception, provider text, target identity or contact value is shown in a message or diagnostic.

```ts
interface UserDiagnostic {
  code: 'user.view.binding-unavailable' | 'user.view.projection-invalid' | 'user.view.read-timeout'
    | 'user.action.outcome-unknown' | 'user.view.render-failed'
  severity: 'warning' | 'error'
  source?: { owner: string, version?: string }
  view?: UserViewId
  action?: UserActionId
  correlationId?: string
  durationMs?: number
}
```

`binding-unavailable`, `projection-invalid` and `render-failed` are errors; the others are warnings. One is emitted per occurrence, with no names, identifiers of listed people, query text, form values, tokens or URLs. The host's intake adds actor, scope and time; it must not trust them from the browser. A failing sink is ignored. Source owners produce all audit evidence; User produces none and shows no receipt of its own.

## 9. Security, privacy and isolation

- **Authority** is the source's decision at the time of each read and write. Visibility is the intersection of read authority, disclosure and enabled features. User fails closed.
- **Permissions consumed** (decided by their owners, not by User):

| Permission | Use |
|---|---|
| `identity.groups:view`, `identity.memberships:view` | Group summary, directory, detail |
| `identity.invitations:manage` | Issue, list, revoke, confirm acceptance |
| `identity.join-requests:decide` | Review and decide join requests |
| `identity.memberships:suspend`, `:remove`, `:schedule` | Administrative membership actions |
| Own membership (self-action) | Pause, resume, leave |
| `identity.changes:view` | Identity changes of others |
| `identity.group-owners:manage` | Owner governance, on Identity's screens |
| `authorisation.roles:view`, `authorisation.role-assignments:manage` | View access; assign, unassign, review |
| `authorisation.grants:manage`, `authorisation.group-access:manage`, `authorisation.roles:manage` | Authorisation's own screens |
| `profile.suspended-people:view` | Names of suspended people |
| Audit and Reporting authority | Activity and reports; not implied by membership administration |

- User defines no role bundle. No operator, payer, creator, officer, parent tenant or public-group member gains authority through User.
- **Isolation:** no data, selection or cache crosses installations, sessions, tenants or groups. Cross-tenant and cross-organisation actions are not offered in the workspace.
- **Storage:** none. No local or session storage, IndexedDB, cookie, service worker, analytics or third-party tracking holds User data. No personal data is rendered on the server or placed in the hydration payload: protected data is read in the browser only.
- **Pages** are sent with no-store caching, framing refused and no referrer. Titles and URLs hold no names or contact details.
- All route values, input, labels and source content are untrusted: rendered as text, validated against bounded schemas; navigation only to approved same-origin paths.
- Origin, CSRF, content security and transport controls are the host's and the source owners'; calling a source directly must enforce the same rules as using User.
- The security baseline is OWASP ASVS Level 2, Level 3 for critical controls; data protection follows UK GDPR by design. No certification is claimed.

## 10. Messages, help, theme and accessibility

**Messages.** Complete `en-GB` messages ship in `i18n/`. Key families: `user.nav.*` (the view IDs), `user.state.{unselected,loading,ready,empty,limited,stale,denied,signedOut,unavailable,pending,confirmed,refused,uncertain}`, `user.field.*`, `user.action.*`, `user.confirm.*`, `user.filter.*`, `user.delivery.*`, `user.access.*`, `user.handoff.*`, `user.error.*`, `user.count.{page,total,unknown,suppressed}`, `user.time.{observed,expires,unavailable}`. Hosts may override registered keys, keeping parameters and plural forms. A missing locale falls back to `en-GB`; a missing key shows a generic safe text. Names, identifiers and policy meaning are never translated. Right-to-left locales are supported.

**Help.** `help/manifest.json` contributes, in `en-GB`, the contexts and topics `user.overview`, `user.people`, `user.member`, `user.invitations`, `user.joinRequests`, `user.access`, `user.governance`, `user.activity`, `user.ownerTasks` and `user.recovery`. Topics are restricted to the audience of their view; `user.recovery` is for every enabled workspace viewer. Essential labels and corrective text work without Help. Localisation is optional.

**Theme.** UI primitives and Theme Manager semantic classes only: no colour literals, second theme or second toolkit.

**Accessibility.** WCAG 2.2 AA. Every task works by keyboard and touch; no hover-only control; targets at least 44 × 44 CSS pixels; visible focus, restored after closing or returning; results and validation announced; status never by colour alone; one main landmark. All authorised functions remain at 320, 390, 768, 1024, 1440 and 1920 CSS pixels, in both tablet orientations, narrow embeds, 200% text, reduced motion, high contrast, light and dark, without horizontal page scrolling.

**Workspace behaviour.** A header shows the current group, tenant where permitted, title, scope and freshness. A routine membership or invitation action starts within two navigation selections from People or Overview, and role assignment within two from member detail. Only consequential actions ask for confirmation. Skeletons appear only on first load and never show another group's data.

## 11. Consumed contracts

User consumes these published contracts (entries in [RESOURCES.md](RESOURCES.md)). None depends on User.

| Provider and contract | Operations | Information and authoritative owner | Permission | On failure or absence |
|---|---|---|---|---|
| Identity `2`, with §11.1 | `useIdentity()`: `selfMe`, `groupsGet`, `membershipsList`/`Get`/`Pause`/`Resume`/`Leave`/`Suspend`/`Restore`/`Remove`/`Schedule`, `invitationsList`/`Revoke`/`DecideAcceptance`, the invitation issue method, `joinRequestsList`/`Decide`, `changesList`/`Get`/`Cancel`/`Execute`/`Object`, `operationsStatus` | Groups, memberships, invitations, requests, changes: Identity | §9 | Workspace unavailable without the binding; otherwise the affected section |
| Authentication `2`, with §11.1 | `useAuthentication()`: principal, `isAuthenticated`, `ready`, assurance; `safeRedirectPath`; step-up screen; `AuthenticationReauthenticate` | Session and assurance: Authentication | Signed in | Signed out: nothing protected is shown |
| Authorisation `5` | `useAuthorisation()`: assignments, grants, group access, tenant roles, changes, `requestChange`, `executeChange`, `cancelChange`, `getCommandResult`; owner components | Access: Authorisation | §9 | Access sections unavailable; membership work continues |
| Profile `3`, with §11.1 | `useProfileNames().displayName`, `forgetProfileNames`, `useProfile().person`, `useProfile().groupMemberNames` | Names, attributes, disclosure: Profile | Directory membership and purpose | Named mode: name search unavailable, neutral labels |
| UI | Shared components | Presentation primitives: UI | None | Composition fails |
| Theme Manager `SemanticPresentationTheme` `1` | Semantic classes and styles | Theme: Theme Manager | None | Unstyled but operable |
| Error Normalisation `1` | `normaliseError` | Error projection | None | Composition fails |
| Clock `1` | Parsing, formatting, zone resolution | Time formatting | None | Times shown as unavailable; scheduling unavailable |
| Invitation audience binding: IAM Integration, with §11.1, or an equivalent host binding | `prepareInvitationAudience` | Recipient and delivery: that composition with Notifications and Identity | Its own | Invitation issue unavailable |
| Configuration `2`, Audit `1`, Reporting `1`, Logging `1` | Effective settings; evidence query; report list; diagnostic intake, each through its source | Owned by each | Each owner's | Optional enrichment omitted; core work unaffected |
| Help `1`, Localisation `1` | Resource contribution | Content: User | None | Shipped messages and labels remain |

Ordering: a read follows context selection; a write follows a current read of its target; an audience is prepared before an invitation is issued. Consistency is the source's: User holds no transaction across owners and performs no compensation.

`createUserSources(clients)` maps these clients to §4. It maps errors by owner code into `SourceFailure.category` and adds no authority, retry or cache. It reports as `memberFilters` and `memberSorts` only what the bound Identity client accepts.

### 11.1 Provider interfaces User requires

The owners' design records require these; their root contracts do not yet publish them. Each is additive. The owner's published contract governs once it exists, and a difference from this section is reconciled here before User relies on it. Substitutes implement them as written.

**Identity: membership directory** (`membershipsList`, `GET /groups/:groupId/members`):

```ts
type MembershipListInput = { groupId: Id,
  kinds?: ('member' | 'guest')[], states?: MembershipState[], standings?: Standing[],
  effectiveFrom?: Instant, effectiveTo?: Instant, owner?: boolean,
  sort?: 'started' | 'created' | 'state' | 'reference', direction?: 'asc' | 'desc', cursor?: string, limit?: number }
// → Result<(MembershipRecord & { standing: Standing | null })[]>
```

Without `states`, ended memberships are excluded. The effective interval selects memberships whose start-to-end period overlaps it. Fields combine with AND and values with OR, before pagination, tie-broken by membership ID. HTTP repeats `kind`, `state` and `standing`. A standing filter never matches an undisclosed standing.

**Profile: group member names** (`useProfile().groupMemberNames`, `POST /api/profile/group-member-names`):

```ts
type GroupMemberNamesInput = { groupId: Id, prefix: string, sort?: 'membership' | 'joined-ascending' | 'joined-descending',
  filters?: Pick<MembershipListInput, 'kinds' | 'states' | 'standings' | 'effectiveFrom' | 'effectiveTo' | 'owner'>,
  pageSize?: number, cursor?: string }
// → { groupId, matches: { membershipId, subjectId, displayName }[], complete, nextCursor, sourceRevision, observedAt }
```

Filters mean what they mean for Identity and are applied before matching.

**IAM Integration: invitation audience** (`POST /api/iam/invitation-audiences`):

```ts
type InvitationAudienceInput = { groupId: Id, requestId: string /* 1–128 */ }
  & ({ inviteeIdentityId: Id } | { destination: string /* one email address, at most 254 */ })
// → { audienceRef: IdentityRef, expiresAt: Instant }
```

The caller is signed in, same-origin and holds `identity.invitations:manage` on the group. The reference is bound to the group and inviter and serves one invitation; unused, it expires within 30 minutes. The same `requestId` and content returns the same reference; other content is a conflict. No response reveals whether a destination has an account. The destination is erased after delivery hand-off, revocation or expiry. Refusals use IAM Integration's error codes.

**Authentication: step-up component** `AuthenticationReauthenticate`: optional property `requirement: AuthenticationRequirement`; emits `completed` (no payload) only once the rotated session satisfies it, and `cancelled`. It navigates nowhere else.

## 12. Substitutes for consumers

A host can be built before User exists, and User before its providers exist, from this document.

**Substituting User.** A substitute layer registers the component names, props and events of §6.1, the view IDs and paths of §6.2, `composeUser` and `useUser` with the signatures of §2.3, and the readiness values. It may render placeholders. It performs no source call and shows no data presented as real.

**Substituting sources.** Implement §4 in memory. A conforming substitute must model:

- two installations, two unrelated tenants, parent and child groups, a person in several groups, and concurrent sessions;
- `forbidden` identically for absent and inaccessible records, with isolation by session and group;
- every state of memberships, invitations, join requests and changes, and only the transitions their owners allow, including last-owner refusal;
- idempotency by `requestId` and `commandId`, stale revisions and digests, step-up, procedure-required, pending, refused and uncertain outcomes, and lost responses before and after commit;
- cursor paging beyond the first page, partial coverage, rate limits, delay, timeout, unavailability, revocation between read and write, and malformed values;
- filters and sorts only as declared, applied before pagination.

Substitutes are for development and tests. They must not be part of a production build, accept production credentials or bypass an owner's security. They are evidence of User's behaviour only, never of a provider's.

## 13. Verification and acceptance

The design's gates apply (§7 of *User design*). An implementation is accepted only with evidence that:

- every export, type, component, route, setting, key and error of this document exists and behaves as stated;
- the contract entry points import only what §2.2 allows, and no private provider code is imported;
- a minimal host composes the workspace in one operation and at most 50 lines, and the embedded-only and disabled modes work;
- isolation holds for forged context, hidden fields, direct owner calls, late responses, sign-out and revocation across two installations and tenants;
- membership, invitation, access, governance and recovery journeys never bypass a source or invent a result;
- with 25 concurrent sessions, 1,000 members and 25-row pages, 95% of list and refresh interactions render within 2 s when source reads take 1 s, and a first filtered or name-search page within 3 s when the source takes 2 s, finding matches beyond the first page;
- at least four representative users, one keyboard only, complete find, invite, join review, membership change, role request and change review, with at least 90% of attempts unaided;
- accessibility, responsive, localisation and help requirements of §10 pass automated and manual review;
- no personal data appears in storage, hydration, diagnostics, titles or URLs;
- integrated journeys succeed with real compatible providers. Substitute evidence is reported separately and does not satisfy this.

## 14. Compatibility and versioning

The capability version is `1`. A change is breaking if it removes or renames an export, component, prop, event, view ID, default path, setting, message key, help context or error code; adds a required source or source member; narrows an accepted value; or changes what an outcome or state means. Breaking changes need a new major version and recorded migration. Additive optional members, settings, components and keys are compatible.

A deprecated item keeps working for the rest of its major version and is recorded in `CHANGELOG.md`. An incompatible provider binding is refused, never silently degraded. User holds no data, so upgrades need no data migration. Formal releases are suspended under ADR-0008.

## 15. Implementation status and open reconciliation

**Status:** nothing is implemented.

**Awaiting provider publication.** User's requirements are settled in §11.1. The providers' root contracts must publish them before real integration can be accepted; User must not work around a missing one with private interfaces.

| Provider | To publish | Until then |
|---|---|---|
| Identity | Membership filters, sorts and member standing | Only substitutes meet group-wide filtering (design gate G3) |
| Profile | Name query filters and `useProfile().groupMemberNames` | The adapter uses the published route; a query with filters is refused |
| IAM Integration | Invitation audience operation | The host supplies `invitationDelivery`, or invitation issue is unavailable |
| Authentication | `AuthenticationReauthenticate` property and events | Step-up by navigation |

**Other open items:**

| Provider | Gap | Behaviour until resolved |
|---|---|---|
| Identity | Invitation issue client method name is ambiguous between `joining.invite` and `invitations.invite`; no delivery status; no statement of a batch membership read | The adapter accepts either name; delivery is not shown; name matches are read individually |
| Authorisation | No browser permission pre-query | Actions offered by record state; the source decides |
| UI | No date input or dialog; no versioned capability contract | Accessible native elements styled with semantic classes |
| Theme Manager | Single-call composition not yet available | Host applies the published styles |
| Logging | No browser intake | Host-mediated `diagnostics` source |
