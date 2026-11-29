# PathBridge AI

PathBridge AI is an opportunity-success workspace for students. It helps
users discover verified opportunities, analyze readiness gaps, understand
application notices, identify possible scam indicators, track application
progress, and prepare requests for human support.

## Problem Statement

Students often have to search across many platforms while interpreting unclear
eligibility rules, deadlines, documents, and application processes. Limited
access to mentors or placement support can make important opportunities harder
to understand, and fraudulent offers can create financial or privacy risks.

PathBridge AI addresses this problem with one guided workspace that turns
opportunity discovery into practical, understandable next steps.

## Solution Overview

| Student need | PathBridge feature | Result |
|---|---|---|
| Discover suitable opportunities | Opportunity Explorer | Browse, save, and track sourced official opportunities |
| Understand readiness | Gap Analyzer | Receive an explainable readiness score and missing-item checklist |
| Decode application notices | Application Notice Assistant | Extract likely rules, documents, and dates |
| Avoid suspicious offers | Scam Shield | Identify common warning phrases and safer verification actions |
| Stay organized | Success Journey | Track application actions and document preparation |
| Find human help | Support Network | Prepare clear requests for mentors and institutions |
| Protect personal data | Account controls and browser cache | Keep account data under user control |

## Live Demo

No deployment URL is currently configured. The app requires a Node.js server
and persistent storage; a static-only host is not sufficient.

## Accounts

Students create their own accounts from the sign-in page. No demo accounts are
created. Configure `ADMIN_NAME`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD` to
provision the first administrator; set these values through environment
variables or the hosting provider's secret manager.

## Screenshots

Add screenshots or a short walkthrough GIF here after recording the demo:

```text
screenshots/
|-- command-centre.png
|-- opportunity-explorer.png
|-- gap-analyzer.png
|-- application-doctor.png
|-- scam-shield.png
`-- success-journey.png
```

Example Markdown:

```markdown
![PathBridge Command Centre](screenshots/command-centre.png)
```

## Features

- **Opportunity Explorer** - Search and filter currently verified listings by
  keyword, type, study level, and deadline.
- **Opportunity Gap Analyzer** - Compare study level, skills, and documents
  only when an official opportunity notice publishes comparable criteria.
- **Application Notice Assistant** - Extract eligibility phrases, documents, and dates
  from pasted notice text.
- **Scam Shield** - Check messages for common red flags and receive safer
  verification steps.
- **Success Journey** - Track application actions and document-readiness
  checklists.
- **First-Generation Mode** - Enable guided, plain-language support.
- **Support Network** - Prepare copyable requests for placement cells,
  community partners, alumni, peers, and mentors.
- **Student Profile** - Store consent-gated profile details with the account.
- **Account Persistence** - Save progress and application data to the
  signed-in user's server state.

## Run the Project

No npm packages are required. Node.js 22.5 or newer is required for built-in
SQLite support.

```powershell
cd "C:\Users\My Laptop\Documents\PathBridge_AI_\PathBridge_AI_Hackathon"
node server.js
```

Open `http://127.0.0.1:8000`.

The backend serves the frontend, stores accounts, per-user state, and hashed
sessions in `data/pathbridge.sqlite`, hashes passwords with Node `crypto.scrypt`,
and uses HTTP-only session cookies. Existing `data/users.json` and
`data/states.json` files are migrated when the server starts. No demo users
or credentials are provisioned.

## Production Configuration

Deploy this as a Node.js service, not a static site. Configure:

