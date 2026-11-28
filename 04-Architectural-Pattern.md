# 4. Architectural Pattern

The HMS is a MERN application (MongoDB, Express.js, React, Node.js) built as a client-server system with a layered MVC back end. The React single-page app is the view. The Express REST API is split into routes, controllers, services and Mongoose models, and MongoDB stores the data.

![Figure 4.1: Layered client-server MVC architecture of the HMS](images/architecture_mvc.png)

## 4.1 Why this pattern

- The four modules were built by four people in parallel. Each member owned the React pages, routes, controllers, services and models of their own features, so work rarely overlapped in the same files.
- Medical rules (who may edit a diagnosis, the 24-hour edit window, the allergy check) live in the service layer on the server, so they apply no matter which screen or API call triggers them.
- The React client talks to the server only through a JSON REST API. The UI could be redesigned during the Nielsen review without touching business logic.
- Services can be unit tested with Jest by mocking the Mongoose models, so tests do not need a running database.
- One language (JavaScript) across client and server made it easier for every member to read and review each other's code.

## 4.2 How each part is implemented

| Layer | Responsibility | Example files (Module C) |
| --- | --- | --- |
| View (React client) | Pages and components, form validation, calls to the API with Axios | `pages/doctor/SchedulePage.jsx`, `DiagnosisForm.jsx`, `PrescriptionForm.jsx` |
| Routes | Map URLs and HTTP methods to controllers; attach authentication and role middleware | `routes/diagnosis.routes.js`, `routes/prescription.routes.js` |
| Middleware | Verify the JWT, check the user's role, validate the request body | `middleware/auth.js`, `middleware/requireRole.js`, `middleware/validate.js` |
| Controller | Read the request, call the service, send the JSON response and status code | `controllers/diagnosis.controller.js` |
| Service | Business rules and multi-step saves | `services/diagnosis.service.js`, `services/prescription.service.js`, `services/audit.service.js` |
| Model | Mongoose schemas, field validation and references | `models/Diagnosis.js`, `models/Prescription.js`, `models/Appointment.js` |
| Database | MongoDB collections | `diagnoses`, `prescriptions`, `appointments`, `auditlogs` |

## 4.3 Request flow example: saving a diagnosis

1. The doctor submits `DiagnosisForm` in React. The form checks required fields, then sends `POST /api/diagnoses` with the JWT in the `Authorization` header.
2. `auth.js` verifies the token and `requireRole('doctor')` blocks other roles.
3. `validate.js` checks the request body against the schema (for example temperature between 30 and 45 °C).
4. `diagnosisController.create` calls `diagnosisService.recordDiagnosis(body, req.user)`.
5. The service checks that the user is the appointment's doctor, saves the `Diagnosis`, writes an `AuditLog` entry and marks the appointment Completed inside one MongoDB transaction.
6. The controller returns `201 Created` with the saved diagnosis, and React shows "Diagnosis saved".

```javascript
// routes/diagnosis.routes.js
const router = require('express').Router();
const auth = require('../middleware/auth');
const requireRole = require('../middleware/requireRole');
const validate = require('../middleware/validate');
const { diagnosisSchema } = require('../validators/diagnosis.validator');
const controller = require('../controllers/diagnosis.controller');

router.post('/', auth, requireRole('doctor'), validate(diagnosisSchema), controller.create);
module.exports = router;

// controllers/diagnosis.controller.js
const diagnosisService = require('../services/diagnosis.service');

exports.create = async (req, res, next) => {
  try {
    const diagnosis = await diagnosisService.recordDiagnosis(req.body, req.user);
    res.status(201).json(diagnosis);
  } catch (err) {
    next(err);
  }
};
```

## 4.4 Folder structure

```text
hms/
  client/                     React app (Vite)
    src/pages/                one folder per module: auth, patient, appointment, doctor, lab, billing
    src/components/           shared UI components
    src/api/                  Axios API calls
  server/                     Node.js + Express API
    src/routes/
    src/middleware/
    src/controllers/
    src/services/
    src/models/               Mongoose schemas
    src/validators/
    tests/                    Jest unit tests
```
