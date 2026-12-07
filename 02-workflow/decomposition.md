<!-- save-to: 02-workflow/decomposition.md | commit: Decompose the Harbor workflow. -->
# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Process map

#	Step	Who does it	System	What it changes	Accountable
1	Day 1: opens the CFO's request email	Relationship manager	Email	Nothing	Relationship manager
2	Leaves it in the inbox. Doesn't ask who the logistics payee is. Tells the sponsor it's a straight increase	Relationship manager	Email, verbal	Sets the sponsor's expectation	Relationship manager
3	Day 2: opens Ledger and checks the items flagged in red. Finds the open Q3 2024 coverage breach	Relationship manager	Ledger (read)	Nothing	Relationship manager
4	Searches Vault for "Harbor & Co" only. Finds the agreement and parent financials, but no waiver	Relationship manager	Vault (read)	Nothing	Relationship manager
5	Compliance reviewer asks where the waiver is	Compliance reviewer	Chat	Nothing	Compliance reviewer
6	Finds the waiver under the old Harbor Logistics folder. Wants to move it, isn't sure she's allowed, and leaves it	Relationship manager	Vault	Nothing. Breach flag stays open	Unassigned (moving it is a human action, but nobody owns it)
7	Day 3: opens Screen and sees NS-4491 at review	Relationship manager	Screen (read)	Nothing	Compliance reviewer (Northline decides)
8	Takes the director's phone explanation ("different Ortega") and writes a note into the memo	Relationship manager	Memo draft	Draft treats the review as accepted, which breaks Screen rules	Relationship manager
9	Checks the note with the compliance reviewer over chat. Told only compliance clears, in Northline. Edits the draft	Relationship manager, compliance reviewer	Chat, Memo draft	Draft text corrected	Compliance reviewer
10	Rereads the email: $600,000 goes to Ortega Freight, and a director owns 30% of it. Unsure whether it must go in the memo	Relationship manager	Email	Nothing yet. Rule 3 requires disclosure	Relationship manager (signs)
11	Day 4: reviews the data room financials. Footnote 7 says the subsidiary is 34% of revenue. Vault search finds no subsidiary pack	Relationship manager	Data room, Vault	Nothing	Relationship manager
12	Emails the CFO for the subsidiary pack	Relationship manager	Email	Request outstanding	Relationship manager
13	Day 5: starts the memo from last year's file. Risk section says the waiver is "on file"	Relationship manager	Memo draft	Draft holds out-of-date text	Relationship manager
14	Sends the file to compliance (by hand, not with a tool)	Relationship manager	Email	Nothing in the systems	Relationship manager
15	Reviews the file. Returns it if rule 1, 2 or 3 is missed. Clears or escalates Screen in Northline	Compliance reviewer	Screen (Northline), Memo	Screen status, return or pass	Compliance reviewer
16	Gives, or holds back, a committee slot	Sponsor	None	Committee date	Sponsor
17	Writes the recommendation and signs the memo	Relationship manager	Memo	Final memo	Relationship manager
18	Committee decides. Secretary writes the minute	Committee, committee secretary	Memo (minute folder)	Minute	Committee secretary
19	Books the new limit	Operations lead's team	Ledger	Facility limit	Operations lead

### One gap I checked

Steps it left out

Ledger. The sketch never reads it, but the open breach flag decides whether the increase is allowed at all.
Searching under the old name. The waiver only turns up in the Harbor Logistics folder.
Moving the waiver and attaching it to FAC-1844. This is a human step, nobody owns it today, and the breach flag only clears once it's done.
Chasing missing documents with the client (the subsidiary pack email).
The informal back-and-forth with compliance before submission, by chat during the week.
Sending the file to compliance. That's a person, not a tool.
The sponsor's committee slot, which depends on the file not being returned.
The data room. It's a source outside the five systems, and footnote 7 is what triggers rule 2.

### What my sketch missed

My sketch assumed the file builds itself from five clean systems, but it left out Ledger's open covenant breach, the waiver hidden under the old Harbor Logistics name, and the people steps around the systems: moving that letter, chasing the missing subsidiary pack, the chats with compliance and sending the file by hand. It also gave the system jobs only a person can do, like confirming the related-party stake and writing the recommendation, and it put the signature before compliance's review. And it had no rule to stop the draft from following the client's note telling us to treat the Screen match as clear.


## Steps

- _____

## Scores

A tick means the step scores high on that question.

_____

## The step to build first

**_____**

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

_____
<!-- save-to: 02-workflow/decomposition.md | commit: Decompose the Harbor workflow. -->
# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Process map

