# Placement Nexus 360 (`pn360`)

AI-assisted campus recruitment and spoken mock interview platform built with Next.js 14 and Django.

## Key Features

- **Spoken Mock Interviews**: Interactive technical mock interviews with rubric evaluation using the Google Gemini SDK.
- **ATS Resume Parsing**: Parses `.pdf` (`pypdf`) and `.docx` (`python-docx`) resumes for skill-gap analysis.
- **Analytics & Dashboards**: Visualizes candidate and placement metrics with Chart.js.

## Tech Stack

- **Frontend**: Next.js 14.2, React 18, TypeScript 5, Chart.js, Lucide React
- **Backend**: Python (Django 4.2–5.0), `google-genai`, `pypdf`, `python-docx`, `Pillow`, SQLite (`db.sqlite3`)

## Prerequisites

- Node.js 18+ and npm
- Python 3.10+

## Installation & Running

Frontend:

```bash
git clone https://github.com/TheAbhayAlgorithms/pn360.git
cd pn360
npm install
cp .env.example .env.local
npm run dev
```

Backend (Django):

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Environment Variables

See `.env.example`:

| Variable | Purpose |
| :--- | :--- |
| `GEMINI_API_KEY` | Google Gemini API key (mapped to `NEXT_PUBLIC_GEMINI_API_KEY` in `next.config.mjs`) |
| `NEXT_PUBLIC_GEMINI_API_KEY` | Client/library Gemini API key referenced in `lib/gemini.ts` |

## Folder Structure

```text
.
├── app/                   # Next.js App Router pages
├── components/            # React UI components
├── lib/                   # Gemini client and helpers
├── Placement/             # Django app
├── Placement_Nexus_360/   # Django project settings & URLs
├── manage.py              # Django CLI entrypoint
├── requirements.txt       # Python dependencies
└── package.json           # Frontend scripts and dependencies
```

## Design Decisions & Known Limitations

- **No automated test suite**: `package.json` `test` script exits with `no test specified`.
- **Committed artifacts**: `db.sqlite3` and `venv/` are currently tracked in the repository.

## Contributing

1. Fork the repository and create a feature branch.
2. Run `npm run build` before opening a pull request.
