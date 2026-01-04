# Level 1: System Foundation & Core Infrastructure

## 1. System Architecture

* **Frontend:** Next.js (App Router), TypeScript.
* **Styling:** Tailwind CSS + shadcn/ui (Radix UI primitives).
* **Server State:** TanStack Query (Optimistic UI implementation).
* **Client State:** Zustand (Global UI state, timer, and navigation).
* **Backend:** Supabase (PostgreSQL, Auth, Realtime).

---

## 2. Core Database Schema (PostgreSQL)

### 2.1. Table: `spaces`

Defines isolated workspaces or high-level categories.

* `id`: UUID (Primary Key).
* `user_id`: UUID (Foreign Key to `auth.users`).
* `title`: TEXT (Required).
* `color`: TEXT (Hex code).
* `icon`: TEXT (Lucide-react identifier).
* `sort_order`: INTEGER.

### 2.2. Table: `tasks`

The primary data entity (Super-Entity).

* `id`: UUID (Primary Key).
* `user_id`: UUID (Foreign Key).
* `space_id`: UUID (Foreign Key to `spaces`).
* `parent_id`: UUID (Self-reference for habit versioning).
* `title`: TEXT (Required).
* `description_md`: TEXT (Markdown content).
* `priority`: SMALLINT (0: Low, 1: Mid, 2: High).
* `is_completed`: BOOLEAN (Default: FALSE).
* `completed_at`: TIMESTAMP WITH TIME ZONE (NULL until completion).
* `scheduled_start`: TIMESTAMP WITH TIME ZONE.
* `scheduled_end`: TIMESTAMP WITH TIME ZONE.
* `recurrence_rule`: TEXT (RFC 5545 RRULE).
* `metadata`: JSONB (Stores `timer_start_at`, `version_data`).
* `created_at`: TIMESTAMP (Default: NOW).

### 2.3. Table: `profiles`

Handles gamification and user-specific progression.

* `id`: UUID (Primary Key -> `auth.users`).
* `xp`: INTEGER (Default: 0).
* `level`: INTEGER (Default: 1).
* `streak_freezes`: INTEGER (Default: 0).

---

## 3. Optimistic UI & State Logic

### 3.1. Mutation Strategy (TanStack Query)

Every task modification follows this execution flow:

1. **onMutate**: Cancel outgoing refetches; snapshot current cache; update local cache immediately based on user input.
2. **onError**: Roll back to the snapshot in case of network/server failure.
3. **onSettled**: Invalidate queries to ensure final sync with the database.

### 3.2. Real-time Synchronization

* **Database Webhooks**: Supabase Realtime listens to changes on the `tasks` table.
* **Timer Sync**: The `timer_start_at` field in `metadata` is broadcast via Realtime to sync the active timer across all user devices/tabs.

---

## 4. Gamification Foundation (Back-end Layer)

### 4.1. XP Logic

* **Flat Value**: Each task completion (`is_completed = true`) triggers a `+10 XP` increment.
* **Trigger**: Implemented via PostgreSQL Trigger or Supabase Edge Function to prevent client-side manipulation.
* **Leveling**: Calculated as .

### 4.2. Completion History

* `completed_at` is a mandatory field for every finished task to support retroactive data analysis and streak calculations.

---

## 5. Security & Infrastructure

### 5.1. Row Level Security (RLS)

All tables enforce strict ownership policies:
`CREATE POLICY "User can only access own data" ON table_name FOR ALL USING (auth.uid() = user_id);`

### 5.2. Data Retention

Tasks are never physically deleted on user request; instead, an `is_deleted` flag or `archived` status is used to preserve the integrity of the XP history and streak logs.