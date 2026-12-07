# Week 1 — Quiz

No looking at the guide while answering! Check yourself against the answer key at the bottom.

1. What is the difference between a bug's Severity and its Priority?

2. Put these bug lifecycle stages in the correct order:
   Verified, New, Fixed, Closed, Triaged, In Progress

3. What's the difference between Smoke testing and Sanity testing?

4. What's the difference between Regression testing and Exploratory testing?

5. What does UAT stand for, and who usually performs it?

6. Name the 3 main sections of a bug report's "repro" information (hint: not title/severity).

7. What's the difference between a Test Case and a Test Plan?

8. In Agile/Scrum, what is a "user story" and what are "acceptance criteria" used for?

9. Give one example of when you'd choose Manual testing over Automation, and one example of the reverse.

10. True or False: A bug with "Critical" severity is always "High" priority. Explain your answer.

---

## Answer Key

1. Severity = technical impact of the bug on the system (how bad it is). Priority = how urgent it is to fix (business/scheduling impact). A bug can be high severity but low priority (e.g., a rare crash in an unused feature) or low severity but high priority (e.g., a typo on the homepage before a big launch).

2. New → Triaged → In Progress → Fixed → Verified → Closed

3. Smoke testing checks that the most critical functions work after a new build (a quick "is it even worth testing further" check). Sanity testing is a narrow, focused check that a specific bug fix or small change works, without testing the whole app.

4. Regression testing re-checks existing functionality to make sure nothing broke after a change. Exploratory testing is unscripted — the tester explores the app, using experience and intuition to find unexpected issues.

5. User Acceptance Testing — usually performed by the client, end-users, or product/business stakeholders (not the QA team) to confirm the software meets real-world needs before release.

6. Steps to Reproduce, Expected Result, Actual Result.

7. A Test Case is a single, specific scenario with steps and expected outcome. A Test Plan is the broader document describing scope, approach, resources, schedule, and what will/won't be tested for a release or feature.

8. A user story describes a feature from the user's perspective (e.g., "As a user, I want to reset my password so I can regain access to my account"). Acceptance criteria define the specific conditions that must be met for that story to be considered complete/done.

9. Manual testing is better for exploratory testing, usability checks, or one-off/early-stage features. Automation is better for repetitive regression tests that run frequently (answers will vary — any reasonable example is correct).

10. False. Severity and Priority are independent. A critical bug could be low priority if it affects a feature being deprecated next release, for example.
