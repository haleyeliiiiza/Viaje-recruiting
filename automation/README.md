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

## Done Nov 30 (n8n reconnected)
- Month end report: drafts 5:00 PM MST on the last day of the month (cron 0 17 28-31, only continues if tomorrow is the 1st), covers the month that is ending.
- Kixie: Touchpoints Person is the applicant found by phone (blank if none); call notes are "<M/D> Called: <outcome>" with no initials.
- New Hires To In School Tab: Planet and On School Chat start Unestablished, the four meeting columns start No.

- Daily Activity Plan on Fridays: no contact lists; meetings plus an end-of-week checklist (update School Progress, Set Up Kit Status, Meeting Attendance, check all tracking sheets). The MIA batch was removed from Fridays.
- Monday emails: someone Booked for onboarding/career (Onboarded or Attended Career Meeting = Booked) is told to attend the meeting they are booked for (no booking link) and asked to reply whether they will attend; the Monday emails will be redrafted when Haley says so after her workbook changes.

## Still to do
- Email Tracker tab (AO Kaizen Recruiting Workbook, created Nov 30; columns Date drafted, Email type, Name, Email, Subject, Status, Date sent, Workflow, Notes): add a logging step to the workflows that draft onboarding, reschedule (missed interview, follow up, cancelled, missed meeting), agent expectations (Monday) and report (weekly, monthly, projection) emails so each draft is added as a row. Waiting on the n8n connection to be re-authorized. Onboarding drafts already run Mon-Fri 9 AM for hires dated 11/30/2026 or later who have not had one; Haley asked whether earlier hires should be included.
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

