# 2. Software Design Specification (SDS)

This section turns the SRS into a design. It contains the UML use case diagram, a narrative for each of the 12 use cases, UML state diagrams for the three objects whose status changes most, and the Level 0 data flow diagram.

## 2.1 UML Use Case Diagram

![Figure 2.1: UML use case diagram of the Hospital Management System](images/use_case_diagram.png)

The system has six actors. All of them log in through UC-01, so the diagram shows a general Hospital User actor for login instead of six crossing lines. Booking an appointment (UC-05) always includes checking doctor availability (UC-04). Creating a prescription (UC-09) extends recording a diagnosis (UC-08), because the doctor may finish a consultation without prescribing anything.

| Actor | Use cases |
| --- | --- |
| Patient | UC-01, UC-02 (self-registration, if enabled), UC-04, UC-05, UC-06 |
| Receptionist | UC-01, UC-02, UC-04, UC-05, UC-06 |
| Administrator | UC-01, UC-03 |
| Doctor | UC-01, UC-07, UC-08, UC-09, UC-10 |
| Laboratory Technician | UC-01, UC-11 |
| Cashier | UC-01, UC-12 |

## 2.2 Use Case Narratives

Each narrative uses the same fields: ID, actors, preconditions, main flow, alternative flows and postconditions.

### UC-01 Login and Authentication (Member 1)

| Field | Description |
| --- | --- |
| Primary actor | Any hospital user |
| Preconditions | The user has an active account. |
| Postconditions | The user is logged in and sees the dashboard for their role, or access is refused. |

Main flow:

1. The user opens the login page.
2. The user enters username and password.
3. The system checks the credentials against the stored password hash.
4. The system creates a session and opens the dashboard for the user's role.

Alternative flows:

- A1 Wrong password: the system shows "Invalid username or password" and counts the failed attempt.
- A2 Fifth failed attempt: the system locks the account for 15 minutes.
- A3 Forgotten password: the user requests a reset link and sets a new password.

### UC-02 Register Patient and Manage Profile (Member 1)

| Field | Description |
| --- | --- |
| Primary actor | Receptionist |
| Secondary actor | Patient |
| Preconditions | The receptionist is logged in. |
| Postconditions | A patient record exists with a unique Patient ID. |

Main flow:

1. The receptionist selects "Register Patient".
2. The receptionist enters name, date of birth, gender, phone, address and emergency contact.
3. The system validates the fields and checks for a possible duplicate.
4. The system saves the record, assigns a Patient ID and shows it.

Alternative flows:

- A1 Possible duplicate: the system shows the matching record; the receptionist opens it instead of creating a new one.
- A2 Update profile: the receptionist searches the patient, edits the fields and saves.
- A3 Invalid data: the system highlights the fields to correct.

### UC-03 Manage Doctors (Member 1)

| Field | Description |
| --- | --- |
| Primary actor | Administrator |
| Preconditions | The administrator is logged in. |
| Postconditions | The doctor profile and weekly availability are saved and linked to a Doctor user account. |

Main flow:

1. The administrator selects "Add Doctor".
2. The administrator enters name, specialization, department, qualification and registration number.
3. The administrator sets weekly availability: days, start time, end time and slot length.
4. The system creates or links the Doctor user account and saves the profile.

Alternative flows:

- A1 Edit doctor: the administrator updates the profile or availability.
- A2 Deactivate doctor: the system hides the doctor from booking; past records stay unchanged.

### UC-04 View Doctor Availability (Member 2)

| Field | Description |
| --- | --- |
| Primary actors | Patient, Receptionist |
| Preconditions | Doctor profiles and availability exist. |
| Postconditions | Free slots for the chosen doctor and date are shown. |

Main flow:

1. The user filters doctors by specialization, department or name.
2. The user selects a doctor and a date.
3. The system calculates free slots from the availability and existing bookings.
4. The system shows the free slots.

Alternative flows:

- A1 No free slots: the system shows "No slots available" and suggests the next available date.

### UC-05 Book and Reschedule Appointment (Member 2)

| Field | Description |
| --- | --- |
| Primary actors | Patient, Receptionist |
| Includes | UC-04 View Doctor Availability |
| Preconditions | The patient is registered and the user is logged in. |
| Postconditions | The appointment is saved with status Confirmed and the slot is no longer free. |

Main flow:

1. The user finds a free slot (UC-04).
2. The user selects the slot and enters the visit reason.
3. The system checks the slot is still free.
4. The system saves the appointment, assigns an Appointment ID and sets status Confirmed.
5. The system shows and sends a confirmation.

Alternative flows:

- A1 Slot taken meanwhile: the system refreshes the slots and asks the user to choose again.
- A2 Reschedule: the user opens an existing appointment, picks a new free slot at least 2 hours before the old one, and the system moves it.

### UC-06 Cancel and Manage Appointments (Member 2)

| Field | Description |
| --- | --- |
| Primary actors | Patient, Receptionist |
| Preconditions | A Requested or Confirmed appointment exists. |
| Postconditions | The appointment status is Cancelled and the slot is free again. |

Main flow:

1. The user opens the appointment list and selects an appointment.
2. The user chooses "Cancel" and enters a reason.
3. The system sets status Cancelled, frees the slot and confirms.

Alternative flows:

- A1 Appointment already Completed: the system does not allow cancellation.
- A2 Receptionist views all appointments for a day and filters them by doctor or status.

### UC-07 View Appointment Schedule (Member 3)

| Field | Description |
| --- | --- |
| Primary actor | Doctor |
| Preconditions | The doctor is logged in. |
| Postconditions | The schedule is shown; any status change is saved and logged. |

Main flow:

