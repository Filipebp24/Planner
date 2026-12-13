# Physical Therapy Planner — Version 1 (v1) Requirements

## 1. Project Scope & Environment

* **User:** Solo mobile practitioner (single-user system for your mom; no multi-staff permissions required in v1).
* **Hosting Strategy:** Local laptop development and testing first, structured as a clean Python service + SQLite database so it can later move to your Unraid server or a lightweight cloud host.
* **Target Devices:** Desktop browser and iPhone Safari (mobile-responsive web UI / PWA).

---

## 2. Functional Requirements

### 2.1 Client Management & Custom Pricing

* **Create & Edit Clients:** Store basic profile and pricing details:
  * Full Name (required)
  * Phone Number (required, used for SMS reminders)
  * Email Address (optional)
  * Age (optional)
  * Main Issue / Focus Area (e.g., lower back pain, shoulder discomfort, posture adjustment, preventive care)
  * **Current Rate** (required numeric amount, e.g., `$100.00` — customized per client based on relationship length, multi-family visits, or travel distance)
  * **Last Charged** (automatically tracks when the client last paid and how much)
* **Session History & Notes:**
  * Automatically track `last_session_at` whenever an appointment is marked `completed`.
  * Allow your mom to write and view `session_notes` on each appointment so she remembers key details before the next visit.
* **Single Unified Directory:** Search and filter all clients in one clean list showing their current rate, last session date, and last charged date.

### 2.2 Appointment Scheduling & Recurrence

* **Single Appointments:** Create, reschedule, cancel, or mark complete with start time, duration (e.g., 45 or 60 mins), fee, and notes.
* **Recurring Appointments:**
  * Support weekly recurring schedules with multi-day selection (e.g., *Every Tuesday and Thursday at 2:00 PM*).
  * Support recurrence bounds: repeat for $X$ weeks or until a specific end date.
  * **Series vs. Single Instance Actions:** Allow editing/cancelling either a single date or all future appointments in the series.
* **Conflict Prevention:** Warn or prevent double-booking overlapping appointment times.
* **Appointment Statuses:**
  * `scheduled` (default upon creation)
  * `confirmed` (updated automatically via `"YES"` reply or manually by mom)
  * `cancelled` (updated via reply or manually by mom)
  * `completed` (marked after session finishes)

### 2.3 Financial Tracking & Income Summaries

* **Per-Appointment Fee & Paid Toggle:**
  * Each appointment defaults to the client's `current_rate` (editable per session if needed).
  * Simple **Paid** checkbox/toggle on every appointment so your mom can mark it paid on the spot or later.
  * Checking **Paid** updates the appointment's `paid_at` timestamp and updates the client's `last_charged_at` and `last_charged_amount`.
* **24-Hour Unpaid Follow-Up Alert:**
  * If an appointment is `completed` (or past its `ends_at` time and not cancelled) and remains unpaid 24 hours after finishing, send your mom a notification: *"Hey, \[Client Name\] still hasn't paid for yesterday's session (\$\[Fee\]) — have they paid?"*
* **Monthly & Yearly Income Overview:**
  * Concise financial summary view for budgeting:
    * **Collected Income** (sum of `fee_charged` where `is_paid = true`) broken down by month and year.
    * **Pending / Unpaid Balance** (completed sessions not yet marked paid).
    * **Projected Monthly Income** (collected + remaining scheduled/confirmed sessions in the current month).

### 2.4 Automated Notifications & Reminders

* **Patient Day-Before Reminder:**
  * Sent \~24 hours prior to the appointment; prompts patient to reply `YES` to confirm (or `CANCEL` to cancel) and updates appointment status automatically.
* **Practitioner (Mom) Notifications:**
  * **Morning Summary:** Daily digest listing all appointments for the day, times, main issue, rate, and confirmation status.
  * **Real-Time Status Pings:** Immediate alert whenever a patient confirms or cancels an appointment.
  * **Unpaid Payment Ping:** Alert 24 hours after an appointment finishes if it is still not marked paid.

