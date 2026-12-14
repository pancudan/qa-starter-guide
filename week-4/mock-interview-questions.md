# Mock Interview Questions — Entry-Level QA

These are organized into 4 sections, matching what entry-level QA interviews most commonly test: fundamentals, tools, scenario/practical, and behavioral. Practice answering out loud, not just in your head — there's a real difference.

For each question, a brief note on what a strong answer includes is given below it (not a scripted answer — use your own words).

---

## Section 1: QA Fundamentals

**1. What's the difference between a bug and a defect?**
*A strong answer notes these are generally used interchangeably in practice — don't overcomplicate it, but show you know the formal distinction (error → defect → failure) if pushed further.*

**2. Explain the difference between Severity and Priority, with an example.**
*Use your own example, not a memorized one — e.g., something from your own portfolio bug reports. Shows real understanding, not just recall.*

**3. Walk me through the bug lifecycle.**
*New → Triaged → In Progress → Fixed → Verified → Closed (+ Reopened). Mention *why* Verified matters — that QA, not the developer, confirms the fix.*

**4. What's the difference between regression testing and retesting?**
*Retesting confirms the specific bug fix works (similar to "sanity testing" on that one case). Regression testing checks that the fix didn't break anything else nearby.*

**5. What's the difference between smoke testing and sanity testing?**
*Smoke = broad, quick check that a build is stable enough to test further. Sanity = narrow check that one specific fix/feature works.*

**6. What is exploratory testing, and when would you use it?**
*Unscripted testing driven by tester judgment/curiosity. Good for finding unexpected issues, especially early on or when documentation is incomplete.*

**7. What's the difference between manual and automated testing? When would you choose one over the other?**
*Use your own reasoning from Week 1 — manual for exploratory/usability/frequently-changing features; automation for stable, repetitive regression checks.*

---

## Section 2: Tools

**8. Have you used Jira (or a similar tool)? How would you use it to track a bug you just found?**
*Mention issue types, filling in severity, and understanding the workflow/status the bug moves through. If you haven't used it professionally, say so honestly, but speak to the practice you did.*

**9. What's the difference between a GET and a POST request?**
*GET retrieves data without changing anything; POST creates something new. Shows basic API literacy even for a manual QA role.*

**10. What does a 404 status code mean? What about a 500?**
*404 = resource not found (client-side issue finding the thing). 500 = server-side error while processing the request.*

**11. Can you write a simple SQL query to find all users with a specific status?**
*`SELECT * FROM users WHERE status = 'active';` — if you blank on exact syntax, explain the logic (filter rows where a column matches a value) — that still shows understanding.*

**12. Why would a QA tester need to know Git, even if they're not writing code?**
*To pull the latest build/branch for testing, understand what changed recently (useful for bug investigation), and potentially maintain test scripts in a shared repo.*

---

## Section 3: Scenario & Practical Questions

**13. Walk me through how you'd test a login form.**
*Good answers go beyond "enter valid/invalid credentials" — mention edge cases: empty fields, SQL injection-style input, case sensitivity, password field masking, "remember me" behavior, account lockout after failed attempts, etc.*

**14. You find a bug, but a developer says 'that's not a bug, that's how it's supposed to work.' What do you do?**
*Shows maturity to say: check the actual requirements/spec together, don't argue from opinion. If requirements are ambiguous, that itself might be worth flagging.*

**15. How would you prioritize testing if you only had 2 hours before a release?**
*Smoke test first (is the build stable at all?), then focus on the highest-risk/most-used areas, then whatever time remains for broader coverage. Shows risk-based thinking, not just "I'd test everything equally."*

**16. Describe a bug you found (can be from your portfolio) and walk me through how you reported it.**
*This is your chance to literally present portfolio work. Structure your answer: what you were testing, what you found, how you determined severity, what the report included.*

**17. How would you test something as simple as a calculator's 'add' function?**
*A classic "test the obvious thing deeply" question. Good answers cover: positive numbers, negative numbers, zero, decimals, very large numbers, non-numeric input, empty input — showing boundary and edge case thinking.*

**18. If you found a bug that only happens on Safari but not Chrome, how would you report it?**
*This tests understanding of compatibility bugs from Week 3 — emphasize noting exact browser/OS versions, and that this detail matters for the developer to reproduce it.*

---

## Section 4: Behavioral Questions

**19. Why are you interested in QA?**
*Be genuine — this doesn't need a dramatic story, just honest motivation (attention to detail, enjoying problem-solving, liking the idea of improving product quality, etc.)*

**20. Tell me about a time you had to explain something technical to someone non-technical.**
*If you don't have a professional example, any example works — explaining a hobby, helping a family member with tech, tutoring, etc. The skill being tested is clarity of communication, not the specific context.*

**21. How do you handle disagreeing with a developer or teammate about whether something is a bug?**
*Emphasize evidence-based discussion (checking requirements together) rather than "I'd just insist I'm right" or "I'd just let it go."*

**22. QA can involve repetitive work (retesting the same things repeatedly). How do you stay focused and thorough with repetitive tasks?**
*Honest answers about personal strategies (checklists, taking breaks, varying testing approaches) land better than claiming it's never a challenge.*

**23. Tell me about a time you made a mistake. What did you learn?**
*Pick something real and small if you don't have professional QA experience yet — the point is showing accountability and a growth mindset, not a perfect track record.*

---

## Tips for Using This List

- Don't memorize scripted answers word-for-word — interviewers notice when answers sound robotic. Understand the reasoning, then explain it in your own words each time.
- Practice Section 3 (Scenario) questions out loud especially — these are usually where candidates struggle most, since they require thinking on your feet rather than recalling a definition.
- For Section 4 (Behavioral), it's fine to take a brief moment to think of a real example before answering — better than forcing a weak example immediately.
