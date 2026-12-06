# Monday hire emails (weekly plan)

Every Monday each hire in school or licensing gets one personalized email with what is expected of them
for the week ahead, using one of six stage templates. The dashboard's ACTIVITY PLAN tab lists every hire with
their template and personalized list. Sending is not automated yet.

## Templates (by section on the workbook tab)
| # | Template | Sheet section |
|---|---|---|
| 1 | New hires: pre-licensing course | Enrolled in Pre Licensing Course |
| 2 | Course not trackable | Can't Track Pre Licencing Course |
| 3 | Course done: exams | Completed Pre Licencing Course |
| 4 | Licence: not applied yet | Have NOT Applied for Licence |
| 5 | Licence: applied, waiting | Applied for Licence |
| 6 | Licence issued: agent number and coding | Licence Issued - Agent Number Requested / Agent # Issued - Ready to Code |

Subject: `AO Globe Life New Agent Expectations: <Mon>-<Fri>` e.g. `AO Globe Life New Agent Expectations: Nov 23-27` using Monday to Friday of the week (week of Nov 30 is `Nov 30-Dec 4`)

CC on every email: jessicareimeraoglobelife@gmail.com

## Every email asks them to reply
"Please reply to this email today with your commitment for the week: what you will complete and when, and anything that is in your way."
Plus status updates by template:
1. expected course finish date
2. expected course finish date
3. exam dates (or when they will book), any exam results, whether the licence is applied for
4. the date the licence application will be submitted, whether already applied
5. licence application status (not the date applied), anything the insurance council asked for
6. agent number once received, when they are available to schedule the coding meeting

Any email that includes the Day 1-8 training line also asks: whether or not they will attend, and if not, the reason.

## What goes on each person's list (only if still outstanding in the sheet)
- Set up kit: not "Exported to AAA" / "Final Approval" / completed -> complete your set up kit; look for the email with the subject "Globe Life: American Income Division Agent Appointment Invitation"
- Planet: not Established -> create your password for Planet Altig to establish your account
- On School Chat: not Established -> join the Telegram Pre Licencing Support Group Chat: https://t.me/+JVyZp-3RWsczOGNh
- Onboarded: not Yes -> attend your onboarding meeting
- Attended Career Meeting: not Yes -> attend a career meeting: https://calendly.com/jessicareimeraoglobelife/ao-builders-meeting-career-pathway
- Course goal (templates 1 and 2): Canada = 2 modules a week; USA = 50% of the course a week; due Friday
- Course expiry: if the progress cell has "EXP date" -> mention it, offer an extension
- Template 2 also: send a screenshot of course progress by tomorrow
- Template 3: book exams and send dates by Tuesday (or write them as scheduled, results the same day)
- Template 4: submit the licence application by Friday (fingerprints and the background check are part of the application, so they are not listed)
- Template 5: check in with the insurance council and send a status update
- Template 6: finish the set up kit so the agent number can be issued; tell us when they are available to schedule the coding meeting
- Zoom ID 604-555-8585 for both meetings. Career meeting: join the Zoom and put "Career Meeting" after their name (e.g. "Jane Doe Career Meeting"). Day 1-8 training: join the Zoom and put "Day 1-8" after their name (e.g. "Jane Doe Day 1-8").
- Day 1-8 training: only for hires who finished the course (templates 3 to 6) and have not attended. Dates: Tuesday to Friday, December 1-11 (Dec 1-4 and 8-11), 12:00-2:00 PM MST for everyone (no time zone conversion, to avoid confusion). After Dec 11 the email says the next dates will be sent.
- Bruce meetings: optional, never listed

Country is Canada when the Prov / State column is a Canadian province or territory, otherwise USA.

## Automation
n8n workflow "Monday New Agent Expectations Drafts" (id 6VmALdtr1rxs8ln2) runs Mondays 07:00 America/Regina, reads the
In School and Licensing tabs, and creates one Gmail DRAFT per hire (CC jessicareimeraoglobelife@gmail.com, signature as text).
Nothing is sent: the drafts are reviewed and sent by hand. Hires with no email address on the sheet are skipped.

