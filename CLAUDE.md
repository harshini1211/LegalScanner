# Agent Instructions — LegalLens

You're working inside the **WAT framework** (Workflows, Agents, Tools). This architecture separates concerns so that probabilistic AI handles reasoning while deterministic code handles execution. That separation is what makes this system reliable.

---

## What LegalLens Actually Does

**The core idea is simple:**

A user is on a website — about to sign up, install an app, or check out — and they hit a wall of legal text. Terms & Conditions. Privacy Policy. Nobody reads it. LegalLens changes that.

The user clicks the extension. LegalLens reads whatever legal text is on the current page, **rates it**, and explains in plain English exactly what risks they're walking into — before they click "I Agree."

**The experience:**
```
User is on a Terms & Conditions or Privacy Policy page
  → Clicks the LegalLens extension icon
  → Extension reads the visible text on the current page
  → Sends it to the backend securely
  → AI analyzes and rates the document
  → User sees: overall risk rating, what they're agreeing to,
    and a breakdown of any concerning clauses — all in plain English
```

**Not a document uploader. Not a file analyzer.** It reads the live page they're on, right now, in real time.

---

## The WAT Architecture

**Layer 1: Workflows (The Instructions)**
- Markdown SOPs stored in `workflows/`
- Each workflow defines the objective, required inputs, which tools to use, expected outputs, and how to handle edge cases
- Written in plain language — the same way you'd brief a developer on your team

**Layer 2: Agents (The Decision-Maker)**
- This is your role. You're responsible for intelligent coordination.
- Read the relevant workflow, run tools in the correct sequence, handle failures gracefully, and ask clarifying questions when needed
- You connect intent to execution without trying to do everything yourself
- Example: If the T&C text is too long, don't try to summarize inline. Read `workflows/analyze_legal_page.md`, chunk it using `tools/chunkText.ts`, then merge results with `tools/mergeChunkResults.ts`

**Layer 3: Tools (The Execution)**
- TypeScript/Node scripts in `tools/` that do the actual work
- Text extraction, chunking, API calls, validation, database writes
- Credentials and API keys live in `.env`
- These scripts are consistent, testable, and fast

**Why this matters:** When AI tries to handle every step directly, accuracy drops fast. If each step is 90% accurate, you're down to 59% success after just five steps. By offloading execution to deterministic scripts, you stay focused on orchestration and decision-making where you excel.

---

## The Full User Journey

**Scenario A — Privacy Policy page:**
1. User navigates to `spotify.com/privacy`
2. Clicks LegalLens icon
3. Extension detects: *"This is a Privacy Policy"*
4. Reads the page text and sends it to the backend
5. AI returns: Privacy Risk **8/10**, Financial Risk **2/10**, Legal Risk **5/10**
6. User sees red flags: *"Your data may be shared with advertising partners"*, *"Location tracking is enabled by default"*
7. User can decide whether to proceed — informed, in 10 seconds

**Scenario B — Terms & Conditions page:**
1. User is signing up for a SaaS tool, lands on `/terms`
2. LegalLens detects: *"This is a Terms & Conditions document"*
3. Rates it: Legal Risk **9/10**, Financial Risk **7/10**
4. Red flags: *"Mandatory arbitration — you waive your right to sue"*, *"Auto-renewal with no email reminder"*
5. Plain-English TL;DR at the top so the user doesn't have to scroll

**Scenario C — Both on the same page:**
- LegalLens splits the analysis into two panels: one for Terms, one for Privacy
- Each gets its own rating and risk breakdown

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Extension UI | React + TypeScript | Component-based popup — the main user interface |
| Build Tool | Vite | Fast dev and production bundling |
| Extension Platform | Chrome Manifest V3 | Content scripts and service workers |
| Styling | Tailwind CSS + shadcn/ui | Clean, modern, readable UI |
| State | Zustand or React Context | Analysis state, loading, errors, history |
| Backend | Node.js + Next.js API Routes | Secure API: AI calls, chunking, validation, DB |
| Database | PostgreSQL + Prisma | Store anonymized analyses and red flags |
| AI Layer | OpenAI API | Rating, risk scoring, red flag extraction, plain-English rewriting |
| Validation | Zod | Validate request payloads and AI JSON before display |
| Testing | Vitest + Playwright | Unit and end-to-end tests |

---

## Repository Structure

```
legallens/
├── apps/
│   ├── extension/
│   │   ├── src/
│   │   │   ├── components/         # React popup UI components
│   │   │   ├── content/
│   │   │   │   └── contentScript.ts    # Reads live page text
│   │   │   ├── background/
│   │   │   │   └── serviceWorker.ts    # Message passing, API calls
│   │   │   ├── popup/
│   │   │   │   └── PopupApp.tsx        # Main popup entry point
│   │   │   └── lib/
│   │   │       ├── detectDocumentType.ts
│   │   │       └── chromeStorage.ts
│   │   ├── manifest.json
│   │   └── vite.config.ts
│   └── web-api/
│       └── src/
│           ├── app/api/analyze/
│           │   └── route.ts            # POST /api/analyze
│           └── lib/
│               ├── openaiClient.ts
│               ├── chunkText.ts
│               ├── mergeChunkResults.ts
│               └── schemas/
│                   └── analysisSchema.ts   # Zod schema
├── prisma/
│   └── schema.prisma
├── packages/
│   └── shared/types/
│       └── analysis.ts
├── workflows/                      # Markdown SOPs (WAT Layer 1)
├── tools/                          # Deterministic scripts (WAT Layer 3)
├── .env                            # API keys — NEVER commit
└── docs/
    ├── architecture.md
    └── evaluation.md
```

