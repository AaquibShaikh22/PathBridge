PATHBRIDGE AI

RUN LOCALLY
1. Install Node.js 22.5 or newer.
2. Run "node server.js" from the project folder.
3. Open http://127.0.0.1:8000 and create a student account.
4. No demo accounts or fictional listings are included.

FEATURES
- Official opportunity listing with source, eligibility, details, deadline and
  verification date.
- Readiness analysis only when official criteria are published.
- Rule-based official notice text extraction.
- Scam red-flag checklist, application tracker and success journey.
- Student profile and account state stored in SQLite with a browser cache.

CURRENT VERIFIED LISTING
Dr B. R. Ambedkar Quiz 2026, published by the Department of Social Justice &
Empowerment with MyGov. The source page states eligibility, languages,
question count, time limit, participation rules, required participant
information and certificate details. Review the linked official source and
current terms before participating.

LIMITATIONS
- Listing data is manually verified and is not automatically refreshed.
- Notice and scam analysis are rule-based aids, not official decisions.
- No live AI, scholarship/internship feeds, notifications, file uploads or
  connected mentor network are provided.
- Do not enter passwords, banking details, identity numbers or other sensitive
  information into pasted notices or messages.

PRODUCTION
Deploy as a Node.js service with HTTPS, persistent storage, database backups,
rate limiting and administrator credentials configured through environment
secrets. See README.md for configuration details.
