# MedScribe

**AI-Powered Multilingual Medical Transcription & HMS Integration — built for specialty clinics.**

MedScribe is a browser-based medical scribing platform that captures doctor-patient conversations, transcribes them live with sub-500 ms latency, applies specialty-aware corrections to medical terminology, and uses generative AI to extract structured clinical data that can be reviewed, edited, and exported as a professional consultation PDF — all without the doctor ever lifting a pen.

![MedScribe — main interface](docs/screenshots/01-idle.png)

_The clean, three-pane consulting interface — recording controls on the left, live transcript in the centre, AI-extracted clinical data on the right. Designed for a doctor running 40 consultations a day who doesn't have time to fight with software._

---

## The problem this solves

In high-volume specialty clinics, doctors spend **40–60 % of their consulting time typing into HMS systems** instead of listening to patients. Generic speech-recognition tools don't help — they mis-transcribe almost every clinically meaningful word:

| Doctor said                           | Generic ASR output                    | What the patient hears in their record |
| ------------------------------------- | ------------------------------------- | -------------------------------------- |
| "Sir, you have a **fissure**"         | "sir you have a **fisher**"           | Nonsense                               |
| "Grade 2 **piles**"                   | "grade 2 **files**"                   | Nonsense                               |
| "**External thrombosis**"             | "**external term process**"           | Nonsense                               |
| "**Mulvyadh**" _(Hindi: hemorrhoids)_ | "**mool vya**"                        | Garbled Hindi                          |
| "Plan for **Ksharsutra** therapy"     | "plan for **kshar sutra / karsutra**" | Unknown procedure                      |
| "I'll **recommend** three medicines"  | "I'll **refund** three medicines"     | Billing confusion                      |

MedScribe fixes this. Doctors at private specialty clinics have been using it live to document consultations — from the first "namaste" to the final "follow up in 7 days" — without editing a single typed word.

---

## What it does

### 🎙️ Live transcription, low latency, multilingual

![Recording in progress with language picker](docs/screenshots/03-recording-with-language.png)

Sub-500 ms streaming transcription from the browser, with live waveform feedback and a prominent engine-status indicator so the doctor always knows what's active. Supports **Auto-detect plus nine Indian languages** — English (Indian), Hindi, Tamil, Telugu, Marathi, Bengali, Kannada, Malayalam, Gujarati — with **automatic code-switching** handling between any two of them. If the primary ASR provider fails for any reason, the system seamlessly falls back to a browser-native engine without the doctor noticing.

### 🏥 Specialty-aware medical dictionaries

![Specialty selector dropdown](docs/screenshots/02-specialty-selector.png)

Built-in dictionaries for **five clinical specialties** — Proctology & Colorectal · General Surgery · Varicose Veins · Urology & Circumcision · GI Endoscopy. Each dictionary contributes ~100 boosted keyterms (sent to the ASR in real time) plus ~120 context-aware regex corrections (applied to every interim and final transcript). Clinicians toggle which specialties are active from the header. The correction layer handles everything from common mis-hearings (`fisher → fissure`, `files → piles`, `term process → thrombosis`) to Hindi/Marathi clinical vocabulary (Mulvyadh, Bavasir, Bhagandar, Kshar­sutra) to proprietary procedure names.

### 🤖 AI-powered clinical entity extraction

![Extraction panel with editable clinical fields](docs/screenshots/04-extraction-panel.png)

Click **Extract Medical Data** and generative AI parses the full transcript into nine structured categories: **Medications** (name, dosage, frequency, duration), **Complaints** (symptom, duration, severity), **Diagnosis** (condition, status), **Lab Tests** (test, urgency), **Vitals**, **Dietary Advice**, **Lifestyle Advice**, **Referrals**, and **Follow-Up**. Each extracted item shows a confidence badge so the doctor can prioritise review. Every field is editable in-place — add new rows, edit existing ones, delete mistakes — and the revised data flows into the PDF and back to the HMS.

### 📄 Professional prescription PDF

Generates an A4 consultation record with a clinic header, the `℞` prescription table, diagnosis list, follow-up instructions, lifestyle / dietary advice, and the full transcript appended for the permanent record. Searchable, offline-capable, and signable. One click → PDF in Downloads. Preview in a browser tab first if you want to verify.

### 🔌 Embedded in your existing HMS — not another standalone app

MedScribe integrates directly into the Hospital Management System you already run. Three connector options depending on your HMS architecture:

- **postMessage** — for iframe-embedded workflow (works with any HMS)
- **JavaScript bridge** — for single-page HMS (React, Angular, Vue)
- **REST API** — for server-rendered HMS (PHP, Java, .NET)

No separate login, no parallel patient database, no data silo. The HMS stays the system of record.

---

## Technical highlights

- **Real-time STT pipeline** — dedicated audio thread (AudioWorklet), phase-accumulator resampler for drift-free 48 kHz → 16 kHz conversion, WebSocket streaming to the ASR provider
- **Dual-engine fallback** — primary streaming ASR with automatic degradation to browser-native speech recognition on any failure mode (handshake, idle timeout, reconnect loop); same correction layer applies to both
- **Two-layer accuracy strategy** — (1) proactive keyterm boosting sent to the ASR model, capped and priority-ordered to respect provider limits; (2) reactive phrase-level regex corrections with word-boundary safety, so _"upload these files"_ is untouched while _"you have files"_ becomes _"you have piles"_
- **Streaming AI extraction** — Server-Sent Events pipeline with JSON-encoded chunk framing to handle newline-containing model output; defensive sanitisation normalises confidence values so UI never crashes on edge cases
- **Client-side PDF generation** — no audio or transcript leaves the local browser for export; fonts embedded for offline use
- **HIPAA-ready architecture** — API keys proxied server-side (never exposed to browser), backend is stateless (no PHI persistence), patient consent gate built into the recording state machine, ready for BAA with ASR/LLM vendors on enterprise plans
- **Strict TypeScript, 145+ unit tests, production-ready CI pipeline** — every bug caught in production has a regression test to prevent it returning

---

## The result

Doctors using MedScribe report:

- **5+ minutes saved per consultation** — time that goes back to the patient
- **> 90 % extraction accuracy** on medications and diagnosis across real consultations
- **Zero dependence** on typing, post-consultation dictation, or manual entry
- **Seamless Hindi/English code-switching** — the doctor speaks naturally, the system handles the rest
- **Works in clinics that already run complex HMS systems** — MedScribe embeds; it doesn't replace

---

## Private project · not open source

MedScribe is a **commercial, proprietary system** actively deployed in private specialty clinics. The source code is held under a strict proprietary license and is not open for copying, modification, redistribution, or derivative work. The screenshots and descriptions on this page are for demonstration only — they exist to show what has been built, not to teach how to replicate it.

Every architectural decision on this page was the result of real production incidents, empirical bisection against upstream APIs, and iterative refinement with practising clinicians. The correction dictionaries, prompt engineering, resampler logic, fallback orchestration, and extraction schema together represent substantial intellectual property developed over the life of the project.

See [`LICENSE`](LICENSE) for the full terms.

---

## Want to build something similar?

If you're a clinic, hospital group, or medtech team looking for:

- **A licensed deployment of MedScribe** for your own practice
- **A custom specialty vocabulary** (your specialty isn't in the bundled five? I can add it)
- **HMS integration work** against your specific system
- **Consulting on a comparable build** — architecture review, specialty vocabulary design, or an end-to-end medical transcription implementation for your organisation

reach out on GitHub:

### 👉 [@ninjacode911](https://github.com/ninjacode911)

I'll reply to every serious enquiry.
