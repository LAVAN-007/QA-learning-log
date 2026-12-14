# Day 02 — STLC and Testing Levels

## 1. How do testers organize their work?

Think back to your Day 1 checkout check. You knew the app should show an error when **First Name** was blank. You tried it and compared what the app did with what you expected. A team also has to decide which checks to run, get everything ready, and share the results.

This workflow is called the **Software Testing Life Cycle (STLC)**. Day 1's **Software Development Life Cycle (SDLC)** covers the app's whole journey. The STLC describes the testing work along that journey.

| Step | What it means | Shopping checkout example |
| --- | --- | --- |
| **Requirements analysis** | Understand what the app should do. | Confirm that shoppers must enter a first name before they can continue. |
| **Test planning** | Decide what to check and what to do first. | Check that leaving the name blank stops checkout and that entering a name lets the shopper continue. |
| **Test case design** | Write what to do, what to enter, and what should happen. | Leave **First Name** blank, fill in the other fields, and expect an error when you click **Continue**. |
| **Test setup** | Get the site, account, browser, and practice data ready. | Sign in with the demo account and put one item in the cart. |
| **Test execution** | Run the checks and write down what actually happened. | Record the exact error message. Mark **Pass** if the form stays open and shows the expected error. |
| **Test completion** | Summarize the results and any work still open. | Note which checkout checks passed, failed, or could not be run. |

These steps can overlap or repeat. If the team changes a checkout rule, update the written check and run it again. [ISTQB test activities](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=19)

## 2. How much of the app are you checking?

You can check one small piece by itself, check how pieces work together, try the whole app, or ask people who will use it to see whether it meets their needs. These are different **testing levels**.

| Testing level | What you check | Shopping app example |
| --- | --- | --- |
| **Unit testing** | One small piece of code by itself. | Give the piece of code that checks first names an empty value and check that it rejects it. |
| **Integration testing** | How two or more parts work together. | Check that the cart passes the correct item and quantity to checkout. |
| **System testing** | How the complete app behaves. | Sign in, add a product, check out, and reach the order confirmation. |
| **User Acceptance Testing (UAT)** | Whether the app meets the needs of the people who will use it. | A representative shopper tries placing an order and confirms that they can review their items and finish the purchase as needed. |

Integration checks can cover parts within one app or connections to outside services. UAT is one form of acceptance testing. [ISTQB testing levels](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=29)

## 3. Hands-on practice with Swag Labs

**Goal.** Use the STLC steps to run two checkout checks through the browser and record your results.

1. Open the free [Swag Labs demo site](https://www.saucedemo.com/) and sign in with `standard_user` and `secret_sauce`.
2. Start with an empty cart. Add one product, open the cart, and check that it shows the product you picked with a quantity of `1`. Click **Checkout**.
3. Leave **First Name** blank. Enter `Test` for **Last Name** and `12345` for **Zip/Postal Code**. Click **Continue**. Check whether the form stays open and shows a first-name error. Copy the message you actually see.
4. Enter `Jamie` for **First Name**, make sure the other two fields are still filled, and click **Continue**. Check that the overview shows your product with a quantity of `1`. Click **Finish** and check for the order confirmation.
5. Fill in the last two columns below. If you cannot run a check, record what stopped you. Summarize your results in one sentence.

| Input | Expected Result | Actual Result | Status |
| --- | --- | --- | --- |
| Leave **First Name** blank, fill the other fields, and click **Continue**. | The form stays open and shows a first-name error. | Write what you saw. | Fill in after testing. |
| Complete the form, check the overview, and click **Finish**. | The overview shows your item with quantity `1`, and an order confirmation appears after you finish. | Write what you saw. | Fill in after testing. |

The browser exercise lets you observe the full app. To check the name rule by itself at unit level, you would run the piece of code that checks names in isolation.

## 4. Quick memory trick

**STLC** helps you remember the work: understand → plan → write → set up → run → summarize.

**Testing levels** help you remember the focus: one piece → pieces together → whole app → user needs.
