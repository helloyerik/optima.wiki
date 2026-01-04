# Level 2: Module C — Calendar & Time Tracking

## 1. Core Grid & Visualization

### 1.1. Execution-Focused Navigation

The calendar is strictly designed for short-term execution.

* **Excluded Views:** Monthly and yearly views are entirely removed to eliminate long-term planning clutter.
* **Active Views:** * **Day (1-Day):** Detailed hourly view (e.g., 07:00 – 23:00).
* **Focus (3-Day):** Compact view for immediate upcoming deadlines.
* **Week (7-Day):** Standard weekly execution view.


* **Implementation:** Rendered via a custom **CSS Grid** with Tailwind CSS. Columns are dynamic based on the selected view (1, 3, or 7).

### 1.2. Item Rendering

* **Planned Tasks:** Tasks with `scheduled_start` and `scheduled_end` appear as blocks on the grid.
* **Visual States:**
* **Active:** Normal opacity.
* **Completed:** 50% opacity with a strikethrough or "check" icon.
* **Overlap:** Automatic horizontal stacking logic for concurrent tasks.



---

## 2. Interaction Logic

### 2.1. Drag-and-Drop (dnd-kit)

* **Scheduling:** Dragging a task from the "Inbox" or "Backlog" sidebar onto the calendar grid instantly sets its `scheduled_start` based on the drop coordinates.
* **Rescheduling:** Existing calendar blocks can be moved (changing start time) or resized (changing duration).
* **Optimistic Flow:** The UI updates the block position locally before the Supabase `PATCH` request is confirmed.

### 2.2. Quick Creation

* **Click-to-Create:** Clicking an empty slot on the grid opens a minimal creation overlay pre-filled with the selected time.
* **Hotkey `C`:** Opens the creation modal; if the calendar is focused, it defaults to the current day.

---

## 3. Real-Time Time Tracking (The Timer)

### 3.1. Timer Mechanism

Any task can be "started" to track actual time spent.

* **Storage:** The `metadata` JSONB field stores `timer_start_at` (ISO timestamp).
* **Logic:** * **Start:** Set `timer_start_at` to `now()`.
* **Stop:** Calculate duration (`now() - timer_start_at`), add to a `time_logs` table, and nullify `timer_start_at`.



### 3.2. Real-Time Sync

* **Supabase Realtime:** The system listens for changes to the `metadata` field. If a timer is started on a mobile device, the desktop web app immediately shows the active ticking timer in the header/task card.

---

## 4. Technical Implementation

### 4.1. Table: `time_logs` (The "Fact" Layer)

Stores actual time spent, separate from the "Plan" (`scheduled_start`).

* `id`: UUID.
* `task_id`: UUID (Foreign Key).
* `started_at`: TIMESTAMP.
* `stopped_at`: TIMESTAMP.
* `duration`: INTEGER (Seconds).

### 4.2. Frontend State (Zustand)

* `viewMode`: 'day' | '3day' | 'week'.
* `currentDate`: Tracks the center of the current view.
* `activeTimerTask`: ID of the task currently being tracked.

### 4.3. External Integration (Sync)

* **Unidirectional Sync:** Option to pull "Read-only" events from Google/Yandex calendars.
* **Mapping:** External events are marked as `is_native: false` and mapped to a specific "Sync" Space to avoid cluttering native task lists.

---

## 5. Performance Optimization

* **Windowing:** Only tasks within the current visible date range are fetched and rendered.
* **Memoization:** Grid cells are memoized to prevent re-renders of the entire 168-hour week view during drag-and-drop interactions.