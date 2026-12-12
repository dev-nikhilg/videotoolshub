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
- **Status:** answered (2026-12-12); validation and integrated-GPU question pending
- Minimum and target hardware (CPU-only? Apple Silicon? consumer NVIDIA GPU? RAM?) will constrain which models are feasible.
- **Decision (maintainer):** target a normal laptop; do not assume a dedicated GPU.
- **Decision (maintainer, 2026-12-12):** the minimum supported configuration is **16 GB RAM, 8+ CPU cores (x86-64 with AVX2) or any Apple M-series, SSD with ~20 GB free plus room for media, no dedicated GPU**. All features, including a ~4B-parameter quantised local LLM, must work on this configuration.
  - Rejected alternative: an 8 GB floor with local-LLM features optional.
  - Consequence: features and models are chosen to fit within this budget when run one stage at a time; nothing may require a dedicated GPU.
  - Basis (estimates, not yet validated on a laptop): whisper.cpp memory table (small ≈ 0.85 GB, medium ≈ 2.1 GB); faster-whisper CPU benchmark (small, int8: 13 min audio in 1m42s on a desktop i7-12700K, ~1.5 GB RAM); 4B LLM Q4_K_M GGUF files ≈ 2.5 GB, 8B ≈ 5 GB (Hugging Face). OS/app overhead and laptop speeds are assumptions.
- **Still open:** whether integrated GPUs (Apple Metal, Intel via OpenVINO) may be used opportunistically; validate with a hands-on spike (see [research/landscape.md](research/landscape.md) §10).

## Q4. "Accessible" for whom?
- **Status:** open
- Developers are the initial audience, but "accessible and easy to run" suggests a broader eventual audience. The boundary matters for scope.

## Q5. How strict is "local-first"?
- **Status:** open
- Is an optional cloud/API fallback acceptable, or is fully offline operation a requirement?

## Q6. Licensing
- **Status:** open
- The project's own licence, and the compatibility of model and library licences (including model weights' usage terms) with it, are not yet considered.
