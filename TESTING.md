# PathBridge AI Testing Guide

Use this guide to validate the application before a demo or submission.

## Start the Application

Open `index.html` directly in a modern browser, or serve the project locally:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Automated Validation

The project contains one HTML file and no package dependencies. Before each
submission or release, extract and syntax-check the embedded JavaScript:

```powershell
$html = Get-Content index.html -Raw
$script = [regex]::Match($html, '(?s)<script>(.*?)</script>').Groups[1].Value
[IO.File]::WriteAllText("$env:TEMP\pathbridge-script.js", $script)
node --check "$env:TEMP\pathbridge-script.js"
```

The JavaScript syntax check should produce no output and exit successfully.

## Local Storage Reset

Test clean-state behavior by clearing the application's browser data:

1. Open the browser developer tools.
2. Find the Storage or Application panel.
3. Remove the `pbAI` local-storage entry.
4. Reload `index.html`.

Alternatively, use the **Clear all local data** button on the Student Profile
page.

## Browser Test Cases

| ID | Scenario | Expected result |
|---|---|---|
| NAV-01 | Click every sidebar item | Matching page becomes active |
| MOB-01 | Open the menu on a mobile viewport | Sidebar opens and Escape/outside click closes it |
| EXP-01 | Enter text in Opportunity Explorer | Matching sample cards are displayed |
| EXP-02 | Change type, level, and deadline filters | Card list updates immediately |
| EXP-03 | Clear explorer filters | All default filters and search text reset |
| EXP-04 | Save and unsave an opportunity | Counter and save button update |
| GAP-01 | Enter skill and document information | Readiness score and next actions update |
| DOC-01 | Load and analyze the sample notice | Eligibility, dates, documents, and tasks appear |
| SCAM-01 | Enter a payment and OTP warning message | High-caution red flags appear |
| JOUR-01 | Complete journey and kit items | Percentages and checkmarks update |
| JOUR-02 | Export and print the checklist | Text copy and print output work |
| APP-01 | Add an opportunity to the tracker | Application appears with Planning status |
| APP-02 | Change and remove application status | Summary and status update and persist |
| PROF-01 | Submit an incomplete profile | Consent or required-field validation blocks submission |
| PROF-02 | Save and reload a profile | Personal details remain in browser storage |
| DATA-01 | Clear all local data | Profile, saved items, and progress reset |
| MOD-01 | Open and close a modal | Focus returns to the trigger |
| MOD-02 | Tab through a modal | Focus remains inside the dialog |
| CLIP-01 | Copy a support request | Clipboard receives text or manual-copy fallback appears |

## Persistence Test

1. Save an opportunity.
2. Add an application and change its status.
3. Complete two journey tasks.
4. Save a student profile.
5. Reload the browser page.
6. Confirm that saved opportunities, application status, journey progress,
   profile details, and explorer filters remain available.

## Storage Failure Test

1. Use a browser setting or private session that blocks local storage.
2. Open the application.
3. Confirm that the app starts without a blank page or JavaScript crash.
4. Confirm that storage-dependent actions show a clear recovery message.

## Accessibility Test

- Tab through navigation and form controls in order.
- Confirm that keyboard focus is visible.
- Open a modal and press Escape.
- Confirm that focus returns to the control that opened the modal.
- Confirm that modal Tab navigation remains inside the dialog.
- Test navigation with a narrow mobile viewport.
- Verify that notifications are announced through the status/live region.

## Recommended Browser Matrix

- Chrome or Edge: desktop and mobile widths
- Firefox: desktop
- Safari: desktop or iPhone viewport when available

Record browser, device, viewport, and issue details in the test log before
submission.

## Submission Test Log

| Date | Browser | Device/Viewport | Tester | Result | Issues |
|---|---|---|---|---|---|
|  |  |  |  |  |  |

## Pre-Submission Smoke Test

- [ ] The command centre loads without console errors.
- [ ] Navigation works on desktop and mobile.
- [ ] Opportunity search and filters return the expected sample data.
- [ ] Saving and removing opportunities updates counters.
- [ ] Applications can be added, changed, removed, and reloaded.
- [ ] Gap Analyzer produces and explains a readiness score.
- [ ] Application Doctor loads the sample notice.
- [ ] Scam Shield displays its disclaimer and caution state.
- [ ] Journey progress updates and can be exported or printed.
- [ ] Profile consent and clear-data controls work.
- [ ] The modal closes with Escape and backdrop click.
- [ ] Browser storage is validated and malformed data is handled safely.
- [ ] The README links and project files are present.

## Known Manual Verification Requirement

The opportunity, notice, and scam modules are prototype demonstrations. They
require human review and must not be used as official eligibility, selection,
or fraud determinations.