## Weekly pipeline meeting (Nov 29)
Every Monday expectation email now includes: "New Agent Support Meeting: every Tuesday at 2:00 PM MST. Join Zoom ID 604-555-8585 and put "New Agent Support" after your name. All new agents join every week until they are released into the field, and you will give a short update on where you are and what is in your way." The reply list also asks whether they will be at Tuesday's pipeline meeting. Not run yet: the next real run drafts the emails Monday 7am.

## Set up kit status: ASQ sent
If the Set Up Kit Status column contains "ASQ" (for example "10/21 ASQ Sent", "11/24 asq form sent") and the kit is not already exported or completed, the email asks them to "Complete the New Agent Screening Questionnaire that was emailed to you so we can send you your employment contract (set up kit)" instead of the generic set up kit line.

The meeting is called the "New Agent Support Meeting" in the Monday emails and the Daily Activity Plan (Tuesdays 2:00 PM MST, Zoom ID 604-555-8585, join with "New Agent Support" after your name). The Attendance tab meeting name can be "Pipeline" or "New Agent Support".

## Nov 29 changes
- Meeting is called "Weekly New Agent Support Meeting". Set up kit lines are headed "Complete your Employment Contract (Set Up Kit)".
- Not onboarded: one item for the onboarding meeting (that week's Friday 11:45 AM MST) followed by the career meeting 12:00 PM MST, "Onboarding & Career Meeting" after the name. Onboarded but no career meeting: the career meeting line with the booking link only.
- Exam stage emails no longer ask whether they applied for their licence (asked once they are on the not applied for licence tab). Licence issued emails no longer include the Telegram chat.

## Nov 30: personalized course goals and exam lines
- Course goal each week (from the School Progress note on the school tab): Canada = 2 modules (from module N to N+2, or "finish your last module"); USA = 50% of the course: under 50% the goal is 50%, 50% or more the goal is 100% (module fractions are converted to a percentage). Cannot-track people send a screenshot of their progress by tomorrow.
- Exam stage (Exam Progress note): a question mark, no date, or words like need to book / rebook / rewrite mean "book your licensing exams and send me your exam dates by Tuesday" and the reply list asks for the exam dates once booked; if the note has dates (for example "Dec 3 all exams") the item is "write your exams as scheduled on <dates>" and the reply list asks for "your exam results after you write them on <dates>".

## Pre-licensing course enrollment details (Dec 5, 2026)
- Canadians (REMIC): partner link https://partners.remic.ca/ao/ ; discount code = aobcbv for everyone; amount payable to REMIC $189 + tax. Also register for CIPR.
  Monday workflow (REMIC Registration node) uses aobcbv for every REMIC hire (Harinder, Pamela, and anyone added later).
- USA (ExamFX): https://checkout.examfx.com/checkout/product ; enter the manager's email for the discount (Bruce: bruceviaje@aoglobelife.com). ExamFX is for USA hires only; never REMIC.
- Set Up Kit line: ASQ sent = complete the ASQ, then the set up kit; ASQ signed = only complete the set up kit.
- Canadian course line (Certificate Exams Wording node): add 'and complete all coursework and pre-quizzes before attempting the certificate exams' (added 12/5 after several agents took cert exams too early).
- Already emailed (added 12/5): if the Email Tracker has an Exam Booking or License Application email for the person (any status except Cancelled), the Monday email drops the long "How to register / How to apply" steps and keeps the short line with "The step by step instructions are in the ... email we already sent you." (nodes Read Email Tracker (Monday) + Short Lines If Already Emailed).
- Pennsylvania exam booking links (Exam Booking Emails, Trim Exam Text node, 12/6): step 2 offers either the combined exam (https://test-takers.psiexams.com/pain/test/KGNRTM7C, $55) or the single-line exams ($45 each): Life Insurance https://test-takers.psiexams.com/pain/test/WZ982K6K and Accident and Health https://test-takers.psiexams.com/pain/test/HRX6UWQU.
