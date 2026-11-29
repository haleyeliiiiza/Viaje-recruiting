# Viaje Recruiting

Recruiting pipeline dashboard for the Viaje Recruiting Workbook.

**Open the dashboard:** https://claude.ai/artifact/GS99jPMUC75m1Dx8XLUQ7P

## Tabs
The tab bar mirrors the workbook's tabs, same names and colours:
- **SCHD FINALS** (orange) – upcoming final interviews, show and hire rates, weekly booked / showed / hired
- **MASTER- IN SCHOOL-TESTING** (green) – everyone in pre-licensing or testing, by section and manager
- **MASTER- PASSED EXAM- ADMIN-AGENT #** (magenta) – passed exams, licence and agent # stages
- **CODED** (cyan) – coded agents per month
- **MASTER MIA** (red) – inactive / paused people, by section (sheet rows 1–183 only)
- **ALL CANDIDATES** (purple) – everyone in one list with a category dropdown (tab · section, with counts), an All option, sorting (category, name, longest since hire, longest silent) and search
- **ACTIVITY PLAN** (blue) – a live “Reach out this week” list (final no-shows from the last 14 days, plus people with no reply in 7+ days), then the monthly, weekly and daily plan rewritten every Friday

## Files
- `dashboard/index.html` – the dashboard page (runs inside the Claude Dashboard artifact; it uses that runtime's `dash` API, so it doesn't open as a standalone web page)
- `dashboard/sources.json` – which Google Sheets tabs and ranges each section reads
- `dashboard/activity_plan.json` – the current week's activity plan

The numbers come live from the Google Sheet each time the dashboard opens. On the In school, Licensing and MIA tabs, clicking a Last contact date lets you change it, and the new date is written to that row in the sheet (using your own Google Sheets access). Viewers need their own Google Sheets access to the workbook.
