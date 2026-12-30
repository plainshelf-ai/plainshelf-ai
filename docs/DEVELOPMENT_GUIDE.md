# PLAINSHELF Development Guide

## Purpose

This repository is the source of truth for PLAINSHELF product decisions, implementation, and review. The initial product is Store Guardian.

## Current repository state

The repository began as a vision/README foundation. Do not assume an application framework, backend, database, hosting provider, or Shopify app implementation exists until it is inspected and verified.

## Agent working rules

1. Inspect the repository before proposing or changing implementation.
2. Prefer small, reviewable changes on feature branches; do not commit directly to `main`.
3. Read the relevant product specification and roadmap before coding.
4. Verify current official Shopify documentation before selecting API versions, scopes, webhook topics, or app architecture.
5. Keep the MVP read-only and guidance-first; do not implement automatic live-store modifications.
6. Never put API keys, access tokens, passwords, private customer data, or merchant secrets in source control, logs, screenshots, or test fixtures.
7. Use synthetic test data by default.
8. Request the minimum Shopify permissions required by validated features.
9. Add tests for meaningful behavior and document what was and was not tested.
10. Report work accurately as planned, in progress, built, tested, verified, or released.
11. Do not claim production readiness based only on code review or a successful local build.
12. Do not deploy, spend money, contact merchants, change production stores, or make public commitments without explicit authorization and appropriate oversight.

## Engineering quality bar

- Clear module boundaries and maintainable naming.
- Input validation at trust boundaries.
- Secure secret management through environment configuration or an approved secret manager.
- Tenant isolation for all store-specific records and operations.
- Authentication and authorization checks on every protected operation.
- Rate limits, timeouts, and bounded retries for external requests.
- Safe handling of partial failures and unavailable storefronts.
- Structured logs that exclude secrets and unnecessary personal data.
- Accessible, responsive interfaces with useful empty, loading, error, and success states.
- Automated tests for critical paths.

## Store Guardian evidence model

Every finding should distinguish:

- **Observed:** directly measured test result or captured signal.
- **Inferred:** a plausible explanation supported by evidence.
- **Unknown:** information the product cannot currently determine.

Never convert an inference into a fact. Include test timestamp, test context, affected step, and retest outcome where available.

## Definition of done

A change is complete only when:
- Acceptance criteria are met.
- Relevant automated tests pass, or the absence/failure is clearly reported.
- Security and privacy implications are reviewed.
- User-facing behavior is understandable and accessible.
- Documentation is updated where necessary.
- The exact verification performed is recorded.

## Pull request expectations

Each pull request should include:
- Problem and intended outcome.
- Scope and notable design choices.
- Files changed.
- Tests run and results.
- Known limitations and follow-up work.
- Any security, privacy, permission, or migration impact.

## Local development

No stack has been selected yet. Choose one only after inspecting requirements and comparing maintenance burden, free-tier constraints, Shopify compatibility, and deployment needs. Avoid adding dependencies without a clear reason.
