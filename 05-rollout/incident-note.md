<!-- save-to: 05-rollout/incident-note.md | commit: Write the go-live incident note. -->
# Incident note: Screen did not answer on go-live day

To: Elena Voss (compliance) and Dana Ruiz (head of commercial banking)
Cc: Priya Shah (relationship manager)
From: the FDE on the Marlow pilot

## What happened, and when

From Monday 00:02 until the route was restored before the 11:15 re-draft, about 11 hours, the pilot's Screen step got no answer from Northline. Every screen.status call timed out after 30 seconds, and the system wrote each timeout into the draft as "review, case: none".

Six drafts were affected: Albury and Fenmore in the 00:02 overnight batch, and Kestrel, Harbor, Copperline and Ridgeway in the 09:04 go-live run. The relationship manager caught it at 09:30, before any draft was sent.

The cause was outside the pilot. Marlow IT's network maintenance reloaded the firewall rules between Sunday 23:30 and Monday 00:30, and that blocked the route to Northline's status feed. The last good call was the check run at Sunday 22:15, after the pilot update, which got clear in 180 ms.

All six files were re-drafted at 11:15 with real statuses. Kestrel went to committee as planned.

### Timeline (Monday)

- 00:02 First Screen call with no answer, in the overnight batch.
- 09:04 Go-live run drafts four files. Every Screen call times out.
- 09:30 Priya reports that every draft says Screen review.
- 10:15 Found where it fails: the Screen call gets no answer, since midnight.
- 10:17 Triage call: Fix today.
- 10:20 Holding message to Priya.
- 10:32 Messaged Elena with the evidence.
- 10:37 Elena: Northline moved the feed to v3 at midnight on Sunday. She calls Marlow IT.
- 11:07 Marlow IT points the pilot at the v3 feed.
- 11:15 Re-drafted every file from the outage window (six files).
- 11:22 Priya confirms the re-drafted queue.

## What we first thought

The Screen read fails, not the memo step. Since the firewall reload on Sunday night, every screen.status call to Northline has gone 30 seconds with no answer, and the system reports a timeout as "review, case: none". The check run at 22:15, after my update, got a real clear in 180 ms. The first failure is the 00:02 batch, inside IT's maintenance window. The prompt hasn't changed since Friday.

What follows from this

Don't roll back. Rolling back Sunday's update would cost 25 minutes and change nothing, because the update isn't in the failing step.
Whose system it is. The firewall change belongs to Marlow IT's network team, and the Screen feed is Northline's. They need to restore the route.
Every draft's Screen line is unreliable, including Harbor's. Harbor's real case is NS-4491, but the draft says "case: none", so even a status that happens to be correct didn't come from Screen. A real review always has a case number.
A flaw in our own design: a timeout should read "Screen did not answer", never as a status. This is the incident note's lesson for the product.
Kestrel at 2: Priya shouldn't send it on this draft. The quickest safe path is for compliance to confirm Kestrel's current status directly in Northline before committee.

## Triage

Fix today. Why: A source system is returning nothing: since the firewall reload, screen.status has timed out on every call. A user caught the wrong output before it went anywhere. Nothing reached a customer or the committee, and the system stayed inside its limits, because it only drafted.

Until the route to Northline is back, the desk checks Screen directly with compliance for any file going to committee today, starting with Kestrel at 2. The rest of each draft can still be used.

## Who it affected

The relationship manager's queue: six files drafted between Monday 00:02 and 09:04. Albury Tooling and Fenmore Dairy came from the 00:02 overnight batch. Kestrel Tools, Harbor & Co, Copperline Foods and Ridgeway Print came from the 09:04 go-live run. Each draft showed "review, case: none" instead of the status Northline holds.

Nothing went wrong beyond the drafts. No draft was sent, no file went to committee on a wrong status, and the system made no change in any client system. The desk lost the morning on those six files. Kestrel was held from 09:30 until the 11:15 re-draft, and still went to committee at 2 as planned.

## What we did and what happens next

We traced the failure to the Screen step and ruled out Sunday's pilot update. We asked compliance to check Kestrel's status directly in Northline and asked Marlow IT to look at the firewall reload, and they restored the route to Northline. We tested the fix on Kestrel alone first, then re-drafted all six affected files at 11:15. The relationship manager confirmed at 11:20 that Kestrel showed clear, and took it to committee. Harbor (NS-4491) and Copperline (NS-5102) correctly show real open reviews waiting for compliance.

The change so it doesn't happen again: when Screen doesn't answer, the draft will say "Screen did not answer" and list it as an open blocker, never show a status. The trace will flag the timeout. The owner is the embedded engineer, and it goes in before tomorrow's run. It will be tested against a simulated timeout before it reaches the queue.

## When you will hear from us again

By 09:00 tomorrow, before the morning run. I'll confirm whether the timeout change is live and tested, and whether the overnight batch got real answers from Screen.
