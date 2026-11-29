# CVGenius — AI-Powered CV & Cover Letter Builder

<p align="center">
  <strong>Upload your CV. Paste a job description. Get a match score, missing skills, and a tailored cover letter in under 30 seconds.</strong><br/>
  Your documents stay on your device. Only the extracted text is sent to the AI.
</p>

<p align="center">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-18%2B-3C873A?logo=node.js&logoColor=white" />
  <img alt="Express" src="https://img.shields.io/badge/Express-4.x-000000?logo=express&logoColor=white" />
  <img alt="Groq" src="https://img.shields.io/badge/AI-Groq-F55036" />
  <img alt="PWA" src="https://img.shields.io/badge/PWA-installable-5A0FC8?logo=pwa&logoColor=white" />
  <img alt="License" src="https://img.shields.io/badge/License-MIT-blue" />
</p>

---

## What is CVGenius?

CVGenius is a web application that helps job seekers tailor their CV to a specific job posting. Instead of sending the same generic CV to every role, you upload your CV, paste the job description, and the app:

- **Scores how well your CV matches** the job (0–100)
- **Lists the skills you have** that the job wants
- **Lists the skills the job wants** that your CV is missing
- **Suggests specific improvements** to make your CV stronger for this role
- **Generates a tailored cover letter** that references your actual experience
- **Rewrites your CV** to incorporate missing keywords and reorganize for the role — downloadable as PDF or Word

Everything runs in your browser except the AI calls. Your CV file is processed on the server, the extracted text is sent to Groq's API, and nothing is stored anywhere.

---

## Table of Contents

