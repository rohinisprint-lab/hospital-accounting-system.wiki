# Role-Based Access Control (RBAC)

The system enforces strict multi-campus isolation and role separation between managerial administrators and billing staff.

---

## 1. Roles Overview

### 👑 Administrator (`role: admin`)
* Full visibility across all hospital campus locations (Main Hospital Campus, City Diagnostic & Special Wing, South Regional Specialty Clinic).
* Access to executive financial dashboards, operating surplus calculations, and Chart.js category distribution graphs.
* Configuration access for **Cost Centers**, **Income Heads**, and **Hospital Branches**.
* User account management and role provisioning for billing clerks.
* Export capabilities for consolidated CSV financial statements and date-filtered ledgers.

### 💼 Billing Staff (`role: staff`)
* Scope-restricted access tied directly to their assigned branch location.
* Authorized to generate and issue numbered patient OPD receipts (`#REC-XXXX`).
* Authorized to log vendor and departmental expense payment vouchers.
* Restricted from viewing overall hospital profit/loss balances and cross-branch ledgers.

---

## 2. Authentication & Guard Details

* Session-based web guard with password hashing via Bcrypt.
* Middleware filters (`auth`, `admin`) protecting configuration routes and audit reports.