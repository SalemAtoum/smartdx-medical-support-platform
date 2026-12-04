# SmartDX - AI-Powered Medical Support Prototype

SmartDX is a bilingual (Arabic/English) academic web prototype for a healthcare-support platform. The concept brings together patient-facing health information and monitoring screens with a doctor-facing dashboard and separate chat-style interfaces for general symptom guidance, chronic-condition follow-up, and clinician support.

> **Important project status:** This repository contains the static HTML/CSS/JavaScript front-end prototype and project documentation only. It does not include the Flask backend, MySQL database, external AI integration, authentication service, or real-time monitoring services described in the project report. Chat replies and dashboard metrics are demonstrative placeholders. This prototype is not a medical device and must not be used for diagnosis, treatment, or clinical decisions.

## Main screens

- **Login and registration** (`index.html`) - role selection and bilingual interface; submission only routes to the selected demo page. No account is created or authenticated.
- **Patient dashboard** (`patient.html`) - overview cards, medication tracker layout, nearby health-centre map, and health-education library with article/video examples.
- **Doctor dashboard** (`doctor.html`) - sample overview metrics, illustrative alerts, and sample report rows. All values are static demo data.
- **Patient assistant** (`ai_chat.html`) - conversational UI mock-up with a clearly identified demonstration response.
- **Chronic follow-up** (`chronic_chat.html`) - sample vital-sign input screen; entered values are not stored or medically interpreted.
- **Doctor support** (`ai_chat_doc.html`) - clinician chat UI mock-up; no decision-support engine is connected.

## Preview

The repository includes screenshots of the interface and architecture/design diagrams under `assets/`.

![Patient dashboard](assets/screenshots/screenshot-2026-04-11-223404.png)

![Patient chat interface](assets/screenshots/screenshot-2026-04-11-223432.png)

## Run locally

No package installation is required for the static prototype. From the repository root, run: 

```bash
python -m http.server 8000
```

Then open `http://127.0.0.1:8000` in a browser. You can also open `index.html` directly, although a local HTTP server is recommended for consistent browser behavior.

Some visual elements load from external services, including Google Fonts, Font Awesome CDN, Google Maps, and YouTube embeds; an internet connection is needed for those elements.

## Repository structure

```text
SmartDX/
├── index.html
├── patient.html
├── doctor.html
├── ai_chat.html
├── ai_chat_doc.html
├── chronic_chat.html
├── assets/
│   ├── brand/
│   ├── images/
│   ├── screenshots/
│   └── diagrams/
└── docs/
    ├── PROJECT_OVERVIEW.md
    ├── IMPLEMENTATION_STATUS.md
    └── smartdx-project-report-redacted.pdf
```

## Project documentation

- [`docs/PROJECT_OVERVIEW.md`](docs/PROJECT_OVERVIEW.md) - project goals, actors, and intended modules.
- [`docs/IMPLEMENTATION_STATUS.md`](docs/IMPLEMENTATION_STATUS.md) - a factual distinction between what is present in this repository and what is described as planned or implemented in the report.
- [`docs/smartdx-project-report-redacted.pdf`](docs/smartdx-project-report-redacted.pdf) - the most complete report found in the supplied archive; student ID numbers have been removed from its cover page.

## Privacy and safety

Do not enter real patient names, symptoms, or medical readings into this demo. The project has no secure data storage or authentication in this repository. Dashboard values are fictional examples. The report identifies the student project team, so keep this repository private unless all team members agree to public publication. Any future clinical use would require review by qualified medical professionals, validated clinical pathways, appropriate privacy/security controls, and regulatory assessment.

## Academic context

Software Engineering project: **AI-Powered Medical Diagnosis System (SmartDX)**, University of Jordan, 2026. The uploaded materials identify the project as a team academic project.
