---
status: hypothesis
evidence_status: observed | inferred | unknown
decision: ready_to_run | measurement_repair | revise | adopt | reject
execution_mode: internal_autorun | external_approval_required
resume_from: [next skill or concrete next step]
external_action_authorized: false
---

# Pricing Design: [Product Name]

**Created:** [date]
**Persona:** [Link to persona file if exists]

## Pricing Model
**Selected:** [Model name]
**Rationale:** [Why this model fits]

## Competitive Landscape
| Competitor | Price | Model | Notes |
|-----------|-------|-------|-------|
| ... | ... | ... | ... |

**Positioning:** [Premium / Match / Undercut] — [reasoning]

## Tier Structure

### Free Tier / Trial (omit if paid-only)
- **Included:** [features]
- **Limits:** [specific limits or trial window]
- **Goal:** [acquisition / trial / community]

### Pro Tier — $[X]/mo
- **Included:** [features above free/trial]
- **Target conversion:** [X]% (label as inferred/benchmark if unmeasured)
- **Upsell trigger:** [what makes users upgrade]

### [Additional tiers if applicable]

## Break-Even Analysis
- **Monthly fixed cash costs:** $[X]
- **Variable cost per paid user:** $[X]
- **Margin per paid user:** $[X]
- **Cash break-even:** [N_cash] paying users (covers monthly fixed cash costs only)
- **Time-inclusive break-even (optional):** [N_time] paying users (if founder time target of $[Y]/mo is included; otherwise N/A)
- **Target timeline:** [X] months (label as founder goal or N/A if unset)

## Engineering Requirements
- **Auth:** [Required / Not required] — [system recommendation]
- **Billing:** [Stripe / Paddle / Gumroad / etc.]
- **Usage tracking:** [What to track, storage approach]
- **Feature flags:** [What to gate]
- **Limit / trial enforcement:** [Soft / Hard limits, trial expiry or license check, or N/A if paid-only]

## Key Risks
- [Risk 1 and mitigation]
- [Risk 2 and mitigation]

## Bounded Hypothesis
- **Specific situation:** [Buyer context and purchase trigger]
- **Problem hypothesis:** [Current economic or workflow cost]
- **Promise under test:** [Bounded paid outcome]
- **Proof status:** [Observed | inferred | unknown per item, with sources]
- **Contradicting evidence:** [What does not fit]
- **Riskiest assumption:** [One falsifiable pricing assumption]

## Minimal Test
- **Method:** [Smallest test that does not require an unapproved live price change]
- **Execution mode:** [internal_autorun | external_approval_required]
- **Experiment record:** [~/.miraiji/experiments/exp-[NNN]-pricing-[slug].md]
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
