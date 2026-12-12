# Flow analysis

Based on the supplied export; no tenant access, run history, form schema, list schema, or live test was available.

## What it does

1. A Microsoft Forms response triggers the flow. It retrieves the same response twice.
2. It creates an item in the South High Facility Requests SharePoint list with a fixed title, activity, person in charge, start date, end date, and Pending Approval status.
3. It sends an approval to the configured approver.
4. If the approval outcome equals `Approve`, it updates that item to Approved. Otherwise, it updates the item to Denied. Both branches set request status and approval decision and use the created item's ID.

## Findings and next checks

- The export maps the date fields from the second response-details action. The form question identifiers and SharePoint column requirements cannot be verified from this package. Test a real response and inspect Create item inputs and outputs, especially both dates.
- Both branches now include Approval Decision. Verify both paths with separate test submissions and confirm that existing required SharePoint fields are preserved after each update.
- The approval has a generic title and no request details in its configured inputs. The approver may need to open the list or the approval action should include the event information.
- Every successful approval outcome other than `Approve` follows the denied branch. Confirm this matches the desired handling for all possible outcomes.
- No requester notification, calendar event, document creation, or explicit error-handling action appears in this export. The duplicate response lookup may be unnecessary, but verify mappings before removing it.
- Two SharePoint connection references appear in the flow. During import verify that both point to accounts with the intended list permissions.
- The form, site, list and approver are hard-coded. They will need destination-specific changes when sharing with another school.

## Suggested test

Submit one sample request and approve it; verify the list values and status. Submit another and deny it; verify that branch. Inspect the run history for errors and confirm the approver receives enough information. Use test data and check both SharePoint connections. A successful import alone does not prove the workflow works.

## Version 2 changes (Dec 2026)

Version 2 (`import-this/`) addresses audit items 5, 7, 8 and 9. It has not been imported or run in the tenant.

- **One read of the form.** The duplicate `Get response details` step is gone. A new `Request details` step reads every answer once; all later steps use it. Five form questions (facility, start time, end time, group size, equipment) have placeholder IDs because the export didn't include them, and must be picked in the designer (SETUP.md, step 4).
- **Create item** writes a readable title and seven new text columns (Facility, StartTime, EndTime, GroupSize, Equipment, RequesterEmail, ApproverComments). These columns must exist first.
- **Receipt email** to the requester (`body/responder`) after the item is created. If it fails, the flow continues.
- **Double-booking check.** `Find overlapping bookings` gets Approved items with the same Facility whose StartDate/EndDate overlap; `Conflict warning` builds the text shown at the top of the approval. Compares dates only. If the lookup fails the approval still goes out, with a note that the check didn't run.
- **Approval** has a specific title, the full details in Markdown, and a link to the SharePoint item.
- **After the decision**, the first responder's comments are saved to ApproverComments and emailed to the requester with the outcome. Approved requests are also added to an Outlook calendar (`Add to facilities calendar`, calendar picked in the designer). The calendar step parses times like "7:30 AM" with en-US rules in Pacific time.
- **New connection:** Office 365 Outlook (`shared_office365`), added to the package manifest, apisMap and connectionsMap.

Still to test in the tenant: package import with the new Outlook connection; the OData filter on the Facility, RequestStatus and date columns; how the form's time answers parse for the calendar; and the approval comments field on Approve and Deny.
