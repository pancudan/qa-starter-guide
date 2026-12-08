# Week 2 Lesson — Tools: Jira, Postman, SQL, Git

This lesson covers the 24 sub-concepts from the Week 2 checklist, grouped by tool. Each section has a short explanation and a practical, real-world example. Take the matching quiz after each section to check retention.

---

## Jira

### 1. Issue Types
Jira organizes work into types: **Bug** (something broken), **Task** (general work item), **Story** (a feature from the user's perspective), and **Epic** (a large body of work containing multiple stories/tasks).

**Practical example:** You're testing a new "wishlist" feature. The feature itself is an **Epic** ("Wishlist Feature"). Inside it, "Add wishlist button to product page" is a **Story**. While testing, you find the button doesn't work on mobile — that's a **Bug**, logged separately and linked to the story.

### 2. Workflow & Statuses
A workflow is the sequence of statuses an issue moves through — typically **To Do → In Progress → In Review → Done**.

**Practical example:** You open a bug ticket (To Do). A developer picks it up (In Progress). They push a fix and request a check (In Review). You verify it works and close it (Done). If your team also tracks Verified as a distinct step, it'd slot in right before Done.

### 3. Priority vs. Severity Fields
Priority (built into Jira) reflects urgency. Severity is often a custom field reflecting technical impact — the same underlying concept from Week 1, now applied inside the tool.

**Practical example:** You file a bug with Severity = High (crashes the app) but leave Priority blank for the triage meeting to decide — because whether it's urgent depends on how many users are affected and what else is in the release.

### 4. Filters & JQL
JQL (Jira Query Language) lets you search issues with precise conditions, like `project = "APP" AND status = "To Do" AND assignee = currentUser()`.

**Practical example:** Instead of scrolling through 200 tickets to find your open bugs, you save a filter: `type = Bug AND assignee = currentUser() AND status != Done`. Now it's a one-click view every morning.

### 5. Boards & Sprints
Scrum boards work in fixed sprints (e.g., 2 weeks); Kanban boards are continuous with no fixed iteration. The **backlog** holds unscheduled, prioritized work.

**Practical example:** Your team runs 2-week sprints. A bug you file today might not get fixed until the *next* sprint if the current one is already full — knowing this helps you set expectations about when to re-test.

### 6. Linking Issues
Issues can be linked as "blocks," "is blocked by," "duplicates," or "relates to," giving context across tickets.

**Practical example:** You find the same login bug reported twice by two different testers. Instead of creating a third ticket, you mark the newer one as "duplicate of" the original and add any new details as a comment.

---

## Postman

### 7. Requests & HTTP Methods
GET retrieves data, POST creates, PUT updates/replaces, DELETE removes.

**Practical example:** Testing a "create account" API, you send a POST request with a new user's details in the body. You then send a GET request to `/users/123` to confirm the account was actually created with the right data.

### 8. Responses & Status Codes
200 = success, 400 = bad request (client error), 401 = unauthorized, 404 = not found, 500 = server error.

**Practical example:** You send a request with a missing required field and expect a 400. If the server instead returns 200 with silently wrong data, that's a bug — the API should have rejected the bad input clearly.

### 9. Headers & Parameters
Headers carry metadata (like `Content-Type` or auth tokens). Query params follow `?key=value`; path params are embedded in the URL itself (`/users/123`).

**Practical example:** An endpoint `GET /products?category=shoes&inStock=true` uses two query parameters to filter results — you'd test with different combinations, including invalid values like `inStock=maybe`, to see how the API handles bad input.

### 10. Collections
A Collection groups related requests together, often representing a full API or workflow.

**Practical example:** You build a Collection called "Checkout Flow" with requests in order: Create Cart → Add Item → Apply Discount → Checkout. Running them in sequence via Collection Runner mimics a full user journey.

### 11. Environments & Variables
Environments store variable sets (like `base_url` or `auth_token`) so you can switch contexts (dev/staging/prod) without rewriting every request.

**Practical example:** Your "Staging" environment has `base_url = https://staging.api.example.com` and "Production" has the live URL. Switching the dropdown instantly points every saved request at the right server — no manual editing needed.

### 12. Assertions & Test Scripts
Postman lets you write JavaScript-based test scripts to automatically verify things like status codes or response data.

**Practical example:** After sending a login request, you add:
```javascript
pm.test("Status code is 200", () => pm.response.to.have.status(200));
pm.test("Response has a token", () => pm.expect(pm.response.json()).to.have.property("token"));
```
Now every time you run this request, it self-checks instead of requiring manual inspection.

---

## SQL

### 13. SELECT & WHERE
`SELECT` retrieves data; `WHERE` filters which rows come back.

**Practical example:** After submitting a test order through the UI, you run `SELECT * FROM orders WHERE customer_email = 'test@example.com' ORDER BY created_at DESC LIMIT 1;` to confirm the order was saved correctly in the database, not just displayed correctly on screen.

### 14. JOINs
JOIN combines data from related tables. INNER JOIN returns only matching rows; LEFT JOIN includes all rows from the left table even without a match.

**Practical example:** To verify "orders with customer names" (data split across two tables), you run:
```sql
SELECT orders.id, customers.name, orders.total
FROM orders
JOIN customers ON orders.customer_id = customers.id;
```

### 15. Aggregate Functions
`COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()` calculate values across multiple rows.

**Practical example:** After running an automated test that creates 5 orders, you check `SELECT COUNT(*) FROM orders WHERE test_run_id = 'run-042';` to confirm exactly 5 were created — not 4 (a dropped request) or 6 (a duplicate bug).

### 16. GROUP BY & ORDER BY
GROUP BY buckets rows by a shared value (often with aggregates); ORDER BY sorts results.

**Practical example:** A dashboard claims to show "bug count by severity." You independently verify it with `SELECT severity, COUNT(*) FROM bugs GROUP BY severity ORDER BY COUNT(*) DESC;` and compare your numbers to what the dashboard displays.

### 17. INSERT, UPDATE, DELETE
INSERT adds rows, UPDATE modifies them, DELETE removes them — all **without** a WHERE clause, these apply to the *entire table*.

**Practical example:** You need to reset a test user's status back to "pending" between test runs: `UPDATE users SET status = 'pending' WHERE id = 42;` — note the WHERE clause; forgetting it would reset every user in the table.

### 18. Primary & Foreign Keys
A Primary Key uniquely identifies each row. A Foreign Key references another table's Primary Key, creating a relationship.

**Practical example:** In an `orders` table, `customer_id` is a Foreign Key pointing to `id` (the Primary Key) in the `customers` table. This relationship is exactly what makes the JOIN in section 14 possible.

---

## Git

### 19. init, clone, status
`git init` starts a new repo. `git clone <url>` copies an existing one. `git status` shows what's changed.

**Practical example:** You're asked to test automation scripts from a shared repo. You run `git clone https://github.com/team/qa-scripts.git`, then later `git status` to see if you've made any local edits that haven't been saved yet.

### 20. add & commit
`git add` stages changes; `git commit -m "message"` saves them as a snapshot in history.

**Practical example:** You fix a typo in a test script. `git add fix_login_test.py` stages it, then `git commit -m "Fix incorrect assertion in login test"` saves that change with a clear description for anyone looking at history later.

### 21. Branches
A branch is an independent line of development, letting you work without affecting the main codebase.

**Practical example:** You're updating a set of regression test scripts. Instead of editing them directly on `main`, you create `git checkout -b update-regression-tests`, make your changes there, and only merge once they're verified working.

### 22. push & pull
`git push` uploads your committed changes; `git pull` downloads and merges others' changes into your local copy.

**Practical example:** Before starting work each morning, you run `git pull` to make sure you have the latest test scripts your teammates added yesterday. After finishing your edits, `git push` shares them back so the team has your updates too.

### 23. Merge Conflicts
A conflict happens when two branches change the same lines differently. Git pauses and asks you to resolve it manually before committing.

**Practical example:** You and a teammate both edited the same test case file on different branches. When merging, Git flags the conflicting lines with `<<<<<<<` markers. You review both versions, decide which (or combined) version is correct, remove the markers, then `git add` and `git commit` to finish the merge.

### 24. Log & History
`git log` shows the commit history — who changed what, when, and why (via commit messages).

**Practical example:** A test that passed last week now fails. You run `git log --since="1 week ago" -- test_scripts/checkout_test.py` to see exactly what changed in that file recently, helping you figure out if the test itself was altered or if it's catching a real regression.

---

## Wrap-up

You now have practical grounding in all 24 Week 2 tool concepts. Work through the quizzes in `week-2/quizzes/` — tackle them by tool section, then finish with the 24-question final quiz to confirm everything connects.
