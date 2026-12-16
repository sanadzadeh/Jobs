# Jobs — Application Tracking Dashboard

A personal job search management and analytical dashboard that brings together applications, deadlines, recruitment outcomes, supporting documents and direct outreach in a single browser-based interface.

**[Open the dashboard](https://sanadzadeh.github.io/Jobs/)**

## Purpose

The project provides a structured way to manage a job search as a measurable pipeline rather than a collection of disconnected applications. It separates opportunities awaiting submission from submitted applications, highlights approaching deadlines, measures response patterns and provides access to application documents.

The Google Sheets application register is the operational source of truth. The dashboard reads an exported Excel workbook and provides an analytical and document-review interface over that snapshot.

## Getting started

1. Export the current application register from Google Sheets as Microsoft Excel (.xlsx).
2. Open the dashboard and drop the workbook onto the upload area, or select **Choose file**.
3. Navigate using the sidebar.
4. Use **Replace workbook** after updating the source register.

Both .xlsx and .xls are accepted. No build process, application server or database is required. A modern browser and internet access to load the Excel parsing library are recommended.

For local development:

```sh
git clone https://github.com/sanadzadeh/Jobs.git
cd Jobs
python3 -m http.server 8000
```

Open http://localhost:8000 and load a workbook. Use synthetic data when testing changes.

## Dashboard views

| View | Purpose |
| --- | --- |
| Overview | Application totals, live and rejected submissions, prepared opportunities, pipeline maturity, survival rate, median response time, historical activity, status distribution and job-category breakdown. |
| Pipeline | Full-width Prepared, Applied and Closed lanes; searchable cards and application detail drawers. Closed records can be hidden. |
| Applications | Searchable and filterable application register, with sorting, status and company filters, dates, response timing, contact information, document actions and CSV export. |
| Deadlines | Prepared opportunities ordered by missing deadline first and then earliest deadline, including expired and imminent applications. |
| CV & cover letters | Select an application, review or temporarily edit document text, view word and character counts and copy text. Prepared-only filtering is available. |
| Offline | Direct outreach targets, websites, contacts, outreach messages and contact status, independent of advertised vacancies. |
| Master CVs | Reusable CV templates and links to editable source documents, loaded from the workbook. |
| Data quality | Missing application dates, deadlines, apply links, folders, CV links and cover-letter links. |

Click an application row or card to open its detail drawer. Press Escape to close the drawer or / to focus application search. Light and dark themes are available.

## Workbook schema

The parser prefers a worksheet named `Applications`, falling back to the first worksheet if absent. It searches the first 26 worksheet rows (zero-based indices 0–25) for a header containing **Applied date**, **Company**, **Role** and **Status**. Blank records without a company or role are skipped.

The standard register uses the following fields:

| Column | Header | Purpose |
| --- | --- | --- |
| A | Applied date | Actual submission date; blank for prepared applications. |
| B | Company | Employer or recruitment organisation. |
| C | Role | Advertised position. |
| D | Job ID | Employer requisition or posting reference. |
| E | Status | Effective application status. |
| F | Last update | Effective status update date. |
| G | Contact | Hiring manager or recruiter. |
| H | Contact email | Contact address. |
| I | Deadline | Advertised closing date or clearly identified internal tracking date. |
| J | Notes | Role details, application history, salary, interview information and outcome evidence. |
| K | Application folder | Link to supporting materials. |
| L | Tailored CV | CV document link. |
| M | Cover letter | Cover-letter document link. |
| N | Dashboard | Relevant portfolio link. |
| O | Apply link | Vacancy or application URL. |
| P | CV text | Full CV text, where available. |
| Q | Cover letter text | Full cover letter or application response. |
| R | Manual status | Explicitly recorded workflow state. |
| S | Manual last update | Date of the recorded event. |
| T | Response time (days) | Calculated response or waiting duration. |
| U | Days since deadline | Elapsed calendar days for open applications. |
| V | Job Category | Primary role classification. |
| W | Auto-rejection hold | Set to `Yes` only if the employer confirms the application remains under consideration beyond the normal cutoff. Blank uses the standard rule. |

The parser also recognises optional Confirmation email and Latest email links. Links may be stored as Excel hyperlinks, HYPERLINK formulas or ordinary HTTP(S) URLs. Export formula results as part of the workbook; the browser is not a general spreadsheet calculation engine.

Dates are interpreted from Excel dates, Australian day/month/year strings or other browser-parseable date values. Current-day status and deadline calculations use Australia/Sydney, matching the register. Use consistent calendar dates to avoid ambiguity.

### Optional worksheets

**Offline**

Company, Industry, Website, Contact, Contact details, Status, Outreach message.

**Master CVs**

Master CV, Focus, Google Doc URL, Full CV Text, Updated, Use.

Missing optional worksheets produce empty views rather than preventing the main register from loading. The number of master CV records is determined by workbook data, although some interface copy contains a fixed historical count.

## Application lifecycle

| State | Interpretation |
| --- | --- |
| Prepared | Application materials are ready but submission has not been confirmed. |
| Applied | Application submitted; outcome pending. |
| In Progress | Analytical substage of an active application, from day 7 through day 20 after its deadline, inclusive. |
| Rejected (automatic) | Tracking assumption from day 21 after deadline when Manual status is Applied and Auto-rejection hold is not Yes. |
| Rejected (confirmed) | Explicit rejection recorded in Manual status with the actual notification date. |
| Other active states | Under review, Interview completed, No outcome found, CV acknowledged and Talent pool / EOI. |
| Other closed states | Role withdrawn, Recruitment cancelled and Ad closed. |

In Progress is a derived stage, not a separate manual status. Automatic rejection is an administrative classification and does not establish that an employer has rejected an application. A later confirmed outcome supersedes the assumption. An explicit hold prevents automatic rejection while the manual status is Applied; it does not change the official deadline, the 7–20-day In Progress window or the pending response-time cap. Clear the hold when the process concludes.

Operational conventions:

- Use the employer's closing date when known. Otherwise assign and clearly label an internal tracking deadline, normally seven days after preparation or submission under the register workflow.
- Record Applied only once submission is confirmed.
- Maintain a single application record per opportunity; add subsequent interviews and correspondence to its notes.
- Check for overlapping applications with the same hiring manager or immediate team before submitting additional roles.
- Keep application documents organised in Prepared, Applied, Rejected and Removed folders in the external document archive.
- Preserve actual dates when updating outcomes; do not change an official deadline to manipulate the analytical stage.

These are register maintenance conventions, not automated actions performed by the web application.

## Analytical methodology

Let D be the recorded deadline, A the application date, O the confirmed outcome date and t the analysis date. All intervals use calendar days.

### Application counts

- **Applied:** records with an application date.
- **Live:** submitted records whose effective status is not in the closed-status set.
- **Rejected:** submitted records classified as rejected, including automatic rejections.
- **Prepared:** records with Prepared status.
- **In Progress:** active records for which 7 ≤ t − D ≤ 20.
- **Pipeline maturity:** In Progress count divided by live submitted count, expressed as a rounded percentage; zero when no live applications exist.

### Response timing

The dashboard normally uses the numeric Response time (days) value supplied by the workbook. It recalculates this field for manually Applied records during import and uses a fallback when a suitable value is missing.

| Situation | Timing rule |
| --- | --- |
| Prepared or missing deadline | Not calculated. |
| Pending application | Days since deadline, bounded between 0 and 21. |
| Automatic rejection | 21 days. |
| Confirmed rejection before deadline, with known application date | O − A, bounded between 0 and 45. |
| Other confirmed rejection | O − D, bounded between 0 and 45. |

The median response time includes only confirmed manual rejections with valid numeric timing and deadlines. Automatic rejections are excluded. The 45-day cap means this is a bounded operational measure, not an uncapped estimate of employer response times.

### Rolling 30-day survival

For each application, define the milestone M = D + 7 days.

An application enters the denominator when:

- both application and deadline dates are available;
- M falls within the 30 calendar days ending on the analysis date (ages 0–29 days);
- the application was submitted no later than M;
- a manually closed record has a valid closure date.

A record survives when it has no confirmed closure or its confirmed closure date is strictly later than M. Closure on day seven does not count as survival.

```text
30-day survival = 100 × surviving eligible applications / eligible applications
```

The displayed value is rounded to the nearest whole percentage; an empty cohort displays no rate. This measures persistence through a defined screening milestone, not interview conversion or the probability of receiving an offer.

### Historical activity

The overview displays 12 Monday-start weeks ending in the latest week represented by an application or update date:

- Weekly application counts by actual submission date.
- Weekly rejection counts by effective Last update date (including automatic outcomes).
- Daily In Progress counts reconstructed from the interval beginning at the later of application date or deadline + 7, ending before deadline + 21 or earlier confirmed closure.
- Daily rolling 30-day survival using the same milestone methodology.

The chart uses a square-root count axis on the left to accommodate uneven activity and a linear percentage axis on the right. Historical counts are reconstructed from current records rather than immutable daily snapshots; later outcome corrections may change prior chart values.

### Categories

Strategy, Analytics, AI, Financial Crime & Risk and Other. Unrecognised or blank categories are grouped into Other. The category treemap supports filtering by status.

## Architecture

```text
Google Sheets register (maintained externally)
              |
          Excel export
              |
       Browser file upload
              |
    SheetJS parsing + normalisation
              |
        In-memory state
              |
   Views, metrics and document tools
```

The frontend is implemented with HTML, CSS and vanilla JavaScript, with custom SVG/CSS charts. SheetJS 0.18.5 is loaded on demand from jsDelivr. Google Fonts supplies typography. The browser does not use a live Sheets API or write changes back to the register.

### Repository structure

| File or directory | Responsibility |
| --- | --- |
| index.html | Entry point, upload screen, shell, drawer and active script loading order. |
| core.js | Workbook parser, date handling, state, status logic, response timing, filters and shared utilities. |
| xlsx-loader.js | On-demand SheetJS loading and workbook import. |
| views.js | Base dashboard views, chart helpers, event binding and quality checks. |
| pipeline-layout.js | Current pipeline lanes and responsive card layout. |
| overview-merge.js | Consolidated overview, In Progress logic, survival calculation and category visualisation. |
| weekly-axis.js | Weekly activity and reconstructed daily progress/survival chart. |
| actions.js | Document hydration, clipboard actions, workbook extensions, application table and drawer overrides, cache handling. |
| documents-data.js | Bundled compressed document text used by the document hydration logic. |
| offline.js | Offline outreach worksheet parser and view. |
| master-cvs.js | Master CV worksheet parser and view. |
| styles.css | Shared visual design, layout, themes and responsive styles. |
| landing.css | Upload landing page styling. |
| documents.css | Document review styling. |
| actions-clean.js, runtime-fixes.js, deadline-sort-desc.js | Additional retained scripts; not loaded by the current index.html. |
| applications/ | Historical application-specific artefacts, organised by year and opportunity. |

The script order in index.html matters: later files override some functions defined earlier. Inspect the effective implementation before modifying shared behaviour.

## Document handling and privacy

The application is hosted in a public repository. Do not commit private application registers, personal contact details, confidential correspondence, credentials or unredacted CVs and cover letters.

Workbook data is read in the browser. However, the current implementation also writes a register cache to localStorage (excluding the two main CV/cover text fields) and clears that cache at page startup. Theme and navigation preferences persist separately. The cache can contain notes, contact details and offline outreach messages. Browser-local storage is not encrypted application storage.

The bundled document data is gzip-compressed and Base64-encoded, not encrypted. It is publicly retrievable wherever the repository or hosted assets are public. Review and sanitise existing bundled and historical documents before sharing the project broadly. Document hydration matches on job ID or normalised company and role and may overwrite workbook document text for matching records.

Document edits in the review view are temporary and do not update Google Docs or the source spreadsheet. External links open their respective services and remain subject to their access permissions. Do not treat a public dashboard URL as an authentication boundary.

## Deployment and maintenance

The project is suitable for static GitHub Pages hosting from the repository root. The entry point is index.html. No package installation or build command is needed.

When maintaining the dashboard:

1. Keep workbook headers compatible with the parser.
2. Update status rules and analytics together when changing lifecycle thresholds.
3. Review the script loading order and cache-busting version query strings in index.html.
4. Test with an anonymised workbook locally.
5. Commit the changes and check the hosted dashboard after deployment.

### Manual verification checklist

- Import valid .xlsx and .xls files; reject unsupported extensions.
- Check missing headers, empty registers and missing optional worksheets.
- Check day 6, 7, 20 and 21 lifecycle boundaries.
- Verify confirmed rejection before, on and after the deadline.
- Verify a closure on the day-seven milestone is excluded from survival.
- Check missing deadlines, empty cohorts and the response-time median.
- Verify category filtering, application search, sorting and CSV export.
- Confirm document copy actions, temporary edits and workbook replacement.
- Check light/dark mode, narrow layouts and keyboard navigation.
- Confirm no confidential or identifying information enters a public commit.

No automated test suite or build configuration is present in the current root listing.

## Known limitations

- The dashboard operates on an uploaded snapshot, not a live data connection.
- Import-time recalculation of manually Applied records follows the same 21-day rule and explicit column W hold as the register. Older exports without a hold column are recognised if their Status formula explicitly returns the manual status. A freshly exported workbook is required to reflect new employer updates.
- Internal tracking deadlines may differ from actual employer closing dates, affecting stage and survival measures.
- Missing or inconsistent application and outcome dates can distort results.
- Historical analytics depend on the latest recorded outcomes rather than a complete event history.
- Some salary information is extracted from recognised wording in Notes; free-form salary entries may not populate the drawer's salary field.
- The data-quality view identifies missing fields, not necessarily errors: a cover letter may legitimately be unnecessary.
- Current document bundle matching and localStorage handling warrant a privacy and data integrity review.
- The dashboard does not submit applications, send outreach, verify employer outcomes or modify the source register.

## Author

Khaled Sanad

This repository documents a personal application management and analytical workflow. No licence file is present in the current repository root; public visibility alone does not grant permission to reuse its contents.
