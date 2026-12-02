---
sidebar_position: 1
sidebar_label: Settings
title: Student Entry & Exit — Settings & User Guide
---

# Student Entry & Exit — Settings & User Guide

**Version:** 1.14.0  
**Where to find it:**  
- **Schedule & attendance → Student Entry & Exit → Settings**  
- **Schedule & attendance → Student Entry & Exit → Gate Log** ([Gate Log Guide](./gate-log.md))  
- **Schedule & attendance → Student Entry & Exit → Reports** ([Entry & Exit Reports Guide](./reports.md))  
- **Certificate & ID card → ID Card Settings** (QR layout & size; also linked via the **ID card settings** button in Settings)  
- **Academic management → Students → Student Details** (**Regenerate QR** for lost/damaged cards)

**Student Entry & Exit** adds a unique QR code to every student's ID card so gate staff can scan students when they arrive at school (and optionally when they leave). Parents can receive instant arrival/departure alerts, and class teachers see gate scans pre-filled on their attendance register.

---

## 1. How This Feature Works

:::warning Gate scans are not final attendance
Scanning a student's ID card records when they passed through the gate and **pre-fills** the class teacher's attendance screen. The class teacher always reviews and confirms the final attendance — and if a teacher has already saved attendance for that day, gate scans will never overwrite it.
:::

### Typical Daily Flow

1. **Setup (School Admin):** Turn on **Student Entry & Exit**, set grace minutes and school/shift timings, and choose where the QR prints on Student ID Cards.
2. **Print ID Cards:** Each student automatically gets their own unique QR code printed on the front or back of their ID card.
3. **Gate Scanning (Staff / Teacher / Helper):** Using the Staff mobile app at the gate, authorized staff scan each student's ID card (or manually check in students who forgot their card).
4. **Parent Alerts (Optional):** Parents receive an immediate mobile app push notification (and WhatsApp alert, if enabled) showing arrival time — and departure time if exit scanning is turned on.
5. **Pre-Filled Attendance (Class Teacher):** When taking attendance on the web panel or Teacher app, students who scanned in are pre-filled as **Present** (with *Entered*, *Late*, or *Manual* time badges), students on approved leave show **Leave**, and students with no gate scan show **Absent**.
6. **Review & Reports:** Admins and class teachers monitor live gate status in [Gate Log](./gate-log.md) and check **Mismatch**, **Late entry**, and **Not exited** tabs in [Reports](./reports.md). Parents can check weekly Monday–Sunday gate history in the Parent App.

---

## 2. Dependencies & What You Need Before Starting

| Dependency | Why it is needed | Where to check / set up |
|---|---|---|
| **Attendance Management Plan Feature** | The **Attendance Management** feature must be active in your school's subscription package (or active system features in Single School mode). Without it, Student Entry & Exit menus and ID card QR options do not appear. | **Super Admin → Package / Subscriptions** (in SaaS mode) |
| **School Start / End Time or Class Shifts** | Needed so the system knows when school starts (to detect **Late entry** after grace minutes) and when school ends (to stop late entry scans or tag **Early exit**). Classes assigned an active **Shift** use their shift's hours; all other classes use your school day timing. | **Student Entry & Exit → Settings**, [Timetable Setup](../timetable/timetable-setup.md), or [Shift](../academics/shift.md) |
| **Working Days & Holidays** | Gate scans are blocked automatically on non-working days and school holidays. | **Timetable Setup (Working Days)** & [Holiday List](../holiday-list.md) |
| **Staff Roles & Permissions** | **School Admin**, **Teacher**, and **Helper** have gate-scanning permission by default (**Driver** does not). Only users with Settings permission can change settings; **Class Teachers** can also view Gate Log and Reports for their own assigned class sections. Regenerating QR cards requires student edit permission. | **Personnel management → Staff Management → Role & Permission** |
| **Parent Notifications (Optional)** | App notifications require parents to be logged into the **Parent App**. **WhatsApp** alerts require the **WhatsApp Messaging** plan feature and WhatsApp connected in Communication Center *(WhatsApp messages carry normal messaging costs)*. | [WhatsApp Settings](../system-settings/whatsapp.md) |
| **Student ID Cards Printed** | ID cards need QR printing set to **Back side** or **Front side** in Student ID Card settings and distributed to students. | [ID Card Settings](../certificate-idcard/id-card-settings.md) |
| **Database Update & Monthly Cleanup** | Requires the v1.14.0 school database update and active scheduled server jobs so raw gate scans older than **1 month** are cleaned up automatically. | Contact your Super Admin / platform administrator if missing |

---

## 3. Setup Guide (For School Admins)

