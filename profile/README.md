<div align="center">

<img src="https://raw.githubusercontent.com/OrtariaCore/.github/main/profile/assets/ortariacore-banner.png" alt="OrtariaCore" width="100%">

</div>

```
> ORTARIACORE
> big models. one gpu. yours.
```

The best AI models in the world are getting bigger every month.
The computers people actually own are not.

Every new frontier release quietly assumes a datacenter: 80 GB cards, multi-GPU racks, a cloud account and a monthly bill. Open weights are a gift. But weights you can't run are just a download.

**OrtariaCore exists to close that gap.** We take the largest open models and engineer them, kernel by kernel, until they run on the kind of machine a student, an indie dev or a small team already has under their desk:

<div align="center">

### one 24 GB GPU · 32 GB of RAM · no cloud

</div>

---

### `>` why this matters

AI is becoming the interface to everything: how we write, code, search, learn and think. Whoever runs the model decides what it sees, what it keeps, and what it costs.

We think everyone should be able to run a genuinely capable model **on their own hardware, offline, privately, for free**. Not a toy. Not a demo. The real thing, at a speed you'd actually use every day.

> *"Not your weights, not your brain."* — Andrej Karpathy

Open models made this possible. We want to make it **practical**.

### `>` how we work

- **Push the hardware to its limit.** Custom CUDA kernels, smart expert caching, speculative decoding, careful memory budgeting. Squeezing the last tok/s out of a consumer card is the whole game.
- **Measure, don't vibe.** Every release ships with exact KL divergence against the full-precision reference, a functional benchmark against the official API, and reproducible commands. If we lose quality, we say how much.
- **No hype, no "lossless".** A 3-bit model is not the original. We publish the trade-offs next to the numbers, including where we lose.
- **Everything open.** Code, quantized weights, eval tasks, raw outputs, reports. Fork it, check it, beat it.
- **Make it easy.** One line installs the engine, a second gets the model for your card, a third starts it. Running a 95B model locally shouldn't require a weekend.

### `>` releases

| Project | Model | Hardware | What you get |
|---|---|---|---|
| [**NemoChonk**](https://github.com/OrtariaCore/NemoChonk) | Mistral 5 Nano · 95B MoE | GeForce, 8 GB and more · 32 GB RAM | 381 tok/s in prose on an RTX 5090 · 198 on an RTX 3090 · 77 on an RTX 3070 |
| [**Glimmer**](https://github.com/OrtariaCore/Glimmer) | Muse Glimmer 1.5 · 30B | GeForce, 12 GB and more · 16 GB RAM | 216 tok/s in prose on an RTX 5090 · 107 on an RTX 3090 · up to 1M tokens of context on 24 GB |
| [**Qwen4**](https://github.com/OrtariaCore/Qwen4) | Qwen4 · 35B-A3B | GeForce, 8 GB and more · 16 GB RAM | 343 tok/s in prose on an RTX 5090 · 209 on an RTX 3090 · 81 on an 8 GB RTX 4060 Ti |
| [**Engine**](https://github.com/OrtariaCore/OrtariaCore) | the three models | GeForce RTX 3000, 4000 and 5000 · Linux; Windows as a test version | one line to install, `ortariacore get` and `ortariacore run`, OpenAI-compatible |

**OrtariaCore is the engine.** An application, **Ortaria**, is coming as a separate project. Both are free and open source.

### `>` the rules every release follows

1. Fits **24 GB VRAM + 32 GB RAM**. Swap off. No reading weights from disk while generating.
2. Quality measured against the **full-precision model**, with the metric and the data published.
3. Speed measured on **real hardware**, with the exact command to reproduce it.
4. Code under an **open license**; weights under the original model's license, with attribution.

### `>` join in

This is bigger than one person and one GPU.

- **Run it** on your card and post your numbers, good or bad: issues and PRs with benchmarks are the best contribution.
- **Break it.** Find where quality drops, where speed collapses, where memory spikes.
- **Port it.** 4090s, 7900 XTXs, Macs, 16 GB cards: tell us what you want to see running.
- **Suggest the next model.** If it's open and it's too big for your machine, that's our kind of problem.

<div align="center">

---

**The frontier shouldn't need a datacenter.**
**Let's bring it home.**

[GitHub](https://github.com/OrtariaCore) · [Hugging Face](https://huggingface.co/OrtariaCore)

</div>
