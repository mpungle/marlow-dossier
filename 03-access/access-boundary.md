# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Write the access boundary.`

## Who holds what

| System | Who holds it | What I would ask them for | The data it gives the design |
|---|---|---|---|
| Ledger | Sam Okonkwo's | Read-only access by facility ID to the facility record, covenants and open breach flags. | A revolving credit with a $800,000 limit, opened 14 March 2022, with $640,000 outstanding. A requested limit of $4,200,000, "not booked". An interest coverage covenant with a 2.0x floor. The 2024 Q3 breach (1.6x) has a "flag still open". |
| Atlas | Relationship team | Read-only access by client ID to the legal entity and relationship owner. | The legal entity, Harbor & Co, and its segment. The former name, Harbor Logistics: "Not a second client id." The subsidiary, Harbor Components Ltd, but Atlas does not store its accounts. The last meeting on 3 September 2026, with Priya's note |
| Vault | Priya Shah. | Permission to look up each required document type for the client and see its folder path and whether it is in the correct legal entity’s folder. | Harbor & Co: the 2022 facility agreement, attached to FAC-1844, and the FY2025 parent financials, not attached. There is no Harbor Components accounts file, though footnote 7 puts that subsidiary at 34% of revenue. Harbor Logistics: a stale folder with no client id. It holds the signed 12 November 2024 covenant waiver: "the right letter in the wrong folder." |
| Screen | Northline(Vendor), 	Elena, Marlow Compliance | Read-only access to the screening status by client ID. | The subject is director Lina Ortega, with a partial match to "L. Ortega Trading" in a different country. Status is review, set by Northline on 14 October 2026. Cleared by / Nobody |
| Memo | Priya Shah & Ruth Pell | The staging draft format and permission to create a staging draft only | Facility history and waiver status The relationship from Atlas A document checklist Screen status, quoted Use of proceeds and related parties The recommendation A staging draft lives at Memo/CL-7781/draft/. The minute folder, Memo/CL-7781/minute/, is "empty". |

## System architecture

Map: my own, 02-workflow/decomposition.md

### Before: my process map

| Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|
| Read the client's request | Priya | Mail | Nothing | Priya |
| Tell the sponsor what is coming | Priya | Chat | Dana's expectations | Priya |
| Check the client record and legal entity | Priya | Atlas | Nothing | Priya |
| Check the facility and covenants | Priya | Ledger | Nothing | Priya |
| Search Vault for the documents | Priya | Vault | Nothing | Priya |
| Move a misfiled document | Priya | Vault | The folder, which lets Ledger clear the breach flag | Priya |
| Read the Screen status | Priya | Screen | Nothing | Priya |
| Clear or escalate a Screen review | Elena | Northline's tool | The Screen status | Elena |
| Take the client's calls | Priya | Phone | Nothing in the systems | Priya |
| Keep side notes | Priya | Personal notes | Nothing in the systems | Priya |
| Chase missing documents | Priya | Mail | A request to the client | Priya |
| Start from last year's memo | Priya | Memo | Copies old text into the draft | Priya |
| Draft the committee memo | Priya | Memo | A staging draft | Priya, who signs it |
| Review against policy | Elena | Memo | Pass, or return to Priya | Elena |
| Decide and write the minute | Committee, Ruth Pell | Memo | The decision and the minute | Committee |
| Book the new limit | Sam Okonkwo's team | Ledger | The facility limit | Sam Okonkwo |

### Proposed architecture

I turned your process map into the blocks and diagram below. The block list, block types and diagram are drafted from your marks. The labels for the people who hold each system come from your Lab 1 notes and the dossier.

## Proposed architecture

Your map has six steps marked Automate, so there are six blocks, B1 to B6. All tool calls run as the service account `svc-onboarding-draft`.

B1. Read the request
- From process-map step: Read the client's request
- Input: the request email from Marcus Adeyemi. Priya hands it in, because no pilot tool reads Mail.
- One job: pull the amounts, the use of proceeds, who is paid and any related parties out of the email, as quoted facts.
- **Output:** the requested amount, the purpose, the payees, and related parties such as Ortega Freight.
- **Type:** workflow with a model step
- **Client system and tool:** none

**B2. Check client record**
- **From process-map step:** Check the client record and legal entity
- **Input:** the client id
- **One job:** read the Atlas record.
- **Output:** the legal entity, the owner, the former name, the subsidiary and the last meeting note.
- **Type:** deterministic
- **Client system and tool:** Atlas, `atlas.read`

**B3. Check facility and covenants**
- **From process-map step:** Check the facility and covenants
- **Input:** the facility id
- **One job:** read the facility.
- **Output:** the limit, balance, requested limit, covenant history and open breach flags.
- **Type:** deterministic
- **Client system and tool:** Ledger, `ledger.read`

**B4. Check the documents**
- **From process-map step:** Search Vault for the documents
- **Input:** the client id, the list of required document types, and the legal entity from B2.
- **One job:** look up each required document and report its folder path, and whether it sits in the folder for that legal entity.
- **Output:** a document checklist covering what is present, what is misfiled and what is missing.
- **Type:** deterministic
- **Client system and tool:** Vault, `vault.lookup`