### Step 1: Configure Student Entry & Exit Settings

Go to **Schedule & attendance → Student Entry & Exit → Settings**:

![Student Entry & Exit Settings](../../static/images/schooladmin/student-entry-settings.png)

1. **Enable Student Entry & Exit:** Switch ON to activate gate scanning and attendance pre-fill.  
   *(When you enable this for the first time and ID card QR placement is not chosen yet, the system automatically sets ID card QR placement to **Back side**.)*
2. **Timing — Grace minutes (`0–60`, default `5`):** Number of minutes allowed after school/shift start time before a student's **first** arrival scan of the day is marked **Late entry**.
3. **Timings in use:** Displays your default **School day** timing (from Timetable Setup) and each active class shift (with its class count), each with a quick **Edit** button. If school timing is not set yet, enter **School start time** and **School end time** here (this automatically saves into **Timetable Setup** as well). All classes without a specific shift use the school day timing.
4. **Record Exit:** Switch ON if you want gate staff to scan students when leaving school too (OFF by default). Turning this ON also enables:
   - Exit scanning in the mobile app
   - The **Notify parent on exit** toggle
   - **Exited** and **Not exited** cards/columns in [Gate Log](./gate-log.md)
   - The **Not exited** report tab in [Reports](./reports.md)
5. **Parent Notifications:** Choose whether to enable **Notify parent on entry** (ON by default) and **Notify parent on exit** (ON by default when **Record Exit** is enabled). Both send to the Parent App, plus WhatsApp if enabled in Communication Center *(WhatsApp messages have a cost)*.
6. Use the **ID card settings** button in the bottom notice banner to jump straight to ID Card QR placement, and click **Submit** to save your settings.

### Step 2: Place the QR Code on Student ID Cards

Go to **Certificate & ID card → ID Card Settings** (or click **ID card settings** in Student Entry & Exit Settings). In the **Entry & Exit QR code** section:

