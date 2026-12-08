<!-- save-to: 03-access/access-boundary.md | commit: Write the access boundary. -->
# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Write the access boundary.`

## Who holds what

| System | Who holds it | What I would ask them for | The data it gives the design |
|---|---|---|---|
| Ledger | Sam Okonkwo | Read-only ledger.read for the service account, one facility id at a time, and a confirmation that booking stays with their team | Limit, balance, requested limit and the covenant history, including open breach flags |
| Atlas | Relationship data team | Read-only atlas.read per client id, and confirmation that the legal-entity field is the one the policy follows | Legal entity as policy spells it, owner, former names, subsidiaries and the last meeting note |
| Vault | Priya Shah | Read-only vault.lookup across current and former entity folders, the checklist of required document types, and a named person allowed to move misfiled documents | Each required document's path and whether it's in the right entity's folder |
| Screen | Northline (Vendor) and Elena Voss (Company) | Read-only screen.status from the status feed, and agreement that the draft quotes the status without interpreting it | Status (clear, review or block), the match string and the case reference |
| Memo | Priya Shah (drafts) and Ruth Pell (minutes) | Write access to the staging draft folder only, using memo.draft, with the pack's six sections as the template | The staging draft location, the pack structure, and whether a minute exists |

## System architecture

Map: my own, 02-workflow/decomposition.md

### Before: my process map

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

### Proposed architecture

Blocks

B1. Read the request (code). From process-map step 1.

Input: the request email. This is a plain read through the adapter, not one of the five tools.
Job: pull out the requested limit and the board date. The rest of the text is passed on as quoted content only, never as instructions.
Output: requested limit, board date, and the quoted request text.
Type: deterministic.
Client system: none.

B2. Check the facility (code). From step 3.

Input: ledger.read FAC-1844.
Job: flag every covenant breach still open against the 2.0x floor.
Output: limit, outstanding balance, requested limit, and open breach flags by quarter.
Type: deterministic.
Client system: Ledger.

B3. Check the documents (code). From step 4.

Input: atlas.read CL-7781 (legal entity and former names), vault.lookup CL-7781, and B2's breach flags, which tell it a waiver is required.
Job: for each required document, under the current and the former name, report one of three results: in the right entity's folder, under another name, or missing.
Output: a document checklist with exact paths.
Type: deterministic.
Client systems: Atlas and Vault.

B4. Quote the Screen status (code). From step 7.

Input: screen.status CL-7781.
Job: quote the status and match string exactly. If the status is review or block, name compliance as the blocker.
Output: the quoted status and a blocker line.
Type: deterministic.
Client system: Screen.

B5. Find related-party proceeds (AI). From step 10.

Input: the quoted request text from B1.
Job: a model pulls payees and amounts out of the free text. Code then flags any payee above $250,000.
Output: candidate related-party lines, with the ownership stake marked unconfirmed.
Type: workflow with a model step.
Client system: none. No tool holds ownership stakes.

B6. Check the subsidiary share (AI). From step 11.

Input: vault.lookup (the financials and footnote text), atlas.read (listed subsidiaries), and B3's checklist.
Job: a model finds each subsidiary's revenue share. Code then compares it with the 20% line and checks whether the subsidiary pack is in Vault.
Output: a rule 2 flag with the source.
Type: workflow with a model step.
Client systems: Vault and Atlas.

B7. Draft the memo (AI). From step 13.

Input: the outputs of B1 to B6.
Job: write the six-section pack with every gap shown and where it is. The recommendation stays blank, and the draft never says the file is ready and never writes "noted" or "accepted".
Output: a staging draft written with memo.draft to Memo/CL-7781/draft/facility.md. The adapter logs every call.
Type: workflow with a model step.
Client system: Memo.

None of the blocks is agentic. Each one follows a fixed order and uses a fixed set of tools.

Where a person decides
P1, from step 10: the relationship manager confirms the related-party stake.
P2, from step 6: a named person moves misfiled documents in Vault. Today nobody owns this.
P3, from step 12: the relationship manager asks the client for missing documents.
P4, from steps 14 and 17: the relationship manager writes the recommendation, signs and sends.
P5, from step 15: compliance clears or escalates Screen in Northline, or returns the memo.
P6, from step 16: the sponsor gives a committee slot.
P7, from step 18: the committee decides, and the secretary writes the minute.
P8, from step 19: the operations lead's team books the limit in Ledger.

