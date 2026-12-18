# Day 04 — Writing Test Scenarios and Test Cases

## 1. Start with what you want to check

Suppose a shopping app asks for your name and postal code before it shows your order summary. You want to check that a shopper can enter those details and continue. That broad idea is a **test scenario**.

A **test case** gives someone enough detail to run one check and tell whether it passed. One checkout scenario can give you several cases. A shopper who fills in every required field should reach the overview. A shopper who leaves the first name blank should see an error.

## 2. Write one case someone else can repeat

| Field | Example |
| --- | --- |
| **Case ID** | `TC_CHK_01` |
| **Title** | Completed checkout form opens the order overview |
| **Preconditions** | Signed in as `standard_user`, with exactly one item in the cart and the cart page open. A precondition is what needs to be true before you start. |
| **Test data** | First name `Jamie`, last name `Test`, postal code `12345`. Test data is the information you enter or use. |
| **Steps** | 1. Click **Checkout**. 2. Enter the test data. 3. Click **Continue**. |
| **Expected result** | The order overview opens and lists the product you added with quantity `1`. |
| **Actual result** | After running the case, record the screen, item name, and quantity you actually saw. |
| **Status** | Mark **Pass** if the actual result matches the expected result, or **Fail** if it differs. If you cannot run the test, record what stopped you. |

Write the expected result before testing. Name the screen, message, or change you should see so someone else can make the same comparison. Use a different ID and a specific title for each case.

## 3. Hands-on practice with Swag Labs

1. Open the free [Swag Labs demo site](https://www.saucedemo.com/) and sign in with `standard_user` and `secret_sauce`.
2. Add one item to an empty cart and open the cart. Write the scenario **Check whether shoppers can continue after entering checkout details**.
3. Copy the example case above. Write another case, `TC_CHK_02`, called **Blank first name keeps checkout form open**. Leave **First Name** blank and use `Test` and `12345` for the other fields. Expect the form to stay open and show a first-name error.
4. Run both cases. After the first case, return to the cart and open a fresh checkout form. Keep the same product, quantity, and other field values for the second case.
5. Record what happened in each case. Copy the exact error if you see one, then compare each actual result with its expected result to assign a status.

Keep these cases for [Day 5 bug reporting](Day-05-Defect-Life-Cycle-and-Bug-Reporting.md).