---

## 3. Non-Functional Requirements (v1)

* **Local-First Portability:** All configuration (API keys, notification preferences, morning summary time) stored in a `.env` file; all data stored in a single `planner.db` SQLite file.
* **Historical Rate Integrity:** Storing `fee_charged` directly on each appointment guarantees that updating a client's `current_rate` later never alters past monthly/yearly revenue reports.
* **Idempotent Notifications:** Track `reminder_sent_at` and `unpaid_reminder_sent_at` per appointment so restarting the local server never sends duplicate alerts.
* **Simple Auth Gate:** Basic password/PIN protection before exposing the app outside your laptop/local network.

---

## 4. Database Schema (SQLite)

### `clients`

| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | INTEGER (PK) | Auto-incrementing ID |
| `name` | TEXT | Required |
| `age` | INTEGER | Optional |
| `email` | TEXT | Optional |
| `phone` | TEXT | Required (normalized E.164 format, e.g., `+12035550199`) |
| `main_issue` | TEXT | Pain area, discomfort, posture, preventive, etc. |
| `current_rate` | DECIMAL(10,2) | Current session rate charged to this client |
| `last_session_at` | DATETIME | Updated automatically when an appointment is marked `completed` |
| `last_charged_at` | DATETIME | Updated automatically when an appointment is marked `paid` |
| `last_charged_amount` | DECIMAL(10,2) | Amount collected on the most recent paid session |
| `created_at` | DATETIME | Timestamp of record creation |

### `recurrence_rules`

| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | INTEGER (PK) | Auto-incrementing ID |
| `client_id` | INTEGER (FK) | References `clients.id` |
| `days_of_week` | TEXT | Comma-separated days (e.g., `"TUE,THU"`) |
| `start_time` | TEXT | Local time (e.g., `"14:00"`) |
| `duration_minutes` | INTEGER | Default `60` |
| `start_date` | DATE | First valid date of series |
| `end_date` | DATE | End date of series |
| `created_at` | DATETIME | Timestamp of creation |

### `appointments`

| Column | Type | Notes |
| :--- | :--- | :--- |
| `id` | INTEGER (PK) | Auto-incrementing ID |
| `client_id` | INTEGER (FK) | References `clients.id` |
| `recurrence_id` | INTEGER (FK) | Nullable; references `recurrence_rules.id` if part of a series |
| `starts_at` | DATETIME | Appointment start date & time |
| `ends_at` | DATETIME | Appointment end date & time |
| `status` | TEXT | `scheduled`, `confirmed`, `cancelled`, or `completed` |
| `fee_charged` | DECIMAL(10,2) | Rate for this session (defaults to `clients.current_rate`) |
| `is_paid` | BOOLEAN | Default `false`; toggled by mom when payment is received |
| `paid_at` | DATETIME | Nullable; timestamp when `is_paid` was checked |
| `session_notes` | TEXT | Notes written by your mom for this session |
| `reminder_sent_at` | DATETIME | Nullable; prevents duplicate day-before texts |
| `unpaid_reminder_sent_at` | DATETIME | Nullable; prevents duplicate 24h unpaid alerts to mom |
| `created_at` | DATETIME | Timestamp of creation |

---

## 5. Suggested Build Milestones

1. **Milestone 1 (Database, Core API & Financials):** Set up Python project, SQLite models, CRUD endpoints for clients (with custom rates), single & recurring appointments, payment toggling, and monthly/yearly revenue summary endpoints.
2. **Milestone 2 (Scheduler & Webhook Logic):** Add background jobs for 24h patient reminders, 24h unpaid payment alerts to your mom, morning summary generator, and the confirmation webhook.
3. **Milestone 3 (Mobile-Friendly Web UI):** Build a clean calendar, client rate/notes list, paid toggle, and income summary view usable on desktop and iPhone Safari.
4. **Milestone 4 (Live Messaging & Unraid Deployment):** Connect SMS/notifications and move the app onto your Unraid server when ready.