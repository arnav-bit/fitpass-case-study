# FitPass — Full-Stack Engineering Take-Home

**Gym Membership & Rewards Platform**

---

## Overview

FitPass is a digital gym membership and rewards platform. Gym owners create reward programs. Members check in, earn compounding streak bonuses, and redeem perks — all tracked through a dashboard and a staff check-in interface.

You are building the **MVP** of FitPass.

**Read the full case study:** [`docs/CASE_STUDY.md`](docs/CASE_STUDY.md) | **PDF version:** [`docs/FitPass_Case_Study.pdf`](docs/FitPass_Case_Study.pdf)

---

## Rules

| | |
|---|---|
| **Time limit** | **48 hours** from the moment you receive this repo |
| **Tech stack** | Next.js App Router + Supabase + Tailwind CSS + TypeScript |
| **AI usage** | Encouraged — but you **must** document where and how in `AI_DISCLOSURE.md` |
| **Follow-up** | **30-min live call** after submission: code walkthrough + live modification |

---

## Quick Start

```bash
# 1. Clone and install
git clone <your-private-repo-url>
cd fitpass-case-study
npm install

# 2. Set up Supabase
# Create a free project at https://supabase.com
# Copy .env.example to .env.local and fill in your keys

# 3. Run your schema migration
# Apply migrations/001_schema.sql to Supabase (SQL Editor or CLI)

# 4. Start dev server
npm run dev
```

---

## What to Build

1. **Database schema** — Design from scratch. Write as SQL in `migrations/001_schema.sql`. Includes an atomic check-in RPC with **compounding streak multiplier** logic.
2. **Gym owner dashboard** — Programs list + paginated members table with drawer/modal
3. **Staff check-in interface** — Phone typeahead search + atomic check-in with multiplier feedback
4. **Member public page** — Mobile-first progress view with streak + multiplier display

Full requirements, domain rules, and the compounding multiplier spec are in [`docs/CASE_STUDY.md`](docs/CASE_STUDY.md).

---

## Required Deliverables

| File | What |
|------|------|
| `migrations/001_schema.sql` | Your schema + RPC function |
| `DECISIONS.md` | 5 non-obvious design decisions with tradeoffs explained |
| `AI_DISCLOSURE.md` | Where and how you used AI (required) |
| `README.md` | Setup instructions + design notes + what you'd do differently |
| **Vercel URL** | Live deployment link in your README |

---

## Submission

1. Push to a **private** GitHub repo
2. Invite `arnav-bit` as a collaborator
3. Deploy to **Vercel** (free tier) and include the live URL in your README
4. Submit within **48 hours** of receiving this assignment

After submission, we'll schedule a **30-minute live follow-up call** where you:
- Walk through your code and explain decisions
- Answer questions about concurrency, tradeoffs, and edge cases
- Implement a small modification to your own codebase (live, screen shared, AI allowed)

---

## Evaluation (25% each)

| Axis | Key signals |
|------|-------------|
| **Frontend Polish** | Responsive, dark mode, loading/empty/error states, multiplier UI |
| **Backend Correctness** | Schema design, RLS, atomic RPC, immutable log, streak/multiplier logic |
| **Full-Stack Integration** | Server→client data flow, typeahead UX, check-in flow end-to-end |
| **Code Quality & Taste** | File structure, naming, DECISIONS.md quality, git hygiene, AI disclosure |

---

## Questions?

Email **arnav@loyaltea.in**. Asking good questions is a positive signal.

Good luck.
