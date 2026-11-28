# 9. Code Review Tools and Findings

Code was reviewed in two ways: automatically by static analysis tools, and by a teammate on every GitHub pull request before merging into `main`.

## 9.1 Tools used

| Tool | How it was used |
| --- | --- |
| ESLint (Airbnb config, React and React Hooks plugins) | Runs in VS Code while coding and with `npm run lint` before every commit |
| SonarLint (VS Code extension) | Highlights bugs, code smells and security hotspots in JavaScript and JSX while coding |
| SonarQube Community / SonarCloud | Full project scan with a quality gate (no new bugs, no critical smells) |
| GitHub pull request reviews | At least one teammate approves each pull request; comments are resolved before merge |

Setup in brief: install the ESLint and SonarLint extensions in VS Code, run `npm install --save-dev eslint eslint-config-airbnb eslint-plugin-react eslint-plugin-react-hooks eslint-plugin-jsx-a11y`, and add `"lint": "eslint src --ext .js,.jsx"` to `package.json`. For SonarCloud, import the GitHub repository at sonarcloud.io and follow its setup for a JavaScript project.

## 9.2 Findings and corrective actions

> Team: the issue types below are what ESLint and SonarLint commonly report in MERN projects. Replace each one with an issue the tool actually reported in your code, paste its screenshot, and keep the fix description accurate. Do not submit an example you did not find.

**Finding 1**

**[Insert screenshot 9.1]**

| Item | Detail |
| --- | --- |
| Tool and rule | e.g. SonarLint javascript:S2259 (property read on a value that can be null) |
| Type and severity | Bug, Major |
| Location | e.g. `appointment.service.js`, line ... |
| What the tool found | Describe the issue in one or two sentences |
| Corrective action | e.g. used `findById(...)` followed by `if (!appointment) throw new NotFoundError(...)` |

**Finding 2**

**[Insert screenshot 9.2]**

| Item | Detail |
| --- | --- |
| Tool and rule | e.g. ESLint no-empty / SonarLint javascript:S2486 (empty catch block) |
| Type and severity | Code smell, Major |
| Location | |
| What the tool found | |
| Corrective action | e.g. passed the error to `next(err)` so the central error handler returns a proper response |

**Finding 3**

**[Insert screenshot 9.3]**

| Item | Detail |
| --- | --- |
| Tool and rule | e.g. ESLint react-hooks/exhaustive-deps (missing dependency in useEffect) |
| Type and severity | Code smell, Minor |
| Location | |
| What the tool found | |
| Corrective action | e.g. added the missing dependency so the schedule reloads when the date filter changes |

**Finding 4**

**[Insert screenshot 9.4]**

| Item | Detail |
| --- | --- |
| Tool and rule | e.g. ESLint no-magic-numbers / eqeqeq |
| Type and severity | Code smell, Minor |
| Location | |
| What the tool found | |
| Corrective action | e.g. replaced 24 with `MAX_EDIT_HOURS` and `==` with `===` |

**Finding 5**

**[Insert screenshot 9.5]**

| Item | Detail |
| --- | --- |
| Tool and rule | e.g. SonarQube javascript:S5147 (NoSQL injection: query built from user-controlled data) |
| Type and severity | Vulnerability, Critical |
| Location | |
| What the tool found | |
| Corrective action | e.g. cast `req.params.id` to a string and validated it as an ObjectId with Joi before querying |

## 9.3 Summary

**[Insert screenshot 9.6: SonarQube/SonarCloud project dashboard after fixes]**

| Measure | Before fixes | After fixes |
| --- | --- | --- |
| Bugs | | |
| Vulnerabilities | | |
| Code smells | | |
| Quality gate | | |
