# Backup Prompt — Regenerate the Walkthrough Site as a Claude Artifact

If you ever want to regenerate, restyle, or extend the walkthrough HTML, paste the prompt below into a fresh Claude conversation at claude.ai. Claude will produce a single-file HTML artifact in the side panel.

You can edit it visually by asking Claude to change colors, layout, or copy. The artifact is interactive — share-able via Claude's "publish artifact" flow if you want a hosted version of it.

---

## How to use

1. Open https://claude.ai (use Sonnet or Opus).
2. Start a new conversation.
3. Paste the entire prompt block below — exactly as written.
4. Claude will create an HTML artifact. Iterate by saying things like *"make the accent color a deep green"* or *"add a section between 4 and 5 about cost impact."*

If you want it to bake in different numbers (e.g., for a second dataset), edit the **"Real numbers from the analysis"** section before pasting.

---

## The prompt

```
You are a senior front-end designer building an interview deliverable for me.

Build a single-file HTML page that walks an interviewer through how I QA'd a healthcare eligibility CSV file using AI. The audience is the Data Operations Engineer hiring panel at Sword Health (Customer Success, Data Engineering, Growth team members will be present). The thesis I want to land is: "AI inspects, I judge."

CONSTRAINTS
- Single self-contained .html file. CSS inline. No JS dependencies. No external fonts, images, or webfonts. Works offline, opens in any browser.
- Editorial, calm style. Narrow column (~720px max width), generous whitespace. Two accent colors only. No gradients, no animations, no slide-deck vibe.
- Body in a clean system sans-serif. Code/prompts in monospace.
- Three visual zones must be clearly distinguishable on every QA section:
  1. MY PROMPT — boxed, monospace, neutral gray background, labeled "MY PROMPT TO AI"
  2. AI'S OUTPUT — soft cream background, labeled "AI'S RESPONSE (excerpt)"
  3. MY JUDGMENT — distinct accent (deep blue), labeled "MY JUDGMENT (not from AI)"
- Severity badges (CRITICAL / HIGH / MEDIUM / LOW) on issue tables, color-coded.
- Each H2 section starts with a kicker line so it scans at a glance.

INFORMATION ARCHITECTURE (in scroll order)
0. Title + thesis pull-quote ("AI inspects. I judge. The interesting work is the judgment.")
1. 60-second exec summary — three bullets: file mostly meets spec, marketing output drops 60%, two pre-ingest validations recommended
2. Section 1 — Understanding the business BEFORE opening the file. Three questions: who consumes the data, what's the worst that can happen, what does "good" look like in this role
3. Section 2 — Discovery prompt. Show the prompt that asks AI to profile the columns WITHOUT flagging issues. Show AI's table response. End with a "judgment" callout listing what was learned.
4. Section 3 — Spec-vs-reality prompt. Compare required fields against the file. Show AI's missing-pattern table. End with judgment.
5. Section 4 — DIRECTED QA PROMPTS. This is the longest and most important section. Six sub-sections, each with prompt + AI response + judgment:
   4a. Duplicate detection — distinguish duplicate rows from primary-key collisions
   4b. Null analysis — group by family clusters
   4c. Format consistency — phone, DOB, ZIP
   4d. Hypothesis-driven inspection — leading-zero ZIP truncation in Northeast states
   4e. Cross-field integrity — CH=adult dependent, inactive EM with active deps, orphan dependents
   4f. PHI/privacy scan
6. Section 5 — QA Totals table. Spec-required metrics PLUS a confidence column.
7. Section 6 — Issues catalog table. Severity, issue, decision.
8. Section 7 — Downstream impact. Three judgment callouts with the explicit framing "AI didn't tell me this — I derived it."
9. Section 8 — Marketing output decisions. Edge-case decisions table.
10. Section 9 — Beyond the spec. Pre-ingest validations, monitoring spec, PHI handling, reverse-engineered insight about the client's source system.
11. Section 10 — How I used AI. Closing pull-quote and methodology bullets.
12. Footer with name and document description.

REAL NUMBERS FROM THE ANALYSIS (use these verbatim)

File: 228 data rows, 14 columns
Unique mem_ids: 223 (5 collisions: 2 same-family duplicates, 3 cross-family PK violations)
  - Same-family dups: rows 105/106 (mem_id 0014201), rows 123/124 (mem_id 0014801)
  - Cross-family PK violations: rows 46/227 (mem_id 0011900), rows 151/179 (mem_id 0015900), rows 206/209 (mem_id 0018400)

Required-field nulls: only DOB has nulls (6 rows: 14, 65, 70, 145, 155, 186)

Optional-field nulls:
  - email: 10 nulls (clusters: family 0018100 = 4 rows, family 0013000 = 2 rows; scattered: 9, 18, 19, 20)
  - phone: 7 nulls (rows 81, 82, 128, 129, 157, 168, 190)
  - address: 0 nulls

Format inconsistency:
  - Phone: 118 parenthesized "(NNN) NNN-NNNN", 103 digit-only "NNNNNNNNNN"
  - DOB: all 222 non-null values parse cleanly as M/D/YYYY
  - ZIP: 177 5-digit, 51 4-digit (leading-zero stripped)

ZIPs <5 digits by state (51 rows total): MA=13, NH=12, ME=9, CT=7, VT=4, RI=4, NJ=2.
100% of rows from these 7 states are corrupted. Zero false positives in non-leading-zero states.

Cross-field findings:
  - CH (children) with computed age >= 18: 55 of 71 CH rows. >= 26: 38 rows.
  - Inactive EM with Active dependents: 1 family (emp_id 0018200, EM at row 198 Inactive; deps at 199/200/201 Active)
  - Orphan dependents (SP/CH without an EM in same emp_id): 0

QA totals:
  # Rows: 228
  # Unique Members (by mem_id): 223 (medium confidence — 3 PK collisions mean 226 actual people across 223 IDs)
  # Unique Emails: 92 (excludes 10 nulls, lowercased)
  # Unique Phones: 89 (digit-normalized)
  # Unique Addresses: 94 (medium confidence — no apt/unit field)
  # mbrs 18+: 207
  # mbrs 13–17: 5
  # mbrs 0–12: 10
  # Employee (EM): 94
  # Dependents (SP+CH): 134
  # Marketing output (Active + 18+ + dedup on mem_id/email/address): 92

Today's date for age computation: 2026-05-02

CONTENT STYLE
- Prose: confident, plain. No marketing voice. No exclamation points. No emoji.
- Prompts shown to interviewer should look like real prompts I'd write — multi-line, with constraints, with output-shape directives.
- Every "judgment" callout is something a senior data ops engineer would say, not something AI summarized.

DELIVERABLE
Output the complete HTML file as a single artifact. I will copy it locally.
```

---

## Customizing for Part 2 (live dataset)

If you want to use the same template for the Part 2 dataset during the live walkthrough, you can ask Claude in a new conversation:

> "I have an HTML walkthrough template for an eligibility-file QA. I'm going to paste the file. I'll then share a new dataset. Update the template with the real numbers from the new dataset, keeping the same structure and visual design. Don't change the methodology sections (1, 4f, 9, 10) — only update findings, totals, and judgments."

Then paste your existing HTML and the new findings. Claude will produce an updated artifact you can reuse.

---

## Tips

- **Edit copy, not structure.** The information architecture is load-bearing. Rearranging sections will break the flow of the transcript.
- **If the interviewer asks you to share the file**, you can offer to email it after — the HTML is portfolio-quality.
- **For follow-up rounds**, you can ask Claude to add a Part 2 section that documents the live walkthrough findings — this becomes a complete case-study artifact you can show in future interviews.
