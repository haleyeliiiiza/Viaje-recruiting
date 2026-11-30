# Daily activity plan email

n8n workflow "Daily Activity Plan Email" (id mzTaJscUyHrn4z2c). Mon-Fri 7am America/Regina. SENDS (not a draft) to haleywalker.ao@gmail.com and jessicareimeraoglobelife@gmail.com, subject `Daily Activity Plan: <weekday, month day>`.
Status: built and sample sent to Haley; schedule NOT active until she approves the sample.

Goal in the email: code 6-8 people per month and move people through the course and licensing faster.

Contents
- Coded this month vs 6-8 (CODED tab section for the month), working days left, plus counts ready to code / licence issued.
- Bottlenecks line: finished course needing exams, passed needing a licence application, waiting on licence.
- Meetings today (MST): Mon 10:00 managers meeting; Tue 11:00 final interview, 13:00 recruiting pow wow with Alex; Wed 14:00 pipeline meeting (tentative); Thu 18:00 final interview; Fri 11:45 onboarding, 12:00 career meeting, 13:00 pow wow with Alex. Day 1-8 training added Dec 1-11 (Tue-Fri 12:00 MST). Final interviews booked today (SCHD FINALS) listed by name.
- Who to contact (School + Licensing tabs, columns found by heading name): closest to coding first; everyone at licence issued / agent # issued always listed, plus anyone with no reply in 7+ days (red). Max 30 shown. Columns: name, manager, stage, last contact, what to ask about.

## Update (candidates, HMG, Kixie direction)
Contact list now has four parts: (1) pipeline people, (2) candidates from the "Bruce Viaje - AO Questionnaires" sheet (id 1Yfr-JRp1JSx7Bamlh_UP32-UV8iuziLkJUqd3Vv_IS0, newest two weekly tabs: not booked, missed interview, or follow-up; last contact read from the dated note lines), (3) AO Careers tab candidates (began or called to schedule a final, or missed one; skips anyone already on the questionnaire sheet), (4) BV - HMG hires (sheet 1UkeCm2YFK8-q_UzZZdgTwG1EI4Ns9CQagvotY_BYbOw, tab 2026) hired in the last 21 days with no confirmed onboarding meeting.
Direction from Haley: texting takes too long. Move to Kixie power dialler lists, Monday expectation emails, and a weekly pipeline meeting (now Tuesdays 2:00 PM MST, moved from Wednesdays on Nov 30) for everyone in the pipeline to give updates. Kixie list format and meeting invite details are still to be confirmed.

## Touchpoints log (single log of calls, emails, meetings)
Decision (Haley): the artifact is the one place to view and update everything; the Google Sheets stay the store so n8n can still read them.
- New tab `Touchpoints` in the AO Kaizen workbook: Date, Person, List, Channel, Outcome, By, Note, Logged at, Phone.
- n8n workflow "Kixie Call Log To Touchpoints" (id oHzlKM6VCqK2wHws) is a webhook receiver: POST https://haleyeliiiiza.app.n8n.cloud/webhook/kixie-calls-3d8d0c8cf4e96c82e16ed652 . It appends one row per Kixie call. Kixie field names are not confirmed, so the mapper looks each value up under several likely names; refine after the first real test call.
- Zoom attendance (onboarding, career, Day 1-8, pipeline meeting): approach to be confirmed (Zoom participant webhook or attendance report into the same log).
- Still to build: dashboard "Today" tab with the four contact lists and quick-log buttons, and a daily-plan rule that uses the log (drop people reached recently, flag two or more missed attempts).

## Decisions (Nov 29)
- Thursday final interview is 6:00 PM MST only (the 1pm was a typo).
- Tuesday 2:00 PM MST (was Wednesday) New Agent Support Meeting is now a confirmed weekly meeting for everyone in the pipeline.
- Daily plan carries Haley's signature block in the HTML (API sends do not add the Gmail signature).
- New-hire onboarding email (to build after the daily plan): trigger is Hired Y/N = Yes on SCHD FINALS; contents to be specified by Haley.

