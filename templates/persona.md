---
status: hypothesis
evidence_status: observed | inferred | unknown # choose one value only
decision: ready_to_run | measurement_repair | revise | adopt | reject # choose one value only
execution_mode: internal_autorun | external_approval_required # choose one value only
resume_from: [next skill or concrete next step]
external_action_authorized: false
---

# Persona: [Name]

**Created:** [date]
**Product:** [product name]

## Profile
- **Name:** [Realistic first name]
- **Age:** [Range]
- **Location:** [City/Region]
- **Role:** [Job title] at [Company type/size]
- **Experience:** [Years in role]

## A Day in Their Life
[2-3 short paragraphs of their typical workday in present tense — use ONLY facts and details stated by the user; do not invent unstated habits, tools, or routines, and write `unknown` for missing details]

## The Problem
- **Pain point:** [Core frustration]
- **Frequency:** [How often they hit this problem]
- **Impact:** [Time/money/emotional cost]

## Current Workaround
- **What they do now:** [Current solution/process]
- **Tools they use:** [Specific tools]
- **What's broken about it:** [Why the workaround isn't good enough]

## Willingness to Pay
- **Budget range:** [$/mo or one-time]
- **Current spending on similar tools:** [List with prices]
- **Price sensitivity:** [High/Medium/Low]

## Where They Are
- **Social:** [Specific platforms and accounts]
- **Communities:** [Forums, Discord, Slack, subreddits]
- **Content:** [Blogs, newsletters, YouTube channels they follow]

## Adoption Barriers
- **Primary barrier:** [The #1 reason they wouldn't switch]
- **Secondary barriers:** [Other concerns]
- **What would overcome them:** [What we need to do/prove]

## Bounded Hypothesis
- **Specific situation:** [Who, context, and trigger]
- **Problem hypothesis:** [Current cost/friction and workaround]
- **Promise under test:** [Bounded change, not a guaranteed outcome]
- **Proof status:** [Observed | inferred | unknown per item, with sources]
- **Contradicting evidence:** [What does not fit]
- **Riskiest assumption:** [One falsifiable assumption]

## Minimal Test
- **Method:** [Smallest test that can falsify the riskiest assumption]
- **Execution mode:** [internal_autorun | external_approval_required]
- **Experiment record:** [~/.miraiji/experiments/exp-[NNN]-persona-[slug].md]
- **Audience and sample:** [Exact target and sample size]
- **Timebox:** [Maximum duration]
- **Budget cap:** [Approved cap or zero]
- **Pass:** [Numeric or directly observable threshold]
- **Fail:** [Numeric or directly observable threshold]
- **Inconclusive:** [Missing-data condition]
- **Inconclusive next action:** [Concrete measurement_repair step or revised test]
- **Stop condition:** [When to stop]
- **Decision:** [ready_to_run | measurement_repair | revise | adopt | reject]
- **External action authorized:** false
