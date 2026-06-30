# plug-ai-website.instructions.md — The Plug AI Website
> File-specific rules for morrisstephon51/psychic-bassoon.
> Read before writing any code in this repo.

---

## Overview

**Name:** The Plug AI  
**Live URL:** https://psychic-bassoon-cam6stef.vercel.app → theplugai.net (production)  
**Tagline:** Get Connected. Get Skilled. Get into AI.  
**Repo:** morrisstephon51/psychic-bassoon  
**Deploy branch:** `claude/amazing-mccarthy-zZl3L`  
**Vercel team:** cam6stef

---

## Folder Structure

```
/
├── app/
│   ├── layout.tsx                    # Root layout — Navbar + Footer + metadata + metadataBase
│   ├── page.tsx                      # Homepage
│   ├── contact/page.tsx              # Intake form (active)
│   ├── about/ learn/ community/      # Future scope — do not scaffold unless requested
│   ├── sitemap.ts                    # Serves /sitemap.xml (7 public routes)
│   ├── robots.ts                     # Serves /robots.txt
│   └── api/
│       └── contact/route.ts          # POST: validates 6 fields, inserts to Supabase, fires email
├── components/
│   ├── shared/ → Navbar, Footer, EmailCapture
│   └── sections/ → Homepage sections
├── lib/
│   ├── brand.ts                      # Brand tokens — import from here, never hardcode
│   ├── supabase/server.ts            # Service role client (API routes ONLY)
│   └── mailer.ts                     # Nodemailer + sendContactNotification()
└── public/
```

---

## Supabase Schema

```sql
create table contacts (
  id uuid default gen_random_uuid() primary key,
  name text not null,
  email text not null,
  phone text not null,
  zip_code text not null,
  subject text not null,
  message text not null,
  created_at timestamp with time zone default now()
);
alter table contacts enable row level security;
-- No client inserts — service role via API route only
```

---

## Contact Form Flow

Fields (all required): name · email · phone · zip_code · subject (dropdown) · message

1. Client POSTs to `/api/contact`
2. API validates 6 fields, inserts into `contacts` via service role
3. `sendContactNotification()` fires non-blocking (email failure never blocks DB insert)
4. Client shows success state

**Subject options:** Workshop Request · Partnership · Media / Press · General Question

---

## Email Config

- Config: `host: smtpout.secureserver.net`, `port: 587`, `secure: false`, `requireTLS: true`
- Email failure logs to console — does NOT surface error to user

---

## Hard Rules

1. App Router only — no `/pages` directory
2. Tailwind only — no CSS Modules, no inline styles
3. TypeScript only — no `.js` files
4. Never call Supabase from client components — API routes only
5. Never hardcode credentials — always use env vars
6. Never scaffold out-of-scope pages without explicit request
7. Always ask before modifying the Supabase schema

---

## Sitemap Routes

`/`, `/about`, `/community`, `/learn`, `/resources`, `/workshops`, `/contact`  
Submit to Google Search Console after connecting custom domain.

---

## Open Tasks

- [ ] Add Vercel env vars (SUPABASE + SMTP)
- [ ] Connect custom domain `theplugai.net`
- [ ] Submit sitemap to Google Search Console
- [ ] Add enrollment/interest form (links to community-intake-routing agent)

---

*Source: psychic-bassoon/AGENTS.md | Updated: 2026-06-30*
