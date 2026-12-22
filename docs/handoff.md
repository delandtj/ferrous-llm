# Handoff

updated 2026-12-22

This file lives only on `qwen4-iq-experts`. Leave its commit out of any upstream PR.

## Goal

Run ferrous-llm well on Linux and upstream the work to `rohitrppatil9188/ferrous-llm`.
Test GPU now: RTX 4070 Laptop 8 GB. Target later: an RTX PRO 6000 server, waiting for a motherboard.

## Current state

Remotes: `origin` = upstream, `fork` = `delandtj/ferrous-llm`.

| Branch | Tip | Status |
|---|---|---|
| `linux-port` | `492328e` | PR #1, merged; shipped in v0.4.0 |
| `qwen4-quantized-ple` | `8577c57` | PR #2, open, pushed |
| `qwen4-iq-experts` | `51b95a3` + this file | code pushed to fork, no PR; this file's commit is local only |

PR #2: https://github.com/rohitrppatil9188/ferrous-llm/pull/2
On 2026-12-22 at 17:51 CET it was mergeable with no comments or reviews. It contains:

1. Crash fix for quantized PLE key/value weights (CUDA error 700).
2. Preload of experts into VRAM, then RAM, at startup.
3. MTP draft fix: Q/K/V always used the Q8_0 kernel, so a Q4_K MTP block gave garbage drafts.
4. `qk_norm_rope_kv_update_f16` accepts `n_q_heads == 0` (v0.4.0's new check broke `--spec mtp`).
5. VRAM reserve for decode graphs, sized from `LoadOptions::decode_batch`.

`qwen4-iq-experts` was cut from PR #2 before item 5 and adds:

- `e6fd2ea`: IQ4_XS / IQ3_XXS / IQ3_S expert kernels (GPU batched + indirect, CPU AVX-512 VNNI),
  and an error where the batched path used to skip unsupported types silently.
- `51b95a3`: the same change as item 5 (`8577c57` on PR #2).

### Results: 12 prompts, 128 tokens, greedy, RTX 4070 Laptop

| Model | No speculation | `--spec mtp --spec-k 3` |
|---|---|---|
| Qwen4-35B-A3B AD-Q4_K_M | 35-40 T/s | 48-51 T/s |
| Qwen4-35B-A3B UD-IQ3_XXS | 35.2 T/s (one run, before the VRAM reserve) | 40.6 T/s |

Runs vary by several T/s, so compare builds by alternating them. IQ3 needs about 5 GB less RAM
but is slower: each expert left in RAM takes about 1.8x as long on the CPU, and GPU time is about
a third higher (probably the table lookups; not profiled). Q4_K_M is the better choice here.

### Checks

- Both branches: 20 of 21 tests pass, and `cargo check` for `x86_64-pc-windows-gnu` passes.
- The failure is `test_gemma2_gemma3_and_phi4_cuda_primitives` (error 0.00022, limit 0.0001). It
  fails the same way on plain v0.4.0 and is reported in PR #2.
- Nothing after PR #1 has been run on Windows.

## Next steps

1. Check PR #2 for a reply and handle any feedback.
2. After #2 merges, rebase `qwen4-iq-experts` on `origin/main`, dropping this file's commit and
   the duplicate VRAM commit. Re-run the tests and both benchmarks. Opening a PR for it has been
   suggested but not decided.
3. When the RTX PRO 6000 is up: build and benchmark there. The PTX assembled for sm_120, but
   nothing has run on that GPU.

## Open questions

- Greedy text with MTP drifts from the text without it on 3 of 4 prompts. Logits vary slightly
  with batch size, which is the probable reason; not proven.
- The Gemma test failure: tolerance too tight for this GPU or CUDA 13.5, or a real precision bug?
- The graph reserve's worst case (all 8 batch sizes) is calculated, not reached in a test. MTP
  drafts are capped at 4; an n-gram run with `--spec-k 7` did not use every size.
- IQ3 output quality against Q4 was only judged by reading a few answers.

## Dead ends

- io_uring: about the same as the thread pool (561 vs 617 us for 16 small reads, 2.20 vs 2.08 GB/s
  for large ones) and slower on 32 x 4K. Not added.
- Smaller quant for more speed on the 4070: more VRAM hits, but slower overall (see above).

## Practical notes

- Models are in the git-ignored `models/` (93 GB). For split files, pass the `00001-of-00002` part.
- Benchmark: put the four prompts below in a file, repeated three times (12 lines), then run

      cargo build --release
      target/release/ferrous-llm bench --model <file> --prompts-file <prompts> --chat --no-think \
        --max-tokens 128 --ctx 1024 --temp 0 --spec mtp --spec-k 3

      Explain how a heat pump works and when it is a bad choice.
      Write a Rust function that merges overlapping intervals, with a short explanation.
      Summarize the causes of the Belgian Revolution of 1830.
      Geef drie tips om beter te slapen en leg uit waarom ze werken.

- `FERROUS_MTP_PMIN=0` forces every MTP draft to be verified. The `Speculative :` line shows the
  acceptance rate and is missing when no draft was ever verified.
- Upstream is not rustfmt-formatted. A local commit hook that runs `cargo fmt` rewrites the whole
  tree, so keep those changes out of commits.
