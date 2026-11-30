# Viaje Recruiting: everything that runs (as of Nov 29, 2026)

All times are America/Regina. "Draft" means a Gmail draft that Haley reviews and sends. Only the Daily Activity Plan sends an email by itself, and it is OFF.

## n8n workflows that are ON

| Workflow | When | What it does |
|---|---|---|
| Friday Management Weekly Report Draft (`EzpJzLE7BlptxXS9`) | Fridays 2:00 PM | Draft "Viaje Recruiting Weekly Hiring Report" to Bruce, Alex, Jessica: final interviews, day table, hires by source (BV - HMG merged, alphabetical). |
| Monthly Recruiting Review Draft (`nQPSlNCwMejtliAu`) | 1st of the month 7:00 AM | Draft "Viaje Recruiting Monthly Hiring & Pipeline Review - <Month>" of the month that just ended: finals vs last month, weeks (Sun-Sat), hires by source, pipeline stage counts, coded this month. Same recipients. |
| Monday New Agent Expectations Drafts (`6VmALdtr1rxs8ln2`) | Mondays 7:00 AM | One draft per new hire (cc Jessica) with their weekly plan, replies, and the Tuesday New Agent Support Meeting. |
| Missed Final Interview Email Drafts (`kv8xYUEAoqiOOFbS`) | Wed and Fri 9:00 AM | Draft to anyone with Show = No on SCHD FINALS (cc Jessica), once per person per interview. Also a follow-up draft 14 days later if they did not reschedule. |
| Calendly Final Interview Cancellations (`lLLOBraZ41txtmVs`) | On each cancellation | Adds the dated Cancelled interview note on all sheets and drafts a reschedule email (cc Jessica). |
| Finals Reminders Evening Before And Hour Before (`DgjirswAtRfz06eA`) | Before each final interview | Reminder emails to booked candidates. Not re-checked today. |
| Calendly Finals To Bookings Table (`U0qQ0CyKvJ147psC`) | On every Calendly booking | Saves the booking, writes the date into "booked date" on the questionnaire sheet, adds the interview to the upcoming rows at the top of SCHD FINALS (Show and Hired left blank). |
| Questionnaire Missed Interview Progress (`1FVzgsWKY6NKpxgc`) | Wed and Fri 8:45 AM | Sets Progress to "Missed Interview" (blank only) and "Hired" (BV - Luis Qairs hires) on the AO Questionnaires sheet. |
| New Hires To In School Tab (`8ClFCL4r0qVc9B91`) | Mon-Fri 6:30 AM | Adds new HMG hires and SCHD FINALS hires (Hired = Yes) to the top of "Enrolled in Pre Licensing Course"; HMG hires get manager Bruce. |
| Onboarding Email Drafts For New Hires (`hN8IsCHZVCjBynDD`) | Mon-Fri 9:00 AM | Draft "AO Globe Life AIL Division Onboarding" (cc Jessica) to each new hire (Hired = Yes on SCHD FINALS or added to the HMG sheet, from 11/30/2026 on), Canada and USA versions, once per person. Details in onboarding_email.md. |
| Calendly Meetings To Attendance Tab (`5vsC5qR50kzwcW67`), Meeting And Interview Reminders Evening Before 8pm MST (`EroXOio6lJQRy3Us`), Missed Meeting Reschedule Drafts Fridays 3pm MST (`VDaSEiIo3m8vb7FD`) | Calendly bookings / daily 20:00 / Fri 15:00 MST | Onboarding and career meeting bookings: Booked on the school tabs, Meeting Attendance rows, reminders, reschedule drafts. See meeting_attendance.md. |
| Kixie Call Log To Touchpoints (`oHzlKM6VCqK2wHws`) | Webhook | Logs each Kixie call to the Touchpoints tab. Waiting for Kixie to be pointed at the webhook address. |

| Daily Activity Plan Email (`mzTaJscUyHrn4z2c`) | Mon-Fri 7:00 AM | Sent (not a draft) to Haley and Jessica: meetings, focus of the day, and who to contact. Turned on Nov 29. |

## n8n workflows that are OFF (built, waiting)

