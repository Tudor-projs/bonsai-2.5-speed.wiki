# 14 hard LiveCodeBench problems: thinking, handover and speed

A side experiment run on the engine/ harness from this repo (Bonsai 2.5 27B Q2_0 + the DFlash2 block-16 helper, RX 9070 16 GB). The question: how far can Bonsai get on coding problems it normally fails, and what does it cost in time? The changes that came out of it (start modes, long-answer handover, loop guard, the 8-bit cache speed switch) are in `launch/` and described in the README.

![speed vs total time, every run](https://raw.githubusercontent.com/wiki/Tudor-projs/bonsai-2.5-speed/images/runs14_speed_vs_time.png)

## The problems

The 14 problems Bonsai 2.5 failed in an earlier 342-problem LiveCodeBench run with a short (4k-token) answer limit (13 AtCoder ABC/ ARC + 1 LeetCode): 3781, abc374_e, abc377_g, abc379_e, abc385_f, abc389_e, abc392_g, abc396_f, abc398_f, arc185_d, arc189_c, arc191_d, arc194_e, arc196_c. Solved = the program passes every official test. Four LiveCodeBench problems accept answers within a decimal tolerance; one of them (abc385_f) is in this set and is graded with that tolerance.

## The runs

| Run | Solved | Total time | Avg tok/s | Tokens |
|---|---|---|---|---|
| Plain, thinking off | 3 / 14 | 3.3 h | 28 | 335k |
| Variance, any of 5 | 10 / 14 | 3.9 h | 103 | 1.56M |
| Thinking, uncut 128k | 11 / 14 | 3.5 h | 59 | 749k |
| Chunk script 24k | 6 / 14 | 4.3 h | 117 | 1.82M |
| Harness v1 | 10 / 14 | 60 min | 144 | 515k |
| **Harness v2** | **11 / 14** | **71 min** | **133** | 568k |
| Harness, card sampling | 10 / 14 | 94 min | 118 | 662k |
| Extra tries, uncut (2 problems x 2) | 1 / 4 | 95 min | 83 | 470k |
| Extra tries, harness (2 problems x 2) | 2 / 4 | 52 min | 131 | 406k |

What each one tried, and why:

- **Plain, thinking off** (temperature 0.7, top-p 0.8, top-k 20; stock llama.cpp, no helper, RTX 5060 Ti): the baseline; one answer per problem. The speed column is not comparable with the rest (different card, no helper). Two answers looped until the 120k cap.
- **Variance, any of 5** (thinking off, 5 answers per problem at temperatures 0.3 to 1.2): does sampling spread alone find the answers? Counted as solved if any of the 5 is right; so it is an upper bound that needs a perfect picker, which does not exist yet. It ran at 64k (the 8 answers cut at 64k were rerun at 128k).
- **Thinking, uncut 128k** (temperature 0.6): one long thinking pass per problem with the full 128k context; the reference for quality. Slow because thinking goes deep (up to ~120k tokens) and the attention cost grows with depth; the first 6 problems ran before the 8-bit cache speed switch was found (see below).
- **Chunk script 24k**: a first, improvised handover; every 24k tokens a recap is written and the next chunk starts from it as a new user message. It failed: each chunk restarted its reasoning from scratch, and the recaps stopped moving ("no code yet") on the long problems.
- **Harness v1**: the published 64k harness + a long-answer handover: the model sees a token count every 8k, writes its own handover note near the limit, and the note is given back to it as its own reasoning (not as a user message) so it continues instead of restarting.
- **Harness v2**: same, with less interference: the budget rule is stated once in the request, the count is only shown at 80%/ 90% of the budget (40k/ 45k), and a forced note at 100% acts as a safety net. This is the version in `launch/bonsai.py`.
- **Harness, card sampling**: v2 with Bonsai's model-card thinking settings (temperature 1.0, top-p 0.95, top-k 20, min-p 0) instead of 0.6.
- **Extra tries**: arc191_d and arc196_c were the two problems no run had solved; 2 more tries each, uncut and harness v2, same settings (no variance), to see if they are solvable at all.

## Findings

- **The harness matches the uncut run in a third of the time.** 11/14 both; 71 min vs 3.5 h. Thinking stays under 64k per piece, so the card stays in its fast zone (133 vs 59 tok/s average).
- **Every problem was solved at least once.** The extra tries solved arc191_d (harness, 105k tokens) and arc196_c (harness, 134k tokens over 2 handovers; uncut, 110k). Long answers are not hopeless; they are a sampling + time problem.
- **Continue, don't restart.** The same handover idea scored 6/14 when the note came back as a new message (chunk script) and 11/14 when it came back as the model's own reasoning + a continuation cue (harness v2).
- **The model rarely closes its own note.** Most handovers came from the 100% safety net, not from the model reacting to the count. A nudge ("end your note now") was tried and removed: the model closed the note, then answered too early, and the answer failed.
- **Card sampling: longer, not better.** Temperature 1.0 used 16% more tokens and ran 11% slower for 10/14 vs 11/14 at 0.6; for long coding answers 0.6 is the better trade-off.
- **Variance finds answers; picking is the hard part.** 10/14 had at least one correct answer among the 5 versions, but no single version was reliable. A picker that only reads the answers did not work in earlier tests; running the programs does better.
- **Harness v1 vs v2 speed (144 vs 133 tok/s) is not the version.** Time per step at the same depth is the same; v2 happened to write longer answers on the hardest problems, and deep stretches are slower.

## Speed findings along the way

- **8-bit cache switch (`DAILY4B_FA_Q8=1`).** 128k needs the 8-bit (q8_0) KV cache to fit in 16 GB. Without the switch the tree-check attention converts the whole cache to f16 on every step: at 41k deep 70 tok/s; with it 224 tok/s, same text. It was already in the engine but the launcher never set it; normal mode now does.
- **112k, not 128k.** Above ~112k the card runs out of VRAM and short answers drop from 174 to 135 tok/s; normal mode uses 112k (114,688 tokens).
- **Why speed drops with depth.** Helper acceptance stays flat (~4.8 tokens per step); the step itself gets slower: 28.8 ms at 0-8k, 38.8 ms at 48-70k (~0.21 ms per 1k tokens of depth). The attention kernel takes ~870 us per call at 56k vs a ~320 us read floor. Tried: register prefetch (10-12% slower), Q in shared memory (over the 64 KB limit, launch refused), smaller tiles (fewer register spills but 3-7% slower). The shipped kernel stays; the harness avoids the deep zone instead.
- **On-card vs CPU sampling.** Same draws for the same seed, both match the exact distribution, same helper acceptance (4.16 vs 4.14 tokens per step); on-card is ~3% faster.

## Loop guard (thinking off)

The thinking-off loops are verbatim: 50-100% of the looping text is copied, the same lines repeated 56-60 times. Long thinking never repeats like this (0%). The model card suggests presence_penalty 1.5 for thinking off; instead, the launcher turns on a DRY sampler for thinking-off requests only (multiplier 0.8, base 1.75, allowed length 64, whole context): it only steps in once a 64-token stretch starts repeating, so normal text is untouched (greedy output identical with and without it).
- a direct test: the guard ended two looping answers after 96 and 781 tokens vs 6,000+ without
- a thinking-off A/ B: 3 solved + 0 loops with the guard; 2 solved + 1 loop (110k tokens) without
- cost: DRY runs on the CPU sampler, ~3% slower; thinking-on requests keep the on-card sampler

## Open

- a way to pick among the variance answers without a perfect judge
- reading the prompt into the 8-bit cache is slower (~335 vs ~900 tok/s for f16)
- the attention cost at depth (the kernel is at a local optimum with the current design)

## AI Disclosure

This experiment and write-up were done using a frontier AI coding agent; all numbers are measured on the hardware above.
