---
sidebar_position: 1.5
title: Demo Schools
---

# Demo Schools (Manage Multiple Demo Schools) — User Guide

**Version:** 1.14.0  
**Where to find it:** **Schools → Demo schools** *(also reachable via **Manage demo schools** on **Schools → Manage schools**)*  
**Who can access it:** **Super Admin** (platform-level school managers)

**Demo schools** lets you create and manage multiple isolated demo school environments — each with its own database, domain, school code, subscription plan, and realistic sample data — and choose with one click which demo school opens when visitors click **Demo school** on your public landing page.

---

## 1. How This Feature Works

- **Create multiple demo schools:** You can create as many demo schools as you need (for example, one showcase for a Full Plan, one for a Starter Plan, or dedicated environments for App Store / Play Store app reviewers and sales demos).
- **Completely isolated environments:** Every demo school has its own dedicated database, school code, domain URL, admin account, teachers, students, and parents — changes in one demo school never touch another demo school or any real customer school.
- **One public demo school on the landing page:** Even when you have several demo schools, only **one** is marked as the **Currently Active Demo** at a time. That is the school opened by the **Demo school** button on your main landing page.
- **All other demo schools stay ready on Standby:** Unselected demo schools remain running as **Standby instances** with their own direct URLs and login credentials so sales reps or testers can still open them directly.
- **Instant, safe switching:** Switching the live demo school takes effect immediately on the landing page. If you only want one demo school active when starting out, the very first demo school that finishes setup automatically becomes the live landing-page demo; later demo schools start on **Standby** so your live showcase is never replaced unexpectedly.

---

## 2. Dependencies & What You Need Before Starting

| Dependency | Why it is needed | Where to check / set up |
|---|---|---|
| **SaaS Deployment Mode** | Multi-school Demo management is only available when the platform runs in **SaaS Mode**. In **Single School Mode**, Demo Schools menus and creation are disabled. | [Deployment Mode](../settings/deployment-mode.md) |
| **Platform School Permissions** | Viewing **Demo schools** requires permission to view schools; creating demo schools requires school creation permission; switching the active demo school or changing domains requires school edit permission; changing read-only **Demo Restrictions** requires System Settings permission. | **Personnel management → Role & Permission** |
| **At Least One Active Subscription Plan** | Every demo school must be assigned an active **Plan**. Sample data is generated **only for the features included in that chosen plan**. | **Packages & subscription → Package** |
| **Background Queue Worker** | Creating a demo school sets up a new database and fills sample data in the background (taking a few minutes). Your server's background queue worker must be running for setup to progress and finish. | Contact your hosting / system administrator if setup stays stuck |
| **Subdomain / Custom Domain Routing (DNS)** | Visitors opening a demo school directly via its domain need either wildcard subdomain support on your server (for default `name.yourdomain` URLs) or DNS pointing to your server (for custom domains). | Server / DNS configuration |

---

## 3. Understanding the Demo Schools Dashboard

Open **Schools → Demo schools** to see three main parts:

![Demo Schools Dashboard](../../static/images/superadmin/demo-schools.png)

### A. Status Banner & Quick Controls

At the top of the page, the banner reminds you of the **"One public demo school at a time"** rule and displays two live indicators:
- **Demo restrictions status chip (`On` or `Off`):** Shows whether demo schools are currently read-only or writable, with a **Change** link straight to **Settings → System settings → General settings → Security & Server**.
- **Public traffic badge:** Displays **Public traffic goes to 1 school** whenever an active demo school is live on the landing page.

### B. Overview Cards (Top KPIs)

1. **Currently Active Demo:** Shows the live demo school's name, **Live on landing page** status, School Code, and an **Open demo school →** link. If no demo school is active, it warns that the landing page hides the **Demo school** button until you activate one.
2. **Available Demo Schools:** Shows total demo schools and counts for **Active**, **Standby**, and **Setting up**, noting that each school runs in its own isolated database.
3. **Active Demo Health:** Displays whether the live demo school is active, its database name, connection health (**Database connected**), and assigned **Plan**.
4. **Activation Audit:** Records the exact date/time the current demo went live and which administrator activated it.

