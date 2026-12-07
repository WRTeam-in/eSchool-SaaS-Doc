---
sidebar_position: 4.5
title: Deployment Mode (SaaS ↔ Single School)
---

# Deployment Mode (SaaS ↔ Single School) — User Guide

**Version:** 1.14.0  
**Where to find it:** **Settings → Deployment mode** (plus initial selection during the first-time **Setup Wizard**)  
**Who can access it:** **Super Admin** only

**Deployment Mode** lets you run eSchool either as a multi-school **SaaS platform** (for selling subscriptions to multiple schools) or as a dedicated **Single school** installation (for one school without billing screens or school codes). You can safely switch between modes — or swap which school is active — without losing any school data.

---

## 1. SaaS Mode vs. Single School Mode

| Area | SaaS Mode (**Sell to many schools**) | Single School Mode (**One dedicated school**) |
|---|---|---|
| **Schools allowed** | Unlimited active schools side by side | Only **one** school is active; any other existing schools are safely deactivated (never deleted) |
| **Packages, Add-ons & Billing** | Enabled — Super Admin manages packages, add-ons, subscriptions, invoices, taxes, and payment gateways | Completely hidden — no billing menus, no subscription fees, and no student or staff limits |
| **Feature Access** | Controlled by each school's active subscription plan and add-ons (withheld on overdue bills) | The single active school automatically gets **every active feature** on the platform |
| **Email, Push, Languages & System Updates** | Managed strictly by Super Admin | Shared with the **School Admin** so they can manage SMTP email, languages, Firebase push notifications, and system updates themselves |
| **Login & School Code** | Required — users enter their **School Code** when logging in or resetting a password | Hidden on web login and automatic in mobile apps — users log in directly without needing a School Code |
| **Public Homepage** | Platform landing page (or a school's custom domain if configured) | Active school's own website (if Website Management is active), otherwise goes straight to the Login page |
| **School Registration & Demo Schools** | Enabled (self-registration and Demo Schools work normally) | Disabled and hidden |

### What happens on first installation vs. upgrade?

- **Upgrading an existing site to v1.14.0:** Your platform stays in **SaaS Mode** automatically so existing schools, subscriptions, and logins continue working without interruption.
- **Brand-new installation:** After passing the System Health Check in the initial **Setup Wizard**, the Super Admin chooses either **SaaS** or **Single school** once. That choice locks in the wizard path (either configuring SaaS plans/settings or going straight to creating the single school). You can still change modes anytime later from **Settings → Deployment mode**.

---

## 2. Dependencies & Things to Check Before Switching

Before converting modes, keep these requirements and side effects in mind:

| Dependency / Check | Why it matters |
|---|---|
| **Super Admin account** | Only the **Super Admin** can view Deployment Mode or switch modes. Even in Single School mode, a School Admin cannot open Deployment Mode or change the active school. |
| **No pending school creation** | If a new school is currently being set up in the background, wait until creation finishes before switching to **Single School** mode. |
| **One switch at a time** | Wait if another Super Admin tab or session is already performing a mode switch. Always refresh the page if it has been open for a while. |
| **Deactivated school access** | When switching **SaaS → Single School**, any school you did not pick is marked inactive. Users of those inactive schools are automatically signed out on both web and mobile apps until that school is made active again. |
| **Subscription plans when returning to SaaS** | When switching **Single School → SaaS**, subscription billing rules take effect immediately. Make sure schools you want to stay fully functional have an active subscription package assigned. |
| **Database reachability for all schools** | Switching automatically updates roles and permissions across every installed school. If a school database is temporarily unreachable, a warning lists that school so you can re-sync later. |

---

## 3. How to Switch Modes Step by Step

![Deployment Mode Settings](../../static/images/superadmin/deployment-mode-index.png)

On **Settings → Deployment mode**, the **Current Mode** card shows your active mode and action buttons, while the **Schools** table lists all installed schools (`#`, `NAME`, `SCHOOL CODE`, `STATUS`).

### Switching from SaaS → Single School

1. Sign in as **Super Admin** and open **Settings → Deployment mode**.
2. Click **Switch to Single school**.
3. In the confirmation window under **Which school is the single school? Tick one**, choose the one installed school you want to keep active.
   - The first installed school (lowest ID) is pre-selected by default.
   - Review the live preview badges showing what happens to every school (*Stays active*, *Will be active*, *Will be deactivated*, *Stays inactive*).
   - *(If no school has been created yet, no school list is shown — the platform switches to Single School mode so you can create your single school afterward.)*
4. Tick **"I understand which schools are affected and want to switch to Single school."** and click **Switch to Single school**.

![Switch to Single School Modal](../../static/images/superadmin/switch-to-single-school.png)

**What changes immediately:**
- All SaaS menus (Packages, Add-ons, Subscriptions, Tax Settings, Demo Schools) disappear.
- School Code is removed from login screens and optional in apps.
- The active school receives all active platform features, and its **School Admin** gains access to **Email (SMTP)**, **Languages**, **Push Notifications (FCM)**, and **System Update**.
- Platform-level settings (platform branding/landing pages, privacy/terms/contact/about pages, adding/deleting schools, custom fields, and Deployment Mode) stay restricted to **Super Admin**.
- The system remembers which schools were active or inactive before the switch, so you can cleanly restore them if you return to SaaS later.

---

### Changing Which School Is Active (While Already in Single School Mode)

In Single School mode, you **cannot** toggle a school's active/inactive switch on the normal **Schools** list page. Instead:

1. Open **Settings → Deployment mode** as **Super Admin**.
2. Click **Change active school**.
3. Tick a different installed school, check the confirmation box, and submit.

**Good to know:** Swapping the active school deactivates the previous one and activates the new one, while **preserving your original SaaS active/inactive snapshot** in case you later switch back to SaaS mode.

---

### Switching from Single School → SaaS

1. Sign in as **Super Admin** and open **Settings → Deployment mode**.
2. Click **Switch to SaaS**.
3. Review the restoration plan table:
   - Schools that existed before switching to Single School mode show **Status restored** (returning to whatever active or inactive state they originally had).
   - A school created *while* in Single School mode (or without a saved previous status) is activated automatically.
4. Tick the confirmation checkbox and submit.
5. **Next step:** Visit **Schools / Subscriptions** and assign subscription packages to your schools as needed — in SaaS mode, schools without an active plan lose subscription-only features.

---

## 4. Who Manages What in Single School Mode

To keep the platform secure when sharing operational duties with a single school's **School Admin**:

- **Granted to School Admin in Single School Mode:**
  - Email (SMTP) configuration
  - Languages management
  - Push Notification (FCM) settings
  - System Update (including access even when Maintenance Mode is enabled)
- **Always Restricted to Super Admin (Never Given to School Admin or Custom Staff Roles):**
  - **Deployment Mode** switching
  - **Schools** management (creating, editing, or deleting schools)
  - **Platform Web & App Settings** (website pages, privacy policy, terms & conditions, contact us, about us, custom school fields, academy setup, guidance)
- *(Custom roles created inside the school can never be granted email, FCM, system-update, or platform permissions.)*

---

## 5. Frequently Asked Questions & Troubleshooting

| Question / Issue | Reason & What to Do |
|---|---|
| **Can a School Admin switch between SaaS and Single School mode?** | No. Deployment Mode is always exclusive to the **Super Admin**. |
| **Will switching to Single School mode delete my other schools or student data?** | No. Other schools are only marked **inactive** and remain untouched. When you switch back to **SaaS** mode, they are restored to their original state. |
| **The system says *"These schools are still being created..."* when I try to switch.** | A new school is still being provisioned in the background. Wait a moment for school creation to finish, then try switching again. |
| **I cannot turn a school on/off from the Schools list page.** | Expected in **Single School** mode — only one school can be active at a time. Use **Settings → Deployment mode → Change active school**. |
| **Cannot create a second school.** | Expected in **Single School** mode, which allows only one school. Switch to **SaaS** mode if you need multiple schools. |
| **Packages, Add-ons, and Subscriptions pages show "404 Page Not Found".** | Expected in **Single School** mode — all billing and package screens are turned off because the single school gets all active features automatically. |
| **After switching back to SaaS mode, a school is missing features like Fees or Exams.** | In **SaaS** mode, features depend on an active subscription plan. Assign or renew a subscription package for that school. |
| **Warning after switching:** *"Deployment mode saved, but the roles of these schools could not be updated..."* | One or more school databases could not be reached during the switch. Ask your administrator to re-sync permissions or run a system update once database access is restored. |
| **Message says another switch is already running or the mode already changed.** | Wait for the concurrent action to finish or refresh the **Deployment mode** page to see the latest status before submitting. |
