# Day 05 — Defect Life Cycle, Severity, Priority, and Bug Reporting

## 1. Follow a problem from discovery to closure

Imagine you leave **First Name** blank and checkout still opens the order overview. The expected rule says a first name is required. You record what happened so someone else can repeat the check and investigate.

The journey of that report is called the **defect life cycle**. Here is one common path.

| Status | What happens |
| --- | --- |
| **New** | QA records the problem and the steps that triggered it. |
| **In review** | The team checks the rule, tries to repeat the problem, and decides what to do. |
| **In progress** | A developer works on the fix. |
| **Ready for retest** | The fix is available for QA to try. A retest means repeating the check that failed. |
| **Closed** | QA confirms the fix and the team closes the report. |

If the same failure still happens during the retest, the team can **reopen** the report. A team can also link a report to one already filed for the same problem or schedule the fix for later. Status names vary between teams. [ISTQB defect management](https://isqi.org/media/be/56/9a/1710923218/ISTQB_CTFL_Syllabus-v4.0_EN_.pdf#page=56)

## 2. Judge the impact and urgency

**Severity** is how much trouble the bug causes. If all shoppers are blocked from checking out, the severity is high because they cannot buy anything.

**Priority** is how soon the team should fix the bug. A typo on today's sale banner might be urgent because the banner is live and the sale ends tonight, even though shoppers can still buy things. The team considers who is affected, whether they have another way to finish the task, and when the fix is needed.

## 3. Write a bug report someone can use

This is a **simulated report** for practice. The actual result below is made up for this exercise.

| Field | Example |
| --- | --- |
| **Title** | Checkout opens order overview with First Name blank |
| **Where it happened** | Swag Labs checkout form. When running a real check, add your browser, device, and app version if available. |
| **Starting point** | Signed in as `standard_user`, with one item in the cart and the cart page open. |
| **Steps to reproduce** | 1. Click **Checkout**. 2. Leave **First Name** blank. 3. Enter `Test` for **Last Name** and `12345` for **Zip/Postal Code**. 4. Click **Continue**. |
| **Expected result** | The form stays open and shows a first-name error. |
| **Simulated actual result** | The order overview opens with the first name blank. |
| **Severity and priority** | Example for a store that needs the name to fill an order. Medium severity because checkout works but it can pass along incomplete details. High priority if the store plans to release this checkout today. |
| **Related test case and evidence** | `TC_CHK_02` from Day 4. For a real failure, attach a screenshot if it helps show what happened. |

## 4. Hands-on practice with Swag Labs

1. Open the free [Swag Labs demo](https://www.saucedemo.com/) and run the blank first-name case from [Day 4](Day-04-Test-Scenarios-and-Test-Cases.md).
2. Record what you saw in your test sheet. If the form stays open and shows the expected error, mark the case **Pass**.
3. Write a bug report if you see a mismatch. If the case passes, write a separate report labeled **Simulated** and use the made-up result above. Give the report a clear title and one reason for each rating you choose.
4. Imagine the team posts a fix. Write what you would check again and when you would close or reopen the report.
