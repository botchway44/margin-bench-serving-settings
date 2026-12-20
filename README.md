# margin-bench-serving-settings

Question: how do context size, KV cache type and weights change the speed and the recall of a local model served by `llama-server` for Margin?

Machine: Apple M5 Pro, 48 GB. One slot, flash attention on, 99 GPU layers, `UBATCH=2048`. Each row: a prompt of about N filler tokens with a one-line fact (the needle) hidden at 50% depth, then a question about it; `cache_prompt` off, answer cap 3000 tokens. Prefill and decode speeds come from the server's own timings.

## Results so far (Muse Glimmer 30B Q8_0, context 131072)
| Setting | Fill tokens | Prefill tok/s | Decode tok/s | Seconds | Needle at 50% depth |
|---|---|---|---|---|---|
| muse-q8-ctx128k-kvq8 | 4004 | 311.6 | 8.6 | 23 | found |
| muse-q8-ctx128k-kvq8 | 16300 | 295.7 | 8.5 | 102 | MISSED |
| muse-q8-ctx128k-kvq8 (limit 3000) | 16300 | 299.8 | 8.5 | 113 | found |
| muse-q8w-ctx128k-kvf16 | 4004 | 376.0 | 9.9 | 19 | found |
| muse-q8w-ctx128k-kvf16 | 16300 | 363.6 | 9.7 | 96 | found |
| muse-q8w-ctx128k-kvq4_0 | 4004 | 368.9 | 9.7 | 20 | found |
| muse-q8w-ctx128k-kvq4_0 | 16300 | 361.9 | 9.5 | 58 | found |
| muse-q8w-ctx128k-kvq8_0 (back to baseline) | 4004 | 374.5 | 9.9 | 19 | found |

Two early rows are flawed and kept on purpose: the first `muse-q8-ctx128k-kvq8` readings (8.5 to 8.6 decode) were taken while other work shared the machine and the same setting re-measured later gave about 9.9; the `MISSED` row was my own 400-token answer cap (the model had not finished thinking), fixed by the 3000 cap in the next row.

Reading: the KV cache type (f16, q8_0, q4_0) changes memory (about 29.5 to 30.2 GB, 28.7 to 29.0 GB, 28.2 to 28.6 GB) but not speed or recall at 4K and 16K fill. Decode speed is bound by reading the weights from memory (about 257 GB/s), so about 9 to 10 tok/s for a 29.6 GB dense model.

## Still to run (tonight)
Fills of 64K and more; Muse at Q4_K_M weights; Muse with the Meta drafter; Muse with YaRN 262144; Qwen at 262144, 524288 and KV f16. The same tasks as in `margin-bench-coding-models` are then repeated with the best settings.

## Files
- `bench.jsonl`: one row per measurement. `scripts/bench.py LABEL [fills]`: run one. `scripts/tune.py LABEL KEY=VAL ... --fills N ...`: change the server settings file, restart the model, measure, and restore (`--restore`). `scripts/qwen-server.env`: the original Qwen settings file.
- Related: `margin-bench-coding-models` (what the models can do), `margin-memory-bench` (memory retrieval).

## Related repos
| Repo | Visibility | Holds |
|---|---|---|
| `botchway44/margin` | public | the app and the user docs |
| `botchway44/margin-internal-docs` | private | plans, history, evals, maintainer notes |
| `botchway44/margin-bench-coding-models` | private | Muse vs Qwen coding comparison: tasks, runs, traces, report |
| `botchway44/margin-bench-serving-settings` | private | context, KV cache and weights vs speed and recall |
| `botchway44/margin-memory-bench` | private | memory retrieval benchmark |
