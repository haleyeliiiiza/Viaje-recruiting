# New hires added to the In School tab

n8n workflow "New Hires To In School Tab" (id 8ClFCL4r0qVc9B91). Mon-Fri 6:30am America/Regina, published Nov 29, 2026.

What it does
- Finds new hires from (1) the HMG hires sheet (tab 2026, hire date in the last 30 days) and (2) SCHD FINALS rows where Hired is Yes (interview date in the last 30 days).
- Skips anyone already on the AO Kaizen workbook tabs (In School, Passed Exam, Coded, MIA), matched by email or by name.
- Inserts a row at the TOP of the "Enrolled in Pre Licensing Course" section of MASTER- IN SCHOOL-TESTING (newest first), copying the formatting and Yes/No dropdowns from the row below.
- Fills: Hire Date, Name, Email, Phone, Source (HMG hires always "BV - HMG"; finals keep their source), State, Planet = Unestablished, Onboarded / Career / Bruce / Day 1-8 = No, Notes = "Added automatically on <date> from the <source>". Direct Manager = Bruce for HMG hires (blank for other sources). School and set up kit stay blank for the team to fill.
- SCHD FINALS rows are NOT deleted or changed. The interview record stays there so the weekly reports keep working.

First live run (Nov 29): added Bobbi Lee Davidson (HMG hire, 11/28) at row 26. Everyone else marked Yes in SCHD FINALS was already on a tab.
Runs before the 7am daily activity plan so new hires show up in its onboarding list that morning.

Nov 29 (Haley): default Direct Manager for HMG hires is Bruce. Bobbi Lee Davidson's row was updated to Bruce as well.

Nov 30: new hires added by the workflow get a blank Notes cell (it used to say "Added automatically on <date> from the HMG hires sheet").
