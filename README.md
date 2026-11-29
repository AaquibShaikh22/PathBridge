# PathBridge AI

PathBridge AI is a front-end opportunity-success demo for students. It helps
users discover sample opportunities, analyze readiness gaps, understand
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
| Discover suitable opportunities | Opportunity Explorer | Search, filter, save, and track sample opportunities |
| Understand readiness | Gap Analyzer | Receive an explainable readiness score and missing-item checklist |
| Decode application notices | Application Doctor | Extract likely rules, documents, and dates |
| Avoid suspicious offers | Scam Shield | Identify common warning phrases and safer verification actions |
| Stay organized | Success Journey | Track application actions and document preparation |
| Find human help | Support Network | Prepare clear requests for mentors and institutions |
| Protect personal data | Local profile and browser storage | Keep demo data in the user's browser |

## Live Demo

No deployment URL is currently configured. Deploy the project root as a static
website using GitHub Pages, Netlify, or Vercel, then add the public URL here.

## Demo Credentials

No account or login is required. Open `index.html`, create a local profile, and
use the demo features immediately.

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

- **Opportunity Explorer** - Search and filter sample opportunities by
  keyword, type, study level, and deadline.
- **Opportunity Gap Analyzer** - Compare study level, skills, and documents
  against an opportunity's sample criteria.
- **Application Doctor** - Extract eligibility phrases, documents, and dates
  from pasted notice text.
- **Scam Shield** - Check messages for common red flags and receive safer
  verification steps.
- **Success Journey** - Track application actions and document-readiness
  checklists.
- **First-Generation Mode** - Enable guided, plain-language support.
- **Support Network** - Prepare copyable requests for placement cells,
  community partners, alumni, peers, and mentors.
- **Student Profile** - Store consent-gated profile details in the browser.
- **Local Persistence** - Save progress and application data using
  `localStorage`.

## Run the Project

No package installation or account is required.

1. Open the project folder.
2. Open `index.html` in Chrome, Edge, Firefox, or another modern browser.
3. Create a profile and begin using the available modules.

The application can also be served with a local static server:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Quick Demo Walkthrough

1. Open the student profile and save a profile.
2. Search or save an opportunity in the Explorer.
3. Run the Gap Analyzer and review the suggested next actions.
4. Use the sample notice in Application Doctor and inspect the generated
   checklist.
5. Paste a suspicious offer into Scam Shield.
6. Complete steps in Success Journey and prepare a support request.

## Testing

The project does not use an automated test framework yet. Validate changes with
this focused browser checklist:

| Area | Test |
|---|---|
| Navigation | Every sidebar item opens its matching page |
| Responsive layout | Sidebar, cards, forms, and dialogs work on desktop and mobile widths |
| Opportunity Explorer | Search, all filters, deadline sorting, save, and unsave work |
| Gap Analyzer | Different opportunities and profile inputs produce updated scores |
| Application Doctor | Sample and custom notice text generate text, dates, and document checklists |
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
- **Privacy-first demo:** Personal and progress data remain in the browser.
- **Low setup cost:** No installation, account, backend, or API key is needed.
- **Student-focused guidance:** The interface turns opportunities into small,
  actionable steps.
- **Honest AI boundaries:** The README clearly distinguishes the prototype from
  a verified or production AI system.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Browser `localStorage`

The project is contained primarily in `index.html` and does not require a
backend or build system.

## Architecture

```text
Browser
  |-- HTML and CSS render the interface
  |-- JavaScript manages navigation and feature logic
  |-- Demo opportunity records are stored in memory
  |-- localStorage persists profile and progress data
  `-- Browser clipboard API supports copy-to-clipboard actions
```

The application runs entirely on the client. Search and filtering, gap
analysis, notice extraction, and scam-pattern checks use deterministic
JavaScript logic; no server or external AI API is required.

## Data and Privacy

Profile and progress data are stored only in the current browser. No account,
cloud database, server upload, or external AI service is connected.

Avoid entering passwords, banking details, identity numbers, or other sensitive
information.

Use the **Clear all local data** option on the Student Profile page to remove
saved data.

## Honest Limitations

- Analysis uses local JavaScript and rule-based pattern matching, not a live AI
  model.
- Opportunity records are fictional demonstration data and are not live,
  verified listings.
- The Gap Analyzer is an explainable prototype checklist, not an official
  eligibility decision or selection prediction.
- Application Doctor is a text-pattern aid and may miss, misread, or misclassify
  notice conditions.
- Scam Shield is a keyword warning aid, not a fraud detector or authenticity
  guarantee.
- The demo has no backend, authentication, cloud sync, notification system,
  real mentor accounts, or document upload service.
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
