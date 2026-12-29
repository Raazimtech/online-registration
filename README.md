# Amoud University — Online Student Registration System

A responsive academic prototype for the research project **Design and Development of an Online Student Registration System**. Built with plain HTML, CSS and vanilla JavaScript. No frameworks, package installation or external dependencies.

## Run the project
Open `index.html` in a modern browser. For a public preview, enable GitHub Pages from the repository's `main` branch.

## Demonstration administrator account
- Username: `admin`
- Password: `admin123`

Students create an account from **Create account**, then sign in with their chosen username and password.

## Implemented functionality

### Student workspace
- Student account creation and sign-in with duplicate username checks.
- Personal details: full name, student ID, email, phone and year of study.
- Academic registration: academic year, semester, programme and course selection.
- Three-step form with required-field validation and a review/confirmation step.
- Optional supporting document attachments (PDF, JPG or PNG; up to 3 files, 500 KB each) stored locally in the browser.
- Unique registration reference and initial Pending status.
- Personal registration history, status tracking and administrator messages.
- Correction workflow: update a returned application and resubmit it.
- Voluntary research feedback questionnaire using five-point ratings.

### Administrator workspace
- Application totals and status summaries.
- Search and filter registrations by status and academic year.
- Review student, academic and registration details.
- Approve, reject or request corrections with a message.
- Status history for traceability, access to submitted supporting documents and record deletion.
- Add/remove programmes and courses.
- Configure registration period dates and open/closed submission status.
- Export registration records and feedback responses to CSV.

### Research evaluation dimensions
The questionnaire covers usability, reliability, accessibility, confidence/security, information accuracy, processing-time perception, satisfaction, task completion and efficiency. The administrative views present response counts and selected descriptive summaries.

## Data and security limitations

This is a **browser-only demonstration**, not a production student information system. Student accounts, passwords, registration records, catalogue settings, status history and feedback are stored in the current browser's `localStorage`. Administrator credentials are hardcoded in client-side JavaScript. Browser users can inspect or alter this data; authentication and role checks are not server-enforced. Data is not shared across devices or users.

Use fictional test data only. Do not enter real student records or real passwords. A production deployment requires an institution-approved backend and central database, server-side password hashing, secure authentication and sessions, server-enforced role permissions, HTTPS, audit logging, backups, retention rules, security testing and university approval.

The prototype demonstrates the workflow and does not claim measured improvements in registration time, satisfaction, accuracy or efficiency. Those findings require authorised user testing and actual collected data.

## Files
- `index.html` — interface and application views
- `styles.css` — responsive visual design
- `app.js` — registration, validation, storage and administration logic