| Workflow | Plan |
|---|---|
| Projection Update Drafts Tuesday And Friday (`kJy5pOV2jEm3TnWw`) | ON since Nov 29: Tue and Fri 8:00 AM Gmail draft to Alex and Jessica (code projection month, status, code meeting) for Haley to review and send. |

## One-time or old (OFF, done)
- One Time Add Upcoming Calendly Interviews (`1j1Pf3JLm68uSlnj`): filled the 8 upcoming interviews.
- One Time Fill Luis Qairs Phone And State (`6uxyQw2oJpKnpuyD`): filled phones, states and emails on SCHD FINALS.
- Missed Interviews November Drafts One Time (`ndqGfPIKrXfuT5LN`), Six Stage Email Samples For Review (`R4cawVrveWPoOuz4`), Weekly Management Report Draft Nov 23-27 (`EQZQVCpAkCf6E5K9`).

## Not part of this project (other n8n workflows on the account)
Invoice Book to Finance Hub, Email Invoices to Finance Hub v2, Biweekly Invoice Drafts, Lead & Activity Tracker, My workflow.

## n8n data tables
Finals Bookings (`f2jBVLRbOSKknOxr`), No Show Emails Drafted (`z5QazssxMPZMegUz`), Pipeline Stage Snapshot (`NOSzXNHD9blVPeHr`, no longer used).

## Google workbook (AO Kaizen Recruiting Workbook)
New tabs added today: Touchpoints (calls, emails, meetings log) and Attendance (meeting schedule and attendance, Confirmed Yes/No).

## Scheduled tasks (Claude)
None for this project. (Three finished one-time reminders on the account belong to the Lead and Activity Tracker project.)

## Dashboard artifact
https://claude.ai/artifact/GS99jPMUC75m1Dx8XLUQ7P : tabs SCHD FINALS, In School, Passed Exam / Licensing, Coded, MIA, All Candidates, Outreach (was Activity Plan; the old weekly plan was removed). Code in `dashboard/index.html`, data sources in `dashboard/sources.json`.

## Notes in this folder
daily_activity_plan.md, weekly_management_email.md, monthly_review.md, monday_hire_emails.md, projection_update.md, final_interview_emails.md, new_hires_to_school_tab.md.

## Still to do
- HMG hires booked for onboarding/career (Onboarded or Attended Career Meeting = Booked on the In School tab): in the Monday emails say "attend the onboarding meeting you are booked for" (no "please book" line) and ask them to reply whether they will attend (Haley, Nov 30). Check whether the onboarding email should say the same. Waiting on the n8n connection.
- New Hires To In School Tab: set Planet Status and On School Chat to Unestablished and the four meeting columns to No on every new row (the code already writes No for Onboarded, Career, Bruce and Day 1-8; the On School Chat cell is written blank and needs to say Unestablished).
- Kixie call notes: change the note text in the Kixie workflow ("Build Call Updates" code, `const note = stamp + ' HW - Called: ' + label`) to `stamp + ' Called: ' + label` (date only, no initials; Haley, Nov 30). The 4 notes already written were fixed by hand. Waiting on the n8n connection to be re-authorized.
- Kixie call log: the Person column showed the Kixie user (Haley Walker) because Kixie's fname/lname are the caller's. Change the Kixie workflow to find the applicant by phone number (AO Questionnaires, AO Careers, HW Applicants) before writing the Touchpoints row and put the applicant's name in Person (blank if not found). The 7 calls logged on Nov 30 were fixed by hand. Waiting on the n8n connection to be re-authorized.
- Email Tracker tab (AO Kaizen Recruiting Workbook, created Nov 30; columns Date drafted, Email type, Name, Email, Subject, Status, Date sent, Workflow, Notes): add a logging step to the workflows that draft onboarding, reschedule (missed interview, follow up, cancelled, missed meeting), agent expectations (Monday) and report (weekly, monthly, projection) emails so each draft is added as a row. Waiting on the n8n connection to be re-authorized. Onboarding drafts already run Mon-Fri 9 AM for hires dated 11/30/2026 or later who have not had one; Haley asked whether earlier hires should be included.
- Month end report (Monthly Recruiting Review Draft): draft at 5:00 PM MST on the last day of each month instead of 7:00 AM on the 1st (Haley, Nov 30). Needs the report to cover the month that is ending, not the one that just ended. Waiting on the n8n connection to be re-authorized.
- Daily Activity Plan on Fridays (Haley, Nov 30): replace the contact lists with the day's meetings plus a checklist (update school progress, update set up kit status, make sure Meeting Attendance is up to date, check that all tracking sheets are up to date). Waiting on the n8n connection to be re-authorized.
- Licence issued (Haley, Nov 30): on the MASTER- PASSED EXAM- ADMIN-AGENT # tab, when the License cell (column next to Fingerprints/Background Check) changes to DONE, move the row up to the "License Issued - Agent Number Requested" section and highlight the Agent # cell yellow. Build it in the same weekday morning workflow as the move to Have NOT Applied for License. Waiting on the n8n connection.
- Move hires to the next tab (Haley, Nov 30): when the Exam Progress cell (column J on the In School / Testing tab) says Completed, move the row to the MASTER- PASSED EXAM- ADMIN-AGENT # tab, to the TOP of the "Have NOT Applied for License" section (Haley confirmed Nov 30), only when the cell says exactly Completed (a longer note does not count), and remove it from the school tab. Columns are matched by heading name; skip people already on the licensing tab (by email). Planned as a new weekday morning workflow (after New Hires To In School Tab at 6:30). Waiting on the n8n connection. Nobody has Completed in Exam Progress yet, so nothing needs moving by hand today.
- Point Kixie's webhook at the Kixie workflow address (see final_interview_emails.md / daily_activity_plan.md).
- Dashboard "Today" tab with quick logging; Zoom attendance process.
- Emails for people who miss the pipeline, onboarding or career meetings.
- Delete the old [SAMPLE] drafts and emails in Gmail.

