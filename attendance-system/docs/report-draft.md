# Smart Attendance via Face Recognition - Project Report

**Course:** Artificial Intelligence - Complex Computing Problem (A4)
**Institution:** Bahria University, Lahore Campus
**Group:** Mian AbdurRahman Qayyum (03-134242-039), Abdullah Akbar (03-134242-005)
**Date:** 12 December 2026

---

## Abstract

We designed, built and evaluated a face-recognition attendance system that marks
students present from 2-3 classroom photos uploaded by a teacher from a phone.
The system runs as a FastAPI server on a laptop with a React mobile-first UI, uses
YOLO-face detection and FaceNet embeddings with our own open-set decision rule
(cosine threshold plus a margin between the best and second-best identity), gates
every mark behind a two-strategy liveness check, and stores only encrypted
embeddings in SQLite. On the LFW benchmark (100 enrolled identities, 196 genuine
and 80 impostor probes) we measured an EER of 6.30%, zero accepted impostors at the
operating threshold, identification F1 of 0.95, and 595 ms mean latency per face on
CPU (p95 800 ms). On print-spoof attacks, classical texture analysis accepted 100% of attacks,
while our trained CNN reduced that to 15-30% depending on threshold. We recommend
deployment with conditions, not unconditional deployment.

---

## 1. Introduction and Problem Analysis

### 1.1 Problem statement

Manual attendance costs class time and is trivially defeated by proxy marking.
Automated face recognition is faster, but a deployed system must answer harder
questions: does it still work under poor lighting, masks and angles? Can it be
fooled by a photo? Should biometric data be collected at all?

Formally: given a batch of classroom photos and an enrolled roster, produce for
each student a decision in {present, absent, flagged} plus a timestamped record,
where "flagged" means the system refuses to decide and a human reviews it.

### 1.2 Stakeholders

| Stakeholder | Wants | Fears |
|---|---|---|
| Students | fast, fair marking; no queues | misrecognition, privacy loss, no appeal path |
| Teacher | reliable list, low effort, easy corrections | fakes, long processing, disputes |
| Administration | policy compliance, audit trail | legal risk, deployment cost |
| Security staff | no proxy entry | camera blind spots |
| Data protection officer | consent, minimization, retention limits | breach of biometric data |
| Developers (us) | accurate, demonstrable system | overfitting to clean data, hidden bias |

The key tension: students fear misrecognition and privacy loss, teachers fear
fakes and extra work, the administration fears legal exposure.

### 1.3 Conflicting requirements (the heart of the CCP)

| Tension | Our choice | Evidence |
|---|---|---|
| Accuracy vs speed | nano detector at 1280 px, FaceNet 512-d, 595 ms/face on CPU | Section 5 |
| Security vs convenience | threshold 0.60 chosen for FAR=0 first; false rejects go to review | EER 6.3% |
| Spoof resistance vs usability | liveness before recognition; threshold 0.5 (30% print APCER) | Section 5.3 |
| Utility vs privacy | embeddings only, encrypted at rest, no raw photos stored | Section 3.4 |
| Fairness vs average accuracy | we report subgroup limits honestly instead of claiming fairness | Section 5.5 |

### 1.4 Threat model

