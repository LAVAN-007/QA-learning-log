# Day 07 — Week 1 Manual QA Mini Project and Mock Interview

## 1. Plan a small test project

Imagine a shop asks you to check that shoppers can place an order before an update goes live. Decide what you will check and write it down. That is your **test scope**. For this project, cover sign-in, adding and removing products, the required first-name field, and order confirmation.

Your **test scenario** is to check that a shopper can prepare a cart and place an order. A **test case** is a specific check with steps, test data, and an expected result. Write the expected result before you run each case. Afterward, record what happened and decide the status.

## 2. Run the checks on Swag Labs

Use the free [Swag Labs demo](https://www.saucedemo.com/) with username `standard_user` and password `secret_sauce`. Start signed out with an empty cart. Use the sample details below for checkout. [Sauce Labs demo instructions](https://saucelabs-training.github.io/#running-a-real-test)

| ID | What to do | Expected result | Actual result | Status |
| --- | --- | --- | --- | --- |
| `D07-01` | Sign in. Add two different products and open the cart. | The Products page opens after sign-in. The cart badge shows `2` and both products are listed. | Record the page and products you saw. | Fill in after testing. |
| `D07-02` | With two products in the cart, remove one. | Only the other product remains and the badge shows `1`. | Record the remaining product and badge count. | Fill in after testing. |
| `D07-03` | With one product in the cart, open **Checkout**. Leave **First Name** blank, enter `Test` and `12345` in the other fields, and click **Continue**. | The form stays open and shows a first-name error. | Record the page and copy the exact error you saw. | Fill in after testing. |
| `D07-04` | On the checkout form, enter `Jamie` as the first name and make sure the other fields still contain `Test` and `12345`. Click **Continue**, check the overview, and click **Finish**. | The order overview lists the remaining product with quantity `1`. An order confirmation appears after **Finish**. | Record the item, quantity, and confirmation you saw. | Fill in after testing. |

If a case starts on a different screen from where the previous case ended, return to the cart and reopen checkout as needed. Mark **Pass** when the expected result matches what you saw, **Fail** when it differs, or **Blocked** if you could not run the check. If a case is blocked, write down what stopped you.

## 3. Write a test summary and report any mismatch

Use two sentences to tell the team what you covered and how the run went.

> I checked sign-in, cart updates, and checkout on Swag Labs. Of the four cases, ___ passed, ___ failed, and ___ were blocked.

If a case fails, write a short report with a clear title, the case ID, your browser, the starting point, repeatable steps, and the expected and actual results. For example, if removing a product left the badge at `2`, a title could be **Cart badge stays at 2 after removing one of two items**. Record that as a bug only if you observe the mismatch. If every case passes, record that result in your summary.

## 4. Mock interview practice

| Interview prompt | Example response |
| --- | --- |
| **Walk me through how you tested checkout.** | “I started with an empty cart and checked that adding and removing products updated it correctly. Then I tried a blank first name and a completed form. I compared each result with what I had written before testing.” |
| **What testing level did you practice when you placed an order?** | “System testing. I used the complete app to check the shopping flow from sign-in to order confirmation.” |
| **What would you do if the cart badge stayed at two after removing an item?** | “I’d try the same steps again, record the badge count and the remaining product, and report the difference so someone else could repeat it.” |

Say your first answer out loud in about 30 seconds. Add one result you actually observed from your run.
