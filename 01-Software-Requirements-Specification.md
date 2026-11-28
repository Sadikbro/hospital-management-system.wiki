# 1. Software Requirements Specification (SRS)


## Document Control

This SRS follows the IEEE Std 830-1998 structure as revised by ISO/IEC/IEEE 29148:2018. It covers the whole Hospital Management System (HMS) and specifies the Doctor and Medical Records module (Member 3) in full detail.

| Item | Detail |
| --- | --- |
| Project | Hospital Management System (HMS) |
| Document | Software Requirements Specification (SRS) |
| Version | 1.0 (draft for submission) |
| Course | Software Engineering, team project |
| Team | 4 members (see Section 2.8) |
| Module detailed | Doctor and Medical Records (Member 3) |

### Revision History

| Version | Date | Author | Description |
| --- | --- | --- | --- |
| 1.0 | 28 Nov 2026 | Member 3 | Initial SRS for the HMS with detailed Doctor and Medical Records requirements |

### Contents

1. Introduction
2. Overall Description
3. External Interface Requirements
4. System Features (Functional Requirements)
5. Use Case Descriptions
6. Non-Functional Requirements
7. Data Requirements
8. Traceability Matrix and Appendices

## 1. Introduction

### 1.1 Purpose

This document specifies the software requirements of the Hospital Management System (HMS). It is written for the project team, the course instructor and evaluators, and anyone who will design, build or test the system. It is the agreed baseline for the UML use case diagram, use case narratives, state diagrams, DFDs and test cases.

### 1.2 Scope

The HMS is a web-based system that automates the core outpatient workflow of a hospital: user authentication, patient and doctor records, appointment booking, clinical documentation, laboratory services, and billing.

The system will:

- Authenticate users and restrict each function to authorized roles.
- Register patients and maintain patient and doctor profiles.
- Let patients and receptionists find available doctors and book, reschedule or cancel appointments.
- Let doctors view their schedule, record diagnoses and issue prescriptions.
- Let doctors request laboratory tests and laboratory staff record results.
- Generate bills, record payments and issue receipts.

Out of scope for version 1.0: inpatient admission and bed management, pharmacy stock control, insurance claims, payroll, and integration with external national health systems.

### 1.3 Definitions, Acronyms and Abbreviations

| Term | Meaning |
| --- | --- |
| HMS | Hospital Management System |
| SRS | Software Requirements Specification |
| UC | Use Case |
| FR | Functional Requirement |
| NFR | Non-Functional Requirement |
| EMR | Electronic Medical Record: the stored clinical history of a patient |
| Consultation | A completed appointment in which a doctor examines a patient |
| Diagnosis | The doctor's recorded conclusion about a patient's condition, with symptoms and findings |
| Prescription | A doctor's order for one or more medicines, each with dosage, frequency and duration |
| RBAC | Role-Based Access Control |
| Audit trail | A read-only log of who changed a record, when, and what changed |
| ICD-10 | WHO International Classification of Diseases, 10th revision (optional diagnosis coding) |
| MERN | MongoDB, Express.js, React and Node.js: the technology stack of the HMS |
| REST API | The HTTP/JSON interface between the React client and the Express server |
| ObjectId | MongoDB's unique 12-byte identifier for each document |

### 1.4 References

1. IEEE Std 830-1998, *IEEE Recommended Practice for Software Requirements Specifications*.
2. ISO/IEC/IEEE 29148:2018, *Systems and software engineering: Life cycle processes, Requirements engineering*.
3. ISO/IEC 25010:2011, *Systems and software Quality Requirements and Evaluation (SQuaRE): Quality models*.
4. World Health Organization, *ICD-10 International Statistical Classification of Diseases*.
5. HMS Team Feature Distribution (team document, 29 Oct 2026).

### 1.5 Overview

Section 2 describes the product as a whole: its context, functions, users, environment and constraints. Section 3 defines the external interfaces. Section 4 lists the functional requirements for all 12 features, with the Doctor and Medical Records features (F-07 to F-09) specified in detail. Section 5 gives the use case descriptions for the Member 3 features. Section 6 states the non-functional requirements, Section 7 the data entities, and Section 8 the traceability matrix.

## 2. Overall Description

### 2.1 Product Perspective

