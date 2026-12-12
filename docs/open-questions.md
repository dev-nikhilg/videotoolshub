# Open questions

Running log of unresolved questions. Each entry records its status and, once answered, the answer and the evidence behind it.

Status values: **open**, **answered**, **deferred**.

## Q1. What does "automated editing" mean concretely?
- **Status:** open
- The editing operations the engine performs (and for what kind of source footage) are undefined. This is the central question for discovery.

## Q2. "AI video editing" vs. "prefer deterministic algorithms"
- **Status:** open
- The vision leads with AI; the principles say AI only where deterministic methods fall short. The README already says "local-first, but not necessarily AI-first". Worth deciding which framing the project leads with publicly.

## Q3. What counts as a "personal machine"?
- **Status:** open
- Minimum and target hardware (CPU-only? Apple Silicon? consumer NVIDIA GPU? RAM?) will constrain which models are feasible.

## Q4. "Accessible" for whom?
- **Status:** open
- Developers are the initial audience, but "accessible and easy to run" suggests a broader eventual audience. The boundary matters for scope.

## Q5. How strict is "local-first"?
- **Status:** open
- Is an optional cloud/API fallback acceptable, or is fully offline operation a requirement?

## Q6. Licensing
- **Status:** open
- The project's own licence, and the compatibility of model and library licences (including model weights' usage terms) with it, are not yet considered.