## Attendance tracking (Nov 29)
Zoom account is not accessible, so attendance is tracked by hand in the new `Attendance` tab of the AO Kaizen workbook: Date, Meeting (dropdown: Pipeline meeting, Onboarding, Career meeting, Day 1-8, Code meeting, Final interview), Name, Stage, Manager, Attended (Yes/No dropdown), Reason / note. Zoom ID 604-555-8585 (people put the meeting name after their name).
Idea not built yet: prefill the Wednesday pipeline meeting rows automatically so only Yes/No needs ticking; feed attendance into the daily plan and reports.

- AO Careers (Nov 29): everyone on the list stays in, however old. The daily email shows a rotating batch of 20 (most recent webinar first), so the whole list is reached about every 11 working days. Anyone already on the questionnaire sheet is skipped there.

- MIA (Nov 29): everyone on MASTER MIA rows 1-183 except the "Resigned" section is reached through a rotating daily batch of 15 (section 5 of the email). Order: resuming at a later date, expired/inactive course, not enrolled, no response, other. People already in the pipeline tabs are skipped.

## Daily limits (Nov 29)
Pipeline 50/day, AO Questionnaires 20/day, AO Careers 20/day (rotating batches). MIA only on Fridays, 20 at a time in weekly rotating batches.

- Removed (Nov 29, Haley): the goal boxes (coded this month / ready to code / licence issued) and the "Moving through faster" line, plus the goal sentence in the intro. The email now opens "Here is the activity plan for <date>." then Meetings and the contact lists.

- Nov 29 (Haley): pipeline and AO Questionnaires sections now list everyone (no "N more on the dashboard" cut-off). AO Careers stays at 20/day and MIA at 20 on Fridays, as rotating batches, because those lists are long. Samples for Mon Nov 30 and Fri Dec 4 (with MIA) were sent to Haley only.

## Weekday plan (Nov 29, Haley)
- Mon-Wed focus: book final interviews (Tue 11:00 AM MST, Thu 6:00 PM MST). Lists: AO Questionnaires candidates (everyone), AO Careers (20/day batch), BV - HMG hires to book for onboarding.
- Thursday: pipeline people who have NOT replied to that week's Monday expectation email and did NOT attend the Tuesday New Agent Support Meeting (was Wednesday) (reply = Last Response date on/after Monday; attendance = Yes for "Pipeline meeting" in the Attendance tab). Then the candidate lists.
- Friday: MIA (not resigned, 20 per week in rotating batches) and onboarding bookings first, then candidates.
- Pipeline people are only in the email on Thursdays. Sections are numbered 1, 2, 3 on whichever days they appear. Each email opens with a one-line "Focus today".

## Weekday plan (final, Nov 29)
- Mon-Wed: AO Questionnaires candidates (everyone), AO Careers (20/day batch), BV - HMG hires to book for onboarding.
- Thursday: ONLY pipeline people who did not reply to that week's Monday expectation email and did not attend the Wednesday pipeline meeting.
- Friday: people scheduled for onboarding (11:45 AM MST) or the career meeting (12:00 PM MST) today, then MIA (20 per week). Scheduled people come from the Attendance tab (Meeting date, Meeting = Onboarding or Career meeting, Name, Confirmed Yes/No) and from the BV - HMG hires sheet notes that mention onboarding/career with today's date.
- Attendance tab columns: Meeting date, Meeting, Name, Stage, Manager, Attended, Reason / note, Confirmed.
- Incident: a test run on Nov 28 (night) sent one unreviewed daily plan email to Haley and Jessica because the send node was in real-recipient mode. Always verify a workflow update applied before executing.

## Missed meeting emails (to build)
Rules from Haley: draft an email to people who miss the pipeline meeting, onboarding meeting or career meeting. Onboarding and career meetings only need to be attended once; the pipeline meeting is every week until the person is coded. Source of attendance: the Attendance tab (Attended = No). Wording, recipients, cc and send timing still to be confirmed.

## AO Questionnaires rules (Nov 29, Haley)
- Daily plan candidate list: only people whose Progress (column D) is blank or exactly "Missed Interview". Not Interested, Hired, and any other comment (enrol date, follow-up date) are left out.
- n8n workflow "Questionnaire Missed Interview Progress" (id 1FVzgsWKY6NKpxgc), Wed and Fri 8:45am America/Regina, published: finds SCHD FINALS interviews in the last 14 days with Show = No, matches the person by email to the newest two weekly tabs of the questionnaire sheet, and writes "Missed Interview" into column D only if column D is blank (never overwrites an existing value).
- The missed-interview email draft is the existing workflow "Missed Final Interview Email Drafts" (id kv8xYUEAoqiOOFbS), Wed and Fri 9:00am: drafts for every Show = No in SCHD FINALS (cc Jessica), once per person per interview date.
- Dry run on Nov 29 found no rows to mark (recent no-shows already have a Progress value). The write step has not been exercised on a real row yet.

