# Awesome Private & Uncensored AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated, dated list of AI tools for images, video, chat and roleplay, and voice that are uncensored (a written policy instead of a filter), private (a real private mode, or little kept), or both. Plus the mainstream tools people weigh them against, and the open-source ones you can run yourself.

Every fact comes from the tool's own pages, on the date shown next to it. Last reviewed: 18 December 2026. Plans, policies and limits change: check the tool's site before you decide.

Maintained by the team behind [eroq](https://eroq.ai): eroq (eroq.ai) is a private, uncensored AI image and video generator with its own engines; free to start with 40 credits, no card. eroq is in the list, marked *(maintained by us)*, and every section is in alphabetical order, so it sits where its name puts it. Spotted a mistake or a missing tool? [Open a pull request](#contributing).

## Contents

- [How to choose](#how-to-choose)
- [At a glance](#at-a-glance)
- [Image and video](#image-and-video)
- [Chat and roleplay](#chat-and-roleplay)
- [Voice, music and calls](#voice-music-and-calls)
- [Run it yourself](#run-it-yourself)
- [Mainstream tools people compare them with](#mainstream-tools-people-compare-them-with)
- [Detailed comparisons](#detailed-comparisons)
- [Contributing](#contributing)

**How to read an entry.** *Pricing*: Free · Freemium (a free tier or free credits, then paid) · Paid. *Own models*: whether the tool's pages say it runs models of its own. *Private*: the private mode or retention promise its pages state. *API*: a developer API its pages list. A dash (—) means its pages did not say when we read them.

## How to choose

1. **Read the policy, not the label.** "Uncensored", "unrestricted" and "unfiltered" can mean anything from no rules at all to no filter on top of a written policy. Look for the written rules: what is refused, and whether a refused request is charged.
2. **Named third-party engines keep their own moderation.** Seedance, Kling, Veo and the other named video engines are moderated upstream by their providers on every platform that resells them. For an uncensored clip you need an engine the platform runs itself.
3. **Check what is kept.** A private mode, chats kept in your browser, creations public by default, history deleted after inactivity, public work licensed to improve models: tools differ a lot here, and their privacy pages say how.
4. **Compare free tiers by their shape.** A daily allowance that resets every day is not the same as credits that never expire; ads, waiting lines and an account requirement differ too.
5. **Bring your own frontend.** If you use SillyTavern or another frontend, you need an OpenAI-compatible API, or a local model.
6. **The most private option is your own GPU.** With a local model, prompts and outputs can stay on your machine; you trade convenience and speed for it. See [Run it yourself](#run-it-yourself).

## At a glance

The main uncensored or private tools, side by side. Details and sources are in the sections below.

| Tool | Makes | Content | What is kept | Free start | API |
| --- | --- | --- | --- | --- | --- |
| [CrushOn](https://crushon.ai) | Chat, voice replies | Sold as character chat with no filter | Free plan: chat history deleted after 7 days of inactivity | 100 message credits a month | — |
| [eroq](https://eroq.ai) *(maintained by us)* | Images, video, chat, voice, music, video calls | Uncensored on its own engines within a written policy; named third-party engines keep their providers' moderation | Private mode on its own engines never stores renders; chat threads stay in your browser | 40 free credits, no card; [a demo with no sign-up](https://huggingface.co/spaces/eroqai/uncensored-image-generator?utm_source=eroq&utm_medium=github&utm_campaign=no-signup), 5 images a day | Yes: REST, MCP, CLI |
| [JanitorAI](https://janitorai.com) | Chat with community bots | Bots tagged Limited or Limitless, with zero-tolerance rules on both | Its privacy policy lists chat conversations among the content it collects | Free tier | Bring your own model (proxy) |
| [Perchance](https://perchance.org) | Images, character chat | Its image model returns what you prompt for; public galleries filter at G or PG-13 | Images not stored unless you save them to a gallery; chats stay in your browser | Free, no sign-up | — |
| [PixAI](https://pixai.art) | Anime images, video for members | Sensitive content visible to its uploader only, and not allowed on realistic models | Private Mode for video generation on Plus and Premium | Daily free credits | — |
| [Promptchan](https://promptchan.com) | Images, video (Pro), chat, voice calls | Uncensored image generation under its content moderation policy | Public creations can be cloned from its gallery in one click | Free starter Gems | — |
| [SpicyChat](https://spicychat.ai) | Chat, in-chat images and voice replies on paid tiers | Sensitive bots must be tagged; no bots of real, private people | Its privacy policy does not say where chats are kept | Free, with ads | — |
| [Tensor.Art](https://tensor.art) | Images and video on community models | Its terms discourage posting sensitive content, ask members to tag it, and let it be hidden by default | — | Free, with an account | — |
| [Venice](https://venice.ai) | Chat, images, video, voice, music | Sells private and uncensored AI and tags its uncensored models; third-party models keep their providers' rules | Chat history stays on your device; Private models run on its own GPUs or zero-retention partners | Daily free prompts on base models | Yes: OpenAI-compatible, MCP |

<sub>Read on their own pages on 8 December 2026, except Venice (11 November 2026).</sub>

## Image and video

- **[eroq](https://eroq.ai)** *(maintained by us)* — Private studio with its own uncensored image engines (Eroq Uncensored, Eroq Phone Uncensored, Eroq One, an anime engine) and video engine (eroq Motion One, with sound), next to named engines such as Seedance, Kling and Veo; one character keeps the same face across pictures, clips, chat and video calls, and Replace Pro puts your characters into an existing clip. [A free demo on Hugging Face](https://huggingface.co/spaces/eroqai/uncensored-image-generator?utm_source=eroq&utm_medium=github&utm_campaign=no-signup) needs no account: 5 still images a day per visitor, from a stock of 300 a day shared by everyone that can run out; it is not private mode (checked on 2026-12-27).<br><sub>Pricing: Freemium (free credits, no card; packs without subscription or plans; credits never expire) · Own models: yes, plus named third-party engines · Private: private mode never stores renders; the library stays private unless you publish; never trains on your work · API: yes (OpenAI-shaped REST, webhooks, MCP server, CLI) · [Policy](https://eroq.ai/legal/aup) · Read on 2026-12-08</sub>
- **[Perchance](https://perchance.org)** — Free, unlimited text-to-image with no account, up to 768 pixels a side, with seeds and a negative prompt; a site of community-made generators. No video generator among its official plugins.<br><sub>Pricing: Free (ads for visitors who are not logged in) · Own models: — · Private: images are not stored unless you save them to a gallery · API: — · [Detailed comparison](https://eroq.ai/compare/eroq-vs-perchance) · Read on 2026-12-08</sub>
- **[PixAI](https://pixai.art)** — Anime-first image generator and community with an OC maker, LoRA training and a model market; image-to-video and text-to-video for members. Sensitive content stays visible to its uploader only and is not allowed on realistic models.<br><sub>Pricing: Freemium (daily free credits, then membership) · Own models: — · Private: Private Mode for video generation on Plus and Premium · API: — · [Detailed comparison](https://eroq.ai/compare/eroq-vs-pixai) · Read on 2026-12-08</sub>
- **[Promptchan](https://promptchan.com)** — Uncensored image generation in anime and photorealistic styles, with poses and 4K on Pro; AI videos up to 39 seconds with dialogue on its Pro plan; companion chat and a community gallery.<br><sub>Pricing: Freemium (free starter Gems; plans billed every 28 days) · Own models: — · Private: — (any public creation can be cloned from its gallery) · API: — · [Detailed comparison](https://eroq.ai/compare/eroq-vs-promptchan) · Read on 2026-12-08</sub>
- **[Tensor.Art](https://tensor.art)** — Free online generator and model-hosting site: pick community checkpoints, LoRAs and workflows, video models included. Its terms discourage posting or sharing sensitive content, ask members to tag it, and let it be hidden by default.<br><sub>Pricing: Freemium (an account to generate; a membership with daily credits that reset each day) · Own models: hosts community models · Private: — · API: — · [Detailed comparison](https://eroq.ai/compare/eroq-vs-tensor-art) · Read on 2026-12-08</sub>
- **[Venice](https://venice.ai)** — Private and uncensored AI, built chat-first, with image generation and editing on named models (some tagged uncensored) and text-, image- and reference-to-video on named engines such as Kling, Seedance, Veo, Wan and Runway; third-party models keep their providers' rules.<br><sub>Pricing: Freemium (daily free prompts on base models; paid plans bill credits) · Own models: — (its Private models run on its own GPUs or zero-retention partners) · Private: chat history stays on your device · API: yes (OpenAI-compatible, plus an MCP server) · [Detailed comparison](https://eroq.ai/compare/eroq-vs-venice) · Read on 2026-11-11</sub>

## Chat and roleplay

- **[CrushOn](https://crushon.ai)** — Character chat it sells as having no filter, on free, Pro and Ultra models, with group chat on paid plans, and voice messages, AI voice replies and custom voices.<br><sub>Pricing: Freemium (100 message credits a month free, then yearly plans) · Own models: — · Private: — (on the free plan, chat history is deleted after 7 days of inactivity; kept during a membership) · API: — · [Detailed comparison](https://eroq.ai/compare/eroq-vs-crushon) · Read on 2026-12-08</sub>
- **[eroq](https://eroq.ai)** *(maintained by us)* — Roleplay on eroq RP+ and eroq RP mini, eroq's own models, uncensored within a written policy (fiction only; nothing involving minors, no real identifiable people without consent, nothing illegal); the same character also has a face in pictures and clips, a voice and video calls.<br><sub>Pricing: Freemium (free credits, no card; a flat price per reply, never per token) · Own models: yes · Private: the thread stays in your browser; its own chat models keep nothing upstream; calls are never recorded · API: yes, OpenAI-compatible (SillyTavern connects with a base URL and a key) · Read on 2026-12-08</sub>
- **[JanitorAI](https://janitorai.com)** — Free chat site with millions of community bots, tagged Limited or Limitless; janitor+ adds five times the context and its best models, and proxy setups let you bring your own model.<br><sub>Pricing: Freemium (a free tier with about 9k tokens of context; janitor+) · Own models: — · Private: — (its privacy policy lists chat conversations among the content it collects) · API: — (bring your own model through a proxy) · [Detailed comparison](https://eroq.ai/compare/eroq-vs-janitorai) · Read on 2026-12-08</sub>
- **[Perchance](https://perchance.org)** — AI Character Chat with characters you write, free, unlimited, no sign-up.<br><sub>Pricing: Free · Own models: — · Private: chats and characters stay in your browser · API: — · [Detailed comparison](https://eroq.ai/compare/eroq-vs-perchance) · Read on 2026-12-08</sub>
- **[Promptchan](https://promptchan.com)** — Companion chat with characters from its Discover feed, voice calls and voice messages paid with Gems; unlimited chat on Pro.<br><sub>Pricing: Freemium (free starter Gems) · Own models: — · Private: — · API: — · [Detailed comparison](https://eroq.ai/compare/eroq-vs-promptchan) · Read on 2026-12-08</sub>
- **[SpicyChat](https://spicychat.ai)** — Chat site of community chatbots with personas, lorebooks and group chats; more memory and models, unlimited in-chat images and text-to-speech replies on its paid tiers. Sensitive bots must be tagged.<br><sub>Pricing: Freemium (free with ads and waiting lines at busy times) · Own models: — · Private: — (its privacy policy, last updated May 2023, does not say where chats are kept) · API: — · [Detailed comparison](https://eroq.ai/compare/eroq-vs-spicychat) · Read on 2026-12-08</sub>
- **[Venice](https://venice.ai)** — Private, uncensored chat, with custom characters that have photos and an API.<br><sub>Pricing: Freemium (daily free text prompts on base models) · Own models: — · Private: chat history stays on your device; its Anonymous models go to frontier providers, which may store the content · API: yes (OpenAI-compatible) · [Detailed comparison](https://eroq.ai/compare/eroq-vs-venice) · Read on 2026-11-11</sub>

## Voice, music and calls

- **[eroq](https://eroq.ai)** *(maintained by us)* — eroq Voice One and Voice Turbo text-to-speech with voice cloning, eroq Music One songs with vocals (30 seconds to 4 minutes, lyrics uncensored within a written policy), transcription, and video calls with your character on eroq Live.<br><sub>Pricing: Freemium · Own models: yes · Private: private mode never stores renders; calls are never recorded · API: yes (speech, music and transcription endpoints, MCP, CLI) · Read on 2026-12-08</sub>
- **[Venice](https://venice.ai)** — Text to speech, voice cloning, a voice changer and music, paid in credits.<br><sub>Pricing: Freemium · Own models: — · Private: see its Private and Anonymous models · API: yes (audio APIs) · [Detailed comparison](https://eroq.ai/compare/eroq-vs-venice) · Read on 2026-11-11</sub>

Chat apps with voice: [CrushOn](https://crushon.ai) (voice messages, AI voice replies, custom voices), [Promptchan](https://promptchan.com) (voice calls and voice messages in chat), [SpicyChat](https://spicychat.ai) (text-to-speech replies on its top tier).

## Run it yourself

Open-source tools that run on your own hardware: no account, and what you generate locally stays on your machine. You need a capable GPU (or patience), and each model you download keeps its own license.

**Images**

- [AUTOMATIC1111 Stable Diffusion web UI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) — The long-standing browser interface for Stable Diffusion models, extensions included. AGPL-3.0.
- [Fooocus](https://github.com/lllyasviel/Fooocus) — "Focus on prompting and generating": an image generator with most settings handled for you. GPL-3.0.
- [InvokeAI](https://github.com/invoke-ai/InvokeAI) — A creative engine for image and video generation models with a professional interface. Apache-2.0.
- [SwarmUI](https://github.com/mcmonkeyprojects/SwarmUI) — A modular Stable Diffusion web interface focused on power tools, performance and extensibility. MIT.

**Chat and roleplay**

- [KoboldCpp](https://github.com/LostRuins/koboldcpp) — Runs GGUF models locally with a KoboldAI interface, from one file with zero install. AGPL-3.0.
- [Ollama](https://github.com/ollama/ollama) — Gets open-weight language models running on your machine from the command line. MIT.
- [SillyTavern](https://github.com/SillyTavern/SillyTavern) — "LLM frontend for power users": character cards, lorebooks and group chats, on a local model or any OpenAI-compatible API. AGPL-3.0.
- [textgen](https://github.com/oobabooga/textgen) — Open-source desktop app for local language models: text, vision, tool calling and an OpenAI-compatible API. AGPL-3.0.

## Mainstream tools people compare them with

Filtered by their own terms, or not positioned as uncensored. Listed because people weigh them against the tools above.

- **[Character.AI](https://character.ai)** — Free chat with community characters, each with an avatar and a voice for calls. Filtered: its community guidelines bar sexual content and gore, and its models carry filters. In December 2026 its platform was being sold in a Chapter 11 case, with accounts, characters and chat histories moving to the buyer.<br><sub>Pricing: Freemium (free with ads; c.ai+) · Own models: — · Private: — · API: — · [Detailed comparison](https://eroq.ai/compare/eroq-vs-character-ai) · Read on 2026-12-08</sub>
- **[Leonardo](https://leonardo.ai)** — Images, video, editing that keeps your characters, and upscaling, on token plans. Filtered by default, in the web app and in the API.<br><sub>Pricing: Freemium (daily free tokens that expire daily; free creations are public) · Own models: — · Private: private generations on paid plans · API: yes, sold separately and billed in dollars; an MCP server on an API plan · [Detailed comparison](https://eroq.ai/compare/eroq-vs-leonardo) · Read on 2026-10-19</sub>
- **[Midjourney](https://www.midjourney.com)** — Images with an Edit model for instruction edits, inpainting and outpainting, and one image turned into a 5-second video. Its community guidelines keep content to general audiences, Stealth Mode included.<br><sub>Pricing: Paid (no free plan on the web or Discord) · Own models: yes · Private: creations can appear on the public Explore page; Stealth Mode on Pro and Mega only · API: no (its guidelines prohibit automating the service) · [Detailed comparison](https://eroq.ai/compare/eroq-vs-midjourney) · Read on 2026-10-19</sub>
- **[OpenArt](https://openart.ai)** — All-in-one studio: video up to 15 seconds in 4K, images with editing, consistent characters, voiceovers with lip-sync, music and a chat-driven Director. Restricted by its terms of use.<br><sub>Pricing: Freemium (a trial with daily credits, no card) · Own models: — · Private: private by default; private creations of accounts that never subscribed are deleted after 7 days; prompts are shared with model providers · API: an MCP server and a CLI; a public REST API is not listed · [Detailed comparison](https://eroq.ai/compare/eroq-vs-openart) · Read on 2026-10-19</sub>
- **[Pika](https://pika.art)** — Multi-shot videos up to 30 seconds, images, a Character Studio, and studios for speech, music and sound effects. Restricted by its terms of service.<br><sub>Pricing: Paid (a free account has no monthly credits) · Own models: — · Private: content posted privately is not shared with other users · API: yes, through a paid API Club membership; an MCP server · [Detailed comparison](https://eroq.ai/compare/eroq-vs-pika) · Read on 2026-10-19</sub>
- **[Pollo AI](https://pollo.ai)** — Creative suite for marketers and creators: named video engines such as Kling, Seedance, Wan, Vidu and Hailuo plus its own models, image tools and voice tools. Its terms bar sexual and violent content.<br><sub>Pricing: Freemium · Own models: yes, plus named engines · Private: publishing to its Explore feed is optional; public content is licensed to Pollo, including to improve its models · API: yes, plus an MCP server, a CLI and a ChatGPT plugin · [Detailed comparison](https://eroq.ai/compare/eroq-vs-pollo) · Read on 2026-12-08</sub>
- **[Runway](https://runwayml.com)** — A model maker with a studio and an editor: its own Gen-4.5 and Aleph models, plus Kling 3.0 and Seedance 2.0 on its plans when we read it. Not positioned as uncensored.<br><sub>Pricing: plans · Own models: yes · Private: — · API: — · [Detailed comparison](https://eroq.ai/compare/eroq-vs-runway) · Read on 2026-10-19</sub>
- **[SeaArt](https://www.seaart.ai)** — All-in-one creation platform and community: images, video on named engines, AI characters, LoRA training and AI apps. Its terms ask for G-rated images and ban obscene content and images of public figures.<br><sub>Pricing: Freemium (a free tier with limited access) · Own models: hosts named and community models · Private: Private Creation is listed among paid-plan privileges · API: — · [Detailed comparison](https://eroq.ai/compare/eroq-vs-seaart) · Read on 2026-12-08</sub>

## Detailed comparisons

Side-by-side pages, criterion by criterion, most of them dated. They are written by eroq, so read them as one side's view, and check the other tool's own site before you decide.

[Character.AI](https://eroq.ai/compare/eroq-vs-character-ai) · [CrushOn](https://eroq.ai/compare/eroq-vs-crushon) · [ElevenLabs Music](https://eroq.ai/compare/eroq-vs-elevenlabs-music) · [Higgsfield](https://eroq.ai/compare/eroq-vs-higgsfield) · [JanitorAI](https://eroq.ai/compare/eroq-vs-janitorai) · [Krea](https://eroq.ai/compare/eroq-vs-krea) · [Leonardo](https://eroq.ai/compare/eroq-vs-leonardo) · [Midjourney](https://eroq.ai/compare/eroq-vs-midjourney) · [OpenArt](https://eroq.ai/compare/eroq-vs-openart) · [Perchance](https://eroq.ai/compare/eroq-vs-perchance) · [Pika](https://eroq.ai/compare/eroq-vs-pika) · [PixAI](https://eroq.ai/compare/eroq-vs-pixai) · [Pollo AI](https://eroq.ai/compare/eroq-vs-pollo) · [Promptchan](https://eroq.ai/compare/eroq-vs-promptchan) · [Runway](https://eroq.ai/compare/eroq-vs-runway) · [SeaArt](https://eroq.ai/compare/eroq-vs-seaart) · [SpicyChat](https://eroq.ai/compare/eroq-vs-spicychat) · [Suno](https://eroq.ai/compare/eroq-vs-suno) · [Tensor.Art](https://eroq.ai/compare/eroq-vs-tensor-art) · [Venice](https://eroq.ai/compare/eroq-vs-venice)

All of them: [eroq.ai/compare](https://eroq.ai/compare)

## Contributing

Pull requests are welcome, from anyone, including the makers of the tools listed. See [CONTRIBUTING.md](CONTRIBUTING.md). In short:

- One entry per tool and section, one line, in alphabetical order.
- Every fact backed by a link to the tool's own page (pricing, terms, privacy, docs) in the pull request, and the date you read it.
- Neutral wording: what the tool does and what its pages say, no superlatives, no affiliate or referral links.
- Fixing a fact about your own product is always welcome.

## License

[CC0 1.0](LICENSE): to the extent possible under law, the maintainers have waived all copyright and related rights to this list.
