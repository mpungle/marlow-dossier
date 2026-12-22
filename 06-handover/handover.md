# Handover pack

> Module 6 · Write a Handover Pack the Owner Can Run
> Client Marlow Commercial Banking

## Who takes over

Technical owner: Sam Okonkwo

Domain champion: Priya Shah

Why these two: Sam is the onboarding operations lead and the named post-handover owner in the engagement letter. He owns the runbook, coordinates fixes and makes sure two analysts can run a file independently. Priya knows the day-to-day onboarding workflow and can help analysts interpret drafts and prepare files for committee. Elena remains the escalation point for genuine Screen cases.

## Final pack, after testing

# Handover pack: Marlow onboarding pilot

**For:** Sam Okonkwo (technical owner, acceptance pending), Priya Shah (domain champion)
**Embedded support ended:** Friday 18 December 2026

## Runbook

**Name:** Northline Screen timeout leaves drafts in Review with no case number

**Symptom:** Drafts show "review, case: none", including for clients who should be clear.

**How to confirm**

First check whether Northline responded to the lookup. That decides what to do:

| What happened | What to do |
|---|---|
| The lookup received no answer, and the draft shows `review, case: none` | This is a timeout. Follow the recovery steps below. |
| Northline returned `review, case: none` | Hold the draft, log the response and escalate to Elena for verification. |
| Northline returned `review` with a case number, such as NS-4491 | This is a genuine review. It stays with Elena. |
| Northline returned `clear, case: none` | This is a valid result. |

Then check whether other drafts from the same run show the same thing. On go-live day, all four in the 09:04 run did.

**Usual cause:** Seen once. Northline moved its feed to v3 at midnight, and the pilot was not yet pointed at v3.

**Timeout recovery steps**
1. Priya holds drafts showing `review, case: none` when the lookup timed out or returned no answer.
2. Sam lists all files drafted since the first unanswered call, including overnight ones. Last time there were six.
3. Sam sends Elena the evidence and asks whether Northline changed its feed.
4. Marlow IT corrects the feed connection.
5. Sam re-drafts one file and checks that it shows a real Screen result.
6. Sam re-drafts every file on the list.
7. Priya confirms the queue. Reviews with a case number stay with Elena.

**Stop and call**
- **Call Marlow IT** if the test file still gets no answer. Do not re-draft the rest.
- **Call Elena** if Northline returns `review`, with or without a case number. A `block` does not go to committee.

**Who takes it next:** Elena, then Marlow IT. Last time, Elena identified the feed change and called IT.

**What to tell users:** "Screen is not answering, so drafts showing 'review, case: none' have not been screened. Please hold them and do not send them to committee. We will re-draft them and tell you when the queue is ready."

### Triage and escalation

- **Stop** if harm has reached a customer or the system has acted outside its limits. For a wrong-entity Vault citation, hold the affected draft, check whether other drafts cite the same file, and escalate to Sam. Send the pattern to the platform team named in the engagement letter if it appears in a second file.
- **Fix today** if the system is wrong or down and nobody outside the desk has been harmed. For a 7-day median over 15 files, trace where those files spent time and update Dana.
- **Log it** for routine questions, and raise them on the review call. For a Ready-status question, trace the supporting evidence and stop the affected file if a required check was bypassed.
- Hold the draft if a related-party payment above $250,000 is missing its own disclosure under Use of proceeds, or if that disclosure omits the person, company or amount. The rule applies when a director owns 30% or more of the payee. Ask Elena to review before the file proceeds. See [the credit policy](../marlow/policy/credit-policy.md).

**Handover actions**
- [ ] Confirm where Sam looks up a failed Screen call.
- [ ] Confirm the live run and re-draft steps for the queue.
- [ ] Agree the recovery steps with Sam. On go-live day the embedded engineer did steps 2, 3, 5 and 6.
- [ ] Name a Marlow IT contact and a Northline contact, with phone numbers.
- [ ] Set a time limit for escalating.
- [ ] Name cover for Elena when she is away.
- [ ] Record any other cause of this symptom. Only the feed change has been seen so far.
- [ ] Define what makes a file Ready and where the evidence for that status is kept.
- [ ] Write the recovery steps for a wrong-entity Vault file.
- [ ] Confirm where the cycle-time figures are found.