The HMS is a new, self-contained system that replaces paper registers and spreadsheets. It is a three-tier MERN web application: a React single-page client, a Node.js/Express REST API holding the business logic, and a MongoDB database holding all records. All four modules share one patient database and one authentication service.

External entities (DFD Level 0): Patient, Receptionist, Doctor, Laboratory Technician, Cashier, Administrator, and an optional e-mail/SMS gateway for notifications.

### 2.2 Product Functions

The HMS provides 12 features grouped into four modules.

| ID | Feature | Module |
| --- | --- | --- |
| F-01 | User Login and Authentication | Patient and Doctor Management |
| F-02 | Patient Registration and Profile Management | Patient and Doctor Management |
| F-03 | Doctor Management | Patient and Doctor Management |
| F-04 | View Doctor Availability | Appointment Management |
| F-05 | Book and Reschedule Appointments | Appointment Management |
| F-06 | Cancel and Manage Appointments | Appointment Management |
| F-07 | View Appointment Schedule | Doctor and Medical Records |
| F-08 | Record Patient Diagnosis | Doctor and Medical Records |
| F-09 | Create Prescription | Doctor and Medical Records |
| F-10 | Request Laboratory Tests | Laboratory and Billing |
| F-11 | Manage Laboratory Test Results | Laboratory and Billing |
| F-12 | Generate Bills and Process Payments | Laboratory and Billing |

### 2.3 User Classes and Characteristics

| User class | Main tasks | Technical skill | Frequency |
| --- | --- | --- | --- |
| Doctor | View schedule, record diagnoses, prescribe, request lab tests, view results | Basic computer use | Many times daily |
| Receptionist | Register patients, book and manage appointments | Basic computer use | Continuous during working hours |
| Patient | View doctor availability, book, reschedule or cancel own appointments | Varies; may be a first-time user | Occasional |
| Laboratory Technician | Receive test requests, record and update results | Basic computer use | Daily |
| Cashier | Generate bills, record payments, issue receipts | Basic computer use | Daily |
| Administrator | Manage user accounts, roles and doctor profiles | Good IT skills | Weekly or as needed |

### 2.4 Operating Environment

- Client: any current desktop browser (Chrome, Edge, Firefox, Safari), screen width 1280 px or more; patient pages also usable on mobile browsers.
- Server: Linux or Windows server running Node.js 20 LTS with Express.js.
- Database: MongoDB 7 (local server or MongoDB Atlas), accessed through Mongoose.
- Network: hospital LAN for staff; HTTPS over the internet for patients.

### 2.5 Design and Implementation Constraints

- All traffic shall use HTTPS (TLS 1.2 or higher).
- Passwords shall be stored only as salted hashes (for example bcrypt).
- Access shall be controlled by role (RBAC), configured by the Administrator.
- The system shall follow the hospital's policies on confidentiality and retention of medical records.
- The interface language is English.
- Development follows the course timeline and uses only free or open-source tools.

### 2.6 User Documentation

The team will provide a short user guide per role and on-screen help text on each data-entry form.

### 2.7 Assumptions and Dependencies

- Every user has a valid account created by the Administrator (patients may self-register if enabled).
- A patient must be registered (F-02) before an appointment, diagnosis, prescription or lab request can be linked to them.
- Doctor profiles and availability (F-03) exist before appointments can be booked.
- The Laboratory module offers a maintained catalogue of available tests.
- The hospital provides the server, network and printers.

### 2.8 Team Responsibility Matrix

The team has four members, each owning three features.

| Member | Module | Features |
| --- | --- | --- |
| Member 1 | Patient and Doctor Management (foundation) | F-01, F-02, F-03 |
| Member 2 | Appointment Management (booking workflow) | F-04, F-05, F-06 |
| Member 3 | Doctor and Medical Records (clinical workflow) | F-07, F-08, F-09 |
| Member 4 | Laboratory and Billing (service completion) | F-10, F-11, F-12 |

## 3. External Interface Requirements

### 3.1 User Interfaces