## Done Dec 1
- MIA Follow Up Email Drafts (`xDwLGMrjY5zgrK9u`): weekdays 8am Regina. Drafts a check-in email (cc Jessica) to everyone on the MASTER MIA tab in the five active sections (Resuming at Later Date, Inactive / Expired Pre Licensing Course, Not Enrolled, No Response, Miscellaneous), resends to anyone whose last "MIA follow-up" row on the Email Tracker is 30+ days old. First 124 drafts created Nov 30. Logged on the Email Tracker.
- Daily Activity Plan: Wednesdays now include "MIA follow-up calls": 20 people from those sections not called in the last 7 days (a note line containing a date and "call"), in section order, longest since last call first. Fridays still have no contact lists.
- Email spelling: license / licensing everywhere (a "Spelling Fix License" step before the Gmail node in the Monday, onboarding, daily plan, projection and monthly workflows).
- Email Tracker logging added to the 8 email workflows (see earlier notes).
- New hires start with Planet Status "Not Added". Monday emails: exam dates in a note win over "rewrite/failed" words, exams after this week say keep studying, career-attended people only need the onboarding meeting.
- Reminders (Dec 1): the evening-before reminders workflow (`EroXOio6lJQRy3Us`) now drafts at 5pm MST (was 8pm) and every reminder draft is logged on the Email Tracker (type "Reminder"). The hour-before final interview reminders (`DgjirswAtRfz06eA`, every 15 minutes) are logged too.
- Kixie: all calls log as "No answer" unless the disposition is Booked or Not Interested; today's Touchpoints rows and "11/30 Called:" notes were updated to match.
- Track Replies To Agent Expectation Emails (`ZTjMfTsDuygBn7Jr`): every 3 hours 7am-7pm Regina. Finds replies in Gmail to the Monday expectation emails (subject "AO Globe Life New Agent Expectations", not from Haley) and writes the first reply date in the Email Tracker column J "Date replied" for that person's row. First run marked 14 replies (Nov 30). It does not change the Last Response column on the sheets.
- Track Replies (Dec 1): also sets "Last Response / Meeting" on the In School and Licensing tabs to the latest reply date (M/D), only when it is newer than what is already there. On the first run every replier already had 11/30, so nothing was changed.
- Add Reminder Email Notes (`C51NjisslrgOSs6N`): every 30 minutes, looks at your Gmail Sent folder for final interview and onboarding/career meeting reminders from the last 2 days and adds "<M/D> HW - Reminder email sent (Onboarding meeting / Career meeting / Onboarding and Career meetings / Final interview)" below the person's notes: SCHD FINALS (that interview row), AO Questionnaires, AO Careers, HW Applicants and Interviews for final interview reminders; the In School tab for meeting reminders. Once per person per day.
- Reminders fix (Dec 1): the 5pm MST evening reminders workflow now also reminds anyone on SCHD FINALS for tomorrow who is not in the Finals Bookings table (people rescheduled or added by hand): Tuesday 11:00 AM MST, Thursday 6:00 PM MST, same Zoom link. Skips people already reminded today (Email Tracker), with Show/Hired filled in, or a cancelled note. Dec 1 drafts were created for Alexis Dall, Vendla Taylor, Janvier Grant, Julie Bushong and Tenea Manning.
- Monthly review fix (Dec 1): hires now come from every tab, once per person, by hire date: In School, Licensing, Coded and MIA tabs (Hire Date column), the HMG hires sheet, and SCHD FINALS hired (final interview date if no hire date). This adds vendor hires with no final interview (for example BV - Jackpot) and hires since moved to MIA. "Coded in <month>" now reads the month headings on the CODED tab (it read the wrong columns before and always showed 0). The Hired box is labelled "Hired from interviews". A "Report Month" node holds an optional force date (for example 2026-10-31) to make a report for a past month. Sample reports for Sep, Oct and Nov were sent to Haley's drafts.
- Signature (Dec 1): every email workflow now swaps the short signature for the full one (address, office phone, websites, tagline; no logo) in a "Spelling Fix License" / "Spelling And Signature" step before the Gmail node: Monday, onboarding, daily plan, projection, monthly, weekly report, missed final interview, missed meeting, cancellation, evening and hour-before reminders, MIA.
- New Hires To In School Tab (Dec 1): fills the row by column heading (a new "Attended Code Meeting" column had shifted Direct Manager). HMG hires always get Direct Manager Bruce. Kennon Smith's row was corrected.
- Update Email Tracker Sent Status (`Iq7skGEFFNyCJNub`): every 30 minutes, matches your Gmail Sent folder (last 10 days, subjects starting AO Globe Life or Viaje Recruiting) to Drafted Email Tracker rows (same recipient and subject) and sets Status Sent and the date sent.
- Hour-before final interview reminders cancelled (Dec 1): workflow `DgjirswAtRfz06eA` (Finals Reminders Evening Before And Hour Before) is unpublished. Only the evening-before reminders (5pm MST workflow `EroXOio6lJQRy3Us`) are drafted now.
- Friday weekly report (Dec 1): hires now counted from every tab (same method as the monthly review), the Hired box is labelled "Hired from interviews", and a "Report Week" node can hold a force date (for example 2026-11-27) to make a report for a past week. A sample for Nov 23-27 was sent to Haley's drafts.
- Signature (Dec 2, Haley): all emails use the short signature (name, titles, AO Globe Life - AIL Division, cell; no address or logo). This replaces the full-signature change from Dec 1. The same step is on every email workflow plus the invoice emails (Short Signature node).

