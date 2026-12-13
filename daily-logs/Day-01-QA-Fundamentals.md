# Day 01 — Software Testing Fundamentals

## 1. What is Software Testing & What is a Bug?

**Testing** means checking whether an app works the way it should before real users use it.\
You try an action, then compare what happens with what you expected to happen.

A **bug**, also called a **defect**, is when what actually happens differs from what should happen.\
If you add one item to an empty shopping cart and the cart says you added two, that's a bug.

## 2. What is SDLC (Software Development Life Cycle)?

SDLC is the step-by-step journey of building software, from the first idea to an app people can use and the updates that follow.

**Requirements → Design → Development → Testing → Deployment → Maintenance**

1. **Requirements.** Decide what the app should do. For a food delivery app, the team agrees that customers should be able to add a meal to their cart and place an order.
2. **Design.** Plan how the app will look and work. The team sketches the menu, cart, and checkout screens.
3. **Development.** Build the app. Developers write the code that adds a meal to the cart when someone taps **Add**.
4. **Testing.** Try the app and compare what happens with what should happen. A tester adds one meal to an empty cart and checks that the cart shows one meal.
5. **Deployment.** Make the app available to real users. The team releases it so customers can place food orders.
6. **Maintenance.** Fix problems and improve the app after release. If customers report that a discount disappears at checkout, the team fixes it and checks that checkout still works.

**Where a QA tester fits in.** QA stands for quality assurance, which means helping the team prevent and find problems. A tester can ask early what should happen when a meal is sold out, try that situation once the app is built, and recheck the behavior after a fix.

## 3. Hands-On Practice Exercise (Real Practice Website)

Use the free [Swag Labs demo shopping site](https://www.saucedemo.com/). For checkout, use made-up details such as `Jamie`, `Test`, and `12345`.

1. **Try a successful login.** Enter `standard_user` as the username and `secret_sauce` as the password. Click **Login** and check that the **Products** page opens and shows items for sale. Open the menu in the top left and click **Logout**.
2. **Try a login that should be blocked.** Enter `locked_out_user` with `secret_sauce` and click **Login**. Check that you stay on the login page and see a message saying the account is locked out. Write down the message you see.
3. **Check the cart and finish checkout.** Log back in as `standard_user` with `secret_sauce`. Start with an empty cart and click **Add to cart** on two different products. Check that the small number on the cart icon, called the **cart badge**, shows `2`. Open the cart and click **Remove** on one item. Check that only the other item remains and the badge now shows `1`. Click **Checkout**, enter the sample details, click **Continue**, check that the order summary shows the remaining item, and click **Finish**. Check that you see an order confirmation.

Write three observations from Step 3. **Input** means what you did, **Expected Result** means what should happen, and **Actual Result** means what you saw.

| Input | Expected Result | Actual Result |
| --- | --- | --- |
| Added two different products to an empty cart | The cart badge shows `2`. | Fill in what you saw. |
| Removed one product from the cart | One item remains and the cart badge shows `1`. | Fill in what you saw. |
| Clicked **Finish** after checking the order summary | An order confirmation appears. | Fill in what you saw. |

## 4. Quick Memory Trick & 3 Beginner Interview Q&As

**Memory trick.** Decide what to build → sketch it → build it → check it → release it → look after it.

1. **What is software testing?** “I try the app and compare what actually happens with what should happen. That helps the team find problems before users run into them.”
2. **What is a bug?** “A bug is when the app does something different from what it should. If I add one item to an empty cart and it shows two, that's a bug.”
3. **What is SDLC?** “It's the journey an app takes from idea to release and beyond. The team decides what to build, designs it, builds it, tests it, releases it, and looks after it.”
