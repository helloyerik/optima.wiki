# Level 2: Module A — Spaces & Task Management

## 1. Structural Organization

### 1.1. Spaces (Workspaces)

The primary method of categorization. Every task belongs to a Space.

* **Inbox:** A system-generated Space for all tasks where `space_id` is NULL.
* **Custom Spaces:** User-defined categories (e.g., Work, Personal, Side Project).
* **Sidebar Navigation:** Displays all active Spaces with count badges for incomplete tasks. Uses `shadcn/ui ScrollArea`.

### 1.2. Logic: The "Smart Today" View

A filtered view combining immediate execution items and high-priority backlog items.

* **Selection Criteria:** 1. Tasks with `scheduled_start` equal to today.
2. Recurring tasks (habits) active for the current date.
3. Top-scoring tasks from the Backlog.
* **Scoring Formula (The Weighting):**
`Score = (Priority * 100) - DaysSinceCreated`
*This ensures that older high-priority tasks stay at the top, while preventing "task rot".*

---

## 2. Task Interface & Interaction

### 2.1. Task Representation

* **States:** Active, Completed, Archived (Soft Delete).
* **Fields Displayed:** Title, Space Badge, Priority Indicator, Time Estimate (if applicable).
* **UI Components:** `shadcn/ui Card`, `Checkbox`, `Badge`.

### 2.2. Management Actions

* **Quick Capture:** Global Hotkey `C` opens a minimal input field for rapid entry into the Inbox.
* **Priority Management:** Contextual hotkey `P` toggles through priority levels (0, 1, 2).
* **Space Reassignment:** Drag-and-drop task from the list onto a Space in the Sidebar.

---

## 3. Implementation Specifications

### 3.1. Frontend State (Zustand)

* `activeSpaceId`: Tracks the currently viewed space.
* `isCapturing`: Boolean state for the Quick Capture overlay.
* `filterCriteria`: Stores local search queries and sorting preferences.

### 3.2. Optimistic Mutators (TanStack Query)

* **Toggle Completion:** * `onMutate`: Immediately flip `is_completed` and set `completed_at` to current timestamp in local cache.
* `onSettled`: Sync with `PATCH /tasks`.


* **Delete Task:**
* `onMutate`: Remove from local list.
* `onSettled`: Sync with `DELETE` or `PATCH is_deleted = true`.



### 3.3. Search & Filtering

* **Action Bar Integration:** `Cmd+K` allows fuzzy searching of tasks by title across all Spaces.
* **Filtering:** Toggle visibility of completed tasks within a Space.

---

## 4. Automation & Integration

### 4.1. Markdown Integration

* **YAML Frontmatter Parsing:** When pasting or importing from Obsidian/Markdown files, the system automatically extracts metadata:
* `priority: high` -> `priority = 2`
* `space: Work` -> Lookup/Assign `space_id`.


* **Links:** Internal links within `description_md` support standard Markdown syntax.

### 4.2. Gamification Trigger

* Upon every successful `is_completed = true` update, the system triggers a background increment of `+10 XP` to the user's profile. Processing is handled via a database trigger to ensure data integrity.