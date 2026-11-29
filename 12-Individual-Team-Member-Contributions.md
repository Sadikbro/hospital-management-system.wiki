# 12. Individual Team Member Contributions

The team has four members. Each member owned one module of three features end to end: requirements, use case narratives, design, code, tests and documentation for those features. Shared work was split as shown below.

> Team: write each member's name and ID, and adjust the shared tasks so they match what each person really did.

| Member | Name and ID | Module and features |
| --- | --- | --- |
| Member 1 | [Hasibur rahaman shanto, 2110687] | Patient and Doctor Management: F-01 Login and Authentication, F-02 Patient Registration and Profile, F-03 Doctor Management |
| Member 2 | [Md sadaf shahriar, 2130276] | Appointment Management: F-04 View Doctor Availability, F-05 Book and Reschedule, F-06 Cancel and Manage Appointments |
| Member 3 | [Sumaya binte sadia, 2220179] | Doctor and Medical Records: F-07 View Appointment Schedule, F-08 Record Patient Diagnosis, F-09 Create Prescription |
| Member 4 | [Md abdus sadik,2331302] | Laboratory and Billing: F-10 Request Laboratory Tests, F-11 Manage Laboratory Test Results, F-12 Generate Bills and Process Payments |

## 12.1 Contributions by member

### Member 1: Patient and Doctor Management

- Requirements: FR-01 to FR-03 in the SRS; use case narratives UC-01 to UC-03.
- Design: User, Patient, Doctor and DoctorAvailability schemas; login with JWT and role-based route protection.
- Coding: login, password reset, role-based menus, patient registration and search, doctor profile and availability screens.
- Testing: unit tests for login lockout, duplicate patient check and availability validation.
- Documentation and tools: [e.g. set up the GitHub repository and branch rules; wrote the Git section].

### Member 2: Appointment Management

- Requirements: FR-04 to FR-06; narratives UC-04 to UC-06.
- Design: Appointment schema and the Appointment state diagram.
- Coding: free-slot calculation, booking, rescheduling, cancellation, double-booking prevention.
- Testing: unit tests for slot calculation, reschedule time limit and status transitions.
- Documentation and tools: [e.g. managed the Trello board; wrote the Trello and Discord section].

### Member 3: Doctor and Medical Records

- Requirements: FR-07 to FR-09 in detail; narratives UC-07 to UC-09; compiled the full SRS.
- Design: Diagnosis, Prescription and AuditLog schemas (with embedded vital signs and prescription items); use case diagram; DFD Level 0.
- Coding: doctor schedule, diagnosis form with vital sign validation and 24-hour edit rule, prescription form with allergy warning and PDF output.
- Testing: unit tests TC-01 to TC-13 in Section 11.
- Documentation and tools: [e.g. JSDoc setup and Section 6; final report formatting].

### Member 4: Laboratory and Billing

- Requirements: FR-10 to FR-12; narratives UC-10 to UC-12.
- Design: LabTest, LabTestRequest, LabTestResult, Bill and Payment schemas; Lab Test and Bill state diagrams.
- Coding: lab request from the doctor screen, technician work queue, result entry with range flags, bill generation, payments and receipts.
- Testing: unit tests for out-of-range flags, partial payments and bill status.
- Documentation and tools: [e.g. ESLint and SonarLint/SonarCloud setup and the code review findings; Nielsen evaluation].

## 12.2 Contribution matrix

R = responsible (did most of the work), C = contributed, Rv = reviewed.

| Activity | Member 1 | Member 2 | Member 3 | Member 4 |
| --- | --- | --- | --- | --- |
| Requirements analysis | C | C | R | C |
| SRS writing | C | C | R | C |
| UML use case diagram and narratives | C | C | R | C |
| State diagrams | Rv | R | Rv | R |
| DFD Level 0 | Rv | C | R | Rv |
| Architecture and project setup (MERN) | R | C | C | C |
| UI design | C | R | C | C |
| Coding (own module) | R | R | R | R |
| Unit testing (own module) | R | R | R | R |
| Code review (pull requests) | C | C | C | R |
| JSDoc documentation | C | C | R | C |
| Trello and Discord management | C | R | C | C |
| Git repository and wiki | R | C | C | C |
| Final report | C | C | R | C |

**[Insert screenshot 12.1 (optional): GitHub Contributors graph or Trello board filtered by member as supporting evidence]**
