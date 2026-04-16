# FitPass — Full Case Study

**Full-Stack Engineering Take-Home Assignment**
Deadline: **48 hours** from reception | Stack: Next.js App Router + Supabase + Tailwind CSS + TypeScript

---

## 1. The Brief

FitPass is a digital gym membership and rewards platform. Gym owners create reward programs. Members check in at the gym, earn streak bonuses, and redeem perks — all tracked through a dashboard and a simple check-in interface.

You are building the **MVP** of FitPass.

---

## 2. Domain Model

### Three user types

| User | Role |
|------|------|
| **Gym Owner** | Creates reward programs, views member analytics, manages staff |
| **Staff** | Checks members in at the front desk via phone number lookup |
| **Member** | Checks in, tracks their streak, redeems rewards |

### Core rules

A gym owner creates a **reward program** with configurable rules:

- **Check-in goal**: number of check-ins to earn a reward (e.g., 20 check-ins = 1 free personal training session)
- **Streak bonus**: consecutive-day check-ins earn bonus progress (e.g., 7-day streak = 2x check-in credit on day 7)
- **Expiry**: if a member doesn't check in for N days, their progress resets to zero

### Identity model

- Members are identified by **phone number** (globally unique across the platform)
- A member can be enrolled at multiple gyms
- A gym owner can **only** see their own members — never another gym's data
- When a member enrolls, collect: phone (required), name (required), email (optional)

### Transaction model

- Every check-in creates an **immutable transaction row** — never updated, never deleted
- Corrections (e.g., accidental check-in) are recorded as a **new row with negative value** and a `reversal_of` pointer
- The **balance table** is the source of truth for current progress — never computed by summing transactions
- Balance updates must be **atomic** (`current_count = current_count + 1`, not read-then-write)

### Streak logic

A streak is the count of **consecutive calendar days** with at least one check-in.

- If a member checks in Monday, Tuesday, Wednesday → streak = 3
- If they skip Thursday and check in Friday → streak resets to 1
- Multiple check-ins on the same day count as one streak day
- The streak bonus (if configured) applies on specific streak milestones:
  - Example: "Every 7th consecutive day, the check-in counts as 2"
  - This means: on day 7 of a streak, `current_count` increments by 2 instead of 1
- Streak is tracked on the balance row, not computed from transactions

### Reward redemption

- When `current_count >= check_in_goal`, the member is reward-ready
- Staff or gym owner clicks "Redeem Reward"
- This resets `current_count` to zero (or carries over excess if you choose)
- Creates a redemption record
- The member starts a fresh cycle

---

## 3. What to Build

### 3A. Database Schema

Design and implement a Supabase Postgres schema. Write it as `migrations/001_schema.sql`.

**Required tables (minimum):**

| Table | Purpose |
|-------|---------|
| `gyms` | Tenant — gym owner profile |
| `reward_programs` | Program config (goal, streak rules, expiry) |
| `members` | Global member identity (phone unique) |
| `enrollments` | Member ↔ Program join (scoped to gym) |
| `checkin_balances` | Source of truth: current_count, streak, last_checkin_at |
| `checkin_transactions` | Immutable log of every check-in event |
| `redemptions` | Reward redemption records |

**Schema requirements:**
- Every tenant-scoped table has `gym_id` column
- All tables have `id UUID PRIMARY KEY DEFAULT gen_random_uuid()`
- Enable RLS on every table
- Add appropriate foreign keys with CASCADE rules
- Add indexes on frequently queried columns
- Use `TIMESTAMPTZ` for all timestamps
- Use `DECIMAL(10,2)` for any money values
- Include `created_at TIMESTAMPTZ DEFAULT now()` on every table

**You must also write a Supabase RPC function** for the check-in operation:

