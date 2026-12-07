# Week 1 Lesson — QA Fundamentals

This lesson covers the 8 core concepts from the Week 1 checklist, grounded in ISTQB CTFL v4.0 terminology but focused on practical, real-world examples rather than exam prep. Each section ends with a quick self-check — take the matching quiz afterward to confirm it stuck.

---

## 1. What is a Bug/Defect?

**Definition:** A defect is a flaw in a component or system that can cause it to fail to perform its required function. When a defect causes an observable difference between actual and expected behavior, that's called a **failure**.

The chain is: **Error** (human mistake) → **Defect** (flaw in the code/system) → **Failure** (the visible, observable problem).

### Practical example
A developer mistypes a discount calculation (`price * 1.1` instead of `price * 0.9`) — that's the **error**. The flawed line of code sitting in the codebase is the **defect**. When a customer applies a 10% discount and gets charged *more* instead of less, that's the **failure** — the thing you actually report as a bug.

### Why this matters in practice
When you write a bug report, you're documenting the **failure** — what you observed. You usually don't know the root cause (the defect) yet; that's for the developer to find. Don't guess at "why" in your bug report — just describe what happened.

**Self-check:** Can you tell apart a bug from a missing feature? ("No dark mode" is a feature request, not a bug — nothing is behaving incorrectly, it just doesn't exist yet.)

---

## 2. Severity vs. Priority

- **Severity** = the technical/functional impact of the defect on the system.
- **Priority** = how urgently it should be fixed, from a business/scheduling perspective.

These are **independent** — one does not determine the other.

### Practical example
| Scenario | Severity | Priority | Why |
|---|---|---|---|
| App crashes when opening a settings menu used by 0.1% of users | High | Low | Technically severe, but barely anyone hits it |
| Typo in the company name on the homepage, 1 day before a major product launch | Low | High | Trivial technically, but reputationally urgent right now |
| Checkout button doesn't work at all | High | High | Severe AND urgent — blocks revenue |
| Font is 1px off on a rarely-visited FAQ page | Low | Low | Neither technically nor urgently important |

### Why this matters in practice
In real teams, Priority is often decided in triage meetings, not by QA alone — it involves business context QA may not have. Your job as a tester is usually to assess **Severity** accurately; Priority often gets assigned jointly with product/dev leads.

**Self-check:** Could you justify a "High Severity, Low Priority" bug to a skeptical teammate?

---

## 3. The Bug Lifecycle

Standard flow: **New → Triaged → In Progress → Fixed → Verified → Closed** (with a **Reopened** branch if verification fails).

### Practical example
1. You find a bug where uploading a `.png` profile photo fails silently. You log it: status = **New**.
2. In the next bug triage meeting, the team reviews it, assigns Severity = Medium, Priority = Medium, and assigns it to a backend developer. Status = **Triaged**.
3. The developer starts investigating. Status = **In Progress**.
4. The developer pushes a fix and marks it. Status = **Fixed**.
5. You re-test the exact repro steps on the new build. It works. Status = **Verified**.
6. The ticket is closed in the next release. Status = **Closed**.

**But:** if in step 5 the upload *still* fails (maybe only `.jpg` was actually fixed), you don't close it — you set it to **Reopened** with a comment explaining what still fails, and it goes back to **In Progress**.

### Why this matters in practice
Never assume "Fixed" means "actually fixed." Verification is QA's job, not the developer's — that's the whole point of the Verified step existing.

**Self-check:** Could you explain to someone why "Reopened" exists as a separate status from "New"?

---

## 4. Testing Types

| Type | Purpose | Example |
|---|---|---|
| **Functional** | Does the feature do what it's supposed to? | Does "Add to Cart" actually add the item? |
| **Regression** | Did a recent change break something that used to work? | After fixing the cart bug, does checkout still work? |
| **Smoke** | Is this build stable enough to test further at all? | Can you even log in and load the homepage on the new build? |
| **Sanity** | Does this *one specific* fix/change work? | Just checking the discount-calculation fix, nothing else |
| **Exploratory** | Unscripted — what can you find by just using the product like a curious user? | Randomly clicking through checkout with weird inputs (emoji in the name field, negative quantity, etc.) |

### Practical example
Imagine a new build just landed. Your day might look like:
1. **Smoke test** first (5 min): Can I log in? Does the homepage load? Can I reach checkout? If any of these fail, stop — reject the build, don't waste time testing further.
2. If smoke passes, **sanity test** the specific ticket you were assigned ("verify the discount bug fix").
3. Then run your **regression** suite on checkout, since that area was touched.
4. With time left, do **exploratory testing** around checkout — try weird edge cases nobody thought to write a test case for.

### Why this matters in practice
Smoke testing exists to save time — it's a fast filter so you don't spend hours deep-testing a build that's fundamentally broken.

**Self-check:** If you only have 10 minutes before a build goes out, which test type do you run first, and why?

---

## 5. User Acceptance Testing (UAT)

UAT is performed by the people the software is actually built for — end-users, clients, or business stakeholders — not the internal QA team. It usually happens near the end of the release cycle, after QA has already done its own testing.

### Practical example
Your QA team finishes testing a new "export to PDF" feature and confirms it works per the specification. But during UAT, a stakeholder from the finance department tries it and says: "This technically works, but the PDF layout doesn't match our actual invoice format — this is useless to us." That's a valid UAT finding, even though nothing was "broken" from a pure functional-testing standpoint.

### Why this matters in practice
QA testing confirms the software meets the *written* spec. UAT confirms it meets the *real* need — which sometimes reveals the spec itself was incomplete or wrong. Both matter, and they're not the same check.

**Self-check:** Can you give an example of something that could pass QA testing but still fail UAT?

---

## 6. SDLC & Where QA Fits

**SDLC** = Software Development Life Cycle: the overall process from planning to release (and beyond). QA's goal is to be involved as early as possible — this is called "shift-left" in terminology.

### Practical example
Two approaches to the same feature ("add a wishlist button"):

- **Late QA involvement:** Requirements are written, the feature is fully built, and QA sees it for the first time right before release. QA discovers the requirements never specified what happens when a logged-out user clicks "wishlist" — now there's a scramble to decide and build that behavior under time pressure.
- **Early QA involvement (shift-left):** QA reviews the requirements document before coding starts and asks, "What happens if a logged-out user clicks this?" The team decides the answer *before* writing code, avoiding the late-stage scramble entirely.

### Why this matters in practice
The earlier a gap or ambiguity is caught, the cheaper it is to fix. A missed requirement caught in a planning meeting costs a sentence of discussion. The same gap caught after the feature is built and tested costs a redesign, a re-test, and a delayed release.

**Self-check:** Why is "shift-left" treated as a good practice rather than just "doing more work upfront for no reason"?

---

## 7. Agile/Scrum Basics

- **Sprint:** A fixed time period (often 1–4 weeks) where the team commits to completing a defined set of work.
- **User story:** A feature described from the user's point of view — "As a [user], I want [goal], so that [reason]."
- **Acceptance criteria:** The specific, testable conditions that define when a user story is "done."

### Practical example
**User story:** "As a returning customer, I want to see my past orders, so that I can reorder items easily."

**Acceptance criteria** might be:
- Logged-in users see an "Order History" link in their account menu.
- Clicking it shows the last 12 months of orders, newest first.
- Each order shows date, items, and total price.
- A "Reorder" button adds all items from that order back to the cart.

From here, you (QA) can directly write test cases: What if there are zero past orders? What if an item from a past order is now discontinued — does "Reorder" still work partially? Acceptance criteria give you a concrete, testable target instead of vague intent.

### Why this matters in practice
Vague user stories ("make the account page better") are untestable. Clear acceptance criteria turn a story into something QA can actually verify pass/fail against.

**Self-check:** Could you write 3 test cases directly from the acceptance criteria example above?

---

## 8. Manual vs. Automation QA

- **Manual testing** shines where human judgment matters: exploratory testing, usability, and features that are still changing frequently.
- **Automated testing** shines where tests are stable and repetitive: regression suites that run the same way, over and over, release after release.

### Practical example
A team is building a checkout flow that changes weekly during early development (new payment methods being added, UI still shifting). Automating tests for it now would mean rewriting the automation scripts every week — a losing trade. Manual testing makes more sense here.

Six months later, checkout is stable and unchanged, but it still needs to be re-verified before every single release to make sure nothing broke. Now automation pays off — write it once, run it hundreds of times for nearly free.

### Why this matters in practice
The decision isn't "manual vs. automation" as a philosophy — it's "what does *this specific test* need right now?" Most real QA teams use both, choosing per situation rather than picking one approach company-wide.

**Self-check:** Would you automate a test for a feature still in active, weekly UI redesign? Why or why not?

---

## Wrap-up

You now have practical grounding in the 8 Week 1 concepts, not just definitions. Take the quizzes in `week-1/quizzes/` to check retention — start with the individual concept quizzes, then try the final quiz that mixes all 8 together.
