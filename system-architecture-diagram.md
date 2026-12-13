# Physical Therapy Planner — System Architecture (v1)

## 1. High-Level Architecture Diagram

```
+-------------------------------------------------------------------+
|                        FRONTEND (Client UI)                       |
|      Mobile-First Web App / PWA (Safari on iPhone & Desktop)      |
|   - Calendar View (Single & Recurring Series)                     |
|   - Client Directory (Rates, Session Notes & Last Charged)        |
|   - Payment Status Toggle & Monthly/Yearly Income Dashboard       |
+---------------------------------+---------------------------------+
                                  | HTTPS / REST JSON
                                  v
+-------------------------------------------------------------------+
|                     PYTHON BACKEND (API Server)                   |
|                                                                   |
|  +-----------------------+  +----------------------------------+  |
|  |   Core REST API       |  |       Webhook Receiver           |  |
|  | - Clients & Rates     |  | - Inbound SMS ("YES" / Cancel)   |  |
|  | - Appointments & Pay  |  | - Updates Appointment Status     |  |
|  | - Recurrence Engine   |  | - Triggers Mom Alert             |  |
|  | - Revenue Reporting   |  |                                  |  |
|  +-----------+-----------+  +----------------+-----------------+  |
|              |                               |                    |
|              +---------------+---------------+                    |
|                              |                                    |
|                              v                                    |
|  +-------------------------------------------------------------+  |
|  |               Background Scheduler / Worker                 |  |
|  |  - Every 15m: Scan upcoming appointments (~24h out)         |  |
|  |  - Every 15m: Scan completed unpaid sessions (+24h past)    |  |
|  |  - Daily Morning Job: Compile & send today's schedule       |  |
|  +--------------+-------------------------------+--------------+  |
+-----------------|-------------------------------|-----------------+
                  |                               |
     SQL / ORM    |                               | Outbound HTTP
                  v                               v
+---------------------------------+   +-----------------------------+
|        SQLITE DATABASE          |   |   MESSAGING & ALERTS LAYER  |
|          (planner.db)           |   |                             |
| - clients (incl. current_rate)  |   | - SMS Gateway (Patients)    |
| - recurrence_rules              |   |   "Reply YES to confirm"    |
| - appointments (incl. fee/paid) |   | - Notification Service      |
|                                 |   |   (Morning digest, status   |
+---------------------------------+   |    pings & unpaid alerts)   |
                                      +-----------------------------+
```

---

## 2. Component Breakdown

### A. Frontend (Web / PWA)

* **Role:** The user interface your mom interacts with on her iPhone (via Safari / Add to Home Screen) or laptop browser.
* **Responsibilities:**
  * Displays daily/weekly calendar views for single and recurring sessions.
  * Shows each client's `current_rate`, `last_charged` info, main focus/pain area, and session notes.
  * Provides a quick **Paid** checkbox/toggle on appointments and a concise **Income Overview** (monthly and yearly earnings + pending unpaid totals).

### B. Python Backend API

* **Role:** Central brain of the application running locally on your laptop during v1 (portable to your Unraid server later).
* **Responsibilities:**
  * **Clients & Custom Rates:** Stores contact info, custom per-client rate (accounting for loyalty, multi-family discounts, or travel distance), and last charged info.
  * **Recurrence Engine:** Expands recurrence rules into individual appointment instances, pre-filling each appointment's `fee_charged` from the client's `current_rate`.
  * **Payment & Revenue Reporting:** Marks sessions as paid (`paid_at`), updates the client's `last_charged` details, and aggregates monthly/yearly income totals.
  * **Webhook Receiver:** Listens for incoming patient replies (`"YES"` / `"CANCEL"`), flips the appointment status, and alerts your mom.

### C. SQLite Database (`planner.db`)

* **Role:** Lightweight, single-file relational database requiring zero external server configuration.
* **Responsibilities:**
  * Persists client profiles, custom rates, recurrence rules, individual appointment instances, and payment/reminder timestamps.

### D. Background Scheduler / Worker

* **Role:** Automated task runner operating alongside the API server.
* **Responsibilities:**
  * **24-Hour Patient Reminders:** Finds appointments starting in \~24 hours where `reminder_sent_at` is null, sends the confirmation text, and records the timestamp.
  * **24-Hour Unpaid Follow-Up:** Finds `completed` appointments that ended at least 24 hours ago where `is_paid` is still false and `unpaid_reminder_sent_at` is null, then pings your mom to check if the client has paid.
  * **Morning Digest:** Runs each morning to send your mom a summary of her day's clients, times, rates, and confirmation statuses.

### E. Messaging & Alerts Layer

* **Role:** Bridges the backend with phones.
* **Responsibilities:**
  * Sends automated SMS reminders to patients and routes replies back to the Webhook Receiver.
  * Sends push/SMS/email alerts to your mom for her morning summary, instant confirmation/cancellation pings, and 24-hour unpaid session reminders.

---

## 3. Core Data Flows

### Flow 1: Creating a Recurring Appointment (with Rate Snapshot)

1. Mom selects a client (e.g., `$120` rate), picks a time slot, and chooses **Repeat: Weekly on Tue, Thu**.
2. Backend creates a `recurrence_rules` record and generates individual `appointments` rows, snapshotting `fee_charged = 120.00` on each session (so future rate changes never alter historical earnings).

### Flow 2: Day-Before Reminder & Confirmation

1. Scheduler finds an appointment 24 hours away with no reminder sent yet.
2. Messaging layer sends SMS: *"Hi \[Name\], reminder of your PT session tomorrow at \[Time\]. Reply YES to confirm."*
3. Patient replies `YES` -> Webhook updates `appointments.status` to `confirmed` and pings your mom.

### Flow 3: Completing a Session & Payment Tracking

1. After a session finishes, mom adds `session_notes`, marks the appointment `completed`, and optionally ticks **Paid** right away.
2. If ticked **Paid**, backend records `is_paid = true`, `paid_at`, updates `clients.last_charged_at` / `last_charged_amount`, and includes the fee in her monthly/yearly revenue totals.
3. If **not** ticked **Paid** within 24 hours after `ends_at`, the scheduler pings your mom: *"Reminder: \[Client Name\]'s session yesterday (\$\[Fee\]) is still marked unpaid—have they paid?"*