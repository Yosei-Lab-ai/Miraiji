# Changelog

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
