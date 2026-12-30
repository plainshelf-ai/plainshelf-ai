# PLAINSHELF Store Guardian — Technical Architecture Decision

**Status:** Proposed MVP architecture, pending implementation spike and review  
**Decision date:** 31 December 2026  
**Scope:** First controlled MVP; not a production-readiness approval

## 1. Executive decision

Use Shopify's official React Router app template as the application foundation, with TypeScript, Shopify CLI, and Shopify's maintained React Router app package.

Build a small modular monolith first. Keep the merchant-facing app, persistence layer, and monitoring execution code logically separated, but do not introduce microservices or complex infrastructure before usage requires it.

For the first end-to-end proof, implement one public storefront journey check and a manual “Run check” action. Add scheduled monitoring only after the check is repeatable and false-positive behavior is understood.

## 2. Why this stack

- Shopify currently recommends the React Router template for most new apps.
- The official template provides Shopify app authentication/integration patterns and is actively maintained.
- Shopify CLI supports development previews against a development store.
- TypeScript helps catch integration and data-shape errors earlier.
- A modular monolith minimizes deployment and operational complexity for a small team.

Official references:
- https://shopify.dev/docs/apps/build/scaffold-app
- https://shopify.dev/docs/api/libraries-and-templates
- https://shopify.dev/docs/api/shopify-app-react-router/latest
- https://shopify.dev/docs/apps/build/cli-for-apps/test-apps-locally

## 3. Proposed application shape

### Merchant application
- Shopify embedded app using the official React Router template.
- Shopify App Bridge / Polaris-compatible interface.
- Routes for overview, checks, findings, history, and settings.
- Server-side authorization on every store-scoped route and action.

### Application server
- Handles Shopify authentication and session lifecycle through the official library.
- Owns store records, check definitions, run requests, findings, and audit events.
- Exposes only authenticated, tenant-scoped operations to the merchant UI.
- Validates all input and enforces rate limits.

### Persistence
- Use PostgreSQL for durable multi-tenant production-shaped data.
- Keep the persistence interface isolated so local tests can use an ephemeral database or test database.
- Do not select a paid database vendor until deployment needs and free-tier terms have been checked.
- Store only the minimum merchant/store metadata and technical test evidence needed.

### Check execution
- Isolate browser automation from the request/response path.
- Use a bounded Playwright worker for browser-based storefront checks after a security and resource-use spike.
- Start with an explicit, user-triggered check; add a bounded scheduler later.
- Apply strict timeouts, concurrency limits, retry caps, and per-store quotas.
- Treat storefront content as untrusted input. Never execute merchant-provided scripts in an authenticated app context.

### Notifications
- Keep notifications out of the first vertical slice unless validation shows they are essential.
- Later add an adapter-based notification service with user-configurable channels and quieting controls.

## 4. First journey to prove

Initial candidate: open a merchant-selected public product page, confirm the page is reachable and a product form/variant selector is present, add a selected variant to the storefront cart, and verify that the cart reflects the expected item.

Constraints:
- Do not enter checkout or submit payment.
- Do not use customer accounts or real customer data.
- Do not collect payment information.
- Do not claim this proves the full purchase journey.
- Distinguish a blocked/ambiguous test from a failure.
- Record only necessary technical evidence; redact query parameters and avoid collecting personal data.

The exact test steps must be confirmed against representative development stores before being treated as reliable.

## 5. Shopify integration and API policy

- Use Shopify's official React Router app template and authentication library rather than implementing OAuth manually.
- Request no Admin API scopes unless a validated feature demonstrably needs them.
- The initial storefront test should rely on public storefront behavior wherever possible.
- If Admin API access becomes necessary, use the GraphQL Admin API; Shopify marks REST Admin API as legacy.
- Pin a stable API version explicitly. As of 31 December 2026, Shopify lists 2026-10 as the latest stable version. Re-check quarterly before upgrades.
- Configure and verify app-uninstalled handling and token/session cleanup using current official docs and template conventions.
- Do not request protected customer data for the MVP.

Official references:
- https://shopify.dev/docs/apps/build/authentication-authorization
- https://shopify.dev/docs/apps/build/apis
- https://shopify.dev/docs/api/usage/versioning
- https://shopify.dev/docs/api/admin-rest/usage/versioning
- https://shopify.dev/docs/apps/launch/protected-customer-data

## 6. Initial data model

