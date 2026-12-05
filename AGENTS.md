# Project guidance

Read `README.md` and the relevant parts of `docs/architecture.md` before making a substantial change.

- Understand the requirement and existing behavior before editing. Ask about missing constraints when they affect the design.
- Prefer the smallest change that solves the problem cleanly. Explain when a broader redesign is necessary.
- State assumptions and risks plainly; do not invent performance results or describe untested code as verified.
- Preserve working behavior unless the task explicitly changes it. Avoid unrelated refactors.
- For consequential design choices, record the problem, alternatives, decision, and consequences in `docs/decisions.md`.
- Use `docs/verification.md` for project-specific checks. Run applicable checks and report what passed, failed, or could not run.
- Keep sensitive information out of commits, examples, and generated artifacts.

For a structured review, follow `.agents/skills/review-change/SKILL.md`.
