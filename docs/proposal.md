# Clinic Appointment Booking System — Project Proposal

## Cover Information

| Item | Details |
| :--- | :--- |
| **Project title** | Clinic Appointment Booking System |
| **Class** | WEP & SNAC Generation 2027 (JavaScript Team Project) |
| **Group** | Group 08 (`vandetteda01-art/group08-clinic-appointments`) |
| **Members and roles** | VannDeth Thea (Survey, documentation & project lead), Sreyping (`sreypintaing-droid` — Back-end & database/API), Sreynich (`lucky8578nich-rgb` — Front-end UI) |
| **Follow-up teacher** | Yon YEN |
| **Date** | 15 December 2026 |

## 1. Introduction
Many patients and students visit clinics for check-ups or consultations, where booking appointments often relies on walking in directly, calling, or messaging staff via chat apps. Without a clear view of available time slots beforehand, patients can face long waits or scheduling overlaps, while staff coordinate requests manually.

To understand real booking habits and difficulties, we collected responses from 14 participants through a Google Form survey between 14 and 15 December 2026, covering how they currently book, what problems they face, and what features they want in a web booking tool.

This proposal explains the problem we found, our objectives, the web solution we plan to build and why we chose it, how our team will divide work across W52, W53, and W1, and the risks we plan to manage.

## 2. Problem statement
Patients who book clinic appointments manually or without clear slot visibility often wait unnecessarily and experience overlapping or confusing appointment times. Because time slot availability and booking status are not clearly shared in advance, both patients and clinic staff lose time clarifying schedules.

Evidence from our 14 survey responses:
- 50% book directly/in person and 35.7% message via Telegram or Messenger (14.3% had never booked in advance).
- 85.7% reported waiting because they did not know available time slots in advance.
- 50% reported double-booking or overlapping time slots with other patients.
- 35.7% reported difficulty finding a time that matched both their own schedule and the clinic's schedule.
- 64.3% experienced time loss or confusion around appointment times.

Impact: Patients waste time traveling or waiting without knowing whether a slot is open or confirmed, while staff spend extra effort sorting out unclear requests and scheduling conflicts.

## 3. Objectives
By the final presentation in W1, our Clinic Appointment Booking System will reach these objectives:

| Objective | How we will check it at the demo |
| :--- | :--- |
| Patients can see available time slots before booking | Open the booking page and confirm open slots vs. Full/Booked slots display clearly |
| The system prevents double-booking on the same slot | Try to book an already booked/full slot and confirm it is blocked or marked Full/Booked |
| Patients can view, reschedule, or cancel their booking within allowed notice | Open an existing booking, reschedule or cancel it, and confirm the updated status |
| The web app works smoothly on mobile screens | Resize or open on a mobile screen and verify layout and booking controls are usable |

## 4. Proposed solution
Our web app is a Clinic Appointment Booking System used by patients (mostly on mobile phones: 64.3% mobile, 21.4% multiple devices, 14.3% computer) to view open slots and book appointments cleanly, and by clinic staff to keep appointment slots organized.

How it works:
1. A patient opens the web app and views dates, fixed time slots (such as every 30 minutes, preferred by 78.6%), and available slots (57.1%) or doctor/service info (42.9%).
2. The patient picks an available slot and enters their booking details.
3. The system checks slot availability and marks taken slots as Full or Booked (78.6% preferred conflict prevention) so two users cannot book the same slot.
4. After booking, the patient can check their booking status, reschedule or cancel ahead of time (50% preferred at least 2–3 hours ahead, 35.7% at least 24 hours ahead), and see reminders/notifications (57.1%).

Technologies we will use:

| Part | Technology |
| :--- | :--- |
| **Front-end** | HTML, CSS, JavaScript |
| **Back-end API** | Node.js |
| **Database** | SQL database |
| **API testing** | Postman |
| **Teamwork** | GitHub repository and GitHub Projects board |

Options we compared:

| Option | Good points | Weak points |
| :--- | :--- | :--- |
| **A. Manual booking via Telegram/Messenger or phone** | Free and familiar; no coding required | Unclear open slots (85.7%), double-booking (50%), manual follow-up |
| **B. Existing commercial clinic software** | Ready-made tools out of the box | Can be costly or heavy for a small scope; less tailored to our learning goals |
| **C. Custom Clinic Appointment Booking Web App (our choice)** | Clear slot availability, conflict prevention, mobile-friendly, fits our learning goals | Requires building and testing front-end, API, and database within the schedule |

We chose Option C because it directly addresses unclear slot availability, double-booking, and mobile access found in our survey while letting our team practice full-stack JavaScript development and GitHub teamwork.

## 5. Team roles and timeline

Team roles:

| Member | Role | Main responsibilities |
| :--- | :--- | :--- |
| **VannDeth Thea** | Team lead, survey & docs | Survey analysis (`#1`), `docs/proposal.md` (`#2`), GitHub board & coordination |
| **Sreyping** (`sreypintaing-droid`) | Back-end developer | Database schema, booking conflict check, appointment API (`#3`) |
| **Sreynich** (`lucky8578nich-rgb`) | Front-end developer | Booking UI, slot selection, mobile layout & booking status view (`#4`) |

Everyone writes code/documentation and makes commits in the repository.

Timeline:

| Week | Main work | Result at the end of the week |
| :--- | :--- | :--- |
| **W52** | Survey analysis (`#1`), proposal (`#2`), repo & GitHub Projects board setup, start database & API (`#3`) and booking UI (`#4`) | Proposal ready for W52 check-in; initial database/API and UI structure started |
| **W53** | Complete booking API and conflict rules, build slot/reschedule/cancel views, connect front-end to API, test in Postman | Core booking, conflict prevention, and management flow working end-to-end |
| **W1** | Bug fixes, mobile & edge-case checks, code freeze, presentation slides, rehearsal | Final presentation and live demo |

## 6. Risks

| Risk | Likelihood | Our plan |
| :--- | :--- | :--- |
| Two users try to book the same slot at the same time | Medium | Validate availability on the back-end and enforce slot constraints in the database |
| Front-end and back-end connection or data format issues | Medium | Test API endpoints in Postman first and agree on request/response fields early |
| Mobile layout looks cramped or awkward on small screens | Medium | Build mobile-first (64.3% mobile users) and check mobile screen sizes regularly |
| A teammate gets sick or falls behind schedule | Medium | Keep tasks updated on the GitHub Projects board with clear notes so others can help |
| Live demo has a problem on presentation day | Low | Test on the demo laptop beforehand and keep a backup recording ready |

## 7. Conclusion
Our Clinic Appointment Booking System addresses real scheduling delays and double-booking problems that patients face when slot availability is unclear, by offering visible open slots, conflict-free booking, and easy booking management in a mobile-friendly web app.

Expected benefits:
- Patients see open slots upfront and avoid wasted trips or double-booked times.
- Clinic staff manage appointments in one structured place instead of scattered messages.
- Our team gains practical experience with JavaScript, a back-end API, a database, and GitHub teamwork.

Building this focused web app gives our team a clear, testable product to demo in W1 while solving a genuine everyday scheduling problem.
```[cite: 6, 7, 8, 9, 10, 11, 12, 14, 15]

---

Commit រួចរាល់ហើយ ប្រូអាចចុច **Preview** ដើម្បីមើលទម្រង់ markdown ឲ្យស្អាតជាមុនសិនក៏បាន មុនពេលចុច **Commit changes...** រួចអូស card **`#2`** លើ Board ទៅ **Review** ឬ **Done**[cite: 17, 21]។
