# Weekly management email (Friday evening)

Status: finals section built, sent as a Gmail draft only. Hires section waits on the Stage Log tab.

## Finals section (from `SCHD FINALS`, columns B, H, I)
Week = Mon–Fri ending the send date. Rows whose Final Interview Date falls in the week.

| Number | Rule |
|---|---|
| Booked | every row dated in the week |
| Showed | Show Y/N starts with `Y` |
| Hired | Hired Y/N is exactly `Y` (a bare Y; text such as "Enrol 12/1" is not counted) |
| Rescheduled | Hired Y/N contains "rescheduled" |
| Show rate | Showed ÷ Booked |
| Hire rate | Hired ÷ Showed |

No "Still to confirm" section (removed at the user's request).
Email and phone are never included.

## Hires by source
- Final-interview hires: count rows where Hired Y/N is `Y`, grouped by the Source column of `SCHD FINALS` (shown as written in the sheet).
- HMG hires (vendor): sheet "Bruce Viaje AO Globe Life - HMGHIRES" (id `1UkeCm2YFK8-q_UzZZdgTwG1EI4Ns9CQagvotY_BYbOw`), tab `2026`.
  Count rows whose Hire Date (column E) falls in the week. Skip the separator rows (all `-` or blank).
- HMG, BV - HMG and LR - HMG are the same source: always shown as "HMG".
- Total hires = final-interview hires + HMG hires. HMG hires do not go through final interviews, so nothing is counted twice.
- Week of Nov 23-27, 2026: BV - New Vendor Qairs 5, HW - AO Careers 1, Deep PR 1, Vanessa PR 1, HMG 5 = 13.

## Hires moving through the pipeline (removed Nov 29)
Haley removed this section from the Friday report. The stage snapshot nodes and the Pipeline Stage Snapshot table are no longer used by the report.

## Scope
Ignore anyone dated before Jan 1, 2026 (hire date, or interview date for finals).

## Delivery
Subject: `AO Kaizen Recruiting Weekly Report: <week dates>`, e.g. `AO Kaizen Recruiting Weekly Report: Nov 23 - 27, 2026`.
Draft in Gmail first. Send to management only after the user approves recipients and layout.

## Automation (built)
n8n workflow "Friday Management Weekly Report Draft" (id EzpJzLE7BlptxXS9) runs Fridays 14:00 (2pm) America/Regina,
reads SCHD FINALS and the HMG hires sheet, and creates a Gmail DRAFT (not sent) addressed to
bviaje18@gmail.com, alex.paguio@gmail.com, jessicareimeraoglobelife@gmail.com.
Subject: `AO Kaizen Recruiting Weekly Report: Nov 23 - 27, 2026`.
The sheet now uses "Yes"/"No" in Show and Hired; both Y and Yes count. The hires-by-stage lists wait on the Stage Log tab and are not in the email yet.

Subject now reads "AO Kaizen Hiring Weekly Report: <week dates>" (Recruiting replaced by Hiring). The body intro still says "recruiting report". Published Nov 29, which also made the BV - HMG label and alphabetical sources live (the earlier edits had only been saved as a draft).

- Nov 29 (Haley): the "Resched." column is removed from the day-by-day table (Day, Booked, Showed, Hired only). Published.

- Nov 29 (Haley): approved. Draft is created Fridays at 2:00 PM Regina time (was 5pm) as a Gmail DRAFT to Bruce, Alex and Jessica for Haley to review and send. Published.

Subject changed Nov 29 to the fixed text "Viaje Recruiting Weekly Hiring Report" (no date range).
