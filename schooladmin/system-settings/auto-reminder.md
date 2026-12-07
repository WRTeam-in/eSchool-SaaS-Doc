---
sidebar_position: 5.5
sidebar_label: Auto Reminder (Reminders)
title: Auto Reminder (Reminders & Automation) — User Guide
---

# Auto Reminder (Reminders & Automation) — User Guide

**Version:** 1.14.0  
**Where to find it:** **Settings → System settings → Reminders** (plus **Send Now** buttons on **Assignments**, **Online Exams**, **Manage Exams**, and **Manage Fees**)  
**Who can configure it:** School Admin (or any school user with permission to manage school settings)

**Reminders & Automation** helps schools reduce missed homework, exams, and late fee payments by sending timely reminders through **App Push Notifications** and **WhatsApp**. You can let the system send reminders automatically before due dates, trigger a manual batch at any time, or notify students and parents about overdue items.

---

## 1. What This Feature Does

You can manage reminders separately for four school modules:

- **Assignments** — reminds students and parents about unsubmitted assignments.
- **Online Exams** — reminds students about online exams they have not completed yet.
- **Offline Exams** — reminds students and parents about upcoming scheduled exams.
- **Fees** — reminds parents about unpaid compulsory school fees (or upcoming installments).

For each module, you can use up to three ways to send reminders:

| Option | How it starts | What items it covers | Needs Automatic switch ON? |
|---|---|---|---|
| **Automatic reminders** | Runs automatically every hour starting from **08:00 AM** in your school's local time zone | Items due **exactly** the configured number of days from today (for example, 2 days before due date) | **Yes** |
| **Send Now** | You click **Send Now** in Reminders settings or on the module's main list page | All active items due **today or in the future** (excludes already-overdue items) | **No** (uses your saved templates & channels) |
| **Overdue** *(Assignments, Online Exams, Fees)* | You click **Overdue** on the module card | Items **past their due date/time** that are still unpaid or uncompleted | **No** (uses your saved Overdue message & channels) |

---

## 2. Dependencies & What You Need Before Starting

Before reminders can go out, make sure the following dependencies are in place:

| Dependency | Why it is needed | Where to check / set up |
|---|---|---|
| **Active Subscription Features** | A reminder tab only appears if the school's plan includes that module (`Assignment Management`, `Exam Management`, or `Fees Management`). In Single School mode, all active system features are included automatically. | **Super Admin → Package / Subscriptions** (in SaaS mode) |
| **Default Session Year** | Reminders only scan assignments, exams, and fees belonging to your school's current active default session year. | [Session Year](../manage-session-years.md) settings |
| **School Time Zone** | Automatic daily timing (`08:00 AM`) and *"today"* / *"due date"* checks follow your school's local time zone. | [General Settings](./general-settings.md) |
| **App Push Notifications (for Push channel)** | Requires Firebase push notifications configured by your platform admin (or School Admin in Single School mode), and recipients must have logged into the mobile/web app so their device can receive notifications. | **Super Admin → Settings → System Settings → Notification Settings** & App Login |
| **WhatsApp Messaging (for WhatsApp channel)** | Requires **WhatsApp Messaging** in your school's plan **and** WhatsApp connected and enabled in Communication Center. Recipients must also have a valid country code and mobile number on their profile. | [WhatsApp Settings](./whatsapp.md) |
| **Exam Timetable (Offline Exams only)** | Offline Exam reminders only send once at least one exam timetable entry exists, so unscheduled draft exams are not announced early. | **Exam & performance → Offline exam → Timetable** |
| **Background Scheduler & Queue** | Automatic hourly checks and background message sending depend on your server's scheduled task runner and queue worker running normally. | Contact your hosting / system administrator if automated sends stay queued |

:::note Everything starts turned OFF by default
When updating to v1.14.0 (or adding a new school), automatic reminders are OFF for all four modules and WhatsApp reminders are OFF, so nothing is sent unexpectedly until you configure and save your preferences.
:::

---

## 3. How to Set Up & Use Reminders

