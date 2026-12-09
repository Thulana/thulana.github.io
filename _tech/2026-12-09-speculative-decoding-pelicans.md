---
title: "Speculative decoding on a laptop - faster, but not the same pelican"
categories: ["Engineering"]
tags: ["AI", "LLM", "llama.cpp", "Local AI", "Performance"]
---

I ran Qwen4-35B-A3B on a MacBook with llama.cpp and switched on speculative decoding. The model's built-in multi-token-prediction head made it about 1.4x faster, for free. It also drew me a different pelican. Same prompt, same seed, same weights - and a bird with a different hat. Speculative decoding is sold as *lossless*, so this post is about two things: where the speed actually comes from, and why "lossless" turns out not to mean "identical".

If you haven't seen it before, "generate an SVG of a pelican riding a bicycle" is [Simon Willison's](https://simonwillison.net/tags/pelican-riding-a-bicycle/) favourite sanity check for new models. It's silly, it's visual, and it's surprisingly hard. It also makes a great diff tool, because you can *see* when two outputs are different. :sweat_smile:

## What is speculative decoding ?

A local model spends most of its time waiting on memory, not doing maths. To produce one token it has to stream the active weights through the GPU, and on a laptop that memory bandwidth is the ceiling. The trick behind speculative decoding is that checking several tokens at once costs roughly the same weight-streaming as producing one.

So you let something cheap **guess** the next few tokens, and let the big model **verify** all the guesses in a single pass. Every guess the big model agrees with is a token you got without paying for a full step. When a guess is wrong, you throw away the rest of the guesses and carry on from the big model's own choice.

The original papers ([Leviathan et al.](https://arxiv.org/abs/2211.17192) and [Chen et al.](https://arxiv.org/abs/2302.01318), both 2023) prove the important bit: done right, the output follows *exactly* the same distribution as the big model on its own. That's the "lossless" claim.

I tried two kinds of guesser, both supported by llama.cpp:

- **MTP (`draft-mtp`).** Qwen4 ships with an extra multi-token-prediction layer, the idea popularised by the [DeepSeek-V3 report](https://arxiv.org/abs/2412.19437). The model drafts for itself, so there's nothing extra to download.
- **DFlash-2 (`draft-dflash2`).** A separate small drafter that guesses a whole block of tokens at once with a diffusion-style pass ([DFlash paper](https://arxiv.org/abs/2602.06036)). For Qwen4 it's a 0.43 GB extra file.

## What did I run it on ?

| Part | What it is |
|---|---|
| Machine | MacBook Pro, Apple M3 Pro, 36 GB unified memory |
| Model | [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) - 35B mixture-of-experts, 3B active per token, 256 experts with 8 active |
| Quant | [GSQ-RCO IQ3_XXS](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) - 15.5 GB on the GPU, plus the 21.8 GB n-gram table read from the SSD |
| Runtime | llama.cpp release `b13077`, `llama-server`, Metal, every layer on the GPU |
| Sampling | The model's defaults: temperature 1.0, top-p 0.95, top-k 20, reasoning effort `high` |
| DFlash-2 drafter | A [community GGUF conversion](https://huggingface.co/foobarbif/Qwen4-35B-A3B-DFlash2-GGUF) of [RadixArk/Qwen4-35B-A3B-Dflash2](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2), Q8_0 |

The 4-bit quants of this model are 32-36 GB, which doesn't fit in the GPU share of 36 GB. The GSQ-RCO 3.25-bit build does, and its authors report it matching the full-precision model on their benchmark average, so that's what I used.

The three server configurations differ only in the speculation flags:

```bash
MODEL=Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-00001-of-00002.gguf

# no speculation
llama-server -m $MODEL -ngl 99 -c 32768 -np 1 --jinja

# MTP: the model drafts for itself
llama-server -m $MODEL -ngl 99 -c 32768 -np 1 --jinja \
  --spec-type draft-mtp --spec-draft-n-max 3

# DFlash-2: a separate drafter model
llama-server -m $MODEL -ngl 99 -c 32768 -np 1 --jinja \
  --spec-type draft-dflash2 --spec-draft-n-max 3 -md dflash2-Qwen4-35B-A3B-Q8_0.gguf
```

`--spec-draft-n-max 3` means the drafter proposes up to three tokens per step. Each mode drew the pelican three times, with seeds 42, 43 and 44, and a 30,000-token budget so nothing got cut off.

## How much faster is it ?

<figure>
  <img src="{{ base_path }}/images/speculative-decoding-speed-by-mode.svg" alt="Horizontal bar chart of decode speed by mode at high reasoning effort. No speculation averages 33.4 tokens per second, draft-mtp 51.2 and draft-dflash2 44.5. Dots for the three seeds sit tightly around each bar, except one no-speculation run at 28.4 tokens per second.">
</figure>

| Mode | Seed | Tokens | Time | Speed | Drafts accepted |
|---|---:|---:|---:|---:|---:|
| No speculation | 42 | 13,791 | 486 s | 28.4 tok/s | - |
| No speculation | 43 | 9,161 | 256 s | 35.9 tok/s | - |
| No speculation | 44 | 15,171 | 423 s | 35.9 tok/s | - |
| draft-mtp | 42 | 14,945 | 293 s | 51.1 tok/s | 66% |
| draft-mtp | 43 | 6,191 | 119 s | 52.0 tok/s | 68% |
| draft-mtp | 44 | 19,008 | 376 s | 50.6 tok/s | 64% |
| draft-dflash2 | 42 | 14,251 | 328 s | 43.5 tok/s | 41% |
| draft-dflash2 | 43 | 5,879 | 129 s | 45.7 tok/s | 44% |
| draft-dflash2 | 44 | 20,493 | 463 s | 44.3 tok/s | 43% |

**MTP is the clear winner: about 51 tok/s against 36, so roughly 1.4x.** The no-speculation run on seed 42 came in at 28.4 tok/s for a reason I never pinned down - the other two runs on the same setup both did 35.9 - so I'm comparing against 36. DFlash-2 lands in between at about 1.2x.

The acceptance rate explains the gap. MTP's guesses were accepted about two times out of three. DFlash-2's were accepted about four times out of ten, so it spends more of every step drafting tokens that get thrown away. That's not a verdict on DFlash-2 in general. The drafter was trained against the full-precision model and I'm pairing it with a 3-bit one, and I didn't tune the draft length at all.

### Why you can't just compare wall times

Look at the token column again. Same prompt, same mode, and the model thought for anywhere between 5,879 and 20,493 tokens depending on the seed. The *fastest* run in the table, MTP on seed 43, finished in 119 seconds mostly because it happened to think less.

<figure>
  <img src="{{ base_path }}/images/speculative-decoding-time-vs-tokens.svg" alt="Scatter chart of wall time in seconds against tokens generated for every pelican run, coloured by mode. Points for each mode fall along a straight line through the origin; the fitted lines give about 34 tokens per second with no speculation, 40 for draft-dflash2 and 45 for draft-mtp. Runs with more tokens take proportionally longer.">
</figure>

Every run sits close to a straight line through zero. Wall time is just tokens divided by speed, and how many tokens you get is a property of the sample, not of the speculation mode. So compare tokens per second, never "how long did the pelican take".

### What about xhigh effort and short budgets ?

I first ran everything at reasoning effort `xhigh` with capped budgets, and it was less flattering. Here each mode generates exactly the same number of tokens, so time is a fair comparison:

| Budget | No speculation | draft-mtp | draft-dflash2 |
|---:|---:|---:|---:|
| 2,048 tokens | 55.9 s | **42.9 s** | 59.5 s |
| 4,096 tokens | 112.4 s | **86.6 s** | 124.0 s |
| 8,192 tokens | **225.9 s** | 238.0 s | 252.8 s |
| 16,384 tokens | 458.9 s | **423.6 s** | 485.8 s |

MTP was clearly faster on the short budgets but slightly slower at 8k, and DFlash-2 was *slower* than no speculation at every budget. I didn't get to the bottom of the difference from the `high` runs. Also, at `xhigh` the model wanted more than 16k tokens of thinking before it drew anything, so only one of those twelve runs produced a pelican at all. If you cap the budget on a reasoning model, you mostly measure how fast it thinks, not what it makes.

## Same seed, different pelican

Here are all nine pelicans. Rows are the mode, columns are the seed:

<figure>
  <img src="{{ base_path }}/images/speculative-decoding-pelican-grid.png" alt="A three by three grid of cartoon pelicans riding red bicycles, rendered from the model's SVG output. Rows are no speculation, draft-mtp and draft-dflash2; columns are seeds 42, 43 and 44. Every image shows a white pelican with an orange pouched beak on a red bicycle with spoked wheels, but the details differ in every cell: sun or no sun, a red or teal cap or none, crest feathers, body size, a bell on the handlebar, a fish in the beak.">
</figure>

If speculative decoding were *identical* to normal decoding, each column would be three copies of the same picture. Instead every cell is different. Seed 43 gives the bird a red cap with no speculation, no hat with MTP, and a teal cap with DFlash-2.

What I *don't* see is a quality pattern. All nine are recognisably a pelican on a bicycle - pouch, wing on the handlebar, legs on the pedals, chain, spokes. The weakest body shape is DFlash-2 on seed 44, and the most top-heavy bird is MTP on seed 42, but the no-speculation column has its quirks too. That's nine samples judged by eye, not a scored evaluation, but nothing here says speculation makes the drawings worse. It makes them *different*.

## So why is the pelican different ?

I went looking for the cause with a smaller experiment: the same prompt again, 1,024 tokens per run, with llama.cpp returning every generated token's ID and the model's top-5 probabilities at each step. Each mode ran the seed-42 request twice, seeds 43 and 44 once, and greedy decoding (always pick the most likely token) twice.

### It's not the dice

The first suspect was the random number generator. If speculation consumed random numbers differently, the same seed would naturally lead somewhere else.

It doesn't, at least not with llama.cpp's defaults. Unless you pass `--spec-draft-sampling probabilistic`, llama.cpp verifies drafts by **sample-and-match**: the big model samples every position with its own sampler and its own seeded random stream, exactly as it would without speculation, and a drafted token survives only if it equals what the big model sampled ([`common/sampling.cpp`](https://github.com/ggml-org/llama.cpp/blob/b13077/common/sampling.cpp#L698-L725), default in [`common.h`](https://github.com/ggml-org/llama.cpp/blob/b13077/common/common.h#L354)). The drafter's own probabilities are never used. So the random numbers line up token for token across modes.

The data agrees. Look at seed 43, at the 115th generated token, where the model is picking a coordinate digit:

| Mode | Candidate 1 | Candidate 2 | Sampled |
|---|---|---|---|
| No speculation | `3` - 0.3463 | `6` - 0.3455 | `6` (candidate 2) |
| Speculation | `6` - 0.3537 | `3` - 0.3325 | `3` (candidate 2) |

Both runs drew the same random number and landed on the *second* candidate. The candidates just swapped places, because their probabilities moved by about a percentage point.

And the clincher: **greedy decoding diverges too.** Greedy uses no random numbers at all, yet at token 134 the no-speculation run picks `ped` (0.54 against 0.46 for `cr`), while both speculative runs pick `cr` (0.61 against 0.39). Same prefix, same model, different top choice.

### It's the arithmetic

So the big model's probabilities themselves change when speculation is on. Across the tokens the runs shared before diverging, the no-speculation and speculative runs produced exactly the same probability for the chosen token only 0-11% of the time. The typical gap was 0.3-1.1 percentage points, occasionally much more.

The reason is batch shape. Without speculation the model processes one token per forward pass. With speculation it verifies the current token plus up to three guesses in one pass. llama.cpp's Metal backend picks different GPU kernels for different batch sizes: a dedicated small-batch kernel for 2-8 tokens on many quant types ([`ggml-metal-ops.cpp`](https://github.com/ggml-org/llama.cpp/blob/b13077/ggml/src/ggml-metal/ggml-metal-ops.cpp#L2857-L2885)), the matrix-matrix kernel above 8, and for the mixture-of-experts layers the matrix-matrix path only from 32 tokens ([`ggml-metal-common.cpp`](https://github.com/ggml-org/llama.cpp/blob/b13077/ggml/src/ggml-metal/ggml-metal-common.cpp#L35-L50)). Different kernels add up the same numbers in a different order, and floating-point addition isn't associative, so the last digits differ.

This isn't a bug report. When someone asked why `draft-mtp` changed their deterministic output, llama.cpp's maintainer answered: ["This is expected - we use different kernels for different batch sizes."](https://github.com/ggml-org/llama.cpp/issues/23335#issuecomment-4488338528) The Thinking Machines team's [Defeating Nondeterminism in LLM Inference](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/) makes the general case: the main source of "same input, different output" in LLM serving is that kernels aren't **batch-invariant**. There are similar open llama.cpp reports for quantized models on other backends ([#25618](https://github.com/ggml-org/llama.cpp/issues/25618), [#31472](https://github.com/ggml-org/llama.cpp/issues/31472)).

The differences compound. Every token's slightly different numbers feed the attention state that every later token reads, so the gap grows until two candidates are close enough to swap. In all four runs, the average gap over the second half of the shared tokens was larger than over the first half - between 1.3x and 9x larger. On a mixture-of-experts model there's one more amplifier I suspect but couldn't prove: each token is routed to 8 of 256 experts, and a tiny change can tip it to a different expert, which would explain the occasional jumps of several percentage points.

### The tell: both drafters split at the same token

This was my favourite result. Here's the token where each pair of modes first produced something different:

| Run | No spec vs MTP | No spec vs DFlash-2 | MTP vs DFlash-2 |
|---|---:|---:|---:|
| Seed 42 | 34 | 34 | 392 |
| Seed 43 | 115 | 115 | 692 |
| Seed 44 | 27 | 27 | never, in 1,024 |
| Greedy | 134 | 134 | never, in 1,024 |

Two completely different drafters - a layer inside the model and a separate diffusion model - leave the no-speculation path at **exactly the same token**, and pick the same alternative. Then they stay together for hundreds of tokens more. That only makes sense if the drafter isn't what changes the output. What changes it is the big model verifying in small batches, which both modes share. The two speculative modes eventually split when their acceptance patterns, and so their batch shapes, drift apart.

The same thing shows up in the full-length pelican runs: in all three seeds, MTP and DFlash-2 wrote the identical opening to their reasoning, and the no-speculation run had already gone its own way in the first sentence or two.

### Is it at least repeatable ?

Mostly. Running the same request twice on the same server gave bit-identical tokens and probabilities with no speculation and with DFlash-2, sampled or greedy. MTP was repeatable with greedy decoding but **not** with sampling: two seed-42 runs drafted a different number of tokens (1,155 against 1,113) and split at token 392, on a near-tie between `grip` (0.3067) and `grips` (0.3064). Something in the MTP draft path isn't deterministic run to run in this build, which changes the batch shapes and everything after. I haven't tracked down what.

## Does it matter ?

**For quality, I don't think so.** The speculative runs are still samples from the same model. The differences are the same kind you'd get from a different batch size, a different GPU or a different llama.cpp build. Nine pelicans showed no quality pattern by mode.

**For reproducibility, it absolutely does.** "Same seed, same output" holds only for the same model, quant, backend, build *and* speculation settings. If you're comparing prompts, running evals or writing regression tests against a local model, pin the whole configuration, and don't expect turning speculation on to keep your golden outputs.

**For benchmarking, it changes how you measure.** One sample per configuration tells you about the seed, not the configuration. Thinking length varied 3.5x between seeds here. Compare tokens per second, or run enough samples to average out the variation.

## What would I actually run ?

`--spec-type draft-mtp --spec-draft-n-max 3`. It's a free 1.4x on this laptop with no extra download, and it was faster than DFlash-2 in every configuration I tried. Speculation also helps more with greedy decoding: MTP's acceptance went from about 55% to 69% in the short runs, because the drafter's best guess matches a greedy target more often.

DFlash-2 isn't worth it on this setup, but I'd want to try a shorter draft length and a drafter matched to the quant before writing it off.

## Caveats

- One machine, one prompt, three seeds. The speed results were consistent across seeds, but this is a small sample.
- The quant is a 3.25-bit mixed-precision build. Issue reports suggest higher-precision weights diverge less.
- The DFlash-2 drafter is a community conversion, used without tuning.
- I didn't try `--spec-draft-sampling probabilistic`, which switches to the papers' rejection sampling and uses extra random draws - so it should diverge for an additional reason.

Speculative decoding gave me a faster model and taught me that "lossless" is a statement about the distribution, not about any one output. The pelican is still a pelican. It's just not *the same* pelican. :sweat_smile:
