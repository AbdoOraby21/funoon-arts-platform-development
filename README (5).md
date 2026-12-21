# فُنون — Funoon Arts Platform

An Arabic platform that puts drawing, music, writing, photography and video in one place: publish your work, test your level, and book workshops and courses.

## What it does

- **Portfolios** — every member gets a public profile at `/p/[slug]` and can publish artworks at `/artwork/[id]` from the `/upload` page.
- **Courses** — chapter-based courses at `/courses/[id]` with a certificate page per course.
- **Exams** — timed exams at `/exams/[id]`; the admin side has an exam builder.
- **Explore and offers** — a browsable feed and a page for current offers.
- **Admin panel** (`/admin`) — users, content modules (a module builder), exams, offers and static pages.
- **Accounts** — register and login, with role-based access between members and admins.

Server-side logic lives in `src/actions/` (auth, artwork, exam, learn, admin) as Next.js server actions, so writes go through the server rather than the browser.

## Stack

| Layer | Choice |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4, Framer Motion, Lucide icons |
| Database | PostgreSQL via Drizzle ORM |
| Auth | Session cookie + hashed passwords (see `src/lib/auth.ts`) |

## Run locally

```bash
npm install
# set DATABASE_URL (and NEXT_PUBLIC_SITE_URL) in .env
npx drizzle-kit push     # create tables
npm run dev
```

`npm run build && npm start` for production. `npm run lint` and `npm run typecheck` are wired to ESLint and `tsc --noEmit`.
