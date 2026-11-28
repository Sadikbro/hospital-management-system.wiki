# 11. Unit Testing (Test Coverage and Quality)

Server-side unit tests use Jest, with Mongoose models replaced by Jest mocks so no database is needed. React components are tested with Jest and React Testing Library. Tests run with `npm test`, and `npm test -- --coverage` produces a coverage report in `coverage/lcov-report/index.html`.

Each important function is tested in four kinds of situation:

| Category | Meaning |
| --- | --- |
| Normal | Valid input that should succeed |
| Boundary | Values at the exact edge of what is allowed |
| Invalid | Input the system must reject |
| Exceptional | Failures such as missing records or unauthorized users |

## 11.1 Test case summary (Module C examples)

| ID | Function under test | Category | Input | Expected result |
| --- | --- | --- | --- | --- |
| TC-01 | `recordDiagnosis` | Normal | Valid input for a checked-in appointment | Diagnosis saved, appointment Completed, audit entry written |
| TC-02 | `isEditable` | Boundary | Created 23 h 59 min ago | `true` |
| TC-03 | `isEditable` | Boundary | Created exactly 24 h ago | `false` |
| TC-04 | `diagnosisSchema` (Joi) | Boundary | Temperature 30 °C and 45 °C | Both accepted |
| TC-05 | `diagnosisSchema` (Joi) | Invalid | Temperature 29.9 °C and 45.1 °C | Both rejected |
| TC-06 | `diagnosisSchema` (Joi) | Invalid | Blank chief complaint | Validation error |
| TC-07 | `recordDiagnosis` | Exceptional | Unknown patient ID | `NotFoundError`, nothing saved |
| TC-08 | `recordDiagnosis` | Exceptional | Logged-in doctor is not the appointment's doctor | `ForbiddenError` |
| TC-09 | `createPrescription` | Normal | Two valid medicine lines | Prescription with two items saved |
| TC-10 | `createPrescription` | Invalid | Empty medicine list | `ValidationError` |
| TC-11 | `createPrescription` | Normal (warning) | Medicine matches a recorded allergy | Result contains an allergy warning |
| TC-12 | `changeAppointmentStatus` | Invalid | Cancelled to Checked-in | `InvalidStatusError` |
| TC-13 | `<DiagnosisForm />` | Invalid | Submit with empty diagnosis field | Error text shown, API not called |

## 11.2 Sample test code

```javascript
// tests/diagnosis.service.test.js
const Diagnosis = require('../src/models/Diagnosis');
const Patient = require('../src/models/Patient');
const Appointment = require('../src/models/Appointment');
const auditService = require('../src/services/audit.service');
const { recordDiagnosis, isEditable } = require('../src/services/diagnosis.service');
const { NotFoundError, ForbiddenError } = require('../src/utils/errors');

jest.mock('../src/models/Diagnosis');
jest.mock('../src/models/Patient');
jest.mock('../src/models/Appointment');
jest.mock('../src/services/audit.service');

const doctor = { id: 'doc1', role: 'doctor' };
const validInput = () => ({
  patientId: 'pat1',
  appointmentId: 'app1',
  chiefComplaint: 'Sore throat for 3 days',
  diagnosisText: 'Acute pharyngitis',
  vitals: { temperatureC: 38.2 },
});

describe('recordDiagnosis', () => {
  let appointment;

  beforeEach(() => {
    jest.clearAllMocks();
    appointment = { _id: 'app1', doctorId: 'doc1', status: 'CHECKED_IN', save: jest.fn() };
    Patient.findById.mockResolvedValue({ _id: 'pat1' });
    Appointment.findById.mockResolvedValue(appointment);
    Diagnosis.create.mockImplementation(async (data) => ({ _id: 'dia1', ...data }));
  });

  // TC-01: normal case
  test('saves the diagnosis and completes the appointment', async () => {
    const result = await recordDiagnosis(validInput(), doctor);

    expect(result.diagnosisText).toBe('Acute pharyngitis');
    expect(appointment.status).toBe('COMPLETED');
    expect(auditService.log).toHaveBeenCalledWith('Diagnosis', 'dia1', 'CREATE', 'doc1');
  });

  // TC-07: exceptional situation
  test('throws NotFoundError for an unknown patient and saves nothing', async () => {
    Patient.findById.mockResolvedValue(null);

    await expect(recordDiagnosis(validInput(), doctor)).rejects.toThrow(NotFoundError);
    expect(Diagnosis.create).not.toHaveBeenCalled();
  });

  // TC-08: exceptional situation (authorization)
  test('throws ForbiddenError when another doctor tries to record it', async () => {
    await expect(recordDiagnosis(validInput(), { id: 'doc2', role: 'doctor' }))
      .rejects.toThrow(ForbiddenError);
  });
});

// TC-02 and TC-03: boundary of the 24-hour edit window
describe('isEditable', () => {
  const created = new Date('2026-11-01T09:00:00Z');

  test('is true just under 24 hours', () => {
    expect(isEditable({ createdAt: created }, new Date('2026-11-02T08:59:00Z'))).toBe(true);
  });

  test('is false at exactly 24 hours', () => {
    expect(isEditable({ createdAt: created }, new Date('2026-11-02T09:00:00Z'))).toBe(false);
  });
});
```

Boundary and invalid values for vital signs are tested with a table-driven test:

```javascript
// TC-04, TC-05 and TC-06: tests/diagnosis.validator.test.js
const { diagnosisSchema } = require('../src/validators/diagnosis.validator');

const base = {
  patientId: 'a'.repeat(24), appointmentId: 'b'.repeat(24),
  chiefComplaint: 'Fever', diagnosisText: 'Viral fever',
};

test.each([
  [30.0, true], [45.0, true], [29.9, false], [45.1, false], [37.0, true],
])('temperature %p accepted = %p', (temperatureC, ok) => {
  const { error } = diagnosisSchema.validate({ ...base, vitals: { temperatureC } });
  expect(error === undefined).toBe(ok);
});

test('blank chief complaint is rejected', () => {
  const { error } = diagnosisSchema.validate({ ...base, chiefComplaint: '   ' });
  expect(error).toBeDefined();
});
```

A React component test checks the same rule on the client:

```jsx
// TC-13: client/src/pages/doctor/DiagnosisForm.test.jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import DiagnosisForm from './DiagnosisForm';
import * as api from '../../api/diagnosis';

jest.mock('../../api/diagnosis');

test('shows an error and does not call the API when the diagnosis is empty', async () => {
  render(<DiagnosisForm appointment={{ _id: 'app1', patientId: 'pat1' }} onSaved={jest.fn()} />);

  await userEvent.type(screen.getByLabelText(/chief complaint/i), 'Fever');
  await userEvent.click(screen.getByRole('button', { name: /save/i }));

  expect(screen.getByText(/diagnosis is required/i)).toBeInTheDocument();
  expect(api.saveDiagnosis).not.toHaveBeenCalled();
});
```

## 11.3 Coverage and results

> Team: run `npm test -- --coverage` in `server/` and `client/` and paste the real numbers and screenshots.

**[Insert screenshot 11.1: Jest test run showing all tests passing]**

**[Insert screenshot 11.2: Jest coverage report (lcov-report)]**

| Module | Tests | Passed | Statement coverage | Branch coverage |
| --- | --- | --- | --- | --- |
| A: Patient and Doctor Management | | | | |
| B: Appointment Management | | | | |
| C: Doctor and Medical Records | | | | |
| D: Laboratory and Billing | | | | |
