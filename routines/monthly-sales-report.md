# Monthly Sales Report (outreach numbers + what to improve)

Runs on the 1st of every month, about the month that just ended. Mohamed set this up on 3 Dec 2026.

## Source (read only)

- Google Sheets connector, `get_values` on spreadsheet `1TpRj4RRyJ3W8kqCAO43Fx0712GT2ts3KpOhDyv0iDTk` (Yassin's "CRM mohamed"), range `CRM!A1:V3000`.
- Columns: A Prospect Name, G Field, H Language, I Status, J First Outreach Date, K Reply Date, L Follow-up 1 Date, M Follow-up 2 Date, N Sent From / Platform, O Country, P Angle Used, Q Offer, T Message #, U Lead Reply At, V Our Response At.
- Never write to this sheet. Never send, post or DM anyone.
- Agent specs: `D:\OUTREACH\Mohamed-outreach-system` (read `README.md` and `agents/*/SKILL.md` to suggest system changes).
- Yassin's weekly reports: `reports/yassin-weekly/*.md` (numbers only) and his PDFs in `D:\OUTREACH` (read locally, never copy names into this repo). When his numbers differ from the sheet, show both and say which rows need updating.
- Goals: `state/decisions.md` (latest "Sales goals" entry). December 2026: 4 meetings, 1 closed deal, reply rate 25-30%.

## How to count (same rules as the Sales Numbers page)

- Sent = row has First Outreach Date. Hold / Draft = still in the queue.
- Replied = status shows any reply (positive, negative, objection, question, not interested, not now, price, no-show, meeting, call booked, conversation, audit, won, closed, lost) or Reply Date / Lead Reply At is filled.
- Meeting = Call Booked, Meeting..., No-Show, Won. Deal = Won / Closed Won, never "Not Closed".
- Reply rate is cumulative: all replies / all sent in the month. Also give the all-time cumulative rate.
- Response time = Our Response At minus Lead Reply At (hours), only where both are filled.
- Segment from column G: Media Buyers & Performance; Clinics/Medical; Coaches & Trainers; Consultants; Founders & Agencies; Marketing & Growth; Other.
- Never invent a number. If a column is empty, say how many rows are missing it.

## Write

File `reports/monthly/YYYY-MM.md` (the month just ended), in Egyptian Arabic, short:

1. **الأرقام قصاد الهدف:** sent, replies, reply rate, meetings, deals, against the goals. Cumulative table by day (sent to date, replies to date, rate to date).
2. **حسب الشريحة / القناة / رقم الرسالة / السوق:** sent, share of total, replies, reply rate, meetings. Name the biggest segment and the best and worst reply rate (only with 5+ sent).
3. **سرعة ردنا:** average, median, share under 1 hour, and how many replies have no times.
4. **اللي حصل:** 3-5 lines from statuses and notes (what moved, what stalled, ghosting after audit, objections).
5. **محتاج يتحسن:** the 3 biggest problems, each tied to a number above.
6. **اقتراحات للسيستم (prescriptive):** 3-5 concrete changes to Yassin's system: a segment to stop or push, a message number to retire or reuse, a new agent or a rule in an existing agent (name the file in the repo), a sheet column to fill. Each with why (the number) and what to measure next month. Suggestions only: change nothing.
7. **بيانات ناقصة:** missing channel, Message #, reply times, angle, and the gap between Yassin's weekly reports and the sheet.

This repo is public: no lead names, phone numbers or profile links in the report. Use counts and segments only.

Then commit the file in `D:\Solo Lab OS\ai sales employee` with message "Monthly sales report YYYY-MM" and push. If the sheet cannot be read, write the report with what failed and stop.