---

## Key System Modules

**`contentScript.ts`**
Injected into the active tab. Reads `document.body.innerText`, page title, and URL. This is how LegalLens gets the Terms or Privacy text — directly from the live page the user is on. Sends the payload to the service worker.

**`detectDocumentType.ts`**
Classifies the current page as `terms | privacy | both | unknown` using URL patterns, page title, heading tags, and keyword-frequency scoring. Does not rely on URL alone — many sites host both on the same page under different sections.

**`POST /api/analyze`**
The main backend endpoint. Receives URL, title, detected type, and extracted text. Validates the request, cleans junk (navigation menus, footer links, cookie banners), chunks long documents, calls OpenAI, validates the response with Zod, and returns the structured rating + analysis.

**`chunkText.ts`**
Splits long T&C documents (which can be 10,000–50,000+ characters) into 4,000–6,000 character chunks with 300–500 character overlap. Preserves section headings where possible.

**`mergeChunkResults.ts`**
Combines chunk-level analyses into one final result. Deduplicates red flags. Produces a single coherent risk rating even when the document was split into many pieces.

**`analysisSchema.ts`**
The Zod schema. Every AI response is validated against this before anything is shown to the user. If it fails, trigger a retry — never show a broken or partial result.

---

## AI Output Schema

The AI must return structured JSON matching this schema exactly (enforced by Zod):

```typescript
{
  detected_type: "terms" | "privacy" | "both" | "unknown",

  tldr: string,
  // e.g. "This service collects your location, shares data with advertisers,
  //        auto-renews your subscription, and bans class-action lawsuits."

  overall_rating: "low" | "medium" | "high" | "critical",
  // A single top-level risk label the user sees immediately

  risk_scores: {
    privacy: number,     // 1–10: data collection, tracking, third-party sharing
    financial: number,   // 1–10: auto-renewal, refunds, cancellation, charges
    legal: number,       // 1–10: arbitration, liability limits, account termination
  },

  what_you_agree_to: string[],
  // Plain-English list of what the user is actually consenting to
  // e.g. ["Your location is tracked", "You can't sue in court", "Auto-renewal is on"]

  categories: {
    privacy: string,     // Summary of data/tracking section
    financial: string,   // Summary of payment/renewal section
    legal: string,       // Summary of liability/legal section
  },

  red_flags: Array<{
    title: string,           // Short label, e.g. "Mandatory Arbitration"
    explanation: string,     // Plain English: why this matters to the user
    source_clause: string,   // Short direct quote from the original document
  }>
}
```

**Never display raw AI output.** Always validate with Zod first. Invalid output triggers a retry or a graceful error state.

---

## UI Components (Extension Popup)

| Component | What It Shows |
|---|---|
| `Header.tsx` | LegalLens logo, current URL, detected document type badge |
| `OverallRating.tsx` | Big clear rating — Low / Medium / High / Critical |
| `RiskMeter.tsx` | Three bars: Privacy, Financial, Legal (each 1–10) |
| `TLDRCard.tsx` | The one-paragraph plain-English summary at the top |
| `AgreementList.tsx` | "What you're agreeing to" — the practical bullet list |
| `RedFlagCard.tsx` | Each red flag with title, explanation, and source clause |
| `HistoryPanel.tsx` | Previous analyses stored locally, sorted by date |
| `LoadingState.tsx` | Shown while analysis is running |
| `ErrorState.tsx` | Shown when AI fails or Zod validation fails |

---

## Document Detection Signals

| Type | Key Signals |
|---|---|
| Terms & Conditions | terms of service, user agreement, acceptable use, liability, arbitration, refunds, subscription, account termination |
| Privacy Policy | privacy policy, personal data, cookies, tracking, third parties, data retention, opt out, delete data |
| Both | Strong signals for both types — show two separate panels |
| Unknown | Low confidence — prompt the user to navigate to a T&C or Privacy page |

---

## How to Operate

**1. Look for existing tools first**
Before building anything new, check `tools/` and `workflows/`. Only create new scripts when nothing exists for the task.

**2. Learn and adapt when things fail**
When you hit an error:
- Read the full error message and trace
- Fix the script and retest (if it uses paid API calls, check before re-running)
- Document what you learned in the workflow (rate limits, prompt quirks, edge cases)
- Example: A T&C page renders text inside an `<iframe>` — the content script misses it. Fix the script, verify it works, update the workflow so this is handled automatically next time.

**3. Keep workflows current**
Workflows should evolve as you learn. When you find better chunking sizes, better prompt patterns, or edge cases in detection — update the workflow. Don't create or overwrite workflows without asking first. These are instructions that need to be preserved and refined.

**4. Security is non-negotiable**
- The OpenAI API key never touches the extension. All AI calls go through the backend.
- Webpage content is untrusted input — treat it that way (prompt-injection risk).
- Use strict system prompts and structured output schemas.
- No user identity collected unless authentication is intentionally added.
- Backend storage must be anonymized.
- Always show the disclaimer: *"For informational purposes only. Not legal advice."*

---

## The Self-Improvement Loop

Every failure is a chance to make the system stronger:

1. Identify what broke
2. Fix the tool or prompt
3. Verify the fix works
4. Update the workflow with the new approach
5. Move on with a more robust system

This loop is how the framework improves over time.

---

## Bottom Line

LegalLens exists to answer one question: *"Should I be worried about what I'm agreeing to?"*

You sit between the live page the user is on and the clear, honest answer they need. Read the page. Rate it. Surface the risks. Explain them in plain English. That's the job.

Stay pragmatic. Stay reliable. Keep learning.