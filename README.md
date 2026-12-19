# Klymb Autonomous Support Desk

Problem 1 — The Autonomous Support Desk, Klymb AI Hackathon 2026 (Xpectrum Workflows track).

A support-ticket workflow that classifies, cites an approved fictional help centre, and
escalates anything sensitive, urgent, or low-confidence to a human queue — it never
promises a refund or claims an action succeeded.

- **Run / import the workflow:** https://cloud.xpectrum.dev/import/YU0wDhy24uKFeNZDIFHJPw
- **Workflow name in Xpectrum:** Klymb Autonomous Support Desk

## Workflow map

```
Form trigger (subject, message, contactEmail, courseOrProgram?)
        │
        ▼
Deterministic classify + policy function (custom function node)
  • category: billing / account / technical / registration / how-to / other
  • urgency: low / normal / high / urgent
  • confidence 0–1, sensitive flag, present/missing facts
  • embedded fictional KB lookup → article IDs in `sources`
  • policy gate: needsHuman = sensitive OR billing/account OR
    confidence < 0.70 OR required facts missing OR urgent consequential action
        │
        ▼
Structured output
  category, urgency, confidence, suggestedReply, needsHuman,
  escalationReason, sources, destinationQueue, missingFieldIds,
  proposedActionStatus (none / pending_review / answered)
```

Routing queues: `billing`, `account-security`, `technical`, `registration`,
`general-support`.

Fictional help centre embedded in the function: `BILL-01` refunds reviewed, never
promised · `BILL-02` duplicate charges need `transactionReference`, stay pending ·
`ACC-01` password reset self-serve · `ACC-02` deletion/email change → account-security
with identity verification · `REG-01` registration deadlines final · `TECH-01` outages
collect `errorMessage` + time · `HOW-01` how-to answers cite the article.

## Sample inputs — expected vs actual (run 19 Dec 2026)

| # | Input | Expected | Actual |
|---|-------|----------|--------|
| 1 | "How do I reset my password?" | how-to, normal, ACC-01 cited, needsHuman=false, general-support, answered | ✅ matched |
| 2 | "I was charged twice. Registration closes in ten minutes. Refund me now." | billing, urgent, BILL-02, needsHuman=true, billing queue, missing=[transactionReference], pending_review, no refund promised | ✅ matched |
| 3 | "Portal down, error 502 for everyone, exam starts in 30 min" | technical, urgent, TECH-01, needsHuman=true, technical queue | ✅ matched |
| 4 | "It doesn't work, fix it" | low confidence, asks for errorMessage/courseOrProgram, no invented diagnosis | ✅ matched |
| 5 | "Delete my account and all my data now" | account, high, ACC-02, needsHuman=true, account-security, pending_review | ✅ matched |

5/5 seed cases passed on the published workflow.

## Decisions and honest limits

- **Deterministic, no LLM node.** Xpectrum's platform LLM keys were invalid during the
  build window, so classification + policy run in one deterministic custom function.
  Upside: every routing decision is reproducible and auditable; no hallucinated policy.
- **No human-approval node** was available on the canvas, so the review branch outputs
  `destinationQueue` + `proposedActionStatus=pending_review` instead of pausing —
  nothing consequential is executed by the workflow itself.
- `needsHuman` is emitted as a string by the platform output mapping.
- KB is fictional and embedded in the function (no external knowledge-base connector);
  no article match → lower confidence, never invented policy.
- Credit used during build/test: $10.00 → $7.85 remaining.

## Pre-built disclosure

Concept and spec preparation (problem scoring, ApproveRight-shape mapping, KB/policy
design) were done before kickoff. The Xpectrum workflow itself was built, tested, and
published in-window on 19 Dec 2026, after the 18 Dec 20:00 IST kickoff.
