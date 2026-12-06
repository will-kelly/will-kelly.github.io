---
title: "Five Claude builds"
description: "Five Claude plugins, pipelines, and skills I built, with what each one does, the proof behind it, and where the evidence stops."
---

Five builds show how I work with Claude: three pipelines that refuse to draft before the evidence exists, one docs workflow built on the same rule, and the harness that tests whether any of it works.

Every entry follows the same order: what it is, the problem it fixes, how it works, the proof, and the evidence boundary. A build that names its own limits is easier to trust than one that doesn't.

## 1. Content Co-producer

**Type:** Claude plugin (7 skills, 2 reviewer agents, 6 canon files)\
**Status:** In daily use, v0.1.0, private

Content Co-producer is the pipeline I write with. It takes a signal, a link, or a rough idea and moves it through five gated stages to a publish package for LinkedIn, Substack, or Medium.

**The problem.** A model that drafts a piece and then reviews it is grading its own homework. It defends the reasoning it just produced, so unsupported claims and AI tells survive the edit.

**How it works**

1. **Intake** locks a brief and checks the idea against my Notion publication queue for overlap.
2. **Claims ledger** sorts every claim into five types before a word of the draft exists. Facts and figures carry a confidence tier: VERIFIED, CORROBORATED, or SIGNAL.
3. **Draft** writes from the locked brief and ledger, with every placeholder left visible.
4. **Blind review** runs two reviewers in fresh contexts. The claims auditor sees the draft, the ledger, and the claims policy. The voice auditor sees the draft and the voice rules. Neither sees the drafting conversation or the other's output.
5. **Package** builds headlines, hooks, metadata, and a schedule, then pushes to Notion, Google Calendar, and Todoist.

A weekly signal sweep sits in front of all five. It scores raw ideas for fit, freshness, overlap risk, and whether I have a first-hand anchor.

**Design calls**

- A SIGNAL-tier claim can't appear as a flat statement in published copy. It gets softened or it gets my recorded sign-off.
- The review uses three verdicts: SUPPORTED, UNSUPPORTED, and UNVERIFIED. Unverified isn't refuted, and it never counts as a pass.
- Three hard gates stop even a no-stops demo run. The ledger can't lock without an original framework. Review can't pass with an unfixed UNSUPPORTED claim. Review can't pass on a Heavy AI-fingerprint verdict after two fix loops.
- Placeholders are never quietly removed. Each one gets filled or lands in the package's open items.

**Proof.** The plugin runs my own publishing. Its claims auditor is one of the two components the skill regression harness (entry 4) tests every week.

**Evidence boundary:** It's a single-author system. Nothing here shows how the gates hold with several writers and shared state.

**Lineage.** It consolidates my earlier Claude Projects: Throughline v1 and v2, Proofed, Plainscript, CopyDesk, and Script Desk.

## 2. Receipts first

