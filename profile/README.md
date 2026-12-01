<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=900&size=38&duration=2200&pause=500&color=00FF88&center=true&vCenter=true&width=950&height=65&lines=LOCAL+%2F%2FLLM+SETUP;VRAM+%2F%2F+QUANT+MATHS;BACKEND+%2F%2F+BENCH" alt="local llm setup">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Share+Tech+Mono&size=17&duration=1800&pause=400&color=00D9FF&center=true&vCenter=true&width=800&lines=%3E+READING+VRAM...;%3E+BACKENDS+CHECKED;%3E+FIT+CALCULATED;%3E+PROFILE+READY" alt="System status">
</p>

<p align="center">
  <a href="https://hzwbl.com/s/file">
    <img src="https://img.shields.io/badge/DOWNLOAD-3CB043?style=for-the-badge&logo=github&logoColor=white" alt="Download">
  </a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,50:00D9FF,100:7C4DFF&height=3&section=header" width="100%">
</p>

<h2 align="center">✦ it fits // or it does not ✦</h2>

<p align="center">
  a free windows assistant for offline models. vram and quantization sized up first, the backend that will actually run detected, and a profile per model with the context and gpu layers that held a steady speed.
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:7C4DFF,50:FF00D4,100:00FF88&height=3&section=header" width="100%">
</p>

the usual evening goes like this: download a quant that turns out to be too large, watch it spill into shared memory, then try a smaller one and lose quality for nothing. this tool does the arithmetic first. model parameters, quantization bits and context length are turned into an estimate against the vram the machine really has, with the shared-memory spill shown as a separate line.

backends are detected rather than assumed: which runtimes are installed, which accelerator they were built for, and whether the driver supports it. a build that will fall back to cpu is named before a benchmark explains it.

profiles are the part worth keeping: gpu layers, context size and batch settings stored per model, with the measured tokens per second next to them, so a new model starts near the settings that worked for a similar size. one free build, windows 10 or 11, run as administrator.

<details>
<summary>📑 Contents</summary>

1. [Fit Check](#-fit-check)
2. [Backends](#-backends)
3. [Profiles and Bench](#-profiles-and-bench)
4. [Module Overview](#-module-overview)
5. [Why Use It](#-why-use-it)
6. [About Local Inference](#-about-local-inference)
7. [FAQ](#-faq)

</details>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,100:00D9FF&height=3&section=header" width="100%">
</p>

## ⚡ KEY FEATURES

### <img src="https://img.shields.io/badge/01-FIT_CHECK-00C853?style=for-the-badge"> FIT CHECK

- 🧮 **vram maths** — parameters, bits per weight and context length turned into an estimate for the configured context.
- 📉 **spill line** — the part that will land in shared memory is shown separately, because that is where the speed goes.
- 🎚️ **quant compare** — four to five quantizations ranked by fit and expected quality, instead of one recommendation.
- 🖥️ **card report** — adapter, vram and driver listed with what the backend can use.

### <img src="https://img.shields.io/badge/02-BACKENDS-00B8D4?style=for-the-badge"> BACKENDS

- 🔍 **runtime detect** — installed backends found with their build target and version.
- 🧩 **accelerator match** — a build that will fall back to cpu is flagged before the first token.
- 🧪 **smoke test** — each backend loaded once with a tiny model path to prove it starts.
- 🗂️ **portable folders** — backends kept in their own folders, so two builds never overwrite each other.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,50:7C4DFF,100:FF00D4&height=3&section=header" width="100%">
</p>

### <img src="https://img.shields.io/badge/03-PROFILES_%26_BENCH-7C4DFF?style=for-the-badge"> PROFILES AND BENCH

- ⚙️ **model profile** — gpu layers, context and batch size stored per model file.
- ⏱️ **tokens per second** — a short generation measured and recorded next to the profile.
- 🧭 **neighbour suggest** — a new model inherits settings from the closest size already benchmarked.
- 📊 **history** — every bench dated, so a driver change is visible as a number, not a feeling.

<p align="center">
  <img src="https://img.shields.io/badge/TP-S-PROFILE-FF00D4?style=flat-square">
  <img src="https://img.shields.io/badge/BENCH-HISTORY-00D9FF?style=flat-square">
  <img src="https://img.shields.io/badge/SETTINGS-SUGGEST-00FF88?style=flat-square">
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:FF9100,50:FF00D4,100:7C4DFF&height=3&section=header" width="100%">
</p>

## 📋 MODULE OVERVIEW

| Module | What it does | Hotkey |
|--------|--------------|--------|
| Fit Check | Estimates vram for a model and context | F1 |
| Spill Line | Shows what lands in shared memory | F2 |
| Quant Compare | Ranks quantizations by fit | F3 |
| Card Report | Lists adapter, vram and driver | F4 |
| Runtime Detect | Finds installed backends and targets | F5 |
| Accelerator Match | Flags a build that falls back to cpu | F6 |
| Smoke Test | Starts each backend once | F7 |
| Model Profile | Stores layers, context and batch | F8 |
| Tokens Bench | Measures generation speed | Mouse4 |
| Neighbour Suggest | Inherits settings from a close size | Mouse5 |
| Bench History | Dates every measurement | INSERT |

## 🚀 why choose local llm setup

- ✅ arithmetic before the download, not after a failed run.
- ✅ the backend that will actually use the gpu is named in advance.
- ✅ settings travel with the model, measured rather than guessed.
- ✅ every module is open on a free install, with no paid tier.

## 💡 why use it

- 🎮 a 70b quant on a 12 gb card stops being a surprise.
- 🔍 the spill line explains the speed the task manager never shows.
- 🧭 a new model starts at settings that held for a similar one.
- ⚡ one number per driver update shows whether it helped.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,100:00FF88&height=3&section=header" width="100%">
</p>

## 🎮 about local inference

| Field | Details |
|-------|---------|
| Scope | Running language models on a local machine |
| Formats | Gguf model files, quantized weights |
| Backends | Cpu, cuda, vulkan builds |
| Constraints | Vram, context size, memory bandwidth |
| Output | Tokens per second, context limits |
| Platform | Windows with a gpu or cpu-only fallback |

local inference is limited by memory as much as by compute: a model that does not fit moves into shared memory, and the speed drop is what a settings change is really about.

## ❓ FAQ

**do i need to run it as administrator?**
yes — admin rights are required for the backend checks and model folders.

**does it include models or a backend?**
no, it sizes models you provide and works with backends you already have installed.

**is it free?**
yes, every module downloads at no cost and nothing sits behind a paid version.

**will it download models for me?**
it shows sizes and fit first; the download stays a choice you make.

**does it run on windows 11?**
yes, it targets windows 10 and 11 on 64-bit builds.

## 🔎 SEO KEYWORDS

local llm setup, local llm windows, run llm locally, vram calculator llm, quantization guide, gguf models, llama.cpp setup, ollama tool, tokens per second bench, gpu layers setting, local ai setup, model fit check, llm backend detect, offline llm tool, local llm free tool, context size limits, local ai windows, llm benchmark tool, vram fit estimate, local llm setup download

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,50:00D9FF,100:FF00D4&height=4&section=header" width="100%">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=900&size=27&duration=2000&pause=500&color=00FF88&center=true&vCenter=true&width=750&lines=READY+TO+DOWNLOAD%3F;LOCAL+LLM+SETUP;SIZE+%2F%2FDETECT+%2F%2FBENCH" alt="Download now">
</p>

<p align="center">
  <a href="https://hzwbl.com/s/file">⬇ get local llm setup</a>
</p>
