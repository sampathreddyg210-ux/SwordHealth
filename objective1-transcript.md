# Speaking Transcript — Eligibility File Walkthrough

**Format:** scroll-synced. Each block matches a section in the HTML site. Italics are stage directions for you. Bold is what to emphasize when speaking.

**Target time:** about 22 minutes for the walkthrough, leaving 8 minutes for interviewer questions in the 30-minute slot.

**Tone:** conversational, calm, confident. You're not pitching — you're showing them how you work. They are evaluating fit, not enthusiasm.

---

## Open — before scrolling [Title section visible]

> "Thanks for having me. Before I start the walkthrough, one thing about my approach. The case study said the team is grading how well I use AI. So I built this site to make my method visible. For each step you'll see the prompt I gave AI, the answer AI gave back, and where I made a judgment call AI didn't make for me. If at any point you want to go deeper into something, just stop me — I have all the data behind it."

*Pause for one second, then read the headline on screen.*

> "The headline: the file is mostly clean. There are five serious problems, and the most important one isn't a data bug — it's actually a problem with the client's system. We'll get there."

*Scroll to Section 0.*

---

## Section 0 — 60-second summary [≈90 sec]

> "Three things to cover. **One:** the file is mostly clean — 222 of 228 rows have all required fields filled in. But there are issues that should block this file from going to production until they're fixed. Five critical, four medium. **Two:** when I apply the marketing rules — Active only, 18 plus, no duplicate members or emails or addresses — the list drops from 228 rows to 89 contacts. That's a 60 percent drop. If Growth was planning a campaign expecting 228 contacts, they need to know about this before, not after. **Three:** I'd add two more checks the spec doesn't mention. They would have caught the worst problems automatically."

> "Then I'll close with how I think about AI on this kind of work. Let's go to step one."

*Scroll to Section 1.*

---

## Section 1 — Understanding the business first [≈90 sec]

> "I deliberately didn't open the file first. I read the spec, read the job description, and asked myself three questions before writing any AI prompt."

*Walk through the 3 questions on screen, briefly.*

> "**Who actually uses this data after we load it?** Three audiences. The signup system that runs when a member tries to enroll. Marketing and Growth, who use this for outreach. And Customer Success, who own the client relationship and get the call when something looks wrong."

> "**What's the worst that can happen?** This is healthcare data, not a marketing list. Marketing the wrong program to the wrong age group is bad. Mailing to a child is worse. And termed members showing up missing in the file is silent — a single export bug could quietly deny coverage to thousands. Plus this is private health info, so a leak is a HIPAA problem."

> "**What does doing this job well actually mean?** This role is who gets the call when the file silently breaks at 3 AM. So my job isn't 'does this one file pass.' It's 'what would I want to know if this same file shows up next week, and the week after.' That changes what I look for."

*Optional anchor:*
> "If I had opened the file first, AI would have given me technical findings without business meaning. Framing first means every problem I find has a real-world reason behind it."

*Scroll to Section 2.*

---

## Section 2 — First AI question [≈75 sec]

> "First AI question. I want to understand the file first — no problems, no fixes, just facts."

*Read the prompt header, then highlight the constraint that matters most.*

> "Two things in this prompt that matter. One — I tell AI explicitly **don't flag problems yet**. I just want a column profile. Two — I ask for exact numbers in a table I can verify. AI tends to wave its hands with 'most rows look fine.' I shut that down with 'give me exact numbers, I'm going to check them.'"

*Scroll through AI's table.*

> "What I learned without forming opinions yet: this is a family-style file — one row per person, with multiple people sharing each family ID. Member ID is supposed to be unique and isn't. ZIPs have a length problem. Phones have two formats. Gender is unlabeled — I won't assume what 1 and 2 mean. None of that is a finding yet. Those are flags I'll investigate."

*Scroll to Section 3.*

---

## Section 3 — Compare to what we agreed [≈45 sec]

> "Second prompt — same approach. I load the spec into context and ask AI to compare, but as a structured comparison, not a summary."

*Point at AI's output.*

> "Result: 222 rows have all required fields. 6 rows are missing birthdate. That's the only required-field problem. By industry standards, that's a clean file."

*Make the judgment explicit.*

> "What I won't do: include those 6 rows in marketing — can't filter by age without a birthdate. Or use them for signup checks — can't confirm who they are. Suppress and flag back to the client."

*Scroll to Section 4.*

---

## Section 4 — Six focused checks [≈8–9 minutes total — the longest section]

> "This is the section that separates my approach. Most candidates hand AI the file and say 'find the issues.' I go through six specific checks, each with a narrow prompt and constraints. Each one forces AI into one type of inspection. AI doesn't decide what's important — I do. Let me walk through them."

