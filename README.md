# A4 Attendance System

Automated classroom attendance via face recognition, built for the A4 Complex
Computing Problem (Artificial Intelligence, BSCS 5, Bahria University, Lahore Campus).

**Team:** Mian AbdurRahman Qayyum (03-134242-039) · Abdullah Akbar (03-134242-005)

A teacher uploads 2-3 classroom photos from a phone; the system detects every
face, runs a liveness check, matches against enrolled students, marks attendance
with timestamp and class, and routes uncertain faces to a human review queue.

## Repository map

| Path | Contents |
|---|---|
| `attendance-system/backend/` | FastAPI app, recognition pipeline, SQLite storage, evaluation and training scripts |
| `attendance-system/frontend/` | React (Vite) mobile-first UI: Mark, Classes, Students, Review, Records |
| `attendance-system/pad/` | Presentation-attack-detection extension: scripts, measured results, report |
| `attendance-system/docs/` | Report draft, problem analysis, dataset description, consent form, results, demo script, viva prep |
| `attendance-system/reports/` | Measured evaluation outputs (ROC, FAR/FRR/EER, liveness sweeps) |
| `demo/` | Recorded demo video, its narration script, and a recorded spoof check (`spoof-check.mp4` + raw scores) |
| `Submission-Links.docx` / `.pdf` | One-page submission cover with links to the repo, report, spoofing video and demo video |

## Quick start

Full setup, configuration, API reference and reproduction steps are in
[`attendance-system/README.md`](attendance-system/README.md).

```bash
cd attendance-system/backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

cd ../frontend
npm install
npm run dev -- --host
```

Runs in mock mode without the ML stack; install `requirements-ml.txt` (CPU
torch + facenet-pytorch + ultralytics) plus the YOLO-face weights for real
recognition. The app serves the built frontend on port 8000 in production mode.

## Deliverables

| Deliverable | Location |
|---|---|
| Project report (final: md, docx, pdf) | `attendance-system/docs/report-draft.md`, `Smart-Attendance-Report.docx`, `Smart-Attendance-Report.pdf` |
| Measured results | `attendance-system/docs/results.md`, `attendance-system/reports/` |
| Problem analysis / threat model | `attendance-system/docs/problem-analysis.md` |
| Dataset description | `attendance-system/docs/dataset.md` |
| Consent form template | `attendance-system/docs/consent-form.md` |
| Demo video (91 s, narrated) | `demo/attendance-project-tts.mp4` |
| Recorded spoof check (print rejected, replay accepted) | `demo/spoof-check.mp4`, `demo/spoof-check.json` |
| Demo script | `demo/script.md` |
| Viva preparation | `attendance-system/docs/viva-prep.md` |

## Privacy

This repository intentionally contains **no face images of participants, no
biometric datasets, no model weights, no databases and no encryption keys**.
Enrollment photos stay with their owners; the system stores only encrypted
embeddings at runtime. The demo clips may show public benchmark samples (LFW,
CASIA-FASD, SiW), which are downloaded by the scripts described in
`attendance-system/README.md`.
