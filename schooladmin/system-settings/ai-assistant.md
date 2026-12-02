---
sidebar_position: 5
sidebar_label: AI Assistant
title: AI Assistant — User Guide
---

# AI Assistant — User Guide

**Version:** 1.14.0  
**Where to find it:**  
- **Setup & Usage:** **Settings → System settings → AI Assistant** (plus a quick setup card on the **School Admin Dashboard** before setup)  
- **Using the Assistant:** Floating **Ask AI Assistant** button in the bottom-right corner on every School Admin page  
**Who can use it:** **School Admin** (requires school settings permission to connect API keys and configure limits)

The **AI Assistant** lets your School Admin ask everyday, plain-language questions about your school right from a floating panel on any admin page — such as *"Who is absent today in Grade 5?"*, *"Which students have overdue fees this month?"*, or *"How do I publish exam results?"*

---

## 1. How This Feature Works

- **Connect your own AI account:** Each school uses its own **Google Gemini** or **OpenAI** API key, selects its preferred model, and sets its own daily question limit and on/off switch.
- **Looks up real school data safely:** When you ask a question, the system automatically chooses the right read-only lookups for your school (for the active session year and your school's local time zone) and lets your configured AI model write a clear, readable summary — including direct page links where helpful.
- **Strictly read-only:** The AI Assistant can **only read** school records or explain **how to** perform actions step by step. It can never create, edit, approve, or delete students, fees, attendance, or settings.
- **Adapts to your school's active modules:** Only topics belonging to features enabled in your school's plan (or active system features in Single School mode) are shown and searchable.

---

## 2. Dependencies & What You Need Before Starting

| Dependency | Why it is needed | Where to check / set up |
|---|---|---|
| **AI Assistant Plan Feature** | The **AI Assistant** feature must be active in your school's subscription package/add-ons (in SaaS mode) or active in system features (in Single School mode). | **Super Admin → Package / Subscriptions** (in SaaS mode) |
| **School Admin Role** | Only users signed in as **School Admin** can open and ask questions in the AI Assistant panel. Configuring API keys requires school settings management permission. | **Personnel management → Staff Management** |
| **Google Gemini or OpenAI API Key** | Each school brings its own API key from Google AI Studio (Gemini) or OpenAI. Questions consume credit/quota directly on your own provider account. | Provider portal (**Pricing** and **How to get an API key** links are inside **AI Assistant** settings) |
| **Active Module Features** | Specific question topics depend on the corresponding modules being active (for instance, Transport requires `Transportation Module`; Student Gate scan questions appear only when `Attendance Management` is active **and** `Student Entry & Exit` is turned on). | **School Plan / Module Settings** |
| **Database Update & Scheduled Cleanup** | Your platform must be updated to v1.14.0 (`"The school database is not updated for AI Assistant yet"` appears if pending). Server scheduled jobs clean up usage logs monthly (kept ~1 month) and refresh model cost estimates weekly. | Contact your Super Admin / hosting administrator if database or price updates are missing |

---

## 3. Setup Guide (For School Admins)

Until configured and turned on, a setup reminder card appears on the **School Admin Dashboard** linking straight to **Settings → System settings → AI Assistant**.

![AI Assistant Settings](../../static/images/schooladmin/ai-assistant-settings.png)

### Step 1: Connect Google Gemini or OpenAI

1. Go to **Settings → System settings → AI Assistant**.
2. Pick either the **Google Gemini** card or the **OpenAI** card (each card provides **Pricing** and **How to get an API key** links).
3. Paste your API key (up to 300 characters, no spaces) into **API key** (or **Replace API key** if updating a saved key) and click **Test key**.
   - The system verifies the key and loads compatible chat models, placing recommended models first (for example `gemini-3.5-flash-lite` or `gpt-6-luna` / `gpt-5-mini`).
4. Pick a model from the **Model** dropdown and click **Save Google Gemini** or **Save OpenAI**.
   - **Automatic verification:** When saving, the assistant keeps the key and sends one small test question to check that your chosen model can look up school data. If the check fails, the key is still saved, and a warning advises choosing another model.
   - **Auto-activation:** The first provider you save is automatically set as your active provider, and **Enable AI Assistant** is switched ON.
5. **Security:** Saved API keys are encrypted on the server, never shared with mobile apps, and shown masked (first 4 and last 4 characters only). You can replace the key or click **Remove key** anytime (removing the active provider turns the assistant OFF until another provider is selected).

:::info Data Privacy Notice
Questions and the school data needed to answer them (such as student, parent, and staff names, phone numbers, emails, and leave reasons) are sent to the AI provider of your configured key. Google's free Gemini tier may use this data to improve its products, so a key with billing turned on is recommended.
:::

### Step 2: Configure Assistant Settings & Daily Cap

In the top **Enable AI Assistant** card:

- **Enable AI Assistant:** Turn ON or OFF anytime (cannot be turned ON until at least one provider has a saved key and model).
- **AI provider that answers questions:** If you connect both Google Gemini and OpenAI, use this radio toggle to switch which provider answers questions.
- **Daily question limit:** Optional limit from `1` to `1,000` questions per day for your school, or leave empty for no limit (quick buttons provide **No limit**, `100`, `300`, `500`). Every question uses your AI key's credit, and the page previews the maximum approximate monthly cost on a paid key for your selected limit.
- Click **Submit** to save your changes.

### Step 3: Monitor Usage & Estimated Monthly Cost

The **Usage** section inside the top card helps you keep track of activity and spending:

- **Daily counter & progress bar:** Shows `X of Y questions today` (in your school's local time zone) along with a visual limit bar when a daily limit is set.
- **Questions asked this month & Approximate cost this month:** Estimates spend this month using your recorded token usage and current provider paid list prices (updated weekly, with direct links to **Google Gemini prices** and **OpenAI prices**). Free keys are not charged; your provider's own bill shows the exact amount. *(If price data is older than 30 days or a newly released model isn't priced yet, the card shows an informational note.)*
- **Answering with:** Displays the currently active provider and model.

---

## 4. Asking Questions with the Floating Panel

Once configured and enabled, the **Ask AI Assistant** launcher button appears at the bottom-right corner of every School Admin page:

![Ask AI Assistant Panel](../../static/images/schooladmin/ai-assistant.png)

1. **Choose a Topic or Keep `Auto`:**
   - Leave **Auto** selected under **What do you want to ask about?** to let the assistant automatically route each question to the right area (and keep context for follow-up questions). The **I pick the topic from:** strip underneath lists all active topics available for routing.
   - Or click a category chip directly (and sub-topic, if shown) to focus on a specific module.
2. **Use Examples or Autocomplete:**
   - Click any starter question on the welcome screen, or start typing in **Ask anything about your school...** to see up to **8** matching suggested questions (navigable with Up/Down arrows and Enter).
3. **Explore "Not sure what to ask? See what I can answer":**
   - Click **Not sure what to ask? See what I can answer** at the bottom of the welcome screen (or the info `(i)` icon in the header) for a searchable directory of all available topics, what data each topic can answer vs. step-by-step instructions, and clickable sample questions.
4. **Panel Controls & Session Chat History:**
   - Use the header controls to view topic info, expand/collapse the panel size, or clear the chat (trash icon).
   - Your conversation stays open while you move between admin pages in the same browser tab (keeping up to **20** Q&A exchanges). Closing the browser tab or clearing the chat resets the conversation window.

---

## 5. What Topics the Assistant Can Answer

Only topics matching your school's active features appear:

| Topic | Plan Feature Dependency | What You Can Ask About |
|---|---|---|
| **Academic management** | Always available *(Lessons require Lesson Management)* | School overview, classes, sections, streams, shifts, semesters, students, guardians, teachers, subjects, admissions, elective enrollments, promotions, multi-year student history, plus step-by-step how-to help |
| **Schedule & attendance** | Any of: Attendance, Student Leave, Holiday, or Timetable Management *(Gate scans also require Student Entry & Exit ON; Auto Timetable requires Auto Timetable Generator)* | Daily attendance, absentees, repeated/low attendance, class rankings, student gate scans & mismatches, student leave requests/summaries, holidays & working days, class/teacher timetables, workload, free substitute teachers, bell schedules, auto-timetable drafts, online classes, & how-to help |
| **Personnel management** | Any of: Staff Management, Staff Attendance, or Staff Leave Management | Staff directory, birthdays/anniversaries, roles & permissions, tasks, staff history, daily staff attendance & QR punch times, staff leave rules/requests/balances, & how-to help |
| **Institutional finance** | Fees Management and/or Finance Management | Fee structures & installments, collections, dues & defaulters, per-student fee status, cheque/bank approvals, payments, optional fees, fee discounts/relief, income vs. expenses, payroll & salary structures, & how-to help |
| **Exam & performance** | Exam Management and/or Assignment Management | Offline exams, exam timetables, marks upload progress, results, student report cards, subject performance, grade scales, online exams, consolidated results, assignments & student submissions, & how-to help |
| **Transportation module** | Transportation Module | Transport overview, routes, stops, vehicles, drivers, riders, bus attendance, trip delays (> 10 min), seat requests, fee plans & renewals, vehicle expenses, & how-to help |
| **Communication & media** | Always available *(Announcements/Push require Announcement Management; Sliders/Gallery guides follow their features)* | Student diary notes (positive/negative notes & patterns), announcements, recent push notifications (~1 month), plus how-to guides for sliders, gallery, and chat |
| **Certificate & ID card** | ID Card - Certificate Generation | **How-to guide only** — step-by-step help for templates, issuing/revoking certificates, and generating student or staff ID cards |
| **Settings** | Always available *(Website & WhatsApp guides follow those features)* | **How-to guide only** — step-by-step help for school website, WhatsApp, reminders, session year, profile, and general settings |

---

## 6. Built-In Usage Limits & Behavior

To keep responses fast, accurate, and safe from runaway AI bills:

- **Question length:** Questions must be between **3** and **500** characters.
- **Burst protection:** Up to **10** questions per minute per admin user.
- **School daily cap:** Optional school-wide cap of up to **1,000** questions per day (counted in your school's local time zone).
- **Large list & date caps:** Results show up to **50** rows per list and cover up to **400** days in a single query.
- **Response timeout:** Each question has a **45-second** response budget (with an automatic retry if the AI provider stalls briefly).
- **Cross-topic guidance:** If you select a specific topic manually and ask about something in another module, the assistant either re-checks the right topic automatically or offers quick topic buttons.
- **Usage log retention:** Server-side question logs (used for your Today/Monthly usage counters) are kept for about **1 month** before automatic monthly cleanup.

---

## 7. Frequently Asked Questions & Troubleshooting

| Question / Issue | Reason & What to Do |
|---|---|
| **Warning:** *"The school database is not updated for AI Assistant yet."* | Your platform needs the latest v1.14.0 database update applied to your school. Ask your Super Admin / platform administrator to run the database update. |
| **The floating AI Assistant button does not appear.** | Check that (1) you are signed in as **School Admin**, (2) the **AI Assistant** feature is active in your school's plan, (3) an API key and model are saved, and (4) **Enable AI Assistant** is switched ON. |
| **Can Teachers, Parents, or Students use the AI Assistant?** | No. In v1.14.0, AI Assistant is available exclusively to **School Admin** on the web admin panel. |
| **Can the AI Assistant mark attendance, send fees, or edit records if I ask it to?** | No. It is strictly read-only. If you ask how to perform an action, it responds with step-by-step instructions and direct links to the right screen. |
| **Warning:** *"The saved key can no longer be read. Please enter it again."* | Your server's encryption key changed since the API key was saved. Paste and save your API key again in **AI Assistant** settings. |
| **Message:** *"Key saved, but the test question did not pass."* | Your key saved, but the selected model did not pass the live lookup check. Pick one of the recommended models from the dropdown and save again. |
| **Errors mentioning invalid API key, billing, or quota exhausted.** | Google AI Studio or OpenAI rejected your key or your account reached its billing/rate quota. Verify your key, billing method, and limits directly in your AI provider dashboard. |
| **Message says *"Too many questions"* or daily limit reached.** | Wait one minute if you sent more than 10 questions within 60 seconds, or raise/clear your school's **Daily question limit** in **AI Assistant** settings. |
| **Assistant timed out before answering.** | The AI provider took longer than 45 seconds. Try asking a more focused question or switching to a faster recommended model (such as `gemini-3.5-flash-lite` or `gpt-6-luna`). |
| **My chat messages disappeared after closing the browser tab.** | Expected behavior — chat history stays only for the active browser tab session. |
