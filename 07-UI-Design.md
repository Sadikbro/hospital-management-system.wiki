# 7. UI Design

The interface is a role-based React single-page application. React Router handles navigation and protects each page by role. Every user sees a top bar with their name and role, and a side menu that only lists the functions their role allows. Forms validate input and show errors next to the field.

> Team: replace each placeholder with a screenshot of the running application.

| Screen | Used by | What it does |
| --- | --- | --- |
| Login | All users | Username and password, error message on failure, link to reset password |
| Role dashboard | All users | Short summary for the role, for example today's appointment count for a doctor |
| Patient registration | Receptionist | Form for patient details with duplicate warning |
| Doctor management | Administrator | List of doctors with add, edit, deactivate and availability settings |
| Doctor availability and booking | Patient, Receptionist | Filter doctors, choose a date, pick a free slot, confirm |
| Appointment list | Patient, Receptionist | View, reschedule and cancel appointments |
| My Schedule | Doctor | Today's appointments with status filter and check-in buttons |
| Record Diagnosis | Doctor | Patient history on the left, diagnosis and vital signs form on the right |
| Create Prescription | Doctor | Medicine lines with autocomplete, allergy warning, print or PDF |
| Lab work queue and results | Lab Technician | Requests by urgency, status updates, result entry with range flags |
| Billing | Cashier | Bill items, discount, payment entry, receipt printing |

**[Insert screenshot 7.1: Login page]**

Figure 7.1: the login page. Failed attempts show a clear message, and the account locks after five failures.

**[Insert screenshot 7.2: Doctor dashboard / My Schedule]**

Figure 7.2: the doctor's schedule. Appointments are sorted by time, colour-coded by status, and each row has Check-in and Record Diagnosis buttons.

**[Insert screenshot 7.3: Record Diagnosis form]**

Figure 7.3: the diagnosis form. Mandatory fields are marked with an asterisk, and the patient's allergies appear in a red banner at the top.

**[Insert screenshot 7.4: Create Prescription form and printed prescription]**

Figure 7.4: the prescription form and its A4 printout with hospital header, doctor and patient details.

**[Insert screenshot 7.5: Appointment booking screen]**

Figure 7.5: booking. Only free slots can be selected.

**[Insert screenshot 7.6: Lab work queue]**

Figure 7.6: the technician's queue, with urgent requests at the top.

**[Insert screenshot 7.7: Billing and receipt]**

Figure 7.7: the bill with consultation and lab items, and the receipt after payment.
