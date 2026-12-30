# Kudumbashree Management System

A web-based management system built for **SNGM Arts and Science College** (BCA mini project) to computerize Kudumbashree unit operations, replacing manual paper-based registers with structured records for weekly savings, attendance, loans, payments, and community activities[cite: 15, 16, 18, 19, 45, 46, 47, 48, 49].

## Project Overview

Kudumbashree units traditionally maintain weekly collections, attendance, and member records on paper, creating risks of data loss, manual errors, and slow retrieval[cite: 16, 18, 19]. This project digitizes unit administration so members and unit leaders can track deposits, view attendance, apply for loans, and stay updated on sector programmes[cite: 16, 19, 52].

## Problem Statement

- Manual registers are time-consuming, prone to errors, and vulnerable to loss or damage[cite: 16, 19].
- Searching historical member accounts, weekly savings, and loan statuses is inefficient without centralized indexing[cite: 16, 19, 47, 49].
- Coordinating weekly thrift/fund entries, loan approvals, and unit activities requires excessive paperwork[cite: 19, 20, 28, 31].

## Objectives

- Computerize Kudumbashree unit workflows to reduce paperwork, time, and operational overhead.
- Maintain centralized, searchable member records with quick ID-based retrieval and updates[cite: 16, 20, 41].
- Track weekly savings (Thrift, Onam fund, Bank, Chitty), attendance, loans, and repayments accurately[cite: 29, 31, 47, 48, 49].
- Provide role-based access for unit administrators and members through an accessible interface[cite: 16, 20, 52].

## Technologies Used

- **Frontend:** HTML, CSS, JavaScript, Bootstrap[cite: 36, 51, 52]
- **Backend:** Python (Django)[cite: 36, 62, 63]
- **Database:** MySQL (designed in MySQL Workbench; normalized to 1NF, 2NF, 3NF)[cite: 36, 39, 41, 43]
- **IDE / Tools:** Visual Studio Code, MySQL Administrator / Workbench[cite: 37, 39, 41]
- **Environment:** 64-bit OS (documented hardware baseline: Intel Pentium Dual Core, 320 GB HDD)[cite: 36]

## System Modules

### Admin Management Module (President / Secretary)
- Login and user management (view, approve, delete users; view/delete staff routes in URL config)[cite: 52, 64]
- Add and view member attendance[cite: 28, 52, 64]
- Weekly collection summary and thrift summary[cite: 28, 52, 64]
- Manage weekly user payments and view weekly payments[cite: 28, 52, 64]
- View, approve, or reject loans and set loan duration[cite: 28, 52, 64]
- Add and view sector activities[cite: 28, 52, 64]

### User Management Module (Unit Members)
- Register, log in, and view/edit profile[cite: 30, 52, 64]
- View attendance records[cite: 30, 52, 64]
- Add and view weekly savings (Thrift, Onam fund, etc.)[cite: 30, 31, 52, 65]
- Apply for loans and view loan status / repayment history[cite: 30, 31, 52, 64, 65]
- View activities and log out[cite: 30, 52, 65]

## System Architecture

```text
   [Admin (President/Secretary)]             [Member (User)]
                 │                                   │
                 ▼                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│               Kudumbashree Management System                    │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Web UI (HTML, CSS, JS, Bootstrap Templates)              │  │
│  └──────────────────────────┬────────────────────────────────┘  │
│                             ▼                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Python / Django Application (URLs, Views, Auth, Forms)   │  │
│  │   ├── Member & Admin Workflows                            │  │
│  │   ├── Savings, Loan & Repayment Logic                     │  │
│  │   └── Attendance & Activity Management                    │  │
│  └──────────────────────────┬────────────────────────────────┘  │
│                             ▼                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  MySQL Database (7 Core Tables, 1NF–3NF)                  │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘

## Database Design

Structured around seven core entities normalized up to **3NF** using MySQL Workbench to minimize redundancy and preserve data integrity.

| Table | Key Attributes / Links | Purpose |
| :--- | :--- | :--- |
| `Login` | `user_type` (PK), `View_password` | Authentication and role handling |
| `User` | `login` (FK), `username`, `email`, `phone`, `address`, `age`, `image` | Member profile and contact records |
| `Attendance` | `user_id` (FK), `date`, `Attendance_status` | Weekly meeting attendance (`Present`/`Absent`) |
| `Loan` | `user_id` (FK), `amount`, `duration_weeks`, `loan_status`, `fund_source`, `thrift_used`, `thrift_remaining` | Loan requests, approvals, and thrift allocation |
| `Payment` | `loan_id` (FK), `week_number`, `amount_paid`, `paid_on`, `due_date`, `payment_status`, `amount_deducted` | Weekly loan repayment tracking |
| `Weekly Savings` | `user_id` (FK), `week_number`, `month`, `amount saved`, `fund_source`, `total_thrift` | Member savings and thrift accumulation |
| `Activities` | `title`, `activity_type`, `description`, `date`, `image`, `created_on` | Unit events such as Onam kit distribution and medical camps |

## Methodology

1. **System Analysis & Feasibility Study:** Evaluated manual record-keeping pain points and checked technical, operational, and economic feasibility.
2. **Design & Modeling:** Created Level 0, Level 1, and Level 2 DFDs (Admin & User), a Hierarchical Chart, and a Gantt Chart (`28-04-25` to `03-07-25`).
3. **Database Schema:** Modeled normalized tables and constraints for users, savings, loans, payments, attendance, and activities.
4. **Implementation:** Configured Django routing (`urls.py`), role-based views, and Bootstrap templates (`Admin.html`, `User.html`).
5. **Testing:** Verified login validation, edge cases, and module flows through Unit, Integration, System, and User Acceptance Testing (`T1`–`T6` documented).

## Challenges

- Replacing ingrained paper-based weekly collection habits with consistent digital entry.
- Keeping loan duration, fund sources, and remaining thrift balances consistent across savings and repayment records.
- Enforcing strict form validation and role separation between Admin and User routes.

## Future Scope

- Expand banking transaction support and member self-service features.
- Add seasonal/festival scheme tracking and multi-branch support.
- Integrate e-commerce and video conferencing for unit coordination.
- Conduct regular security audits and strengthen backup/recovery and privacy policies.

## Conclusion

The **Kudumbashree Management System** demonstrates how a Django and MySQL web application can modernize local self-help group administration, speed up reporting, and provide a maintainable foundation for future community features.

