# 6. Source Code Documentation Tool

The team used JSDoc, the standard documentation generator for JavaScript. It reads `/** ... */` comments above functions, classes and modules and generates a browsable HTML site. The `docdash` template gives the output a cleaner layout.

## 6.1 Installation and setup

1. Install Node.js 20 LTS (includes npm). Check with `node -v` and `npm -v`.
2. In the `server/` folder (and the same in `client/`), install JSDoc and the template as development dependencies:

```bash
npm install --save-dev jsdoc docdash
```

3. Create `jsdoc.json` in the folder:

```json
{
  "source": {
    "include": ["src"],
    "includePattern": ".+\\.(js|jsx)$",
    "excludePattern": "(node_modules|tests)"
  },
  "plugins": ["plugins/markdown"],
  "opts": {
    "destination": "./docs",
    "recurse": true,
    "readme": "./README.md",
    "template": "node_modules/docdash"
  },
  "templates": { "default": { "includeDate": false } }
}
```

4. Add a script to `package.json`:

```json
"scripts": {
  "docs": "jsdoc -c jsdoc.json"
}
```

5. Generate the documentation with `npm run docs` and open `docs/index.html` in a browser.

## 6.2 Documentation format and conventions

| Convention | Rule |
| --- | --- |
| Where | Every exported function, service method, Mongoose model, Express middleware and React component |
| `@module` | At the top of each file, e.g. `@module services/diagnosis` |
| First sentence | A one-line summary ending with a period |
| `@param {Type} name` | One per parameter with its type; nested fields as `options.field` |
| `@returns {Type}` | What is returned; async functions use `{Promise<Type>}` |
| `@throws {ErrorType}` | Every error the caller should handle and when it happens |
| `@typedef` | For object shapes used in several places, such as `DiagnosisInput` |
| `@example` | A short usage example for important functions |
| Requirement link | Mention the SRS requirement ID (for example FR-08.9) the code implements |

## 6.3 Sample documented source code

```javascript
/**
 * Business rules for recording and maintaining patient diagnoses
 * (Doctor and Medical Records module).
 * @module services/diagnosis
 */

const MAX_EDIT_HOURS = 24;

/**
 * Data the doctor submits when recording a diagnosis.
 * @typedef {Object} DiagnosisInput
 * @property {string} patientId - ObjectId of the patient.
 * @property {string} appointmentId - ObjectId of the checked-in appointment.
 * @property {string} chiefComplaint - Main reason for the visit. Required.
 * @property {string} diagnosisText - The doctor's diagnosis. Required.
 * @property {{temperatureC: number}} [vitals] - Vital signs; temperature must be 30 to 45 °C.
 */

/**
 * Saves a new diagnosis, writes an audit entry and marks the appointment completed.
 *
 * @async
 * @param {DiagnosisInput} input - Validated diagnosis data.
 * @param {{id: string, role: string}} user - The logged-in user from the JWT.
 * @returns {Promise<Object>} The saved Diagnosis document.
 * @throws {NotFoundError} If the patient or appointment does not exist.
 * @throws {ForbiddenError} If the user is not the doctor of the appointment.
 * @example
 * const diagnosis = await recordDiagnosis(req.body, req.user);
 */
async function recordDiagnosis(input, user) {
  // implementation
}

/**
 * Checks whether a diagnosis may still be edited directly (FR-08.9).
 *
 * @param {{createdAt: Date}} diagnosis - The existing diagnosis.
 * @param {Date} [now=new Date()] - Current time, injectable for testing.
 * @returns {boolean} True if fewer than 24 hours have passed since creation.
 */
function isEditable(diagnosis, now = new Date()) {
  return (now - diagnosis.createdAt) / 36e5 < MAX_EDIT_HOURS;
}

module.exports = { recordDiagnosis, isEditable, MAX_EDIT_HOURS };
```

A React component is documented the same way:

```jsx
/**
 * Form the doctor uses to record a diagnosis for a checked-in appointment.
 *
 * @component
 * @param {Object} props
 * @param {Object} props.appointment - The appointment being treated.
 * @param {Function} props.onSaved - Called with the saved diagnosis.
 * @returns {JSX.Element}
 */
export default function DiagnosisForm({ appointment, onSaved }) { /* ... */ }
```

## 6.4 Generated documentation output

> Team: run `npm run docs` on the final code and paste the screenshots below.

**[Insert screenshot 6.1: the JSDoc home page listing the modules]**

Figure 6.1 shows the generated site with one entry per module.

**[Insert screenshot 6.2: the page for module services/diagnosis]**

Figure 6.2 shows the module description and the list of documented functions generated from the comments above.

**[Insert screenshot 6.3: the detail for recordDiagnosis showing parameters, return type, errors and example]**

Figure 6.3 shows how `@param`, `@returns`, `@throws` and `@example` appear in the generated page.
