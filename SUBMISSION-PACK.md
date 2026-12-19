# Klymb Xpectrum submission pack — Problem 1 Autonomous Support Desk

Deadline Sun 20 Dec 2026 20:00 IST, target submit 18:00 IST. Entry editable until close.
Submit at https://www.klymb.ai/hackathons/xpectrum-workflows (signed in, solo leader).

## Fields (paste-ready)

- **Problem:** Problem 1 — The Autonomous Support Desk
- **Workflow (published, judge-runnable):** https://cloud.xpectrum.dev/import/YU0wDhy24uKFeNZDIFHJPw
  (serves pre-Nebius v1.0 — Xpectrum blocks sharing workflows containing a Bearer
  token; Nebius branch is in the live workspace workflow only, see notes)
- **Build journal (public README):** https://github.com/pintu544/klymb-autonomous-support-desk
- **Walkthrough video (~2 min):** walkthrough.mp4 in this folder (118s, 1920×1080,
  narrated) — upload to YouTube unlisted/public and paste link if the form asks for a URL;
  attach file directly if upload field exists.
- **Notes / description:**
  Deterministic support-ticket triage on Xpectrum: form trigger → classify + embedded
  fictional KB lookup + policy gate in one custom function → structured output
  (category, urgency, confidence, suggestedReply, needsHuman, escalationReason,
  sources, destinationQueue, missingFieldIds, proposedActionStatus). Routine how-to
  answered with citation; billing/account/sensitive/urgent/low-confidence escalated to
  a human queue with pending_review — never promises a refund or claims an action
  succeeded. 5/5 seed cases passed (password reset, duplicate charge + closing
  registration, urgent 502 outage, vague ticket, account deletion). Platform LLM keys
  were invalid during the build, so an LLM branch was added 19 Dec via HTTP node to
  Nebius Token Factory (regional endpoint api.tokenfactory.eu-south1.nebius.com, model
  zai-org/GLM-5.4): Form → Nebius → Parse, in parallel with the deterministic path,
  which remains the final output/fallback. Verified HTTP 200 on the duplicate-charge
  case (urgency high, confidence 0.85, needsHuman=true, sources BILL-01/BILL-02,
  missing transactionReference + registeredEmail, no refund promised). Caveats:
  Xpectrum blocks sharing workflows containing a Bearer token, so the import link
  serves the pre-Nebius v1.0; the Nebius key is plain text in the node header/logs
  (no secret type in Xpectrum Constants) and should be rotated after judging — key
  value is not in the repo. No human-approval node available, so review branch outputs
  queue + pending_review. Concept/spec prep pre-kickoff; workflow built and published
  in-window 19 Dec.

## Pre-submit checklist

- [ ] Open import link logged-out / incognito, confirm workflow imports and runs
- [ ] Upload walkthrough.mp4, test link plays with sound
- [ ] Paste fields above, screenshot confirmation after submit
- [ ] Verify saved entry after reload; editable until 20:00 IST Sun
- [ ] Note walkthrough video shows the deterministic v1.0 flow (pre-Nebius); journal
      README carries the Nebius branch + caveats
- [ ] Rotate the Nebius API key after judging (plain text in Xpectrum header/logs)
