# FitPass — Full Case Study

**Full-Stack Engineering Take-Home Assignment**
Deadline: **48 hours** from reception | Stack: Next.js App Router + Supabase + Tailwind CSS + TypeScript

---

## 1. The Brief

FitPass is a digital gym membership and rewards platform. Gym owners create reward programs. Members check in at the gym, earn streak bonuses, and redeem perks — all tracked through a dashboard and a simple check-in interface.

You are building the **MVP** of FitPass.

> **Important:** After submission, there will be a **30-minute live follow-up call** where you walk through your code, explain your decisions, and implement a small modification live. You may use AI during the call — we're watching how you use it, not whether you use it.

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
- **Streak bonus**: consecutive-day check-ins earn bonus progress — **and the bonus compounds**:
  - Day 7 of a streak → 2x credit (check-in counts as 2)
  - Day 14 → 3x credit
  - Day 21 → 4x credit
  - Pattern: every 7th consecutive day, the multiplier increases by 1
  - **If the member misses a day, both the streak AND the multiplier reset** — they start fresh from 1x on day 1
  - The gym owner configures the `streak_milestone` (default: 7) and can disable streak bonuses entirely
- **Expiry**: if a member doesn't check in for N days, their progress resets to zero

### Identity model

- Members are identified by **phone number** (globally unique across the platform)
- A member can be enrolled at multiple gyms
- A gym owner can **only** see their own members — never another gym's data
- When a member enrolls, collect: phone (required), name (required), email (optional)

### Transaction model

- Every check-in creates an **immutable transaction row** — never updated, never deleted
- Each transaction records: the credit awarded (1, 2, 3, or 4 depending on multiplier), the streak at time of check-in, and the multiplier applied
- Corrections (e.g., accidental check-in) are recorded as a **new row with negative value** and a `reversal_of` pointer
- The **balance table** is the source of truth for current progress — never computed by summing transactions
- Balance updates must be **atomic** (`current_count = current_count + credit`, not read-then-write)

### Streak & multiplier logic (detailed)

A streak is the count of **consecutive calendar days** with at least one check-in.

- If a member checks in Monday, Tuesday, Wednesday → streak = 3
- If they skip Thursday and check in Friday → streak resets to 1, multiplier resets to 1x
- Multiple check-ins on the same day count as one streak day (no double-counting)
- The multiplier is calculated as: `floor(streak / streak_milestone) + 1`, capped at a maximum of 4x
- Example with `streak_milestone = 7`:
  - Days 1-6: multiplier = 1x (credit = 1 per check-in)
  - Days 7-13: multiplier = 2x (credit = 2)
  - Days 14-20: multiplier = 3x (credit = 3)
  - Days 21+: multiplier = 4x (credit = 4, capped)
- The current multiplier is stored on the balance row alongside the streak count
- Your RPC function must handle all of this atomically

**Design challenge:** Think carefully about how you store streak and multiplier state. The RPC needs to:
1. Determine if this check-in continues a streak (is it the next calendar day?)
2. If yes: increment streak, recalculate multiplier
3. If no: reset both to 1
4. Apply the correct credit amount
5. Store the multiplier on both the balance and the transaction row (audit trail)

### Reward redemption

- When `current_count >= check_in_goal`, the member is reward-ready
- Staff or gym owner clicks "Redeem Reward"
- This resets `current_count` to zero (carry-over excess if you choose — explain your decision)
- Streak and multiplier are **not** affected by redemption — they persist
- Creates a redemption record
- The member starts a fresh reward cycle

---

## 3. What to Build

### 3A. Database Schema

Design and implement a Supabase Postgres schema. Write it as `migrations/001_schema.sql`.

**Required tables (minimum):**

| Table | Purpose |
|-------|---------|
| `gyms` | Tenant — gym owner profile |
| `reward_programs` | Program config (goal, streak milestone, expiry) |
| `members` | Global member identity (phone unique) |
| `enrollments` | Member ↔ Program join (scoped to gym) |
| `checkin_balances` | Source of truth: current_count, streak, multiplier, last_checkin_at |
| `checkin_transactions` | Immutable log: credit, streak_at, multiplier_at |
| `redemptions` | Reward redemption records |

**Schema requirements:**
- Every tenant-scoped table has `gym_id` column
- All tables have `id UUID PRIMARY KEY DEFAULT gen_random_uuid()`
- Enable RLS on every table
- Add appropriate foreign keys with CASCADE rules
- Add indexes on frequently queried columns
- Use `TIMESTAMPTZ` for all timestamps
- Include `created_at TIMESTAMPTZ DEFAULT now()` on every table

**You must also write a Supabase RPC function** for the check-in operation:

```sql
-- Function signature (you implement the body):
CREATE OR REPLACE FUNCTION perform_checkin(
  p_enrollment_id UUID,
  p_gym_id UUID,
  p_staff_id UUID DEFAULT NULL
) RETURNS JSON AS $$
  -- 1. Insert checkin_transaction (immutable) with credit, streak_at, multiplier_at
  -- 2. Update checkin_balances atomically:
  --    a. Determine if streak continues (next calendar day?)
  --    b. Update streak + recalculate multiplier (or reset both)
  --    c. Apply credit: current_count = current_count + multiplier
  -- 3. Return { newCount, streak, multiplier, creditAwarded, rewardReady }
  -- Must be atomic — if any step fails, everything rolls back
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

### 3B. Gym Owner Dashboard

**Auth:** Supabase Auth (email/password). Gym owner signs up → row created in `gyms` table.

**Route: `/dashboard/programs`**

- List all reward programs for this gym
- Each card/row shows: program name, check-in goal, streak milestone, active member count, members close to reward (within 80% of goal)
- "Create Program" button → form with: name, check-in goal, streak milestone (default 7), enable/disable streak bonus, expiry days, reward description
- Programs can be edited inline or via a detail page

**Route: `/dashboard/members`**

- Paginated table of members enrolled in this gym's programs
- Columns: Name, Phone (masked: ••••1234), Program, Progress (visual bar), Last Check-in (relative), Streak, Multiplier
- Sortable by last check-in date
- Search/filter by name or phone
- Click a row → **member drawer or modal** with:
  - Member name, phone, email, enrollment date
  - Progress bar toward reward (e.g., "14 / 20 check-ins")
  - Current streak count + current multiplier badge (e.g., "🔥 12-day streak · 2x bonus")
  - Check-in history (last 20, most recent first): date, credit amount, streak at time, multiplier at time
  - **"Award Check-in" button** — for manual check-ins. Calls the same RPC.
  - **"Redeem Reward" button** — only visible when `current_count >= goal`. Resets progress.

### 3C. Staff Check-in Interface

**Route: `/staff`** (auth required — staff role)

- Phone number input with **live typeahead search**:
  - Debounce: 300ms
  - Minimum 2 characters to trigger search
  - Dropdown shows: member name, masked phone, program name, current progress
  - Selecting a result loads the member's check-in card
- Member card shows:
  - Name, program, progress bar, current streak, **current multiplier**
  - **"Check In" button** that calls the `perform_checkin` RPC
  - After check-in: show updated progress, new streak count, multiplier, credit awarded
  - If multiplier increased: show prominent "Streak Bonus! Now at Nx" celebration
  - If reward is now ready: show prominent "Reward Ready!" indicator
- Mobile-optimised (staff use their phones at the front desk)

### 3D. Member Public Page

**Route: `/member/[enrollmentId]`** (no auth — public page)

- Member name and gym name
- Visual progress: progress bar **or** stamp/dot grid (your design choice)
- Current streak with multiplier indicator (e.g., "🔥 14-day streak · 3x bonus active")
- Reward status: "6 more check-ins!" or "Reward ready! Show this to staff"
- Last 5 check-in dates with credit earned per visit
- Mobile-first, dark mode support, polished design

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

## 5. Required Deliverables

### 5A. Code

Your GitHub repo with all source code, migrations, and deployment.

### 5B. `DECISIONS.md`

**Required.** A markdown file in your repo root explaining **5 non-obvious design decisions** you made. For each decision:

1. **What** you decided
2. **What alternatives** you considered
3. **Why** you chose this approach
4. **What would break** if you'd chosen differently

Examples of decisions worth documenting:
- How you modeled the streak + multiplier state
- Whether redemptions carry over excess progress or reset to zero
- How you handle concurrent check-ins for the same member
- Your RLS policy strategy
- How you structured the RPC function (single function vs. multiple)
- Your approach to the typeahead search (API design, debounce, caching)

This file tells us more about your engineering judgment than the code itself.

### 5C. `AI_DISCLOSURE.md`

**Required.** See Section 8 for details.

---

## 6. Evaluation Criteria

We evaluate on four axes, weighted equally:

### Frontend Polish — 25%

| Signal | Strong | Weak |
|--------|--------|------|
| Components | Reusable, well-structured, < 100 lines | Monolithic, repeated code |
| Responsive | Works on mobile + desktop | Desktop-only or broken mobile |
| Dark mode | Supported via CSS variables or Tailwind | Hardcoded light colours |
| States | Loading skeleton, empty state, error boundary | Raw `undefined` or blank page |
| Multiplier UI | Clear visual when bonus is active | Multiplier not shown anywhere |

### Backend Correctness — 25%

| Signal | Strong | Weak |
|--------|--------|------|
| Schema | Normalised, multiplier stored on balance + transaction | Missing multiplier tracking |
| RLS | Policies tested and enforced | RLS "enabled" but no policies |
| Atomicity | RPC with proper locking, streak + multiplier in one transaction | Separate read + write |
| Immutability | Transactions include credit + multiplier_at | Transactions missing audit fields |
| Streak logic | Correct calendar-day detection, multiplier formula, reset on gap | Broken edge cases |

### Full-Stack Integration — 25%

| Signal | Strong | Weak |
|--------|--------|------|
| Data fetching | Server component → props → client | Everything in `useEffect` |
| Typeahead | Debounced, cancels stale requests, dropdown UX | Search button, full page reload |
| Check-in flow | RPC → instant UI update with multiplier feedback | Multiple round trips, laggy |
| Error flow | Server error → toast/message → recovery | `console.log(error)` only |

### Code Quality & Taste — 25%

| Signal | Strong | Weak |
|--------|--------|------|
| DECISIONS.md | Thoughtful, shows tradeoff awareness | Missing or generic |
| Files | <100 lines each, logical grouping | 500-line page.tsx |
| Naming | `checkinBalances`, `performCheckin` | `data`, `handler`, `stuff` |
| Git | 10+ meaningful commits | 1 commit: "done" |
| AI disclosure | Honest, detailed, shows judgment | Missing or dishonest |

---

## 7. Stretch Goals (Optional)

Only attempt these if core is solid:

- **Streak calendar**: GitHub-style contribution grid showing check-in history + multiplier levels
- **Rate limiting**: Max 1 check-in per member per hour
- **CSV export**: Gym owner downloads member list with stats
- **Realtime**: Member page auto-updates on new check-in (Supabase Realtime)
- **Reversal flow**: Undo a check-in (new negative transaction row, balance decremented, streak recalculated)

A polished core always beats a half-done stretch.

---

## 8. AI Usage Policy

We use AI daily in our work. We expect you to use it too. **But we're hiring you, not the AI.**

Create an `AI_DISCLOSURE.md` in your repo root:

```markdown
## Tools Used
- [List every AI tool: Copilot, ChatGPT, Claude, Cursor, v0, etc.]

## Where I Used AI
- [Be specific per feature/file — not vague]

## Where AI Got It Wrong
- [What did you have to fix? This is the most valuable section.]

## What I Wrote Without AI
- [Which parts are purely yours?]
```

**Scoring:**
- Honest, detailed disclosure + good judgment on AI output = **positive signal**
- No AI_DISCLOSURE.md = **automatic red flag**
- Claiming zero AI usage = **we will verify and won't believe it**
- Used AI but can't explain the code in the live follow-up = **disqualifying**

---

## 9. Live Follow-Up (30 minutes)

After you submit, we'll schedule a **30-minute video call**. During this call:

1. **Code walkthrough (10 min)** — We pick 2-3 files. You explain what they do and why you built them that way.
2. **Decision deep-dive (10 min)** — We discuss your DECISIONS.md. "What would happen if two staff members check in the same member at the exact same time?"
3. **Live modification (10 min)** — We give you a small task to implement on your own codebase, live. Example: "Add a max multiplier cap that's configurable per program instead of hardcoded at 4x." You share your screen and think out loud. AI tools are allowed.

**What we're watching for:**
- Can you navigate your own codebase confidently?
- Can you explain the streak/multiplier logic without reading the code?
- When given a live change, do you know where to start? Can you direct AI effectively?
- Do you understand the tradeoffs, or did you just accept whatever AI generated?

---

## 10. Scope Priority

**Quality over quantity.** A well-built subset beats a sloppy everything.

If you must cut scope:
1. Stretch goals (first to go)
2. Staff check-in page
3. Member public page
4. **Never cut:** Schema + RPC + Dashboard + DECISIONS.md

---

## 11. Submission Checklist

- [ ] Private GitHub repo with `arnav-bit` invited as collaborator
- [ ] `README.md` with setup instructions + design decisions + what you'd do differently
- [ ] `DECISIONS.md` — 5 non-obvious design decisions with tradeoffs (required)
- [ ] `AI_DISCLOSURE.md` — where and how you used AI (required)
- [ ] `migrations/001_schema.sql` — schema + RPC function
- [ ] Deployed to Vercel — live URL in your README
- [ ] Multiple meaningful git commits (not one giant commit)
- [ ] Submitted within 48 hours

---

## Questions?

Email **arnav@loyaltea.in**. We respond fast. Asking clarifying questions is a **positive signal**.

Good luck. We're excited to see what you build.
