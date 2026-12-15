# Clinic Appointment Booking System — Project Proposal

## Cover Information

| Item | Details |
| :--- | :--- |
| **Project title** | Clinic Appointment Booking System |
| **Class** | WEP & SNAC Generation 2027 |
| **Group** | Group 08 (`vandetteda01-art/group08-clinic-appointments`) |
| **Members and roles** | VannDeth Thea (Survey, proposal & team lead), Sreyping (`sreypintaing-droid` — Back-end & database/API), Sreynich (`lucky8578nich-rgb` — Front-end UI) |
| **Follow-up teacher** | Yon YEN |
| **Date** | 15 December 2026 |

## 1. Introduction
When people need to see a doctor or visit a clinic, booking a time often happens by walking in, calling, or sending a message on Telegram or Messenger. When patients cannot see which time slots are open ahead of time, people can end up waiting long or overlapping with other bookings.

To see what people actually face, we made a short Google Form survey and got 14 responses on 14–15 December 2026. We asked how they book now, what goes wrong, and what they want on a booking website.

This proposal shares the problem we found, our goals for the project, the web solution we plan to build, how our team splits the work across W52, W53, and W1, and the main risks we watch out for.

## 2. Problem statement
Patients who book clinic visits without clear slot visibility often wait longer than expected and run into overlapping or unclear appointment times. Because open slots and booking status are not easy to check before booking, patients and clinic staff waste time sorting out schedules.

Evidence from our 14 survey responses:
- 50% book directly/in person and 35.7% message via Telegram or Messenger (14.3% never booked before).
- 85.7% said they waited because they did not know which time slots were open.
- 50% said two people booked overlapping/the same time.
- 35.7% had trouble finding a time that fit both their schedule and the clinic.
- 64.3% had time loss or confusion about appointment times.

Patients lose time going back and forth or waiting without knowing if their slot is clear, while staff have to answer repeated messages and fix conflicting times.

## 3. Objectives
By the final presentation in W1, our Clinic Appointment Booking System will reach these goals:

| Objective | How we will check it at the demo |
| :--- | :--- |
| Patients can check open time slots before booking | Open the booking page and see open slots vs. Full/Booked slots |
| Two users cannot book the same slot at the same time | Try to take an already booked/full slot and see it blocked or marked Full/Booked |
| Patients can check, change, or cancel a booking within allowed notice | View a booking, reschedule or cancel it, and check the updated status |
| The website works well on a phone screen | Open or resize to mobile view and test booking on a small screen |

## 4. Proposed solution
Our project is a web app for booking clinic appointments. Patients use it—mostly on their phones (64.3% phone, 21.4% multiple devices, 14.3% computer)—to see free time slots and book an appointment, while clinic staff use it to keep bookings organized.

How it works:
1. A patient opens the web app and sees dates, fixed time slots (like every 30 minutes, liked by 78.6%), and open slots (57.1%) or doctor/service info (42.9%).
2. The patient picks an open slot and fills in their booking info.
3. The system checks the slot and marks booked times as Full or Booked (78.6% wanted conflict prevention) so another person cannot take the same slot.
4. After booking, the patient can view their booking status, reschedule or cancel ahead of time (50% liked at least 2–3 hours ahead, 35.7% at least 24 hours ahead), and get reminders/notifications (57.1%).

Technologies we will use:

| Part | Technology |
| :--- | :--- |
| **Front-end** | HTML, CSS, JavaScript |
| **Back-end API** | Node.js |
| **Database** | SQL database |
| **API testing** | Postman |
| **Teamwork** | GitHub repo and GitHub Projects board |

Options we compared:

| Option | Good points | Weak points |
| :--- | :--- | :--- |
| **A. Book by Telegram/Messenger or phone** | Free and familiar; no coding needed | Unclear open slots (85.7%), double-booking (50%), manual replies |
| **B. Buy existing clinic software** | Ready to use | Costs money or is too big for our small scope; less tailored to our class |
| **C. Build our own web booking app (our choice)** | Clear open slots, stops double-booking, works on mobile, fits our learning goals | Takes time to build and connect front-end, API, and database |

We chose Option C because it directly tackles unclear open slots, double-booking, and mobile use from our survey while letting us practice JavaScript, an API, a database, and working together on GitHub.

## 5. Team roles and timeline

Team roles:

| Member | Role | Main responsibilities |
| :--- | :--- | :--- |
| **VannDeth Thea** | Team lead, survey & docs | Survey summary (`#1`), `docs/proposal.md` (`#2`), GitHub board & team coordination |
| **Sreyping** (`sreypintaing-droid`) | Back-end developer | Database tables, slot conflict check, appointment API (`#3`) |
| **Sreynich** (`lucky8578nich-rgb`) | Front-end developer | Booking page UI, slot picker, mobile layout & booking status view (`#4`) |

Everyone writes code or docs and pushes commits to the repo.

Timeline:

| Week | Main work | Result at the end of the week |
| :--- | :--- | :--- |
| **W52** | Survey (`#1`), proposal (`#2`), repo & board setup, start database/API (`#3`) and booking UI (`#4`) | Proposal ready for W52 check-in; first database/API and UI work started |
| **W53** | Finish booking API and conflict rules, add slot/reschedule/cancel views, connect front-end to API, test in Postman | Main booking, conflict check, and manage-booking flow working together |
| **W1** | Fix bugs, test on phone & edge cases, code freeze, slides, practice demo | Final presentation and live demo |

## 6. Risks

| Risk | Likelihood | Our plan |
| :--- | :--- | :--- |
| Two people try to book the same slot at once | Medium | Check availability on the back-end and set constraints in the database |
| Front-end and API do not connect or mismatch fields | Medium | Test routes in Postman first and agree on request/response data early |
| Phone screen layout looks cramped or broken | Medium | Design for mobile first (64.3% phone users) and test on small screens |
| A team member gets sick or falls behind | Medium | Keep tasks updated on the GitHub board with clear notes so others can step in |
| Live demo fails on presentation day | Low | Test on the presentation laptop beforehand and record a backup video |

## 7. Conclusion
Our Clinic Appointment Booking System helps fix waiting and double-booking problems caused by unclear slot availability, by showing open time slots, preventing overlapping bookings, and letting users manage appointments on a mobile-friendly web app.

Expected benefits:
- Patients see free slots before booking and avoid wasted trips or double-booked times.
- Clinic staff keep bookings in one clear place instead of scattered chats.
- Our team gets real practice with JavaScript, a back-end API, a database, and GitHub teamwork.

Building this focused web app gives us a practical project we can demo in W1 and explain clearly in our own words.
```[cite: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 17]

ប្រូអាចចុចលើ file `proposal.md` ក្នុងរូបនេះ រួចចុចរូប **ខ្មៅដៃ (Edit this file)** ដើម្បី paste កំណែសាមញ្ញជាងមុននេះចូល និង commit ម្តងទៀតបាន។ មានចំណុចណាដែលប្រូចង់កែឲ្យត្រូវនឹងរបៀបនិយាយរបស់ប្រូបន្ថែមទៀតទេ?