- Ineligible (Nov 29, Haley): anyone with "Ineligible" anywhere on their row (Progress, notes, any column) is left out of every contact list in the daily plan (pipeline, questionnaire candidates, AO Careers, HMG hires, MIA). The MIA read now covers columns A:Y so notes there are checked too. The missed-interview Progress workflow never overwrites a non-blank Progress, so Ineligible stays.

- Nov 29 (Haley): every weekday's Meetings list now includes "Daily Recruiting Power Hour (time to be announced)", listed after the timed meetings. When a time is set, add it to the meetings list in the Build Daily Plan node. Mondays also have a "To do today" item: send the new agent expectation emails (the drafts are created in Gmail at 7am Monday by the Monday workflow).

- Nov 29 (Haley): the Monday "To do today" section is removed. The same task now sits in the Focus today banner on Mondays: "send the new agent expectation emails (the drafts are in your Gmail from 7am: review them and send) and book final interviews."

- Nov 29 (Haley): "HMG hires to contact for onboarding" (Mon-Wed) now comes from the MASTER- IN SCHOOL-TESTING tab: rows where Source contains HMG and the Onboarded column is not Yes, newest hire first (hire date, last contact, latest note). It no longer uses the HMG hires sheet notes for this list. The Friday "scheduled for onboarding / career meeting" list still uses the Attendance tab plus HMG sheet notes. Non-HMG people with Onboarded = No on that tab (e.g. Robin Rozinski, Angela Nguyen) are not in this list.

- Nov 29: questionnaire Progress values seen on the sheet: blank, Free (new candidates nobody has worked yet), Missed Interview, Not Interested, Hired/HIRED, Interview Scheduled, Ineligible, and comments like "JR Enrol 12/4", "JR 11/27 Followup", "No Show for Enrolment". The daily plan lists blank, Free and Missed Interview candidates only. ("Free" assumed to mean a new, unworked candidate: confirm with Haley.)
- Questionnaire Progress workflow (id 1FVzgsWKY6NKpxgc) now also sets Progress to "Hired" when a BV - Luis Qairs candidate is marked Yes in Hired on SCHD FINALS (matched by email, newest two weekly tabs, unless it already says Hired). Wed and Fri 8:45am. Dry run: Kimberley Brown, Grace Wesley and Kyle Elder were already Hired, so nothing to change.

## Updates (Nov 29)
- Free in the AO Questionnaires Progress column only means the candidate was not paid for. It is ignored; a status can sit on the line below it (Free, then Missed Interview).
- Candidates whose booked date (column C) is today or later are left out of the "to book" list.
- Questionnaire Missed Interview Progress now writes the status below Free ("Free" + new line + "Missed Interview" or "Hired") and skips anyone who has a later interview booked.
- Published Mon-Fri 7:00 AM Regina.

## Nov 30: meeting moved to Tuesdays
The New Agent Support Meeting is now Tuesdays 2:00 PM MST (was Wednesdays). Updated in the Monday emails (meeting text, reply list, and the by-Tuesday deadlines), the onboarding email, the Daily Activity Plan (Tuesday meetings list, Thursday follow-up wording). Thursday stays the day the plan lists people who did not reply to the Monday email or attend the meeting.

Recruiting Power Hour with Jessica: daily Mon-Fri 9:00 AM MST (set Nov 30). Listed first in the Meetings today section of the plan.

Nov 30: the HMG hires list (Daily Activity Plan, Mon-Wed) only shows HMG hires whose Onboarded cell is No (or blank). Booked and Yes are left out, so someone booked for onboarding is not contacted again.

Nov 30: the Meetings today list in the plan no longer shows Zoom IDs, joining instructions or "with Jessica" (e.g. "9:00 AM MST - Daily Recruiting Power Hour", "2:00 PM MST - New Agent Support Meeting").
