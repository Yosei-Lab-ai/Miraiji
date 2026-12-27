---
status: hypothesis
evidence_status: observed | inferred | unknown # choose one value only
decision: ready_to_run | measurement_repair | revise | adopt | reject # choose one value only
execution_mode: internal_autorun | external_approval_required # choose one value only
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

### Paid / Pro Tier — $[X] [/mo | one-time | per usage unit] (replace with Alternative Monetization Path if Free / OSS)
- **Included:** [features above free/trial, or core paid offering]
- **Target conversion:** [X]% (label as inferred/benchmark if unmeasured; or N/A if paid-only / Free / OSS)
- **Upsell trigger:** [what makes users upgrade or buy; or N/A if not applicable]

### [Additional tiers if applicable]

## Break-Even Analysis
- **Pricing unit & basis:** [recurring per user/mo | one-time per sale | usage-based per <unit> | Free / OSS (no direct user fee)]
- **Monthly fixed cash costs:** $[X]/mo
- **Variable cost per unit:** $[X] [/user/mo | /sale | /unit]
- **Net margin per unit:** $[X] [/user/mo | /sale | /unit]
- **Cash break-even:** [N_cash active paying users (subscription) | N_cash new sales/month (one-time) | N_cash billed units/month (usage-based) | N/A — margin <= $0, break-even not achievable with current direct pricing; revisit monetization path or cost structure] (covers monthly fixed cash costs only)
- **Time-inclusive break-even (optional):** [N_time active paying users | N_time new sales/month | N_time billed units/month | N/A] (if founder time target of $[Y]/mo is included and net margin > $0; otherwise N/A)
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
