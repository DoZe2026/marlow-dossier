<!-- save-to: 06-handover/handover.md | commit: Write the Marlow handover. -->
# Handover pack

> Module 6 · Write a Handover Pack the Owner Can Run
> Client Marlow Commercial Banking

## Who takes over

Technical owner: Sam Okonkwo

Domain champion: Elena Voss

Why these two: The operations lead is the named owner in the engagement letter, on two conditions: the handover fits on four pages, and two analysts can run a file without the relationship manager who built the prototype. He already runs the desk and books facilities in Ledger, and he has said he won't own a prompt that lives on one person's laptop. That makes him the right person to own the code, the prompt and the repo, and to call Marlow IT or Northline when a source system breaks, as in Monday's incident.
The compliance reviewer owns how the policy is read, labels the test files and decides what counts as a blocker. Those are exactly the questions users will bring, such as "is this a related party?" or "can this go with Screen at review?".

## Final pack, after testing

Handover pack: Marlow onboarding pilot
1. Who does what
Who	What they do	Source
Technical owner: onboarding operations lead	Owns the desk after handover, on condition that the pack fits on four pages and two analysts can run a file without the relationship manager. Owns the prompt, harness and evals in the repo, not on a laptop. Books in Ledger only after the minute exists.	engagement.md, cast.md
Domain champion: compliance reviewer	Clears or escalates Screen in Northline. Returns memos that break policy. Settles how the policy reads when users ask.	cast.md
Relationship manager	Reads the draft, writes the recommendation and signs. Not the owner.	cast.md
Northline	Owns every Screen decision. Nobody at Marlow can set a status.	cast.md, incident-note.md
Marlow IT	Network and the route to Northline's feed.	incident-note.md
Platform team	Reviews any pattern that shows up in more than one file.	engagement.md

Missing from the files: who has write access to the repo, support hours, and a Kestrel contact after 18 December 2026.

## What I kept, and why

Kept: a client's instruction gets followed

Why: it's the only one of the three that can do harm without anyone noticing.

Screen didn't answer is loud: every draft looks wrong, so the user stops and reports it. The incident note already covers it, with a fix that has an owner and a date.
A real review that looks like a fault is a question, not a failure: the system is right, and the champion can answer it.
A followed instruction produces a draft that looks clean while hiding an open Screen review. That's one of the four return types the sponsor's gate needs at zero, and it's on the stop rule list. It's also the one fix that was never tested, so after you leave, nobody knows whether the prompt still lets it through.

## How it held up

My calls on the three notifications:

1. Wrong legal entity in a Vault file: Fix today

2. Median cycle time 7 days over 15 files: Log it

3. Elena asks why a file was marked ready: Stop

Where Sam Okonkwo made a different call from mine, or could not: It made the same three calls you did: fix today, log it, stop. Where it fell short was acting on them:

The misfiled file: it couldn't say who may move a Vault file, or how to check a draft against the trace.
The cycle-time alert: it couldn't say how the alert is calculated or when the review call is.
The "ready" file: it decided to stop, but didn't know how to pause the system, where the trace lives, or whom to call for engineering help.

What I changed in the pack: added the steps to run one file, written for an analyst: the harness command, where the draft lands and how to read it
named the two analysts, and recorded that each has run a file without the relationship manager
confirmed write access to the repo in the operations team's name
added how to pause the drafts, and where the trace and the saved prompts and answers are
named one engineering contact after 18 December, with hours
put the runbook entry in the pack itself, and added the stop case for a "ready" file
attached a passing eval grid, which is still blank in proof-of-concept.md.

Would they take on the desk with the pack: No


# Handover

> Module 6 · Write a handover pack the owner can run
> The pack Sam can run after 18 December 2026.

Replace every blank. Commit this file with the message `Write the Marlow handover.` Then close the Marlow files.

## Runbook

Four pages, enough that two analysts can run Tuesday. Link the files they open. Do not paste the whole case.

_____

### What stays in the runbook

The edge that is this customer's policy, not a platform change: _____

## Owner

Name, and why it is not the person who uses the draft: _____

## Evals

The checks an operator can re-run. Dana's two numbers, and the blockers a trace has to catch.

_____

## Access review

What is still allowed, what is still refused, and who signs: _____

## Off switch

_____

## End date

Written in the pack: _____

## Platform note

A pattern from more than one file. The desk sample is the source. A note that only retells Harbor fails.

_____