### C. Demo School Directory

Lists every demo school (with the currently active landing-page demo shown first):
- **Filters & Search:** Filter by **Plan** or **Landing page visibility** (**All**, **Active on landing page**, **Standby**), search by school name, code, domain, database name, or email, and export or customize visible columns.
- **Columns:** School Name & Details (logo, name, **ACTIVE DEMO** badge, admin email, database badge), School Code, Plan, Domain link, School Status (*Active*, *Inactive*, *Setting up %*, or *Creation Failed*), Landing Page Visibility (*Currently selected* vs. *Standby instance*), and Action buttons.

---

## 4. Step-by-Step User Guide

### Step 1: Create a Demo School

1. Click **+ Create demo school** in the top-right corner of **Schools → Demo schools** (or **Create your first demo school** if none exist yet; also available from **Schools → Manage schools**).
2. Fill in the details:
   - **School name** *(required)*: Up to 150 characters using letters, numbers, and standard punctuation.
   - **School logo** *(optional)*: JPG, JPEG, PNG, or SVG up to 2 MB. If left blank, a crest logo using the school's initials is created automatically.
   - **Plan** *(required)*: Choose any active subscription plan. Only modules enabled in this plan receive sample data.
   - **School size:**
     - **No demo data:** Sets up an empty school with only the plan and admin account.
     - **Small:** About **100** students (plus matching classes, staff, and sample records).
     - **Medium** *(default)*: About **300** students.
     - **Large:** About **600** students.
   - **Admin email** *(required)*: Must be unique across the platform.
   - **Password & Confirm password** *(required, 8–64 characters)*: Sets the login password shared across all demo accounts in that school.
3. Click **Create demo school**.
4. **Wait for background setup:** The directory automatically refreshes every few seconds while the new school shows **Setting up (%)**. Once finished, its status changes to **Active** and it becomes eligible for the landing page.

:::tip How to log into a created demo school
All generated accounts inside that demo school share the password you entered during creation:
- **School Admin:** Log in with the School Code + Admin Email (no email verification needed).
- **Teachers & Parents:** Log in with the School Code + their email shown inside that school.
- **Students:** Log in with the School Code + their generated Admission Number.
:::

---

### Step 2: Switch Which Demo School Is Live on the Landing Page

1. In the **Demo School Directory**, find the finished, active **Standby** demo school you want to feature publicly.
2. Click **Switch to active** in the **Action** column.  
   *(If a school is still setting up, failed setup, or is deactivated in Manage Schools, the Switch button is disabled — hover over it to see the exact reason.)*
3. In the **Switch active demo school** confirmation window:
   - Review the side-by-side comparison showing which school **Will become standby** and which school **Will go live on the landing page**, along with its database, domain, and plan.
   - Tick **"I understand that activating this school replaces the live demo on the landing page immediately."**
4. Click **Confirm & switch active demo**.

Visitors clicking **Demo school** on your main landing page are sent to the newly activated demo school immediately.

---

### Step 3: Open, Change Domain, or Edit a Demo School

Each ready row in the **Action** column also provides three quick icons:

- **Open demo school** *(new-tab arrow icon)*: Opens that demo school's own URL in a new browser tab — works for both the live demo and any standby demo school.
- **Change domain** *(globe icon)*: Lets you change a finished demo school's web address anytime:
  - **Default:** Enter a subdomain prefix (letters, numbers, or hyphens) served as `prefix.yourdomain`.
  - **Custom:** Enter a full custom hostname without `https://` or `www.` (for example `demo-academy.example.com`).
  - A live preview URL updates as you type. Domains already used by another school (including deleted schools) or reserved for the main platform itself cannot be reused.
- **Manage in the school list** *(gear icon)*: Jumps to **Schools → Manage schools**, where you can edit school details, change its plan/subscription, toggle its Active/Inactive status, or delete/restore the school.

:::note Deactivating or deleting the active demo school
If you **deactivate** or **delete** the currently active demo school in **Manage schools**, the landing page automatically hides the **Demo school** button rather than sending visitors to a broken site. Restoring a deleted demo school keeps it on **Standby** until you explicitly click **Switch to active**.
:::

