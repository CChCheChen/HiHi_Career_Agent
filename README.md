# HiHi Career Agent

HiHi Career Agent is a lightweight, local web app for organizing a job search from discovery through interview preparation. It brings job-board listings and direct employer career pages into one manually maintained pipeline.

## Features

- **Overview:** See pipeline counts, strong-fit opportunities, active interviews, follow-ups due, recently saved roles, and upcoming interview prep.
- **Job pipeline:** Add, edit, search, filter, and remove opportunities. Track company, title, location, source, posting date, application URL, estimated fit score, status, follow-up date, and notes.
- **Interview prep:** Keep interview stage, date, format, prep notes, and a link to the related job together.
- **Career pages:** Open LinkedIn, Indeed, WorkBC, and 27 employer career sites across technology, Canadian finance, consulting, telecom, and public service.
- **Career profile:** Review starter job tracks, example titles, ATS keywords, search preferences, and the fit-score guide.
- **Backup:** Export the current browser data to JSON and import a previous backup.

## Start the app

Requires Python 3. From this project folder, run:

```bash
python3 server.py
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in a browser. Stop the server with `Ctrl+C`.

There are no package installs, accounts, API keys, or external database required. The server binds to the local loopback address.

## Suggested workflow

1. Search LinkedIn, Indeed, referrals, and employer career sites. The app includes direct links to a broad set of large employers so the search is not limited to job boards.
2. Add promising openings to the pipeline. Record the original posting date and URL, then check that the role is still open and matches your location and eligibility.
3. Estimate fit against the role requirements and add missing skills or follow-up actions to the notes.
4. Tailor application materials from verified experience, review them, and submit through the employer or job-board site.
5. Update the application status and schedule follow-ups. Add interview prep when a conversation is booked.

The profile suggests prioritizing roles posted within seven days and uses these fit-score bands: **90–100** priority, **80–89** customize and apply, **70–79** manual review, and **below 70** generally skip. These scores are estimates of candidate-role alignment; they are not employer ATS scores or interview probabilities. Check mandatory requirements and work eligibility separately.

## Data and limitations

Job and interview records are stored in the current browser profile with `localStorage`. They do not sync across browsers or devices. Export a backup before clearing browser data or switching profiles. Imported backups replace the current local records.

The app does not fetch or scrape job listings, monitor email, generate resumes, or submit applications. Career-page links open the employer's site; verify each listing and complete the application there. Review every application before submitting.
