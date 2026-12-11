![RIP AI Subscriptions — 66 free alternatives](banner.svg)

[![Follow @h100envy](https://img.shields.io/badge/Follow-%40h100envy-161b22?logo=x)](https://x.com/h100envy)  [![Browse AI Leak](https://img.shields.io/badge/AI_Leak-Free_directory-b5f7bc)](https://aileak.zip/free)

# RIP AI Subscriptions

Find a free way to do the part of a paid AI workflow you actually use. Pick a category, find your task, then follow the tool name to its official site or repository.

[Chat (17)](#chat) · [Code (9)](#code) · [Image (11)](#image) · [Voice (9)](#voice) · [Music (5)](#music) · [Video (7)](#video) · [Writing (1)](#writing) · [Search (4)](#search) · [Notes (3)](#notes)

**Hosted** means a provider offers access subject to its quotas or eligibility rules. **Local** means the software runs on your hardware. Model licenses govern how you can use the weights and outputs. The paid column identifies a comparable task. API entries compare metered services.

### Take the data with you

[JSON for agents](alternatives.json) · [CSV for spreadsheets](alternatives.csv) · [Source directory](https://aileak.zip/free)

List local voice tools and their official URLs with jq.

```sh
jq -r ' .[] | select(.category == "Voice" and .access == "local") | [.alternative, .url] | @tsv' alternatives.json
```

## Chat

| Task | Paid option | Free alternative | Free access |
| --- | --- | --- | --- |
| Chat with hosted open models | Claude Pro | [HuggingChat](https://huggingface.co/chat) | **Hosted** · Uses the free account’s inference credits. |
| Test prompts and structured outputs | ChatGPT Plus | [Google AI Studio](https://aistudio.google.com) | **Hosted** · Included usage is limited by the provider. |
| Draft and revise everyday messages | ChatGPT Plus | [Gemini](https://gemini.google.com) | **Hosted** · Included usage is limited by the provider. |
| Review a document in conversation | Claude Pro | [Claude](https://claude.ai) | **Hosted** · Included usage is limited by the provider. |
| Brainstorm with Mistral models | Claude Pro | [Le Chat](https://chat.mistral.ai) | **Hosted** · Included usage is limited by the provider. |
| Work through reasoning questions | Claude Pro | [DeepSeek Chat](https://chat.deepseek.com) | **Hosted** · Included usage is limited by the provider. |
| Chat across languages | ChatGPT Plus | [Qwen Chat](https://chat.qwen.ai) | **Hosted** · Included usage is limited by the provider. |
| Ask a general-purpose assistant | ChatGPT Plus | [Microsoft Copilot](https://copilot.microsoft.com/) | **Hosted** · Included usage is limited by the provider. |
| Ask questions in a private chat | ChatGPT Plus | [DuckDuckGo AI Chat](https://duck.ai) | **Hosted** · Included usage is limited by the provider. |
| Compare anonymous model responses | ChatGPT Plus | [Arena](https://arena.ai/) | **Hosted** · Included usage is limited by the provider. |
| Prototype low-latency LLM calls | Paid LLM API usage | [Groq](https://groq.com) | **Hosted** · Included usage is limited by the provider. |
| Route requests to free models | Paid LLM API usage | [OpenRouter](https://openrouter.ai) | **Hosted** · Select a zero-price model or the free router. |
| Try model endpoints before deployment | Paid LLM API usage | [NVIDIA NIM](https://build.nvidia.com) | **Hosted** · Developer Program access for prototyping. |
| Serve model predictions from a Worker | Paid LLM API usage | [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/) | **Hosted** · Included usage is limited by the provider. |
| Measure token streaming speed | Paid LLM API usage | [Cerebras Cloud](https://cloud.cerebras.ai) | **Hosted** · Included usage is limited by the provider. |
| Experiment with hosted inference | Paid LLM API usage | [SambaNova Cloud](https://cloud.sambanova.ai) | **Hosted** · Choose the Free plan. |
| Prototype a Mistral API integration | Paid LLM API usage | [Mistral API](https://docs.mistral.ai) | **Hosted** · Use Free mode with its organization-level limits. |

## Code

| Task | Paid option | Free alternative | Free access |
| --- | --- | --- | --- |
| Edit code inside your editor | Cursor Pro | [Continue](https://github.com/continuedev/continue) | **Local** · Connect a local model for free inference. |
| Delegate a multi-file edit | Cursor Pro | [Cline](https://github.com/cline/cline) | **Local** · Connect a local model for free inference. |
| Pair-program in a terminal | Cursor Pro | [Aider](https://github.com/Aider-AI/aider) | **Local** · Connect a local model for free inference. |
| Edit a selection with a local model | Cursor Pro | [Zed](https://zed.dev) | **Local** · Connect a local model for free inference. |
| Serve inline code completions | GitHub Copilot Pro | [Tabby](https://github.com/TabbyML/tabby) | **Local** · Connect a local model for free inference. |
| Automate a development task | Cursor Pro | [Goose](https://github.com/aaif-goose/goose) | **Local** · Connect a local model for free inference. |
| Work on a repository from the terminal | Cursor Pro | [OpenAI Codex CLI](https://github.com/openai/codex) | **Local** · Use the local OSS provider with a downloaded model. |
| Run a coding session from the terminal | Cursor Pro | [Google Antigravity CLI](https://antigravity.google/docs/cli/gcli-migration) | **Hosted** · Individual plan with usage limits. |
| Review pull requests for an eligible open-source project | Cursor Pro | [Qodo for Open Source](https://www.qodo.ai/pricing/) | **Hosted** · Eligible open-source projects apply for approval. |

## Image

| Task | Paid option | Free alternative | Free access |
| --- | --- | --- | --- |
| Build repeatable image workflows | Midjourney | [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | **Local** · Run compatible weights on your hardware. |
| Generate an image from a prompt | Midjourney | [Fooocus](https://github.com/lllyasviel/Fooocus) | **Local** · Run compatible weights on your hardware. |
| Tune diffusion settings interactively | Midjourney | [Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge) | **Local** · Run compatible weights on your hardware. |
| Explore concept art variations | Midjourney | [Leonardo](https://leonardo.ai) | **Hosted** · Included usage is limited by the provider. |
| Generate designs with lettering | Midjourney | [Ideogram](https://ideogram.ai) | **Hosted** · Included usage is limited by the provider. |
| Illustrate a prompt in a browser | Midjourney | [Bing Image Creator](https://www.bing.com/images/create) | **Hosted** · Included usage is limited by the provider. |
| Create images with generative credits | Midjourney | [Adobe Firefly](https://www.adobe.com/products/firefly.html) | **Hosted** · Included usage is limited by the provider. |
| Find downloadable image-model weights | Midjourney | [Civitai](https://civitai.com) | **Local** · Choose freely downloadable weights and run them locally. |
| Iterate on visual concepts | Midjourney | [Krea](https://www.krea.ai) | **Hosted** · Included usage is limited by the provider. |
| Create a graphic for a personal project | Midjourney | [Recraft](https://www.recraft.ai) | **Hosted** · Free images are public and have restricted usage rights. |
| Generate images from an API | Midjourney | [Pollinations](https://pollinations.ai) | **Hosted** · Use the rate-limited Classic API. |

## Voice

| Task | Paid option | Free alternative | Free access |
| --- | --- | --- | --- |
| Narrate a passage with a compact model | ElevenLabs Starter | [Kokoro](https://github.com/hexgrad/kokoro) | **Local** · Run compatible weights on your hardware. |
| Read text offline on modest hardware | ElevenLabs Starter | [Piper](https://github.com/OHF-Voice/piper1-gpl) | **Local** · Run compatible weights on your hardware. |
| Transfer an authorized speaker’s tone | ElevenLabs Starter | [OpenVoice](https://github.com/myshell-ai/OpenVoice) | **Local** · Run compatible weights on your hardware. |
| Synthesize speech from a reference clip | ElevenLabs Starter | [F5-TTS](https://github.com/SWivid/F5-TTS) | **Local** · Run compatible weights on your hardware. |
| Generate conversational speech | ElevenLabs Starter | [ChatTTS](https://github.com/2noise/ChatTTS) | **Local** · Run compatible weights on your hardware. |
| Prototype multilingual narration | ElevenLabs Starter | [Fish Speech](https://github.com/fishaudio/fish-speech) | **Local** · Run compatible weights on your hardware. |
| Synthesize speech in multiple languages | ElevenLabs Starter | [CosyVoice](https://github.com/QwenAudio/CosyVoice) | **Local** · Run compatible weights on your hardware. |
| Listen to a web page | Speechify Premium | [Microsoft Edge Read Aloud](https://support.microsoft.com/en-us/edge/use-immersive-reader-in-microsoft-edge) | **Hosted** · Browser playback of page text. |
| Preview a short voice-over | ElevenLabs Starter | [ElevenLabs](https://elevenlabs.io) | **Hosted** · Free voice generation with plan-specific usage rights. |

## Music

| Task | Paid option | Free alternative | Free access |
| --- | --- | --- | --- |
| Generate a song from lyrics | Suno Pro | [ACE-Step](https://github.com/ace-step/ACE-Step) | **Local** · Run compatible weights on your hardware. |
| Sketch a music cue with MusicGen | Suno Pro | [AudioCraft](https://github.com/facebookresearch/audiocraft) | **Local** · Pretrained MusicGen weights have noncommercial terms. |
| Generate an audio clip locally | Suno Pro | [Stable Audio Tools](https://github.com/Stability-AI/stable-audio-tools) | **Local** · Run compatible weights on your hardware. |
| Turn lyrics into a full song | Suno Pro | [YuE](https://github.com/multimodal-art-projection/YuE) | **Local** · Run compatible weights on your hardware. |
| Draft and extend a song online | Suno Pro | [Udio](https://www.udio.com) | **Hosted** · Generation draws on free-account credits. |

## Video

| Task | Paid option | Free alternative | Free access |
| --- | --- | --- | --- |
| Animate a reference image | Runway Standard | [LTX Video](https://github.com/Lightricks/LTX-Video) | **Local** · Run compatible weights on your hardware. |
| Generate a short video from a prompt | Runway Standard | [Wan](https://github.com/Wan-Video/Wan2.1) | **Local** · Run compatible weights on your hardware. |
| Experiment with text-to-video diffusion | Runway Standard | [CogVideo](https://github.com/zai-org/CogVideo) | **Local** · Run compatible weights on your hardware. |
| Extend a clip from a still image | Runway Standard | [FramePack](https://github.com/lllyasviel/FramePack) | **Local** · Run compatible weights on your hardware. |
| Render video on your own GPU | Runway Standard | [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | **Local** · Run compatible weights on your hardware. |
| Experiment with a video generation pipeline | Runway Standard | [Open-Sora](https://github.com/hpcaitech/Open-Sora) | **Local** · Run compatible weights on your hardware. |
| Create a short motion study | Runway Standard | [Mochi](https://github.com/genmoai/mochi) | **Local** · Run compatible weights on your hardware. |

## Writing

| Task | Paid option | Free alternative | Free access |
| --- | --- | --- | --- |
| Proofread grammar and spelling | Grammarly Pro | [LanguageTool](https://languagetool.org) | **Hosted** · Included usage is limited by the provider. |

## Search

| Task | Paid option | Free alternative | Free access |
| --- | --- | --- | --- |
| Run a private AI search interface | Perplexity Pro | [Vane (formerly Perplexica)](https://github.com/ItzCrazyKns/Vane) | **Local** · Self-host with local model inference. |
| Get a sourced answer on the web | Perplexity Pro | [Perplexity](https://www.perplexity.ai) | **Hosted** · Included usage is limited by the provider. |
| Summarize web results with sources | Perplexity Pro | [Brave Search](https://brave.com/search/) | **Hosted** · Included usage is limited by the provider. |
| Retrieve web results for an agent | Paid search API usage | [You.com Web Search API](https://you.com/business/pricing) | **Hosted** · Use the free daily search allowance. |

## Notes

| Task | Paid option | Free alternative | Free access |
| --- | --- | --- | --- |
| Organize documents in a local workspace | Notion Plus | [AppFlowy](https://appflowy.com) | **Local** · Local workspace. Hosted AI has separate terms. |
| Plan a project on a document and canvas | Notion Plus | [AFFiNE](https://affine.pro) | **Local** · Docs and canvas are free locally. AI inference is separate. |
| Connect notes in a local-first knowledge base | Notion Plus | [Anytype](https://anytype.io) | **Local** · Local notes and links. Cloud storage has separate limits. |

### About the directory

Adapted from [AI Leak’s free directory](https://aileak.zip/free). Each data record links to the original entry. This edition points Gemini CLI readers to Google’s successor, uses Brave Search for the Phind entry and links directly to the supported Edge Read Aloud feature. Qodo links to its open-source program. Check the provider’s plan for current availability.

[![Follow @h100envy](https://img.shields.io/badge/Follow-%40h100envy-161b22?logo=x)](https://x.com/h100envy)  [![Browse AI Leak](https://img.shields.io/badge/AI_Leak-Free_directory-b5f7bc)](https://aileak.zip/free)
