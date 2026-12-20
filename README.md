# margin-bench-serving-settings

How do context size, KV cache type and weights change the speed and recall of a local model served by `llama-server` for [Margin](https://github.com/botchway44/margin)?

**Status: in progress.** Only Muse Glimmer 30B Q8_0 at 4K and 16K fill is measured so far.

## Machine

| | |
|---|---|
| Computer | MacBook Pro (Mac17,8), Apple M5 Pro |
| CPU | 18 cores (6 super + 12 performance) |
| GPU | 20 cores, Metal 4 |
| Memory | 48 GB unified |
| Disk | 1 TB SSD (926 GB usable) |
| OS | macOS 27.3 |
| Software | `llama-server` build 12774 (llama.cpp), Python 3.12 |

Other work shared this machine during some runs, and the power source (battery or mains) was not recorded, so absolute speeds may be a little low. Compare models and settings against each other, not against other hardware.

## Method

One slot, flash attention on, 99 GPU layers, `UBATCH=2048`. Each row: a prompt of about N filler tokens with a one-line fact (the needle) hidden at 50% depth, then a question about it. `cache_prompt` off, answer cap 3000 tokens. Speeds come from the server's own timings.

## Results (Muse Glimmer 30B Q8_0, context 131072)

| KV cache | Fill tokens | Prefill tok/s | Decode tok/s | Seconds | Needle |
|---|---|---|---|---|---|
| f16 | 4004 | 376.0 | 9.9 | 19 | found |
| f16 | 16300 | 363.6 | 9.7 | 96 | found |
| q8_0 | 4004 | 374.5 | 9.9 | 19 | found |
| q8_0 | 16300 | 299.8 | 8.5 | 113 | found |
| q4_0 | 4004 | 368.9 | 9.7 | 20 | found |
| q4_0 | 16300 | 361.9 | 9.5 | 58 | found |

All rows, including two flawed early ones kept and labelled, are in [`bench.jsonl`](bench.jsonl).

**Reading:** the KV cache type changes memory (f16 about 30 GB, q8_0 about 29 GB, q4_0 about 28 GB) but not speed or recall at 4K and 16K. Decode speed is bound by reading the weights from memory (about 257 GB/s), so a 29.6 GB dense model gives about 9 to 10 tok/s.

## Still to run

Fills of 64K and more; Muse at Q4_K_M; Muse with a draft model; Muse with YaRN 262144; Qwen at 262144, 524288 and KV f16.

## Repeat it

1. Start `llama-server` with the settings under test.
2. `python3 scripts/bench.py LABEL [fills]` measures one setting.
3. `python3 scripts/tune.py LABEL KEY=VAL ... --fills N` edits the server settings file, restarts the model, measures, and restores with `--restore`. [`scripts/qwen-server.env`](scripts/qwen-server.env) is the original Qwen settings file.

Related: [margin-bench-coding-models](https://github.com/botchway44/margin-bench-coding-models) (what the models can do), [margin-memory-bench](https://github.com/botchway44/margin-memory-bench), [margin](https://github.com/botchway44/margin).