---

### Step 4: Control Demo Restrictions (Read-Only vs. Writable)

To protect shared public demos from unwanted edits while still letting people test workflows, you can toggle **Demo Restrictions**:

1. Click **Change** next to the restriction badge at the top of **Demo schools** (or navigate to **Settings → System settings → General settings → Security & Server**).
2. Switch **Demo Restrictions** ON or OFF and save:
   - **When OFF *(default behavior shown on badge)*:** Demo schools follow their normal user role permissions — testers can freely add, edit, and delete sample data.
   - **When ON (*"Demo restrictions on: every demo school is read only"*):** **Every** demo school across your installation (active and standby, across web and mobile apps) becomes read-only for adding, editing, or deleting records, showing *"This is not allowed in the Demo Version."* on restricted changes. Essential showcase actions — logging in/out, submitting contact inquiries, submitting online exam answers, generating ID cards or certificates, switching session year, and viewing/downloading transport attendance reports — remain allowed.
   - **Customer schools are never affected** by Demo Restrictions.

---

## 5. What Sample Data Is Inside a Generated Demo School

Depending on the **Plan** and **School size** you pick, the demo builder fills realistic data cleanly without ever sending real emails, push notifications, or WhatsApp messages:

- **School & Academics:** April–March academic year opened mid-year, school logo, mediums, sections, classes, streams, subjects, electives, and holidays.
- **People:** Students, parents/guardians, teachers, accountants, office staff, drivers, and bus helpers.
- **Timetable, Lessons & Attendance:** Full Mon–Sat weekly timetable (plus auto-timetable generator rules if in-plan), lessons & topics, student/staff leaves, ~90% student attendance, staff attendance, and recent Student Entry & Exit gate scans.
- **Exams & Assignments:** Graded assignments, offline exams with timetables/marks/published results, online exams with student answers, and report cards.
- **Fees, Finance & Transport:** Installment fee plans, compulsory & optional fees, payments, expenses, income, staff salaries/payslips, bus routes, stops, vehicles, trips, bus attendance, and vehicle expenses.
- **Branding, Certificates & Website:** Student and staff ID card setups, 7 certificate templates with issued merit/bonafide certificates, gallery albums, app/website sliders, school website sections, FAQs, contact messages, and online admission applications.

*(Not pre-populated: live chat history, WhatsApp message history, profile photos, and live GPS bus tracking.)*

---

## 6. Frequently Asked Questions & Troubleshooting

| Question / Issue | Reason & What to Do |
|---|---|
| **I don't see Demo schools in the Schools menu.** | Demo schools are only available in **SaaS Mode** (`Settings → Deployment mode`). In Single School mode, this menu is intentionally hidden. |
| **The "Demo school" button does not appear on my public landing page.** | Either no demo school has finished setup yet, or the selected demo school was deactivated/deleted in **Manage schools**. Open **Schools → Demo schools** and click **Switch to active** on an active demo school. |
| **The Switch to active button is disabled.** | The school is still setting up, its setup failed, or its school status is **Inactive** in **Manage schools** (activate it first before selecting it for the landing page). |
| **A newly created demo school stays on Setting up (%) for a long time.** | Demo creation runs in the background. Make sure your server's queue worker is running (contact your hosting/system administrator if progress stays at `0%`). |
| **Error:** *"This Domain is already in use"* **when changing a demo domain.** | That subdomain or hostname is already assigned to another school (even a deleted one) or matches your main platform hostname. Pick a different name. |
| **Visitors say *"This is not allowed in the Demo Version."* when trying to edit in a demo school.** | **Demo Restrictions** is switched ON in **Settings → System settings → General settings → Security & Server**. Turn it OFF if you want testers to create or edit records freely. |
| **Some features (like Fees, Transport, or Exams) have no demo data in a demo school.** | Sample data is generated only for modules enabled in the **Plan** you selected when creating that demo school. Create a demo school with a fuller plan to showcase those modules. |
| **Does switching the active demo school reset its data?** | No. Switching only changes which existing demo school the landing page **Demo school** button points to. |
