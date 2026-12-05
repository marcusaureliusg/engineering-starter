# Engineering starter

A minimal, framework-neutral repository template for projects developed with Codex or another coding assistant. Its purpose is to make the project understandable and changes reviewable, not to prescribe a technology stack.

## How to use

1. Create a new repository from this template (GitHub **Use this template**, or copy its contents). Don't branch unrelated projects from the same history.
2. Replace the placeholders in `docs/architecture.md`, `docs/decisions.md`, and `docs/verification.md` with facts about your project.
3. Add your app and tests. Write runnable commands in `docs/verification.md`; keep mechanical checks outside the agent.
4. Open the repo in Codex. `AGENTS.md` supplies short persistent instructions. Use the review skill for substantive changes.
5. Change these instructions when they stop helping. Avoid accumulating rules that solve no current problem.

## What is deliberately absent

No preferred frontend, auth service, database, Docker setup, Kubernetes manifests, or CI workflow. Add them when the requirements make the choice worthwhile.

This is a starter, **not evidence that Codex improved productivity**. Measure real outcomes if you want to make that claim.

Before publishing, choose a license and remove any private project information.