## Owner

**Technical owner:** Sam Okonkwo. He is the named owner, and his acceptance is pending.

**Domain champion:** Priya Shah.

| Person | Does | Does not |
|---|---|---|
| Sam | Owns the desk once he accepts the handover, and runs the runbook entry | Clear a Screen status |
| Priya | Uses the drafts, holds suspect ones, confirms the re-drafted queue, signs anything going to committee | Own the pilot, or set a Screen status |
| Elena Voss | Clears or escalates Screen reviews, in Northline's tool | |
| Marlow IT | Points the pilot at the correct Northline feed | |

Sam's ownership depends on a handover of four pages or fewer that two analysts can run without Priya.

**Handover actions, before sign-off**
- [ ] Two analysts each run a file independently using this pack, without Priya or the embedded engineer. Record both runs.
- [ ] Confirm the live re-draft steps, the failed-call log location and the Marlow IT contact, as listed under Runbook.
- [ ] Print the seven-section pack from the copy Sam will use and confirm it is four pages or fewer. Test prints on A4 gave four pages with 11 point text, but five with 12 point.
- [ ] Record Sam's decision to accept or decline.

## Evals

Harbor, Kestrel and Copperline passed all checks in one lab run per case, graded against the course fallback answers. Elena’s separate 20–30-file test is pending. See [the eval results](../04-build/evals/results.md).

**Handover actions**
- [ ] Complete Elena's separate test on 20 to 30 files.
- [ ] Complete the two analyst runs.

## Access review

The pilot runs as the service account `svc-onboarding-draft`. Source access is read-only, and writing is limited to Memo staging.

The repo records `vault.lookup` grants for Harbor, Kestrel Tools and Copperline only. Before enabling the Vault check for other clients in the simulated go-live queue, verify and record their grants.

**Handover actions, before sign-off**
- [ ] Review `svc-onboarding-draft` against the [approved tool list](../marlow/tools.md) and client scope.
- [ ] Confirm who reviews access.
- [ ] Confirm how the embedded engineer's access is removed.

## Off switch

Sam is the proposed pause owner. If drafting is paused, Priya holds affected drafts and uses the manual workflow.

**Handover actions**
- [ ] Confirm the live control that pauses drafting.
- [ ] Confirm Sam's authority to use it.
- [ ] Confirm who owns the Screen feed check. The plan was to ask Marlow IT to own an alert that also pauses drafting if Northline times out. Their agreement is not recorded.

## End date

Embedded support ended on Friday 18 December 2026. Handover acceptance remains pending.

## Platform note

The desk sample found wrong-entity Vault filings in 9 of 30 returned files, across nine different relationship managers. See [the desk sample](../marlow/desk-sample.md).

**Handover action**
- [ ] Refer the pattern to the platform team named in the engagement letter for review of a reusable check for correct legal-entity placement.

## What I kept, and why

Kept: Northline Screen timeout leaves drafts in Review with no case number

Why: One feed outage affected six drafts and put Kestrel’s 14:00 committee slot at risk. The outage produced a Review status with no case number, so analysts need a reliable way to distinguish a failed lookup from a genuine compliance review. Restoring the feed alone leaves the affected drafts stale, so the runbook also needs to show how to rebuild and verify the queue.

## How it held up

My calls on the three notifications:

1. Wrong legal entity in a Vault file: Stop

2. Median cycle time 7 days over 15 files: Fix today

3. Elena asks why a file was marked ready: Log it

Where Sam Okonkwo made a different call from mine, or could not: We agreed on Stop for the wrong-entity Vault citation and Fix today for the 7-day median. I chose Log it for Elena’s question because she was asking for an explanation. Sam chose Fix today and would stop the file if he found a screening issue. The pack didn’t define what makes a file Ready or where to find the evidence behind that status. It also left the Vault recovery steps, cycle-time dashboard and pause authority unclear.

What I changed in the pack: I added triage guidance for all three scenarios and clarified how to distinguish a Screen timeout from a valid clear result. I kept one runbook entry and made the outstanding handover checks explicit, including the two independent analyst runs.

Would they take on the desk with the pack: No