### Step 1: Open Reminders & Automation

1. Sign in as **School Admin** (or an authorized school manager).
2. Go to **Settings → System settings → Reminders**.
3. Pick the tab you want to configure: **Assignments**, **Online Exams**, **Offline Exams**, or **Fees**.
   - A **green dot** next to a tab name means **Automatic reminders** is currently saved and turned ON for that module.
   - If WhatsApp is not yet included in your plan or not connected, an info notice at the top links you directly to **WhatsApp** settings.

### Step 2: Choose Timing & Delivery Channels

For each module tab:

1. **Days before the due date:** Choose between `1` and `30` days. Automatic reminders will send when an item's due date is that exact number of days away.
   - Defaults: Assignments (`2` days), Online Exams (`1` day), Offline Exams (`3` days), Fees (`3` days).
2. **Delivery channels:**
   - **App push notification:** Turn ON to send alerts to the mobile/web app. Customize **Push title** (up to 150 characters) and **Push message** (up to 1000 characters).
   - **WhatsApp message:** Turn ON to send WhatsApp alerts (only delivers when WhatsApp is connected and active). Customize **WhatsApp message** (up to 1000 characters).
3. **Automatic reminders switch:** Turn ON if you want the system to check and send reminders automatically every day.  
   *(You must enable at least one channel — App Push or WhatsApp — before you can turn Automatic reminders ON.)*
4. **Overdue message *(Assignments, Online Exams, and Fees)*:** Customize the **Overdue title** and **Overdue message** used whenever you click the **Overdue** button.
5. **Click Save:** Always save your changes before testing **Send Now** or **Overdue** — manual actions use your saved configuration. You can click **Restore defaults** at any time to load the built-in template text back into the form (then click **Save**).

### Step 3: Sending Manual Reminders Anytime

