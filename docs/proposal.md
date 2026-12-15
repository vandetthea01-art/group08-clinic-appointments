# ClinicEase — Clinic Appointment Booking System Proposal

## Cover Information

| Item | Details |
| :--- | :--- |
| **Project title** | ClinicEase — Clinic Appointment Booking System |
| **Class** | WEP​ A Generation 2027 |
| **Group** | Group 08 (`vandetteda01-art/group08-clinic-appointments`) |
| **Members and roles** | Vandet Thea (Team Lead & DevOps support), Sreyping Taing (`sreypintaing-droid` — Back-end & PostgreSQL/API), Sreynich San (`lucky8578nich-rgb` — Front-end UI) |
| **Follow-up teacher** | HUT Sreypov |
| **Date** | 15 December 2026 |

## 1. Introduction
When people need to see a doctor or visit a clinic, booking a time often happens by walking in, calling, or sending a message on Telegram or Messenger. When patients cannot see open time slots early, they can end up waiting a long time or getting overlapping booking times.

To see what real people face, we ran a short Google Form survey and got 14 responses on 14–15 December 2026. We asked how they book now, what problems happen, and what helps on a booking site.

This proposal explains the problem we found, our goals for the project, the ClinicEase web app we plan to build, how our three-person team splits the work across W52, W53, and W1, and the main risks we watch out for.

## 2. Problem statement
Patients who book clinic visits without seeing open time slots clearly often wait too long and face overlapping or unclear appointment times. Because open slots and booking status are hard to check before booking, patients and clinic staff spend extra time sorting out schedules.

Evidence from our 14 survey responses:
- 50% book in person and 35.7% message via Telegram or Messenger (14.3% never booked before).
- 85.7% waited because they did not know which time slots were open.
- 50% had two people book the same or overlapping time.
- 35.7% had trouble finding a time that fit both their schedule and the clinic.
- 64.3% lost time or felt confused about appointment times.

Patients waste time going back and forth or waiting without clear answers, while clinic staff have to answer repeated messages and fix conflicting times.

## 3. Objectives
By the final presentation in W1, ClinicEase will reach these goals:

| Objective | How we will check it at the demo |
| :--- | :--- |
| Patients can see open time slots before booking | Open the booking page and check open slots vs. Full/Booked slots |
| Two users cannot book the same slot at the same time | Try to pick a booked/full slot and see it blocked or marked Full/Booked |
| Patients can view, change, or cancel a booking within allowed notice | View a booking, reschedule or cancel it, and check the updated status |
| The website works well on a phone screen | Open or resize to a phone screen and test booking |

## 4. Proposed solution
ClinicEase is a web app for booking clinic appointments. Patients use it—mostly on phones (64.3% phone, 21.4% multiple devices, 14.3% computer)—to check free slots and book a visit, while clinic staff use it to keep bookings clear.

How ClinicEase works:
1. A patient opens ClinicEase and sees dates, fixed time slots (like every 30 minutes, liked by 78.6%), and open slots (57.1%) or doctor/service info (42.9%).
2. The patient picks an open slot and fills in their booking details.
3. ClinicEase checks the slot and marks booked times as Full or Booked (78.6% wanted conflict prevention) so another person cannot take the same slot.
4. After booking, the patient can check their booking status, reschedule or cancel early (50% liked at least 2–3 hours ahead, 35.7% at least 24 hours ahead), and get reminders/notifications (57.1%).

Technologies we will use (from our class stack):

| Part | Technology |
| :--- | :--- |
| **Front-end** | HTML5, CSS3, JavaScript (ES6+), DOM, `fetch`, `async/await` |
| **Back-end API** | Node.js + Express (REST API: GET, POST, PUT, DELETE) |
| **Database** | PostgreSQL (`schema.sql`, `seed.sql`) |
| **API testing** | Postman |
| **Teamwork** | GitHub repository, GitHub Projects board, issues & pull requests |
| **DevOps** | Folder structure, `.env` & `.gitignore`, `package.json` scripts & local/deployment setup |

Options we compared:

| Option | Good points | Weak points |
| :--- | :--- | :--- |
| **A. Book by Telegram/Messenger or phone** | Free and easy to use; no coding needed | Unclear open slots (85.7%), double-booking (50%), manual replies |
| **B. Buy existing clinic software** | Ready right away | Costs money or is too big for our small scope; less fit for our class stack |
| **C. Build ClinicEase web booking app (our choice)** | Shows open slots, blocks double-booking, works on mobile, fits our class stack | Takes time to build and connect front-end, API, and PostgreSQL |

We picked Option C (ClinicEase) because it solves unclear open slots, double-booking, and mobile use from our survey while letting us practice JavaScript, a REST API, PostgreSQL, and teamwork on GitHub.

## 5. Team roles and timeline

Team roles (3 members covering Team Lead, Back-end, Front-end, and DevOps):

| Member | Role | Main responsibilities |
| :--- | :--- | :--- |
| **Vandet Thea** | Team Lead & DevOps support | Survey summary (`#1`), `docs/proposal.md` (`#2`), GitHub board & team coordination, repo/deployment help |
| **Sreyping Taing** (`sreypintaing-droid`) | Back-end & PostgreSQL | PostgreSQL tables, slot conflict check, Node.js + Express REST API (`#3`) |
| **Sreynich San** (`lucky8578nich-rgb`) | Front-end UI | Booking page UI, slot picker, mobile layout, booking status view & API `fetch` (`#4`) |

Everyone helps write code or docs, pushes commits to GitHub, and helps with basic setup/deployment when needed.

Timeline:

| Week | Main work | Result at the end of the week |
| :--- | :--- | :--- |
| **W52** | Survey (`#1`), proposal (`#2`), repo & board setup, start PostgreSQL/API (`#3`) and booking UI (`#4`) | Proposal ready for W52 check-in with HUT Sreypov; first API/DB and UI work started |
| **W53** | Finish booking API and conflict check, add slot/reschedule/cancel views, connect front-end to API, test in Postman | Main booking, conflict check, and manage-booking flow working together |
| **W1** | Fix bugs, test on phone and tricky cases, code freeze, slides, practice demo | Final presentation and live demo |

## 6. Risks

| Risk | Likelihood | Our plan |
| :--- | :--- | :--- |
| Two people try to book the same slot at once | Medium | Check availability in the API and add rules in PostgreSQL |
| Front-end and API do not connect or field names do not match | Medium | Test routes in Postman first and agree on data fields early |
| Phone screen layout looks tight or messy | Medium | Design for mobile first (64.3% phone users) and test on small screens |
| A team member gets sick or falls behind | Medium | Keep tasks updated on the GitHub board with clear notes so others can help |
| Live demo has a problem on presentation day | Low | Test on the presentation laptop before class and keep a backup video |

## 7. Conclusion
ClinicEase helps reduce waiting and double-booking caused by unclear open slots, by showing free times, blocking overlapping bookings, and letting users manage appointments on a mobile-friendly web app.

What ClinicEase helps with:
- Patients see open slots before booking and avoid wasted trips or double-booked times.
- Clinic staff keep bookings in one clear place instead of scattered chat messages.
- Our team gets hands-on practice with JavaScript, Node.js + Express, PostgreSQL, Postman, and GitHub teamwork.

Building ClinicEase gives us a clear project we can demo in W1 and explain easily in our own words.
