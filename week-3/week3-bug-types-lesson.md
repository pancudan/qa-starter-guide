# Week 3 Lesson — Bug Types with Practical Examples

QA roles often classify bugs by *type*, not just severity/priority. Knowing the types helps you recognize patterns faster, write clearer reports, and talk shop convincingly in interviews. This lesson covers 7 common types — the first 4 in depth, the last 3 as lighter awareness.

---

## Core Types

### 1. Functional Bugs
**What it is:** The feature doesn't do what it's supposed to do, according to its requirements.

**Example:** You click "Add to Cart" and the item count stays at 0 — nothing was added, despite the button appearing to respond.

**How to spot it:** Compare what happened against what the requirement/acceptance criteria says should happen. If there's a mismatch in *behavior*, it's functional.

**Bug report angle:** Steps to reproduce should isolate the exact action that fails. Expected result = what the spec says; Actual result = what you observed.

---

### 2. UI/Visual Bugs
**What it is:** The feature *works*, but something looks wrong — layout, alignment, overlapping elements, wrong colors/fonts, broken responsiveness.

**Example:** The "Submit" button text is cut off on mobile view, or a modal overlaps the page footer on a 13" screen but not on a 15" one.

**How to spot it:** The functionality is usually fine — look with your eyes, not just your clicks. Check multiple screen sizes and zoom levels.

**Bug report angle:** Screenshots are essential here — far more useful than a text description alone. Note the exact screen size/resolution/browser where it appears.

---

### 3. Performance Bugs
**What it is:** The feature works correctly, but too slowly, or it uses excessive resources (memory, CPU, network).

**Example:** A product search that should return results in under 1 second takes 8 seconds once the catalog has 10,000+ items.

**How to spot it:** Time actions, especially with larger datasets or repeated use. Watch for things that get slower after prolonged use (memory leaks) or scale badly with more data.

**Bug report angle:** Include the actual measured time/behavior, the conditions (data volume, device, network speed), and ideally a comparison to expected/acceptable performance.

---

### 4. Security Bugs
**What it is:** A vulnerability that could let unauthorized access, data exposure, or data manipulation happen.

**Example:** Changing the ID in a URL (`/invoice/1002` → `/invoice/1003`) lets you view someone else's invoice without permission — an "Insecure Direct Object Reference" issue.

**How to spot it:** Try things you "shouldn't" be able to do: access other users' data by guessing IDs, submit forms with malicious-looking input, check if sensitive data appears in the page source or network requests.

**Bug report angle:** Be precise but responsible — describe exactly what you did and what you could access, without describing how to exploit it further than necessary to prove the issue. Mark severity as high by default; security bugs are rarely "low."

---

## Lighter-Coverage Types

### 5. Usability Bugs
**What it is:** Nothing is technically broken, but it's confusing, awkward, or unintuitive for users.

**Example:** A "Delete Account" button is the same color and size as "Save Changes," right next to it — easy to click by mistake.

**Quick note:** These are more subjective than functional bugs — frame them as a recommendation with reasoning, not just "this is wrong."

### 6. Compatibility Bugs
**What it is:** The feature works in one environment (browser, OS, device) but breaks in another.

**Example:** A dropdown menu works perfectly in Chrome but doesn't open at all in Safari.

**Quick note:** Always note exact browser/OS/device version — "doesn't work on Safari" is far less useful than "doesn't work on Safari 17 on macOS Sonoma."

### 7. Data/Database Bugs
**What it is:** Data is saved, calculated, retrieved, or displayed incorrectly.

**Example:** A user updates their shipping address, but the order confirmation email still shows the old address — the UI updated, but something downstream didn't.

**Quick note:** These often require checking beyond the UI — the actual stored/calculated value, not just what's displayed (this connects directly to the SQL skills from Week 2).

---

## Why Classification Matters in Practice

1. **Faster triage** — teams often route bugs differently by type (a security bug might go straight to a security-focused developer; a UI bug to a frontend dev).
2. **Pattern recognition** — if you keep finding Performance bugs in one module, that's worth flagging as a systemic issue, not just individual tickets.
3. **Interview credibility** — being able to say "I focus on functional and data bugs, but I also catch UI/compatibility issues" shows structured thinking, not just "I click around and find stuff."

---

## Wrap-up

Move to `week-3/bug-types-exercises.md` to practice finding, classifying, and reporting at least one bug of each type on a real practice site.
