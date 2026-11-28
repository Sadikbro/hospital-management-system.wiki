# 5. Coding Standards and Guidelines

The team followed the Airbnb JavaScript Style Guide, with the rules below agreed at the start of the project. ESLint (`eslint-config-airbnb` plus `eslint-plugin-react` and `eslint-plugin-react-hooks`) checks the rules, and Prettier formats the code on save, so most violations are caught before code review.

## 5.1 Agreed rules

### Rule 1: Naming conventions

Variables and functions use camelCase, React components and classes use PascalCase, constants use UPPER_SNAKE_CASE, and file names match what they export (`DiagnosisForm.jsx`, `diagnosis.service.js`). Names say what the thing is or does.

```javascript
// Good
const MAX_EDIT_HOURS = 24;
function calculateFreeSlots(availability, bookings) { /* ... */ }
export default function PrescriptionForm() { /* ... */ }

// Bad
const x = 24;
function doIt(a, b) { /* ... */ }
export default function prescription_form() { /* ... */ }
```

### Rule 2: Formatting

Two-space indentation, semicolons, single quotes, trailing commas in multi-line objects, and a maximum line length of 100 characters. Always use braces for `if`, `for` and `while`. Prettier applies these automatically.

```javascript
// Good
if (appointment.status === STATUS.CANCELLED) {
  throw new InvalidStatusError('Appointment is cancelled');
}

// Bad
if (appointment.status == 'cancelled') throw new InvalidStatusError("Appointment is cancelled")
```

### Rule 3: const and let, never var; strict equality

Use `const` by default and `let` only when the value is reassigned. Always compare with `===` and `!==`.

```javascript
// Good
const total = items.reduce((sum, item) => sum + item.price, 0);
if (bill.balance === 0) { bill.status = BILL_STATUS.PAID; }

// Bad
var total = 0;
if (bill.balance == '0') { bill.status = 'paid'; }
```

### Rule 4: One responsibility per file and short functions

Routes only map URLs, controllers only handle the request and response, services hold business rules, and models hold schemas. A function should do one thing and stay under about 30 lines. React components should be split when they pass about 150 lines.

```javascript
// Good: the controller only delegates
exports.create = async (req, res, next) => {
  try {
    res.status(201).json(await diagnosisService.recordDiagnosis(req.body, req.user));
  } catch (err) {
    next(err);
  }
};

// Bad: the controller checks roles, updates the appointment and writes the audit log itself
```

### Rule 5: No magic numbers or strings

Values with a meaning get a named constant or a frozen enum object.

```javascript
// Good
const APPOINTMENT_STATUS = Object.freeze({
  REQUESTED: 'REQUESTED', CONFIRMED: 'CONFIRMED', CHECKED_IN: 'CHECKED_IN',
  COMPLETED: 'COMPLETED', CANCELLED: 'CANCELLED', NO_SHOW: 'NO_SHOW',
});
appointment.status = APPOINTMENT_STATUS.CHECKED_IN;

// Bad
appointment.status = 'checkedin';
```

### Rule 6: async/await with proper error handling

Use `async`/`await` instead of callback chains. Every Express handler passes errors to `next(err)`, and one central error-handling middleware turns them into JSON responses. Never leave an empty `catch` block.

```javascript
// Good: central error handler (middleware/errorHandler.js)
module.exports = (err, req, res, next) => {
  const status = err.statusCode || 500;
  res.status(status).json({ message: status === 500 ? 'Server error' : err.message });
};

// Bad
try { await diagnosis.save(); } catch (e) { }
```

### Rule 7: Validate input on both client and server

React forms check required fields for quick feedback, but the server always validates again with a schema (Joi) because the API can be called directly. Mongoose schemas add a last check before saving.

```javascript
// validators/diagnosis.validator.js
const Joi = require('joi');

exports.diagnosisSchema = Joi.object({
  patientId: Joi.string().hex().length(24).required(),
  appointmentId: Joi.string().hex().length(24).required(),
  chiefComplaint: Joi.string().trim().min(1).required(),
  diagnosisText: Joi.string().trim().min(1).required(),
  vitals: Joi.object({ temperatureC: Joi.number().min(30).max(45) }),
});
```

### Rule 8: React components

Use function components with hooks, never class components. Follow the Rules of Hooks (call hooks only at the top level), give every list item a stable `key`, and keep API calls in `src/api/` instead of inside components.

```jsx
// Good
export default function ScheduleList({ appointments }) {
  return (
    <ul>
      {appointments.map((a) => <AppointmentRow key={a._id} appointment={a} />)}
    </ul>
  );
}

// Bad: index as key and fetch inside the render body
{appointments.map((a, i) => <AppointmentRow key={i} appointment={a} />)}
```

### Rule 9: Comments and documentation

Every exported function, service and React component has a JSDoc comment (see Section 6). Inline comments explain why, not what.

```javascript
// Medical records may only be amended after 24 hours (FR-08.9), never overwritten.
if (hoursSince(diagnosis.createdAt) >= MAX_EDIT_HOURS) {
  return amendmentService.createAmendment(diagnosis, changes);
}
```

### Rule 10: Security in code

Keep secrets (MongoDB URI, JWT secret) in `.env`, never in code or Git. Never pass raw request objects into MongoDB queries (to block NoSQL injection), and never log passwords or full medical details.

```javascript
// Good
const doctor = await Doctor.findOne({ _id: String(req.params.id) });
const secret = process.env.JWT_SECRET;

// Bad
const doctor = await Doctor.findOne(req.query); // ?_id[$ne]=x returns any doctor
const secret = 'hms123';
```

### Rule 11: Git commit messages

Commit messages follow Conventional Commits: `<type>(<module>): <summary>`, with types feat, fix, test, docs and refactor, written in the imperative.

```text
feat(clinical): add allergy warning to prescription form
fix(appointment): prevent double booking of the same slot
test(clinical): add boundary tests for vital sign ranges
```
