---
sidebar_position: 3
sidebar_label: Reports
title: Student Entry & Exit — Entry & Exit Reports
---

# Entry & Exit Reports

**Where to find it:** **Schedule & attendance → Student Entry & Exit → Reports** (also reachable via the **Entry & Exit Reports** button on [Gate Log](./gate-log.md))  
**Who can access it:** **School Admin**, authorized staff, and **Class Teachers** (scoped to their own assigned class sections)

**Entry & Exit Reports** helps administrators and class teachers audit attendance discrepancies, review repeated late arrivals, and identify students who entered at the gate without a recorded exit scan.

![Entry & Exit Reports](../../static/images/schooladmin/student-entry-reports.png)

Use the **Gate Log** button in the top-right corner anytime to switch back to the daily [Gate Log](./gate-log.md).

---

## 1. Report Tabs

### 1. Mismatch
Lists students who were **scanned IN at the gate** but marked **Absent** by the class teacher on that date.
- **Columns:** `NO.`, `DATE`, `ADMISSION NUMBER`, `NAME`, `CLASS SECTION`, `GATE ENTRY`, `TEACHER MARKED`
- **Informational only:** Reviewing a mismatch never alters the class teacher's saved attendance automatically.

### 2. Late entry
Shows students who arrived past their school or shift start time plus configured grace minutes (see [Settings](./settings.md)).
- Displays how many times each student entered late within the selected date range along with the exact arrival dates and times.

### 3. Not exited *(visible only when Record Exit is ON)*
Lists students who scanned IN at the gate and have **not** been scanned OUT yet.
- For the current day, this list becomes complete once the school day ends.
- If the **Not exited** tab does not appear, enable **Record Exit** under **Schedule & attendance → Student Entry & Exit → Settings**.

---

## 2. Filters & Export Options

Each report tab provides:
- **Class section:** Select **All Classes** or a specific class section.
- **From date / To date:** Filter across any date range within the 1-month gate scan retention window.
- **Search & Table Tools:** Search records, refresh data, choose visible columns, and export reports.

---

## 3. Data Retention (1-Month Automatic Cleanup)

:::note 1-month gate scan retention
Raw gate scans are deleted automatically after **1 month** by a monthly cleanup job. The class teacher's saved attendance is **never deleted**. Older dates outside the retained scan window cannot be selected in Entry & Exit Reports; use standard Attendance reports for historical attendance records.
:::

---

## Related Guides
- [Student Entry & Exit Settings](./settings.md) — Configure grace minutes, shifts, **Record Exit**, and parent alerts.
- [Gate Log](./gate-log.md) — Monitor live daily gate scans and student counts.
