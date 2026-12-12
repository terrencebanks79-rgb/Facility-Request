# South High Facility Request

Files for the South High School facility request process: a Microsoft Forms + SharePoint + Power Automate approval flow, and a sample completed request.

## Contents

- `power-automate/` – Exported Power Automate flow **South High Facility Requests - Site Owned Clean**
  - `import-this/` – **version 2** package (import this). Set it up with `SETUP.md`.
  - `SETUP.md` – step-by-step setup and testing for version 2
  - `original-export/` – the original ZIP export, kept so you can roll back
  - `source/` – version 2's extracted files, for reading and comparing versions
  - `FLOW-ANALYSIS.md` – what the flow does, known gaps, and a test plan
  - `README.md` – import notes
- `sample-request/` – a sample completed facility request (HTML and PDF)

## How the flow works

1. Staff submit the Microsoft Form.
2. The flow saves every answer to a new row in the South High Facility Requests SharePoint list, titled "Activity, Facility, Date", as Pending Approval.
3. The requester gets a receipt email.
4. The flow checks for approved bookings of the same facility on overlapping dates.
5. The approver gets an approval that shows the full request, any double-booking warning, and a link to the row.
6. The row is updated to Approved or Denied with the approver's comments, and the requester is emailed the decision.
7. Approved events are added to the shared South High Facilities calendar.

See `power-automate/FLOW-ANALYSIS.md` before importing or sharing.

## Note

The export contains internal IDs, a SharePoint address, and an email address. Keep this repository private.
