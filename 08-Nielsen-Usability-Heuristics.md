# 8. Nielsen's Usability Heuristics

The UI was evaluated against Jakob Nielsen's 10 usability heuristics. Automated tools catch problems that can be measured (contrast, missing labels, layout on small screens); a manual heuristic checklist covers the rest.

> Team: keep only the tools you actually used and add a screenshot of each tool's report.

## 8.1 Tools and plugins used

| Tool | Type | What it checks | Heuristics it supports |
| --- | --- | --- | --- |
| Google Lighthouse (Chrome DevTools) | Built-in browser audit | Accessibility score, contrast, labels, page speed, best practices | 1, 4, 5, 8 |
| WAVE Evaluation Tool (browser extension) | Accessibility checker | Missing form labels, empty buttons, low contrast, heading order | 4, 5, 6, 9 |
| axe DevTools (browser extension) | Accessibility checker | WCAG rule violations with the exact HTML element | 4, 5, 9 |
| Chrome DevTools device toolbar | Responsive testing | Layout on phone, tablet and laptop widths | 4, 7 |
| eslint-plugin-jsx-a11y | Linter rules for React | Missing alt text, labels and keyboard handlers caught while coding | 4, 5, 9 |
| Heuristic evaluation checklist (spreadsheet) | Manual review | Each screen scored 0 to 4 on each heuristic by two members | All 10 |

## 8.2 How the tools help find and fix issues

Lighthouse and WAVE give a list of concrete problems tied to an element on the page, so the developer knows what to fix. The manual checklist covers heuristics no tool can measure, such as whether the words match how doctors talk or whether a user can undo an action. Each issue found was added as a Trello card, fixed, and the page was audited again.

## 8.3 Evaluation against each heuristic

| # | Heuristic | How the HMS meets it | Example check or fix |
| --- | --- | --- | --- |
| 1 | Visibility of system status | Success and error messages after every save; status badges on appointments and lab requests | Added a loading spinner while the prescription PDF is generated |
| 2 | Match between system and the real world | Medical terms doctors use: chief complaint, vitals, dosage, frequency | Changed the label "Freq" to "Frequency (e.g. 1+0+1)" |
| 3 | User control and freedom | Cancel buttons on every form; prescriptions can be cancelled with a reason | Added "Back to schedule" from the diagnosis form |
| 4 | Consistency and standards | One shared component set and theme; same button colours and positions on all screens | Made all primary buttons appear on the right |
| 5 | Error prevention | Only free slots selectable; allergy warning; vital sign range checks | Date picker blocks past dates for booking |
| 6 | Recognition rather than recall | Medicine autocomplete; patient summary shown on every clinical screen | Allergy banner always visible on diagnosis and prescription pages |
| 7 | Flexibility and efficiency of use | Filters and search on lists; keyboard Tab order on forms | Doctor can open the diagnosis form directly from the schedule |
| 8 | Aesthetic and minimalist design | Each role sees only its own menu items | Removed unused fields from the registration form |
| 9 | Help users recognize, diagnose and recover from errors | Messages say what is wrong and how to fix it, next to the field | "Temperature must be between 30 and 45 °C" instead of "Invalid input" |
| 10 | Help and documentation | Help text under complex fields and a short user guide per role | Tooltip explaining the 24-hour edit rule on diagnoses |

**[Insert screenshot 8.1: Lighthouse accessibility report for the doctor schedule page]**

**[Insert screenshot 8.2: WAVE or axe report showing issues found before fixing]**

**[Insert screenshot 8.3: the same page after the fixes]**