## Dec 2 updates
- Meeting times in emails are labelled "MST (Vancouver time)" (still UTC-7 clock times, not Pacific). The "Spelling Fix License" / "Spelling And Signature" step in each email workflow adds " (Vancouver time)" after every MST; hour-before reminder workflow `DgjirswAtRfz06eA` stays unpublished (cancelled).
- Signature: the SHORT signature (name, Benefits & Quality Specialist, Hiring Manager, AO Globe Life - AIL Division, cell) is used for all emails.
- Mashala Haidarian is excluded from the code projections in the Tue/Fri projection email (`kJy5pOV2jEm3TnWw`, list `NO_PROJ` in "Build Projection Update"); she still appears in her licensing section. The "Have NOT Applied for License" group is shown as "Passed exams, have NOT applied for license" in that email.
- Onboarding drafts (`hN8IsCHZVCjBynDD`) now also run 2 hours after each final interview (Tue 11:00 AM / Thu 6:00 PM Mountain, so 1:20 PM Tue / 8:20 PM Thu Mountain); New Hires To In School Tab (`8ClFCL4r0qVc9B91`) also runs 2 hours after finals (20 minutes earlier). Daily 6:30 AM (school tab) and 9:00 AM (onboarding) runs stay for HMG hires.
- Onboarding email wording: after "complete 50% of your course each week", Canada gets "By the career meeting on Friday ... complete 1 module (for example Ethics)", USA gets "... complete 25% of your course".
- Vanessa (vanessapglobelife@gmail.com) is copied on the Monday expectation emails ("Add Vanessa CC" step, Direct Manager = Vanessa) and on onboarding emails to hires she manages (Direct Manager Vanessa on the In School tab or a VP source). Onboarding also picks up Vanessa's hires that are only on the In School tab (hire date 11/26 or later, blank hire date counts as today), which covers Paul Purba and Karmen once Karmen has an email on the tab.
- Move Completed Exam And Issued License Rows (`sv5OQaHzjvY44k7R`, Mon-Fri 6:45 AM): school tab Exam Progress exactly "Completed" -> row moves to the top of "Have NOT Applied for License" on the Passed Exam tab (skipped if the email is already there) and is removed from the school tab; Passed Exam tab License = DONE (Applied / Have NOT Applied groups) -> row moves to the top of "License Issued - Agent Number Requested" with the Agent # cell highlighted yellow. First run found nothing to move.
- Update Email Tracker Sent Status (`Iq7skGEFFNyCJNub`) confirmed working: Drafted rows are set to Sent every 30 minutes.
- Meeting Attendance: New Agent Support meeting rows added (12/2/2026) for Tamara Doss, Esther (Emma Monroe) Maoh, Samantha Adams, Kyle Elder, Billy-Joe Hawkins, Elizabeth (Lizzy) Gaines, Maria Guadalupe Jaramillo-Rangel, Mandy Lee Moar.
- Dashboard text now says "license"/"licensing" (live copy and dashboard/index.html).
- Onboarding email course item (Dec 2) now reads: "Pre-licensing course: By the career meeting on Friday, <date>, please complete 1 module of your course (for example Ethics). You are expected to complete 50% of your course each week." USA hires get "please complete 25% of your course" in place of the module. Replaces the earlier order (50% first). Sample Canada and USA drafts were sent to Haley's Gmail.
- Stephen Lee Davey is left out of the Tue/Fri projection email completely (`EXCLUDE` in "Build Projection Update", next to `NO_PROJ` for Mashala Haidarian).
- Last Response / Meeting (Dec 2): Track Replies workflow (`ZTjMfTsDuygBn7Jr`) now runs hourly 7am-7pm Regina and sets the column (M/D, only when newer) from ANY email received from the person in the last 14 days (not just replies to the Monday emails) and from Meeting Attendance rows with Attended = Yes (matched by name). Applies to the In School and Passed Exam tabs. Email Tracker "Date replied" still only uses replies to the expectation emails.
- Away skip (Dec 3): Monday workflow node "Add Vanessa CC" has a SKIP map (email -> date). Jasprit Randhawa-Takhar (roop_r89@hotmail.com) gets no Monday email until 12/13, so Monday 12/7 is skipped and 12/14 is drafted. Add more people to that map when someone is away.
- Last Response date format (Dec 3): the automation wrote dates as text (RAW), which showed a leading apostrophe in the cell. It now writes real dates (USER_ENTERED) and sets the cell format to M/d, so cells look like 12/2 with no apostrophe. Existing text dates on both tabs were converted the same way.
- Personal plan override (Dec 3): Monday workflow node "Add Vanessa CC" also has a PLAN map (email -> until date, course line, finish-date ask). Christy Burke (cburke1249@gmail.com, moving from MIA back to In School) gets, for Monday 12/7 only: "Pre-licensing course: you plan to restart next week and finish your last module (module 4 of 4) by Christmas, December 25, then book your licensing exams..." and the finish-date question reworded to her last module. She must be moved to the In School tab before Monday for her email to be drafted.
- Friday progress line (Dec 3): Daily Activity Plan (`mzTaJscUyHrn4z2c`) Fridays now show a green line under the focus box: "Progress this week: X of Y people in the pipeline (N%) responded or attended a meeting since Monday. Z have not been reached yet." (responded = Last Response on/after Monday or attended New Agent Support). Sample drafts for Thursday 12/3 sent to Haley's drafts.
- Thursday pipeline list (Dec 3): the sentence "X of Y have responded or attended." is bold, and the list is sorted by longest time since last contact first (no date = top; ties: closest to coding first). Daily Activity Plan `mzTaJscUyHrn4z2c`.
- Day 1-8 attendance (Dec 3): the Track Replies workflow (`ZTjMfTsDuygBn7Jr`) now also reads the "AOS Day1-8 Training Attendance" sheet (id 1w1eBqL11oJbUGEJmD3NWySt-GiCoLmCkaglQ_FnfwaU, tab "Dec 2026", columns UPLINE, AGENT NAME, DAY 1..DAY 8 = YES/NO) and sets Last Response / Meeting to the latest training day marked YES (Day 1-4 = Dec 1-4, Day 5-8 = Dec 8-11; dates are hard-coded in the Match node, update them for the next training month and tab name). Names matched by first + last name, brackets ignored.
- Quota fix (Dec 3): that workflow's Gmail step now returns every received email, so the sheet-reading HTTP nodes have executeOnce on; without it each ran once per email and hit the Sheets quota. Keep executeOnce on any read node placed after a many-item step.
- Friday managers report (`EzpJzLE7BlptxXS9`): sample sent to Haley's drafts Dec 3 for review; changes pending from Haley.

