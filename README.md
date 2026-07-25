# AI Resume Analyzer

A full-stack tool that gives you instant, AI-powered feedback on your resume. Paste text or upload a PDF/DOCX, and Claude returns a score, strengths, weaknesses, ATS tips, formatting tips, and suggested bullet-point rewrites.

```
resume-analyzer-app/
├── backend/
│   ├── server.js         # Express server + file parsing + Claude API call
│   ├── package.json      # Backend dependencies
│   └── .env.example      # Copy to .env and add your API key
└── frontend/
    ├── index.html         # Upload/paste UI + results display
    ├── style.css          # Styling
    └── script.js          # Tab switching, upload, API call, rendering
```

## 1. Prerequisites

- [Node.js](https://nodejs.org/) v18 or later
- An Anthropic API key — get one at https://console.anthropic.com/settings/keys

## 2. Backend setup

```bash
cd backend
npm install
cp .env.example .env
```

Open `.env` and add your key:

```
ANTHROPIC_API_KEY=sk-ant-xxxxxxxx
```

Start the server:

```bash
npm start
```

You should see:

```
✅ Backend server running at http://localhost:3001
```

## 3. Frontend setup

No build step needed. Open `frontend/index.html` directly in your browser, or serve it locally:

```bash
cd frontend
npx serve .
```

## 4. Use it

- **Paste Text tab**: paste your resume as plain text and click "Analyze Resume."
- **Upload File tab**: upload a `.pdf` or `.docx` resume — the backend extracts the text automatically (via `pdf-parse` and `mammoth`).

You'll get back:
- An overall score (0–100) with a visual ring
- A short summary
- Strengths and weaknesses
- ATS (Applicant Tracking System) keyword/optimization tips
- Formatting tips
- Before/after rewrites for weak bullet points

## How it works

1. Frontend sends either raw text or a file (`multipart/form-data`) to `POST /api/analyze`.
2. Backend extracts plain text from PDF/DOCX if needed, builds a structured prompt, and calls the Claude API asking for a strict JSON response.
3. Backend parses and returns that JSON; the frontend renders it into cards and lists.
4. Your API key stays server-side in `.env` — never exposed to the browser.

## Next steps / ideas to extend this

- Add drag-and-drop file upload
- Let users download the feedback as a PDF report
- Compare a resume against a specific job description for tailored ATS matching
- Add a history of past analyses (needs a database)
- Support multiple resume versions side-by-side

## Troubleshooting

- **"Failed to parse analysis"** — occasionally the model may not return perfectly formed JSON; just retry.
- **File upload fails** — make sure the file is a genuine `.pdf` or `.docx` (not a renamed file), and under a few MB.
- **CORS errors** — confirm the backend is running on `http://localhost:3001`.
