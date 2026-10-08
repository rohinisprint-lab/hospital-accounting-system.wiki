# Core Modules & Operational Workflows

---

## 1. Patient OPD & Collection Receipting
* **Path:** `/incomes/create`
* **Workflow:**
  1. Billing staff selects the active branch campus and primary income category (e.g., *Consultation & OPD Fees*, *Diagnostic Tests*, *Pharmacy Collections*).
  2. Input patient reference details, paying party, and net receipt amount.
  3. System assigns a sequential receipt identifier (e.g., `#REC-1`, `#REC-2`) tied to the logged-in staff member.
  4. Real-time ledger balances and dashboard charts update automatically upon submission.

---

## 2. Expense Voucher Disbursements
* **Path:** `/expenses/create`
* **Workflow:**
  1. Department heads log operational outflows against predefined **Cost Centers** (e.g., *Medical Consumables*, *Utility Bills*, *Facility Maintenance*).
  2. The system verifies payment date, transaction mode (Cash, Bank Transfer, UPI), and supporting narrative.
  3. Outflows subtract from the campus operating surplus in real-time.

---

## 3. Financial Statements & Executive Reporting
* **Path:** `/reports/financial-statement`
* **Features:**
  * **Consolidated Statement:** Calculates `Total Inflow - Total Outflow = Net Operating Balance`.
  * **Campus Filtering:** View aggregate multi-branch performance or isolate a single facility.
  * **Data Export:** Generate audit-ready CSV exports for external accounting software and auditors.