Minimum logical entities:

- **Shop:** internal ID, canonical myshopify domain, installation state, created/updated timestamps.
- **Session/credential reference:** managed using the official library's secure session storage; never expose tokens to the browser or logs.
- **CheckDefinition:** shop ID, target public URL, journey type, configuration, enabled state.
- **CheckRun:** shop ID, check ID, started/finished timestamps, status (passed, failed, blocked, error), runner version.
- **Finding:** run ID, affected step, observed evidence, inferred explanation (optional), unknowns, safe next step.
- **AuditEvent:** shop ID, actor/system action, timestamp, outcome; exclude secrets and unnecessary personal data.

Every store-owned record must be scoped by shop ID. Enforce tenant isolation in the data access layer, not only in UI filtering.

## 7. Security and abuse controls

- Validate canonical Shopify shop domains during authentication.
- Prevent SSRF: allow only approved Shopify storefront domains and explicitly validated redirects; block private, loopback, link-local, and metadata-service IP ranges.
- Revalidate every redirect and resolved address before the worker follows it.
- Run browser workers in an isolated, least-privilege environment with no access to app secrets.
- Do not load arbitrary merchant-supplied extensions or scripts in the authenticated admin origin.
- Apply per-shop rate limits, concurrency caps, timeouts, and bounded retries.
- Redact secrets, cookies, authorization headers, and sensitive query parameters from logs and screenshots.
- Encrypt credentials and sensitive data at rest and in transit.
- Verify webhook authenticity and make webhook handling idempotent.
- Provide disconnect/uninstall cleanup and documented retention/deletion behavior.
- Keep test, development, and production data separate.

## 8. Reliability and evidence semantics

Every result must classify information as:

- **Observed:** directly measured by the test.
- **Inferred:** a possible explanation supported by evidence.
- **Unknown:** not established by the available test.

Statuses:
- **Passed:** all defined assertions for this run succeeded.
- **Failed:** a defined assertion failed with evidence.
- **Blocked:** the test could not reach a trustworthy conclusion (for example, bot challenge or unsupported storefront behavior).
- **Error:** the monitoring system itself failed or timed out.

A failed check is not automatically proof of lost sales or a definitive root cause. Retest before escalating persistent findings, and preserve the original and retest results.

## 9. Testing plan

Automated:
- Unit tests for URL validation, domain/redirect policy, result classification, and tenant-scoped data access.
- Integration tests for Shopify auth/session handling, webhook verification, persistence, and rate limits.
- Worker tests against controlled fixture storefronts with known success and failure states.
- Regression tests for blocked/ambiguous pages and transient network errors.

Manual:
- Install on a Shopify development store.
- Verify install, app access, uninstall, and re-install behavior.
- Run the test on a controlled product page.
- Introduce a safe fixture failure and confirm classification.
- Verify retest behavior.
- Check mobile layouts and keyboard accessibility.

No test should use a real merchant's production store without informed permission and appropriate oversight.

## 10. Deployment and cost policy

- Local development and Shopify development-store preview first.
- Choose hosting and database providers only after estimating worker runtime, browser resource needs, data retention, and expected check frequency.
- Confirm free-tier limits, regional availability, data-processing terms, and operational constraints before selecting a vendor.
- Do not introduce paid services or enable paid usage without explicit approval.
- Do not promise 24/7 monitoring until the scheduler, worker reliability, alert delivery, and operational response are measured.

## 11. Implementation sequence

1. Scaffold the official React Router TypeScript template locally using Shopify CLI.
2. Commit the unmodified scaffold to a feature branch and verify install/build.
3. Add the minimal merchant dashboard and store-scoped persistence.
4. Implement a deterministic fixture-based journey runner.
5. Implement the first controlled public storefront check.
6. Add evidence records, findings, and manual retest.
7. Run automated and manual tests; record results and known limitations.
8. Only then evaluate scheduling and notification delivery.

## 12. Unresolved decisions / blockers

- A local development environment with Node.js, package manager, Git, and Shopify CLI is needed to scaffold and run the official template.
- A Shopify development store and developer account are needed to validate embedded installation and authentication.
- Browser-worker hosting and database provider remain undecided pending a cost/security review.
- The precise first journey and test assertions require a controlled-store spike.
- No code has yet been scaffolded or executed; this document is an architecture decision proposal, not evidence of a working app.
