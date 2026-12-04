# Implementation Status and Limitations

This document compares the submitted project report with the files actually present in this repository snapshot. The status below is based on inspection of the six HTML pages and their embedded JavaScript.

| Area | Present in this repository | Status / limitation |
|---|---|---|
| Login / registration UI | `index.html` | Visual form only. Submit handler routes by selected role; it does not authenticate or create an account. |
| Patient dashboard | `patient.html` | Static layout and sample content. No patient record service or persistent medication store is connected. |
| Doctor dashboard | `doctor.html` | Static sample metrics, alerts, and report rows. No live patient list, generated reports, or measured diagnosis accuracy. |
| Patient chat | `ai_chat.html` | UI demonstration; responses are fixed explanatory text. No AI API or symptom analysis is connected. |
| Chronic follow-up | `chronic_chat.html` | Reads entered values in the browser and displays a demo message. No persistence, trend analysis, or doctor synchronization. |
| Doctor support chat | `ai_chat_doc.html` | Static chat demonstration and sample pathway labels. No clinical rule engine or decision-support service is connected. |
| Arabic / English toggle | All six pages | Implemented through page-local JavaScript translation objects and document direction changes. |
| Health map and education | `patient.html` | Map and YouTube examples are embedded from external services; content is illustrative. |
| Flask backend | Not included | Described in the report, but no Flask application source is present in this ZIP. |
| MySQL / XAMPP database | Not included | No SQL schema, migration, or database connection code is present. |
| External AI integration | Not included | No model, AI API client, endpoint, or key is included. |
| WebSocket notifications | Not included | No server-side notification channel is present. |
| Security / authentication | Not implemented in this snapshot | Do not enter real credentials or personal health information. |

## Important differences to resolve in a future implementation

- The report describes Flask, MySQL/XAMPP, external AI APIs, and real-time notification services. Those components are not present in this source archive.
- Dashboard numbers and example patient alerts are placeholders, not validated operational metrics or real patient records.
- The chronic-condition page displays a fixed demo message. It does not assess whether a reading is normal, abnormal, or urgent.
- The chat pages show fixed responses and do not interpret symptoms or lab results.
- The login and registration forms only demonstrate role-based navigation; no credentials are checked or stored.

## Safety and privacy note

This is an academic UI prototype, not a medical device or clinical decision-support product. It must not be used to diagnose, triage, monitor, or treat patients. Any future implementation would require clinical validation, professional oversight, privacy-by-design, security testing, and applicable regulatory review.
