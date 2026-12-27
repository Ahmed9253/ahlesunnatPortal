# Portfolio & Ahlesunnat Portal

A modern web application built with [Next.js](https://nextjs.org), designed to showcase portfolio work alongside a built-in content management system for projects, blog posts, and team members.

---

## Getting Started

First, install dependencies and run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to view the application.

---

## Content Admin Setup

Projects, blog posts, and team members are managed through the built-in admin panel at `http://localhost:3000/admin`.

1. Copy `.env.example` to `.env.local`:
   ```bash
   cp .env.example .env.local
   ```
2. Set a strong `ADMIN_PASSWORD` and a long, random `ADMIN_SESSION_SECRET` inside `.env.local`.
3. Restart the development server and sign in at `/admin`.

### Storage Note
Content is stored locally in `content/content.json`. This file-backed setup works for local development and Node.js hosting with a persistent writable filesystem. If deploying to a serverless environment (such as Vercel), migrate the functions in `lib/content.ts` to a persistent database before going live.

---

## Project Structure & Tech Stack

- **Framework:** [Next.js](https://nextjs.org) (App Router)
- **Styling & Fonts:** Optimized with [`next/font`](https://nextjs.org) using [Geist](https://vercel.com)
- **Main Entry:** Edit `app/page.tsx` to customize the home page (changes auto-update in development).

---

## Deployment

You can deploy this application on any Node.js server with persistent storage or via the [Vercel Platform](https://vercel.com) (after configuring a database for content persistence). Check the [Next.js Deployment Documentation](https://nextjs.org) for more details.

---

## Disclaimer

This repository and its code are provided for educational, informational, and personal use. The author assumes no responsibility or liability for how this codebase is used, modified, or deployed by third parties, and holds no affiliation with external projects derived from it.

---

## Support

If you find this project useful, feel free to leave a **star** ⭐ on the repository!