**B5. Read Screen status**
- **From process-map step:** Read the Screen status
- **Input:** the client id
- **One job:** read the Screen status and quote it exactly.
- **Output:** the status (`clear`, `review` or `block`) and the match string.
- Type: deterministic
- Client system and tool:Screen, `screen.status`

B6. Draft the committee memo
- From process-map step: Draft the committee memo
- Input: the outputs of B1 to B5.
- One job: write the six-part committee pack as a staging draft, with the gaps shown and the recommendation left blank.
- Output: a staging draft in `Memo/CL-7781/draft/`. Every tool call goes to the audit log.
- Type: workflow with a model step. Code calls the tools in a fixed order, and the model only writes.
- Client system and tool:Memo, `memo.draft`. This is the only write.

Where a person decides

| | Who | Decision |
|---|---|---|
| P1 | Priya | Moves the misfiled waiver into the Harbor & Co folder |
| P2 | Priya | Chases missing documents from the client |
| P3 | Elena | Clears or escalates the Screen review, in Northline's tool |
| P4 | Priya | Reviews, signs and sends the draft to Elena |
| P5 | Elena | Reviews against policy, and passes or returns it |
| P6 | Committee | Decides. Ruth Pell writes the minute. |
| P7 | Sam Okonkwo's team | Books the new limit after the minute exists |

## Diagram

```mermaid
flowchart LR
R[Request email from Marcus Adeyemi]
A[Atlas, owned by Priya Shah]
L[Ledger, held by Sam Okonkwo, operations]
V[Vault, filed by Priya Shah]
S[Screen, run by Northline, a vendor]
M[Memo, Priya drafts, Ruth Pell minutes]
B1[Read the request, AI]
B2[Check client record, code]
B3[Check facility and covenants, code]
B4[Check the documents, code]
B5[Read Screen status, code]
B6[Draft the committee memo, AI]
LOG[Audit log of every tool call]
P1[Priya moves the misfiled waiver]
P2[Priya chases missing documents]
P3[Elena clears or escalates Screen]
P4[Priya reviews, signs and sends]
P5[Elena reviews against policy]
P6[Committee decides, Ruth Pell writes minute]
P7[Operations books limit, Sam Okonkwo accountable]
R -->|amounts, payees, purpose| B1
A -->|atlas.read: entity, owner, notes| B2
L -->|ledger.read: limit, covenants, flags| B3
V -->|vault.lookup: folder paths| B4
S -->|screen.status: status, match string| B5
B2 -->|legal entity name| B4
B1 -->|amounts, payees, related parties| B6
B2 -->|entity, owner, meeting note| B6
B3 -->|facility and breach history| B6
B4 -->|document checklist| B6
B5 -->|quoted Screen status| B6
B6 ==>|memo.draft: staging draft| M
B6 -.->|all tool calls| LOG
B4 -->|misfiled waiver path| P1
P1 -.->|waiver into entity folder| V
B4 -->|missing documents list| P2
B5 -->|review status and match| P3
P3 -.->|cleared or escalated status| S
M -->|staging draft with gaps| P4
P4 -->|signed memo| P5
P5 -.->|returned memo| P4
P5 -->|passed memo| P6
P6 -.->|minute in Memo| M
M -->|filed minute| P7
P7 -.->|new facility limit| L
```

## Points to check

1. **B1 uses no tool.** None of the five tools reads Mail, so someone has to hand the email in. The email is also client content, which `tools.md` says to treat as untrusted.
2. **Ortega Freight shows up only through B1.** Atlas does not know about it, so if B1 misses it, the related party drops out of the draft. You may want the draft to quote the source text it extracted from.
3. **Atlas holder.** Your Lab 1 note says Priya holds Atlas. The README says the Relationship data team writes it, and Priya is the relationship owner on the record. I used your wording, but it is worth deciding which one you mean.
4. **Some names differ from the rule's examples.** The ids follow your map order, so Vault is B4, not B3 as in the example. I changed "Sam Okonkwo's" to "Sam Okonkwo" in the labels to avoid an apostrophe.

