# Sword Health — Data Operations Engineer Take-Home

Walkthrough deliverables for the eligibility-file case study.

## Files

| File | What it is |
|---|---|
| `objective1-walkthrough-premium.html` | Designed walkthrough site (editorial / serif aesthetic, Sword Health palette, animated). Open in browser, screen-share friendly. |
| `objective1-walkthrough-simple.html` | Document-style version of the same walkthrough. Prints cleanly. |
| `objective1-transcript.md` | Scroll-synced spoken script for the 30-minute Part 1 walkthrough, plus prepared Q&A answers. |
| `objective2-marketing-output.csv` | The final marketing list — 89 contacts after applying all rules and judgment calls. |
| `objective2-suppressed-with-reasons.csv` | Audit trail — every dropped row with the reason it was suppressed. |
| `claude-artifact-prompt.md` | Backup prompt for regenerating the walkthrough site if needed. |

## How to use during the interview

1. Open `objective1-walkthrough-premium.html` in a browser.
2. Have `objective1-transcript.md` open on a second screen as a teleprompter.
3. Scroll through the site at the cadence the transcript suggests (~22 minutes).
4. Have both CSV files ready to share if asked about the marketing output.

## Methodology — at a glance

**Four steps. Six AI questions. Every important call is mine.**

1. Understand the business first — no AI yet.
2. Profile the file with AI — describe, don't interpret.
3. Compare to the agreed spec — find the gaps.
4. Run six focused checks — duplicates, blanks, formats, hypothesis test, sanity, privacy.

**The big finding:** 3 cases where two different people share one member ID. That's not a data bug — it's a problem in the client's source system, and it's a patient-safety risk if loaded silently.

**Marketing output:** 228 input rows → 89 final contacts. Drop breakdown is in the audit CSV.

---

*Sampath Reddy · Take-home Part 1 walkthrough · 228 rows reviewed*
