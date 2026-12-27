# Changelog

## [0.1.2] — 2026-12-15

### Fixed
- **Frontmatter skill discovery (M1):** Prefixed `description` in `persona/SKILL.md`, `pricing/SKILL.md`, and `gtm/SKILL.md` with `Miraiji Persona — `, `Miraiji Pricing — `, and `Miraiji GTM — ` (keeping `name` unchanged for install paths and slash commands) and added validation checks in `scripts/validate-hypothesis-contract.py` and `scripts/test-distribution.py`.
- **Bundle per-skill templates & fail-loud guard (M2):** Packaged `templates/<name>.md` inside each `{skill}/templates/` folder in `miraiji-phase1.zip` (`scripts/build-distribution.py`), added post-install template checks in `scripts/test-distribution.py` and `setup` / `scripts/test-setup.sh`, and added an explicit unreadable-template fail-loud rule across all three `SKILL.md` files.
- **Order-independent completion state & closing guidance (GPT 2–3, m2, m3, m4, m5):** Updated `persona/SKILL.md`, `pricing/SKILL.md`, `gtm/SKILL.md`, and `docs/hypothesis-contract.md` so any skill finishing last sets `next_skill: none` when all three skills are verified complete, never recommends already-completed skills, starts `persona` closing with a concrete no-additional-purchase step, and uses `return to` vs. `use` in `gtm` based on verified completion.
- **`internal_autorun` execution-aware closing (GPT 1):** Branched closing guidance across `gtm/SKILL.md` (and `persona/SKILL.md` / `pricing/SKILL.md`) by `execution_mode` and actual execution result so already-executed local tests report observed results and canonical `decision` (`adopt | revise | measurement_repair | reject`) instead of asking for execution approval.
- **Pricing model unit economics & non-positive margin safety (GPT 4–5, m11):** Guarded `pricing/SKILL.md` and `templates/pricing.md` against zero/negative break-even math for Free / OSS or `margin <= $0` (recording `N/A`, omitting `[N]` targets, and guiding toward monetization/cost review); aligned pricing units and break-even periods across recurring (`active paying users`), one-time (`new sales/month`), and usage-based (`billed units/month`) models in `pricing/SKILL.md`, `templates/pricing.md`, and `gtm/SKILL.md`; labeled Freemium `<5%` conversion as an `inferred` benchmark.
- **Evidence & narrative discipline (GPT 6, m6, m7):** Aligned memory-recalled unverified competitor prices as `unknown` (with derived price proposals labeled `inferred`) across `pricing/SKILL.md` and `docs/hypothesis-contract.md`; marked template YAML frontmatter option lists `# choose one value only` with explicit single-value save rules; instructed `persona/SKILL.md` and `templates/persona.md` not to invent unstated details in `A Day in Their Life`.
- **GTM template fields & setup/README alignment (m1, m12):** Added `**CAC ceiling:**`, `**Founder's stated weekly cap:**`, and the Channel 3 row to `templates/gtm-strategy.md`; changed `setup` default initial state from `execution_mode: internal_autorun` to `execution_mode: external_approval_required` (matching `external_action_authorized: false`); updated packaged bundle `README.md` in `scripts/build-distribution.py` to state that `templates/` must stay with each skill.
- **Verification documentation & reproducibility (m8, m9):** Updated `docs/distribution-test-results.md` for `0.1.2` with accurate base commit (`aa628b3`), separated automated vs. manual conversation test tables, recorded exact tested ZIP SHA-256 digests and `zlib` runtime provenance (`Python 3.14.6` / `zlib 1.3.1.zlib-ng`), and added both `python3` and `py -3` commands.

## [0.1.1] — 2026-12-15

### Fixed
- Replaced undefined `engineering planning` hand-offs across `persona`, `pricing`, and `gtm` with self-contained next steps requiring no additional skill purchase.
- Added skill-name invocation guidance (`Miraiji Persona`, `Miraiji Pricing`, `Miraiji GTM`) alongside optional local slash commands in all three skills and packaged READMEs.
- Consolidated output formats onto a single canonical template per skill (`templates/persona.md`, `templates/pricing.md`, `templates/gtm-strategy.md`) and removed duplicate inline templates from `SKILL.md`.
- Unified contract YAML frontmatter, canonical `decision` enum (`ready_to_run | measurement_repair | revise | adopt | reject`), `next_skill: none` post-GTM state, `observed`/`inferred`/`unknown` definitions, honest `internal_autorun` guardrails, and experiment ID format (`exp-[NNN]-[skill]-[slug].md`) across contract, skills, and templates.
- Fixed `persona` save order so the user confirms the persona before the hypothesis contract and single complete save.
- Added `Expected timeline` per channel and per-channel `Content Strategy` sections to `templates/gtm-strategy.md`, plus explicit CAC payback formula, dedicated Step 1 weekly marketing time cap question (with 5h/week default and persistence), and verified-completion closing guidance in `gtm/SKILL.md`.
- Removed undefined `"Phase 1"` buyer-facing wording from `persona/SKILL.md`, `pricing/SKILL.md`, and `gtm/SKILL.md` (using `three-skill bundle checkout` / skill names instead) and added a regression check against unconditional `"You have completed all three"` in `scripts/validate-hypothesis-contract.py`.
- Fixed `pricing/SKILL.md` to remove phantom `~/.miraiji/market/` reference, make Free Tier optional in Step 6 and template, distinguish cash vs. time-inclusive break-even, and remove copy-pasted persona wording from `pricing` and `gtm` resume sections.
- Rebuilt distribution ZIPs and recorded live conversation verification results (including GTM-only empty-state and full-state follow-up tests).

## [0.1.0] — 2026-03-25

### Added
- Initial repository structure
- Phase 1 skills: `/persona`, `/pricing`, `/gtm` (fully implemented)
- Phase 2 skill stubs: `/market-scan`, `/bizplan`, `/launch`, `/content`, `/outreach`, `/measure`, `/grow`, `/feedback`, `/biz-retro`
- Output templates for persona, pricing, and GTM strategy
- Installation script (`setup`)
- Documentation: README, ETHOS, ARCHITECTURE, CONTRIBUTING
