# Awesome Free Local AI ![Awesome](https://awesome.re/badge.svg)

> A curated list of **100% free, open-source AI tools, apps, and models** that run **locally on your own PC**. No API keys, no subscriptions, no cloud tracking.

Contributions are very welcome! Check [CONTRIBUTING.md](CONTRIBUTING.md) and open a Pull Request to add your favorite local AI tool.

---

## Contents

- [Runners & GUIs (Easy Start)](#runners--guis-easy-start)
- [Inference Engines (CLI / Devs)](#inference-engines-cli--devs)
- [Open-Weights Models (by VRAM / RAM)](#open-weights-models-by-vram--ram)
- [Local Coding Assistants](#local-coding-assistants)
- [Image, Video & Audio Generation](#image-video--audio-generation)
- [Speech-to-Text & Voice](#speech-to-text--voice)
- [Local RAG & Chat with Docs](#local-rag--chat-with-docs)
- [Contributing](#contributing)

---

## Runners & GUIs (Easy Start)

* [Ollama](https://ollama.com/) — Run Llama, Qwen, DeepSeek, and more locally with a single command.
* [LM Studio](https://lmstudio.ai/) — Clean desktop GUI to search, download, and chat with local GGUF models.
* [Jan](https://jan.ai/) — Open-source ChatGPT alternative that runs 100% offline on Windows, macOS, and Linux.
* [Open WebUI](https://github.com/open-webui/open-webui) — Self-hosted, feature-rich web interface for Ollama and OpenAI-compatible APIs.
* [GPT4All](https://www.nomic.ai/gpt4all) — Privacy-focused desktop app to run local LLMs even without a dedicated GPU.

## Inference Engines (CLI / Devs)

* [llama.cpp](https://github.com/ggml-org/llama.cpp) — Fast, lightweight LLM inference in pure C/C++ for CPUs and GPUs.
* [KoboldCpp](https://github.com/LostRuins/koboldcpp) — Single-file executable based on llama.cpp with a built-in web UI.
* [vLLM](https://github.com/vllm-project/vllm) — High-throughput serving engine for local/self-hosted GPUs.
* [SGLang](https://github.com/sgl-project/sglang) — Fast structured generation and serving runtime.

## Open-Weights Models (by VRAM / RAM)

**Low Specs (4–8 GB VRAM / CPU friendly)**
* [Llama 3.2 (1B / 3B)](https://huggingface.co/meta-llama) — Ultra-fast lightweight models for basic tasks and mobile/laptops.
* [Qwen 2.5 / Qwen 3 Small](https://huggingface.co/Qwen) — Strong multilingual and coding performance in compact sizes.
* [Gemma 2 / 3 Small](https://huggingface.co/google) — Compact open models by Google.
* [Phi-4 Mini](https://huggingface.co/microsoft) — Microsoft's small reasoning-focused model.

**Mid-Range GPUs (8–16 GB VRAM)**
* [DeepSeek-R1 Distill (7B / 8B / 14B)](https://huggingface.co/deepseek-ai) — Distilled reasoning models runnable on consumer GPUs.
* [Mistral Small](https://huggingface.co/mistralai) — Fast, capable general-purpose open model.

## Local Coding Assistants

* [Continue](https://github.com/continuedev/continue) — Open-source AI code assistant for VS Code and JetBrains, works seamlessly with Ollama.
* [Aider](https://github.com/Aider-AI/aider) — Open-source AI pair programmer in your terminal supporting local models.
* [Cline](https://github.com/cline/cline) — Autonomous coding agent extension for VS Code compatible with local endpoints.

## Image, Video & Audio Generation

* [ComfyUI](https://github.com/comfyanonymous/ComfyUI) — Node-based GUI for Stable Diffusion, Flux, and local video models.
* [Fooocus](https://github.com/lllyasviel/Fooocus) — Minimal, easy-to-use image generation UI inspired by Midjourney.
* [Stable Diffusion WebUI Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge) — Optimized fork of Automatic1111 with better VRAM management.

## Speech-to-Text & Voice

* [whisper.cpp](https://github.com/ggml-org/whisper.cpp) — C/C++ port of OpenAI's Whisper for fast offline transcription.
* [Kokoro](https://github.com/hexgrad/kokoro) — Lightweight, high-quality open-weight Text-to-Speech model.
* [Piper](https://github.com/rhasspy/piper) — Fast, local neural text-to-speech system.

## Local RAG & Chat with Docs

* [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) — All-in-one desktop app to chat with your PDFs, code, and documents locally.
* [PrivateGPT](https://github.com/zylon-ai/private-gpt) — Interact with your documents privately with 100% offline capability.

---

## Contributing

Found a great free, open-source local AI tool missing from this list?
1. Fork this repository.
2. Add your link in the right category following the format: `* [Name](url) — Short description.`
3. Open a Pull Request!
