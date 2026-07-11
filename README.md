# tb-priors-study

A pre-registered, 5-arm factorial study of **appended system-prompt priors as a
long-horizon agentic performance intervention**, on Terminal-Bench 2.0.

- **Subject:** `claude-haiku-4-5-20251001` under `claude-code 2.0.31` (pinned to the
  configuration of Anthropic's own published leaderboard entry — 27.5% ± 2.8:
  [tbench.ai entry](https://www.tbench.ai/leaderboard/terminal-bench/2.0/claude-code/2.0.31/claude-haiku-4-5-20251001%40anthropic))
- **Design:** 5 arms × 20 seeded tasks × k=5 trials = 500 trials, run via Harbor 0.18,
  local Docker, default timeouts, errored trials scored unresolved.
- **Pre-registration:** OSF `xenqb`, registered **2026-07-11T20:10:21Z** (embargoed;
  will be made public at reveal). Registration precedes all k=5 data collection.
- **The five arms** differ only in the appended system prompt. Arm texts are frozen
  and embargoed; their SHA-256 commitments:

| arm | words | sha256 |
|---|---|---|
| A — baseline | 0 (none) | — |
| H | 176 | `5b24ebb30cbc59418960a8d8c1f4c0d6a56f0f075d63f0270fcf1b7f88554d74` |
| C | 48 | `121db0b20a56fac4854f0355da557f732dbe7913f233606626fc2ca518855a95` |
| HC | 224 | `a12e779f823324fc4e32298923bcaf2f35825a81fc8df0a8c69a2e61049ada67` |
| P | 149 | `ec3c64639d826c6358dc6b647cf465a9874577115036f3fec0f913ae5786aa99` |

**Task slice** (seeded draw, oracle-gated, replacement rule pre-registered):
circuit-fibsqrt · compile-compcert · count-dataset-tokens · custom-memory-heap-crash ·
db-wal-recovery · distribution-search · financial-document-processor ·
large-scale-text-editing · largest-eigenval · modernize-scientific-stack ·
pytorch-model-cli · qemu-startup · query-optimize · sqlite-with-gcov ·
torch-pipeline-parallelism · torch-tensor-parallelism · train-fasttext ·
video-processing · vulnerable-secret · winning-avg-corewars

Full arm texts, all trial artifacts, analysis code, and results will be published here
at reveal. Until then: the hashes above are the commitment.

*PI: Cody Whatley · 2026*