- UI-01: Each role shall see a dashboard showing only the menus it is authorized to use.
- UI-02: Forms shall mark mandatory fields, validate input before submission, and show errors next to the field concerned.
- UI-03: The Doctor dashboard shall open on today's appointment list, with one-click access to the patient's record, diagnosis form, prescription form and lab request form.
- UI-04: Lists shall support search, filtering and pagination (20 rows per page by default).
- UI-05: Prescriptions, lab requests, bills and receipts shall have a printable A4 layout with hospital header.
- UI-06: Success and error messages shall be shown for every save, update or cancel action.

### 3.2 Hardware Interfaces

- HI-01: The system shall print to any network or USB printer available to the browser.
- HI-02: No special medical devices are interfaced in version 1.0.

### 3.3 Software Interfaces

- SI-01: MongoDB 7 accessed through the Mongoose ODM from the Express server.
- SI-02: Optional e-mail/SMS gateway for appointment confirmations and reminders.
- SI-03: PDF generation library for prescriptions, lab reports, bills and receipts.

### 3.4 Communication Interfaces

- CI-01: Client and server shall communicate over HTTPS using HTTP/1.1 or later.
- CI-02: Internal module calls (for example Doctor module to Laboratory module) shall use the application's internal service/API layer, exchanging JSON.

## 4. System Features (Functional Requirements)

Each requirement uses "shall" for mandatory behaviour and has a unique ID of the form FR-\<feature>.\<number>. Priority: H = High (must have), M = Medium (should have), L = Low (could have).

### 4.1 Module A: Patient and Doctor Management (Member 1)

**F-01 User Login and Authentication.** Priority: H.

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01.1 | The system shall authenticate users by username (or e-mail) and password. | H |
| FR-01.2 | The system shall direct each user to the dashboard for their role after login. | H |
| FR-01.3 | The system shall lock an account for 15 minutes after 5 consecutive failed login attempts. | H |
| FR-01.4 | The system shall end a session after 15 minutes of inactivity. | M |
| FR-01.5 | The system shall let users reset a forgotten password through a time-limited link. | M |
| FR-01.6 | The system shall let the Administrator create, deactivate and assign roles to user accounts. | H |

**F-02 Patient Registration and Profile Management.** Priority: H.

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-02.1 | The system shall register a patient with name, date of birth, gender, contact number, address and emergency contact. | H |
| FR-02.2 | The system shall assign each patient a unique Patient ID. | H |
| FR-02.3 | The system shall warn of a possible duplicate when name, date of birth and phone match an existing patient. | M |
| FR-02.4 | The system shall let authorized staff search, view and update patient profiles. | H |
| FR-02.5 | The system shall record allergies and blood group in the patient profile. | M |

**F-03 Doctor Management.** Priority: H.

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-03.1 | The system shall let the Administrator add, edit and deactivate doctor profiles (name, specialization, department, qualification, contact). | H |
| FR-03.2 | The system shall store each doctor's weekly availability (days, start and end time, slot length). | H |
| FR-03.3 | The system shall link each doctor profile to one user account with the Doctor role. | H |

### 4.2 Module B: Appointment Management (Member 2)

**F-04 View Doctor Availability.** Priority: H.

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-04.1 | The system shall list doctors filtered by specialization, department or name. | H |
| FR-04.2 | The system shall show free time slots for a selected doctor and date. | H |
| FR-04.3 | The system shall hide slots that are booked, past, or outside the doctor's availability. | H |

**F-05 Book and Reschedule Appointments.** Priority: H.

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-05.1 | The system shall let a patient or receptionist book a free slot for a registered patient. | H |
| FR-05.2 | The system shall prevent double-booking of the same doctor slot. | H |
| FR-05.3 | The system shall assign a unique Appointment ID with status Requested or Confirmed. | H |
| FR-05.4 | The system shall let a patient or receptionist move an appointment to another free slot, at least 2 hours before it starts. | M |
| FR-05.5 | The system shall send a confirmation when an appointment is booked or rescheduled. | L |

**F-06 Cancel and Manage Appointments.** Priority: H.

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-06.1 | The system shall let a patient or receptionist cancel an appointment and record the reason. | H |
| FR-06.2 | The system shall release a cancelled slot so it can be booked again. | H |
| FR-06.3 | The system shall track appointment status: Requested, Confirmed, Checked-in, Completed, Cancelled, No-show. | H |

### 4.3 Module C: Doctor and Medical Records (Member 3)

