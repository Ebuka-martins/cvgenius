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