- `NODE_ENV=production`
- `HOST=0.0.0.0`
- `PORT` to the port provided by the host
- `DATA_DIR` to a persistent mounted volume
- `ADMIN_NAME`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD` to provision the first
  administrator (password must be at least 12 characters)

Set credentials in the hosting provider's secret manager, never in source
control. Production mode enables secure session cookies. Keep database backups
and apply rate limiting at the hosting proxy.
The initial administrator is only created if its configured email does not
already exist.

## Quick Walkthrough

1. Register a student account and complete the profile.
2. Open the current verified listing and review its official terms.
3. Paste an official notice into Application Notice Assistant.
4. Paste a suspicious offer into Scam Shield.
5. Complete steps in Success Journey and prepare a support request.

## Listing Sources and Verification

The current active listing is the Dr B. R. Ambedkar Quiz 2026 on MyGov. The
record includes its organizer, purpose, eligibility, languages, quiz format,
required participant information, certificate, source URL, and checked date.
Expired listings are hidden. Other categories are not filled with invented
entries; add them only after their official calls and terms are verified.

## Testing

The project does not use an automated test framework yet. Validate changes with
this focused browser checklist:

| Area | Test |
|---|---|
| Navigation | Every sidebar item opens its matching page |
| Responsive layout | Sidebar, cards, forms, and dialogs work on desktop and mobile widths |
| Opportunity Explorer | Search, all filters, deadline sorting, save, and unsave work |
| Gap Analyzer | Different opportunities and profile inputs produce updated scores |
| Application Notice Assistant | Official notice text produces extracted dates, conditions, and document checklist |
| Scam Shield | Guaranteed-payment and credential messages trigger appropriate caution states |
| Success Journey | Completing and resetting actions updates percentages and checkmarks |
| Profile | Consent is required, profile data persists, and clear-data resets state |
| Local storage | Reloading the page preserves saved opportunities and progress |
| Clipboard | Support requests display and copy without exposing sensitive data |

For JavaScript syntax validation, open a terminal in the project folder and run:

```powershell
$html = Get-Content index.html -Raw
$script = [regex]::Match($html, '(?s)<script>(.*?)</script>').Groups[1].Value
[IO.File]::WriteAllText("$env:TEMP\pathbridge-script.js", $script)
node --check "$env:TEMP\pathbridge-script.js"
```

## Key Advantages

- **Explainable decisions:** Scores and extracted items are based on visible
  inputs and rules rather than an opaque prediction.
- **Privacy-conscious prototype:** Personal and progress data are stored by
  account on the Node server, with a browser copy for convenience.
- **Low setup cost:** No frontend build step or external AI API key is needed.
- **Student-focused guidance:** The interface turns opportunities into small,
  actionable steps.
- **Honest AI boundaries:** The README clearly distinguishes the prototype from
  a verified or production AI system.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Node.js HTTP backend
- SQLite database
- Browser `localStorage` convenience copy

The project is contained primarily in `index.html` and uses a dependency-free
Node.js backend for authentication and account persistence.

## Architecture

```text
Browser
  |-- HTML and CSS render the interface
  |-- JavaScript manages navigation and feature logic
  |-- Active verified opportunities load from the backend API
  |-- localStorage provides a browser convenience copy
  `-- Browser clipboard API supports copy-to-clipboard actions
Server
  |-- HTTP-only session cookies authenticate users
  |-- SQLite `users` table stores hashed account credentials
  |-- SQLite `sessions` table stores expiring hashes of session tokens
  |-- SQLite `opportunities` table stores source-linked records and verification dates
  `-- SQLite `user_states` table stores each user's profile and progress
```

Search and filtering, gap analysis, notice extraction, and scam-pattern checks
run in the browser. Authentication and account state run through the Node
server; no external database or AI API is required.

## Data and Privacy

Profile and progress data are stored against the signed-in account in
`data/pathbridge.sqlite`. The browser also keeps a local convenience copy. No
external database or AI service is connected.

Avoid entering passwords, banking details, identity numbers, or other sensitive
information.

Use the **Clear all local data** option on the Student Profile page to remove
saved data.

## Honest Limitations

- Analysis uses local JavaScript and rule-based pattern matching, not a live AI
  model.
- Opportunity records are manually verified and can become stale; always
  recheck the linked official source.
- The Gap Analyzer is an explainable prototype checklist, not an official
  eligibility decision or selection prediction.
- Application Notice Assistant is a text-pattern aid and may miss, misread, or misclassify
  notice conditions.
- Scam Shield is a keyword warning aid, not a fraud detector or authenticity
  guarantee.
- The prototype has no external notification system, real mentor accounts, or
  document upload service.
- Users must verify dates, eligibility, source URLs, fees, and application
  instructions against the official provider.

## Production Roadmap

- Add secure authentication and a protected API/database.
- Support verified opportunity submissions and administrator review.
- Store source URLs and last-verified timestamps.
- Add robust AI notice parsing with citations and confidence limits.
- Integrate fraud intelligence and official verification sources.
- Support notifications, regional-language translation, and stronger
  accessibility.
- Connect real placement cells, NGOs, mentors, and institutional partners.
- Add encryption and documented data-retention controls.

## Hackathon Submission

The following fields can be completed for a competition submission:

- **Event:** Add the hackathon name.
- **Track:** Add the relevant challenge track.
- **Team:** Add team member names and responsibilities.
- **Problem category:** Student access, opportunity discovery, or application
  support.
- **Expected impact:** Make opportunity information easier to understand and
  safer for students with limited access to guidance.

## Team

Team member details are not yet recorded. Replace this section with the
participating names and responsibilities before submitting the project:

| Name | Role |
|---|---|
| TBD | Project lead / frontend |
| TBD | Feature development / design |
| TBD | Testing / documentation |

## Contributing

Contributions, bug reports, and feature requests are welcome.

1. Fork or clone the repository.
2. Create a focused branch for the change.
3. Test the relevant browser workflow.
4. Open a pull request or issue with a clear description and screenshots where
   useful.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

## Project Structure

```text
PathBridge_AI_Hackathon/
|-- index.html
|-- README.md
|-- README.txt
|-- TESTING.md
|-- HACKATHON_SUBMISSION.md
|-- LICENSE
|-- favicon.svg
`-- .nojekyll
```
