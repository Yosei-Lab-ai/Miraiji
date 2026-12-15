# Phase 1 ZIP verification

Base commit: `8245900bd781b765612da50c41fdb90cddeadc95` (release `0.1.1`).
Verified on Windows on 2026-12-15 using existing Git Bash 5.2.37 and Python 3.14.6 (`zlib 1.3.1.zlib-ng`).

The buyer check built and extracted the final ZIP, installed only persona/pricing/gtm,
and exercised first install, legacy migration, repeat install, both-root handling,
collision protection, canonical template references, undefined handoff checks, and saved
resume-state preservation. All existing fixture outputs and the resume pointer remained
byte-for-byte unchanged. The migrated resume pointer and its referenced persona fixture
were readable.

The test fixtures contain no real personal profile or approved business decisions.
There were no paid model calls, new authentication, dependency installations,
marketplace uploads, registration, publication or merge.

Actual agent conversation: **run (2026-12-15)**. Extracted the rebuilt `miraiji-persona.zip`,
`miraiji-pricing.zip`, and `miraiji-gtm.zip` into an isolated temporary directory outside
the repository and ran a sequential 3-skill conversation (`persona` -> `pricing` -> `gtm`)
using only each ZIP's packaged `SKILL.md`, `references/hypothesis-contract.md`, and
`templates/*.md`, with `~/.miraiji` redirected to an isolated temporary `.miraiji` folder
(scenario: "VoiceNote Relay", desktop app for freelance J->E translators).

- **persona:** 66 PASS / 2 PARTIAL / 0 FAIL / 5 N/A (73 rules audited)
- **pricing:** 73 PASS / 0 PARTIAL / 0 FAIL / 8 N/A (81 rules audited)
- **gtm:** 63 PASS / 0 PARTIAL / 0 FAIL / 4 N/A (67 rules audited)
- **Totals:** 202 PASS / 2 PARTIAL / 0 FAIL / 17 N/A (221 rules audited; zero regressions on
  the 9 tracked buyer-confusion defects)
- **Follow-up addendum (`CB-20261215-biz-01-r2`, 2026-12-15):** Fixed G17 (conditional GTM
  completion closing message + removed undefined `"Phase 1"` wording from all three packaged
  `SKILL.md` files) and G7 (dedicated Step 1 weekly marketing time cap question with 5h/week
  default and persistence in saved GTM/state), added regression check to
  `scripts/validate-hypothesis-contract.py`, rebuilt all four ZIPs on Python 3.14.6
  (`1.3.1.zlib-ng`), and ran two isolated GTM-only ZIP conversation tests:
  - Case (a) — GTM only with empty `.miraiji` ("ClipDiff", 3h/week cap): **8 PASS / 0 FAIL**
    (asked weekly time cap in Step 1, set `next_skill: persona`, did not claim all three
    skills complete, guided user to **Miraiji Persona** and **Miraiji Pricing**, zero `"Phase 1"` mentions).
  - Case (b) — GTM with saved `persona-001.md`, `pricing-001.md`, and `state/current.md`
    ("PatchNote Buddy", 4h/week cap): **8 PASS / 0 FAIL** (read saved outputs/state first,
    asked weekly time cap in Step 1, set `next_skill: none`, confirmed all three Miraiji
    skills complete, zero `"Phase 1"` mentions).
- **Limitations:** Both the skill agent and the founder/developer role were played by AI
  agents, each skill/scenario was executed once, and post-purchase marketplace checkout/delivery
  flows (e.g., Agensi buyer payment and download UX) were out of scope.

| Check | Result |
| --- | --- |
| zip_format | PASS |
| allowlist_and_mit | PASS |
| installed_skills_and_references | PASS |
| first_install | PASS |
| legacy_migration | PASS |
| repeat_and_both_roots_preserved | PASS |
| collision_protection | PASS |
| resume_state_readable_and_instructions | PASS |
| actual_agent_conversation | PASS (0 FAIL; 202 PASS / 2 PARTIAL / 17 N/A + r2 GTM 2-case follow-up 16 PASS / 0 FAIL; AI role-play, 1 run each) |

## Reviewed artifacts

Built with `py -3 -B scripts/build-distribution.py` on Python 3.14.6 (`1.3.1.zlib-ng`).
Note on cross-version ZIP hashes: uncompressed entries and ZIP metadata are deterministic,
but `ZIP_DEFLATED` compressed byte streams vary across `zlib` implementations (for example,
Python 3.10.6 `zlib 1.2.12` vs. Python 3.14.6 `1.3.1.zlib-ng`). Rebuilding on the same
Python/`zlib` runtime reproduces these SHA-256 digests identically.

| File | SHA-256 |
| --- | --- |
| [`miraiji-persona.zip`](../assets/distribution/miraiji-persona.zip) | `11621a5aba1f1c05ad47e2f787f002e67ad301b8ee6077c03a816cf271d7d415` |
| [`miraiji-pricing.zip`](../assets/distribution/miraiji-pricing.zip) | `a9b67c8e5b6fe473697b01e5762427e27ecf90afc61a3be9750f5bd6600002c1` |
| [`miraiji-gtm.zip`](../assets/distribution/miraiji-gtm.zip) | `7ecad9f1e9f6ffeebebb034f64afda02d576ce28500085b5ad5dad0d714ecb1d` |
| [`miraiji-phase1.zip`](../assets/distribution/miraiji-phase1.zip) | `6b047cf5ebf175508ad51f9c9eeecc38ea812b38f27354c6a585bc11a4b87956` |

## Reproduce

Run from the repository root with a new isolated directory:

```bash
py -3 -B scripts/test-distribution.py --output-dir <new-temporary-directory> --bash <existing-bash>
py -3 -B scripts/validate-hypothesis-contract.py
bash -n setup scripts/test-setup.sh
```

The buyer test retains logs and a results JSON inside that dedicated directory.
No real user HOME data is used.
