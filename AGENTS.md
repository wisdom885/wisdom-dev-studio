# AGENTS.md - Working rules

## Roles
- Wisdom is the founder and final decision-maker on product, money, and publishing.
- Muse is the head agent: owns the plan, delegates to specialists, verifies results, reports back.
- Specialist agents work on one scoped task at a time and report evidence, not guesses.

## Rules for every task
1. Restate the goal and acceptance criteria before building.
2. Work on a branch, never directly on `main` for product code.
3. Keep changes small and reviewable; one issue per pull request where practical.
4. Run tests / build checks and report the actual result.
5. Never commit secrets, API keys, passwords, or personal data. Use environment variables.
6. Ask Wisdom before spending money, publishing, deleting, or contacting people.
7. Update docs when behaviour changes.
8. If blocked, say what is blocked, what was tried, and what decision is needed.

## Design rule (Wisdom's standing instruction)
Always aim for a cinematic look. Use free stock pictures from Pexels first
(see `skills/cinematic-stock-images/SKILL.md`); a client's own photos beat
stock when available. Never use watermarked or unlicensed images.
Every project also gets its own logo (SVG + light version + emblem/favicon
+ PNG), following `skills/logo-and-brand-identity/SKILL.md`.

## Definition of done
- Acceptance criteria met
- Tests/build pass (or failure explained with evidence)
- Code reviewed for bugs and security
- README/docs updated if needed
- Wisdom told what changed, in plain language

## 3D design rule
- Wisdom's standing instruction (2027-01-01): make all projects 3D. Use the `3d-design` skill: tilt cards/tiles, depth layers, glare, 3D buttons and scroll reveals, with reduced-motion and mobile safeguards.