```sql
-- Function signature (you implement the body):
CREATE OR REPLACE FUNCTION perform_checkin(
  p_enrollment_id UUID,
  p_gym_id UUID,
  p_staff_id UUID DEFAULT NULL
) RETURNS JSON AS $$
  -- 1. Insert checkin_transaction (immutable)
  -- 2. Update checkin_balances atomically (current_count + credit, streak logic)
  -- 3. Return { newCount, streak, rewardReady }
  -- Must be atomic — if balance update fails, transaction must not persist
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

### 3B. Gym Owner Dashboard

**Auth:** Supabase Auth (email/password). Gym owner signs up → row created in `gyms` table.

**Route: `/dashboard/programs`**

- List all reward programs for this gym
- Each card/row shows: program name, check-in goal, active member count, members close to reward (within 80% of goal)
- "Create Program" button → form with: name, check-in goal, streak bonus config, expiry days, reward description
- Programs can be edited inline or via a detail page

**Route: `/dashboard/members`**

- Paginated table of members enrolled in this gym's programs
- Columns: Name, Phone (masked: ••••1234), Program, Progress (visual bar), Last Check-in (relative), Streak
- Sortable by last check-in date
- Search/filter by name or phone
- Click a row → **member drawer or modal** with:
  - Member name, phone, email, enrollment date
  - Progress bar toward reward (e.g., "14 / 20 check-ins")
  - Current streak count with visual indicator
  - Check-in history (last 20, most recent first): date, credit amount, streak at time
  - **"Award Check-in" button** — for manual check-ins (member forgot phone). Calls the same RPC.
  - **"Redeem Reward" button** — only visible when `current_count >= goal`. Resets progress.

### 3C. Staff Check-in Interface

**Route: `/staff`** (auth required — staff role)

- Phone number input with **live typeahead search**:
  - Debounce: 300ms
  - Minimum 2 characters to trigger search
  - Dropdown shows: member name, masked phone, program name, current progress
  - Selecting a result loads the member's check-in card
- Member card shows:
  - Name, program, progress bar, current streak
  - **"Check In" button** that calls the `perform_checkin` RPC
  - After check-in: show updated progress, new streak count, confetti/success state
  - If reward is now ready: show prominent "Reward Ready!" indicator
- Mobile-optimised (staff use their phones at the front desk)

### 3D. Member Public Page

**Route: `/member/[enrollmentId]`** (no auth — public page)

- Member name and gym name
- Visual progress: progress bar **or** stamp/dot grid (your design choice)
- Current streak with day indicators
- Reward status: "6 more check-ins to go!" or "Reward ready! Show this to staff"
- Last 5 check-in dates
- Mobile-first, dark mode support, polished design
- This page is what members share and check — it should feel premium

---

## 4. Technical Requirements

| Requirement | Detail |
|-------------|--------|
| **Framework** | Next.js App Router (latest stable) |
| **Database** | Supabase (free tier is fine) |
| **Styling** | Tailwind CSS |
| **Language** | TypeScript — no `any` types |
| **Auth** | Supabase Auth (email/password) |
| **RLS** | Enabled on every table. Gym owner sees only their data. |
| **Server Components** | Use for initial data load. `'use client'` only for interactive parts. |
| **API Routes** | Use for mutations that need server-side validation |
| **Atomic ops** | Check-in uses a database RPC, not separate API calls |
| **No `SELECT *`** | Always specify exact columns |
| **No N+1** | Batch queries. Never query inside a `.map()` loop. |
| **Error handling** | Validate at system boundaries. Show user-friendly errors. |
| **Loading states** | Every async operation needs a loading indicator |
| **Empty states** | Every list needs a "nothing here yet" state |

---

## 5. Evaluation Criteria

We evaluate on four axes, weighted equally:

### Frontend Polish — 25%

| Signal | Strong | Weak |
|--------|--------|------|
| Components | Reusable, well-structured, < 100 lines | Monolithic, repeated code |
| Responsive | Works on mobile + desktop | Desktop-only or broken mobile |
| Dark mode | Supported via CSS variables or Tailwind | Hardcoded light colours |
| States | Loading skeleton, empty state, error boundary | Raw `undefined` or blank page |
| Design | Consistent spacing, intentional typography | Random margins, mixed fonts |

### Backend Correctness — 25%

| Signal | Strong | Weak |
|--------|--------|------|
| Schema | Normalised, correct types, constraints | Missing FKs, no constraints |
| RLS | Policies tested and enforced | RLS "enabled" but no policies |
| Atomicity | RPC with proper locking | Separate read + write in API route |
| Immutability | Transactions never modified | `UPDATE checkin_transactions` anywhere |
| Balances | Source of truth, atomic increment | `SUM(transactions)` to compute balance |

### Full-Stack Integration — 25%

| Signal | Strong | Weak |
|--------|--------|------|
| Data fetching | Server component → props → client | Everything in `useEffect` |
| Typeahead | Debounced, cancels stale requests, dropdown UX | Search button, full page reload |
| Check-in flow | RPC → instant UI update → streak/reward feedback | Multiple round trips, laggy |
| Error flow | Server error → toast/message → recovery | `console.log(error)` only |

### Code Quality & Taste — 25%

| Signal | Strong | Weak |
|--------|--------|------|
| Files | <100 lines each, logical grouping | 500-line page.tsx |
| Naming | `checkinBalances`, `performCheckin` | `data`, `handler`, `stuff` |
| Abstraction | Right level — not too much, not too little | Wrapper around wrapper, or copy-paste x5 |
| Types | Real interfaces, discriminated unions | `as any`, `Record<string, unknown>` everywhere |
| Git | 10+ meaningful commits | 1 commit: "done" |
| AI disclosure | Honest, detailed, shows judgment | Missing or "I didn't use AI" (we won't believe it) |

---

## 6. Stretch Goals (Optional)

Only attempt these if core is solid:

- **Streak calendar**: GitHub-style contribution grid of check-in history
- **Rate limiting**: Max 1 check-in per member per hour
- **CSV export**: Gym owner downloads member list with stats
- **Realtime**: Member page auto-updates on new check-in (Supabase Realtime)
- **Reversal flow**: Undo a check-in (new negative transaction row, balance decremented)

A polished core always beats a half-done stretch.

---

## 7. What We're Really Looking For

We don't expect 100% feature completeness in 48 hours. We expect **quality over quantity**.

**If you have to cut scope, cut in this order:**
1. Stretch goals (first to go)
2. Staff check-in page (nice to have)
3. Member public page (important but simpler)
4. **Never cut:** Schema + RPC + Dashboard (this is the core)

We want to see:
- A schema that makes us think "they understood the domain"
- A check-in flow that wouldn't break under concurrent requests
- A member page we'd want to show a user
- Code a teammate would enjoy reviewing
- Honest AI disclosure that shows engineering judgment

---

## 8. Submission Checklist

- [ ] Private GitHub repo with `arnav-bit` invited as collaborator
- [ ] `README.md` with setup instructions + design decisions + what you'd do differently
- [ ] `AI_DISCLOSURE.md` — where and how you used AI (required)
- [ ] `migrations/001_schema.sql` — your schema + RPC function
- [ ] Deployed to Vercel — live URL in your README
- [ ] Multiple meaningful git commits (not one "initial commit")

---

## 9. AI Usage Policy

We use AI daily in our work. We expect you to use it too. **But we're hiring you, not the AI.**

What we want to see in your `AI_DISCLOSURE.md`:

```markdown
## Tools Used
- [List every AI tool: Copilot, ChatGPT, Claude, v0, Cursor, etc.]

## Where I Used AI
- [Be specific per feature/file]

## Where AI Got It Wrong
- [What did you have to fix? This is the most valuable section.]

## What I Wrote Without AI
- [Which parts are purely yours?]
```

**Scoring impact:**
- Honest, detailed disclosure + good judgment on AI output = positive signal
- No disclosure file = automatic red flag
- Claiming zero AI usage = we'll verify via code patterns and won't believe it

---

## Questions?

Email **arnav@loyaltea.in**. We respond fast.

Asking clarifying questions is a **positive signal**. Guessing wrong is not.

Good luck. We're excited to see what you build.
