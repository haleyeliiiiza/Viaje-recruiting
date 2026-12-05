# Final interview emails

CC on every one: jessicareimeraoglobelife@gmail.com

| Email | How it is made |
|---|---|
| Reminder, evening before (subject `AO Globe Life Final Interview Reminder`) | n8n "Finals Reminders Evening Before And Hour Before" (id DgjirswAtRfz06eA), a Gmail draft from the Calendly bookings table, 6pm candidate time |
| Reminder, one hour before (same subject) | same workflow, 45-75 minutes before the start |
| Missed interview | n8n "Missed Final Interview Email Drafts" (id kv8xYUEAoqiOOFbS), Wednesdays and Fridays 9am Regina (the day after Tuesday and Thursday interviews). Gmail draft for each row dated in the previous 3 days (today excluded) where Show = No (alone counts as a no-show) and an email is on file. One draft per person per interview (tracked in the "No Show Emails Drafted" data table). Subject: `AO Globe Life Missed Final Interview`. Rebook link https://calendly.com/haleywalker-ao/ao-globe-life-final-interview-1 (changed Dec 5, used in all final interview emails) |

Signature is typed as text (name, titles, AO Globe Life - AIL Division, cell).

## Reminder wording
Hi [first name]!
[Evening before: "This is a reminder that your final interview is tomorrow, <day, date, time zone>." / Hour before: "Your final interview starts in about an hour, at <time>."]
[Join your interview here link]
Then the interview details: "Congratulations! We are excited to let you know you've been selected to move forward with our interview process..." (group Zoom interview on schedule, training, promotion path and compensation, then a one-on-one with a leader) and the three tips: dress professionally and join from a quiet space; use a laptop or computer if possible; join about five minutes early to check audio and video.
Closing: "If something has come up, just reply to this email so we can help you reschedule." and the text signature.

## Interview times
Final interviews are Tuesdays at 11:00 AM MST and Thursdays at 6:00 PM MST. Reminders show the time in MST for everyone, and the missed-interview email states both times.

One-time November backfill (workflow id ndqGfPIKrXfuT5LN, run once on Nov 28): 42 drafts for everyone with Show = No in November who never later showed or was hired; one per email address, logged in the dedupe table so the recurring workflow does not repeat them.

## Calendly booking writes the date to the questionnaire sheet (Nov 29, Haley)
n8n workflow "Calendly Finals To Bookings Table" (id U0qQ0CyKvJ147psC) now has a second branch. When someone books a Calendly "final interview" event, it finds them on the AO Questionnaires sheet (newest two weekly tabs) by email and writes the interview date as month/day (for example 12/1, in Mountain time) into column C "booked date". Rescheduling works because the new booking overwrites the date. Cancels do not clear the date. Progress is not changed by this step. People whose email is not on the sheet are skipped. Not tested with a live booking yet: the Calendly trigger cannot be run from here, so the first real booking is the test.

## One-time fill of Luis Qairs phones and states (Nov 29, Haley)
For BV - Luis Qairs rows on SCHD FINALS with a blank phone or state, the phone (column E) and state (column G) were filled from the AO Questionnaires sheet, matched by email or, when the finals row has no email, by name. States use two-letter codes. 23 rows, 40 cells. Not filled: Amanda Carr's phone (the questionnaire sheet has only 9 digits). Run through the unpublished n8n workflow "One Time Fill Luis Qairs Phone And State" (id 6uxyQw2oJpKnpuyD). Ten Luis Qairs rows on SCHD FINALS still have no email (Colton Rickerson, Hailey Rush, Seantiria Everett, Jaquon Benton, Destiny Freeland, Cameron Lowery, Sierra Metts, Ailyn Garcia, Matthew Peterson, Jamal Richardson); the Hired and Missed Interview automations match by email, so those rows are skipped until an email is added.

- Nov 29 (Haley): the 10 Luis Qairs rows on SCHD FINALS that had no email were also filled (column D) from the AO Questionnaires sheet, matched by name: Colton Rickerson, Hailey Rush, Seantiria Everett, Jaquon Benton, Destiny Freeland, Cameron Lowery, Sierra Metts, Ailyn Garcia, Matthew Peterson, Jamal Richardson. The Hired and Missed Interview automations can now match them by email.

## Calendly bookings added to SCHD FINALS (Nov 29, Haley)
- The SCHD FINALS tab keeps a block of blank rows under the header (rows 2-10, above the heavy line) for UPCOMING interviews. Past interviews start below it and are numbered in column A.
- One-time backfill (n8n workflow "One Time Add Upcoming Calendly Interviews", id 1j1Pf3JLm68uSlnj, unpublished): read the upcoming Calendly "final interview" bookings and wrote 8 into rows 2-9, newest first: Adrienne Smith 12/10; Jessica Reina and Jillian Majkiewicz 12/3; Tenea Manning, Julie Bushong, janvier grant, Vendla Taylor, Alexis Dalls 12/1. Haley's own TEST booking was left out.
- Live: workflow "Calendly Finals To Bookings Table" (id U0qQ0CyKvJ147psC) now adds each new booking to that block automatically. Date (Mountain time), name, email, phone (Calendly, else the questionnaire sheet), source and state (from the AO Questionnaires sheet when the person is on it: source BV - Luis Qairs, state as a 2-letter code), Show = No, Hired = No. The block is kept sorted newest first. A reschedule replaces the person's earlier not-yet-held row (phone, source and state carried over). A booking already on the tab for that date is skipped. If the 9 slots fill up, extra rows are inserted at the top with the same formatting.
- Not covered: cancellations do not remove the row. Not tested with a live booking yet (the Calendly trigger cannot be run from here); the logic was tested on the real sheet data.

