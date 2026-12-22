# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Process map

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

### One gap I checked

Atlas records that Harbor Logistics was retired as a name in 2023. Vault shows the waiver for FAC-1844 was signed on 12 November 2024 and sits in the former-name folder. Ledger still shows the Q3 2024 breach as open. Its rule requires the waiver to be attached to FAC-1844 in Harbor & Co’s legal-entity folder. This confirms a real filing gap

### What my sketch missed

My sketch went straight from reading the systems to drafting the file. Watching Priya showed me five things it missed:

The problems are between systems. Each one looks fine alone, so the key step is comparing them.
Important facts sit outside the five systems. The $600k payment was in an email, and Lina's 30% stake came from a phone call and is only in Priya's notes.
Gaps must stop the draft. Priya copied last year's memo, which repeated "on file". She needs to see the holes before anything is written.
The work waits on other people. Marcus has to send the subsidiary accounts, and only Elena can clear Screen, in Northline's tool. My sketch had no waiting step and brought compliance in too late.
Some fixes have no owner. Nobody has confirmed who can move the waiver

## Steps

| Step | Mark | Why |
|---|---|---|
| Read the client's request | Human |  |
| Tell the sponsor what is coming | Delete |  |
| Check the client record and legal entity | Automate | Code reads the legal entity from Atlas using the client ID. |
| Check the facility and covenants | Automate | Code reads Ledger and flags open covenant breaches. |
| Search Vault for the documents | Automate | Code checks document presence and folder placement against the confirmed checklist. |
| Move a misfiled document | Human |  |
| Read the Screen status | Automate | Code reports the status returned by Northline and flags an unanswered check. |
| Clear or escalate a Screen review | Human |  |
| Take the client's calls | Human |  |
| Keep side notes | Human |  |
| Chase missing documents | Human |  |
| Start from last year's memo | Delete |  |
| Draft the committee memo | Human |  |
| Review against policy | Human |  |
| Decide and write the minute | Human |  |
| Book the new limit | Human |  |

## Scores

A tick means the step scores high on that question.

| Step | How often | What it costs today | How easily it’s fixed | Can you read the data | Who would use it | Highs |
|---|---|---|---|---|---|---|
| Check the client record and legal entity |  |  |  | ✓ | ✓ | 2 |
| Check the facility and covenants |  |  |  | ✓ | ✓ | 2 |
| Search Vault for the documents |  |  |  | ✓ | ✓ | 2 |
| Read the Screen status |  |  |  | ✓ | ✓ | 2 |

## The step to build first

**Search Vault for the documents**

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

1. Inputs. The required-document checklist comes from Marlow’s credit policy extract covering facility increases (marlow/policy/). The relationship manager applies it to the file and confirms the checklist. Elena resolves unclear requirements before confirmation. The check uses the client ID and confirmed document types to look up each document in Vault.
2. Output. The check shows the full required-document checklist, who confirmed it and when. For each document, it reports one result: found in the correct legal entity’s folder, missing, filed under the wrong legal entity, or not confirmed. It shows the folder where the document was found or expected. If the checklist is unconfirmed, it reports “Document requirements not confirmed.” The check never sends, clears, books or moves anything. It states that Screen and related-party checks are outside its scope and makes no file-readiness decision.
3. What counts as correct. A file fails if the check misses a required document that is missing or filed under the wrong legal entity, reports a document as found without verifying it, or says or implies that the file is ready. Anything unverifiable is marked “not confirmed.” Elena receives every result, file by file, including failures and false alarms. False alarms are reported separately from failures, and no false-alarm limit has been agreed.
4. Golden set. Elena pulls and labels 20–30 real past files covering all four return reasons, some files with no returns, and at least one block case. For each file, she supplies both the required-document checklist used as the test input and the expected result used to judge the check. She resolves any policy ambiguity. All development files are excluded.
5. Data request. I’ll send Elena the written request and the list of files used in development by 16 October 2026. Elena will deliver the labelled files on Friday, 30 October 2026. If the request or development list is late, her delivery date moves by the same amount.
6. What passing unlocks. The Vault document check moves to the next stage of the pilot. Memo drafting and any wider scope require a new agreement.
