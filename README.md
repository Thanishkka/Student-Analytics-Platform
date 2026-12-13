# CampusSignal — Academic Records & Student Support

CampusSignal is an authority-oriented prototype for reviewing academic records by stream, programme, cohort, year, and semester. It calculates semester GPA (shown as eGPA in the interface) and cumulative CGPA from course credits and finalized grades, then presents transparent review signals to support staff follow-up.

## What the prototype does

- Organizes fictional students under academic streams, programmes, cohorts, and study years.
- Calculates semester GPA as `Σ(credits × grade points) / Σ(credits)` for the selected term.
- Calculates CGPA from eligible course history, including zero-point F/N results. Repeated courses share a replacement group; the latest attempt is counted once in this demo.
- Excludes provisional results and policy-excluded course categories. Additional courses enter CGPA only when programme completion is marked.
- Lets a reviewer add/edit/remove student records and course results, import a course-level transcript CSV, export the filtered transcript, inspect student histories, and plan or complete a follow-up.
- Offers stream/year/semester filters, support signal filters, cohort trend charts, an attendance-versus-CGPA map, and a searchable paginated register.

## Calculation policy

The initial implementation follows the published [VIT Chennai Academic Regulations 5.0](https://chennai.vit.ac.in/files/Academic-Regulations-5.0.pdf): grade points S=10, A=9, B=8, C=7, D=6, E=5, F/N=0; GPA/CGPA are credit-weighted and rounded to two decimals. P/U/W have no GPA points. Audit, pass/fail, Minor, Honours, and Second Major courses are excluded. Additional courses count toward semester GPA and are included in CGPA only at programme completion.

The interface calls the selected semester GPA “eGPA” for clarity; the regulations call it GPA. Only finalized letter grades contribute. This prototype uses latest-attempt-per-course-group behavior to avoid counting a repeated course twice; a Registrar must confirm the exact replacement/substitution rules and transcript mappings before institutional use. No marks-to-grade conversion or class-relative grading is performed.

## Data and privacy boundary

The 120 starter students and their course histories are fictional, generated for demonstration, and must never be treated as institutional records. No approved institutional dataset was supplied. Import only records you are authorized to use.

This is a browser-only prototype. Student records and follow-up notes are stored in the current browser's local storage; there is no server, authentication, shared database, encrypted storage, role-based access, audit trail, backup, or multi-user synchronization. It is not ready for handling real student records. An authority deployment needs an approved source of record, authenticated roles, access logging, secure storage and transport, retention and correction workflows, backups, and a Registrar-validated calculation policy.

Review flags are simple, visible heuristics based on attendance and finalized failed grades. They are not a validated prediction model and must not be used for admissions, progression, discipline, or other automated decisions. Staff should review the source data and speak with students before acting.

## Run locally

Open `index.html` in a current browser, or serve the directory with:

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000). No build step, package installation, or external API is required.

## Course CSV import

Use [sample-import.csv](sample-import.csv) as a template. Required headers are:

```text
Student ID, Student Name, Programme, Semester, Course Code, Course Name, Credits, Grade
```

Optional headers: `Stream`, `Cohort`, `Year`, `Attendance (%)`, `Category`, `Result Status`, `CGPA Group`, and `Programme Complete`. Grades: S, A, B, C, D, E, F, N, N1–N4, P, U, or W. Category values: Programme, Additional, Audit, Pass/Fail, Minor, Honours, or Second Major. Result status is Final or Provisional. Each row is one course result. Duplicate student/course/semester rows and invalid rows are skipped; valid rows are calculated immediately. Export is a course-level transcript CSV with derived GPA values.

## Technology and structure

- HTML, CSS, and vanilla JavaScript
- Inline SVG charts
- Fictional course-level dataset generated in `app.js`
- Browser local storage for demo records and follow-up plans

```text
student-analytics-platform/
├── index.html
├── styles.css
├── app.js
├── sample-import.csv
└── README.md
```

## Individual contribution

This portfolio build includes the interface, sample records, weighted GPA engine, stream-based dashboard, CSV import/export, roster editing, and local follow-up workflow. Update this section to accurately describe your own contributions before publishing.

## Further work for institutional deployment

- Confirm grade scales, repeat/replacement rules, credit substitutions, and rounding with the Registrar.
- Add a FastAPI service and institution-managed PostgreSQL database.
- Add institutional sign-on, role-based access, audit events, encrypted backups, and student correction workflows.
- Validate the support indicators with relevant staff and representative data; assess errors and disparate impact before any decision-support use.
- Add automated calculation tests and end-to-end accessibility checks as the application moves beyond this static prototype.
