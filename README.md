# Sarkari Seva Sahayak • सरकारी सेवा सहायक

**An AI-powered, voice-first bilingual civic assistant designed to make Indian government schemes, eligibility rules, and document checklists accessible to every citizen.**

[![License: MIT](https://img.shields.io/badge/License-MIT-saffron?style=flat-square&color=FF9933)](LICENSE)
[![Language: Hindi & English](https://img.shields.io/badge/Language-हिन्दी%20%26%20English-138808?style=flat-square)](#key-features)
[![Architecture: Zero-Build Single File](https://img.shields.io/badge/Architecture-Zero--Build%20HTML5-0F172A?style=flat-square)](#project-structure)
[![AI Engine: Hybrid Cloud + Offline](https://img.shields.io/badge/AI%20Engine-Gemini%20%2B%20Offline%20Civic%20DB-2563EB?style=flat-square)](#hybrid-ai--offline-civic-engine)

---

## Overview

Across India, millions of citizens visit Jan Seva Kendras (CSCs) and public offices every day, often facing delays due to unclear eligibility rules, unfamiliarity with online portals, or missing paperwork.

**Sarkari Seva Sahayak** bridges this digital divide by turning complex government portals into a natural Hindi and English voice conversation. Built with a **citizen-first interface** and a **hybrid Cloud AI + Built-in Civic Knowledge Engine**, it captures full spoken sentences, reads checklists aloud, generates copy-ready document lists, and continues operating reliably even in low-connectivity or offline kiosk environments.

---

## Key Features

### 1. Whole-Sentence Voice Capture & Live Chatbox Dictation
- **Exclusive SpeechRecognition Pipeline:** Captures continuous multi-pause Hindi (`hi-IN`) and Indian English (`en-IN`) speech without premature microphone cutoffs (`120ms` seamless pause stitching).
- **Live Word-by-Word Dictation:** Transcribes spoken words directly into the auto-expanding chatbox in real time.
- **Smart `2.4s` Auto-Send & Edit Control:** Features a visual sentence-end countdown bar that automatically submits the query after 2.4 seconds of silence, alongside an **Edit / सुधारें** button to pause dictation and refine text manually.
- **Natural Bilingual Text-to-Speech (TTS):** Reads checklists aloud using Indian Hindi/English voices with adjustable playback speed (`0.9x`, `1.0x`, `1.15x`) and one-tap **Listen / सुनें** replay buttons.

### 2. 60fps Low-CPU Tricolor Acoustic Visualizer
- Custom HTML5 `<canvas>` harmonic orb inspired by the Digital India tricolor (**Saffron**, **Pearl White**, **India Green**, and **Ashoka Blue**).
- Reacts smoothly to live speech recognition and assistant audio playback while throttling idle frame rates and pausing on hidden tabs to conserve battery on mobile devices and public kiosks.

### 3. Day / Night Kiosk Display Modes
- **Digital India Night Mode (`#0B1120`):** Deep slate low-glare dark interface for indoor and evening use.
- **Sunlight Kiosk Day Mode (`#F4F7FB`):** High-contrast daylight palette engineered for outdoor public kiosks and bright CSC counters, complete with theme-adaptive orb rendering and flash-free boot initialization.

### 4. Hybrid AI & Offline Civic Engine (Nov 2026 Updated)
- **Zero-Error Resilience:** Automatically falls back to the built-in Bilingual Civic Knowledge Engine if no API key is configured, network connectivity drops, or Cloud API quotas/permissions (`HTTP 403/429`) are restricted—keeping the citizen experience completely uninterrupted.
- **Optional Cloud Gemini Integration:** Supports connecting a personal Google AI Studio API key (`gemini-2.5-flash`) for open-ended queries.

### 5. PIN-Protected Operator / Kiosk Console
- All administrative and technical settings are abstracted away from citizens and secured behind a PIN-protected Operator Console (default PIN: `1234`):
  - **Engine Routing Mode:** Switch between *Smart Auto (Cloud AI + Civic Fallback)*, *Built-in Civic Engine Only*, or *Live Audio Streaming*.
  - **Kiosk Display Theme Policy:** Configure *Citizen Choice (Default Night/Day)* or *Auto Schedule (6 AM – 6 PM IST Day)*.
  - **Local / State Scheme Publisher:** Add custom regional welfare schemes on the fly that immediately appear as quick-tap cards on the citizen screen.
  - **Silent System Diagnostics Log:** View timestamped runtime events without exposing technical error banners to end users.

---

## Built-in Citizen Services (Nov 2026 Knowledge Base)

| Service Card | Coverage & Official Portals |
| :--- | :--- |
| **PM-Kisan Yojana** | ₹6,000/yr DBT, 24th/25th installment status, AgriStack **Farmer ID**, e-KYC (`pmkisan.gov.in` • `155261`) |
| **Ayushman & 70+ Card** | ₹5 Lakh PM-JAY cover & **Ayushman Vay Vandana Card** for all 70+ seniors (`beneficiary.nha.gov.in` • `14555`) |
| **Income / Caste / Domicile** | State **e-District / ServicePlus** document checklists & self-declaration workflow (`edistrict.up.gov.in`) |
| **Aadhaar & PAN Services** | Free online UIDAI document update (extended to **June 14, 2027**), app email update, PAN-Aadhaar linking (`1947`) |
| **PM Awas Yojana 2.0** | PMAY-U 2.0 & PMAY-Gramin housing subsidy eligibility and BLC documents (`pmaymis.gov.in` / `pmayg.nic.in`) |
| **UP Family ID & 1076** | 12-digit *Ek Parivar Ek Pehchan* registration & UP CM Helpline (`familyid.up.gov.in` • `1076`) |
| **Ration Card & e-Shram** | ONORC biometric/app e-KYC & 12-digit e-Shram UAN accidental insurance (`nfsa.gov.in` • `eshram.gov.in`) |
| **Old Age / Widow Pension** | SSPY / NSAP pension documents & **Jeevan Pramaan** Face App life certificate (`sspy-up.gov.in` • `jeevanpramaan.gov.in`) |

---

## Quick Start

Because **Sarkari Seva Sahayak** is engineered as a zero-build, standalone web application, no `npm install` or bundler setup is required.

### Option 1: Run Locally
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/sarkari_seva_sahayak_.git
   cd sarkari_seva_sahayak_
   ```
2. Serve the folder over `http://localhost` (required by modern browsers for Web Speech API microphone access):
   ```bash
   # Using Python 3
   python -m http.server 8080

   # Or using Node.js serve
   npx serve .
   ```
3. Open `http://localhost:8080` in Chrome, Edge, or Safari and allow microphone permissions when prompted.

### Option 2: Deploy to GitHub Pages / Vercel / Netlify
- Push `index.html` to your GitHub repository and enable **GitHub Pages** (`Settings → Pages → Deploy from branch`). HTTPS is enabled automatically, allowing full voice recognition on desktop and mobile browsers.

---

## Operator Console Access

To open the kiosk administration modal:
- Click **`Operator`** in the bottom-right footer, **or**
- Press **`Ctrl + Shift + A`**, **or**
- Click the **Ashoka Emblem** in the top-left header **5 times** within 2.5 seconds.
- Enter the default PIN **`1234`** (you can update the PIN immediately after unlocking).

---

## Project Structure

```text
sarkari_seva_sahayak_/
├── index.html             # Complete single-file application (UI, Visualizer, Voice Engine, Civic DB, Operator Console)
├── demo_video_script.md   # 2-minute showcase video & lip-sync presentation script
└── README.md              # Project documentation
```

---

## Tech Stack

- **Frontend & Styling:** HTML5, Vanilla JavaScript (ES6+), Tailwind CSS, Google Fonts (`Inter` & `Noto Sans Devanagari`), Lucide Icons
- **Audio & Graphics:** Web Speech API (`SpeechRecognition` & `speechSynthesis`), HTML5 `<canvas>` 2D Acoustic Visualizer
- **AI & Persistence:** Google Gemini REST API (`gemini-2.5-flash`) with deterministic Bilingual Civic Knowledge Engine fallback, Browser `localStorage`

---

## Disclaimer & License

- **Information Disclaimer:** This application provides citizen guidance and document preparation checklists based on public government portals. Citizens should always verify final deadlines and application statuses on official **`.gov.in`** portals or at an authorized Jan Seva Kendra (CSC).
- **License:** Distributed under the MIT License. See `LICENSE` for more information.