This module supports the clinical part of a visit: the doctor sees who is booked, examines the patient, records the diagnosis and issues a prescription. It reads from Modules A and B and its records are used by Module D.

#### 4.3.1 F-07 View Appointment Schedule

**Description.** A logged-in doctor views their own appointments for today or a chosen date range, opens an appointment to see patient details, and updates its status. Priority: High.

**Stimulus/Response.**

1. Doctor opens "My Schedule". The system shows today's appointments in time order.
2. Doctor picks a date, range or status filter. The system reloads the list.
3. Doctor selects an appointment. The system shows appointment and patient summary.
4. Doctor marks the patient as checked-in, completed or no-show. The system saves the new status.

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-07.1 | The system shall display the logged-in doctor's appointments for the current date by default, sorted by start time. | H |
| FR-07.2 | The system shall show for each appointment: Appointment ID, time, Patient ID, patient name, age, gender, visit reason and status. | H |
| FR-07.3 | The system shall let the doctor filter appointments by date, date range (up to 31 days) and status. | H |
| FR-07.4 | The system shall display a summary count of appointments by status for the selected date. | L |
| FR-07.5 | The system shall open the appointment details and the patient's profile summary (allergies, blood group) when the doctor selects an appointment. | H |
| FR-07.6 | The system shall let the doctor change an appointment's status to Checked-in, Completed or No-show. | H |
| FR-07.7 | The system shall show only the logged-in doctor's own appointments; access to another doctor's schedule shall be denied. | H |
| FR-07.8 | The system shall show the message "No appointments found" when the filter returns no records. | M |
| FR-07.9 | The system shall let the doctor start a diagnosis (F-08) directly from a Checked-in appointment. | M |

| Inputs | Processing | Outputs |
| --- | --- | --- |
| Doctor ID (from session), date or date range, status filter, selected appointment, new status | Verify Doctor role; query appointments by Doctor ID and filter; validate status transition | Appointment list, status counts, appointment and patient summary, status-updated message |

#### 4.3.2 F-08 Record Patient Diagnosis

**Description.** During or after a consultation, the doctor records the patient's symptoms, examination findings, vital signs and diagnosis, which become part of the patient's medical record. Priority: High.

**Stimulus/Response.**

1. Doctor opens a checked-in appointment or searches for a patient. The system shows the patient's medical history.
2. Doctor enters symptoms, vitals, findings and diagnosis. The system validates the entries.
3. Doctor saves. The system stores the record, links it to the patient, doctor and appointment, and logs the action.

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-08.1 | The system shall let the doctor select a patient from a checked-in appointment or by searching Patient ID or name. | H |
| FR-08.2 | The system shall display the patient's previous diagnoses, prescriptions and available lab results in reverse date order. | H |
| FR-08.3 | The system shall let the doctor enter chief complaint, symptoms, symptom duration, examination findings and diagnosis. | H |
| FR-08.4 | The system shall let the doctor record vital signs: temperature (°C), blood pressure (mmHg), pulse (bpm), weight (kg), height (cm). | M |
| FR-08.5 | The system shall let the doctor optionally select an ICD-10 code for the diagnosis. | L |
| FR-08.6 | The system shall require chief complaint and diagnosis before saving, and reject vital signs outside valid ranges. | H |
| FR-08.7 | The system shall store the diagnosis with Diagnosis ID, Patient ID, Doctor ID, Appointment ID and date-time automatically. | H |
| FR-08.8 | The system shall let the doctor add follow-up notes and a recommended follow-up date. | M |
| FR-08.9 | The system shall allow only the author doctor to edit a diagnosis, and only within 24 hours of creation; later changes shall be added as an amendment. | H |
| FR-08.10 | The system shall record every create, edit and amendment in an audit trail (user, date-time, old value, new value). | H |
| FR-08.11 | The system shall set the related appointment to Completed when the diagnosis is saved, if it is not already. | M |
| FR-08.12 | The system shall never permanently delete a diagnosis record. | H |

| Inputs | Processing | Outputs |
| --- | --- | --- |
| Patient ID, Appointment ID, chief complaint, symptoms, duration, vital signs, findings, diagnosis, optional ICD-10 code, follow-up notes | Verify Doctor role; validate mandatory fields and ranges; save and link record; write audit entry; update appointment status | Saved diagnosis record, updated medical history, confirmation message, audit entry |