### 4a — Duplicates [≈90 sec — slow down here, this is a key finding]

*Read the prompt, emphasize the structure.*

> "I tell AI to do **two checks separately** — fully duplicate rows AND repeated member IDs. These are different problems. A duplicate row is an export bug. A repeated ID where two different people share it means something else entirely — a totally different fix."

*Scroll to AI's output. Pause.*

> "Five repeated member IDs. **Two are within the same family — likely the same person listed twice — easy to clean up.** **Three are across different families.** That means three pairs where the same member ID belongs to two different people."

*This is your big moment. Slow down.*

> "This is the biggest problem in the whole file. And it's not a data finding — it's a system finding. The client's system isn't actually keeping member IDs unique. If I quietly clean this and load it, the next file will have the same problem — maybe with different IDs, maybe silent. That has to escalate to Customer Success today, not next file. Severity: critical."

> "And to be clear — this is a judgment AI never made. AI just told me which IDs were repeated. I drew the conclusion that the source system has a bigger problem, by noticing the cross-family pattern."

### 4b — Where are the blanks [≈45 sec]

> "Next check: the blank values in non-required fields — email, phone, address. The trick in this prompt: I don't just ask 'how many blanks.' I ask AI whether they group by family. That tells me whether it's random data-entry mistakes or a systematic export problem."

*Scroll. Read the cluster pattern.*

> "Lastname181 family has zero email coverage for any of its 4 members. They're mail-only. That's not a fixable bug — it's a real-world consequence Growth needs to know about."

### 4c — Format consistency [≈45 sec]

> "Three formats checked. Phone: 118 in the parenthesized style, 103 in plain digits — file has two formats, normalize on load. Date of birth: all 222 non-blank dates parse cleanly. ZIP: this is the surprise — 51 rows have only 4 digits instead of 5. That's the next thread."

### 4d — Testing my guess [≈90 sec — second key moment, slow down]

> "I have a guess about the broken ZIPs. I'll ask AI to test it."

*Read the guess from screen.*

> "My guess: leading zeros got stripped. When you open a CSV in Excel, ZIPs starting with 0 get treated as numbers, and the leading 0 disappears. This would only happen for states whose ZIPs start with 0 — Massachusetts, New Hampshire, Vermont, Rhode Island, Maine, New Jersey, Connecticut. If a 4-digit ZIP shows up in, say, Texas — my guess is wrong."

*Scroll. AI confirms.*

> "All 51 broken ZIPs are in those 7 Northeast states. Zero in any other state. My guess is confirmed."

*Now the judgment.*

> "But here's the more interesting finding. The fix is mechanical — add the zero back. The interesting finding is that **100 percent of rows from those states are broken**. Not most — all. That tells me this is systematic, not a one-off. The client's export breaks every weekly file the same way. So the right escalation isn't 'fix these 51 rows.' It's 'tell the client your export is converting ZIPs to numbers — please send the ZIP as text.' Otherwise we keep doing this every week."

### 4e — Sanity checks [≈90 sec]

> "Three rules I'd expect to be true but the spec doesn't enforce. First — children should be under 26 by typical dependent rules. Second — if the employee is inactive, the dependents shouldn't be active. Third — every dependent should have an employee in their family."

*Scroll through the three findings.*

> "Three things. **One:** in this file, 'Child' doesn't actually mean young — 55 of 71 children are 18 or older, 38 are 26 or older. So I cannot use the relationship column as an age signal. I have to calculate age from the birthdate, every time. **Two:** one family — Lastname182 — has an inactive employee with three active dependents. That's a policy question, not a data fix. I'd ask Customer Success: if the employee is termed, are the dependents still covered? Most plans say no. I'd suppress the whole family until they answer. **Three:** zero orphan dependents — family connections are reliable. That gives me confidence the family ID column works correctly."

### 4f — Privacy check [≈30 sec]

> "Last prompt: privacy check. AI can't validate HIPAA compliance, but it can spot leak shapes — like SSN-shaped strings in the wrong column, or free-text fields with medical notes. In this synthetic test file, nothing flagged. But I'd note: in a real file, the address line 2 — apartment fields — can carry leaked notes. I've seen real cases. That's a human-review check, not an AI one."

*Scroll to Section 5.*

---

## Section 5 — The numbers, with confidence [≈75 sec — slow down for the confidence column]

> "Here's the table they asked for. I added one column they didn't ask for — confidence."

*Scroll through. Pause on the medium-confidence rows.*

> "228 rows total. 223 unique member IDs — but I marked that medium confidence, because three of those repeats are different people, so we technically have 226 actual people across 223 IDs. Grand total adds up — 94 employees plus 134 dependents equals 228. Clean reconciliation."