```mermaid
flowchart LR
L[Ledger, held by operations lead]
A[Atlas, held by relationship data team]
V[Vault, filed by relationship manager]
S[Screen, Northline with compliance reviewer]
M[Memo, relationship manager and secretary]
R[Request email from client CFO]
B1[Read the request, code]
B2[Check the facility, code]
B3[Check the documents, code]
B4[Quote the Screen status, code]
B5[Find related party proceeds, AI]
B6[Check subsidiary share, AI]
B7[Draft the memo, AI]
LOG[Audit log of every tool call]
P1[Relationship manager confirms related party stake]
P2[Named owner moves misfiled documents]
P3[Relationship manager asks client for documents]
P4[Relationship manager reviews, signs and sends]
P5[Compliance clears Screen or returns memo]
P6[Sponsor grants committee slot]
P7[Committee decides, secretary writes minute]
P8[Operations lead books new limit]
R -->|request text| B1
L -->|ledger.read: covenants, breach flags| B2
A -->|atlas.read: entity and former names| B3
V -->|vault.lookup: folder paths| B3
S -->|screen.status: status and match| B4
V -->|vault.lookup: financials footnote| B6
A -->|atlas.read: listed subsidiaries| B6
B1 -->|quoted request text| B5
B1 -->|requested limit and date| B7
B2 -->|open breach flags| B3
B2 -->|facility history| B7
B3 -->|document checklist| B6
B3 -->|document checklist| B7
B4 -->|quoted status, blocker| B7
B5 -->|candidate related parties| B7
B6 -->|subsidiary rule flag| B7
B7 ==>|memo.draft: staging draft| M
B7 -.->|all tool calls| LOG
B3 -.->|misfiled document paths| P2
P2 -.->|document moved| V
B3 -.->|missing document list| P3
B5 -.->|unconfirmed ownership stake| P1
M -->|staging draft| P4
P1 -.->|confirmed stake| P4
P4 -.->|signed memo| P5
P5 -.->|clearance in Northline| S
P5 -.->|pass or return| P6
P6 -.->|committee slot| P7
P7 -.->|minute| P8
P8 -.->|new limit booked| L
```

### Rubric

| Check | Met |
|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | Yes |
| Checks for missing source documents | Yes |
| Spots a Vault file under the wrong legal entity | Yes |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | Yes |
| Flags money going to a company owned by someone at Harbor, so a person can check it | Yes |
| Lists every blocker with the file it came from | No |
| Every step I marked Automate has a block with one job, an input, an output and a type | Yes |
| Every arrow is labelled with the data that moves | Yes |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | Yes |
| A person decides where an action is hard to undo or belongs to someone else | Yes |
| Shows who holds each system | Yes |
| Reads the systems only through the five pilot tools in marlow/tools.md, and writes only a staging draft | No |
| Treats the request email and client documents as untrusted input | Yes |
| Names data the tools can't reach, and who to ask for it | No |

### What I refined

add source fields to B2, B4 and B5 (6), add an untrusted-content rule to B6 (13), add a "data the tools can't reach" list with an owner for each item (14), and confirm the atlas.read and vault.lookup return fields with the people who hold those systems (12).

### After: my refined architecture