#### 4.3.3 F-09 Create Prescription

**Description.** Based on the consultation, the doctor creates a prescription with one or more medicines and instructions, saves it to the patient's record, and prints or downloads it. Priority: High.

**Stimulus/Response.**

1. Doctor chooses "Create Prescription" from a diagnosis. The system opens a form linked to that patient and diagnosis.
2. Doctor adds medicine lines. The system validates each line and warns about recorded allergies.
3. Doctor saves. The system stores the prescription and offers print or PDF download.

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-09.1 | The system shall create a prescription linked to a patient and to the related diagnosis or consultation. | H |
| FR-09.2 | The system shall let the doctor add one or more medicine lines, each with medicine name, strength, dosage form, dose, frequency, duration and instructions. | H |
| FR-09.3 | The system shall suggest medicine names from a maintained medicine list as the doctor types. | M |
| FR-09.4 | The system shall require at least one medicine line and all mandatory fields of each line before saving. | H |
| FR-09.5 | The system shall warn the doctor when a prescribed medicine matches an allergy recorded for the patient. | H |
| FR-09.6 | The system shall record Prescription ID, date-time, patient and prescribing doctor automatically. | H |
| FR-09.7 | The system shall let the doctor add general advice (for example diet, rest) and a review date. | L |
| FR-09.8 | The system shall generate a printable and downloadable (PDF) prescription with hospital header, doctor name and registration number, patient details and medicine lines. | H |
| FR-09.9 | The system shall let doctors view a patient's prescription history. | H |
| FR-09.10 | The system shall allow only users with the Doctor role to create prescriptions; a saved prescription can be cancelled with a reason but not edited or deleted. | H |
| FR-09.11 | The system shall record prescription creation and cancellation in the audit trail. | H |

| Inputs | Processing | Outputs |
| --- | --- | --- |
| Patient ID, Diagnosis ID, medicine lines (name, strength, form, dose, frequency, duration, instructions), advice, review date | Verify Doctor role; validate lines; check against patient allergies; save prescription and items; write audit entry; build PDF | Saved prescription, allergy warning (if any), printable/PDF prescription, prescription history |

### 4.4 Module D: Laboratory and Billing (Member 4)

**F-10 Request Laboratory Tests.** Priority: H.

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-10.1 | The system shall let a doctor request one or more tests from the lab test catalogue for a patient, with clinical reason and urgency (Routine or Urgent). | H |
| FR-10.2 | The system shall link each request to the patient, requesting doctor and diagnosis, with status Requested. | H |
| FR-10.3 | The system shall show new requests in the Laboratory Technician's work queue. | H |

**F-11 Manage Laboratory Test Results.** Priority: H.

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-11.1 | The system shall let the Laboratory Technician update request status: Requested, Sample Collected, In Progress, Completed. | H |
| FR-11.2 | The system shall let the technician enter result values, units, reference ranges and remarks, and attach a report file. | H |
| FR-11.3 | The system shall flag values outside the reference range. | M |
| FR-11.4 | The system shall make verified results visible to the requesting doctor and in the patient's medical history (F-08). | H |

**F-12 Generate Bills and Process Payments.** Priority: H.

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-12.1 | The system shall generate a bill from consultation fees and completed lab tests for a patient visit. | H |
| FR-12.2 | The system shall apply discounts only when authorized and show subtotal, discount and total. | M |
| FR-12.3 | The system shall record full or partial payments by cash, card or mobile payment. | H |
| FR-12.4 | The system shall track bill status: Generated, Unpaid, Partially Paid, Paid. | H |
| FR-12.5 | The system shall issue a printable receipt with a unique receipt number for each payment. | H |

## 5. Use Case Descriptions (Module C)

The three Module C use cases are given here in fully dressed format. Narratives for all 12 use cases are in Section 2.2 of the SDS.

### 5.1 UC-07 View Appointment Schedule

