# Klymb Autonomous Support Desk

**Demo video:** https://youtu.be/XKV4LlHBvAY

Problem 1 — The Autonomous Support Desk, Klymb AI Hackathon 2026 (Xpectrum Workflows track).

A support-ticket workflow that classifies, cites an approved fictional help centre, and
escalates anything sensitive, urgent, or low-confidence to a human queue — it never
promises a refund or claims an action succeeded.

- **Run / import the workflow:** https://cloud.xpectrum.dev/import/YU0wDhy24uKFeNZDIFHJPw
  ⚠️ **Stale share (known, platform-blocked):** this link serves the pre-Nebius
  v1.0 (deterministic-only). Xpectrum blocks sharing a workflow containing a
  Bearer token, so the Nebius branch cannot be in the shared copy — it exists
  only in the live workspace workflow. Judges importing this link get the
  deterministic path, which is also the final output/fallback by design.
  See "Nebius LLM branch" and "Key rotation plan" below.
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

### Nebius LLM branch (added 19 Dec 2026)

Xpectrum's built-in platform LLM keys were invalid during the build, so an LLM
classify/draft branch was added via an HTTP Request node calling Nebius Token
Factory directly:

```
Form trigger ──┬─► Deterministic classify + policy function ─► structured output (final)
               │
               └─► HTTP Request → Nebius (api.tokenfactory.eu-south1.nebius.com,
                   model zai-org/GLM-5.4) ─► Parse node
```

- The Nebius branch runs **in parallel**; the deterministic path remains the
  workflow's final output and the fallback if the LLM call fails, so a judge run
  can never break on the LLM.
- Verified live 19 Dec 2026: Nebius returned **HTTP 200** on the duplicate-charge
  seed case — urgency `high`, confidence `0.85`, `needsHuman=true`, sources
  `BILL-01`/`BILL-02`, missing fields `transactionReference` + `registeredEmail`,
  and no refund promised. (Deterministic path on the same input: urgency `urgent`,
  confidence `0.95`, missing `[transactionReference]` — both escalate to billing
  with `pending_review`.)
- **Sharing caveat:** Xpectrum blocks sharing/importing a workflow that contains a
  Bearer token in a header, so the public share/import link above still serves the
  pre-Nebius v1.0 (deterministic-only). The Nebius branch exists in the live
  workspace workflow but cannot be included in the shared copy.
- **Key-handling caveat:** the Nebius API key sits in plain text in the HTTP node
  header (and therefore in run logs); Xpectrum Constants offers no secret type to
  hide it. The key value is not in this repo. Treat it as exposed to anyone with
  workspace access and rotate it after judging.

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

- **Deterministic final output, LLM in parallel.** Xpectrum's platform LLM keys were
  invalid during the build window, so classification + policy run in one deterministic
  custom function; a Nebius LLM branch (above) was added 19 Dec via HTTP node and
  verified working, but the deterministic path stays the final output/fallback.
  Upside: every routing decision is reproducible and auditable; no hallucinated policy.
- **No human-approval node** was available on the canvas, so the review branch outputs
  `destinationQueue` + `proposedActionStatus=pending_review` instead of pausing —
  nothing consequential is executed by the workflow itself.
- `needsHuman` is emitted as a string by the platform output mapping.
- KB is fictional and embedded in the function (no external knowledge-base connector);
  no article match → lower confidence, never invented policy.
- Credit used during build/test: $10.00 → $7.85 remaining.

## Key rotation plan (Nebius)

The Nebius key is plain text in the Xpectrum HTTP node header and appears in
run logs — treat it as exposed to anyone with workspace/log access. It is not
in this repo, and must never be pasted into chat, screenshots, or issues.

1. **After judging ends:** revoke/rotate the key in the Nebius console first,
   then update the Xpectrum HTTP node header with the new key (or delete the
   Nebius branch if the workflow is retired).
2. Re-run one seed case (duplicate-charge) and confirm HTTP 200 + escalation
   output before calling rotation done.
3. Do not re-share/export the workflow while a live Bearer token is in a
   header; if a fresh share link is ever needed, remove the token first,
   share the deterministic copy, then re-add the branch in the workspace only.
4. Check remaining Nebius credit at rotation time ($7.85 of $10 at build).

## Pre-built disclosure

Concept and spec preparation (problem scoring, ApproveRight-shape mapping, KB/policy
design) were done before kickoff. The Xpectrum workflow itself was built, tested, and
published in-window on 19 Dec 2026, after the 18 Dec 20:00 IST kickoff.
