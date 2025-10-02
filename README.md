# AI Career Coach

A modern full-stack web application that provides **AI-powered career guidance**. It helps users with personalized cover letters, industry insights, and interview preparation.

---

## Features

* **User Authentication** with Clerk (secure sign-up/login).
* **Personalized Onboarding** based on industry, skills, and experience.
* **AI Content Generation**:

  * Cover Letter Builder
  * Industry Insights (skills, salaries, trends)
* **Interview Preparation** module.
* **Modern UI** using Tailwind CSS and Shadcn UI.

---

## Tech Stack

* **Framework**: Next.js (App Router)
* **Auth**: Clerk
* **Database**: Neon DB (Serverless PostgreSQL)
* **ORM**: Prisma
* **AI**: Groq (via `openai` SDK)
* **Styling**: Tailwind CSS & Shadcn UI
* **Background Jobs**: Inngest

---

## Project Structure

```
app/                # Routes & pages
├── (main)/dashboard/page.jsx
├── layout.js       # Root layout

actions/            # Server actions
├── user.js
├── dashboard.js
└── cover-letter.js

lib/prisma.js       # Prisma DB connection
prisma/schema.prisma # Database schema
middleware.js       # Auth & route protection
.env                # API keys & secrets
package.json        # Dependencies & scripts
public/             # Static assets
```

---

## Installation

```bash
# Clone repository
git clone <your-repo-url>
cd ai-career-coach

# Install dependencies
npm install

# Add environment variables to `.env`
CLERK_API_KEY=your_key
DATABASE_URL=your_neon_db_url
GROQ_API_KEY=your_key

# Start development server
npm run dev
```

---

## Troubleshooting Highlights

* **User Not Found (Clerk)** → Fixed with `npm ci` for exact versions.
* **AI Service Errors (404)** → Replaced old SDK with Groq.
* **Model Decommissioned** → Updated to stable models like `llama-3.1-8b-instant`.

---

## Customization

* Rebranded by editing `package.json`, `layout.js`, and removing old assets.
* Prepared for pushing to a fresh GitHub repo.

---

## Future Improvements

* Resume parsing for skills detection.
* Multi-language support.
* Voice-based interview training.
* Career tracking dashboards.

---

## License

This project is licensed under the **MIT License**.