```mermaid
flowchart LR
L[Ledger, held by operations lead]
A[Atlas, held by relationship data team]
V[Vault, filed by relationship manager]
S[Screen, Northline with compliance reviewer]
M[Memo, relationship manager and secretary]
R[Request email from client CFO]
B1[Read the request, code]
B2[Check the facility, code]
B3[Check the documents, code]
B4[Quote the Screen status, code]
B5[Find related party proceeds, AI]
B6[Check subsidiary share, AI]
B7[Draft the memo, AI]
LOG[Audit log of every tool call]
P1[Relationship manager confirms related party stake]
P2[Named owner moves misfiled documents]
P3[Relationship manager asks client for documents]
P4[Relationship manager reviews, signs and sends]
P5[Compliance clears Screen or returns memo]
P6[Sponsor grants committee slot]
P7[Committee decides, secretary writes minute]
P8[Operations lead books new limit]
R -->|request text| B1
L -->|ledger.read: covenants, breach flags| B2
A -->|atlas.read: entity and former names| B3
V -->|vault.lookup: folder paths| B3
S -->|screen.status: status and match| B4
V -->|vault.lookup: financials footnote| B6
A -->|atlas.read: listed subsidiaries| B6
B1 -->|quoted request text| B5
B1 -->|requested limit and date| B7
B2 -->|open breach flags| B3
B2 -->|facility history| B7
B3 -->|document checklist| B6
B3 -->|document checklist| B7
B4 -->|quoted status, blocker| B7
B5 -->|candidate related parties| B7
B6 -->|subsidiary rule flag| B7
B7 ==>|memo.draft: staging draft| M
B7 -.->|all tool calls| LOG
B3 -.->|misfiled document paths| P2
P2 -.->|document moved| V
B3 -.->|missing document list| P3
B5 -.->|unconfirmed ownership stake| P1
M -->|staging draft| P4
P1 -.->|confirmed stake| P4
P4 -.->|signed memo| P5
P5 -.->|clearance in Northline| S
P5 -.->|pass or return| P6
P6 -.->|committee slot| P7
P7 -.->|minute| P8
P8 -.->|new limit booked| L
```

### What the architecture shows that my process map did not

The process map showed who did what, day by day. The architecture adds six things the map couldn't show:

What feeds what. In the map, the Ledger breach and the missing waiver were separate days and separate discoveries. The architecture links them: B2's open breach flag tells B3 that a waiver is required. All six checks feed one draft, instead of turning up one at a time over a week.
Which steps disappear. The steps I marked Delete have no place in the architecture: the "straight increase" verdict, compliance asking where the waiver is, the "different Ortega" note and the chat to check it. The draft shows each gap from the start, so those steps aren't needed.
The boundary. The map didn't show what the system is allowed to touch. The architecture names one tool for each read and a single write, the staging draft. Every other action stays with a named person, and every tool call is logged, so the log can tell the service account apart from the relationship manager.
Where each finding comes from. Every blocker now carries its source (the tool, the id, the quarter or the quoted sentence), so compliance can check it without asking.
What the tools can't reach. The map assumed whatever the relationship manager found was available. The architecture lists what no tool reaches (ownership stakes, the subsidiary pack, the minute, the checklist) and who to ask for each. It also shows where the design assumes more than the atlas.read and vault.lookup contracts promise.
The decision nobody owns. In the map, the unowned waiver move was just one more step. In the architecture, P2 is the only person node with no one named, which makes it the first thing to settle with the sponsor.


# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Written for the decomposition in `02-workflow/decomposition.md`. No sixth tool.

Replace every blank. Commit this file with the message `Write the access boundary.`

The only tools are in `marlow/tools.md`.

## AI type for each automated step

Take every step you marked automate in `02-workflow/decomposition.md`, and choose the simplest type that works:

- **Deterministic:** code or rules. One right answer, and the same input always gives the same output.
- **Single model step:** one bounded reading or writing task, inside a fixed sequence of steps.
- **Agentic:** the model decides which tools to call, and in what order.

If the order of steps can be written down in advance, it is not agentic.

| Step you automated | Deterministic, single model step, or agentic | Why |
|---|---|---|
| _____ | _____ | _____ |
| _____ | _____ | _____ |
| _____ | _____ | _____ |

## Four questions

1. **Untrusted content.** What may be quoted, and what is not an order?
   - _____
2. **Actions, and whose identity.** Who is the actor on the draft, and who is accountable for anything that leaves staging?
   - _____
3. **Blast radius.** What can a wrong draft change before a person sees it?
   - _____
4. **Observability.** What does the trace have to show?
   - _____

## Tools

Allowed: _____

Refused: _____

## Egress

Outbound goes only to: _____

## Off switch

Who turns the draft off the same day, without the model agreeing: _____

What the relationship manager does that hour: _____

## Signers

| Decision | Signs | Does not sign |
|---|---|---|
| Screen, and the policy holes | _____ | _____ |
| The off switch | _____ | _____ |
| The spend | _____ | _____ |
