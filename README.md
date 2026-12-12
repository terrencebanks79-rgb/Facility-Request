# South High Facility Request

Files for the South High School facility request process: a Microsoft Forms + SharePoint + Power Automate approval flow, and a sample completed request.

## Contents

- `power-automate/` – Exported Power Automate flow **South High Facility Requests - Site Owned Clean**
  - `original-export/` – the original ZIP export (import this into Power Automate)
  - `source/` – the ZIP's extracted files, for reading and comparing versions
  - `FLOW-ANALYSIS.md` – what the flow does, known gaps, and a test plan
  - `README.md` – import notes
- `sample-request/` – a sample completed facility request (HTML and PDF)

## How the flow works

1. Staff submit the Microsoft Form.
2. The flow creates a row in the South High Facility Requests SharePoint list as Pending Approval.
3. The approver gets an approval request.
4. The list item is updated to Approved or Denied.

See `power-automate/FLOW-ANALYSIS.md` before importing or sharing.

## Note

The export contains internal IDs, a SharePoint address, and an email address. Keep this repository private.
