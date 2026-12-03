# Training Management Lifecycle — Local Proof of Concept

## 1. Objective

Develop a functional Training Management Lifecycle (TML) application that demonstrates employee training management, registration, attendance, completion, voucher management, and workforce analytics.

The primary objective is to provide stakeholders with an interactive proof of concept to evaluate proposed functionality, user experience, and business workflows.

The application is not intended to be production-ready. Requirements and design decisions may change based on stakeholder feedback.

## 2. Technology Stack

| Component | Technology |
|---|---|
| Programming language | Python |
| User interface | Streamlit |
| Data management | Pandas DataFrames |
| Application state | Streamlit session state |
| Excel integration | OpenPyXL |
| Data visualization | Plotly |
| Development environment | Visual Studio Code |
| Version control | Git |

Use fictional demonstration data stored in pandas DataFrames.

Maintain application changes in Streamlit session state. All application changes are temporary and reset when the session is lost.

Do not introduce SQL, databases, persistent application storage, Jupyter Notebooks, or Databricks dependencies during the POC.

## 3. User Roles

Provide two distinct user experiences.

### Employee

- View a personalized training dashboard.
- Browse the training catalog.
- View upcoming training dates and available seats.
- Register for training.
- Withdraw from training.
- View training history and completion status.
- Request training and certification vouchers.
- Track voucher request status.
- Provide explanations for missed or incomplete training.

### Administrator

- View a management dashboard.
- Create and modify training courses.
- Schedule training sessions.
- Configure training capacity.
- Manage employee registrations.
- Review attendance and completion records.
- Import Excel training records.
- Identify no-shows and incomplete training.
- Review and approve voucher requests.
- Analyze workforce training.
- Export reports.

Use simulated employee and administrator identities.

Allow switching between roles within the same demonstration session without losing application state.

Enterprise authentication is outside the POC scope.

## 4. Application Navigation

### Employee Portal

- Dashboard
- Training Catalog
- Upcoming Training
- My Registrations
- Training History
- Voucher Requests
- Training Feedback

### Administrator Portal

- Management Dashboard
- Course Management
- Training Sessions
- Registration Management
- Attendance Management
- Voucher Management
- Excel Import
- Attendance Reconciliation
- Workforce Analytics

Navigation may be modified based on stakeholder feedback.

## 5. Training Management

Separate training courses from scheduled training sessions.

### Training Course

- Course ID
- Course name
- Training type
- Description
- Provider
- Category
- Associated skills
- Duration
- Delivery method
- Active status

### Training Session

- Session ID
- Course ID
- Start date
- End date
- Registration deadline
- Instructor
- Location
- Maximum capacity
- Available seats
- Session status

A course may have multiple scheduled sessions.

Prevent duplicate registrations for the same employee and session.

Prevent registrations from exceeding session capacity.

## 6. Training Lifecycle

Demonstrate the following workflow:

1. Administrator creates a course.
2. Administrator schedules a training session.
3. Employee browses available training.
4. Employee registers for a session.
5. Registration appears in the administrator portal.
6. Administrator imports or records attendance.
7. Training outcomes are determined.
8. No-shows and incomplete training are identified.
9. Employees provide explanations where applicable.
10. Workforce analytics reflect the updated records.

All changes should be reflected across employee and administrator views within the same demonstration session.

## 7. Excel Import

Provide an administrator interface to upload, preview, validate, and import Excel records into pandas DataFrames.

### Registration Roster

- Name
- Email
- Training Type
- Start Date
- End Date
- Dropped

### Attendance Roster

- Email
- Domain
- Status
- Enrolled Date
- Start Date
- End Date

### Historical Training

- Email
- Training Type
- Start Date
- End Date
- Completion Status

### Data Preparation

- Trim leading and trailing spaces from column names.
- Normalize email addresses.
- Normalize dates.
- Preserve meaningful NULL values.
- Identify duplicate records.
- Identify invalid records.
- Preview data before applying imports.
- Do not silently discard records.

## 8. Attendance Business Rules

Registration is the source of truth for identifying employees expected to attend training.

Compare imported records using:

**Email + Start Date**

Within the application, use employee and session identifiers where available.

### Use Case 1 — No Show

For each registration:

1. Check whether the email exists in attendance.
2. If it does not exist, classify the registration as a potential no-show.
3. If the email exists, check whether the Start Date matches.
4. If the Start Date does not match, classify the registration as a potential no-show.
5. If both match, proceed to the completion check.

For finalized sessions with unmatched registrations:

- Dropped = N: True No Show.
- Dropped = Y: False No Show.

Do not classify future or ongoing sessions as finalized no-shows.

### Use Case 2 — Training Completion

When Email and Start Date match:

- Attendance End Date is populated: Completed.
- Attendance End Date is NULL and the session has ended: Not Completed.
- Attendance End Date is NULL and the session is underway: In Progress.

