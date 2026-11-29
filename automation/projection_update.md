# Projection Update emails (Tuesday and Friday mornings)

Status: built as an n8n workflow (id kJy5pOV2jEm3TnWw), NOT switched on yet. A sample draft was created for review.

- Sheet: Viaje Recruiting Workbook, tab `MASTER- PASSED EXAM- ADMIN-AGENT #`
- Schedule: Tuesdays and Fridays 8:00 AM America/Regina
- To: alex.paguio@gmail.com, jessicareimeraoglobelife@gmail.com (a Gmail draft for review, not sent)
- Subject: `AO Kaizen Projection Update: <weekday, month day>`
- Content: counts per section (Agent # Issued - Ready to Code, Licence Issued - Agent Number Requested, Applied for Licence, Have NOT Applied for Licence),
  then a table per section: name, manager, last contact (days since, red at 7+ days), status (set up kit status, Planet status, attended Day 1-8 Yes/No, licence, agent #). No notes column (removed at the user's request).
- Anyone dated before Jan 1, 2026 is left out. Email and phone are never included.

Intro: "Hi team, Here is the projection update as of <weekday, month day>. People with no reply in 7 or more days are in red."

Red text in Status: the Planet line when Planet is not Established (e.g. Unestablished or blank), the Set up kit line when it does not say AAA (not exported to AAA), and the Attended Day 1-8 line when it is No.

Summary box label: "People in licencing stage" (was "People on this tab").

Code projection: a column built from the colour of each person's Name cell. The legend at the top of the tab gives the colours
(December = blue, January = green). Pink is treated as November (no November legend row exists on the tab now). Yellow, white or any other colour = no month, shown as "-".
The email also shows a one-line count by month.

## Update (code meeting, Powers, header matching)
- Columns are now found by heading name (the licensing tab gained "Attended Code Meeting", which shifted later columns). Range is A1:X1000.
- Status adds "Attended Code Meeting: Yes/No"; No or blank shows in red.
- The "ignore before Jan 2026" rule no longer applies to this tab, so Stefanie Powers is included.
- Monday hire emails use the same heading-based lookup and also include everyone on the licensing tab.
