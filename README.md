# FitPass — Full-Stack Engineering Take-Home

**Gym Membership & Rewards Platform**

---

## Overview

FitPass is a digital gym membership and rewards platform. Gym owners create reward programs. Members check in, earn streak bonuses, and redeem perks — all tracked through a dashboard and a staff check-in interface.

You are building the **MVP** of FitPass.

**Read the full case study:** [`docs/CASE_STUDY.md`](docs/CASE_STUDY.md)

---

## Rules

| | |
|---|---|
| **Time limit** | **48 hours** from the moment you receive this repo |
| **Tech stack** | Next.js App Router + Supabase + Tailwind CSS + TypeScript |
| **AI usage** | You may use AI tools (Copilot, ChatGPT, Claude, etc.) — but you **must** document where and how. See [AI Disclosure](#ai-disclosure) below. |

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

# 3. Run the schema migration
# Apply your migration to Supabase (SQL Editor or CLI)

# 4. Start dev server
npm run dev
```

---

## What to Build

1. **Database schema** — Design from scratch. Write as SQL in `migrations/001_schema.sql`
2. **Gym owner dashboard** — Programs list + members list with drawer/modal
3. **Staff check-in interface** — Phone typeahead search + atomic check-in
4. **Member public page** — Mobile-first progress view

Full requirements, domain rules, and evaluation criteria are in [`docs/CASE_STUDY.md`](docs/CASE_STUDY.md).

---

## Submission

1. Push to a **private** GitHub repo
2. Invite `arnav-bit` as a collaborator
3. Deploy to **Vercel** (free tier) and include the live URL in your README
4. Include your `AI_DISCLOSURE.md` (required — see below)
5. Submit within **48 hours** of receiving this assignment

---

## AI Disclosure

**This is non-negotiable.** We encourage using AI — it's how we work. But we need to understand your engineering judgment, not the AI's.

Create an `AI_DISCLOSURE.md` file in the root of your repo with:

1. **Which AI tools** you used (e.g., GitHub Copilot, ChatGPT-4, Claude, v0, Cursor)
2. **Where you used them** — be specific:
   - "Used Claude to generate the initial Supabase schema, then modified X, Y, Z"
   - "Copilot autocompleted most of the Tailwind classes"
   - "Asked ChatGPT to debug the RPC function — it suggested X, I changed it to Y because Z"
3. **What you wrote yourself** without AI assistance
4. **Where AI got it wrong** and how you fixed it

We're not penalising AI usage. We're evaluating:
- Can you **direct** AI effectively? (prompt quality)
- Can you **judge** AI output? (did you catch errors?)
- Can you **own** the code? (can you explain every line?)

A candidate who uses AI well and documents it honestly will score higher than one who pretends they didn't.

---

## Evaluation

| Axis | Weight | What we look for |
|------|--------|-----------------|
| **Frontend Polish** | 25% | Component quality, responsive, dark mode, loading/empty/error states |
| **Backend Correctness** | 25% | Schema design, RLS, atomic operations, immutable audit trail |
| **Full-Stack Integration** | 25% | Server → client data flow, typeahead UX, check-in flow end-to-end |
| **Code Quality & Taste** | 25% | File structure, naming, no over-engineering, meaningful git commits |

**Read the detailed criteria in [`docs/CASE_STUDY.md`](docs/CASE_STUDY.md).**

---

## Questions?

Email **arnav@loyaltea.in**. Asking good questions is a signal, not a weakness.

Good luck.