Distinguish the scheduled registration End Date from the actual attendance End Date.

### Use Case 3 — Unfilled Seats

An attendance record with a NULL email and NULL End Date represents one unfilled seat.

Preserve these records for reconciliation and seat utilization analysis.

Do not treat NULL emails as individual employees.

### Use Case 4 — Same-Day Enrollment

Identify employees whose Enrolled Date equals their Start Date.

Track this as a separate metric.

## 9. Attendance Reconciliation

Provide an interactive reconciliation interface organized by training date, session, and email domain where available.

Compare:

- Registrations
- Attendance
- Completions
- Incomplete training
- True no-shows
- False no-shows
- Unfilled seats
- Unmatched attendance records
- Duplicate records

Display discrepancies and allow administrators to inspect the underlying records.

For example:

- Eleven identified no-shows versus seven unfilled attendance seats represents a discrepancy of four.
- Six attendance records with emails and NULL completion dates versus four matched incomplete registrations represents a discrepancy of two.

Do not force totals to match.

If multiple courses share a Start Date and attendance does not identify the course, flag ambiguous matches for review.

## 10. Voucher Management

Employees should be able to submit training or certification voucher requests.

Include:

- Employee
- Department
- Training or certification
- Provider
- Business justification
- Estimated cost
- Request date
- Expiration date
- Administrative comments
- Status

Support the following statuses:

- Pending
- Approved
- Denied
- Issued
- Redeemed
- Expired
- Cancelled

Administrators should be able to review requests and demonstrate status changes.

Use simulated voucher information only.

## 11. Workforce Analytics

Create interactive dashboards using Plotly.

Include:

- Total registrations
- Total attendance
- Total completions
- Unique trained employees
- Attendance rate
- Completion rate
- True no-show rate
- False no-shows
- Incomplete training
- In-progress training
- Unfilled seats
- Seat utilization
- Training hours
- Same-day enrollments
- Voucher requests
- Voucher utilization

Distinguish training completions from unique trained employees.

Define the denominator for calculated rates. Calculate workforce coverage only when a reliable workforce population is available.

Provide interactive charts and filters for training dates, courses, departments, providers, email domains, and training status.

## 12. Reporting

Allow administrators to export filtered records to Excel.

Preserve the original attendance comparison report containing:

1. No Shows
2. Not Completed

Provide additional management reports as appropriate for the demonstration.

Explicit Excel downloads are permitted, but exported files should not serve as persistent application storage.

## 13. User Interface

Create a professional, enterprise-style Streamlit interface.

Include:

- Sidebar navigation
- Employee and administrator views
- Dashboard KPI cards
- Interactive Plotly charts
- Searchable tables
- Filters
- Registration forms
- Voucher request forms
- Excel upload interfaces
- Import previews
- Status indicators
- Download buttons

Use realistic fictional demonstration data.

Prioritize usability and stakeholder feedback over production-level implementation.

## 14. Application Architecture

Use a lightweight architecture consisting of:

- Streamlit presentation layer
- Python business logic
- Data access functions
- Pandas DataFrames
- Streamlit session state

Keep data access functions separate from the user interface so persistent storage can be introduced later without substantially rewriting the application.

Do not introduce unnecessary architectural complexity.

## 15. Initial Project Structure

```text
training_management/
├── app.py
├── demo_data.py
├── requirements.txt
└── README.md
```

**app.py:** Streamlit interface, application workflows, business logic, and data access functions.

**demo_data.py:** Fictional employee, course, registration, attendance, and voucher data.

**requirements.txt:** Required Python packages.

**README.md:** Local installation and execution instructions.

Introduce additional modules only when necessary.

Preserve existing attendance comparison scripts and notebooks, but do not require them to run the POC.

## 16. Out of Scope

Do not implement the following during the POC:

- Jupyter Notebooks
- SQL
- SQLite
- Persistent application storage
- Enterprise authentication
- CI/CD pipelines
- Automated test suites
- Production deployment infrastructure

Basic input validation and manual demonstration checks are sufficient.

Production requirements will be addressed separately after stakeholder feedback.

## 17. Deliverables

Provide:

1. A functional local Streamlit application.
2. Complete Python source files.
3. Fictional demonstration data.
4. A requirements file.
5. A README with local execution instructions.
6. Sample Excel import templates as needed.

The application must run locally in Visual Studio Code using:

```bash
python -m streamlit run app.py
```

No external database or cloud connection should be required.

## 18. Success Criteria

The proof of concept is successful when stakeholders can:

- Navigate the employee and administrator portals.
- Register for training.
- Create and manage training sessions.
- Request and approve vouchers.
- Import Excel training records.
- Review attendance and completion outcomes.
- Investigate reconciliation discrepancies.
- Interact with workforce analytics.
- Provide meaningful feedback on functionality and design.

Stakeholder validation, rather than production readiness, determines the completion of this phase.