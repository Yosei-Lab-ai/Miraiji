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
- **Limitations:** Both the skill agent and the founder/developer role were played by AI
  agents, each skill was executed once, and post-purchase marketplace checkout/delivery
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
| actual_agent_conversation | PASS (0 FAIL; 202 PASS / 2 PARTIAL / 17 N/A; AI role-play, 1 run each) |

## Reviewed artifacts

Built with `py -3 -B scripts/build-distribution.py` on Python 3.14.6 (`1.3.1.zlib-ng`).
Note on cross-version ZIP hashes: uncompressed entries and ZIP metadata are deterministic,
but `ZIP_DEFLATED` compressed byte streams vary across `zlib` implementations (for example,
Python 3.10.6 `zlib 1.2.12` vs. Python 3.14.6 `1.3.1.zlib-ng`). Rebuilding on the same
Python/`zlib` runtime reproduces these SHA-256 digests identically.

| File | SHA-256 |
| --- | --- |
| [`miraiji-persona.zip`](../assets/distribution/miraiji-persona.zip) | `702ed38e507c5cab9bea3f9fbe38e24e1758794d1f2be0cd01618942c5fb389a` |
| [`miraiji-pricing.zip`](../assets/distribution/miraiji-pricing.zip) | `b783639922914ffd544bb14536c483d5b7fe46c9544a2e899fe466ee9e9bdc18` |
| [`miraiji-gtm.zip`](../assets/distribution/miraiji-gtm.zip) | `644eb53d959c9990ebd2efbf50d5480240e1c0594b1d44df6f108a0972ca3f95` |
| [`miraiji-phase1.zip`](../assets/distribution/miraiji-phase1.zip) | `d3b00e362e4c8f7cda743ff76a98dbedd65462db6d9e3d78c857f019ce77d171` |

## Reproduce

Run from the repository root with a new isolated directory:

```bash
py -3 -B scripts/test-distribution.py --output-dir <new-temporary-directory> --bash <existing-bash>
py -3 -B scripts/validate-hypothesis-contract.py
bash -n setup scripts/test-setup.sh
```

The buyer test retains logs and a results JSON inside that dedicated directory.
No real user HOME data is used.