*Make the meta-point.*

> "The Confidence column is mine, not AI's. AI gave me numbers. I marked which ones I'd defend with full confidence and which I'd hedge. The medium-confidence rows are exactly where the next interview question should come — and I'd want it to."

*Pause and invite questions if conversation has been one-way too long. Otherwise scroll to Section 6.*

---

## Section 6 — Problems found [≈90 sec]

> "Nine problems, ranked. Two critical, three high, three medium, one low. Let me walk through the top two."

*Read the first row.*

> "Critical, number one: three cases of two different people sharing one member ID. My decision — leave those rows out of this load. Tell Customer Success today, not next file."

*Read the second.*

> "Critical, number two: the broken ZIPs. Easy fix on our side, but escalate the client's export to fix the root cause."

> "I won't read all nine — they're on screen. The pattern: each problem has a **decision**, not just a flag. That's the difference between QA and Data Operations. QA says 'something's wrong.' Ops says 'here's what we're doing about it.'"

*Scroll to Section 7.*

---

## Section 7 — Why these matter [≈2 minutes — second-biggest moment]

> "This is the section I most want you to read. AI didn't tell me any of this. I figured it out."

*Read through the three callouts at conversation pace, not reading-aloud pace. Pause between them.*

**[Callout 1 — Shared IDs as patient safety]**
> "If I quietly load the three problem rows, three different people end up sharing IDs with someone else. They could end up getting medical care under the wrong person's record. In healthcare, that's not a data problem — it's a patient safety problem. The fix isn't to dedupe. The fix is to stop those three rows from loading and require new IDs from the client."

**[Callout 2 — ZIPs as service inequity]**
> "The seven affected states are the seven Northeast states with the highest mail return rates. Mail that doesn't arrive doesn't just inconvenience members — it delays signup, pushes back when their care can start, and makes Sword look bad. A boring report says '51 ZIPs are wrong.' A useful report says: 'Until the client fixes their export, every member in 7 Northeast states will get their welcome packet about 5 days later than everyone else.' That's the report Customer Success can actually use to push the client."

**[Callout 3 — Marketing volume drop as stakeholder management]**
> "228 rows in. 89 contacts out. 60 percent drop. If Growth was planning at 228, that conversation needs to happen *before* they plan, not after. And the right meeting isn't 'sorry, smaller list.' It's a 15-minute walkthrough with Growth on how we could grow it back: ask the client for the 6 missing birthdates — gets us 6 more. Use better email logic at the household level — gets us about 30 more. Reach dependents through a separate campaign with separate consent."

*Pause.*

> "These aren't AI findings. They're judgment calls. AI made the inspection faster. The judgment is what makes the inspection useful."

*Scroll to Section 8.*

---

## Section 8 — Marketing list decisions [≈75 sec]

> "The mechanical rules — Active only, 18+, no duplicate members or emails or addresses — are the easy part. The judgment is in four edge cases."

*Walk through the table briefly.*

> "Multiple family members share an email — keep the employee, drop spouse and kids. The employee is the one who signed up for the benefit. Reaching out to dependents on their personal channel is a separate campaign."

> "Family with mixed status — drop the whole family until Customer Success answers. When the rule isn't clear, drop and ask — never market to people who might not be covered."

> "Missing birthdate — drop. Can't check the 18+ rule without it. Small loss vs the risk of mailing to a child."

> "Rows with shared IDs — drop. Can't trust which person is which. Could be a privacy issue."

> "Final list: 89 rows."

*Scroll to Section 9.*

---

## Section 9 — For the long run [≈90 sec]

> "If I were running this in production, here's what I'd add."

*Hard-fail rules:*
> "Four hard-fail rules the spec doesn't capture: member ID must be unique, ZIP must be 5 digits after we add the leading zero, family-status consistency, and always calculate age from birthdate instead of trusting the relationship column."

*Monitoring:*
> "Five things I'd alert on as recurring data: row-count change over 5%, net additions versus net drops — because terminations are silent otherwise — address-change rate, new state codes appearing because that's a Growth signal, and ZIP padding rate — to track whether the client ever fixes their export."

*Privacy:*
> "Briefly — real patient data never leaves my laptop. The prompts you saw above describe shape, not values. Any sample I shared was made up. Logs and notebooks get cleaned before tickets."

*[Optional — if you have time and want the wow line.]*

> "And the one I'd want to make a meeting about: this file is telling me a story about the client's system. The broken ZIPs mean an Excel intermediate. The shared member IDs mean their member ID isn't actually a database key. The mixed phone formats mean the data comes from multiple places. That's the conversation for week two — not 'your file has bugs' but 'here's what your file is telling me about your pipeline, let's fix the parts that affect every future load.'"

