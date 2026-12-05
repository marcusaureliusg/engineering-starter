---
name: review-change
description: Review a proposed code change for correctness, regressions, unnecessary complexity, and verification gaps. Use when asked for a technical review before merging or shipping.
---

# Review a change

1. Read the issue or request and the files changed. Consult project architecture and constraints only where relevant.
2. Identify correctness and security risks, then compatibility, performance, and maintainability concerns.
3. Ask whether the change is as small as it can reasonably be. Note broader abstractions that have no present requirement.
4. Check test coverage against the behavior changed. Run applicable commands from `docs/verification.md` when available.
5. Report findings **by severity and location**. Distinguish confirmed defects from hypotheses; do not invent line references.
6. If no issue is found, say so, and state residual risks or checks that were unavailable.

Do not modify code during a review unless asked to implement a fix.