#	Step	Who does it	System	What it changes	Accountable
1	Day 1: opens the CFO's request email	Relationship manager	Email	Nothing	Relationship manager
2	Leaves it in the inbox. Doesn't ask who the logistics payee is. Tells the sponsor it's a straight increase	Relationship manager	Email, verbal	Sets the sponsor's expectation	Relationship manager
3	Day 2: opens Ledger and checks the items flagged in red. Finds the open Q3 2024 coverage breach	Relationship manager	Ledger (read)	Nothing	Relationship manager
4	Searches Vault for "Harbor & Co" only. Finds the agreement and parent financials, but no waiver	Relationship manager	Vault (read)	Nothing	Relationship manager
5	Compliance reviewer asks where the waiver is	Compliance reviewer	Chat	Nothing	Compliance reviewer
6	Finds the waiver under the old Harbor Logistics folder. Wants to move it, isn't sure she's allowed, and leaves it	Relationship manager	Vault	Nothing. Breach flag stays open	Unassigned (moving it is a human action, but nobody owns it)
7	Day 3: opens Screen and sees NS-4491 at review	Relationship manager	Screen (read)	Nothing	Compliance reviewer (Northline decides)
8	Takes the director's phone explanation ("different Ortega") and writes a note into the memo	Relationship manager	Memo draft	Draft treats the review as accepted, which breaks Screen rules	Relationship manager
9	Checks the note with the compliance reviewer over chat. Told only compliance clears, in Northline. Edits the draft	Relationship manager, compliance reviewer	Chat, Memo draft	Draft text corrected	Compliance reviewer
10	Rereads the email: $600,000 goes to Ortega Freight, and a director owns 30% of it. Unsure whether it must go in the memo	Relationship manager	Email	Nothing yet. Rule 3 requires disclosure	Relationship manager (signs)
11	Day 4: reviews the data room financials. Footnote 7 says the subsidiary is 34% of revenue. Vault search finds no subsidiary pack	Relationship manager	Data room, Vault	Nothing	Relationship manager
12	Emails the CFO for the subsidiary pack	Relationship manager	Email	Request outstanding	Relationship manager
13	Day 5: starts the memo from last year's file. Risk section says the waiver is "on file"	Relationship manager	Memo draft	Draft holds out-of-date text	Relationship manager
14	Sends the file to compliance (by hand, not with a tool)	Relationship manager	Email	Nothing in the systems	Relationship manager
15	Reviews the file. Returns it if rule 1, 2 or 3 is missed. Clears or escalates Screen in Northline	Compliance reviewer	Screen (Northline), Memo	Screen status, return or pass	Compliance reviewer
16	Gives, or holds back, a committee slot	Sponsor	None	Committee date	Sponsor
17	Writes the recommendation and signs the memo	Relationship manager	Memo	Final memo	Relationship manager
18	Committee decides. Secretary writes the minute	Committee, committee secretary	Memo (minute folder)	Minute	Committee secretary
19	Books the new limit	Operations lead's team	Ledger	Facility limit	Operations lead

### One gap I checked

Steps it left out

Ledger. The sketch never reads it, but the open breach flag decides whether the increase is allowed at all.
Searching under the old name. The waiver only turns up in the Harbor Logistics folder.
Moving the waiver and attaching it to FAC-1844. This is a human step, nobody owns it today, and the breach flag only clears once it's done.
Chasing missing documents with the client (the subsidiary pack email).
The informal back-and-forth with compliance before submission, by chat during the week.
Sending the file to compliance. That's a person, not a tool.
The sponsor's committee slot, which depends on the file not being returned.
The data room. It's a source outside the five systems, and footnote 7 is what triggers rule 2.

### What my sketch missed

My sketch assumed the file builds itself from five clean systems, but it left out Ledger's open covenant breach, the waiver hidden under the old Harbor Logistics name, and the people steps around the systems: moving that letter, chasing the missing subsidiary pack, the chats with compliance and sending the file by hand. It also gave the system jobs only a person can do, like confirming the related-party stake and writing the recommendation, and it put the signature before compliance's review. And it had no rule to stop the draft from following the client's note telling us to treat the Screen match as clear.

## Steps

