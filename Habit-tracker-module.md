# Level 2: Module B — Habit Tracker

## 1. Core Logic & Architecture

### 1.1. Habit Definition

A habit is a specialized `task` entity that utilizes recurrence rules to appear in the "Today" view at specific intervals.

* **Storage:** Habits are stored in the `tasks` table where `recurrence_rule` is NOT NULL.
* **Recurrence:** Uses the **RFC 5545 (RRULE)** standard (e.g., `FREQ=DAILY;BYDAY=MO,TU,WE,TH,FR`).
* **Execution Tracking:** Unlike one-off tasks, habit completions are recorded in a separate `completion_logs` table to preserve a clean history.

### 1.2. Table: `completion_logs`

* `id`: UUID (Primary Key).
* `task_id`: UUID (Foreign Key to `tasks`).
* `completed_at`: DATE (The date of the check-in).
* `metadata`: JSONB (For specific daily notes or variances).
* *Constraint:* Unique index on `(task_id, completed_at)` to prevent duplicate check-ins for the same day.

---

## 2. Streak Management: "Never Miss Twice"

### 2.1. The Algorithm

To minimize the psychological friction of failure, the system follows a lenient streak logic:

1. **Active Streak:** Increments by 1 for every successful check-in on a scheduled day.
2. **The Grace Period:** If a user misses **one** scheduled day, the streak is "frozen" (preserved but not incremented).
3. **The Reset:** If a user misses **two consecutive** scheduled days, the streak resets to zero.
4. **Recovery:** Checking in after a single miss continues the existing streak.

### 2.2. Streak Calculation (On-the-fly)

Streaks are calculated on the frontend or via Edge Functions by querying `completion_logs` and comparing them against the `recurrence_rule`. No hardcoded "streak count" is stored in the main `tasks` table to avoid sync issues.

---

## 3. Habit Evolution (Versioning)

### 3.1. Parent ID Linkage

To allow habits to evolve (e.g., increasing "Read 15m" to "Read 30m") without corrupting past performance data:

* **The Process:** When a habit's core parameters (title, frequency, or target) are changed:
1. The current habit record is marked with an end date (via `recurrence_rule` or `metadata`).
2. A new habit record is created with the updated parameters.
3. The `parent_id` of the new record is set to the `id` of the original record.


* **Aggregation:** Statistical views (Heatmaps) aggregate logs from all tasks sharing the same `parent_id` to show a continuous journey.

---

## 4. UI/UX & Visualization

### 4.1. The Heatmap (GitHub-style)

* **View:** A 365-day grid of cells representing habit consistency.
* **Intensity:** Color saturation varies based on completion (e.g., grey for miss, light green for partial/frozen, deep green for success).
* **Implementation:** Rendered via a custom SVG component or `shadcn/ui` optimized grid for performance.

### 4.2. Daily Interaction

* **Check-in:** A single click on the habit card in the "Today" view triggers an optimistic update.
* **Progress Bar:** Uses `shadcn/ui Progress` to show the "Never Miss Twice" status (e.g., "Risk of reset" warning if a day was already missed).

---

## 5. Technical Implementation

### 5.1. Frontend Sync (TanStack Query)

* **Check-in Mutation:**
* `onMutate`: Immediately add a record to the local `completion_logs` cache.
* `onSettled`: Sync via `POST /completion_logs`.


* **XP Trigger:** Every successful check-in results in an immediate `+10 XP` update to the `profiles` table.

### 5.2. RRULE Parsing

* **Library:** `rrule.js`.
* **Process:** The frontend parses the `recurrence_rule` to determine which habits should be injected into the "Today" list for the current date.
* **Optimization:** Heavy RRULE calculations are offloaded to a Web Worker if the user views long-term history to prevent UI freezes.