| Field | Description |
| --- | --- |
| Use case ID | UC-07 |
| Primary actor | Doctor |
| Secondary actors | Receptionist (books the appointments shown) |
| Description | The doctor views and filters their own appointments and updates appointment status. |
| Trigger | The doctor opens "My Schedule" from the dashboard. |
| Preconditions | The doctor is logged in with the Doctor role (UC-01). |
| Postconditions | The schedule is displayed; any status change is saved and logged. |
| Related requirements | FR-07.1 to FR-07.9 |

Main flow:

1. The doctor selects "My Schedule".
2. The system retrieves the doctor's appointments for today and lists them by start time.
3. The doctor selects a date, date range or status filter.
4. The system refreshes the list and the status counts.
5. The doctor selects an appointment.
6. The system shows the appointment details and the patient summary.
7. The doctor marks the patient as Checked-in.
8. The system saves the status and shows a confirmation.

Alternative flows:

- A1 No appointments (step 2 or 4): the system shows "No appointments found".
- A2 Patient absent (step 7): the doctor marks the appointment No-show and the system saves it.
- A3 Invalid transition (step 7): the doctor tries to change a Cancelled appointment; the system rejects it and keeps the old status.

Exception flows:

- E1 Session expired: the system returns the doctor to the login page.
- E2 Database unavailable: the system shows an error and logs it; no data is changed.

### 5.2 UC-08 Record Patient Diagnosis

| Field | Description |
| --- | --- |
| Use case ID | UC-08 |
| Primary actor | Doctor |
| Secondary actors | Patient (subject of the record) |
| Description | The doctor records symptoms, vital signs, findings and diagnosis for a patient's consultation. |
| Trigger | The doctor selects "Record Diagnosis" on a checked-in appointment or a patient record. |
| Preconditions | The doctor is logged in. The patient is registered (UC-02). An appointment exists, or the doctor has selected the patient directly. |
| Postconditions | The diagnosis is saved, linked to the patient, doctor and appointment, and logged in the audit trail. The appointment status is Completed. |
| Related requirements | FR-08.1 to FR-08.12 |

Main flow:

1. The doctor selects the patient from the appointment list.
2. The system shows the patient profile and medical history.
3. The doctor enters chief complaint, symptoms, vital signs, findings and diagnosis.
4. The doctor optionally selects an ICD-10 code and adds follow-up notes.
5. The doctor clicks Save.
6. The system validates the mandatory fields and value ranges.
7. The system saves the record, writes an audit entry and sets the appointment to Completed.
8. The system confirms the save and offers "Create Prescription" (UC-09) and "Request Lab Test" (UC-10).

Alternative flows:

- A1 Patient not from an appointment (step 1): the doctor searches by Patient ID or name and selects the patient.
- A2 Missing or invalid data (step 6): the system highlights the fields; the doctor corrects them and saves again.
- A3 Edit within 24 hours: the author doctor opens the record, changes it and saves; the system logs old and new values.
- A4 Change after 24 hours: the system opens an amendment form instead of editing the original.

Exception flows:

- E1 Patient not found: the system shows "Patient not registered" and the use case ends.
- E2 Unauthorized user: the system denies access and logs the attempt.

### 5.3 UC-09 Create Prescription

| Field | Description |
| --- | --- |
| Use case ID | UC-09 |
| Primary actor | Doctor |
| Secondary actors | Patient (receives the printed prescription) |
| Description | The doctor creates a prescription with one or more medicines, saves it and prints or downloads it. |
| Trigger | The doctor selects "Create Prescription" after saving a diagnosis. |
| Preconditions | The doctor is logged in. A diagnosis exists for the current consultation. |
| Postconditions | The prescription and its items are saved, logged, and available as a PDF. |
| Related requirements | FR-09.1 to FR-09.11 |

Main flow:

1. The doctor selects "Create Prescription".
2. The system opens the form with patient, diagnosis and date filled in.
3. The doctor adds a medicine line: name, strength, form, dose, frequency, duration and instructions.
4. The doctor repeats step 3 for each medicine.
5. The doctor adds general advice and a review date if needed.
6. The doctor clicks Save.
7. The system validates the lines and checks them against the patient's recorded allergies.
8. The system saves the prescription, writes an audit entry and shows the printable version.
9. The doctor prints or downloads the prescription as PDF.

Alternative flows:

