# CampusSignal: Student Academic Records

**Live demo:** [Open CampusSignal](https://profound-axolotl-4f083f.netlify.app/)

CampusSignal is a browser-based prototype for viewing student course records and calculating semester GPA (labelled eGPA in the dashboard) and cumulative GPA (CGPA). It organizes the roster by academic stream, programme, cohort, study year, and semester. Staff can search records, inspect course histories, import or export a course-level CSV, and track advising follow-ups.

This guide is written to help you understand how the source code works and how to make your first changes.

> **Demo data only:** the built-in student names, attendance, grades, and course histories are fictional. The current app stores data in the visitor's browser. It has no sign-in, server, shared database, audit log, or backup, so it is not suitable for real student records.

## 1. Open and run the app

The live version is hosted at the link above. To run the project on your computer, download or clone the repository and open `index.html` in a browser. You can also open a terminal in the project folder and run:

```bash
python -m http.server 8000
```

Then go to [http://localhost:8000](http://localhost:8000). There is no build step or package installation: the browser loads the HTML, CSS, and JavaScript files directly.

## 2. What to try in the dashboard

1. Choose a **Stream**, **Study year**, and **Semester** at the top. The summary cards and charts update for that cohort.
2. Use the search box to find a student by name or ID. The programme and review-signal menus narrow the roster further.
3. Click the three-dot button at the end of a roster row to open a student record. It shows the calculated eGPA and CGPA and lists the student's course attempts. Use **Add course** or the pencil edit button beside a course to change a result; the GPA values recalculate from the course rows.
4. Use **Import transcript CSV** to add records from a spreadsheet saved as CSV. Start with `sample-import.csv` so the column names and format match.
5. Use **Export transcript** to download the currently filtered students' course histories and derived GPA values.
6. Use **Plan follow-up** or **Mark completed** in a student profile to track an advising check-in in this browser.

**Restore demo data** replaces local student records with the original 120 fictional examples and clears the local follow-up list. It is useful when you want to discard your demo edits.

## 3. Project files

| File | What it does |
| --- | --- |
| `index.html` | Defines the page layout: navigation, filters, summary cards, chart areas, roster, advising queue, and dialogs. It also loads the CSS and JavaScript. |
| `styles.css` | Controls the visual design, colours, layout, responsive behavior, and styles for interactive states. |
| `app.js` | Contains the demo data, GPA rules, CSV handling, filtering, charts, student/course dialogs, local storage, and click handlers. |
| `sample-import.csv` | Example course-level transcript rows you can use to understand or prepare an import. |
| `README.md` | Project overview, run instructions, and this code walkthrough. |

The page is assembled from three main layers: HTML provides elements with IDs, CSS styles those elements, and JavaScript selects them by ID (for example `#streamFilter`) to fill in data and react to user actions.

## 4. How the JavaScript starts

The browser reads `index.html` and reaches `<script src="app.js"></script>` near the end of the page. This runs `app.js`.

The startup path is:

1. `loadStudentRecords()` looks in `localStorage` for records saved by an earlier visit. If there are none, it calls `buildSampleDataset()`.
2. `buildSampleDataset()` creates 120 fictional students and gives them generated course histories using `makeSampleCourses()`.
3. `init()` writes the initial sample to local storage if needed, fills the dashboard, renders the roster and advising queue, and attaches event handlers.
4. When a user changes a filter or edits a record, the app recalculates the relevant values and redraws the affected part of the page.

Useful entry points to read first in `app.js` are `init()`, `refreshDashboard()`, `renderTable()`, `renderChart()`, and `bind()`.

## 5. How student and course data are represented

A student is a JavaScript object. In simplified form, it looks like this:

```js
{
  id: "DEMO201",
  name: "Sample Student One",
  stream: "Computing",
  program: "Computer Science",
  cohort: "2025",
  year: 1,
  attendance: 91,
  courses: [ /* course objects */ ]
}
```

Each entry in `courses` is one course result, with fields such as `code`, `name`, `semester`, `credits`, `grade`, `category`, and `resultStatus`. Keeping results at course level is what lets the app calculate GPA instead of storing a manually entered GPA as the source of truth.

The arrays near the top of `app.js` define the demo content:

- `seedStudents` contains the first 20 fictional student profiles. Their starting `gpa` values are only used to generate example letter grades; `prepareStudent()` removes that field once the course history is created.
- `programData` maps each programme to a stream and a short code.
- `courseCatalog` provides example course titles for each programme.
- `firstNames` and `lastNames` are used to generate the rest of the fictional names.
- `makeSampleCourses()` uses the programme, year, and a target score to create example course rows. These rows are synthetic and are not copied from real transcripts.

To change which programmes appear in the demo, edit `programData`. To change example course titles, edit `courseCatalog`. To adjust demo records, edit `seedStudents` or the generation logic in `buildSampleDataset()`.

## 6. How eGPA and CGPA are calculated

`gradePoints` maps each supported final grade to a number: S=10, A=9, B=8, C=7, D=6, E=5, and F/N grades=0.

For a semester, `gpaFor(student, semester)` selects eligible courses in that semester and calculates:

```text
semester GPA = sum(course credits × grade points) / sum(course credits)
```

For example, a 3-credit A (9 points) and a 4-credit B (8 points) give:

```text
(3 × 9 + 4 × 8) / (3 + 4) = 8.43
```

`cgpaFor(student, throughSemester)` uses eligible course history up to the selected semester and applies the same credit-weighted calculation cumulatively. When course attempts share a `cgpaGroup`, the prototype keeps the latest attempt in that group once. If no group is provided, it uses the course code. This repeat-course rule is a demo assumption and should be confirmed by the Registrar before the calculation is used institutionally.

`includedCourse()` decides whether a row contributes to the calculation. Provisional results, P/U/W grades, and Audit, Pass/Fail, Minor, Honours, and Second Major categories are excluded. Additional courses contribute to semester GPA; they contribute to CGPA only when the student's `programComplete` field is true. `metricsFor()` brings the selected semester GPA and cumulative CGPA together for the rest of the interface.

The calculations are based on the published [VIT Chennai Academic Regulations 5.0](https://chennai.vit.ac.in/files/Academic-Regulations-5.0.pdf). The prototype labels semester GPA as **eGPA** in its UI, while the regulations call it GPA. The exact repeat, replacement, and transcript-import policies still need Registrar confirmation.

## 7. How review signals work

`status(student)` assigns a simple review label using attendance, finalized failures in the selected semester, and semester GPA:

- **Priority review / At risk:** attendance below 65%, or at least two failed results in the selected semester.
- **Review suggested / Needs attention:** attendance below 75%, any failed result, or semester GPA below 5.5, unless the priority rule applies.
- **No current flag / On track:** none of those conditions apply.

`riskScore()` is used only to order the advising queue. These are transparent demo heuristics, not a trained model, validated prediction, or academic decision. Staff should verify records and speak with students before taking action.

## 8. How charts, filters, and interactions work

- `cohortStudents()` selects students using the stream and study-year controls.
- `filtered()` applies the roster search, stream, programme, year, and review-signal filters, then sorts the results.
- `renderTable()` builds the visible roster rows and pagination controls.
- `renderChart()` draws the semester trend or the attendance-versus-CGPA student map as SVG. The trend series are calculated from the selected cohort's course rows.
- `refreshDashboard()` rebuilds the stream and programme menus, calculates the summary numbers and review-signal distribution, then refreshes the chart.
- `bind()` connects buttons and inputs to their behavior. For example, it listens for a semester change and refreshes the dashboard, roster, and advising queue.
- `openStudent()` builds a student's detail dialog. `openStudentForm()` and `openCourseForm()` create forms; their submit handlers validate the entries, save changes, then redraw the affected views.

The chart, roster, and review queue are HTML/SVG generated by JavaScript. No charting library or front-end framework is used.

## 9. Local storage and persistence

The application uses two browser storage keys:

- `campussignal-students` stores the current student and course records.
- `campussignal-checkins` stores the advising follow-up plans and completion flags.

The data belongs to the browser and device where it was entered. It is not synchronized with the hosted copy or another staff member's browser. Clearing site data or using a different browser can make the local records unavailable. The sample data can be restored with the dashboard button.

## 10. Importing and exporting transcript CSV

Use [sample-import.csv](sample-import.csv) as the import template. Required columns are:

```text
Student ID, Student Name, Programme, Semester, Course Code, Course Name, Credits, Grade
```

Optional columns are `Stream`, `Cohort`, `Year`, `Attendance (%)`, `Category`, `Result Status`, `CGPA Group`, and `Programme Complete`. Each CSV row represents one course result. Supported grades are S, A, B, C, D, E, F, N, N1, N2, N3, N4, P, U, and W. Category values are Programme, Additional, Audit, Pass/Fail, Minor, Honours, and Second Major. Result status must be Final or Provisional.

`parseCsv()` reads quoted CSV values. `importCsvFile()` maps header names to fields, validates students and courses, skips invalid or duplicate course/semester rows, saves accepted rows, and refreshes the dashboard. `exportCsv()` creates a CSV containing each filtered student's course history plus the calculated eGPA and CGPA.

## 11. How to make a small change

For example, to rename a dashboard heading:

1. Open `index.html` in a code editor.
2. Search for the visible heading text and edit it.
3. Save the file and refresh the page in your browser.

To change a grade-point mapping, edit `gradePoints` in `app.js`. To change the review thresholds, edit `status()`. To change colors or spacing, edit the matching CSS rules in `styles.css`. After editing the project locally, upload or redeploy the changed files to your hosting service to update the live site.

## 12. Limitations and next steps

This is a front-end portfolio prototype, not a registrar system. Before an educational authority uses real records, the project needs an approved transcript data source, an authenticated backend, role-based access, secure storage and transport, audit history, backups, data correction and retention processes, and a calculation policy approved by the Registrar. Review flags should be evaluated by the institution before being used to support staff decisions.

Possible engineering next steps:

- Move records and GPA calculations to a tested Python API and institution-managed database.
- Add staff authentication, authorization, audit events, and reliable backups.
- Add validation tests for GPA, repeated courses, excluded categories, and CSV imports.
- Make the calculation policy configurable by programme if approved rules differ.
- Improve accessibility and test the interface with keyboard-only navigation and assistive technology.

## Technology

- HTML5 for page structure
- CSS3 for styling and responsive layout
- Vanilla JavaScript for application behavior
- SVG for interactive charts
- `localStorage` for browser-local demo persistence
