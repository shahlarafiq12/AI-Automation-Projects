# Week 6 Testing Report

## Changes
- Beginner: inputs for business, topic, audience, platform and tone; structured prompt; human edit/approve step; retry and invalid-output error.
- Intermediate: missing-information check (incl. new test inquiry), retry and error handling on AI and Sheets steps. Replies are never sent to customers; approval is recorded in the sheet.
- Advanced: unavailable-information message, retry and error fallback, human approval, log. Diagram: Week6_Advanced_Workflow_Diagram.png

## Code logic tests (run outside n8n with mock data)
| Test | Result |
|---|---|
| Invalid AI output shows a clear error | Pass |
| Human edit and approval are applied | Pass |
| Missing email is flagged | Pass |
| Failed AI reply is flagged | Pass |
| Failed classification becomes Unclassified | Pass |
| Failed response step gets a fallback text | Pass |

## Workflow tests in n8n
Pending. Record results in Week6_Test_Cases.xlsx and summarise here.

## Limitations
- The calendar is downloaded as Excel; start date is fixed at 2027-01-04.
- Error rows in the sheet need manual handling.