1. The doctor opens "My Schedule".
2. The system lists today's appointments by start time.
3. The doctor filters by date, range or status.
4. The doctor selects an appointment and sees patient details.
5. The doctor marks the patient Checked-in.

Alternative flows:

- A1 No appointments: the system shows "No appointments found".
- A2 Patient absent: the doctor marks the appointment No-show.
- A3 Invalid status change, such as on a Cancelled appointment: the system rejects it.

### UC-08 Record Patient Diagnosis (Member 3)

| Field | Description |
| --- | --- |
| Primary actor | Doctor |
| Extended by | UC-09 Create Prescription, UC-10 Request Laboratory Tests |
| Preconditions | The doctor is logged in and the patient is registered. |
| Postconditions | The diagnosis is saved and audited; the appointment is Completed. |

Main flow:

1. The doctor selects a checked-in patient.
2. The system shows the medical history, including past lab results.
3. The doctor enters chief complaint, symptoms, vital signs, findings and diagnosis.
4. The system validates mandatory fields and value ranges.
5. The system saves the diagnosis, writes an audit entry and completes the appointment.

Alternative flows:

- A1 Patient chosen by search instead of from the schedule.
- A2 Missing or out-of-range values: the system highlights them.
- A3 Edit after more than 24 hours: the system opens an amendment instead of changing the original.

### UC-09 Create Prescription (Member 3)

| Field | Description |
| --- | --- |
| Primary actor | Doctor |
| Extends | UC-08 Record Patient Diagnosis |
| Preconditions | A diagnosis exists for the consultation. |
| Postconditions | The prescription is saved, audited and printable as PDF. |

Main flow:

1. The doctor selects "Create Prescription" after saving the diagnosis.
2. The doctor adds medicine lines with strength, dose, frequency, duration and instructions.
3. The system validates the lines and checks the patient's allergies.
4. The system saves the prescription and shows the printable version.
5. The doctor prints or downloads it.

Alternative flows:

- A1 Allergy match: the system warns; the doctor removes the medicine or confirms with a logged reason.
- A2 Cancel a saved prescription with a reason; it stays in history.

### UC-10 Request Laboratory Tests (Member 4)

| Field | Description |
| --- | --- |
| Primary actor | Doctor |
| Secondary actor | Laboratory Technician |
| Extends | UC-08 Record Patient Diagnosis |
| Preconditions | The doctor is logged in and a diagnosis or consultation exists. |
| Postconditions | A lab test request with status Requested appears in the lab work queue. |

Main flow:

1. The doctor selects "Request Lab Test".
2. The doctor picks one or more tests from the catalogue.
3. The doctor enters the clinical reason and urgency.
4. The system saves the request with status Requested and adds it to the lab queue.

Alternative flows:

- A1 Test not in catalogue: the system shows only available tests.
- A2 Cancel request before the sample is collected.

### UC-11 Manage Laboratory Test Results (Member 4)

| Field | Description |
| --- | --- |
| Primary actor | Laboratory Technician |
| Secondary actor | Doctor (views results) |
| Preconditions | A lab test request exists. |
| Postconditions | Verified results are stored and visible to the requesting doctor. |

Main flow:

1. The technician opens the work queue.
2. The technician marks the sample collected, then the test in progress.
3. The technician enters result values, units and remarks and attaches the report.
4. The system flags values outside the reference range.
5. The technician verifies the result; the system sets status Completed and notifies the doctor.

Alternative flows:

- A1 Correct a result before verification.
- A2 Sample rejected: the technician records the reason and requests a new sample.

### UC-12 Generate Bill and Process Payment (Member 4)

| Field | Description |
| --- | --- |
| Primary actor | Cashier |
| Secondary actor | Patient |
| Preconditions | A completed consultation or lab test exists for the patient. |
| Postconditions | The bill and payment are saved and a receipt is issued. |

Main flow:

1. The cashier searches the patient and selects the visit.
2. The system builds the bill from consultation fees and completed lab tests.
3. The cashier records the payment amount and method.
4. The system updates the bill status and prints a receipt.

Alternative flows:

- A1 Partial payment: the bill becomes Partially Paid and shows the balance.
- A2 Authorized discount: the system recalculates the total before payment.

## 2.3 UML State Diagrams

### Appointment

![Figure 2.2: State diagram of an Appointment](images/state_appointment.png)

An appointment starts as Requested and becomes Confirmed once the slot is held. Rescheduling keeps it Confirmed with a new time. The doctor moves it to Checked-in and then Completed when the diagnosis is saved. Cancelled and No-show are final states.

### Laboratory Test Request

![Figure 2.3: State diagram of a Laboratory Test Request](images/state_lab_test.png)

A request moves from Requested to Sample Collected, In Progress and Completed. It can only be cancelled before the sample is collected.

### Bill

![Figure 2.4: State diagram of a Bill](images/state_bill.png)

A bill is Generated, then issued as Unpaid. A payment smaller than the amount due makes it Partially Paid; it becomes Paid when the balance reaches zero.

## 2.4 DFD Level 0 (Context Diagram)

![Figure 2.5: Level 0 data flow diagram](images/dfd_level0.png)

The whole HMS is shown as one process (0). Six external entities exchange data with it:

| External entity | Data into the system | Data out of the system |
| --- | --- | --- |
| Patient | Booking, reschedule and cancel requests | Available slots, confirmations, receipts |
| Receptionist | Patient details, appointment requests | Patient ID, appointment lists |
| Administrator | User accounts, roles, doctor profiles | Account status, reports |
| Doctor | Diagnosis, prescription, lab test request | Schedule, patient history, lab results |
| Laboratory Technician | Test status, result values | Test requests (work queue) |
| Cashier | Payment details | Bills, receipts |