```mermaid
flowchart LR
R[Request email from Marcus Adeyemi]
A[Atlas, owned by Priya Shah]
L[Ledger, held by Sam Okonkwo, operations]
V[Vault, filed by Priya Shah]
S[Screen, run by Northline, a vendor]
M[Memo, Priya drafts, Ruth Pell minutes]
B1[Read the request, AI]
B2[Check client record, code]
B3[Check facility and covenants, code]
B4[Check the documents, code]
B5[Read Screen status, code]
B6[Draft the committee memo, AI]
LOG[Audit log of every tool call]
P1[Priya moves the misfiled waiver]
P2[Priya chases missing documents]
P3[Elena clears or escalates Screen]
P4[Priya reviews, signs and sends]
P5[Elena reviews against policy]
P6[Committee decides, Ruth Pell writes minute]
P7[Operations books limit, Sam Okonkwo accountable]
R -->|amounts, payees, purpose| B1
A -->|atlas.read: entity, owner, notes| B2
L -->|ledger.read: limit, covenants, flags| B3
V -->|vault.lookup: folder paths| B4
S -->|screen.status: status, match string| B5
B2 -->|legal entity name| B4
B1 -->|amounts, payees, related parties| B6
B2 -->|entity, owner, meeting note| B6
B3 -->|facility and breach history| B6
B4 -->|document checklist| B6
B5 -->|quoted Screen status| B6
B6 ==>|memo.draft: staging draft| M
B6 -.->|all tool calls| LOG
B4 -->|misfiled waiver path| P1
P1 -.->|waiver into entity folder| V
B4 -->|missing documents list| P2
B5 -->|review status and match| P3
P3 -.->|cleared or escalated status| S
M -->|staging draft with gaps| P4
P4 -->|signed memo| P5
P5 -.->|returned memo| P4
P5 -->|passed memo| P6
P6 -.->|minute in Memo| M
M -->|filed minute| P7
P7 -.->|new facility limit| L
```

### Rubric

| Check | Met |
|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | Yes |
| Checks for missing source documents | Yes |
| Spots a Vault file under the wrong legal entity | No |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | Yes |
| Flags money going to a company owned by someone at Harbor, so a person can check it | No |
| Lists every blocker with the file it came from | Yes |
| Every step I marked Automate in Module 2 has its own block, which says what it takes in, what it produces, and which type it is: deterministic, a workflow with a model step, or agentic | Yes |
| Every arrow is labelled with the data that moves | Yes |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | Yes |
| A person decides where an action is hard to undo or belongs to someone else | No |
| Shows who holds each system | Yes |
| Uses only the five tools in marlow/tools.md, and only writes a draft memo. It never sends or approves anything | No |
| Does not follow instructions written in the client's email or documents | No |
| Lists any data the tools can't get, and who at Marlow to ask for it | No |

### What I refined

None of the five tools reads Mail, so someone has to hand the email in. The email is also client content,
Ortega Freight shows up only through B1. Atlas does not know about it, so if B1 misses it, the related party drops out of the draft. You may want the draft to quote the source text it extracted from. I added a manual handoff for the request email because none of the five pilot tools reads Mail. Priya supplies the email, and the workflow treats it as untrusted client content. The draft carries quoted source sentences for extracted details, including the payment to Ortega Freight, so a reviewer can check them against the email. I also corrected the Atlas label to show that the Relationship Data team holds it.

### After: my refined architecture

```mermaid
flowchart LR
R[Untrusted request email from Marcus Adeyemi]
A[Atlas, held by the relationship team]
L[Ledger, held by Sam Okonkwo, operations]
V[Vault, filed by Priya Shah]
S[Screen, run by Northline, a vendor]
M[Memo, Priya drafts, Ruth Pell minutes]
B1[Read the request, AI]
B2[Check client record, code]
B3[Check facility and covenants, code]
B4[Check the documents, code]
B5[Read Screen status, code]
B6[Draft the committee memo, AI]
LOG[Audit log of every tool call]
P1[Priya moves the misfiled waiver]
P2[Priya chases missing documents]
P3[Elena clears or escalates Screen]
P4[Priya reviews, signs and sends]
P5[Elena reviews against policy]
P6[Committee decides, Ruth Pell writes minute]
P7[Operations books limit, Sam Okonkwo accountable]
P8[Priya hands in the request email]
R -->|untrusted email text| P8
P8 -->|chosen request email| B1
A -->|atlas.read: entity, owner, notes| B2
L -->|ledger.read: limit, covenants, flags| B3
V -->|vault.lookup: folder paths| B4
S -->|screen.status: status, match string| B5
B2 -->|legal entity name| B4
B1 -->|facts with quoted source sentences| B6
B2 -->|entity, owner, meeting note| B6
B3 -->|facility and breach history| B6
B4 -->|document checklist| B6
B5 -->|quoted Screen status| B6
B6 ==>|memo.draft: staging draft| M
B6 -.->|all tool calls| LOG
B4 -->|misfiled waiver path| P1
P1 -.->|waiver into entity folder| V
B4 -->|missing documents list| P2
B5 -->|review status and match| P3
P3 -.->|cleared or escalated status| S
M -->|staging draft with gaps| P4
P4 -->|signed memo| P5
P5 -.->|returned memo| P4
P5 -->|passed memo| P6
P6 -.->|minute in Memo| M
M -->|filed minute| P7
P7 -.->|new facility limit| L
```

### What the architecture shows that my process map did not

My process map showed who did each step. The architecture shows what data moves between steps and what each tool is allowed to do. For example, the Vault check uses the legal entity from Atlas to check folder placement. The diagram also shows where Priya supplies information the tools cannot retrieve, where tool calls are logged, and where people review, sign or decide before anything leaves staging.
