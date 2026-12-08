# ResumeAI — AI-Powered Resume Builder

[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=flat&logo=next.js)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=flat&logo=fastapi)](https://fastapi.tiangolo.com/)
[![Gemini](https://img.shields.io/badge/Gemini-2.5_Flash-4285F4?style=flat&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Neon](https://img.shields.io/badge/Postgres-Neon-00E599?style=flat&logo=postgresql&logoColor=white)](https://neon.tech/)

A full-stack resume builder with a 7-step guided form, live A4 preview, four ATS-friendly templates, Gemini-powered writing help, one-click PDF export, JWT auth and resume version history.

🔗 **Live demo:** [resume-ai-navy-omega.vercel.app](https://resume-ai-navy-omega.vercel.app) · **API docs:** [resume-ai-xrs5.onrender.com/docs](https://resume-ai-xrs5.onrender.com/docs)

> The backend runs on Render's free tier and sleeps after 15 minutes idle. The first request after that can take 30–50 seconds.

---

## 📸 Screenshots

| Landing Page | Dashboard | Resume Builder | PDF Output |
|---|---|---|---|
| ![Landing Page](docs/screenshots/landing.jpg) | ![Dashboard](docs/screenshots/dashboard.jpg) | ![Resume Builder](docs/screenshots/resume-builder.jpg) | ![PDF Output](docs/screenshots/pdf-output.jpg) |

---

## ✨ Features

- **Guided builder** — 7 steps (Basic Info, Summary, Education, Experience, Projects, Skills, Certifications) with per-step Zod validation and autosave
- **Live preview** — exact A4 page (794 × 1123 px) with zoom, updated as you type
- **4 templates** — Modern, Executive, Classic, Minimal; switch at any time
- **AI writing help (Gemini 2.5 Flash)** — improve a bullet, generate bullets for a role, generate a professional summary; rate-limited per user
- **ATS-friendly PDF** — selectable text, no absolute positioning; rendered in headless Chromium
- **Version history** — snapshots saved on update
- **Photo upload** — stored on Cloudinary
- **Auth** — JWT (python-jose) with bcrypt-hashed passwords

---

## 🏗️ Architecture

```
Browser ──▶ Next.js (Vercel) ──▶ FastAPI (Render) ──▶ Neon PostgreSQL
                                       ├──▶ Google Gemini 2.5 Flash   (AI writing)
                                       ├──▶ Browserless.io            (HTML → PDF)
                                       └──▶ Cloudinary                (photos)
```

The frontend sends the rendered resume HTML to the backend, which prints it to PDF in headless Chromium: Browserless in production, local Playwright in development.

## 🧰 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, Framer Motion, React Hook Form, Zod, Axios, Sonner |
| **Backend** | FastAPI, SQLAlchemy 2, Pydantic v2, python-jose (JWT), passlib + bcrypt |
| **Database** | PostgreSQL on Neon (production), SQLite (local default) |
| **AI** | Google Gemini 2.5 Flash via `google-genai` |
| **PDF** | Browserless.io (production) / Playwright Chromium (local) |
| **Storage** | Cloudinary (production) / local `uploads/` (development) |
| **Hosting** | Vercel (frontend), Render (backend) — auto-deploy on push to `main` |

---

## 📁 Project Structure

```
resume-ai/
├── backend/
│   ├── requirements.txt
│   ├── tests/
│   └── app/
│       ├── main.py              # FastAPI app, CORS, routers
│       ├── config.py            # Settings from environment
│       ├── database.py          # SQLAlchemy engine & session
│       ├── models.py            # User, Resume, ResumeVersion
│       ├── schemas.py           # Pydantic request/response schemas
│       ├── auth.py              # JWT + bcrypt helpers
│       ├── routes/
│       │   ├── auth.py          # /auth/register, /auth/login, /auth/me
│       │   ├── resume.py        # /resumes CRUD + versions
│       │   ├── ai.py            # /ai/improve-field, /ai/generate-bullets, /ai/generate-summary
│       │   ├── pdf.py           # /pdf/generate
│       │   └── upload.py        # /upload-photo
│       └── services/
│           ├── gemini_service.py  # Gemini client + per-user rate limiting
│           └── pdf_service.py     # Browserless / Playwright HTML → PDF
└── frontend/
    ├── app/
    │   ├── page.tsx                     # Landing page
    │   ├── login/ · register/
    │   ├── dashboard/                   # Saved resumes
    │   └── create-resume/
    │       ├── page.tsx                 # Template picker
    │       ├── form/page.tsx            # 7-step builder + live preview
    │       └── review/page.tsx          # Final review + PDF download
    ├── components/
    │   ├── templates/                   # Modern, Executive, Classic, Minimal
    │   ├── resume/                      # A4Wrapper, ScaledPreview, TemplateRenderer
    │   └── ui/                          # AI assist button + modal
    └── lib/
        ├── api.ts                       # Axios client with JWT interceptor
        ├── auth.ts                      # Token helpers
        ├── types.ts                     # ResumeData and other types
        ├── validations.ts               # Zod schemas
        └── photo.ts                     # Photo URL resolver
```

---

## 🚀 Running Locally

**Prerequisites:** Python 3.11+, Node.js 18+, a [Gemini API key](https://aistudio.google.com/apikey).

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
playwright install chromium       # used for local PDF generation
```

Create `backend/.env`:

```env
SECRET_KEY=<generate with: openssl rand -hex 32>
GEMINI_API_KEY=<your Gemini key>
ENVIRONMENT=development
# DATABASE_URL defaults to SQLite (sqlite:///./resume_gen.db); set a Postgres URL to use Postgres
```

```bash
uvicorn app.main:app --reload --port 8000
```

API docs: http://localhost:8000/docs

### Frontend

```bash
cd frontend
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local
npm run dev                       # http://localhost:3000
```

---

## 🔑 Environment Variables

### Backend

| Variable | Required | Description |
|----------|----------|-------------|
| `SECRET_KEY` | ✅ | JWT signing key |
| `GEMINI_API_KEY` | ✅ | Google Gemini API key |
| `DATABASE_URL` | | Database URL (default `sqlite:///./resume_gen.db`) |
| `ENVIRONMENT` | | `production` or `development` (default `production`) |
| `ALLOWED_ORIGINS` | | Comma-separated CORS origins (default `http://localhost:3000`) |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | | Token lifetime (default `10080`, 7 days) |
| `BROWSERLESS_API_KEY` | | Browserless.io key; if unset, local Playwright is used |
| `CLOUDINARY_CLOUD_NAME` · `CLOUDINARY_API_KEY` · `CLOUDINARY_API_SECRET` | | Cloudinary credentials; if unset, photos are saved locally |
| `API_BASE_URL` | | Public backend URL used for locally stored photo links |

### Frontend

| Variable | Description |
|----------|-------------|
| `NEXT_PUBLIC_API_URL` | Backend base URL. Baked in at build time, so changing it needs a redeploy. |

---

## 📖 API

Interactive docs: [resume-ai-xrs5.onrender.com/docs](https://resume-ai-xrs5.onrender.com/docs)

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/auth/register` | Create account, returns JWT |
| `POST` | `/auth/login` | Log in, returns JWT |
| `GET` | `/auth/me` | Current user 🔒 |

### Resumes 🔒
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/resumes/` | List your resumes |
| `POST` | `/resumes/` | Create a resume |
| `GET` | `/resumes/{id}` | Get a resume |
| `PUT` | `/resumes/{id}` | Update a resume (optionally saves a version) |
| `DELETE` | `/resumes/{id}` | Delete a resume |
| `GET` | `/resumes/{id}/versions` | Version history |

### AI 🔒
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/ai/improve-field` | Rewrite a bullet or field |
| `POST` | `/ai/generate-bullets` | Generate bullets for a role |
| `POST` | `/ai/generate-summary` | Generate a professional summary |

### PDF & Upload
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/pdf/generate` | Render resume HTML (`{ "html": "..." }`) to PDF |
| `POST` | `/upload-photo` | Upload a profile photo |

🔒 = requires `Authorization: Bearer <token>`

---

## 🚧 Roadmap

- [ ] Job-description tailoring
- [ ] ATS parse check on exported PDFs
- [ ] OAuth (Google, GitHub) login
- [ ] Public share links
- [ ] Cover letter builder

---

## 📄 License

[MIT](LICENSE) © Nilay Pandey
