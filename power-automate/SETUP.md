# Setting up version 2 of the Facility Request flow

Version 2 adds four things:

1. **The approval shows the whole request.** The title reads "Facility: Activity - Facility - Date". The details list the facility, dates, times, group size, equipment, person in charge and requester, plus a link to the SharePoint item.
2. **The requester gets emails.** A receipt right after they submit, then an "Approved" or "Not approved" email that includes your comments.
3. **Every form answer is saved.** New columns hold the facility, times, group size, equipment, requester email and your comments. Each row is titled "Activity, Facility, Date" instead of "Facility Request".
4. **Double bookings are flagged.** Before the approval goes out, the flow looks for approved requests for the same facility on overlapping dates and puts a warning at the top of the approval. Approved events are added to a shared Outlook calendar.

Plan on about 45 minutes. Do the steps in order. You need to be an owner of the SharePoint site and the flow.

---

## Step 1. Add the new SharePoint columns

Open the **South High Facility Requests** list.

The flow finds columns by their *internal* name, which SharePoint sets from the name you type the first time and never changes. So type each name **exactly as shown, with no spaces**. You can rename the display name afterward.

For each row below: click **+ Add column** > **Single line of text** > type the name > **Save**.

| Type this name (no spaces) | What it holds | Optional display name afterward |
|---|---|---|
| `Facility` | Space requested | Facility |
| `StartTime` | Start time | Start Time |
| `EndTime` | End time | End Time |
| `GroupSize` | Size of group | Group Size |
| `Equipment` | Equipment / facility needs | Equipment |
| `RequesterEmail` | Who submitted the form | Requester Email |
| `ApproverComments` | Your comments when you approve or deny | Approver Comments |

All seven are plain **Single line of text**, on purpose: it accepts whatever the form sends, so a typo in the form never breaks the flow.

To rename one later: click the column header > **Column settings** > **Edit** > change **Name** > **Save**. The flow keeps working.

To check an internal name: click the column header > **Column settings** > **Edit**, and look at the end of the browser address: `...Field=StartTime`. It must match the table.

## Step 2. Create the shared Facilities calendar

1. Open **Outlook on the web** as the account that runs the flow (Terrence_Banks@kernhigh.org today).
2. Go to **Calendar**. In the left pane, next to **My calendars**, choose **...** > **Add calendar** > **Create blank calendar**.
3. Name it **South High Facilities** and save.
4. To share it: right-click the calendar > **Sharing and permissions**. Add staff (or a staff group) with **Can view all details**. Add custodial and the AP with **Can view all details** too, or **Can edit** for anyone who should be able to move events.

## Step 3. Import the new package

1. Go to **make.powerautomate.com** > **My flows** > **Import** > **Import Package (Legacy)**.
2. Upload `power-automate/import-this/SHSFacilityRequest26-27_v2.zip`.
3. Under **Related resources**, for each connection click **Select during import** and pick your existing connection:
   - **Microsoft Forms**: your account.
   - **SharePoint** (listed twice): your account both times.
   - **Standard approvals**: your existing approvals connection.
   - **Office 365 Outlook** (new): pick your account, or click **+ Create new** if none is listed, sign in, then come back and click **Refresh list**.
4. For the flow itself, choose **Update** to replace the current flow, or **Create as new** if you want to keep the old one running until this is tested. If you create a new one, turn the old one off before testing so each form response isn't handled twice.
5. Click **Import**.

If you need to go back, the old package is still at `power-automate/original-export/`.

## Step 4. Point the flow at the right form questions

The old flow only read four form questions (Activity, Person in charge, Start date, End date). The export doesn't say which internal ID the other questions use, so they must be picked once in the designer. Everything is in one step, so you only do this once.

1. Open the flow and click **Edit**.
2. Click the step **Request details**. You'll see a small block of fields. Each value that contains `SETUP_PICK` needs replacing.
3. For each of these lines, click into the value, delete it, then use the lightning-bolt (dynamic content) button and pick the matching question under **Get response details**:

   | Line | Pick the form question for |
   |---|---|
   | `"Facility"` | Facility / space requested |
   | `"StartTime"` | Start time |
   | `"EndTime"` | End time |
   | `"GroupSize"` | Size of group |
   | `"Equipment"` | Facility needs / equipment (see note) |

   **Equipment note:** this line has extra code that turns `["Microphone","Scoreboard"]` into `Microphone, Scoreboard`. Don't delete the whole value. Click the expression, find the text `SETUP_PICK_EQUIPMENT_QUESTION`, and replace it with the question's ID. To find the ID, add the Equipment question anywhere as dynamic content, hover it (or open **Code view**), and copy the code that looks like `r1a2b3c...`. Then delete the temporary one. If that's too fiddly, replace the whole value with the question itself; the list will just show with brackets.

4. Leave the Activity, PersonInCharge, StartDate, EndDate and RequesterEmail lines alone. They already work.

## Step 5. Pick the calendar

1. Still in **Edit**, open the **Condition** step, then the **True** (approved) side.
2. Click **Add to facilities calendar**.
3. In **Calendar id**, open the dropdown and choose **South High Facilities**. (It currently says `SETUP_PICK_FACILITIES_CALENDAR`.)
4. Optional: in **Required attendees**, add the custodial lead's email so they get the event too. Separate several addresses with semicolons.
5. Click **Save**. Fix anything the flow checker flags before going on.

## Step 6. Test it (do not skip)

Use test data, and do all three:

1. **Approve test.** Submit the form for a made-up event in the Gym next month.
   - Within a minute you should get a receipt email (from the flow's account) and an approval.
   - The approval title shows the activity, facility and date, and the details list everything. The link opens the SharePoint item.
   - The SharePoint row has a readable title and every new column filled.
   - Approve it with a comment. Check: list says Approved, the comment is in Approver Comments, the requester gets an "Approved" email with your comment, and the event is on the South High Facilities calendar at the right time.
2. **Double-booking test.** Submit a second request for the **same facility and date**. The approval should start with **WARNING: possible double booking** and name the first event. Deny it with a reason.
3. **Deny test.** Check the list says Denied, and the requester gets a "Not approved" email showing your reason.

Then delete the test rows and the test calendar event.

If a step fails: open the flow > **28-day run history** > the failed run. The red step shows the error. The most likely causes are a column internal name that doesn't match Step 1, a form question left on `SETUP_PICK`, or a time the calendar can't read (see below).

---

## Good to know

- **Times.** The calendar step reads times like `7:30 AM` or `3:00 PM`. If your form's time questions are free text, people may type "7:30ish" or "after school", and the calendar step will fail for that request (the list update and emails still go out). Making the time questions dropdowns, such as every 30 minutes, prevents this. A blank time becomes an all-day block.
- **Multi-day events** go on the calendar as one block from the first day's start time to the last day's end time.
- **The double-booking check compares dates, not times.** Two approved events in the same space on the same day are both listed, even if one is morning and one is evening. You decide.
- **Facility names must match exactly** for the check to work. If the form's Facility question is a dropdown, this is automatic.
- **Requester email comes from the form's sign-in.** The form must be set to "Only people in my organization can respond" and record names. If it's anonymous, the receipt and decision emails have no address. The approval still goes out.
- **Emails come from the account that owns the Outlook connection** (you, today). Replies come back to that mailbox.
- **Comments.** Microsoft's basic approval can't force a comment on Deny. The approval reminds you to add one; if you don't, the requester is told no reason was entered and to reply to ask.
- **Not changed yet** (from the audit): a 7-day approval timeout, a backup approver, failure alerts, and the printable form. Those are next.
