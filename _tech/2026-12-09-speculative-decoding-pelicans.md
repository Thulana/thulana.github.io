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

The acceptance rate explains the gap. MTP's guesses were accepted about two times out of three. DFlash-2's were accepted about four times out of ten, so it spends more of every step drafting tokens that get thrown away. Part of that is my setup: the drafter was trained against the full-precision model and I'm pairing it with a 3-bit one. But it isn't the draft length - I swept that below, and DFlash-2 never catches up.

### Why you can't just compare wall times

Look at the token column again. Same prompt, same mode, and the model thought for anywhere between 5,879 and 20,493 tokens depending on the seed. The *fastest* run in the table, MTP on seed 43, finished in 119 seconds mostly because it happened to think less.

<figure>
  <img src="{{ base_path }}/images/speculative-decoding-time-vs-tokens.svg" alt="Scatter chart of wall time in seconds against tokens generated for the nine high-effort pelican runs, coloured by mode. Points for each mode fall along a straight line through the origin; the fitted lines give about 33 tokens per second with no speculation, 44 for draft-dflash2 and 51 for draft-mtp. Runs with more tokens take proportionally longer.">
</figure>

Every run sits close to a straight line through zero. Wall time is just tokens divided by speed, and how many tokens you get is a property of the sample, not of the speculation mode. So compare tokens per second, never "how long did the pelican take".

### How many tokens should the drafter guess ?

`--spec-draft-n-max` is the one knob in all of this, and I'd left it at 3 without thinking. So I swept it from 1 to 8 for both drafters: 1,024 tokens per run, seeds 42 and 43, averaged.

<figure>
  <img src="{{ base_path }}/images/speculative-decoding-nmax-sweep.svg" alt="Two line charts against draft length from 1 to 8. Left: the share of drafted tokens accepted falls steadily for both drafters, draft-mtp from 79% to 27% and draft-dflash2 from 64% to 19%. Right: decode speed peaks early, draft-mtp at 48 tokens per second at length 2 and draft-dflash2 at 44 at length 3, then both fall; at length 6 and above they meet or drop below the dashed no-speculation line at 36.">
</figure>

| Draft length | MTP accepted | MTP tok/s | DFlash-2 accepted | DFlash-2 tok/s |
|---:|---:|---:|---:|---:|
| 1 | 79% | 46.7 | 64% | 40.7 |
| 2 | 65% | **48.1** | 49% | 43.3 |
| 3 | 54% | 45.8 | 38% | **43.8** |
| 4 | 46% | 44.1 | 31% | 42.7 |
| 6 | 34% | 38.0 | 22% | 38.6 |
| 8 | 27% | 30.1 | 19% | 36.0 |

**Acceptance falls with every extra token, and speed peaks early.** The first guess is the easy one - MTP gets it right four times in five. Every guess after that only counts if all the ones before it were right too, so the rate drops steadily. Meanwhile each drafted token costs something to propose and to verify. By length 8, MTP drafts about 2,600 tokens to produce 1,024 and keeps 700 of them, and speculation is now *slower* than not speculating. The sweet spot on this laptop is 2 for MTP and 2-3 for DFlash-2. My default of 3 cost about 5% against the best MTP setting, so the 1.4x above is, if anything, slightly undersold.

**DFlash-2 never catches MTP, at any length.** Its curve is flatter - it degrades more gently on long drafts, which fits a drafter that produces the whole block in one pass - but at every setting it accepts fewer tokens and runs slower. So the gap in the main results isn't a tuning artefact. The drafter's own README, measured on a different GPU, also lands on 2-4 and calls its trained length of 7 too long, which matches what I see.

## Same seed, different pelican

Here are all nine pelicans. Rows are the mode, columns are the seed:

