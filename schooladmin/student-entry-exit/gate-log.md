---
sidebar_position: 2
sidebar_label: Gate Log
title: Student Entry & Exit — Gate Log
---

# Gate Log

**Where to find it:** **Schedule & attendance → Student Entry & Exit → Gate Log**  
**Who can access it:** **School Admin**, authorized staff, and **Class Teachers** (scoped to their own assigned class sections)

The **Gate Log** provides a live daily roster of gate scans across your school so administrators and class teachers can see who has arrived, who entered late, who has not been scanned yet, and (when exit tracking is enabled) who has exited for the day.

![Student Entry & Exit Gate Log](../../static/images/schooladmin/student-entry-gate-log.png)

:::warning Gate scans are not final attendance
Gate scans do not replace or modify teacher attendance. Scans only pre-fill the class teacher's attendance register before submission; the class teacher's saved attendance is always the final record.
:::

---

## 1. Summary KPI Cards

At the top of **Gate Log**, live summary cards reflect the selected date and class filter:

| Card | What It Shows |
|---|---|
| **Total students** | Total active students in the selected scope for the current session year |
| **Entered** | Students who have an entry scan recorded for the selected date |
| **Late** | Students whose first arrival scan occurred after their school or shift start time plus grace minutes |
| **Not scanned** | Active students with no gate entry scan on the selected date |
| **Exited** *(when Record Exit is ON)* | Students who have an exit scan recorded |
| **Not exited** *(when Record Exit is ON)* | Students who scanned in at the gate and have not scanned out yet |

Use the **Entry & Exit Reports** button in the top-right corner to jump straight to [Reports](./reports.md).

---

## 2. Filtering, Columns & Exports

### Filters & Toolbar
- **Class section:** View **All Classes** or filter to a specific class section.
- **Date:** Pick any date within the active retention window (last 1 month).
- **Status:** Filter by scan status (for example, *All*, *Entered*, *Late*, *Not scanned*, *Exited*, *Not exited*).
- **Search & Table Tools:** Search by student name, roll number, or admission number, refresh live counts, toggle visible columns, or export the table.

### Table Columns
Displays **one row per active student**:
- **NO.** — Row index
- **ROLL NUMBER** — Student roll number
- **ADMISSION NUMBER** — Student admission number
- **NAME** — Student name
- **CLASS SECTION** — Assigned class and section
- **GATE ENTRY** — Entry scan time (and whether it was *Late* or *Manual*)
- **GATE EXIT** — Exit scan time *(shown when **Record Exit** is enabled in [Settings](./settings.md))*
- **STATUS** — Current gate status badge (such as *Not scanned*, *Entered*, *Late*, *Exited*)
- **ALL SCANS** — Full scan timeline for students with multiple scans in a day

---

## 3. Data Retention (1-Month Automatic Cleanup)

- **Raw gate scan logs are deleted automatically after 1 month** by a monthly cleanup job running on the 1st of each month.
- **Submitted teacher attendance and printed student QR codes are never deleted** by this cleanup.
- The Gate Log date picker displays a notice when older records have been cleared, and dates earlier than the earliest stored scan cannot be selected.

---

## Related Guides
- [Student Entry & Exit Settings](./settings.md) — Enable gate scanning, grace minutes, exit recording, and parent notifications.
- [Entry & Exit Reports](./reports.md) — Inspect **Mismatch**, **Late entry**, and **Not exited** reports.
