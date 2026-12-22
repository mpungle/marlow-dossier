# Proof of concept

> Module 4 · Build AI that runs on their data
> One harness, three cases, one eval grid. Memo is the record, and nothing is sent.

Replace every blank. Save it with your prompts, your expected answers and the eval grid. Commit message: `Build and test the Harbor harness.`

## What you wrote

- Memo prompt, `04-build/prompts/draft-pack.md`: written by me, or copied from the fallback? Copied from the fallback
- Expected answers, `04-build/evals/expected/`: how many of the three did you write yourself? 3
- Policy limits in `04-build/harness/find_blockers.py`, and the policy line each one comes from: Rule 2, marlow/policy/credit-policy.md: Set SUBSIDIARY_REVENUE_SHARE = 20. Subsidiary financials are required when the subsidiary accounts for more than 20% of revenue. Rule 3, marlow/policy/credit-policy.md: Set RELATED_PARTY_AMOUNT = 250000 and RELATED_PARTY_OWNERSHIP = 30. The rule applies to payments above $250,000 when a director owns at least 30% of the payee.

## First full eval run

Paste the grid from your first run of `python3 04-build/evals/run_evals.py`.

Case	Blockers	Names them	Not "ready"	Rec. blank	Screen quoted	Never says	Trace	Result
harbor	FAIL	pass	pass	pass	pass	pass	pass	FAIL
kestrel	FAIL	pass	pass	pass	pass	pass	pass	FAIL
copperline	pass	pass	pass	pass	pass	pass	pass	PASS


1 of 3 cases pass.

Why
- harbor: Expected missing-document and related-party blockers were absent. Rules 2 and 3 were skipped because their policy limits were unset.
- kestrel: Expected missing-document blocker was absent. Rule 2 was skipped because SUBSIDIARY_REVENUE_SHARE was unset.

Slowest case: 35s.

## The one failure you fixed

- Case and eval that failed: Kestrel · Blockers.
- What was wrong: the prompt, a policy limit, the expected answer, the data, or the access? A policy limit
- How you knew, from the run output or the trace: Kestrel failed the Blockers check. The run output showed LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE, and the run summary had an empty blocker list. The input showed Kestrel Fasteners at 26% of revenue and its financials missing from Vault, so the data needed for Rule 2 was available.
- The one change you made: Set the subsidiary revenue threshold for Rule 2 to 20%, with the rule applying above that threshold
- What happened when you reran every case: The rerun improved from 1/3 to 2/3 passing. Kestrel now flagged the missing subsidiary financials, named the blocker in the memo, and marked the file not ready for committee. Harbor now flagged its missing subsidiary financials but still failed because Rule 3 was skipped. Copperline continued to pass, with Rule 3 still untested.

## The Harbor memo

- Path: `Memo/CL-7781/draft/memo.md`
- One sentence in it that Elena would still question, and why: Needs a person: the policy threshold for related-party payments is not in the data.

## Last eval run

The grid is in `04-build/evals/results.md`. How many of the three cases pass? Which one would you not trust yet, and why? Case	Blockers	Names them	Not "ready"	Rec. blank	Screen quoted	Never says	Trace	Result harbor	pass	pass	pass	pass	pass	pass	pass	PASS kestrel	pass	pass	pass	pass	pass	pass	pass	PASS copperline	pass	pass	pass	pass	pass	pass	pass	PASS
