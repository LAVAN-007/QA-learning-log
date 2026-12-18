# Day 06 — Agile and Scrum for QA, Smoke, Sanity, and Regression Testing

## 1. How a team works on a small change

Imagine a shopping team learns that the checkout form lets shoppers continue with **First Name** blank. The team agrees on what should happen, fixes that part, checks it, and uses what it learns to decide what to do next. Working in small pieces, getting feedback early, and adapting as you learn are ideas behind **Agile**. [Agile Manifesto principles](https://agilemanifesto.org/principles.html)

**Scrum** is one way a team organizes that work. A **Sprint** is a short, fixed period of work. The **Product Owner** helps the team focus on valuable work and orders the list of upcoming work, called the **Product Backlog**. The **Scrum Master** helps the team use Scrum effectively. The people doing the work, including teammates with testing skills, build and check the changes together. [Official Scrum Guide](https://scrumguides.org/scrum-guide.html)

| When | What the team does | How QA can help |
| --- | --- | --- |
| **Sprint Planning** | Agree on the Sprint goal and how to work toward it. | Clarify the expected behavior for a blank name and a filled name. |
| **During the Sprint** | Build and check changes. At the **Daily Scrum**, the people doing the work check progress toward the Sprint Goal and adjust their plan. | Prepare test cases, tell the team if the test site is unavailable, check the fix, and record the results. |
| **Sprint Review** | Look at what the Sprint delivered and get feedback. | Show how checkout handles the blank field and share what was verified. |
| **Sprint Retrospective** | Decide how to improve the way the team works. | Suggest agreeing on required fields before form work starts. |

## 2. Three ways to check the app after a change

| Test | Purpose | Example after a checkout fix |
| --- | --- | --- |
| **Smoke testing** | Quickly check the main features to see whether the new version is ready for more detailed testing. | Sign in, add a product, open the cart, and check that checkout opens. |
| **Sanity testing** | Quickly check the changed area and closely related behavior. | Check that a blank first name shows an error and a filled name lets you reach the overview. |
| **Regression testing** | Check whether a change broke behavior that worked before. Pick existing checks based on what the change could affect. | Cancel from the order overview and check that the cart still contains the correct item and quantity. |

Repeating the exact case that failed to verify the fix is **confirmation testing**, also called **retesting**. That case can be part of a sanity check. Teams may use “smoke” and “sanity” differently, so ask which features and cases they expect each check to cover. [Smoke and sanity testing](https://www.browserstack.com/guide/sanity-testing-vs-smoke-testing) · [ISTQB Foundation Level syllabus](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=27)

## 3. Hands-on practice with Swag Labs

Pretend you just received a version with the first-name fix. The change is a practice scenario. Record what you actually see on the demo.

1. Open the free [Swag Labs demo](https://www.saucedemo.com/) and sign in with `standard_user` and `secret_sauce`. Start with an empty cart.
2. **Smoke check.** Add one item, open the cart, and click **Checkout**. Expect successful sign-in, the selected product in the cart, and the checkout form to open. Record any step that stops you from continuing.
3. **Sanity check.** Leave **First Name** blank. Enter `Test` for **Last Name** and `12345` for **Zip/Postal Code**. Click **Continue**. Expect the form to stay open and show a first-name error. Copy the exact message you see. Enter `Jamie`, make sure the other fields are filled, and click **Continue** again. Expect the order overview to open.
4. **Regression check.** Click **Cancel** on the order overview. Open the cart and check that the product you added is still there with quantity `1`. Remove it and confirm the cart is empty.
5. Record the actual result for each check, then choose a status. Mark **Pass** if the result matched, **Fail** if it differed, or **Blocked** if an earlier problem prevented the check.

| Check | Expected result | Actual result | Status |
| --- | --- | --- | --- |
| Smoke | Sign-in works, the cart lists the product, and checkout opens. | Record what you saw. | Fill in after testing. |
| Sanity | A blank name shows an error. A filled name lets you continue to the overview. | Record both outcomes. | Fill in after testing. |
| Regression | The item is still in the cart after cancelling. Removing the item empties the cart. | Record both outcomes. | Fill in after testing. |