## Follow-up missed interview email (2 weeks later)
Workflow "Missed Final Interview Email Drafts" (Wed and Fri 9:00 AM Regina) now also drafts a second email, "AO Globe Life Final Interview Follow Up" (cc Jessica), for anyone who missed an interview and did not reschedule.
- Counts as missed: Show Y/N = No on SCHD FINALS.
- Drafted once the interview is 14 days old (checked for up to 20 days), and only for interviews from Nov 17 onward.
- Skipped if the person has a later interview row on the tab (rescheduled), is marked Hired = Yes, or has "not interested" or "resched" in the Notes column.
- Each person gets one follow-up (remembered in the No Show Emails Drafted data table with key email|date|followup).

## Notes added automatically when a reschedule email is drafted
After "Missed Final Interview Email Drafts" creates a draft, it adds a note to the bottom of the person's Notes cell:
- SCHD FINALS, column J, on the row for the interview they missed (matched by email and interview date).
- AO Questionnaires, column A (newest two weekly tabs), matched by email.
- AO Careers tab, Notes column (K), matched by email.
Wording: "<M/D> HW - Reschedule email sent" (first email) or "<M/D> HW - Reschedule follow up email sent" (2-week follow-up). Existing notes are kept; the new note goes on a new line, and it is skipped if already there. Nothing runs when no new drafts are created.

## When someone reschedules (Calendly workflow)
When a booking comes in for someone who has a missed interview (Show = No) on the past list of SCHD FINALS, that past row is removed and the person goes into the upcoming rows at the top with the new date and the note "Rescheduled" (Show and Hired blank). The rest of that week's numbering in column A moves up by one. Only the most recent missed row is moved; earlier missed rows stay as history. A booking that replaces an upcoming booking also gets "Rescheduled". Notes now travel with their rows when the upcoming rows are re-sorted. On Nov 29 the existing duplicates (Julie, Janvier, Alexis, Vendla) were cleaned up the same way.

## November catch-up (Nov 29)
Everyone with Show = No on SCHD FINALS since Nov 1 who had not rebooked and was not marked not interested was checked. Drafts were created for Kristi Chapman, Colton Rickerson and Carlie Clifton. Matthew Peterson, Jaquon Benton and Brianne Malone were skipped because Jess had already emailed them the missed interview template (11/19-11/24, per the questionnaire notes); they are recorded as emailed so they are not drafted again. The normal Wed/Fri run now also skips anyone who has a later interview on the tab, is marked Hired, or has "not interested" or "resched" in the Notes column.

## Dated "Rescheduled interview" note (Nov 29)
When a booking is a reschedule, the Calendly workflow adds "<M/D> HW - Rescheduled interview" (M/D = the day it happens, Regina time) below the existing notes:
- SCHD FINALS: the moved row keeps the old notes (for example "11/29 HW - Reschedule email sent") and the new note goes underneath. The old row's name capitalisation is kept.
- AO Questionnaires (column A), AO Careers (Notes, column K), HW Applicants (column headed "Notes", once it exists) and the HW Interviews tab (Notes column, once it exists): the new note goes at the bottom, once.
Phone numbers from Calendly lose a leading "+" because the sheet reads it as a formula (that produced #ERROR! on Kristi Chapman's row).

## Booking sets Progress to Interview Scheduled (Nov 29)
When a final interview is booked, the Calendly workflow sets Progress on the AO Questionnaires sheet to "Interview Scheduled"; a free applicant keeps "Free" on the first line and "Interview Scheduled" below it. It only replaces a blank status or Missed Interview (Hired, Not Interested, Ineligible and enrol or follow-up comments are left alone). On the AO Careers tab it sets "Final Interview Scheduled" for Began / Called / Invited to Schedule Final or Missed. The HW Applicants tab already did this.
Earlier the same day Tenea, Julie, Janvier, Vendla and Alexis were switched by hand to the dated note ("11/29 HW - Reschedule email sent" above "11/29 HW - Rescheduled interview") on SCHD FINALS and the questionnaire; Julie and Janvier's Progress was also set to Interview Scheduled.

## Cancelled final interviews (Nov 29, 2026)
Workflow "Calendly Final Interview Cancellations" (`lLLOBraZ41txtmVs`, Calendly trigger on cancellations). A cancellation of a final interview that is not a reschedule (reschedules are handled by the booking workflow) adds the note "<M/D> HW - Cancelled interview" (date = day of the cancellation) below the existing notes on SCHD FINALS (that interview's row, which stays), the AO Questionnaires sheet, the AO Careers tab and the HW Applicants and Interviews tabs. It also creates a Gmail draft "AO Globe Life Final Interview Cancelled" (cc Jessica) with the final interview booking link (Tuesdays 11:00 AM MST, Thursdays 6:00 PM MST).

## Kixie calls (Nov 30)
Workflow "Kixie Call Log To Touchpoints" also matches the called number to the candidate (by phone) on the AO Questionnaires sheet, the AO Careers tab and the HW Applicants tab and adds the note "<M/D> HW - Called: <outcome>" (outcome = the Kixie disposition if set, otherwise Reached, Voicemail, No answer or Attempted; a generic outcome from earlier that day is replaced when the disposition arrives). Disposition Not Interested sets Progress to Not Interested; Booked sets Progress to Interview Scheduled (Final Interview Scheduled on AO Careers and HW) and writes the booked date from the Calendly booking.

## New interview times (Dec 5, Haley)
From the week of Dec 7, final interviews are Tuesdays 11:00 AM and Thursdays 4:00 PM Vancouver time. The missed interview, follow up and cancelled emails say this, and the evening-before reminders show final interview times in Vancouver time (hand-added people on SCHD FINALS: Tuesday 11:00 AM, Thursday 4:00 PM). The older notes above that say 11:00 AM MST / 6:00 PM MST are out of date.
