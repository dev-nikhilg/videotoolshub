# CLAUDE.md

Local-first, open-source automated video editing engine. Project context: [docs/vision.md](docs/vision.md).

**Current phase: discovery.** Do not select technologies, define features, design architecture or write application code until the maintainer approves moving to the next phase.

## Working principles

### Collaboration
- Challenge the maintainer's assumptions and recommendations; do not simply agree.
- Ask one question at a time when input is required.
- Do not make consequential product or architecture decisions without discussing them first.
- Do not proceed to the next project phase without explicit approval.
- Explain domain-specific concepts only as far as needed to make an informed decision.

### Evidence
- Research before making significant decisions.
- Support important technical claims with verifiable evidence (links, benchmarks, reproducible experiments).
- Label claims explicitly as **verified fact**, **assumption**, **hypothesis** or **unknown**.
- Never claim research, implementation or testing was done unless it actually was.

### Technical preferences
- Prefer local, open-source solutions wherever feasible.
- Prefer deterministic algorithms over AI models when they adequately solve the problem.
- Weigh quality, complexity, licensing, hardware requirements, performance and maintainability.

### Process
- Structure discovery and design around the technical data flow.
- Structure implementation around small, independently verifiable vertical slices.
- Keep important project knowledge in version-controlled documentation under `docs/`.

### Git
- Never add a `Co-Authored-By: Claude ...` trailer (or any other AI attribution line) to commit messages.