## HW - AO Careers candidates (tracking sheet "Path to Partner - Road to 100")
Sheet id `145aQbPQs2rB_FWtprpM-rTiGHJwqEAIkt_74O7gg3w0` (tabs: Applicants, Interviews, School/Exams, Licencing, Coded). HW - AO Careers candidates follow the same rules as BV - AO Careers and BV - Luis Qairs:
- Calendly bookings: someone who is not on the AO Questionnaires sheet but is on the Applicants tab is added to SCHD FINALS with source "HW - AO Careers" (phone from Applicants), and their Applicants Progress becomes "Final Interview Scheduled" (not if Hired, Ineligible, Not Hired or Not Interested). Reschedules move the missed row to the top, as for everyone.
- Questionnaire Missed Interview Progress (Wed and Fri 8:45 AM): on the Applicants Progress column, Show = No (latest interview, last 14 days) sets "Missed Interview" (replaces Final Interview Scheduled, Began Scheduling Final or Invited to Schedule Final); Hired = Yes (last 30 days) sets "Hired".
- Missed Final Interview Email Drafts: also adds the reschedule note to the Applicants tab's column headed "Notes" once that column exists (add it, then ask for the notes of earlier emails to be filled in).
- Daily Activity Plan: Invited / Began Scheduling and Missed Interview applicants are added to the AO Careers contact list (rotating batches of 20 a day), labelled "HW - AO Careers".
- Calendly bookings are also mirrored on the HW sheet's Interviews tab (newest first): a new HW booking goes to row 2 with source "AO Careers"; if the person has an earlier row that was missed or never marked attended, that row is removed and the new row notes "Rescheduled" (needs a column headed "Notes" on that tab).

## Nov 29 notes
- The HW Applicants tab now has a Notes column at the front. Every workflow that reads that tab finds its columns by heading (Source, Email, Notes), so a column added at the front does not shift anything.
- The Daily Activity Plan reads the Meeting Attendance tab. On Thursdays it lists pipeline people who have not replied since Monday or attended Tuesday's New Agent Support Meeting (add that meeting's attendance to Meeting Attendance on Tuesdays, meeting name containing New Agent Support).
- Questionnaire Missed Interview Progress also sets Interview Scheduled (AO Questionnaires) and Final Interview Scheduled (HW Applicants) for upcoming bookings.
