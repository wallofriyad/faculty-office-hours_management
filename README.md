# Faculty Consultation & Semester Slot Booking Portal

![HTML5](https://img.shields.io/badge/HTML5-Single--File_App-E34F26?logo=html5&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-CDN-06B6D4?logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla_ES6+-F7DF1E?logo=javascript&logoColor=black)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-Live_Sync-34A853?logo=googlesheets&logoColor=white)

A zero-build, single-file web application for managing **single-faculty, multi-course semester office hours**, student consultation slot reservations, downloadable `.ics` calendar invites, and real-time **13-column Google Sheets** synchronization.

---

## Overview

Designed for university instructors and academic advisors, this portal eliminates back-and-forth emails for scheduling student consultations. Students can view live slot availability across all courses taught in a semester, book an appointment in seconds, and download a calendar invite—while the faculty member manages daily schedules, blocks off busy hours, customizes weekly availability, and tracks records in Google Sheets.

---

## Key Features

### Student Booking Portal
* **Multi-Course Semester Selection:** Students select the exact course (e.g., `DSA 305`, `STAT 204`, `DS 412`, `CSE 103`) before picking a time slot.
* **Privacy-Aware Live Slot Grid:** Displays open slots dynamically generated from the faculty's weekly office hours. Occupied slots display only the booked course badge while keeping student names and IDs private.
* **1-Click Convenience Tools:**
  * **Book Next Available Slot:** Automatically jumps to the earliest open slot across upcoming active days.
  * **Saved Student Auto-Fill:** Remembers student Name, ID, and Email locally after their first booking for instant reuse.
  * **Quick Topic Chips:** One-click academic topic tags (Lab Help, Exam Review, Project Milestone, Grade Query, Course Advising).
* **Receipts & `.ics` Calendar Invites:** Confirmed bookings appear under **My Bookings** with one-click RFC 5545 `.ics` file downloads and self-service cancellation.

### Authenticated Faculty Dashboard
* **Faculty Login Gate:** Protected by email/ID and password authentication with session persistence (*Keep me logged in*) and a one-click demo sign-in option.
* **Daily Timeline & 13-Column Table Views:** Inspect consultations day-by-day or across the entire semester, filter by course or status, mark sessions as **Completed**, cancel bookings, or block/unblock individual slots and full days.
* **3-Tab Office Hours & Settings Customizer:**
  * **Weekly Office Hours:** Toggle active weekdays (`Sunday`–`Saturday`), configure split morning/afternoon blocks, set per-day meeting modes (*Hybrid*, *In-Person Only*, *Online Meet Only*), adjust slot duration (`15`–`45 mins`) and buffer times, or apply 1-click schedule presets.
  * **Profile & Courses:** Edit faculty details, office room, default Google Meet link, and add or remove semester courses.
  * **Account Credentials:** Update the faculty login email, ID, and password.

### Google Sheets Live Sync & CSV Export
* Connects directly to a **Google Apps Script Web App** endpoint (`doPost(e)`) to automatically append and update rows in a structured 13-column `Bookings_Log` worksheet.
* Includes a built-in **Copy Google Apps Script Code** button inside the Faculty Dashboard and one-click `.csv` export.

---

## Quick Start & GitHub Pages Deployment

### 1. Prepare Your File
1. Download `faculty_slot_booking.html` and rename it to **`index.html`** so GitHub Pages serves it automatically as your homepage.
2. *(Optional — Cross-Device Sync)* To ensure bookings submitted on **students' phones and laptops** sync automatically to your Google Sheet, open `index.html` and paste your deployed Google Apps Script Web App URL into `SHEETS_URL`:
   ```javascript
   state.sheetsWebAppUrl = localStorage.getItem(STORAGE_KEYS.SHEETS_URL) || 'https://script.google.com/macros/s/YOUR_SCRIPT_ID/exec';
   ```

### 2. Upload to GitHub
* **Via Browser:** Create a new **Public** repository on GitHub (e.g., `faculty-office-hours`), click **uploading an existing file**, drop in `index.html` and `README.md`, and click **Commit changes**.
* **Via Git CLI:**
  ```bash
  git init
  git add index.html README.md
  git commit -m "Initial commit: Faculty consultation slot booking portal"
  git branch -M main
  git remote add origin https://github.com/YOUR-USERNAME/faculty-office-hours.git
  git push -u origin main
  ```

### 3. Publish Live with GitHub Pages
1. Open your repository on GitHub and navigate to **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose the **`main`** branch and **`/ (root)`** folder, then click **Save**.
4. After 1–2 minutes, your live booking portal will be available at:
   ```text
   https://YOUR-USERNAME.github.io/faculty-office-hours/
   ```

---

## Google Sheets 13-Column Schema

When connected to Google Sheets, every booking is logged and updated in real time using the following exact column headers:

| # | Column Header | Example Value |
| :--- | :--- | :--- |
| 1 | `Booking_ID` | `FC-4812` |
| 2 | `Booking_Date` | `2026-11-29` |
| 3 | `Day_of_Week` | `Sunday` |
| 4 | `Time_Slot` | `10:00 AM - 10:20 AM` |
| 5 | `Semester` | `Fall 2026` |
| 6 | `Course_Code` | `DSA 305` |
| 7 | `Course_Title` | `Data Structures & Algorithms` |
| 8 | `Student_Name` | `Tanvir Ahmed` |
| 9 | `Student_ID` | `2022-3-60-118` |
| 10 | `Student_Email` | `tanvir.ahmed@university.edu` |
| 11 | `Meeting_Mode` | `In-Person` |
| 12 | `Topic_Notes` | `AVL Tree rotation edge cases in Lab Assignment 4` |
| 13 | `Status` | `Confirmed` / `Completed` / `Cancelled` |

---

## Default Faculty Credentials

Use these default credentials to sign into the **Faculty Portal** tab (you can update them anytime under **Customize Office Hours → Tab C: Faculty Account & Password**):

* **Faculty Email:** `m.hasan@university.edu` *(or Faculty ID: `FAC-2041`)*
* **Password:** `faculty2026`

---

## Tech Stack

* **Frontend:** Semantic HTML5, Tailwind CSS (via CDN), Vanilla ES6+ JavaScript
* **State & Persistence:** Browser `localStorage` / `sessionStorage` + Google Apps Script Web App (`fetch` POST sync)
* **Calendar Interoperability:** Client-side RFC 5545 `.ics` file generator
