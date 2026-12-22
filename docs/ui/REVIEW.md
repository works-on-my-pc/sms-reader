# UX simplification review

Reviewed the shared page inventory, all 39 flows (including the newly separated optional operator-contact flow), and the Android, iOS and browser entry, administration, approval and response implementations. The revised design keeps one task per page and removes repeated decisions, satisfied prerequisites and duplicate confirmations. This is a source/design review, not physical-device or external-provider acceptance.

The authoritative result is [UX.md](../UX.md) and [contract.mjs](contract.mjs), with generated [flows](FLOWS.md), [inventory](INVENTORY.md) and [glossary](GLOSSARY.md). The matrix below records review decisions and migration work; it does not replace those definitions.

## Fresh-agent design cycles

### Cycle 1 — 2026-11-13

Reviewed all 47 pages, 166 controls and 39 flows across the declared Android/iOS/browser and agent-kind matrix. The broad simplification work described below, including the iOS direct-submission edits and route definitions, was already present as uncommitted work when this fresh review began; this cycle does not claim those earlier edits as new findings.

Two additional design corrections remove unnecessary progress actions:

- [FLOW-BROWSER-PHONE](FLOWS.md#flow-browser-phone) now starts automatic receiving-readiness checks on entry to the handoff page, without first requiring Open/install app. The optional explicit app-opening path remains separately covered as `open-phone`, with its denial/failure/exit outcomes. A ready receiving device still cannot prove that a native response or provider callback completed.
- [FLOW-DELETE-ACCOUNT](FLOWS.md#flow-delete-account) now marks acceptance/cleanup status checking as automatic after explicit deletion. Identity verification, acknowledgement, Apple revocation, uncertain-result reconciliation, bounded waiting and explicit retry/exit remain unchanged.

Validation passed: `npm run docs:ui`, `npm run check:ui`, and `npm run test:ui` (50 tests; 271 declared platform/agent scenarios). These results validate design consistency, not runtime migration. Another fresh-agent design cycle is required to check the revised design for convergence before implementation.

### Cycle 2 — 2026-11-13

Independent fresh-agent review of all 47 pages, 166 controls and 39 flows found **0 design findings**. Rechecked the Android/iOS/browser and agent-kind matrix; conditional authentication and installation setup; direct and hosted approval/delivery/return boundaries; object selection and search return context; pending-only Inbox; simple-form submission, wizard review and decline; and destructive confirmations. No further task page or required decision can be removed without losing an explicit contract boundary or existing request/credential semantics.

The design review has converged after two fresh-agent cycles. Runtime migration and implementation-to-specification review remain required; this result does not claim that current native/browser implementations match the design.

## Changes with fewer actions

Counts below measure relay actions after the stated entry condition. They exclude typing, native/provider interactions, retries, and closing the final outcome.

Rows describing graph routes compare the previous design with the revised design; they are not measured usability results. The workspace already contained the direct iOS submission changes at the start of this follow-up review. Additional work below completes missing recovery/re-entry paths and records their implementation limits.

| Task and entry condition | Before | Revised | Delivery state |
| --- | --- | --- | --- |
| Simple iOS form, fields completed | Review → declared action → Confirm: 3 | Declared action: 1 | iOS source and simulator regression tests updated; execution pending on macOS |
| iOS wizard, final review open | Declared action → Confirm: 2 | Declared action: 1 | iOS source and simulator regression tests updated; required final review stays |
| Native receiving setup, this installation already registered and ready | Default design unnecessarily visits permission and registration: 2 | Resume intended task: 0 | Conditional design route; runtime migration pending |
| Native receiving setup, notifications already enabled but installation unregistered | Default permission → registration: 2 | Explicit registration: 1 | Conditional design route; runtime migration pending |
| Change permissions, settings query already entered | Result → select connection → choose permissions again → Save: 4 | Result → select connection → Save: 3 | Contract includes the complete search-selection-save path; runtime search/navigation pending |
| Hosted connection, provider consent already open | Default graph starts at Configure and Authorize again | Review access → validated provider return | Conditional design route; provider behavior requires acceptance |
| Hosted connection, same session already approved | Default graph repeats setup and review | Validate/complete original provider return | Conditional design route; no new approval is inferred |
| Read policy/history | Graph routes reading through contact/refresh controls | Read on entry; contact/refresh optional | Contract corrected; no claim that shipped UIs previously required these actions |
| Registered, unpaused phone with notifications blocked | System settings → register again: 2 | System settings → resume retained task: 1 | Contract route; registration is retained, runtime migration pending |
| Paused registered phone with notifications ready | Registration used as setup recovery | Receive requests: 1 explicit setting action | Contract route; pause is never cleared by notification recovery alone |
| Loaded notification response | Continuation graph starts at Inbox selection again | Continue at the response action: 0 extra selections | Explicit response-open routes; native runtime acceptance pending |
| Direct pairing already approved | Default graph starts connect/approval again | Automatic delivery → readiness: 0 additional decisions | Same-session routes retain durable delivery acknowledgement; runtime acceptance pending |
| Wizard already open, owner chooses Decline | Graph exposes Decline only on the simple form page | Decline on any step or review: 1 | Native views already expose this; iOS selectors and simulator regression cases now cover both wizard locations, execution pending |
| Browser receiving setup completed on phone | Return → Check phone setup | Automatic readiness check: 0 acknowledgement actions | Contract route; current browser still requires migration |
| Search for Create agent / Open invitation | Search does not declare these destinations | Result → focused task | Contract targets and Back-to-query declared; runtime search pending |

## Whole-flow decisions

| Flow coverage | Simplest useful path / retained boundary |
| --- | --- |
| [FLOW-LOGIN](FLOWS.md#flow-login) | Direct provider button; skip only for a valid current account; resume the retained task without approving it. |
| [FLOW-PHONE](FLOWS.md#flow-phone), [FLOW-BROWSER-PHONE](FLOWS.md#flow-browser-phone) | Show only unmet native prerequisites. Blocked permission goes directly to system settings. Notification repair retains existing registration; paused devices explicitly resume on their reception page. Another ready phone can satisfy connection readiness, but cannot register this installation. Browser checks readiness automatically; that never proves a native response or provider callback completed. |
| [FLOW-CREATE-AGENT](FLOWS.md#flow-create-agent), [FLOW-IMPORT-TICKET](FLOWS.md#flow-import-ticket) | One declaration form, a separate private-ticket save task, then private import on the software host. Avoid a generic onboarding chooser between these tasks. |
| [FLOW-REGISTER-AGENT](FLOWS.md#flow-register-agent), [FLOW-DECLINE-REGISTRATION](FLOWS.md#flow-decline-registration) | An open link starts at the ownership decision; an approved retained attempt starts at software reconciliation. No repeated register command, recipient access or phone setup is bundled into ownership. |
| [FLOW-DIRECT-CONNECT](FLOWS.md#flow-direct-connect), [FLOW-OPEN-INVITATION](FLOWS.md#flow-open-invitation) | Open a valid public link directly at access review. Manual link/code entry is a fallback. Approved sessions resume delivery, and acknowledged delivery resumes readiness without another Connect. Running software consumes delivery automatically; progress does not require another phone/terminal confirmation. Durable save before acknowledgement stays. |
| [FLOW-DECLINE-PAIRING](FLOWS.md#flow-decline-pairing) | One explicit Decline on access review denies this session. It does not revoke an unrelated existing connection; Close alone does not decide the session. |
| [FLOW-HOSTED-CONNECT](FLOWS.md#flow-hosted-connect), [FLOW-HOSTED-OPERATOR](FLOWS.md#flow-hosted-operator) | Operator setup is separate. Recipient sees provider authorization and one access review, with conditional re-entry for completed setup. No recipient ticket download, local profile or credential copy. Original callback/client validation stays. |
| [FLOW-TUI-TOOLS](FLOWS.md#flow-tui-tools), [FLOW-SCRIPT-REQUEST](FLOWS.md#flow-script-request) | Configure one selected connection; let software check readiness and await results. No phone management step per request. Incomplete setup and terminal failures remain explicit. |
| [FLOW-NOTIFICATION-SMS](FLOWS.md#flow-notification-sms), [FLOW-NOTIFICATION-FORM](FLOWS.md#flow-notification-form) | Notification opens the selected response directly. Required setup stays in that retained destination. Loaded responses enter SMS/form submission through response-open routes, with no second Inbox selection, welcome page or unrelated administration in between. |
| [FLOW-SMS-ANDROID](FLOWS.md#flow-sms-android), [FLOW-SMS-IOS](FLOWS.md#flow-sms-ios) | Android consent can submit a single/chosen code. Manual Send is also directly available without first trying or denying consent. iOS always needs deliberate entry/AutoFill followed by Send. Do not remove platform consent to save a step. |
| [FLOW-FORM](FLOWS.md#flow-form), [FLOW-WIZARD](FLOWS.md#flow-wizard) | Simple form fields and declared actions share one answer page. A declared wizard opens its first reachable step directly, validates each step, prunes hidden answers and keeps final review. One final action submits; no duplicate Send dialog. |
| [FLOW-DECLINE-REQUEST](FLOWS.md#flow-decline-request), [FLOW-DECLINE-FORM](FLOWS.md#flow-decline-form), [FLOW-REQUEST-OUTCOME](FLOWS.md#flow-request-outcome) | Explicit cancellation/decline stays distinct from Close. Decline is available on simple forms, every wizard step and final review when declared; no completed answers or review detour is required. Terminal outcome remains readable without a secret value, then returns according to entry origin. |
| [FLOW-SEARCH](FLOWS.md#flow-search), [FLOW-HISTORY](FLOWS.md#flow-history) | Search destinations only, retain object task through explicit selection, and preserve query/results on Back. Object-free creation/invitation/setup results open the focused task directly. History loads on entry exclusively in Administration; refresh is optional. |
| [FLOW-DEVICE-RECEPTION](FLOWS.md#flow-device-reception), [FLOW-REMOVE-DEVICE](FLOWS.md#flow-remove-device) | Device selection and its task menu contain navigation only. Reception is one setting page; removal is a separate confirmation. Search may open either task directly after explicit device selection. |
| [FLOW-PERMISSIONS](FLOWS.md#flow-permissions), [FLOW-EXPIRY](FLOWS.md#flow-expiry), [FLOW-DISCONNECT](FLOWS.md#flow-disconnect) | Separate permission, expiry and revocation tasks. Search preserves the intended task through connection selection. Save returns to the invoking menu/list with accessible feedback; disconnect retains confirmation. |
| [FLOW-SHARE](FLOWS.md#flow-share), [FLOW-AGENT-AVAILABILITY](FLOWS.md#flow-agent-availability), [FLOW-AGENT-DELETE](FLOWS.md#flow-agent-delete), [FLOW-TICKET-CLEAR](FLOWS.md#flow-ticket-clear) | Each agent operation has a focused page. Share/copy uses only the public link. Availability changes need one explicit action; deletion and ticket clearing retain their consequence/confirmation boundary. |
| [FLOW-LINK-PROVIDER](FLOWS.md#flow-link-provider), [FLOW-SIGNOUT](FLOWS.md#flow-signout) | Provider selection opens its explicit link-consent task; no automatic email merge. Sign-out has one focused confirmation and clears private drafts. Neither appears inside device settings. |
| [FLOW-DELETE-ACCOUNT](FLOWS.md#flow-delete-account) | One consequence/acknowledgement task with required identity verification, then accepted/uncertain cleanup status. Reauthentication, Apple revocation and uncertain-result reconciliation remain. |
| [FLOW-PRIVACY](FLOWS.md#flow-privacy), [FLOW-PRIVACY-CONTACT](FLOWS.md#flow-privacy-contact) | Read without activating contact; operator contact is its own optional flow and returns to the policy. |

## Atomicity and navigation

Keep Settings → Administration / Peering / Account as the searchable hierarchy. Initial Login stays conditional; Inbox stays pending work only. A page may contain several fields for one decision, but lists contain selection/navigation, not embedded creation, sharing, permission editors or unrelated account actions.

The device reception editor previously included removal navigation. The design now introduces `DEVICE`, a navigation-only task menu, and moves that destination to `DEVICE-OPEN-REMOVE`; `DEVICE-RECEIVE-REMOVE` is retired and its references migrated in the generated inventory. Reception/removal page IDs and their mutation controls remain stable. Normal device browsing gains one task-menu choice to preserve atomic pages; task-oriented search avoids that menu after explicit selection. Fewer taps must not turn an editor into a management dashboard.

## Remaining implementation gaps

- **Android administration:** [AdministrationScreen.kt](../../android/app/src/main/java/com/bluegrain/smsrelay/AdministrationScreen.kt) still uses Access/Devices/History segments, embeds invitation input and connection controls in Access, and puts Account under Devices. [AgentsActivity.kt](../../android/app/src/main/java/com/bluegrain/smsrelay/AgentsActivity.kt) still combines creation/ticket operations and agent management. The settings hierarchy, search, focused object tasks and search return context need implementation and runtime coverage.
- **iOS administration and approvals:** [AdministrationViews.swift](../../ios/RequestRelay/AdministrationViews.swift) still combines Access, device controls, History and Account in one list; `AgentsScreen` combines creation and management. [OnboardingView.swift](../../ios/RequestRelay/OnboardingView.swift) combines existing permission/expiry edits and disconnect, and exposes management after approval. Split these according to the inventory; do not add another generic setup wizard.
- **iOS destructive boundaries:** the current Administration list immediately invokes disconnect, device removal and sign-out from its buttons. Those operations need the inventory's dedicated consequence/confirmation tasks. Reducing steps does not authorize removing confirmation; this gap remains unresolved by the flow documentation.
- **iOS Inbox:** [RequestViews.swift](../../ios/RequestRelay/RequestViews.swift) still groups SMS/forms into sections, can show an empty-form message while SMS is pending, and registers the device from Inbox. Migrate to one pending list, the single “All caught up” state, and the conditional Open Administration action. Response form submission is the implemented change in this review; this does not complete Inbox migration.
- **Browser:** [owned-services.html](../../server/public/owned-services.html) combines provider linking, creation/ticket state, the agent list and multi-operation details. [onboarding.html](../../server/public/onboarding.html) also exposes account-deletion/manage destinations around approval. Full administrative hierarchy/search parity and isolated agent/connection task pages remain a target. Keep browser request responses unsupported.
- **Setup and re-entry:** implement the new verified-state routes in native setup and retained approval navigation; do not infer them from a green graph check. Browser handoff still has a manual Check phone setup button. Verify automatic checks stop at the deadline, preserve a usable public link, and offer Retry/Close after failure. Returning a ready result must not skip provider callback validation or imply that a native request was answered.
- **Acceptance:** The new iOS submission tests need a macOS/Xcode simulator run. Native notifications, origin-aware returns, large text, keyboard/safe-area scrolling, screen readers, light/dark themes, phone handoffs and live provider callbacks require runtime acceptance on affected platforms. Existing historical screenshots do not demonstrate the revised design.

## Validation

Run `npm run docs:ui`, `npm run check:ui` and `npm run test:ui`. The contract validates all declared platform/agent combinations, conditional entry paths, failure/exit branches and required route coverage. Automatic routing/progress is restricted to observation/wait controls; it cannot silently turn authentication, approval, submission or commands into automatic actions. This proves design consistency only.

Every one of the 39 reviewed flows now has an explicit required coverage row. Regression checks protect the notification-repair/pause matrix, same-session approval/delivery re-entry, direct manual Android submission, loaded-response continuation, one-action wizard decline and object-free search destinations. No existing platform, agent kind or recovery outcome was removed to shorten a path.

The iOS changes cover `FLOW-FORM`, `FLOW-WIZARD` and `FLOW-DECLINE-FORM`. Their XCTest fixtures exercise direct valid submission, no submission on filling/review, required-field errors, declared decline without answers (including a wizard step), decline from wizard review, branch pruning and terminal-state draft clearing. Decline selectors now use their actual page IDs (`FORM`, `WIZARD`, `FORM-REVIEW`). These tests are checked in but are not marked passed without a simulator run.