- [Why CVGenius?](#why-cvgenius)
- [Features](#features)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation](#installation)
- [Running](#running)
- [Environment Variables](#environment-variables)
- [Using the App](#using-the-app)
- [API Reference](#api-reference)
- [PWA & Offline Behaviour](#pwa--offline-behaviour)
- [Security Notes](#security-notes)
- [Troubleshooting](#troubleshooting)
- [Known Limitations](#known-limitations)
- [Roadmap Ideas](#roadmap-ideas)
- [Tech Stack & Credits](#tech-stack--credits)
- [License](#license)

---

## Why CVGenius?

Most job seekers send the same CV to 30 jobs and hear back from one. The problem isn't their experience — it's that their CV doesn't speak the language of each specific role. Recruiters and Applicant Tracking Systems (ATS) scan for keywords that match the job description. A CV that says "frontend engineer" gets filtered out of a role that asks for "React developer," even if the underlying experience is identical.

Manual tailoring takes 2–3 hours per application. Most people don't do it. CVGenius reduces that to about 30 seconds:

1. Upload CV → 5 seconds
2. Paste job description → 10 seconds
3. Read the analysis → 2 minutes
4. Generate cover letter → 15 seconds
5. Download improved CV → 5 seconds

That's the entire value proposition.

| Concern | CVGenius approach |
|---------|-------------------|
| **Privacy** | CV file deleted from server after text extraction. Only text is sent to Groq. |
| **Cost** | Free to self-host. Groq's free tier handles most personal use. |
| **Speed** | Groq's LPU inference returns responses in under 3 seconds. |
| **Formats** | Reads PDF, DOCX, DOC, TXT. Writes PDF and DOCX. |
| **No database** | Every request is self-contained. Nothing persists. |
| **PWA** | Installable, works offline for the shell (AI needs internet). |

---

## Features

### Document upload
- PDF, DOCX, DOC, or TXT
- Drag-and-drop or click-to-browse
- 10 MB file limit
- Text extracted via `pdf-parse` (PDF) or `mammoth` (DOCX)

### AI analysis
- **Match score** — 0–100, honest assessment of fit
- **Summary** — one sentence from the AI about the match
- **Matching skills** — what you have that the job wants
- **Missing skills** — what the job wants that you don't have
- **Strengths** — 2–4 concrete observations from your CV
- **Improvements** — 2–4 specific, actionable suggestions
- **Keywords to add** — exact terms from the job description that should appear in your CV

### Improved CV
- AI rewrites your CV to better match the job
- Preserves all factual information (dates, companies, titles, education)
- Reorganizes bullets to emphasize relevant experience
- Adds missing keywords where they can be reasonably inferred
- Editable in-browser before download
- Downloadable as **PDF** (via Puppeteer) or **Word .docx** (via `docx` library)

### Cover letter
- Tailored to the specific role
- References 2–3 concrete experiences from your CV
- Acknowledges one gap honestly
- Under 350 words
- No clichés ("team player", "passionate")
- Copy to clipboard, download as PDF, or download as Word

### User accounts
- Simple sign-in page with username and password
- Session stored in `sessionStorage` (until browser tab closes)
- Sign-out button in header
- No server-side auth — see [Security Notes](#security-notes) for what this means

### PWA & UX
- Installable on Android, iOS, desktop
- Editorial magazine aesthetic — cream paper, serif headings, ink black, terracotta accents
- Dark mode with persisted preference
- Responsive from 320 px phones to wide desktops
- Accessible: keyboard focus states, reduced-motion support, ARIA labels

---

## How It Works

### The full pipeline

```
┌────────────────────────────────────────────────────────────┐
│ BROWSER │
│ │
│ login.html → index.html → app.js → fetch /api/* │
│ ↓ │
│ style.css (editorial theme) │
│ │
└────────────────────────┬───────────────────────────────────┘
│ HTTPS
▼
┌────────────────────────────────────────────────────────────┐
│ NODE.JS SERVER (Heroku / localhost:3000) │
│ │
│ server/index.js │
│ ├─ multer → saves uploaded file to tmp/ │
│ ├─ cv-parser.js → extracts text via pdf-parse/mammoth │
│ ├─ groq-client.js → calls Groq API with prompts │
│ ├─ prompts.js → analysis / cover letter / improve │
│ ├─ docx → builds .docx from text │
│ └─ puppeteer → renders .pdf from HTML │
│ │
└────────────────────────┬───────────────────────────────────┘
│ HTTPS
▼
┌────────────────────────────────────────────────────────────┐
│ GROQ API (LPU inference) │
│ │
│ Model: openai/gpt-oss-120b │
│ Returns: JSON (analysis) or text (cover letter, resume) │
│ │
└────────────────────────────────────────────────────────────┘

```


### The four API calls

1. **`POST /api/analyze`** — upload CV + job description. Server extracts text, calls Groq for structured JSON analysis, returns `{ cvText, analysis }`. The full `cvText` is returned so subsequent calls don't need to re-upload the file.

2. **`POST /api/improve-resume`** — CV text + job description in. Groq rewrites the CV. Returns `{ improvedResume }` (plain text).

3. **`POST /api/cover-letter`** — CV text + job description in. Groq writes a cover letter. Returns `{ coverLetter }` (plain text).

4. **`POST /api/download-resume`** — text + format (`pdf` or `docx`). Returns a binary file. Used by both the improved CV and cover letter download buttons.

### Why two different AI temperatures?

- **Analysis** uses `temperature: 0.3` — nearly deterministic. We want consistent, factual grading.
- **Improve resume** uses `temperature: 0.4` — slightly creative to improve phrasing, but still grounded.
- **Cover letter** uses `temperature: 0.7` — free-flowing prose that reads naturally rather than mechanically.

### Why `response_format: json_object` for analysis?

Without it, Groq might wrap its JSON in markdown code blocks (` ```json ... ``` `) or add commentary like "Here's my analysis:". Both would crash `JSON.parse()`. Setting `response_format: json_object` forces raw JSON — no wrapper, no extra text.

---

## Project Structure

```
cvgenius/
│
├── assets/
│   └── icons/                  # PWA home-screen icons
│       ├── icon-192.png
│       └── icon-512.png
│
├── server/
│   ├── index.js                # Express server, routes, PDF/DOCX generation
│   ├── cv-parser.js             # PDF/DOCX/TXT text extraction
│   ├── groq-client.js           # Groq API wrapper (3 functions)
│   └── prompts.js               # All LLM prompt templates
│
├── src/
│   ├── index.html               # Main app shell
│   ├── login.html               # Sign-in page
│   ├── manifest.json            # PWA manifest
│   ├── sw.js                    # Service worker
│   │
│   ├── css/
│   │   └── style.css            # Editorial design system
│   │
│   └── js/
│       └── app.js               # Main controller (state, wiring, downloads)
│
├── tmp/                         # Runtime temp files (auto-created, git-ignored)
│
├── package.json
├── package-lock.json
├── .gitignore
├── .env                         # Local dev only, git-ignored
├── start.js                     # Optional: opens Chrome on npm start
└── README.md                    # Project documentation

```


### What each file does

| File | Responsibility |
|------|----------------|
| `server/index.js` | Express app. Four API routes, static file serving, DOCX/PDF generation. |
| `server/cv-parser.js` | Extracts plain text from PDF (`pdf-parse`) or DOCX (`mammoth`). |
| `server/groq-client.js` | Three functions: `analyzeCV()`, `generateCoverLetter()`, `improveResume()`. All call Groq. |
| `server/prompts.js` | The three prompt templates. Isolated so you can tune them without touching logic. |
| `src/index.html` | The main app shell. Five `<section>` steps, only one visible at a time. |
| `src/login.html` | Standalone sign-in page with inline CSS and JS. |
| `src/manifest.json` | Declares the app installable — name, icons, theme color, `display: standalone`. |
| `src/sw.js` | Service Worker. Caches the app shell for offline use. Versioned for cache-busting. |
| `src/css/style.css` | All app styles. Editorial palette (cream / ink / terracotta) with dark mode. |
| `src/js/app.js` | The controller. Manages `state`, wires buttons, calls the API, renders results. |

---

## Requirements

- **Node.js 18+** and **npm 9+**
- A modern browser (Chrome 90+, Firefox 90+, Safari 15+, Edge 90+)
- A **Groq API key** — free from [console.groq.com/keys](https://console.groq.com/keys)

### About Groq

Groq provides LLM inference on custom LPU hardware. It's significantly faster than GPU-based providers (often 5–10× faster token throughput). The free tier includes generous rate limits for personal use. Billing is per-token, but at the volume this app uses, personal use typically costs well under $1 per month.

The default model is `openai/gpt-oss-120b`, which is available on Groq's free and developer tiers.

---

## Installation

bash
## 1. Clone or download the project
git clone <your-repo-url> cvgenius
cd cvgenius

## 2. Install Node dependencies
npm install

## 3. Set your Groq API key
export GROQ_API_KEY="gsk_your_key_here"

## 4. Start
npm start

The `server opens http://localhost:3000. You'll be redirected to the login page.`

## Windows PowerShell

```
$env:GROQ_API_KEY="gsk_your_key_here"
npm start

```

## Using a .env file (recommended for local dev)

`npm install dotenv`

Create `.env` in the project root:

```
GROQ_API_KEY=gsk_your_key_here
PORT=3000
```
For Heroku deployment, don't use `.env` — set the config var instead:

```
heroku config:set GROQ_API_KEY="gsk_your_key_here"

```

## Running

### Development
`npm start`

## Environment Variables

| **Variable** | **Required** | **Default** | **Description** |
|:--------------|:-----------:|:------------|:------------|
| GROQ_API_KEY | YES | - | Groq API key. The app won't start without it. |
| PORT | NO | 3000 | HTTP port the server listens on. |

## Getting a Groq API key
 
 Go to [console.groq.com/keys](https://console.groq.com/home)

Sign in (or create a free account)

Click **Create API Key**

Copy the key immediately — you won't see it again

Store it as an environment variable. Never commit it to Git or paste it into any file that gets pushed


## Using the App
 
 ### First-time use
  
  Open `http://localhost:3000` → redirected to login

  Enter the credentials (default: `admin` / `password` — change these in `login.html`)

  You land on the upload screen

  ### Full workflow
  
  **Step 1 — Upload your CV**
   
   Drag a PDF, DOCX, DOC, or TXT file into the dropzone, or click to browse Max 10 MB

  **Step 2 — Paste the job description**

   Paste the entire job posting, not just the title. The Analyze button stays disabled until at least 20 characters are pasted

   **Step 3 — Read the analysis**

  **Score ring** — 0–100 match score

  **Summary** — one-sentence assessment

  **Four result blocks** — matching skills, missing skills, strengths, improvements

  **Keyword chips** — exact terms from the job description to add to your CV

  **Option A — Improve your CV**
  
  Click ✨ **Improve my CV**

  The AI rewrites your CV, tailoring it to the job

  The improved CV appears in an editable text area

  Edit it if you want

  Click **⬇ Download PDF or ⬇ Download Word (.docx)**

  **Option B — Generate a cover letter**
  
  Click **Generate Cover Letter →**

  The AI writes a tailored cover letter

  Copy to clipboard, download as PDF, or download as Word

  **Start over**

    Click Start over to return to the upload screen

  ### Keyboard shortcuts

   | Shortcut | Action |
|---------|---------|
| Tab | Move between fields |
| Enter (in a textarea) | New line |
| Ctrl+V | Paste clipboard content |

## Sign out

Click **↩ Sign out** in the top-right of the header. Your session is cleared and you're returned to the login page.






