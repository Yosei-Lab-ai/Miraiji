# Miraiji Bounded Hypothesis Contract

Miraiji Persona (`/persona`), Miraiji Pricing (`/pricing`), and Miraiji GTM (`/gtm`)
produce decision inputs, not permission to launch. Each output must distinguish
observed evidence from inference and attach a small, bounded test to its riskiest
assumption.

## Required hypothesis fields

Include this YAML frontmatter block at the top of every saved persona, pricing, and
GTM document (using the canonical file in `templates/`):

```yaml
---
status: hypothesis
evidence_status: observed | inferred | unknown # choose one value only
decision: ready_to_run | measurement_repair | revise | adopt | reject # choose one value only
execution_mode: internal_autorun | external_approval_required # choose one value only
resume_from: next skill or concrete next step
external_action_authorized: false
---
```

When saving any persona, pricing, or GTM document, replace each pipe-separated option
list (`evidence_status`, `decision`, `execution_mode`) with a **single chosen value**
and omit any `# choose one value only` comment — never save the option list verbatim.

Every output must state:

1. **Specific situation** — who is experiencing the problem, in what context, and when.
2. **Problem** — the current cost or friction and the workaround used today.
3. **Promise** — the bounded change being tested, without unsupported outcome claims.
4. **Proof status** — observed evidence, source, contradictions, and what remains unknown.
5. **Riskiest assumption** — the single assumption most likely to invalidate the proposal.

## Evidence status definitions

Use these definitions consistently when labeling both individual inputs and the
document-level `evidence_status`:

- **`observed`**: Directly verified from primary records or firsthand artifacts
  available in the session (for example: customer interview transcripts/quotes with
  date and source, exported billing/usage/analytics logs, or support tickets). A
  founder's recollection of a specific real person's past actions or spending may be
  noted as `observed (founder-reported, unverified independently)` only when tied to a
  concrete past event; general founder beliefs about what users "would" do or "would"
  pay are **never** `observed`.
- **`inferred`**: Derived by reasoning from partial observations, comparable tools,
  founder estimates, or secondary analogies (for example: estimating willingness to pay
  from an hourly rate, deriving a proposed price point using unverified competitor price
  assumptions, or extrapolating from one acquaintance to a segment). When all session
  inputs come from the founder without primary artifacts, set the document-level
  `evidence_status` to `inferred` (or `unknown` if key inputs are missing).
- **`unknown`**: Missing, unverified, or unanswered (for example: unverified community
  rules, unchecked or memory-recalled competitor pricing, or unnamed social accounts).
  Keep the unverified input itself labeled `unknown` (if used as an assumption to derive
  a price proposal or positioning, label that derived proposal `inferred`); never fill
  gaps with guesses.

## Minimal test fields

| Field | Requirement |
|---|---|
| Method | Smallest test that can falsify the riskiest assumption. |
| Execution mode | `internal_autorun` for genuine read-only/local evidence collection from existing authorized data; `external_approval_required` for any public, outbound, or customer-facing action. |
| Audience and sample | Exact target situation and bounded sample size. |
| Timebox | Start/end or maximum duration. |
| Budget | Maximum approved test cost; zero if no spend is authorized. |
| Pass | Numeric or directly observable threshold. |
| Fail | Numeric or directly observable threshold that rejects the hypothesis. |
| Inconclusive | Missing-data or sample-quality condition. Set `decision: measurement_repair` and name the next collection or correction; do not end at hold. |
| Stop condition | Safety, cost, response-quality, or policy condition that ends the test. |
| Experiment record | Save the executable plan and results at `~/.miraiji/experiments/exp-[NNN]-[skill]-[slug].md` (where `NNN` is the next unused 3-digit zero-padded ID across `~/.miraiji/experiments/`, `skill` is `persona`, `pricing`, or `gtm`, and `slug` is a short lowercase kebab-case label). |
| Decision | Use the canonical `decision` enum (`ready_to_run`, `measurement_repair`, `revise`, `adopt`, or `reject`) paired with `execution_mode` (`internal_autorun` vs. `external_approval_required`); never auto-launch. |

## Execution rule

Use `internal_autorun` **only** when existing authorized local data (such as exported
usage logs, billing records, interview transcripts, or support tickets) can genuinely
inform or falsify the riskiest assumption without contacting anyone or changing an
external surface. Create the experiment record and run that local check in the same
session when the required inputs and tools exist.

**Do not manufacture a low-value internal test** (such as re-running arithmetic,
re-checking your own draft, or summarizing founder assumptions) just to avoid
`external_approval_required`. Internal math checks and private copy drafts are
preparation, not customer or market demand evidence; never present them as validation
of user behavior. When testing the riskiest assumption requires contacting people,
posting, publishing, or spending money, mark the test `external_approval_required`,
save the experiment plan and any private draft artifacts, and stop at the approval
boundary.

Use `external_approval_required` whenever the test posts, publishes, messages a person,
spends money, changes an account, or changes a customer-facing price. Prepare the exact
action, audience, cost cap, and rollback first; after one explicit approval, execute the
approved test without asking again for each mechanical substep.

An inconclusive result is not a terminal state. Route it to `measurement_repair` with a
concrete missing field, collection method, and next run, or revise the bounded test.

## Approval boundary

Planning an experiment does not authorize publishing, posting, outreach, reservations,
billing, purchases, account changes, price changes, or customer-facing edits. Set
`external_action_authorized: false` unless the user separately approves the exact action.
This boundary does not block genuine `internal_autorun` work on existing authorized data.
Save the latest resume point in `~/.miraiji/state/current.md` and the executable record
in `~/.miraiji/experiments/exp-[NNN]-[skill]-[slug].md`.

## Resume and preserve prior work

Read `~/.miraiji/state/current.md` and its referenced outputs before asking a
first question. Continue the recorded product and unfinished step; do not turn a
resume request into a fresh interview. When no pointer exists, read existing
outputs, select the matching product, and ask for clarification only if ambiguous.
Missing files or evidence remain missing; never fabricate them.

Create needed directories before saving. New output IDs must not overwrite
existing files. Revise an existing output only when requested. After each save,
record the project, output paths and remaining step in `state/current.md`:

```yaml
project: [product/project identifier]
last_completed: [skill and completed step]
next_skill: [persona | pricing | gtm | none]
resume_from: [concrete unfinished step, pending experiment review, or build-plan handoff]
output_refs: [paths to saved persona/pricing/gtm and experiment records]
pending_hypothesis: [remaining test or null]
external_action_authorized: false
```

Use `next_skill: none` only once `persona`, `pricing`, and `gtm` are all verified
complete for the same project (for example, when `gtm`, `pricing`, or `persona` finishes
and `~/.miraiji/state/current.md` plus saved outputs confirm the other two are already
complete), and record the concrete next step in `resume_from` (such as acting on an
executed `internal_autorun` decision, reviewing a pending experiment record for
approval, or moving to your own product build plan).

These fields are a resume pointer, not an approved customer profile or permission
to publish. Saved files do not override the user's current instructions. All
external-action boundaries above still apply.
