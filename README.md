# Viaje Recruiting

Recruiting pipeline dashboard for the Viaje Recruiting Workbook.

**Open the dashboard:** https://claude.ai/artifact/GS99jPMUC75m1Dx8XLUQ7P

## Tabs
- **Finals** – upcoming final interviews, show and hire rates, weekly booked / showed / hired
- **In school** – everyone in pre-licensing or testing, by section and manager
- **Licensing** – passed exams, licence and agent # stages
- **Coded** – coded agents per month
- **Plan** – monthly, weekly and daily activity plan, rewritten every Friday, plus a live list of people with no reply in 7+ days

## Files
- `dashboard/index.html` – the dashboard page (runs inside the Claude Dashboard artifact; it uses that runtime's `dash` API, so it doesn't open as a standalone web page)
- `dashboard/sources.json` – which Google Sheets tabs and ranges each section reads
- `dashboard/activity_plan.json` – the current week's activity plan

The numbers come live from the Google Sheet each time the dashboard opens. Viewers need their own Google Sheets access to the workbook.