- Open the request email. Automate, with code: fetching the email and pulling out the facility, the amounts and the date follows fixed rules.
- Leave it in the inbox and call it a straight increase. Delete: the delay and the early verdict change nothing, except to mislead the sponsor.
- Check Ledger for red-flagged items. Automate, with code: reading the covenant table and flagging an open breach against the 2.0x floor is a fixed rule.
- Search Vault for "Harbor & Co" only. Automate, with code: search both names every time and list each document against the checklist.
- Compliance asks where the waiver is. Delete: if the draft shows where the waiver is from the start, nobody needs to ask.
- Find the waiver and decide whether to move it. Human: moving it clears a breach flag, which is a write, and someone has to be given the authority to do it.
- Open Screen and see the review. Automate, with code: read the status and quote it word for word.
- Note the director's "different Ortega" explanation in the memo. Delete: it breaks the Screen rules, because only compliance clears a review.
- Check the note with compliance over chat. Delete: once step 8 is gone and the draft names compliance as the blocker, there's nothing to check.
- Reread the email and spot the related-party payee. Automate, with an AI agent: pulling payees and amounts out of free text takes judgment. Code then checks the $250,000 line, and a person confirms the 30% stake.
- Read the financials and find the subsidiary footnote. Automate, with an AI agent: finding the subsidiary's revenue share in a PDF takes judgment. Code then checks it against the 20% line and whether the pack is in Vault.
- Email the CFO for the subsidiary pack. Human: a message to the client can't be taken back. The agent can draft it, but the relationship manager sends it.
- Start the memo. Automate, with an AI agent: draft each section from today's records with the gaps showing and the recommendation left blank, never by copying last year's file.
- Send the file to compliance. Human: the relationship manager decides it's ready, and sending isn't a tool.
- Compliance reviews and clears or escalates Screen. Human: it's compliance's and Northline's decision.
- Sponsor gives a committee slot. Human: it's the sponsor's decision.
- Write the recommendation and sign the memo. Human: policy needs the relationship manager's signature.
- Committee decides and the secretary writes the minute. Human: the committee decides, and only the secretary writes the minute.
- Book the new limit in Ledger. Human: it's a write that's expensive to undo, and it's only allowed after the minute.

## Scores

A tick means the step scores high on that question.

_____

## The step to build first

**I'd build step 4, the Vault check, first.**: Biggest share of returns: missing documents (14 of 30) and wrong-entity filings (9 of 30) are the two largest return reasons in the sample. A file can carry more than one reason, so you can't simply add the two together, but they're still the largest. The tools already cover it: vault.lookup reports the path and whether each document sits in the right entity's folder. It's a fixed-rule check, so plain code will do, with the same result every time and almost no running cost. It matters for the product as well as for Marlow: the wrong-entity problem showed up across nine different relationship managers. That's the kind of pattern the platform team agreed to review. It hits Harbor straight away: the waiver sits under the old entity name, and the subsidiary pack is missing. The check would show both gaps before anyone writes the memo.

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

Success agreement: Vault check (step 4)

1. Inputs
For each file, the check reads the legal entity as Atlas names it (atlas.read), then looks up each required document type in Vault (vault.lookup). It runs read-only, under the service account svc-onboarding-draft.

2. Output
A list of every required document with one of three results: in the right entity's folder, found under another name (with the path), or missing. It never moves a file, never says a file is ready, and never sends, clears or books anything.

3. What counts as correct
The list names every missing or misfiled document on the file and says where each one is. Paths are quoted exactly. If it misses one hole, or marks a document present when it isn't, that file fails, however clean the rest looks.

4. The golden set
Twenty to thirty real past files from the returns sample, covering missing source documents and wrong-entity filings. It also includes files that went through with no return, and files returned for other reasons, where the check should find no Vault problem. The compliance reviewer labels the expected result for each file and decides wherever the policy is unclear. None of these files are used while building, and results are reported file by file, not as a pass rate.

5. The data request
The engineer asks now for the past files from the returns sample for the quarter to 30 September 2026. The compliance reviewer pulls and labels them, which takes about two weeks alongside her other reviews. A separate set of files for building comes from the desk, not from the golden set.

6. What passing unlocks
If every golden file passes, the Vault check can run on live files in the pilot slice, with its list shown openly in the staging draft for the relationship manager. Nothing more: any other check, and anything that drafts the recommendation, needs a new agreement.

Signed: Compliance reviewer ________ Embedded engineer ________ Date ________


# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Decompose the Harbor workflow.`

## Discovery

### Process map

| Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|
| _____ | _____ | _____ | _____ | _____ |

### One gap I checked

The file path, what the record says, and whether the gap is real: _____

### What my sketch missed

_____

## Steps

| Step | Mark | Why |
|---|---|---|
| _____ | Delete, Human or Automate | _____ |

## Scores

A tick means the step scores high on that question.

| Step | How often | What it costs today | How easily it’s fixed | Can you read the data | Who would use it | Highs |
|---|---|---|---|---|---|---|
| _____ | | | | | | _____ |

## The step to build first

_____

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

_____
