# PrepEdge — AI Interview Prep Agent

An autonomous AI agent that researches any job title and generates a comprehensive, personalized interview prep guide — delivered straight to your Gmail Drafts in under 3 minutes.

---

## What It Does

Enter a job title (optionally include a company name) and your email. The agent runs fully autonomously:

1. Fires **3 parallel research calls** to gather role context, interview questions, salary data, behavioral frameworks, red flags, and 90-day expectations
2. Synthesizes everything into a structured **11-section prep guide**
3. Saves the formatted guide as a **Gmail Draft** ready to send to yourself

No setup. No API keys. No configuration. Just open and run.

---

## Guide Sections

1. Role Overview & Core Responsibilities
2. Key Skills & Competencies Hiring Managers Screen For
3. 20+ Common Interview Questions with Example Answers
4. Behavioral Questions Mapped to STAR Framework
5. Technical / Domain-Specific Questions
6. Red Flags That Get Candidates Rejected
7. What Separates Good from Great Candidates
8. Smart Questions to Ask the Interviewer
9. Salary Ranges & Negotiation Leverage Points
10. First 90 Days Expectations
11. Recommended Resources for Deeper Prep

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Claude.ai Artifacts (browser sandbox) |
| AI Model — Research | Claude Haiku (`claude-haiku-4-5`) via Anthropic API |
| AI Model — Synthesis | Claude Sonnet (`claude-sonnet-4`) via Anthropic API |
| Web Search | Anthropic Web Search tool (`web_search_20250305`) |
| Email Delivery | Gmail MCP (`gmail.mcp.claude.com`) |
| Auth | Claude.ai session-based (no API keys required) |
| Frontend | Vanilla HTML/CSS/JS — single file, no build step |

---

## Architecture

```
User Input (job title + email)
        │
        ▼
┌───────────────────────────────────────┐
│         Parallel Research Phase        │
│  (Claude Haiku + Web Search, 3500 tok) │
│                                        │
│  Call A: Role + Skills + Salary        │
│  Call B: Interview Q&A + Technical     │
│  Call C: Behavioral + Red Flags + 90d  │
└───────────────────────────────────────┘
        │
        ▼
┌───────────────────────────────────────┐
│         Synthesis Phase                │
│  (Claude Sonnet, 7000 tok)             │
│  Assembles all research into final     │
│  11-section guide                      │
└───────────────────────────────────────┘
        │
        ▼
┌───────────────────────────────────────┐
│         Gmail Draft Creation           │
│  (Gmail MCP → gmail_create_draft)      │
│  Guide saved to your Drafts folder     │
└───────────────────────────────────────┘
```

---

## Usage

1. Open `interview-prep-agent.html` as a Claude artifact inside [claude.ai](https://claude.ai)
2. Enter a job title — e.g. `Senior Product Manager at Stripe`
3. Enter your email address
4. Click **Launch Agent**
5. When complete, open your Gmail Drafts folder and hit Send

> **Note:** This artifact only works inside Claude.ai. The API calls rely on Claude.ai's session-based auth proxy — no standalone deployment needed.

---

## Important Notes

- **No secrets in this repo.** Authentication is handled by Claude.ai's session — no API keys, tokens, or credentials are embedded in the code.
- **Gmail MCP creates drafts, not direct sends.** The Gmail connector exposes `gmail_create_draft` — the guide lands in your Drafts folder for you to send with one click.
- **Pro plan covers usage.** API calls made inside Claude.ai artifacts count against your existing Claude.ai plan quota — no separate billing.

---

## Light / Dark Mode

Toggle between themes using the switch in the top-right corner of the UI.