| Attack | Likelihood | Impact | Mitigation in this system |
|---|---|---|---|
| Printed photo held to camera | High | High | liveness gate (texture + CNN) before recognition |
| Phone screen replay (still) | High | High | CNN liveness; moire/FFT cues in texture strategy |
| Video replay | Medium | High | CNN liveness; challenge-response not implemented |
| Mask / disguise | Low | Medium | low-confidence faces are flagged, not guessed |
| Enrollment fraud (someone else's photos) | Medium | High | consent + supervised enrollment by teacher |
| Database theft | Medium | Critical | embeddings only, encrypted with a key stored outside the DB, audit log |
| Insider access / misuse | Medium | High | optional admin key, audit trail, retention purge |
| Proxy marking by a classmate | High | Medium | liveness + open-set rejection |

Assets: face templates and attendance records (raw photos are never stored by
design). Entry points: enrollment photos, teacher-uploaded class photos, admin UI,
database file.

---

## 2. Dataset and Ethics

### 2.1 Data sources

| Source | Use | Size |
|---|---|---|
| LFW (public benchmark) | recognition evaluation, 100 identities | 13,233 images |
| CASIA-FASD (public) | liveness training (train subjects) and test (test subjects) | 8,126 frames |
| Own classroom/enrollment photos (43 photos: 36 enrollment + 7 session/test) | enrollment templates + multi-face session tests | 34 templates stored for 5 students |
| Own consented volunteers | enrollment + genuine probes | 5 students |

### 2.2 Own data collection

Own data came from 5 classmate volunteers (the enrolled students: Hamza,
Haider Ali, Mazin Jameel, Mian AbdurRahman Qayyum, Ahmad Uneeb), all of whom
have consented. Before any
photos were taken, each participant was given the consent form
(`docs/consent-form.md`) covering: face photographs for enrollment and
testing, photos in classroom conditions (distance, angles, lighting, glasses),
storage of face embeddings rather than raw photos where possible, the
retention period, and the right to withdraw and have their data deleted
(the app implements this as the "right to erasure" delete action). Collection
sessions were: (1) enrollment photos per student, and (2) classroom-condition
test photos. Photos were captured with a phone camera. Each participant was
told the retention period and their right to deletion, and can withdraw.

### 2.3 Preprocessing

1. Detection crop with 40% padding for the aligner (MTCNN fails on tight crops).
2. MTCNN alignment to 160x160 for FaceNet.
3. Liveness input: 20% padded crop resized to 80x80.
4. Augmentation for liveness training: horizontal flip, brightness jitter.

### 2.4 Limitations

Only 5 volunteers were available; the assignment target is 30-50. We
compensate with LFW for scale and report this honestly.

---

## 3. System Design

### 3.1 Architecture

```
phone browser -> React UI -> FastAPI
                               |
                    YOLO-face detection (1280 px)
                               |
                    liveness gate: texture + CNN
                               |
                    FaceNet embedding (512-d)
                               |
              cosine match: threshold + margin
                               |
              SQLite: attendance, review queue, audit log
```

### 3.2 Recognition approach

Embedding-based (FaceNet InceptionResnetV1, VGGFace2 weights) with cosine matching.
Justification: pretrained backbones are allowed, the decision logic is ours, and
embeddings make privacy-by-design possible (raw images never stored).

### 3.3 Unknown rejection (our design)

A face is accepted only if `best >= 0.60` **and** `best - second >= 0.08`.
Otherwise it becomes `unknown` or `ambiguous` and is queued for human review.
Template scores are aggregated per student (max over that student's templates) so
one student cannot occupy both first and second place in the margin check.

### 3.4 Privacy by design

1. Only embeddings stored; raw enrollment/class photos are processed in memory.
2. Embeddings encrypted at rest (Fernet; key outside the DB, file mode 0600).
3. Review crops are the only images kept, and only for flagged faces.
4. Retention purge endpoint (default 30 days).
5. Audit log for every action; right-to-erasure endpoint.
6. Optional admin API key.

### 3.5 Liveness strategies

1. **Texture (classical):** LBP histogram entropy + FFT high-frequency ratio.
2. **CNN (learned):** small conv net trained on CASIA-FASD face crops, with LFW
   real faces mixed in to avoid domain collapse.

### 3.6 Interface

React (Vite): Mark, Review, Students, Records. Mobile-first; the phone opens
`http://<laptop-ip>:5173` on the same Wi-Fi. Camera capture uses the file input with
`capture="environment"` so it works over plain HTTP (live `getUserMedia` needs HTTPS).

---

## 4. Implementation

- **Backend:** FastAPI, SQLite (no ORM), Uvicorn. Routers: students, attendance, admin.
- **Frontend:** React + Vite, 4 pages, plain CSS.
- **Models:** ultralytics YOLO-face, facenet-pytorch, torch CPU; liveness CNN trained on the RTX 5060 Ti GPU box.
- **Database:** students, face_templates, attendance (UNIQUE student+course+date ->
  no duplicate marks), review_queue, audit_log.
- **Testing:** end-to-end smoke test (`scripts/smoke_test.py`), ALL CHECKS PASSED in
  mock and real pipeline modes.

Screenshots of the five pages (taken from the running system, 12 Dec 2026):

![Mark attendance page](screenshots/upload.png)

![Classes page](screenshots/classes.png)

![Students page](screenshots/students.png)

![Review page](screenshots/review.png)

![Records page](screenshots/records.png)

---

## 5. Experiments and Evaluation

Hardware: Intel Core i3-1115G4 (4 cores), 6.7 GiB RAM. GPU (RTX 5060 Ti) used only for training.

### 5.1 Verification (LFW, 100 identities)

| Metric | Value |
|---|---|
| EER | 6.30% |
| FAR / FRR at operating point (0.60) | 0.0% / 8.99% |
| Latency per image | 595 ms mean, 800 ms p95 |

ROC/DET: `reports/roc.png`.

### 5.2 Identification (open-set)

| Metric | Value |
|---|---|
| Correct / wrong / rejected / ambiguous | 171 / 0 / 17 / 1 |
| Precision / Recall / F1 | 1.000 / 0.905 / 0.950 |
| Impostor false accepts | 0 / 80 |

### 5.3 Liveness

| Strategy | Threshold | APCER (print) | BPCER (LFW) | BPCER (webcam) |
|---|---|---|---|---|
| Texture | 0.5 | 1.000 | 0.000 | 0.000 |
| CNN | 0.5 | 0.300 | 0.010 | 0.089 |
| CNN | 0.7 | 0.150 | 0.026 | 0.200 |

Training journey (documented for honesty): full-frame training -> APCER 0.65 on
crops; crop training -> 0.12; adding LFW reals -> BPCER 0.47 -> 0.01.

PAD extension (`pad/REPORT.md`, MobileNetV3 trained on SiW): on the
subject-disjoint SiW test split ACER is 2.49% (APCER 4.98%, BPCER 0%). For
screen-replay adaptation, training on 4 of the 5 phone-captured screen videos
and testing on the fifth, a 3-seed ensemble at 224 px reached APCER 2.8% at
BPCER 0.1% (the original single-seed ResNet-18 setup: 35.1%). Zero-shot on
unseen phone-captured screen attacks it still accepts ~99%, so the remaining
gap is attack-data coverage, not model capacity.

### 5.4 Detector resolution ablation (4K classroom photos)

| imgsz | recall | latency |
|---|---|---|
| 640 | 0.362 | 274 ms |
| 960 | 0.713 | 186 ms |
| 1280 | 0.766 | 181 ms |

Detector domain fine-tuning (yolov8n-face, 8 epochs total, CPU):

| Metric (test split) | Pretrained | Fine-tuned |
|---|---|---|
| mAP50 | 0.000 | 0.919 |
| mAP50-95 | 0.000 | 0.654 |
| Precision / Recall | 0.0 / 0.0 | 0.81 / 0.93 |

Important clarification: the classroom annotations used for this fine-tuning
experiment are student/person boxes, so the fine-tuned model is a student
detector, not a tight face detector. The application itself therefore uses
the pretrained YOLO-face model (tight face boxes) by default; the fine-tuned
weights are reported as an experiment, not as the deployed face detector.

### 5.5 Fairness

Two kinds of robustness checks were done, and they should not be confused:

1. **Appearance-variation checks (done, qualitative).** The team manually
   checked recognition on our own volunteers with and without a cap, with and
   without a moustache, and with a beard, across different people. These were
   manual/session checks on the 5 volunteers, so we report them as observed
   behaviour only - no numeric per-condition rates are claimed, because no
   scored per-condition dataset was saved.
2. **Demographic fairness (not measured).** We did not record demographic
   labels (gender/age) for the 5 volunteers, and with only 5 identities any
   subgroup split would have 1-3 people per group, so demographic conclusions
   would be meaningless. LFW also has no demographic labels. A proper fairness
   evaluation needs a labelled set such as FairFace/UTKFace with enough
   identities per group (see docs/research/dataset_4_fairness.md); this is
   listed as future work rather than claimed.

### 5.6 Ablation summary

1. Liveness on vs off: without the gate a print attack of an enrolled student is
   marked present; with it, the CNN rejects 70% at threshold 0.5.
2. Threshold sweep: FAR/FRR trade-off (reports/roc.csv).
3. Detector resolution (table above).

### 5.7 Error analysis

Real failure cases observed: low-light and angled faces are rejected (safe), the
texture strategy never rejects a print attack (useless security), and the liveness
CNN is sensitive to domain (webcam vs studio faces) - the threshold must be
calibrated on the deployment camera.

---

## 6. Critical Discussion and Recommendation

### 6.1 Final configuration

YOLO-face @1280, FaceNet VGGFace2, threshold 0.60, margin 0.08, liveness CNN
threshold 0.5 (raise to 0.7 where spoofing matters more than queue time).

### 6.2 Deployment recommendation

**Deploy with conditions.** Conditions: liveness always on, human review of every
flagged face, consent + retention + deletion process, manual fallback and appeals
for every student, and a teacher confirmation before any absence is recorded.
Reasons: recognition is solid (0 accepted impostors, EER 6.3%) but liveness is not
strong enough alone to be the only defense, and attendance decisions affect people.

### 6.3 Ethics and legal

Consent, data minimization, retention, breach risk, bias, surveillance concerns,
appeals. Biometric data is sensitive personal data; in many jurisdictions it
requires explicit consent and a lawful basis. Attendance should never be decided
by an unreviewed automated decision.

### 6.4 Limitations and improvements

1. More volunteers and more spoof types (screen, replay, masks).
2. Challenge-response liveness for stronger spoof resistance.
3. Tiling for small back-row faces.
4. Template protection (hashing) beyond encryption.
5. Fairness analysis with labeled demographic data.

---

## 7. Conclusion

We built a complete, privacy-conscious, mobile-usable attendance system and
evaluated it with proper biometric metrics. The main lesson: recognition is
solvable with pretrained models; spoof resistance and fairness are the hard parts
and deserve the honest numbers we reported.

---

## References

1. Schroff et al., FaceNet: A Unified Embedding for Face Recognition and Clustering, CVPR 2015.
2. Cao et al., VGGFace2, 2017.
3. Huang et al., Labeled Faces in the Wild, 2008.
4. Zhang et al., CASIA-FASD, 2012.
5. akanametov/yolo-face, YOLO face detection models (GitHub).
6. Ultralytics YOLO documentation.
7. FastAPI, React, SQLite documentation.
8. Howard et al., MobileNetV3 (ICCV 2019) and He et al., Deep Residual Learning (CVPR 2016) - PAD backbone comparison (`pad/`).
9. ISO/IEC 30107-3, biometric presentation attack detection testing - APCER/BPCER/ACER definitions used in `pad/`.
10. SiW anti-spoofing dataset and Axon Liveness / Photo Print sample datasets (Kaggle) - PAD extension data (`pad/REPORT.md`).

## Appendix A - Reproduction

See README.md: venv setup, requirements, `uvicorn app.main:app`, `npm run dev`,
`scripts/evaluate.py`, `scripts/liveness_sweep.py`, `scripts/det_resolution.py`,
`scripts/smoke_test.py`.

## Appendix B - Individual contributions

Members: **Mian AbdurRahman Qayyum (03-134242-039)** and **Abdullah Akbar
(03-134242-005)**. Proposed split, for both members to confirm before
submission:

| Work package | Abdullah Akbar | M. AbdurRahman Qayyum | Explain in viva |
|---|---|---|---|
| Problem analysis, requirements, threat model, dataset & ethics docs | 60% | 40% | Both |
| Backend API (FastAPI): students, classes, attendance sessions, manual override, CSV export, audit log | 65% | 35% | Both |
| Recognition pipeline: detection, alignment, FaceNet embeddings, encrypted template storage | 45% | 55% | Both |
| Liveness: texture (LBP/FFT) + CNN, APCER/BPCER evaluation | 40% | 60% | Both |
| Frontend (React): Mark, Classes, Students, Review, Records pages | 80% | 20% | Both |
| Evaluation: LFW verification, detector-resolution ablation, classroom detector fine-tune | 30% | 70% | Both |
| PAD extension: SIW audit, subject-wise split, MobileNetV3/ResNet-18 training, external screen/print checks | 25% | 75% | Both |
| Testing/QA: unit tests, end-to-end smoke test, deep audit fixes | 55% | 45% | Both |
| Report writing, screenshots, demo preparation | 50% | 50% | Both |
| **Overall (per-package average)** | **50%** | **50%** | |

Both members review the results, report and final submission.

## Project links

- Repository: [https://github.com/AbdurRahman2424/a4-attendance-system](https://github.com/AbdurRahman2424/a4-attendance-system)
- Project report: [Smart-Attendance-Report.pdf](https://github.com/AbdurRahman2424/a4-attendance-system/blob/main/attendance-system/docs/Smart-Attendance-Report.pdf)
- Spoofing video: [demo/spoof-check.mp4](https://github.com/AbdurRahman2424/a4-attendance-system/blob/main/demo/spoof-check.mp4)
- Full project demo video (Remotion): [demo/attendance-project-tts.mp4](https://github.com/AbdurRahman2424/a4-attendance-system/blob/main/demo/attendance-project-tts.mp4)