- **Off:** Do not print a gate QR code on student ID cards.
- **Back side:** Adds a clean back page after every card for double-sided printing, showing *"Scan at the school gate"* and *"If found, please return to the school."*
- **Front side:** Places the QR code right on the front of the ID card. Choose:
  - **Position on the front:** *Next to photo*, *Top-left corner*, *Top-right corner*, *Bottom-left corner*, *Bottom center*, or *Bottom-right corner*. *(Check the live preview carefully so corners don't cover text; if you have a signature and pick Bottom-right corner, the signature moves to the left automatically.)*
  - **QR size:** *Small* (14 mm), *Medium* (18 mm), or *Large* (24 mm) — larger codes scan faster at the gate.

:::tip Existing printed cards stay valid
Changing the card layout position or QR size later does not invalidate cards you already printed — old cards only stop working if you specifically regenerate a student's QR code.
:::

### Step 3: Replacing a Lost or Damaged ID Card

QR codes are generated automatically for existing students during the update and whenever a new student is added.

If a student loses or damages their ID card:
1. Open **Academic management → Students → Student Details**.
2. Click the action menu on the student's row and choose **Regenerate QR** (available for active students while Student Entry & Exit is turned on).
3. Confirm the prompt.
4. **Print a new ID card** for that student. The lost/damaged card stops working **immediately** at the gate (*"Card blocked. A new card was issued for this student."*).

---

## 4. Gate Scanning & Teacher Attendance Pre-Fill

### Gate Scanning & Manual Check-In (Staff Mobile App)

Authorized staff (**School Admin**, **Teacher**, **Helper**) scan student ID cards at the gate:

- **Automatic checks on every scan:** The server verifies the card belongs to an active student of **your school**, that the card has not been blocked/replaced, and that today is a regular working day (not a holiday or weekend).
- **Entry rules:**
  - Cannot scan Entry after school end time (*"School is over for today."*).
  - Scanning Entry twice without an Exit shows *"Already entered at [time]"* (and after school end time prompts to switch to Exit).
  - Only the student's **first** Entry of the day can be tagged **Late entry** (if scanned past start time + grace minutes). If a student leaves mid-day and comes back later, re-entry is not marked late.
- **Exit rules *(when Record Exit is ON)*:**
  - Leaving before school end time is tagged **Early exit**.
  - Scanning Exit twice shows *"Already exited at [time]"*.
  - Exiting without an earlier Entry scan is allowed and noted as having no entry record.
- **Forgot ID Card? (Manual Check-In):** Staff can search active students in the current session year by **name** or **admission number** (enter at least 2 characters, up to 20 results shown) and mark an Entry or Exit manually without a card.
- **Retry protection:** Weak network retries never create duplicate entries or duplicate parent notifications for the same scan.

#### Common Gate Scan Messages Explained

| Message Shown on Scanner | What It Means |
|---|---|
| *"Student Entry & Exit is not turned on for this school."* | Feature is switched OFF in Settings or `Attendance Management` is missing from the plan. |
| *"You do not have permission to scan student ID cards."* | User's role does not have gate-scanning permission (for example, Driver role by default). |
| *"This is not a student ID card."* | The scanned QR code is not a valid student ID QR code. |
| *"Not a student of this school."* | The QR card belongs to another school. |
| *"Card blocked. A new card was issued for this student."* | An older replaced card was scanned — ask the student for their newly printed card. |
| *"Student inactive."* / *"Student not found."* | Student account is deactivated or not found. |
| *"Today is a holiday."* | Today is marked as a Holiday or is not a working day in Timetable Setup. |
| *"School timing is not set. Please set it in Student Entry & Exit settings."* | No active class shift or school start/end time is configured. |
| *"School is over for today."* | An Entry scan was attempted after school end time. |
| *"Exit scan is turned off for this school."* | **Record Exit** is turned OFF in Settings. |
| *"Already entered at [time]"* / *"Already exited at [time]"* | Duplicate consecutive Entry or Exit scan warning. |

### Teacher Attendance Pre-Fill (Web & Teacher App)

When a class teacher opens [Student Attendance](../attendance/student-attendance.md) for a date that has **no saved attendance yet**:
- Students with a gate Entry are pre-filled as **Present**, showing a badge: **Entered [time]**, **Late [time]**, or **Manual [time]**.
- Students with **no gate entry** are pre-filled as **Leave** if they have an approved leave, otherwise **Absent** (*No gate entry*).
- On the web panel, teachers see a reminder banner with a **Refresh gate scans** button to pull the latest gate arrivals before submitting.
- On regular school days, clicking Submit asks to confirm: *"[X] students are marked Absent because they have no gate entry. Submit attendance?"*.

### Parent App & AI Assistant

- **Parent App:** When Student Entry & Exit is active, parents get a weekly **Monday–Sunday** Gate History view showing whether each day was *Scanned* (with Late/Early tags and exact timestamps), *Not scanned*, *Holiday*, *Non-working*, or *Upcoming*, plus real-time entry/exit push and WhatsApp alerts (according to school notification toggles).
- **AI Assistant:** When Student Entry & Exit is enabled, School Admins using the [AI Assistant](../system-settings/ai-assistant.md) can also ask plain-language questions about daily gate counts, late patterns, mismatches, and student gate history.

---

## 5. Data Retention (1-Month Automatic Cleanup)

- **Raw gate scan logs are deleted automatically after 1 month** by a monthly cleanup job running on the 1st of each month.
- **Submitted teacher attendance and printed student QR codes are never deleted** by this cleanup.
- Gate Log and Report date pickers automatically show a notice with the earliest date still stored in gate logs, and older dates cannot be selected once pruned.

---

## 6. Frequently Asked Questions & Troubleshooting

| Question / Issue | Reason & What to Do |
|---|---|
| **I don't see Student Entry & Exit in the menu or ID Card QR options.** | Check that your school's active plan includes **Attendance Management**. |
| **Can gate scans automatically mark final attendance without the teacher?** | No — by design, gate scans only **pre-fill** the teacher's attendance screen. The class teacher always reviews and submits final attendance. |
| **Scanner says *"School timing is not set"* or admin can't enable the module.** | Set **School start time** and **School end time** on **Schedule & attendance → Student Entry & Exit → Settings** (or assign an active **Shift** to the class). |
| **A staff member sees *"You do not have permission to scan student ID cards."*** | By default only **School Admin**, **Teacher**, and **Helper** have scan permission. Ask your admin if another role (such as Driver or a custom role) needs scanning permission. |
| **A student's newly printed card works, or an old card suddenly shows *"Card blocked"*.** | When **Regenerate QR** is clicked, the previous card is blocked immediately for security so a lost card cannot be reused. Make sure the student is carrying the newest printed ID card. |
| **Students are not getting QR codes on generated ID cards.** | Open **Certificate & ID card → ID Card Settings** and make sure **Entry & Exit QR code** is set to **Back side** or **Front side** (not **Off**). |
| **The "Not exited" report tab and Exit toggle are missing.** | Turn ON **Record Exit** in **Schedule & attendance → Student Entry & Exit → Settings**. |
| **Older gate scan dates cannot be selected in Gate Log or Reports.** | Gate scan logs are kept for **1 month** and cleared monthly. Check regular Attendance reports for older historical attendance records. |
