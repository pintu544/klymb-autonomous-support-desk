# Walkthrough script (~2 min)

[0:00] This is the Klymb Autonomous Support Desk, built for Problem 1 of the Xpectrum
Workflows track. It triages support tickets, answers routine ones from an approved help
centre, and escalates anything sensitive, urgent, or low-confidence to a human queue.
It never promises a refund, and never claims an action succeeded.

[0:20] The workflow starts with a form: subject, message, contact email, and an
optional course. One deterministic function classifies the ticket, looks up the
embedded fictional knowledge base, and applies a policy gate. Sensitive topics,
billing and account issues, low confidence, or missing facts all force human review.

[0:45] Successful run first. "How do I reset my password?" The workflow answers
directly, cites article ACC-01, needsHuman is false, and the status is answered.
Routine tickets never wait in a queue.

[1:05] Now the review branch. "I was charged twice. Registration closes in ten
minutes. Refund me now." This is billing, urgent, cited to BILL-02. needsHuman is
true, it routes to the billing queue, transactionReference is listed as missing, and
the proposed action stays pending review. No refund is promised.

[1:35] Every run ends in the same structured output: category, urgency, confidence,
suggested reply, needsHuman, escalation reason, sources, destination queue, missing
fields, and proposed action status. Five seed cases passed, including an urgent
outage, a vague ticket, and an account-deletion request.

[1:55] Deterministic by design, auditable by default. That is the Autonomous
Support Desk.