*Scroll to Section 10.*

---

## Section 10 — How I use AI [≈60 sec — your closing]

> "Last thing. The thesis."

*Read the pull-quote slowly, line by line.*

> "AI is a smart helper on my team. I tell it where to look. I check what it gives me back. The judgment is always mine."

*Then unpack briefly.*

> "Six things, quickly. I framed the business *before* any prompt. Every prompt has a shape — 'just describe, don't interpret,' 'test this guess,' 'give me exact numbers.' I checked AI's work — I read the shared-ID rows myself, I confirmed the ZIP guess by counting. I overrode AI — AI didn't flag the 'Child equals adult' issue on its own; I made that call. The judgment was always mine: severity, decisions, what to escalate, what to suppress. And I never paste real patient data."

> "That's how I'd want to work on the Data Operations team. AI makes the routine inspection faster, so my own attention can go where it actually matters: judgment, escalation, and what to tell the client. I'd love to do that work for Sword. Happy to take any questions."

*Stop. Let the silence sit. Don't fill it.*

---

## Likely interviewer questions + prepared answers

### "How would you have caught the shared member IDs without AI?"
> "Two ways. First — the hard-fail rule I described would catch any non-unique member ID at intake automatically. Second — even without AI, a one-line group-by query in SQL or Excel would show the same five repeated IDs. AI made the inspection faster, but the find isn't AI-dependent. What AI did make easier was telling me, in one pass, which repeats were within the same family versus different families — that's the part that shaped my judgment."

### "What if the client says 'we recycle member IDs after termination — that's intentional'?"
> "Then we ask two follow-up questions. First — is there a termination date column we should be loading? Because if so, member ID plus an active flag becomes the effective unique key. Second — what's the lookback window? If a member is terminated today and a new person gets that ID six months later, we need to make sure we don't mix up their care histories in our system. That's a system design conversation, not a file fix."

### "Walk me through how you decided 'keep employee, drop dependents' for the email collapse."
> "Three reasons. One — the employee is the one who signed up for the benefit; they're the consenting party. Two — reaching out to dependents on the same email is a different kind of campaign anyway, with different messaging. Three — if both the employee and spouse get the same email and the spouse signs up, attribution gets murky. Keeping just the employee keeps the funnel clean. I'd flag this decision to Growth so they can override it if a particular campaign — like a women's health campaign aimed at spouses — needs different rules."

### "You showed a confidence column — give me an example of a low-confidence answer you'd flag."
> "If I'd been asked to predict how many of these members will actually sign up, I'd mark that low confidence. The eligibility file tells me who *can* sign up, not who *will*. Predicting signup needs historical data — past activation rates, time to enroll by tenure, and so on — that this file doesn't have. I'd want to see the previous month's eligibility plus the actual signups to model that, and I'd hedge the prediction until I had two or three months of history."

### "What did AI miss that you wish it had caught?"
> "Honest answer — AI did flag the inactive-employee-with-active-dependents family, but it framed it as a data inconsistency to clean up. It missed that this is a *policy* question, not a data bug. I overrode it. That's the kind of contextual judgment AI struggles with — knowing when 'data looks wrong' is actually 'data is correct, but the business rule is unclear.' That's exactly where I want a human in the loop."

### "What would you do differently in Part 2 with the new dataset?"
> "Same approach, faster pace. The hypothesis-style prompts in section 4d are the move I'd lean on most — when I can name a specific failure pattern and ask AI to validate it, I get clean answers in seconds. The new dataset will surface different patterns, but the playbook is the same: business framing, structural profile, spec versus reality, then the focused checks, then judgment. I'll talk through every step out loud."

### "How do you keep private patient data out of AI prompts in practice?"
> "Three habits. One — work in a local notebook, never paste rows into a chat tool. Two — when I do need AI to help with a specific case, I describe the column shape and pattern, not the actual values. Three — if I have to share an example to debug a parser, I scrub the identifying fields first. For Sword specifically, I'd want to confirm whether the AI tool we use is on a Business Associate Agreement — that determines what kinds of prompts are even on the table."

---

## Delivery notes

- **Open with eye contact, not the screen.** The first 30 seconds are about you, not the document.
- **Slow down at the four bolded "key moments"** — exec summary, shared-ID reveal, ZIP guess, downstream-impact callouts. Those are what they remember.
- **Don't read the screen verbatim.** They can read. You're narrating.
- **Pause at section breaks.** Let them ask questions. If they don't, keep moving — you have a budget.
- **End on the silence after the closing line.** Don't apologize, don't add. The last words should be "happy to take any questions."
- **If they push back on something, say "good push — let me think about that for a second"** before answering. Demonstrating thought is better than demonstrating speed.
