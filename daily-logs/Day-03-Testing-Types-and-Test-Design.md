# Day 03 — Functional and Non-Functional Testing & Test Design

## 1. What does the app do, and how well does it do it?

Yesterday, you left **First Name** blank and checked whether checkout showed an error. Today, look at the same screen from two angles.

| Type | What you check | Checkout example |
| --- | --- | --- |
| **Functional testing** | Whether the app does what it should. | Clicking **Continue** with a blank first name keeps the form open and shows an error. |
| **Non-functional testing** | How well the app works, such as how easy it is to use or how quickly it responds. | Check whether a shopper can spot the error and tell which field to fix. This is a **usability** check, which means checking ease of use. |

On Day 2, **system testing** told you that you were checking the assembled app. On Day 3, the **test type** tells you what you are checking in that app, such as whether the error appears or how easy it is to understand. [ISTQB test types](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=29)

## 2. How do you choose what to try?

Imagine a store offers a coupon for orders of **₹500 or more**. You can choose a few values that check different parts of the rule. These ways of picking useful checks are called **test design techniques**.

| Technique | How to use it | Example |
| --- | --- | --- |
| **Equivalence partitioning** | Group inputs that should behave the same way. Pick one from each group. | Try ₹300 from the group below ₹500 and ₹700 from the group at or above ₹500. |
| **Boundary value analysis** | Try values where a rule changes and values close to that point. | Try ₹499, ₹500, and ₹501. Exactly ₹500 should qualify. |
| **Decision table testing** | List combinations of conditions and what should happen for each one. | If the coupon must also be unexpired, check the four combinations of eligible or ineligible order totals and expired or unexpired coupons. Only an eligible total with an unexpired coupon should receive the discount. |
| **State transition testing** | Check how an action moves the app from one situation to another. | Start with an empty cart, add an item, then remove it. Check that the cart returns to empty. |

Here is the coupon rule as a decision table. Each row gives you one check to run.

| Order total | Coupon | Expected result |
| --- | --- | --- |
| Below ₹500 | Valid | No discount |
| Below ₹500 | Expired | No discount |
| ₹500 or more | Valid | Apply the discount |
| ₹500 or more | Expired | No discount |

Each example uses a stated rule to decide what should happen. If the rule is unclear, write down what you saw and ask for clarification before calling it a bug. [ISTQB test design techniques](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=39)

## 3. Hands-on practice with Swag Labs

1. Open the free [Swag Labs demo](https://www.saucedemo.com/) and sign in with `standard_user` and `secret_sauce`.
2. Start with an empty cart. Add one product, open the cart, and click **Checkout**.
3. Leave **First Name** blank. Enter `Test` for **Last Name** and `12345` for **Zip/Postal Code**. Click **Continue**. Record whether the form stays open and copy the error message you see.
4. Repeat with `A` and then `Al` as the first name, keeping the other fields the same. If the overview opens, click the cart icon, click **Checkout** again, and re-enter the practice details before the next run. Use the exercise rule that a first name needs at least one character.
5. Fill in the last two columns below. Mark **Pass** if what happened matches what you expected, or **Fail** if it differs. While the error is visible, also note where it appears and whether it helps you identify which field to fix. That observation is your usability check.

| Input | Expected Result | Actual Result | Status |
| --- | --- | --- | --- |
| Blank first name (0 characters) | The form stays open and shows a first-name error. | Write what you saw. | Fill in after testing. |
| `A` (1 character) | **Continue** opens the order overview. | Write what you saw. | Fill in after testing. |
| `Al` (2 characters) | **Continue** opens the order overview. | Write what you saw. | Fill in after testing. |

## 4. Quick memory trick

**Test type** tells you what to check. **Test design technique** helps you pick the inputs or actions to try.
