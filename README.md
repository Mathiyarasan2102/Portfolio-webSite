# Portfolio — Mathiyarasan P

Personal portfolio site. Built with React 19, Tailwind CSS, Vite, and a Node/Express backend. Shows skills, experience, projects, and a working contact form.

## What's on the site

**Hero** — "MERN & AI Engineer", status badge (Available for Next Role), social links (GitHub, LinkedIn, WhatsApp, Email).

**About** — "Architect. Not just a Coder." Photo, availability, location (Chennai, Tamil Nadu), education (B.E. Computer Science), focus (Scalable MERN Architectures), plus download resume button.

**Experience** — MERN Stack Developer Intern at Least Action Company Pvt. Ltd. (Remote, Oct 2025 – Jan 2026). Built Lumora CMS and LuxeEstate, JWT auth + RBAC, Cloudinary media delivery, MongoDB schemas.

**Skills** — Core: JavaScript, React, Redux, HTML5/CSS3, Tailwind, Node.js, Express, MongoDB. Infrastructure: REST APIs, JWT Auth, Socket.io, MySQL, Git, Vite. Fundamentals: Python, Java. Education: B.E. CS (2022–2025), Diploma CS (2018–2021).

**System Thinking** — Engineering philosophy: RESTful Architecture, Zero-Trust Auth, Micro-Service Ready, Optimized Schemas, State Predictability, CI/CD Deployment.

**Projects** — Featured: ResuForge (AI resume builder, OpenRouter + Ollama, JWT, PDF export), Lumora Photography CMS, LuxeEstate Real Estate, NovaMart E-commerce, QuickChat Realtime (Socket.io). Archived: ListTask Manager, Weather Dash, Apple Landing Clone, Netflix Auth Flow. Each has live link, source, and demo video.

**Contact** — Form backed by `/send-email` (EmailJS via backend), reacts with hot toasts. Contact info: email, phone, Chennai location.

## Tech

Frontend: React 19, Vite, Tailwind CSS v4, Framer Motion, Lucide React, React Hot Toast, React Icons.

Backend: Node.js, Express, nodemailer, EmailJS, dotenv, cors.

## Run it

```bash
git clone https://github.com/Mathiyarasan2102/Portfolio-webSite.git
cd Portfolio-webSite
```

Frontend:
```bash
cd frontend
npm install
cp .env.example .env   # set VITE_API_URL=http://localhost:5000
npm run dev
```

Backend:
```bash
cd backend
npm install
cp .env.example .env   # set EmailJS keys + PORT=5000
npm start
```

Frontend runs on `:5173`, backend on `:5000`.

## Endpoints

- `GET /` — health check
- `POST /send-email` — contact form (name, email, subject, message)
- `POST /notify-visit` — visitor alert (called on first load)

## Deploy

Frontend on Vercel, backend on Render. Live: https://portfolio-web-site-seven-alpha.vercel.app

## Author

Mathiyarasan P — Full Stack MERN Developer, Chennai, Tamil Nadu.

- LinkedIn: https://linkedin.com/in/mathiyarasan-p
- GitHub: https://github.com/Mathiyarasan2102
- Email: mathiarasan.2102@gmail.com