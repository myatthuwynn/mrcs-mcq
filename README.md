# MRCS MCQ Practice App

A mobile-first web app for MRCS Part A & B MCQ practice built from eMRCS 2024 Vols 1–4.

## Features
- **1,969 questions** from all 4 eMRCS volumes
- **Study mode** — immediate feedback + explanation after each question
- **Exam mode** — review all at end (simulates real exam)
- **Topic drill** — focus on one topic
- **Session sizes** — 10, 20, 30, 50 questions
- **Weak area drill** — auto-selects your lowest scoring topics
- **Analytics** — per-topic performance, session history, 7-day streak
- **Flag for review** — mark questions to revisit in session report
- Works on **mobile + desktop**, offline after first load

## Setup

### Deploy to GitHub Pages

```bash
git init
git add .
git commit -m "MRCS MCQ app v1"
git remote add origin https://github.com/YOUR_USERNAME/mrcs-mcq.git
git push -u origin main
```

Then in GitHub repo → Settings → Pages → Source: `main` branch → Save.

Your app will be live at: `https://YOUR_USERNAME.github.io/mrcs-mcq/`

### Local testing

```bash
# Python
python3 -m http.server 8080

# Then open: http://localhost:8080
```

> ⚠️ Must use a local server (not file://) because questions.json is loaded via fetch().

## Files

```
mrcs-mcq/
├── index.html        # Full app (single file)
├── questions.json    # 1,969 MCQs from eMRCS 2024 Vols 1–4
└── README.md
```

## Topic Coverage

| Topic | Questions |
|---|---|
| Anatomy | 574 |
| Pathology | 229 |
| Emergency Medicine | 119 |
| Vascular | 118 |
| Breast & Endocrine | 117 |
| Abdomen | 114 |
| Management & Legal | 102 |
| Colorectal | 85 |
| Urology | 68 |
| Upper GI | 64 |
| Microbiology | 53 |
| Critical Care | 49 |
| Orthopaedics | 44 |
| Paediatric Surgery | 36 |
| Surgical Technique | 35 |
| Transplantation | 33 |
| Hand Surgery | 27 |
| Head & Neck | 26 |
| Neurosurgery | 24 |
| Hepatobiliary | 22 |
| Skin | 16 |
| Oncology | 9 |
| Perioperative Care | 4 |

## V2 Roadmap
- Claude API for deeper explanations
- Spaced repetition algorithm
- PWA / offline mode
- Cloud sync across devices
