# Handover pack

> Module 6 · Write a Handover Pack the Owner Can Run
> Client Marlow Commercial Banking

## Who takes over

Technical owner: Sam Okonkwo

Domain champion: Priya Shah

Why these two: Sam is the onboarding operations lead and the named post-handover owner in the engagement letter. He owns the runbook, coordinates fixes and makes sure two analysts can run a file independently. Priya knows the day-to-day onboarding workflow and can help analysts interpret drafts and prepare files for committee. Elena remains the escalation point for genuine Screen cases.

## Final pack, after testing

# Handover pack: Marlow onboarding pilot

**For:** Sam Okonkwo (technical owner), Priya Shah (domain champion)
**Embedded support ends:** Friday 18 December 2026

## 1. Who does what

| Person | Does | Does not |
|---|---|---|
| Sam | Owns the desk after handover and runs the entry below | Clear a Screen status |
| Priya | Uses the drafts, holds suspect ones, confirms the re-drafted queue, signs anything going to committee | Own the pilot, or set a Screen status |
| Elena Voss | Clears or escalates Screen reviews, in Northline's tool | |
| Marlow IT | Points the pilot at the correct Northline feed. **Missing: named contact** | |

Sam's ownership depends on a handover of four pages or fewer that two analysts can run without Priya. **Missing: proof that two analysts have done so.**

## 2. Runbook entry

**Name:** Northline Screen timeout leaves drafts in Review with no case number

**Symptom:** Drafts show "review, case: none", including for clients who should be clear.

**How to confirm**
- Check the Screen status and whether Northline responded. A genuine review has a case number, such as NS-4491. During the outage, an unanswered lookup produced review, case: none.
- Check whether other drafts from the same run show the same thing. On go-live day, all four in the 09:04 run did.
- Check that the Screen call got no answer. **Missing: where Sam looks this up.**

**Usual cause:** Seen once. Northline moved its feed to v3 at midnight, and the pilot was not yet pointed at v3. **Missing: evidence of any other cause.**

**Steps**
1. Priya holds drafts showing review, case: none when the lookup timed out or returned no answer.
2. Sam lists all files drafted since the first unanswered call, including overnight ones. Last time there were six.
3. Sam sends Elena the evidence and asks whether Northline changed its feed.
4. Marlow IT corrects the feed connection.
5. Sam re-drafts one file and checks that it shows a real Screen result.
6. Sam re-drafts every file on the list. **Missing: re-draft instructions for the live queue.**
7. Priya confirms the queue. Reviews with a case number stay with Elena.

**Stop and call**
- **Call Marlow IT** if the test file still gets no answer. Do not re-draft the rest.
- **Call Elena** if a file shows `review` with a case number. A `block` does not go to committee.
- A returned clear, case: none is valid. A review with a Northline case number stays with Elena.
- **Missing: a time limit for escalating, phone numbers, and who can switch drafting off.**

**Who takes it next:** Elena, then Marlow IT. Last time, Elena identified the feed change and called IT. **Missing: a Northline contact, and cover if Elena is away.**

**What to tell users:** "Screen is not answering, so drafts showing 'review, case: none' have not been screened. Please hold them and do not send them to committee. We will re-draft them and tell you when the queue is ready."
Triage and escalation. Stop if harm has reached a customer or the system has acted outside its limits. For a wrong-entity Vault citation, hold the affected draft, check whether other drafts cite the same file, and escalate to Sam. Send the pattern to Kestrel’s platform team if it appears in a second file. Fix today if the system is wrong or down and nobody outside the desk has been harmed. For a 7-day median over 15 files, trace where those files spent time and update Dana. Log routine questions for the review call. For a Ready-status question, trace the supporting evidence and stop the affected file if a required check was bypassed. A Screen timeout is indicated by an unanswered call with review, case: none. A returned clear, case: none is a valid result.

Before sign-off, confirm the live run and re-draft steps, log locations, pause authority and escalation contacts. Record two analysts each running a file using the pack without Priya or the embedded engineer.
---

**Check before you hand this over**
- **Sam's steps are my proposal.** The incident note shows you doing steps 2, 3, 5 and 6. I gave them to Sam because he is the named owner, so he needs to agree.
- **The feed check has no confirmed owner.** You planned to ask Marlow IT to own an alert that also pauses drafting. The files don't show whether they agreed.
- **The user message is my wording.** Your original holding message to Priya isn't in the files.

I haven't saved this to the repo. The gaps to close first are where Sam sees the failed call, how he re-drafts, and who he calls at Marlow IT, because the pilot's embedded support ends tomorrow.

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
