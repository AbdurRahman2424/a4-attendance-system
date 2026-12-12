# Narrated video script — Smart Attendance (Remotion, composition `attendance-project-tts`)

Narration is plain spoken language: numbers are spelled out, abbreviations are
avoided, and web addresses are never read aloud. Every claim maps to
`video/facts.md`. Visuals are real screenshots in `public/screenshots/`
(captured from the running app, 12 Dec 2026) with a caption strip naming the
scene; no mock UI is drawn.

## Scene 01 — The problem and the system

- **On screen:** `public/screenshots/01-mark.png` — the real Mark page with the
  "Mark attendance" panel, class picker, and photo upload.
- **Narration:** "Taking attendance by calling names is slow, and it is easy for one student to answer for another. This project is Smart Attendance. A teacher uploads two or three classroom photos from a phone, and the system marks each enrolled student it can confidently recognize."

## Scene 02 — Enrollment

- **On screen:** `public/screenshots/03-students.png` — the real Students page
  showing enrolled students and their template counts.
- **Narration:** "First, students are enrolled with a few photos each. The system does not store those photos. It stores a mathematical fingerprint of each face, called an embedding, and that embedding is encrypted."

## Scene 03 — The pipeline and the liveness gate

- **On screen:** `public/screenshots/01-mark.png` — back to the Mark page,
  cropped toward the upload panel and the pipeline footer text.
- **Narration:** "When class photos arrive, the system first finds every face. A liveness check then asks whether each face is a real person, or a photo, or a screen. Only faces that pass are compared with the enrolled fingerprints."

## Scene 04 — Never guess: the review queue

- **On screen:** `public/screenshots/04-review.png` — the real Review page
  ("Review queue").
- **Narration:** "If the best match is weak, or two students look too similar, the system does not guess. That face goes to a review queue, where a teacher confirms it or dismisses it."

## Scene 05 — Per-class marking

- **On screen:** `public/screenshots/02-classes.png` — the real Classes page.
- **Narration:** "Attendance is kept per class. Only students enrolled in the selected class can be marked in that class, and marking the same student twice on the same day is blocked automatically."

## Scene 06 — Records and corrections

- **On screen:** `public/screenshots/05-records.png` — the real Records page
  with the attendance table and Download CSV button.
- **Narration:** "Every mark is saved with the time and a confidence score. The teacher can download the day's records as a spreadsheet file, or correct a mark by hand."

## Scene 07 — Measured results

- **On screen:** `public/screenshots/01-mark.png` dimmed under a results
  caption strip (text panel only; the screenshot itself is unchanged).
- **Narration:** "On a public face benchmark, the equal error rate was six point three percent, and at the chosen threshold, zero of eighty impostors were accepted. In our anti spoofing tests, printed photos were still accepted thirty percent of the time at the standard threshold."

## Scene 08 — Honest limits and closing

- **On screen:** `public/screenshots/04-review.png` — back to the Review page,
  reinforcing human oversight.
- **Narration:** "Honestly, the anti spoofing extension is not ready to deploy. On new phone captured screen attacks it accepted almost every replay, so it stays as an advisory signal behind human review. The attendance system itself is ready to run locally, with consenting students."