## Friday managers report: Pipeline update (Dec 3, 2026)
Workflow `EzpJzLE7BlptxXS9` now has a "Pipeline update" section: a table of people per stage (In School and Passed Exam tabs, Ineligible left out) with how many were Contacted and Responded this week (Mon-Fri of the report week). Responded = Last Response / Meeting date this week (covers emails and meetings). Contacted = responded, or a note dated this week, or the Monday expectation email sent this week (Email Tracker). New node Read Email Tracker; School and Licensing reads widened to include Last Response and Notes. Definitions may be adjusted after Haley's review.

## Friday managers report additions and move tracking (Dec 3, 2026)
- Report subject is now "Viaje Recruiting Weekly Report: Nov 30-Dec 4" (Mon-Fri of the report week). Tracker log row uses the same subject.
- New sections in `EzpJzLE7BlptxXS9`: Luis AO Questionnaires Summary (all tabs of the AO Questionnaires sheet, one row per email; status from Progress column, added this week = Date filled out, interviews booked = Booked date), Coded this week (Coded tab Coded Date; 0 if none), MIA update (five active MIA groups: people / contacted / responded), Moves this week (from the Pipeline Moves tab). Nodes: Add MIA Table, Add Applicants And Moves, List Questionnaire Tabs, Read Questionnaire Data, Read Pipeline Moves.
- Track Pipeline Moves Daily (`B5EXgLhwvaYtralP`): 6:30 AM Regina daily. Reads the In School, Passed Exam, Coded and MIA tabs, saves where each person sits (by email) in the hidden "Pipeline Snapshot" tab, compares with yesterday and appends a row to the "Pipeline Moves" tab (Date, Name, Email, From, To, Type: To MIA / From MIA / Within MIA / Stage change / New / Removed). First run on Dec 3 saved the starting snapshot (no moves). Stops without changing the snapshot if a tab read looks empty.

- MIA responses fix (Dec 3): the reply tracker (`ZTjMfTsDuygBn7Jr`) now also fills Email Tracker "Date replied" for MIA follow-up rows. The weekly report's MIA update counts a reply if the person's Last Response is this week or their MIA follow-up email got a reply this week, and adds a "Moved out of MIA after our follow-up" row for people emailed from the MIA list this week who are no longer on the MIA tab. Dec 1 backfill found 9 replies (5 already moved to In School: Christy Lee-Anne, Amber Lovins, Cassandra Woodard, Aleia Peoples, Alexis Castillo). Reply lookup only covers the last 2 days of Gmail, so replies are picked up within that window.

- AO Careers Summary and status changes (Dec 3): the weekly report has an "AO Careers Summary" (HW sheet Applicants tab: people per Progress status, moved to that status this week, added this week, contacted via dated notes). The Luis AO Questionnaires Summary column is now "Moved here this week". Both come from the Track Pipeline Moves Daily workflow (`B5EXgLhwvaYtralP`), which now also snapshots the Applicants tab (key ao:email) and all AO Questionnaires tabs (key lq:email) and logs AO change / AO new / AO removed / LQ change / LQ new / LQ removed rows on the Pipeline Moves tab. Baseline saved Dec 3 (nothing counted as new). It also runs Fridays 1:25 PM Regina so the 2 PM report has that day's changes. Applicants added to the sheet later show as "added to the sheet" in that week's report.
