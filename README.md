<div align="center">

# ⚡ Awesome Free AI Tools

### Curated by **Xyvara Labs** — premium open-source AI, honestly labelled

`🟣 XYVARA LABS` · `🔵 FREE & OPEN SOURCE` · `🟣 34 TOOLS · VERIFIED`

**No hype. No fake "free".** Every tool below links to its real GitHub repository,
with an honest note on what "free" actually costs you — a GPU, an API key,
a free-tier limit, or nothing at all.

Star counts were verified against GitHub at curation time and rounded down
(e.g. `12k+`). They move fast — treat them as a popularity signal, not a promise.

</div>

---

## 📑 Table of Contents

- [🎬 Video Generation](#-video-generation)
- [🎙️ Voice & Speech](#️-voice--speech)
- [🖼️ Image Generation](#️-image-generation)
- [⚙️ Automation & Workflows](#️-automation--workflows)
- [🤖 Agents & Bots](#-agents--bots)
- [🧠 Local LLMs](#-local-llms)
- [🕷️ Scraping & Web Data](#️-scraping--web-data)
- [💻 AI Coding](#-ai-coding)
- [🤝 Contributing](#-contributing)
- [📜 License Note](#-license-note)

> **How to read the tables:** `Free?` = what you pay to run it yourself.
> `Caveat` = the catch most lists hide. Always check the linked repo for the
> current license of both the code **and** any model weights — they can differ.

---

## 🎬 Video Generation

| Tool | What it does | Free? | Caveat |
|---|---|---|---|
| [Wan2.1](https://github.com/Wan-Video/Wan2.1) ⭐ 17k+ | Open large-scale text/image-to-video models | ✅ Free, self-hosted | Needs a serious NVIDIA GPU for full models; smaller variants are more forgiving |
| [Open-Sora](https://github.com/hpcaitech/Open-Sora) ⭐ 30k+ | Open video-generation pipeline aiming to democratise Sora-style production | ✅ Free, self-hosted | GPU-hungry; setup is research-grade, not one-click |
| [LivePortrait](https://github.com/KlingAIResearch/LivePortrait) ⭐ 19k+ | Animates a still portrait from a driving video | ✅ Free, self-hosted | GPU recommended; check model-weight terms before commercial use |
| [LTX-Video](https://github.com/Lightricks/LTX-Video) ⭐ 11k+ | Fast open video generation model + ComfyUI support | ✅ Free, self-hosted | Best results need a discrete GPU; quality varies with settings |

## 🎙️ Voice & Speech

| Tool | What it does | Free? | Caveat |
|---|---|---|---|
| [Piper](https://github.com/rhasspy/piper) ⭐ 11k+ | Fast, local neural text-to-speech | ✅ Free, runs on CPU | Voice quality depends on the voice model you pick |
| [Whisper](https://github.com/openai/whisper) ⭐ 115k+ | Robust speech-to-text in many languages | ✅ Free, self-hosted | Larger models need more RAM/GPU; CPU runs are slow |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) ⭐ 27k+ | Whisper transcription, much faster via CTranslate2 | ✅ Free, self-hosted | GPU gives the big speed-up; CPU still works |
| [Bark](https://github.com/suno-ai/bark) ⭐ 39k+ | Text-prompted generative audio / speech | ✅ Free, self-hosted | GPU strongly recommended; output can be unpredictable |
| [Coqui TTS](https://github.com/coqui-ai/TTS) ⭐ 46k+ | Deep-learning TTS toolkit, incl. voice cloning models | ✅ Free code, self-hosted | Some model weights carry their own (non-commercial) terms — read them |

## 🖼️ Image Generation

| Tool | What it does | Free? | Caveat |
|---|---|---|---|
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) ⭐ 153k+ | Node-graph diffusion GUI/API — image, video & audio pipelines | ✅ Free, self-hosted | GPU needed for practical speed; learning curve is real |
| [Stable Diffusion WebUI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) ⭐ 165k+ | The classic Stable Diffusion web interface | ✅ Free, self-hosted | NVIDIA GPU recommended; model checkpoints are separate downloads |
| [Fooocus](https://github.com/lllyasviel/Fooocus) ⭐ 54k+ | Beginner-friendly image generation — focus on the prompt | ✅ Free, self-hosted | Still wants a decent GPU; fewer knobs than ComfyUI by design |
| [InvokeAI](https://github.com/invoke-ai/InvokeAI) ⭐ 29k+ | Polished creative engine for image (and video) generation | ✅ Free, self-hosted | GPU recommended; some models have separate licenses |
| [Diffusers](https://github.com/huggingface/diffusers) ⭐ 35k+ | Hugging Face library for diffusion models in PyTorch | ✅ Free library | It's a library, not an app — you write the code; GPU for real use |

## ⚙️ Automation & Workflows

| Tool | What it does | Free? | Caveat |
|---|---|---|---|
| [n8n](https://github.com/n8n-io/n8n) ⭐ 215k+ | Visual workflow automation with native AI nodes, 400+ integrations | ✅ Free self-hosted (fair-code) | Fair-code license — free to self-host, not classic open source; cloud is paid. AI nodes need your own model/API key |
| [Dify](https://github.com/langgenius/dify) ⭐ 163k+ | Build agentic workflows & RAG pipelines in one workspace | ✅ Free self-hosted | Bring your own LLM API key (or local model); cloud tier is paid |
| [FormPine](https://github.com/qiayanai/formpine) | Prepare survey fields and check a form locally before publishing | ✅ Free local templates and validation (MIT-0) | Requires Node.js and an agent. Hosted use needs OAuth, Free allows 5 published forms. |
| [Flowise](https://github.com/FlowiseAI/Flowise) ⭐ 55k+ | Drag-and-drop builder for AI agents / LLM flows | ✅ Free self-hosted | Needs an LLM behind it — API key or local model |
| [Langflow](https://github.com/langflow-ai/langflow) ⭐ 157k+ | Visual builder + deployer for AI agents and workflows | ✅ Free self-hosted | Same deal: the model itself costs money or local GPU |

## 🤖 Agents & Bots

| Tool | What it does | Free? | Caveat |
|---|---|---|---|
| [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) ⭐ 188k+ | Autonomous AI agent platform | ✅ Free self-hosted | Burns LLM API credits fast if you point it at a paid model |
| [CrewAI](https://github.com/crewAIInc/crewAI) ⭐ 62k+ | Framework for role-playing multi-agent teams | ✅ Free framework | You supply the LLM (API key or local); agent loops = token spend |
| [LangChain](https://github.com/langchain-ai/langchain) ⭐ 151k+ | The agent-engineering framework / ecosystem | ✅ Free framework | Steep learning curve; model costs are on you |
| [AutoGen](https://github.com/microsoft/autogen) ⭐ 62k+ | Microsoft's framework for agentic AI apps | ✅ Free framework | Needs model access (API key or local endpoint) |

## 🧠 Local LLMs

| Tool | What it does | Free? | Caveat |
|---|---|---|---|
| [Ollama](https://github.com/ollama/ollama) ⭐ 191k+ | Run open LLMs locally with one command | ✅ Free, fully local | Speed/quality capped by your RAM/GPU; big models need big hardware |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) ⭐ 140k+ | LLM inference in C/C++ | ✅ Free, fully local | Command-line first; you manage model files yourself |
| [Open WebUI](https://github.com/open-webui/open-webui) ⭐ 162k+ | ChatGPT-style interface for Ollama / OpenAI-compatible APIs | ✅ Free self-hosted | It's only the interface — pair it with Ollama or an API key |
| [GPT4All](https://github.com/nomic-ai/gpt4all) ⭐ 77k+ | Run local LLMs on any device, desktop app included | ✅ Free, fully local | Smaller local models are not frontier quality; check per-model terms |

## 🕷️ Scraping & Web Data

| Tool | What it does | Free? | Caveat |
|---|---|---|---|
| [Firecrawl](https://github.com/firecrawl/firecrawl) ⭐ 224k+ | Turn websites into clean, LLM-ready data | ✅ Free self-hosted / free tier | Hosted API is credit-based after the free tier; respect sites' terms & robots |
| [Crawl4AI](https://github.com/unclecode/crawl4ai) ⭐ 89k+ | Open-source crawler/extractor built for AI agents (Apache-2.0 per repo) | ✅ Free self-hosted | Hosted cloud is separate/paid; you run the browser infra yourself |
| [browser-use](https://github.com/browser-use/browser-use) ⭐ 124k+ | Let AI agents drive a real browser | ✅ Free framework | Needs an LLM API key; automating sites may violate their ToS — your responsibility |
| [ScrapeGraphAI](https://github.com/ScrapeGraphAI/Scrapegraph-ai) ⭐ 33k+ | AI-powered Python scraper — describe what to extract | ✅ Free self-hosted | LLM calls cost money unless you run a local model |

## 💻 AI Coding

| Tool | What it does | Free? | Caveat |
|---|---|---|---|
| [Aider](https://github.com/Aider-AI/aider) ⭐ 50k+ | AI pair programming in your terminal, git-aware | ✅ Free tool | Bring your own model API key (or local model) — tokens cost money |
| [Continue](https://github.com/continuedev/continue) ⭐ 36k+ | Open-source coding agent for your IDE | ✅ Free tool | Model access is BYO key / local |
| [Cline](https://github.com/cline/cline) ⭐ 72k+ | Autonomous coding agent — IDE extension, CLI or SDK | ✅ Free tool | API-key model costs apply; it can run commands — supervise it |
| [OpenHands](https://github.com/OpenHands/OpenHands) ⭐ 96k+ | AI-driven software development agent | ✅ Free self-hosted | Needs an LLM behind it; give it a sandbox, not your main machine |

---

## 🤝 Contributing

Found a genuinely free AI tool that belongs here? Open a pull request with:

1. A link to the **real GitHub repository** (no landing-page-only tools).
2. One honest line on what it does.
3. The catch: GPU needed? API key needed? Free-tier limit? License restriction?

Tools that are only "free" behind a credit card, or whose core is closed-source
with a demo repo, will not be merged. Quality over quantity — that's the point
of an awesome list.

## 📜 License Note

This list itself is a curation; each linked project keeps its own license.
Where a license is stated above (e.g. n8n's fair-code terms, Crawl4AI's
Apache-2.0), it is taken from the project's own repository description —
always confirm the current license, including separate model-weight terms,
in the linked repo before commercial use.

---

<div align="center">

**⚡ Xyvara Labs** — build premium, ship honest.

*Star the repo if it saved you from a fake-"free" tool.*

</div>
