# ESI Self-Reflection — Web Deployment

A private, trilingual (English / Korean / Chinese) pre-internship self-reflection
web check for **Elim Summer Internship (ESI)**. Participants complete four short
parts on the web; responses flow into a private Google Form/Sheet; the operator
scores them and generates a tailored PDF report per participant.

This repository contains **only the public front-end** (the static web page).
All scoring, data, and reports stay private in the operator's Google account.

---

## Goal of this repo

Publish the single static page so participants can open one public link and
complete the reflection. **Deploy target: GitHub Pages.**

## Files

- `index.html` — the complete trilingual single-flow web check (4 parts, 66
  questions). It is self-contained (no build step, no dependencies to install).
  On submit it POSTs answers to a Google Form via `fetch(..., {mode:"no-cors"})`.
  - If the file is currently named `elim_all_in_one_READY.html`, **rename it to
    `index.html`** so GitHub Pages serves it as the site root.

## How it works (context — do not change this design)

```
Participant (web link, EN/KO/ZH)
   -> answers 4 parts in one flow, submits once
Google Form (data sink)  ->  Google Sheet (operator-only, private)
   -> operator runs scoring + PDF scripts in Google Apps Script
```

- The page already contains a working `CONFIG` block (Google Form action URL +
  field entry IDs, including a `lang` field). **Do not modify `CONFIG`.**
- The page sends the participant's chosen language (en/ko/zh) with each
  submission. **Do not alter the submit logic or the question content.**
- No analytics, no cookies, no third-party scripts. Keep it that way (privacy).

## What I want help with

1. Initialize this folder as a git repository.
2. Create a new GitHub repository and push to it.
3. Enable **GitHub Pages** (serve from the `main` branch, root).
4. Give me the final public URL.
5. Pause whenever GitHub login / authentication is required — I am the account
   owner and will approve those steps myself.

## Constraints

- I am a **non-developer**. Explain each step in plain language and tell me
  exactly what to click or type.
- Do **not** change the survey questions, the scoring, or the `CONFIG` values.
- This is the only page that should be public. Never commit any Google Sheet,
  response data, API key, or Apps Script file to this repo.

## Notes

- `.gitignore` should exclude anything that is not the public page
  (e.g., `*.gs`, `*.xlsx`, `*.csv`, OS files like `.DS_Store`).
- After deployment, I will test the public link end-to-end (submit once, then
  confirm the row appears in my private Google Sheet).