**Type:** Public repo and Claude plugin (8 skills, 2 reviewer agents, 2 Python scripts, CI)\
**Status:** Public, MIT license. [View the repo](https://github.com/will-kelly/receipts-first).

Receipts first is a content pipeline with one rule: no draft exists until its claims ledger does.

**The problem.** Most AI-assisted content pipelines draft first and source later. The prose arrives fluent and confident, and then someone goes looking for evidence to prop it up. By then the prose has already decided what gets sourced.

**How it works.** Seven stages run in order: signal, thesis, claims ledger, draft, blind review, package, and loop. Every stage before the last is a kill gate, and a piece that can't pass gets killed and logged.

- **The ledger is a markdown table**, one claim per row. Claims come in four types: anchor (first-hand), fact, observation, and apparatus (the piece's own framework). Facts carry a tier and a source.
- **The draft cites the ledger.** Each claim carries a marker like `[c:C4]` that points to its row. The markers come out at the package stage.
- **Every published piece ships with its receipts.** A short block shows the reader which claims are first-hand, which are sourced, and which are my opinion.
- **A script holds the line in CI.** `check_ledger.py` fails a piece on six conditions, including a draft with no ledger, a ledger with no first-hand anchor, and a draft committed before its ledger.
- **A second script reports the kill rate** by gate. A gate that never kills anything isn't doing work, and the report names it.

**Proof.** The README ships its own 12-row claims ledger. The CI workflow fails the build if the no-ledger example ever passes. Anyone can clone the repo and watch the check fail in one command, with no install and no API key.

**Evidence boundary:** The kill-rate figures in the README come from sample data. The repo's own kill log is empty, so no real piece has run through all seven gates in public. The script also can't judge whether a source supports its claim. That job belongs to the claims reviewer, and the README says so.

A pipeline that never rejects anything is a conveyor belt.

## 3. RevOps policy pipeline

**Type:** Claude plugin (7 skills, 3 reviewer agents, 1 lint script)\
**Status:** Public, MIT license. [View the repo](https://github.com/will-kelly/RevOps-policy-pipeline).

The RevOps policy pipeline plans, writes, reviews, and governs revenue operations policies: discount approval, lead routing, rules of engagement, territory rules, forecast definitions, and renewal ownership.

**The problem.** RevOps policies don't fail because they're badly written. They fail because the rules were never decided, the document and the system config disagree, and nobody counts the exceptions. A general-purpose writing workflow makes that worse. It takes a half-decided rule and returns confident prose.

**How it works**

1. **Plan** turns a request into a brief with a decision owner and a list of policies it might collide with. It stops if the decision owner also maintains the document.
2. **Rules** writes every rule as one if-then row in a ledger. Each row is marked DECIDED, ASSUMED, or OPEN. Any OPEN rule stops the stage.
3. **Draft** renders the ledger as a policy a rep can use mid-deal, with a decision table up top and a ledger ID on every rule.
4. **Review** sends the draft to three reviewers in fresh contexts.
5. **Publish** sets an effective date, an in-flight rule, and a comms package. It blocks a retroactive date or a system rule that isn't live yet.

A **govern** skill and a lint script run after publication. They sweep the register monthly, map business events to the policies they should reopen, and count exceptions.

**Design calls**

- **Three states for enforcement.** A rule the system blocks, a rule a person checks, and a rule nobody checks are different things. The published policy says "nobody checks this today" when that's true.
- **A loophole tester.** One reviewer gets the draft and nothing else. Its job is to follow every word while defeating the point.
- **NEEDS DECISION is a verdict.** Many findings can't be fixed by rewriting. The review sends those to a named role as one-line questions.
- **Exceptions are data.** When a policy crosses its exception threshold in a quarter, the lint flags it and names the rule drawing the exceptions.

**Proof.** The repo ships a sample workspace for a fictional company with three policies. One lint command surfaces a crossed exception threshold and a review that's 120 days overdue. A third policy shows a blocked review, where the collision checker catches a lead routing draft that contradicts the active account ownership policy.

**Evidence boundary:** The sample files were written by hand to show each stage's output. They aren't recorded runs. The plugin doesn't connect to a CRM or CPQ system, so the drift check works from a config export.

The same ledger-first structure that governs my content also governs a document type where a wrong sentence costs a rep commission.

## 4. Skill regression harness

**Type:** Scheduled Claude task, Python scorer, and Notion log\
**Status:** Running weekly since November 29, 2026, private

The skill regression harness answers "how do you know it works?" with numbers. Every Monday it feeds fixed test inputs through two of my skills, scores the output, and logs pass rates to Notion.

**The problem.** A Claude skill is a prompt file, and prompt files drift. Someone edits a rule, the output changes, and nobody notices until a bad draft ships.

**How it works**

- **A fixed test set:** 10 fixtures and 147 checks. Six drafts go through my voice-editor skill (96 checks). Four draft-and-ledger pairs go through the Content Co-producer claims auditor (51 checks).
- **Blind runs.** Each fixture goes to a fresh subagent that never sees the checks.
- **No model grades anything.** A Python script scores with string, regex, and count tests, so the same output always gets the same score.
- **A fingerprint per run.** Each Notion row records the skill file's fingerprint, so a changed pass rate traces back to a changed skill.

**Proof**

| Run date | Skill | Pass rate | Checks passed | Fixtures fully passed |
| --- | --- | --- | --- | --- |
| Nov 30, 2026 | voice-editor | 96.9% | 93 of 96 | 4 of 6 |
| Nov 30, 2026 | claims-auditor | 100% | 51 of 51 | 4 of 4 |
| Nov 29, 2026 | voice-editor | 97.9% | 94 of 96 | 5 of 6 |
| Nov 29, 2026 | claims-auditor | 100% | 51 of 51 | 4 of 4 |

The harness caught the same two vendor phrases surviving the voice edit in both runs. Building it also exposed a scoring bug, where a missing output counted as one failed check instead of all of them. That's fixed in v1.1.

**Evidence boundary:** Two runs don't make a rate. The fixtures are synthetic, and the claims auditor's 100% is weak evidence because the seeded defects are obvious ones. The two repeat voice misses may also reflect a check that's stricter than the skill's own rule.

**Spin-off.** Regression Desk is a portable version: one Python file, a CSV log, and no Notion dependency.

## 5. Paper trail

**Type:** Claude plugin (6 stage skills, 3 reviewer agents, 4 check scripts)\
**Status:** Built December 2026 and packaged. Not yet released. Paper trail is a working name.

Paper trail is a six-stage documentation pipeline for product teams. One rule holds it together: no draft exists until its source ledger locks, and no page ships without a paper trail.

**The problem.** Product docs rot because nothing ties a page to the code, spec, or config it describes. A page has no owner, no verified date, and no signal when its source changes. AI drafting speeds up the writing and does nothing about the rot.

**How it works**

1. **Intake** locks a brief with one reader, one task, one doc type, and a named owner. It checks for pages that already cover the topic.
2. **Source ledger** types and tiers every claim. Commands, values, and limits must be verified against code, spec, config, or command output before they publish.
3. **Draft** puts a ledger marker on every numbered step. A script fails any step without one.
4. **Blind review** runs three fresh-context reviewers: accuracy, a cold read as the target reader, and style. It's capped at three rounds.
5. **Publish** writes the page, a changelog entry, and pull request text. The page's front matter is the register, with owner, last-verified date, review-by date, and watched source files.
6. **Decay sweep** flags pages that are overdue, ownerless, missing metadata, or whose sources changed since they were last verified.

**Design calls**

- **The register is the front matter.** There's no separate inventory to drift out of date.
- **Reviewers get narrow inputs on purpose.** The cold reader never sees the ledger. The style reviewer never sees the brief.
- **Claude stops at every human gate.** Only a named human can override a failed check, and overrides expire.
- **Unsourced claims get cut and counted.** The example cut one claim of eight, "Rotation takes effect in under a second," because nobody could point to a measurement.

**Proof.** The four check scripts pass their 38 tests and the plugin validates. Delete one ledger marker from the example draft and the check fails with a one-line error naming the step.

**Evidence boundary:** No full run has happened on real docs. The example product, Kestrel, is fictional, and the reviewer rows in its review record are illustrative. The three reviewer agents are validated for structure only.

It takes the ledger-first rule from content marketing into the docs lifecycle a product team runs.

[See more work on GitHub](https://github.com/will-kelly).