- A1 Allergy match (step 7): the system shows a warning; the doctor removes the medicine or confirms with a reason, which is logged.
- A2 Incomplete line (step 7): the system highlights the missing fields.
- A3 Cancel a saved prescription: the doctor enters a reason; the system marks it Cancelled and keeps it in history.

Exception flows:

- E1 Printer unavailable: the doctor downloads the PDF instead.
- E2 Non-doctor user: the system hides the option and denies direct access.

## 6. Non-Functional Requirements

Quality attributes follow the ISO/IEC 25010 model. Each requirement is measurable so it can be tested.

### 6.1 Performance

| ID | Requirement |
| --- | --- |
| NFR-P1 | The doctor's daily schedule shall load within 2 seconds for up to 100 appointments. |
| NFR-P2 | Saving a diagnosis or prescription shall complete within 3 seconds. |
| NFR-P3 | A prescription PDF shall be generated within 5 seconds. |
| NFR-P4 | The system shall support at least 100 concurrent users without exceeding these times. |

### 6.2 Security and Privacy

| ID | Requirement |
| --- | --- |
| NFR-S1 | Every page other than login shall require an authenticated session. |
| NFR-S2 | Access to each function shall be limited by role (RBAC) as defined in Section 2.3. |
| NFR-S3 | Diagnoses and prescriptions shall be readable only by doctors and by staff whose role permits it. |
| NFR-S4 | Passwords shall be at least 8 characters and stored as salted hashes. |
| NFR-S5 | All data in transit shall be encrypted with TLS 1.2 or higher. |
| NFR-S6 | Failed logins and denied access attempts shall be logged. |

### 6.3 Reliability and Availability

| ID | Requirement |
| --- | --- |
| NFR-R1 | The system shall be available 99% of the time during hospital working hours (08:00 to 22:00), excluding planned maintenance. |
| NFR-R2 | The database shall be backed up daily, with backups kept for at least 30 days. |
| NFR-R3 | A failed save shall leave no partial record (saves touching several collections run in one MongoDB transaction). |

### 6.4 Usability

| ID | Requirement |
| --- | --- |
| NFR-U1 | A doctor shall be able to go from the schedule to a saved diagnosis in no more than 5 clicks, excluding data entry. |
| NFR-U2 | A new doctor shall be able to record a diagnosis and prescription after 30 minutes of training. |
| NFR-U3 | Error messages shall state what is wrong and how to fix it. |

### 6.5 Data Integrity and Auditability

| ID | Requirement |
| --- | --- |
| NFR-D1 | Every diagnosis, prescription and lab request shall reference a valid patient and doctor (checked by the server before saving, using ObjectId references). |
| NFR-D2 | Medical records shall not be physically deleted; corrections are made by amendment or cancellation. |
| NFR-D3 | The audit trail shall be read-only and kept for at least 5 years, or longer if hospital policy requires. |

### 6.6 Maintainability and Portability

| ID | Requirement |
| --- | --- |
| NFR-M1 | The code shall be organized by module (A to D) with a separate data-access layer. |
| NFR-M2 | The system shall run on any server that runs Node.js 20 and can reach a MongoDB 7 database, without code changes. |
| NFR-M3 | The user interface shall work on the latest two versions of Chrome, Edge, Firefox and Safari. |

## 7. Data Requirements

### 7.1 Logical Data Entities

The HMS stores data in MongoDB. Each entity below is a collection; `_id` is the document's ObjectId, and `(ref)` marks a field holding the ObjectId of a document in another collection. PrescriptionItem and VitalSigns are stored as embedded sub-documents.

