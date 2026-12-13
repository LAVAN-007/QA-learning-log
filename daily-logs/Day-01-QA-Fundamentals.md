# Day 01 — Software Testing Fundamentals

**Date** December 13, 2026

Software testing means checking whether an app works the way it should. QA stands for quality assurance, which means helping the team prevent and find problems before users run into them.

## 1. SDLC and STLC

### What Is It? (In Simple Words)

**SDLC (Software Development Life Cycle)** is the set of steps a team follows to plan, build, release, and look after an app.

**STLC (Software Testing Life Cycle)** is the set of steps a team follows to plan, run, and report its checks.

### Step-by-Step / Visual Breakdown

- **SDLC** → Decide what the app should do → Design it → Build it → Test it → Release it → Keep it working.
- **STLC** → Understand the rules → Choose what to check → Get ready → Run the checks → Report what happened.
- **Start checking early.** A tester can spot an unclear coupon rule while the team is still planning the feature.

### Real-Life Example

Imagine a Flipkart-style app lets shoppers use a coupon on carts worth ₹500 or more. Deciding the rule, building it, and releasing it are part of the SDLC. Planning and running the check below are part of the STLC.

- **Input.** Enter a valid coupon with ₹500 in the cart.
- **Expected result.** What should happen? The app should accept the coupon.
- **Actual result.** What happened? The app rejected the coupon.

### Quick Memory Trick

**SDLC** is the app's whole journey. **STLC** is the testing work along the way.

### Interview Q&A (Beginner-Friendly)

1. **What is SDLC?** “It's how a team takes an app from an idea to release and then keeps it working.”
2. **What is STLC?** “It's how we decide what to test, run those checks, and share the results.”
3. **Can testing work start before the app is built?** “Yes. I can review the rules early and ask whether a ₹500 cart should qualify for the coupon.”

## 2. Manual Testing

### What Is It? (In Simple Words)

**Manual testing** means a person uses the app and checks what happens.

A **bug** is a problem where the app behaves differently from how it should.

### Step-by-Step / Visual Breakdown

- **Read the rule.** Find out what the app should do before you test.
- **Try a normal case.** Apply a valid coupon to a ₹600 cart.
- **Try a case the app should reject.** Apply an expired coupon to a ₹600 cart.
- **Check the boundary.** A boundary is where the rule changes. With the same valid coupon, try ₹499, ₹500, and ₹501.
- **Write down the mismatch.** Record your steps, what you expected, and what happened so someone else can repeat the check.

### Real-Life Example

The coupon requires a cart worth ₹500 or more. This time, check what happens just below the cutoff.

- **Input.** Enter a valid coupon with ₹499 in the cart.
- **Expected result.** The app rejects the coupon and leaves the total at ₹499.
- **Actual result.** The app accepts the coupon and lowers the total. That's a bug.

### Quick Memory Trick

**Know what should happen → Try it → Compare what happened.**

### Interview Q&A (Beginner-Friendly)

1. **How would you manually test a coupon?** “I'd check a valid code, an expired code, and cart amounts just below, at, and above the cutoff.”
2. **Why test exactly ₹500?** “That's where the rule changes. Testing ₹500 catches a mistake where the app wrongly requires more than ₹500.”
3. **What would you put in a bug report?** “I'd write down how to repeat the problem, what I expected, and what actually happened.”

## 3. Severity and Priority

### What Is It? (In Simple Words)

**Severity** means how much trouble a bug causes when it happens.

**Priority** means how soon the team should fix the bug.

### Step-by-Step / Visual Breakdown

- **Judge the impact.** Can shoppers still finish what they came to do?
- **Judge the urgency.** Are shoppers affected now, or is the feature still private?
- **Rate each one separately.** A big problem in a private feature can wait while the team fixes a small mistake shoppers will see today.

### Real-Life Example

**High severity, low priority for today's release**

- **Input.** Tap **Place Order** in a new checkout screen that only the testing team can open.
- **Expected result.** A test order goes through.
- **Actual result.** The app closes and no order is placed.
- **Why.** Checkout is blocked in that screen, so the bug is severe. Shoppers still use the existing checkout, so the team can schedule the fix before the new screen goes live.

**Low severity, high priority today**

- **Input.** Open the shopping app's home page on the morning of a big sale.
- **Expected result.** The banner says “Weekend Sale.”
- **Actual result.** The banner says “Weeekend Sale.” Shoppers can still open it and buy items.
- **Why.** The typo causes little disruption, but the sale is live and the banner is what shoppers see first.

### Quick Memory Trick

**Severity** asks “How bad is it?” **Priority** asks “How soon should we fix it?”

### Interview Q&A (Beginner-Friendly)

1. **What's the difference between severity and priority?** “Severity is how badly the bug affects someone. Priority is how soon we should fix it.”
2. **Can a serious bug have low priority?** “Yes. If a new checkout screen crashes but shoppers can't access it yet, we can schedule the fix before it goes live.”
3. **Can a small bug have high priority?** “Yes. I'd fix a typo on a live sale banner quickly because shoppers are seeing it right now.”
