# Delivery plan — Tutorial Supplier Risk Dashboard

Sprints are two weeks. Each sprint closes with a demo and an approval gate.

| Sprint | Focus | Exit criteria |
| --- | --- | --- |
| Sprint 1 | Foundation: repo, pipelines, schema | CI green, API deployed |
| Sprint 2 | Core scope | Approved user stories delivered |
| Sprint 3 | Hardening and release | Tests pass, release gate approved |

## Approved scope

- **Entity model** (suppliers, issues, statuses, risk indicators) is inferred because the intake doesn’t define specific fields—final names and enumerations need confirmation.
- **Access model and authentication**: no identity provider is specified; plan assumes local auth scaffolding with pluggable provider hooks.
- **Non-functional targets** (performance budgets, uptime, data retention) and DevOps conventions are absent; defaults will follow prior factory baselines unless guidance is provided.
- **External integrations**: none are described; all data interactions stay within the tutorial stack.
- **Derived UX**: since no mockups were provided, the layout follows the “UX Mockups (Derived)” portion of the requirements artifact; stakeholders should validate the proposed screen hierarchy before implementation.
- **Dashboard view**: responsive Ionic grid/list displaying supplier name, issue summary, status, risk score, and last-update timestamp. Includes skeleton loading, empty state, and retry flow for failed fetches.
- **Search & filters**: client-side input debounced and sent to API query parameters (`q`, `status`, `riskLevel`). UI chips/toggles for quick filtering.
- **Issue drill-in**: details page with editable sections (overview, supplier contacts, mitigation steps, status history). Implements optimistic updates with rollback on error and success/error toasts.
- **Issue creation/update**: modal or routed form with field validation, masking for sensitive notes, and confirmation dialogs. Required fields: supplier identifier, issue title, risk level, status, owner, due date.
- **Activity log**: sidebar listing last five changes per issue for transparency.
- **Tutorial helper**: inline guidance panel describing each step of the main workflow, fulfilling the “tutorial application” requirement.
- **UI**: Angular + Ionic standalone components, leveraging Angular Router for Dashboard → Issue Detail → Edit/Create flows. State managed via signals or NGXS (state container) for clarity and testability. All runtime URLs, feature flags, and pagination sizes read from a `/config/dev.json` (and environment-specific variants) loaded at bootstrap.