| Collection | Key fields | Owner module |
| --- | --- | --- |
| User | _id, username, passwordHash, role, status, lastLogin | A |
| Patient | _id, name, dateOfBirth, gender, phone, address, bloodGroup, allergies, emergencyContact | A |
| Doctor | _id, userId (ref), name, specialization, department, qualification, registrationNo | A |
| DoctorAvailability | _id, doctorId (ref), dayOfWeek, startTime, endTime, slotMinutes | A |
| Appointment | _id, patientId (ref), doctorId (ref), dateTime, reason, status, cancelReason | B |
| Diagnosis | _id, patientId (ref), doctorId (ref), appointmentId (ref), chiefComplaint, symptoms, findings, diagnosisText, icd10Code, followUpDate, createdAt | C |
| VitalSigns (embedded in Diagnosis) | temperatureC, bloodPressure, pulseBpm, weightKg, heightCm | C |
| Prescription | _id, patientId (ref), doctorId (ref), diagnosisId (ref), advice, reviewDate, status, createdAt | C |
| PrescriptionItem (embedded in Prescription, as array items) | medicineName, strength, form, dose, frequency, durationDays, instructions | C |
| Medicine | _id, genericName, brandName, strength, form | C |
| AuditLog | _id, userId (ref), entityName, recordId, action, oldValue, newValue, timestamp | C (shared) |
| LabTest | _id, testName, sampleType, price, referenceRange | D |
| LabTestRequest | _id, patientId (ref), doctorId (ref), diagnosisId (ref), testId (ref), reason, urgency, status, requestDate | D |
| LabTestResult | _id, requestId (ref), resultValue, unit, remarks, reportFile, verifiedBy, verifiedAt | D |
| Bill | _id, patientId (ref), appointmentId (ref), subtotal, discount, total, status, createdAt | D |
| Payment | _id, billId (ref), amount, method, receiptNo, paidAt | D |

### 7.2 Key Relationships

- One Patient has many Appointments, Diagnoses, Prescriptions, LabTestRequests and Bills.
- One Doctor has many Appointments, Diagnoses and Prescriptions.
- One Appointment has at most one Diagnosis; each Diagnosis embeds one VitalSigns sub-document.
- One Prescription embeds an array of one or more PrescriptionItems.
- One LabTestRequest has at most one LabTestResult.
- One Bill has zero or more Payments.

### 7.3 Data Retention

Medical records (Diagnosis, Prescription, LabTestResult) and the AuditLog are kept for at least 5 years and are never physically deleted.

## 8. Traceability Matrix and Appendices

### 8.1 Requirements Traceability Matrix

| Feature | Use case | Functional requirements | Main entities | Owner |
| --- | --- | --- | --- | --- |
| F-01 User Login and Authentication | UC-01 | FR-01.1 to FR-01.6 | User | Member 1 |
| F-02 Patient Registration and Profile | UC-02 | FR-02.1 to FR-02.5 | Patient | Member 1 |
| F-03 Doctor Management | UC-03 | FR-03.1 to FR-03.3 | Doctor, DoctorAvailability | Member 1 |
| F-04 View Doctor Availability | UC-04 | FR-04.1 to FR-04.3 | DoctorAvailability, Appointment | Member 2 |
| F-05 Book and Reschedule Appointments | UC-05 | FR-05.1 to FR-05.5 | Appointment | Member 2 |
| F-06 Cancel and Manage Appointments | UC-06 | FR-06.1 to FR-06.3 | Appointment | Member 2 |
| F-07 View Appointment Schedule | UC-07 | FR-07.1 to FR-07.9 | Appointment, Patient | Member 3 |
| F-08 Record Patient Diagnosis | UC-08 | FR-08.1 to FR-08.12 | Diagnosis, VitalSigns, AuditLog | Member 3 |
| F-09 Create Prescription | UC-09 | FR-09.1 to FR-09.11 | Prescription, PrescriptionItem, Medicine | Member 3 |
| F-10 Request Laboratory Tests | UC-10 | FR-10.1 to FR-10.3 | LabTest, LabTestRequest | Member 4 |
| F-11 Manage Laboratory Test Results | UC-11 | FR-11.1 to FR-11.4 | LabTestResult | Member 4 |
| F-12 Generate Bills and Process Payments | UC-12 | FR-12.1 to FR-12.5 | Bill, Payment | Member 4 |

### 8.2 Appendix A: Status Values

| Object | States |
| --- | --- |
| Appointment | Requested, Confirmed, Checked-in, Completed, Cancelled, No-show |
| Prescription | Active, Cancelled |
| Lab test request | Requested, Sample Collected, In Progress, Completed |
| Bill | Generated, Unpaid, Partially Paid, Paid |

### 8.3 Appendix B: Open Issues

- Confirm whether patients may self-register online or only through the receptionist.
- Confirm the hospital's required retention period for medical records if it is longer than 5 years.
- Confirm whether ICD-10 coding is required or optional for diagnoses.
