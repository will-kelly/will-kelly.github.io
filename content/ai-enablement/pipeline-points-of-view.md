---
title: "How I think about AI content pipelines"
description: "The positions I hold on AI content pipelines and the design rules I build from: ledger before draft, blind review, named human gates, and scripts that hold the veto."
---

I've built a run of content pipelines in Claude, some for my own publishing and some as public work samples. They keep arriving at the same shape. This page states the positions behind that shape and the rules I build from.

## What I believe

### The model is the easy part

Teams keep upgrading models and prompt libraries, and production stays slow. Pipelines fail on governance: which sources count, where the task's edges are, who decides at each gate, and whether anyone measures the work.

That's the argument behind my All Day AI talk, "Fear, loathing, and AI pipelines."

### AI content is an operations problem

A content pipeline isn't a prompt. The prompt is the smallest part of the system, and much of the prompt industry sells it as the whole thing.

Intake, sourcing, voice standards, review, and measurement do the work.

### Fear and loathing are different problems

Fear is what teams dread: a model summarizing a retired document with total confidence, a claim nobody can trace, something ungoverned reaching a customer or a regulator.

Loathing is what they already hate: approval as a queue, drafts in one tool and sign-off in another, everyone rereading everything because no gate says what's been checked.

Canonical sources and bounded tasks answer the fear. Named decision points and measurement answer the loathing.

### Documentation debt is the AI readiness problem

A copilot answers from the content it's given. When that content is stale, contradictory, or ownerless, the rollout stalls, and a better model won't rescue it.

My [Retrieval-Ready Enterprise](/frameworks/retrieval-ready-enterprise/) framework covers the cleanup.

### Hold drafts to an authorship standard

I don't use AI detectors as quality control, and I don't run humanizer passes. A detector score tells me nothing about whether a reader will trust the piece.

The standard I hold a draft to is authorship: first-hand evidence, specific claims, and one original framework, distinction, or test per piece.

### Measure the pipeline, not the model

I track five numbers: turnaround time, approval latency, revision count, reuse rate, and retrieval success.

Output counts only tell you content is piling up. [Thoughtful Velocity](/frameworks/thoughtful-velocity/) is the longer version of this argument.

### Voice is a spec

"Sounds like us" can't be reviewed. A locked voice config and a list of AI fingerprints can.

## How I build

- **Ledger before draft.** No draft exists until its claims ledger locks. Every fact carries a tier: verified, corroborated, or signal.
- **Gaps stay visible.** A missing source becomes a placeholder in the draft. It never becomes an invented detail.
- **Kill gate first.** Ideas die early, while killing them is cheap, and I track the kill rate. A pipeline that never rejects anything is a conveyor belt.
- **Claim ceiling.** Intake decides whether a piece rests on one anecdote or a recurring pattern. Nothing downstream gets to inflate it.
- **Separation by construction.** Reviewers run in fresh contexts and get file paths, never summaries. One checks claims and another checks voice. Neither sees the drafting conversation.
- **Diagnose before rewriting.** Every change traces to a finding, and delete is a valid treatment.
- **Fix versus needs decision.** Some findings are writing problems. Others are gaps only a person with authority can close, and no rewrite fixes those.
- **Named human gates.** Each gate has one owner. Overrides get logged and they expire. Review loops stop after two or three rounds.
- **Scripts hold the veto.** Deterministic checks run in CI, and a regression harness scores my skills on fixed inputs. No model grades a model.
- **Files are the state.** The pipeline reads a piece's stage from what's on disk, never from the conversation.
- **Rebuild per channel.** Each channel gets the argument rebuilt for its readers. Channel variants add no new claims.
- **The pipeline learns or it rots.** Reader pushback becomes the next signal, and decay sweeps catch pages whose sources changed.
- **Label what's proven.** Every README separates what's tested from what's illustrative.

## Where these show up

[Five Claude builds](/ai-enablement/claude-builds/) walks through the pipelines that run on these rules, with the proof and the limits of each. [Content Pipeline Architect](/frameworks/content-pipeline-architect/) is the operating model in its general form.

**Evidence boundary:** These are positions and design rules from my own builds. Most of those builds are single-author systems or public work samples, so nothing here shows how the rules hold across a large team with shared state.
