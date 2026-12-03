# ASQ via SignNow (planned, Dec 3, 2026) - not built yet

Goal: automatically send the ASQ (New Agent Screening Questionnaire) from the saved SignNow template, and flag when it is signed.

Rules from Haley
- Canada hires only (Prov / State in AB, BC, MB, NB, NL, NS, NT, NU, ON, PE, QC, SK, YT). USA hires never get the ASQ or the highlight.
- Send: In School tab hire with no Set Up Kit Status / ASQ note yet. Write "M/D ASQ form sent" in Set Up Kit Status, add "M/D HW - ASQ sent" to Notes, log to Email Tracker. Optional resend after ~7 days if unsigned ("ASQ resent").
- Signed: add "M/D ASQ signed" to Notes and highlight the Set Up Kit Status cell yellow = signal to send the set up kit. Once per person; do not change the status text.
- Approval: for the first few runs build a list for Haley to approve before anything is sent; after that send automatically.
- Vanessa's Canadian hires are included; no Vanessa cc on ASQ send or signed (confirmed Dec 3).

Prerequisites (Haley, on her computer, Dec 4)
1. Connect SignNow in claude.ai (Settings > Connectors > SignNow), then start a new session so the tools load.
2. Later: SignNow API credential in n8n (entered through a secure form, never in chat).

First steps next session: read the template (name, signer role, fields), test send to Haley, then build the approval-list workflow, then the signed-check workflow.
