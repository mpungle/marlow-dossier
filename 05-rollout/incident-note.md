# Incident note: Screen did not answer on go-live day

To: Elena Voss (compliance) and Dana Ruiz (head of commercial banking)
Cc: Priya Shah (relationship manager)
From: the FDE on the Marlow pilot

## What happened, and when

On Monday, the Northline Screen lookup first returned no answer at 00:02, after Northline moved its feed to v3 at midnight. All four Screen calls in the 09:04 run timed out, so the drafts showed “review, case: none.” The first successful Kestrel retest was at 11:45, 11 hours and 43 minutes after the first observed failure.

### Timeline (Monday)

- 00:02 First Screen call with no answer, in the overnight batch.
- 09:04 Go-live run drafts four files. Every Screen call times out.
- 09:30 Priya reports that every draft says Screen review.
- 10:35 Found where it fails: the Screen call gets no answer, since midnight.
- 10:37 Triage call: Fix today.
- 10:40 Holding message to Priya.
- 10:52 Messaged Elena with the evidence.
- 10:57 Elena: Northline moved the feed to v3 at midnight on Sunday. She calls Marlow IT.
- 11:27 Marlow IT points the pilot at the v3 feed.
- 11:45 Re-drafted Kestrel.
- 11:53 Re-drafted every file from the outage window (six files).
- 11:56 Re-drafted Kestrel.
- 12:04 Re-drafted every file from the outage window (six files).
- 12:11 Priya confirms the re-drafted queue.

## What we first thought

I think _Screen_(CL-6633)_ is failing, since __CL-6633_, because ___.

## Triage

Fix today. Why: Nothing has reached customer with incorrect data

## Who it affected

Six drafts in Priya’s queue were affected between 00:02 and 09:04. Albury Tooling and Fenmore Dairy were drafted at 00:02. Kestrel Tools, Harbor & Co, Copperline Foods and Ridgeway Print were drafted at 09:04. Priya held the 09:04 Kestrel draft, so the committee did not receive that copy.

## What we did and what happens next

After the Northline feed was restored, I tested Kestrel on its own at 11:45 and got a clear Screen result. I re-drafted all six affected files, and Priya’s queue showed fresh results at 12:04. At 12:09, Priya confirmed Kestrel showed clear and said she was taking it to committee. Harbor & Co and Copperline Foods remain in review under Northline cases NS-4491 and NS-5102. By Tuesday at 12:00, I’ll ask Marlow IT to own a Screen feed check that alerts the desk and pauses draft generation if Northline times out.

## When you will hear from us again

I’ll update Elena and Dana, with Priya copied, by Monday at 15:00 on the committee handoff and who will own the feed check.