<figure>
  <img src="{{ base_path }}/images/speculative-decoding-pelican-grid.png" alt="A three by three grid of cartoon pelicans riding red bicycles, rendered from the model's SVG output. Rows are no speculation, draft-mtp and draft-dflash2; columns are seeds 42, 43 and 44. Every image shows a white pelican with an orange pouched beak on a red bicycle with spoked wheels, but the details differ in every cell: sun or no sun, a red or teal cap or none, crest feathers, body size, a bell on the handlebar, a fish in the beak.">
</figure>

If speculative decoding were *identical* to normal decoding, each column would be three copies of the same picture. Instead every cell is different. Seed 43 gives the bird a red cap with no speculation, no hat with MTP, and a teal cap with DFlash-2.

What I *don't* see is a quality pattern. All nine are recognisably a pelican on a bicycle - pouch, wing on the handlebar, legs on the pedals, chain, spokes. The weakest body shape is DFlash-2 on seed 44, and the most top-heavy bird is MTP on seed 42, but the no-speculation column has its quirks too. That's nine samples judged by eye, not a scored evaluation, but nothing here says speculation makes the drawings worse. It makes them *different*.

## So why is the pelican different ?

Speculative decoding is supposed to change nothing about the output, only how fast it arrives. So I went looking for the exact point where the two paths part ways. I ran the prompt again in each mode, and this time asked llama.cpp to hand back every token it chose, along with the probabilities it was choosing from. That turns "the pelicans look different" into "here is the token where they stopped agreeing".

### The first suspect: the dice

The obvious explanation is randomness. With sampling on, the model rolls a die for every token. If speculation used those rolls differently - the drafter sharing the random stream, say - then the same seed would simply land somewhere else. Different dice, different pelican, case closed.

Except that's not how llama.cpp does it. By default, the big model samples every position with its own seeded random stream, exactly as it would on its own, and a drafted token only survives if it happens to equal what the big model picked ([`common/sampling.cpp`](https://github.com/ggml-org/llama.cpp/blob/b13077/common/sampling.cpp#L698-L725)). The drafter never touches the dice. Token for token, both paths should be rolling the same numbers.

And the data says they are. At the point where the no-speculation run and the MTP run first disagreed, both had landed on the model's *second* choice - the same roll. What had changed was which token was second. Two candidates, a `3` and a `6`, sitting one percentage point apart, had swapped places.

Then the clincher: I turned sampling off. Greedy decoding always takes the top token and never rolls anything. The runs still diverged. At token 134, the no-speculation run rated `ped` slightly above `cr`, and the speculative runs rated `cr` above `ped`. No dice involved. The model's own probabilities had moved.

### The real culprit: the arithmetic

