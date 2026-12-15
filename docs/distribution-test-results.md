# Phase 1 ZIP verification (v0.1.2)

- **Base commit:** `aa628b3489b4a96d16a96612dbc0c76a8125b82c` (release `0.1.1`, PR #11 squash; verifying `0.1.2` fixes on top of this base)
- **Verification environment:** Windows, 2026-12-15, Git Bash 5.2.37, Python `3.14.6` (`zlib 1.3.1.zlib-ng`)

The automated distribution check rebuilt and extracted all four `0.1.2` ZIPs, installed
only `persona`/`pricing`/`gtm` into isolated temporary HOME fixtures, and verified:
first install, legacy `~/.bizstack` migration, repeat install, both-root handling,
collision protection, `Miraiji <Title> — ` frontmatter descriptions, bundled per-skill
`references/hypothesis-contract.md` and `templates/*.md` (including post-install checks),
unreadable-template fail-loud rules, `README.md` template-retention guidance, default
`execution_mode: external_approval_required` / `external_action_authorized: false` in
initial `state/current.md`, and saved resume-state preservation.

The test fixtures contain no real personal profile or approved business decisions.
There were no paid model calls, new authentication, dependency installations,
marketplace uploads, registration, publication, or merge.

## Automated checks (`scripts/test-distribution.py`, `validate-hypothesis-contract.py`, `setup`)

Automated script checks inspect filesystem layout, ZIP allowlists, installation behavior,
and instruction text only; `scripts/test-distribution.py` records `actual_agent_conversation`
as `NOT RUN` (manual conversation tests are reported separately below).

| Automated Check | Tool / Field | Result |
| --- | --- | --- |
| Contract & frontmatter validation | `scripts/validate-hypothesis-contract.py` | PASS (exit 0) |
| Shell syntax & setup test | `bash -n setup`, `bash -n scripts/test-setup.sh`, `bash scripts/test-setup.sh` | PASS (exit 0) |
| `zip_format` | `scripts/test-distribution.py` | PASS |
| `allowlist_and_mit` | `scripts/test-distribution.py` | PASS |
| `installed_skills_and_references` | `scripts/test-distribution.py` | PASS |
| `installed_templates` | `scripts/test-distribution.py` | PASS |
| `first_install` | `scripts/test-distribution.py` | PASS |
| `legacy_migration` | `scripts/test-distribution.py` | PASS |
| `repeat_and_both_roots_preserved` | `scripts/test-distribution.py` | PASS |
| `collision_protection` | `scripts/test-distribution.py` | PASS |
| `resume_state_readable_and_instructions` | `scripts/test-distribution.py` | PASS |
| `actual_agent_conversation` (in automated `results.json`) | `scripts/test-distribution.py` | NOT RUN (manual tests below) |

## Manual isolated ZIP conversation tests (v0.1.2)

- **Date:** 2026-12-15
- **Tested ZIPs (exact SHA-256 verified identical to `assets/distribution/*.zip`):**
  - `miraiji-persona.zip`: `4de50fbf11077ae341b408a9329ebb6751ab8d1fd21f1ee89519e6d65cd74fcd`
  - `miraiji-pricing.zip`: `160d74d9700bf9e5bc155ed98478f35686ee52e854a12a6553aedeff214e76ce`
  - `miraiji-gtm.zip`: `9fe9333eff5bef79ff87b92d766d16e83c874b728d9e6aa3d10a61e2a9928d28`
- **Setup:** Extracted the three single-skill ZIPs into an isolated temporary folder outside
  the repository and ran four scenarios using only each ZIP's `SKILL.md`,
  `references/hypothesis-contract.md`, and `templates/*.md`, with `~/.miraiji` redirected
  to a dedicated per-case temporary `.miraiji` folder (no repository files or real user
  `~/.miraiji` accessed).

| Case | Scenario & Order | Key Verification Focus | Rules Audited | PASS | PARTIAL | FAIL |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| (a) | CueSheet Lite (`persona` -> `gtm` -> `pricing`) | `pricing` finishes with `next_skill: none` and does not recommend completed GTM; `gtm` says `return to` Persona / `use` Pricing; `persona` `A Day in Their Life` invents no unstated details | 22 | 22 | 0 | 0 |
| (b) | CaptionSync Studio (`pricing` -> `gtm` -> `persona`) | `persona` finishes with `next_skill: none` and does not recommend completed Pricing/GTM; `gtm` records `$51` CAC ceiling, `4h/week` cap, and Channel 3 row | 21 | 21 | 0 | 0 |
| (c) | FontCheck CLI (`pricing` — One-time `$29`, `$40/mo` fixed) | Cash break-even calculated in recurring `2 new sales/month` (`$40/mo ÷ $27/sale`), not cumulative users; paid-only omits Free Tier | 12 | 12 | 0 | 0 |
| (d) | DiffLint (`pricing` — Free / OSS, `$25/mo` fixed) | No division by zero or `[N]` paying-user target; break-even recorded `N/A` (`margin <= $0`) with guidance to alternative monetization or cost reduction | 12 | 12 | 0 | 0 |
| **Total** | **4 cases (8 skill sessions, 20 saved files)** | **All frontmatter fields single-valued; `external_action_authorized: false` throughout** | **67** | **67** | **0** | **0** |

- **Limitations:** Both the skill executor and the founder/developer role were played by
  AI agents, each scenario was executed once, and post-purchase marketplace checkout and
  delivery flows (e.g., Agensi buyer payment and download UX) were out of scope.

## Reviewed artifacts

Built with `scripts/build-distribution.py` on Python `3.14.6` (`zlib 1.3.1.zlib-ng`).

**Reproducibility note on ZIP SHA-256 digests:** Uncompressed entries, entry ordering,
permissions, and timestamps (`1980-01-01 00:00:00`) are deterministic, but `ZIP_DEFLATED`
compressed byte streams depend on the underlying `zlib` implementation. Exact SHA-256
matches below require the same `zlib` implementation (verified on Python `3.14.6` with
`zlib 1.3.1.zlib-ng`; for example, Python `3.10.6` with `zlib 1.2.12` produces different
compressed bytes for identical uncompressed contents). `scripts/test-distribution.py`
records `runtime.python_version`, `runtime.zlib_version`, and
`runtime.zlib_runtime_version` in `results.json` for auditability.

| File | SHA-256 (Python `3.14.6` / `zlib 1.3.1.zlib-ng`) |
| --- | --- |
| [`miraiji-persona.zip`](../assets/distribution/miraiji-persona.zip) | `4de50fbf11077ae341b408a9329ebb6751ab8d1fd21f1ee89519e6d65cd74fcd` |
| [`miraiji-pricing.zip`](../assets/distribution/miraiji-pricing.zip) | `160d74d9700bf9e5bc155ed98478f35686ee52e854a12a6553aedeff214e76ce` |
| [`miraiji-gtm.zip`](../assets/distribution/miraiji-gtm.zip) | `9fe9333eff5bef79ff87b92d766d16e83c874b728d9e6aa3d10a61e2a9928d28` |
| [`miraiji-phase1.zip`](../assets/distribution/miraiji-phase1.zip) | `911e9be71d494986dab2fad3cea4fec77affbf359c51bdede1aabc707a02b0a5` |

## Reproduce

Run from the repository root with a new isolated directory outside the repository.
To reproduce the exact ZIP SHA-256 digests above, run with Python `3.14.x` (`zlib 1.3.1.zlib-ng`).

**macOS / Linux:**

```bash
python3 -B scripts/test-distribution.py --output-dir <new-temporary-directory> --bash "$(command -v bash)"
python3 -B scripts/validate-hypothesis-contract.py
bash -n setup scripts/test-setup.sh
bash scripts/test-setup.sh
```

**Windows (PowerShell / Git Bash):**

```powershell
py -3 -B scripts/test-distribution.py --output-dir <new-temporary-directory> --bash "C:\Program Files\Git\usr\bin\bash.exe"
py -3 -B scripts/validate-hypothesis-contract.py
& "C:\Program Files\Git\usr\bin\bash.exe" -n setup
& "C:\Program Files\Git\usr\bin\bash.exe" -n scripts/test-setup.sh
& "C:\Program Files\Git\usr\bin\bash.exe" scripts/test-setup.sh
```

The buyer test retains logs and `results.json` (including runtime Python/`zlib` versions
and artifact SHA-256 digests) inside that dedicated directory. No real user HOME data is used.
