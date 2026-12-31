# Atlas agent instructions

Atlas is the public, cross-project technical reference. It is documentation only.

- Start with README.md and architecture/system.md. Read only the pages relevant to the task, then verify the affected application source and tests.
- Treat code, workflow definitions and contracts as evidence of implemented behavior, not proof of a successful production deployment. Record owner-reported cloud settings separately from independently verified results.
- The application repositories own implementation and local development entry points. Atlas owns architecture, integration boundaries, operational procedures and decision history.
- Keep Atlas current alongside significant changes in Nyx, Janus, Praxis and Olympus. Update the affected reference pages and roadmap in the same work cycle. For infrastructure adoption, record which resources Terraform manages only when verified, and link to the Olympus runbook for implementation steps.
- Keep one canonical explanation per subject; link to it instead of copying it across pages.
- When a change crosses a service boundary, update its relevant architecture or integration page and add a dated event if operationally significant. Create an ADR only for a material architectural decision.
- Record source links and a review date. Prefer immutable commit links for historical evidence, main links for navigation. Do not invent current resource state, tests, permissions, deployment results or future features.
- Public-safe documentation only: no passwords, tokens, private keys, live personal data, workbook identifiers, full user identifiers, raw logs or sensitive configuration values. Use placeholders and synthetic examples. Never read or expose secret values to document the system.
- Do not change cloud resources or application repositories as a side effect of a documentation request. Use a branch and PR for significant edits.
- Keep the system small: no duplicate diaries, generated inventories, or mandatory updates for trivial changes.

See [documentation index](README.md) and [operational runbook](runbooks/operations.md).
