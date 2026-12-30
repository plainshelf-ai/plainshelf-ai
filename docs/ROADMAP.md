# PLAINSHELF — Store Guardian Roadmap

**Status:** Working plan; gates depend on evidence and available resources.

## Operating principle

Build the smallest trustworthy product that solves a painful, recurring merchant problem. Do not equate completed tasks, features, registrations, or website traffic with product-market fit.

## Phase 0 — Foundation and validation

- [x] Establish company vision and product direction in repository README.
- [x] Create initial product specification.
- [x] Review the proposed MVP scope against current official Shopify documentation; detailed architecture is recorded in TECHNICAL_ARCHITECTURE.md.
- [ ] Conduct structured merchant interviews with appropriate permission and oversight.
- [ ] Collect real, non-sensitive examples of storefront failures.
- [ ] Confirm the highest-value initial journey and target merchant segment.
- [ ] Decide whether evidence justifies an MVP build.

**Exit gate:** Specific repeated problems, a narrow testable use case, and credible evidence that merchants value guided resolution and verification.

## Phase 1 — Technical design

- [x] Confirm the recommended app foundation, API-version policy, authentication approach, and data-minimization direction from current official docs. Distribution details still require confirmation before launch.
- [x] Record a proposed modular-monolith architecture and staged implementation plan in TECHNICAL_ARCHITECTURE.md. Hosting/database vendor selection remains open.
- [ ] Threat-model store tokens, tenant isolation, test execution, evidence storage, and notifications.
- [ ] Define test reliability, retry rules, timeouts, and false-positive handling.
- [ ] Define data retention and deletion behavior.
- [ ] Create an implementation plan with testable acceptance criteria.

**Exit gate:** Architecture reviewed; security and data boundaries documented; no unresolved critical design risks.

## Phase 2 — MVP implementation

- [ ] Store connection using minimum required permissions.
- [ ] One dependable storefront journey test.
- [ ] Evidence-backed status and event history.
- [ ] Plain-language troubleshooting guidance that distinguishes facts from hypotheses.
- [ ] Manual retest and recovery verification.
- [ ] Responsive dashboard.
- [ ] Automated unit/integration checks and documented manual test plan.

**Exit gate:** End-to-end flow works in a controlled test store and failure cases are reproducible.

## Phase 3 — Controlled pilot

- [ ] Recruit a small number of consenting pilot merchants with appropriate oversight.
- [ ] Test on real storefronts without requesting unnecessary customer data.
- [ ] Measure false positives, missed failures, usefulness, and time-to-understanding.
- [ ] Fix reliability and usability issues before expanding scope.
- [ ] Test willingness to pay based on demonstrated value.

**Exit gate:** Merchants repeatedly use the product, trust its findings, and at least some show credible willingness to pay.

## Phase 4 — First commercial release

- [ ] Complete platform, privacy, security, and distribution requirements.
- [ ] Prepare onboarding, support, status communication, and incident handling.
- [ ] Confirm operating costs and sustainable pricing.
- [ ] Release only after explicit production approval and required adult oversight.
- [ ] Monitor activation, retention, reliability, support burden, and revenue.

## Phase 5 — Repeatable growth

- [ ] Identify the acquisition channel with the best measured customer economics.
- [ ] Improve activation and time-to-first-value.
- [ ] Build referral and educational loops where customers benefit.
- [ ] Expand test coverage only where demand and reliability justify it.
- [ ] Consider adjacent products only after Store Guardian demonstrates repeatable value.

## Decision rules

- Reliability before breadth.
- Evidence before claims.
- Retention before aggressive acquisition.
- Revenue quality before vanity growth.
- No paid services or subscriptions without explicit approval.
- No production changes, customer outreach, contracts, or public commitments without required authorization and oversight.

## Current highest-priority action

A Node.js 22 GitHub Codespaces development-container configuration and iPhone-friendly setup guide have been committed on `build/store-guardian-cloud-foundation`. Next, create the Codespace only after confirming the billing owner and included usage; do not enable paid usage. Then scaffold Shopify's official React Router TypeScript template, run a real build, and validate the first storefront journey against controlled fixtures. In parallel, complete merchant problem validation before committing to ongoing monitoring scope or costs.

**Implementation status:** Cloud environment configuration is prepared but not yet executed. The Shopify app scaffold, app build, and automated tests do not yet exist or have not yet been run.
