# Smart Attendance — Hazri System (Demo)

A classroom attendance demo for teachers in Pakistan. The teacher points a webcam at the class (or uploads a group photo), the app counts faces in the browser, marks that many students present, and exports an attendance report as CSV. Student list management and manual present/absent marking work in every browser, with or without a camera.

> **⚠ Honest demo limits:**
> - This counts **face presence only** — it does **not** do face recognition and cannot tell *which* student is present. "Mark N present" simply ticks the first N students in the list; the teacher must verify/correct the list by hand.
> - Face counting uses the browser's built-in **FaceDetector API** (Shape Detection API), which is only available in some Chrome/Edge versions and may need a flag. Where it is missing, the app shows a clear fallback message and the teacher enters the count manually (+ / − / type) — everything else still works.
> - Webcam access may be blocked on `file://` in some browsers; serve the page via `localhost`/HTTPS if the camera will not start. Photo upload and manual count work from `file://`.
> - No database: refreshing the page resets the student list and attendance. No photo, video or data ever leaves the device.

## Problem

Taking roll call in a class of 40–60 students eats teaching time every period, and paper registers are slow to total up and easy to lose. A quick face count gives the teacher an instant headcount to cross-check against the register, and a CSV report drops straight into Excel/Sheets for records.

## Features

- **Webcam face counting** — `getUserMedia` preview + `FaceDetector.detect()` on the live video; graceful error messages for denied permission / missing camera / blocked `file://` access
- **Group-photo upload** — same face counting on an uploaded class photo drawn to canvas
- **Graceful fallback** — if `FaceDetector` is unavailable, a clear Urdu/Roman-Urdu message explains it and manual count (+ / − buttons or typing) takes over
- **Mark present from count** — one click ticks the first N students, with an explicit warning that this is a count, not identification, and the teacher must verify
- **Student list management** — add students (roll no. + name), remove any student, toggle Present/Absent per student, "all present" and "clear attendance" shortcuts
- **12 sample students**, each visibly badged **SAMPLE** in the UI and flagged in the CSV, so demo data is never confused with real students
- **Live report summary** — total / present / absent / attendance percentage
- **CSV export** — downloads `attendance-YYYY-MM-DD.csv` with class, date, teacher, totals and per-student status (UTF-8 BOM so Urdu/Excel open it correctly); generated locally via Blob, no server
- Class/section, date (defaults to today) and teacher fields; Urdu labels with RTL rendering; mobile-responsive; works offline

## How to Run

No build step, no server, no internet needed for the list/report features.

1. Download or clone this folder.
2. Open `index.html` in a modern browser (double-click, or via `file://`).
3. For the webcam, allow camera permission when asked. If the camera is blocked on `file://`, serve the folder locally instead, e.g. `python3 -m http.server` and open `http://localhost:8000`, or just use photo upload / manual count.
4. Count faces (or set the manual count), press **"Itne students present mark karen"**, verify the list, then download the CSV report.

The whole app is a single self-contained HTML file with inline CSS and JavaScript and no external fonts, images or CDN links.

## Tech Stack

- **HTML5** — semantic markup, `<video>`, `<canvas>`, file input
- **CSS3** — inline styles, CSS variables, responsive grid, RTL support for Urdu
- **Vanilla JavaScript** — no frameworks; `navigator.mediaDevices.getUserMedia`, Shape Detection `FaceDetector`, Blob-based CSV download
- No dependencies, no build tools

## How the Face Counting Works

When the teacher presses "Chehray ginein", the app checks for `window.FaceDetector`. If present, it runs detection on the current video frame or the uploaded-photo canvas and uses the number of returned face boxes as the headcount. It stores no face data and performs no matching against enrolled students — by design, since a count is all this demo honestly provides. If the API is absent or detection fails, the manual count path is offered immediately.

## Screenshots

<!-- Add screenshots here, e.g.: -->
<!-- ![Webcam face counting](screenshots/detect.png) -->
<!-- ![Student list and report](screenshots/report.png) -->

_Screenshots to be added._

## Future Scope

- **Real face recognition** with enrolled student photos (e.g. face-api.js / MediaPipe Face Landmarker embeddings) so attendance marks the *right* students — with consent, privacy controls and on-device processing
- Persistent storage (localStorage/IndexedDB first, then a school server) so classes, students and history survive refresh
- Per-student attendance history, monthly percentage reports and low-attendance alerts for parents
- Late-arrival marking, leave applications, and timetable/period-wise attendance
- Import student lists from CSV/Excel instead of typing
- Anti-spoofing checks (liveness) if recognition is added, and an audit log of manual corrections

## Disclaimer

Demo for guidance and prototyping. Face count is not identification; the teacher's verified register remains the official record.
