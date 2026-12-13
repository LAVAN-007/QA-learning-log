# Day 01 — Software Testing Fundamentals

**Date** December 13, 2026

## SDLC and STLC

- **Software Development Life Cycle (SDLC)** covers the life of the product, from planning and requirements through design, development, testing, release, and maintenance.
- **Software Testing Life Cycle (STLC)** describes the work of testing. It typically includes analyzing requirements, planning tests, designing test cases and data, preparing the environment, executing tests, reporting defects, and summarizing results.
- Testing work can start during requirements review. In an iterative team, teams repeat or overlap these activities as features change.
- **Example.** For an online store's discount feature, the SDLC includes defining the discount rules, building the feature, releasing it, and maintaining it. The STLC includes clarifying whether discounts can stack, preparing carts and coupon data, checking valid and expired codes, and reporting any incorrect totals.

## Manual testing principles

- **Know the expected result.** Use the requirements or agreed behavior. If the rules are unclear, ask before recording a pass or fail.
- **Cover positive, negative, and boundary cases.** For a coupon that requires a $50.00 subtotal, try $60.00 with a valid code, try an expired code, and check $49.99, $50.00, and $50.01 with the valid code. Isolate one condition at a time so you can explain the result.
- **Test the highest-risk flows first.** A wrong checkout total directly affects customers and payments. Check it early, then use exploratory testing to investigate related behavior, such as what happens when an item is removed after a coupon is applied.
- **Record reproducible evidence.** Capture the build, environment, relevant test data, steps, expected result, and actual result. Attach a screenshot or log when it helps explain the defect.
- **Verify fixes and check nearby behavior.** Rerun the original failing case to confirm the fix. Then run regression tests for related flows, such as changing item quantities and recalculating tax.
- **Report what you covered.** Passing results give confidence in the scenarios tested. Record significant gaps and any tests blocked by missing data or an unavailable environment.

## Severity and priority

- **Severity** describes how much harm or disruption a defect causes when it occurs.
- **Priority** describes how urgently the team should fix the defect. Release timing, customer exposure, and available workarounds can affect the decision during triage.

| Defect | Severity | Priority |
| --- | --- | --- |
| A bulk import crashes before saving any records in an admin feature that is disabled in production and scheduled for a future release. | **High.** The feature cannot complete its core task. | **Low for the current release.** The feature is off in production, and the team can schedule the fix before enabling it. |
| The partner's name is misspelled in a homepage banner for a campaign that launches today. | **Low.** The banner and shopping flow still work. | **High.** The public launch makes the correction time-sensitive. |

## Interview questions

1. **How do SDLC and STLC differ?** SDLC covers the product's full development and maintenance. STLC covers the activities needed to plan, perform, and report testing throughout that work.
2. **How would you manually test a $50.00 minimum coupon subtotal?** Set up otherwise eligible carts at $49.99, $50.00, and $50.01. Apply the same valid code to each cart. Confirm it is rejected below $50.00 and applied correctly at and above $50.00.
3. **Can a high-severity bug have low priority?** Yes. A crash in a feature that is disabled in production can have high severity while the current release gives its fix low priority. Reassess the priority before enabling the feature.