- **Send Now (upcoming & today's items):** Click **Send Now** inside the Reminders tab, or use the **Send Now** button directly at the top of the **Assignments**, **Online Exams**, **Manage Exams**, or **Manage Fees** pages. The system immediately queues reminders for all eligible upcoming items.
- **Overdue (missed / unpaid items):** Click **Overdue** on the **Assignments**, **Online Exams**, or **Fees** tab. The system checks who is currently overdue and tells you right away how many recipients were queued (or how many were skipped because they were already reminded today).

### Step 4: Monitor Today's Activity

At the bottom of each module tab, the **Today** summary card shows live delivery counts for the current day in your school's time zone:
- **Queued / Sending:** Waiting in line or currently being delivered.
- **Sent:** Handed over to Push Notifications or WhatsApp successfully.
- **Skipped:** Intentionally skipped (for example, a parent has not logged into the app yet for push, or lacks a mobile number for WhatsApp).
- **Failed:** Delivery encountered an error (the hourly job can automatically retry up to 3 times on the same day).

---

## 4. Personalizing Messages with Placeholders

Below the message boxes, clickable **placeholder chips** let you insert student, parent, and due-date details at your cursor position.

| Placeholder | What it inserts | Supported Modules | Used In |
|---|---|---|---|
| `{{school_name}}` | Your school's name | All modules | Regular & Overdue |
| `{{recipient_name}}` | Name of the person receiving the message (student or parent) | All modules | Regular & Overdue |
| `{{parent_name}}` | Same as recipient name | All modules | Regular & Overdue |
| `{{student_name}}` | Student's full name | All modules | Regular & Overdue |
| `{{item_name}}` | Name of the assignment, exam, or fee/installment | All modules | Regular & Overdue |
| `{{assignment_name}}` | Assignment title | Assignments | Regular & Overdue |
| `{{exam_name}}` | Exam title | Online & Offline Exams | Regular & Overdue |
| `{{fee_name}}` | Fee or installment label | Fees | Regular & Overdue |
| `{{subject}}` | Subject name | Assignments & Online Exams | Regular & Overdue |
| `{{due_date}}` | Due date formatted in your school's date format | All modules | Regular & Overdue |
| `{{days_left}}` | Whole days remaining until the due date | All modules | **Regular messages only** |
| `{{days_overdue}}` | Whole days past the due date | Assignments, Online Exams, Fees | **Overdue messages only** |

*(Saving is blocked if you enter an unknown placeholder, use `{{days_overdue}}` in a regular message, or use `{{days_left}}` in an overdue message.)*

---

## 5. How the System Decides Who Receives a Reminder

To avoid bothering students or parents who have already completed their work or paid their fees, each module filters recipients carefully:

- **Only active students** accepted into the school for the current **default session year** (and their active linked guardians) are included.
- **Assignments (Students & Parents):** Reminds only students who have **not submitted** the assignment yet. For elective subjects, only students enrolled in that elective are included.
- **Online Exams (Students only):** Reminds students who have **not finished** the exam yet (whether they never started or started without finishing). Note that online exam overdue checks use the exact closing date and time — if an exam closes at 10:00 AM, it becomes eligible for **Overdue** right after 10:00 AM.
- **Offline Exams (Students & Parents):** Reminds students (and their parents) in the exam's class sections once the exam has at least one timetable entry.
- **Fees (Parents only):** Reminds parents for **compulsory fees only** (optional fees are not reminded):
  - **Installment fees:** Checked installment by installment on each installment's due date. Parents who have already paid that installment, paid the full fee, or have a discount covering the entire installment are skipped.
  - **One-time compulsory fees:** Checked on the fee due date. Parents who have already paid in full or have a full compulsory/entire discount are skipped.
  - **Partial payments:** Parents with a remaining unpaid balance still receive reminders.
- **Once-per-day duplicate protection:** A student or parent will never receive the same reminder twice in the same day on the same channel (for example, if you click **Send Now** twice in one afternoon, people notified earlier that day are skipped automatically). Sending an **Overdue** notice works separately from regular upcoming reminders, so one does not block the other.
- **Independent channels:** Enabling Push reminders will **never** auto-forward them to WhatsApp on its own. WhatsApp reminders send **only** when the WhatsApp switch inside Reminders is enabled.

:::warning General Settings vs. Reminders
If you see an older **Fee reminder days** setting in **Settings → General Settings**, please note that **Reminders & Automation** does not use that field. All fee reminder timing is controlled by **Days before the due date** inside **Reminders & Automation → Fees**.
:::

---

## 6. Frequently Asked Questions & Troubleshooting

| Question / Issue | Reason & What to Do |
|---|---|
| **I see a warning that the school database has not been updated for reminders.** | Your platform needs to finish running the v1.14.0 database update for your school. Contact your Super Admin / system administrator. |
| **A module tab (like Fees or Exams) is missing from Reminders.** | That module's feature (such as `Fees Management`, `Exam Management`, or `Assignment Management`) is not enabled in the school's active package or features. |
| **I cannot turn ON Automatic reminders.** | Enable **App push notification** or **WhatsApp message** first. At least one delivery channel must be active before enabling automation. |
| **I made changes to the message text, and Send Now / Overdue tells me to save first.** | Click **Save** at the bottom of the card before clicking **Send Now** or **Overdue**, because manual sends use your saved text and channels. |
| **Automatic reminders did not send today.** | Check four things: (1) the **Automatic reminders** switch is saved ON (green dot on the tab), (2) there are items matching **exactly** your chosen `Days before the due date` in the current default session year, (3) it is at or after 08:00 AM in your school's time zone, and (4) your server's scheduler and background worker are running. |
| **The Today counter shows several Skipped messages.** | This is normal when a student or parent does not have a registered device for push notifications (they haven't opened/logged into the app) or is missing a country code / mobile number for WhatsApp. |
| **Offline Exam reminders did not send.** | Verify the exam has at least one subject scheduled in **Exam Timetable**. Exams without a timetable are intentionally held back until scheduled. |
| **Clicking Send Now a second time sent 0 messages.** | Expected behavior — recipients already notified for that item and channel earlier today are skipped to prevent duplicate spam. |
