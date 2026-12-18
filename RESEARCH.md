# Q Branch — Research Framework

## First candidate
Dynamic Engram Engine, described in a social-media post dated 2026-12-18 as a C++ local inference engine optimized for Intel N100 hardware. **Claims are unverified until code and reproducible test artifacts have been reviewed.** The circulated GitHub URL may be malformed; verify the true upstream URL and project authenticity before treating it as a source.

## Evaluation criteria

| Dimension | Evidence required |
| --- | --- |
| Provenance | Verified repository, author, commit, version, license |
| Compatibility | CPU instruction set; OS; memory; storage; quantization and model format |
| Quality | Representative language and coding tasks, correctness and repeatability |
| Performance | Prompt processing; decode tok/s; latency; peak resident memory; swap |
| Operations | Startup, restart, persistence, observability and recovery |
| Security | Network usage, file access, sandboxing, unsafe tools, supply-chain risks |
| Sustainability | Build complexity, maintenance status, upstream responsiveness and rollback |
| Cost | Additional cash cost = SEK 0 unless separately approved |

## Baselines to assess

- llama.cpp (established lightweight GGUF inference)
- Ollama (simpler local model lifecycle; overhead must be measured)
- Dynamic Engram Engine (experimental; check model specificity and CPU requirements)

No comparison outcome is pre-selected.

## Decision record template

- Hypothesis:
- Evidence / source:
- Reproduction procedure:
- Hardware and software version:
- Measured results:
- Limitations and confidence:
- Recommendation:
- Approval needed for next phase:
