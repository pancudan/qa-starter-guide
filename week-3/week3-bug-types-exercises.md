# Week 3 Exercises — Find & Report One Bug of Each Type

Use [SauceDemo](https://www.saucedemo.com/) and [the-internet.herokuapp.com](https://the-internet.herokuapp.com/) for these — both are built for practicing exactly this kind of testing. Some bug types won't have real bugs to find on these sandbox sites (they're intentionally simple), so a few exercises ask you to simulate or role-play the scenario instead — that's noted explicitly.

For every exercise: write a full bug report (title, steps, expected/actual, environment, severity, type) — even if you have to imagine a plausible actual result for the simulated ones. This is as much about practicing the *write-up* as the *finding*.

---

## Exercise 1 — Functional Bug

**Task:** On SauceDemo, log in, add 3 different items to your cart, then remove one from the cart page. Check that the cart count updates correctly everywhere it's shown (top-right icon, cart page itself).

**What to look for:** Any place where the count doesn't match reality — e.g., icon says 3 but the cart page shows 2, or vice versa.

**If you don't find a real bug:** Write up what you tested and confirm it passed — a clean pass is also worth documenting as a completed test case.

---

## Exercise 2 — UI/Visual Bug

**Task:** On SauceDemo, resize your browser window to a narrow mobile width (or use your browser's device toolbar / responsive mode). Browse the product list and open the cart.

**What to look for:** Overlapping text, buttons running off-screen, images not resizing, awkward spacing.

**If you don't find a real bug:** Take a screenshot of a spot that's *not broken but ugly* (e.g., unnecessary cramped spacing) and write it up as a minor UI improvement suggestion with a screenshot — this is good practice for usability-adjacent reporting too.

---

## Exercise 3 — Performance Bug (Simulated)

**Task:** This is a role-play exercise since SauceDemo/the-internet are tiny sandboxes. Imagine: "The product listing page, which normally loads in under 1 second, now takes 6 seconds to load after the team added 5,000 new products to the catalog."

**Your task:** Write a full bug report for this scenario as if you had actually measured it. Include:
- How you'd realistically "measure" this (e.g., browser dev tools Network tab, a stopwatch, a monitoring tool)
- What conditions you'd note (data volume, browser, network type — wifi vs. throttled 3G)
- What severity/priority you'd assign and why

---

## Exercise 4 — Security Bug (Simulated)

**Task:** Another role-play, since sandbox sites won't have real exploitable security holes (and you should never test for security issues on sites without permission). Imagine: "SauceDemo generates invoice URLs like `/invoice/1001`. You noticed that changing the number in the URL to `/invoice/1002` shows a different (not yours) order's invoice."

**Your task:** Write the bug report for this scenario. Include:
- What type of vulnerability this is (hint: this is a textbook "Insecure Direct Object Reference" / broken access control issue)
- Why this deserves high severity regardless of how "small" it seems
- What you would (and would NOT) include in the report to describe it responsibly — describe enough to prove the issue, not a full exploitation guide

---

## Exercise 5 — Usability Bug

**Task:** On the-internet.herokuapp.com, try the "Dynamic Loading" or "Dropdown" pages. Imagine you're a first-time user with no technical background using this.

**What to look for:** Anything unclear — unlabeled buttons, no loading indicator during a wait, no feedback after an action. The site is intentionally bare-bones, so there are usually real things to note here.

**Write it up as:** A bug/suggestion with a brief explanation of *why* it's confusing from a user's perspective — usability issues need reasoning, not just "this is bad."

---

## Exercise 6 — Compatibility Bug

**Task:** If you have access to more than one browser (Chrome, Firefox, Edge, Safari), open the same page on SauceDemo in two different browsers and compare.

**What to look for:** Any difference in layout, behavior, or functionality between browsers.

**If you only have one browser:** Use your browser's "zoom" at 67% and 150% instead, and compare — a loose substitute for a compatibility check, but it still trains the "compare environments" habit.

**Write it up as:** A compatibility bug, explicitly naming both environments compared and what differed.

---

## Exercise 7 — Data/Database Bug (Simulated)

**Task:** Another role-play exercise, since you don't have database access to these sandbox sites. Imagine: "A user changes their email address in account settings. The settings page shows the new email immediately. But the welcome email sent for a new order still goes to the old email address."

**Your task:** Write the bug report for this scenario. Include:
- Why this is a Data bug and not purely a UI bug (the UI is telling the truth — something downstream isn't)
- What you would check to investigate this (hint: this connects to Week 2's SQL skills — you'd query the actual stored email value, not just trust the UI)
- What severity you'd assign and why

---

## Wrap-up Checklist

- [ ] I wrote a full bug report (or passing test case) for Exercise 1 (Functional)
- [ ] I wrote a full bug report (or UI note) for Exercise 2 (UI/Visual)
- [ ] I wrote a full simulated bug report for Exercise 3 (Performance)
- [ ] I wrote a full simulated bug report for Exercise 4 (Security)
- [ ] I wrote a usability note with reasoning for Exercise 5 (Usability)
- [ ] I wrote a compatibility bug report for Exercise 6 (Compatibility)
- [ ] I wrote a full simulated bug report for Exercise 7 (Data/DB)

Once all 7 are done, you'll have a small writing sample covering every major bug type — genuinely useful portfolio material, since most entry-level candidates only show functional bugs.
