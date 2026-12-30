# PLAINSHELF Store Guardian — MVP Product Specification

**Status:** Proposed foundation; not yet validated with merchants  
**Product promise:** Know what broke. Know what to try. Know when it is fixed.  
**Brand:** PLAINSHELF — Intelligence that earns trust.

## 1. Problem hypothesis

Shopify merchants can lose confidence in their storefront when important shopping journeys fail or behave inconsistently. Failures may be missed until a customer reports them or business performance changes. Existing monitoring can identify symptoms, but merchants may still need help understanding what to investigate and whether a fix worked.

This is a hypothesis to validate, not a proven market fact.

## 2. Target customer hypothesis

Initial segment to investigate: small and growing Shopify merchants who have meaningful storefront activity, use several apps or a customized theme, and do not have a developer continuously available.

Do not treat this segment as validated until interviews and observed cases support it.

## 3. Core job to be done

“When an important part of my storefront stops working, help me understand the failure, decide what to check first, and confirm whether the problem is resolved.”

## 4. MVP workflow

1. **Understand:** merchant selects or confirms the storefront journeys that matter.
2. **Detect:** run controlled, repeatable checks and record the failing step and evidence.
3. **Explain:** present observed facts separately from hypotheses; rank likely causes only when evidence supports doing so.
4. **Guide:** provide safe, reversible troubleshooting steps with clear warnings and escalation guidance.
5. **Verify:** rerun the same check and report whether the observed failure persists.

## 5. Initial scope

- Store connection and minimum necessary permissions.
- A small, dependable set of storefront journey checks.
- Clear pass/fail/blocked states and timestamps.
- Evidence capture that avoids unnecessary personal or customer data.
- Actionable, plain-language troubleshooting guidance.
- Retesting and a history of results.
- Basic notification preferences.
- Mobile-friendly merchant dashboard.

## 6. Explicit non-goals for the first release

- Automatically editing live themes, app settings, or merchant code.
- Claiming to detect every possible storefront or third-party app failure.
- Claiming definitive root-cause attribution when evidence is incomplete.
- Completing or simulating real purchases or handling payment credentials.
- Collecting customer/order/payment data unless a later, justified requirement and appropriate approval exist.
- Building a broad all-in-one commerce platform before the first product is validated.

## 7. Trust and safety requirements

- Read-only/guidance-first operation for the MVP.
- Least-privilege access and clear explanation of each requested permission.
- Never request merchant passwords, payment details, or customer records for routine troubleshooting.
- Separate observed evidence, inferred possibilities, and unknowns.
- Show test time, affected journey, and reproducible failure context.
- Make uncertainty visible; never fabricate a diagnosis.
- Provide a clear way to pause monitoring and disconnect the store.
- Protect credentials and tokens; never commit secrets to source control.

## 8. Success measures

Instrument and report:
- Store connection completion rate.
- First successful test completion rate.
- Percentage of alerts with actionable evidence.
- Merchant-rated usefulness of guidance.
- Retest completion and observed recovery rate.
- False-positive rate and time to detect known test failures.
- Pilot activation and continued use.
- Willingness to pay and first paid conversion.

Do not set targets without a baseline or label hypotheses as results.

## 9. Validation gates

Before substantial product build:
- Conduct 10 structured merchant interviews, subject to appropriate permission and oversight.
- Seek specific recent failure stories rather than opinions about a hypothetical product.
- Aim for at least 7 of 10 interviewees to describe a meaningful recent problem; treat this as a provisional decision threshold, not statistical proof.
- Obtain permission to study at least 3–5 representative, non-sensitive failure cases if possible.
- Test whether merchants value guided resolution and verification beyond alerts alone.
- Test pricing only after demonstrating the value proposition; current price ideas are unvalidated.

If evidence is weak, narrow or change the problem before adding features.

## 10. Positioning guardrails

Candidate positioning: “Storefront checks with clear next steps and proof when the issue is resolved.”

Do not claim “the only,” “best,” “complete,” “zero false positives,” or guaranteed sales recovery without robust evidence.

## 11. Open questions

- Which storefront journeys can be tested reliably without customer or payment data?
- What test frequency gives useful coverage at an affordable operating cost?
- How should browser, region, device, and theme/app context be represented?
- Which signals support a useful diagnosis versus merely a guess?
- Which notification channel is most valuable to the initial segment?
- What is the minimum Shopify permission set for the validated feature set?

Resolve these through research, prototypes, and current official Shopify documentation before implementation decisions are locked.