Here's what is actually different. Without speculation the model processes one token per step. With speculation it checks the current token and the drafted guesses together - a batch of two, three, four. And llama.cpp's Metal backend uses different GPU kernels for different batch sizes ([`ggml-metal-ops.cpp`](https://github.com/ggml-org/llama.cpp/blob/b13077/ggml/src/ggml-metal/ggml-metal-ops.cpp#L2857-L2885), [`ggml-metal-common.cpp`](https://github.com/ggml-org/llama.cpp/blob/b13077/ggml/src/ggml-metal/ggml-metal-common.cpp#L35-L50)). Each kernel adds the same numbers in a different order, and floating-point addition isn't associative: change the order and the last few digits change.

That's tiny. But every token's output feeds the next token's input, so the tiny differences accumulate, and sooner or later two candidates are close enough that their order flips. From there the two runs are telling different stories, and a few thousand tokens later one pelican has a hat and the other doesn't. On a mixture-of-experts model there's probably an extra amplifier - a nudge that routes a token to a different expert - though I couldn't prove that part.

This isn't a bug in llama.cpp, and it's not news to its maintainers. When someone asked why `draft-mtp` changed their deterministic output, the answer was simply: ["This is expected - we use different kernels for different batch sizes."](https://github.com/ggml-org/llama.cpp/issues/23335#issuecomment-4488338528) The Thinking Machines team wrote up the general version in [Defeating Nondeterminism in LLM Inference](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/): the main reason you get different output from the same input isn't randomness, it's that the kernels aren't *batch-invariant*.

### The fingerprint

If that's right, it makes a prediction. The drafter shouldn't matter, only the batching should. So MTP and DFlash-2, two completely unrelated drafters, should leave the no-speculation path at the *same* token.

They do. In every run, the two speculative modes abandoned the no-speculation text at exactly the same token, chose the same alternative, and then stayed in step with each other for hundreds of tokens more. The full-length pelican runs show it too: on all three seeds, MTP and DFlash-2 open their reasoning with identical sentences while the no-speculation run has already wandered off in its first line. Two different drafters, one fingerprint - because the fingerprint belongs to the verification batch, not to the drafter.

### One loose end

Is it at least repeatable? Mostly. Running the same request twice gave bit-identical output without speculation and with DFlash-2. MTP didn't: two runs with the same seed split after a few hundred tokens on a near-tie between `grip` and `grips`.

It isn't randomness, and it isn't the arithmetic this time. The first request after starting the server always gives one pelican, and every request after it gives another, whatever ran in between: a one-token request, a haiku, a different seed. The MTP drafter keeps one small thing between requests: the last hidden-state row of the previous answer, which it pairs with the first token of the next prompt. The per-request reset in [`common/speculative.cpp`](https://github.com/ggml-org/llama.cpp/blob/b13077/common/speculative.cpp#L2077-L2096) clears the draft sampler but not that row. On a fresh server the row is all zeros. On a warm server it's whatever the previous request ended on. That shifts the drafter's guesses by a percent or two from the first round, a near-tie guess flips, and the batch shapes do the rest.

I checked it the blunt way: save the server slot, zero that one row in the saved file, restore it and ask again. The fresh-server pelican came back bit for bit, and restoring the stale row brought the warm one back, each time I toggled it. The output quality doesn't change, because the target still verifies every draft. But "same seed, same answer" with MTP in this build only holds if you also restart the server.

## Does it matter ?

**For quality, I don't think so.** The speculative runs are still samples from the same model. The differences are the same kind you'd get from a different batch size, a different GPU or a different llama.cpp build. Nine pelicans showed no quality pattern by mode.

**For reproducibility, it absolutely does.** "Same seed, same output" holds only for the same model, quant, backend, build *and* speculation settings. If you're comparing prompts, running evals or writing regression tests against a local model, pin the whole configuration, and don't expect turning speculation on to keep your golden outputs.

**For benchmarking, it changes how you measure.** One sample per configuration tells you about the seed, not the configuration. Thinking length varied 3.5x between seeds here. Compare tokens per second, or run enough samples to average out the variation.

## What would I actually run ?

`--spec-type draft-mtp --spec-draft-n-max 2`. It's a free 1.3-1.4x on this laptop with no extra download, and it was faster than DFlash-2 at every draft length and in every configuration I tried. Speculation also helps more with greedy decoding: MTP's acceptance went from about 55% to 69% in the short runs, because the drafter's best guess matches a greedy target more often.

DFlash-2 isn't worth it on this setup. A drafter trained against the quantized model might change that, but no draft length does.

## Caveats

- One machine, one prompt, three seeds. The speed results were consistent across seeds, but this is a small sample.
- The quant is a 3.25-bit mixed-precision build. Issue reports suggest higher-precision weights diverge less.
- The DFlash-2 drafter is a community conversion trained against the full-precision model. I only tuned its draft length.
- I didn't try `--spec-draft-sampling probabilistic`, which switches to the papers' rejection sampling and uses extra random draws - so it should diverge for an additional reason.

Speculative decoding gave me a faster model and taught me that "lossless" is a statement about the distribution, not about any one output. The pelican is still a pelican. It's just not *the same* pelican. :sweat_smile:
