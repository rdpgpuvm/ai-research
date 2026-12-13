# 🔬 Agentic AI & Generative AI Research Report — Sunday, December 13, 2026

*Compiled Sunday, December 13, 2026 (America/Los_Angeles) from a fresh research pass on December 12–13, 2026. Today's edition is led by **OpenAI dropping twelve AI-generated mathematics manuscripts — claiming proofs of the abc conjecture, Schanuel's conjecture, and the extended Riemann hypothesis for Dedekind zeta functions — into its public openai/math GitHub repository with Lean formalizations, one month after Anthropic's Claude-assisted RH proof was community-certified**; **Aleph Alpha releasing Bienenelfe-Mini, an open English-German mixture-of-experts research model (11.9B total / 0.65B active) that publishes a checkpoint from every stage of training under Apache 2.0**; and **the "decision model" category going mainstream: Cloudflare shipped Clef 2 (Qwen4-35B-A3B backbone, 32 images per request, Apache 2.0 weights, $0.24/M input with free output) and GitHub put decision models into public preview across all Copilot plans via a `decisions.ask` RPC**. Independent evaluators also pushed back on the GPT-6.3 Astra launch narrative from yesterday: Astra landed in the **bottom quarter of DualEntry's 34-model accounting benchmark at $124.97 per run** while open GLM-5.3 Flash scored higher at ~1/69th the cost, though Astra debuted **#2 on the Agent Arena index at ~1/3 the per-task cost of Claude Fable 5.2**. Meta posted **Universal Brain Model v0.1 weights pretrained on 113,000 hours of brain recordings** and cut Muse Ember 1.1 pricing 30%. Security Watch is headlined by **the Vite dev-server RCE CVE-2026-140097 (CVSS 9.1) whose CISA KEV federal deadline is TOMORROW, December 14, with Unit 42's Havoc C2 implant confirmed in the wild and mass scanning from 700+ source IPs**, plus **NemesIIS (CVE-2026-142748) exploitation still ongoing a week after Patch Tuesday — Acronis TRU now counts at least eight separate exploit groups, web shells, and stolen ASP.NET machine keys — and the still-unpatched Exchange OWA zero-day CVE-2026-145693 (CVSS 9.3)**. Figures below are as reported by the cited outlets and are not independently verified.*

---

## Top 5 Latest Advancements

### 1. OpenAI Posts 12 Manuscripts Claiming Proofs of the abc Conjecture, Schanuel's Conjecture, and the Extended Riemann Hypothesis (Dec 12)

**What happened:** On December 12, OpenAI added **twelve mathematics manuscripts with accompanying Lean formalizations** to its public **openai/math** GitHub repository in a single commit (dated December 11), claiming proofs of three of number theory's most famous open problems: the **abc conjecture**, **Schanuel's conjecture**, and the **extended Riemann hypothesis for Dedekind zeta functions** (Unite.AI; The Defiant; cellcog.ai; aiweekly.co). The headline Riemann manuscript (~145 pages, "Family 384") claims that for every number field K, each zero of its Dedekind zeta function in the critical strip 0 < Re(s) < 1 has real part 1/2 — which, for K = ℚ, is a claimed proof of the classical Riemann hypothesis itself. The abc manuscript claims an explicit bound c ≤ Kε·rad(abc)^(1+ε) for coprime positive integers a + b = c and each real ε > 0. OpenAI's Lean documentation states "Lean also proves the classical Riemann hypothesis," meaning machine-checkable artifacts accompany the claims. Crucially, this is **not the first AI-assisted RH proof**: on November 20, Anthropic mathematician Levent Alpöge posted a Lean proof of the Riemann hypothesis made with Claude, which the Lean and Mathlib communities certified the next day (November 21) — so OpenAI's release lands as a bulk, multi-problem follow-up in an already-active race, and the claims still face the ordinary human-review gauntlet before journal acceptance. The release drew its own Wikipedia entry ("OpenAI bulk release of mathematical papers") and sits alongside a Navier–Stokes priority controversy already documented there.

**Why it matters:** Two things changed in 2026: AI systems now produce research-grade mathematical artifacts at volume, and the verification infrastructure (Lean/Mathlib) is mature enough to certify them within a day. The interesting question is no longer "can models do math research" but "what does a proof pipeline look like when generation is cheap and certification is the bottleneck" — and OpenAI publishing every stage publicly (manuscripts + formalizations + history) is a deliberate bet that open verification builds more trust than closed claims. For enterprises, the practical signal is that AI-assisted formal reasoning is becoming a deliverable, not a demo.

**Sources:**
- https://github.com/openai/math
- https://github.com/openai/math/commit/2c4c41bc28c6b9ea621a8ca587988cfff55c269c
- https://www.unite.ai/openai-adds-12-manuscripts-claiming-riemann-and-abc-proofs/
- https://cellcog.ai/blog/openai-abc-riemann-proofs/
- https://thedefiant.io/frontier/ai/openai-posts-12-math-preprints-including-a-riemann-claim
- https://aiweekly.co/alerts/openai-posts-12-preprints-claiming-abc-schanuel-riemann-proofs

---

### 2. Aleph Alpha Releases Bienenelfe-Mini — an Open Research Model That Publishes Every Training Stage (Dec 12)

**What happened:** German AI lab **Aleph Alpha released Bienenelfe-Mini on December 12**, the smallest model in its Bienenelfe family: an **English-German reasoning mixture-of-experts model with 11.9B total parameters and 0.65B active per token** (50 layers, 384 routed experts, 6 active + 1 shared per token), roughly 2.5× narrower than the 78.1B Bienenelfe 1.0 (Aleph Alpha; The AI Landscape; aiexplorershub.com; hol.org). It was pre-trained on 10T tokens plus 2T mid-training and 100B long-context tokens, handles **262,144 tokens natively (~1M by extrapolation)** with four reasoning-effort settings, and — unusually — ships **a checkpoint after every training stage**: base, post-SFT, post-RL (with and without distillation from Bienenelfe 1.1), plus intermediate checkpoints, all under **Apache 2.0** on Hugging Face with quantized builds that run in vLLM, transformers, and llama.cpp. Aleph Alpha reports an Overall composite of **71.0 (base) / 65.5 (post-trained)**, which it says leads the small open models it compared (Qwen3.5, Gemma 4, Granite 4.0, MiniCPM5) despite their far larger active-parameter counts. The default build runs on a single GPU and RL training fits on one 8×A100/H100 node; the model card is explicit that it is a **research model not intended for production** (Aleph Alpha points product work to Bienenelfe 1.1).

**Why it matters:** Most labs release one finished checkpoint; Aleph Alpha is releasing the *movie* — every stage of how a model becomes a model — which is genuinely useful for training-recipe research at labs and teams that can't afford 78B-scale experiments. The single-GPU deployability plus per-stage openness makes it a rare "study this" release rather than a "run this" release, and the explicit not-for-production framing is a welcome honesty signal in a week full of flagship launches.

**Sources:**
- https://aleph-alpha.com/en/blog/bienenelfe-mini/
- https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini
- https://theailandscape.com/news/aleph-alpha-bienenelfe-mini-open-research-model
- https://aiexplorershub.com/news/2026-12-13-aleph-alpha-releases-bienenelfe-mini-an-open-english-german-research-model-that
- https://hol.org/blog/bienenelfe-mini

---

### 3. Decision Models Go Mainstream: Cloudflare Clef 2 + GitHub Copilot Decision Models in Public Preview (Dec 11–12)

**What happened:** Two releases in 48 hours moved "decision models" — models that return probabilities over typed answers instead of generating text — from niche to platform feature. **Cloudflare released Clef 2 on December 11** on Workers AI as `@cf/cloudflare/clef-2`: a **Qwen4-35B-A3B mixture-of-experts backbone** (per its Hugging Face card; third-party trackers estimate ~57B total), **65,536-token context**, up to **32 images per request** (up from 4), up to **64 typed questions** (yes/no, choice, score) answered in a single pass, priced at **$0.24/M input tokens with free output** — with **Apache 2.0 open weights** on Hugging Face (Cloudflare changelog; Cloudflare blog; ai123; hol.org; madeinjapan.dev). Cloudflare's self-reported table puts Clef 2 ahead on 9 of 12 decision benchmarks, including **91.0 on MMLU-Pro** (vs 82.1 for TypeSafe Jev 1.14) and **96.7 on When2Call** (up from 72.5 for Clef 1); no independent evaluation has been cited. The same category momentum continued at GitHub: on **December 12, GitHub announced decision models in public preview across all Copilot plans** — the SDK gets a **`decisions.ask` RPC** (up to 32 structured questions over shared context per request, with `models.list` discovery naming **`gpt-6-luna-decisions`** and **`microsoft-decision-1-1`**), and any client or workflow can invoke them headlessly via **`copilot -p --decision`** with piped stdin, returning text or JSONL for scripts (GitHub Changelog; Dirty Static; Ultrathink). GitHub deliberately keeps them out of interactive model pickers, has not published pricing or latency figures, and the SDK READMEs did not yet document the feature as of December 13 — early adopters are reading generated types. Related ecosystem moves the same week: **Sciforium's Solon 1.0** decision model scored 74 on the Artificial Analysis Decision Index v2.1 at roughly half the cost of leaders (~$74 per 1M test tasks vs $137/$133; $0.021/M input, 256K context), and **Perplexity's pplx-decider became the first Perplexity model in Nvidia's NIM offering** (eYssen AI digest, Dec 12).

**Why it matters:** Decision models are the unglamorous workhorse of agentic systems — routing, escalation, triage, scoring — and this week they got first-class platform surfaces at a CDN/edge vendor and at the world's largest code platform. The economics matter as much as the tech: probabilities-with-free-output at $0.24/M (Clef 2) or $0.021/M (Solon) make high-volume classification calls cheap enough to run on every request in a pipeline, which is exactly where agent systems burn money on full chat turns. The caution flag from coverage is fair: a probability is not a calibrated verdict — teams should set thresholds, log scores, and route close calls to humans.

**Sources:**
- https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai
- https://huggingface.co/Cloudflare/clef-2
- https://blog.cloudflare.com/clef-decision-models/
- https://ai123.com/newshub/20649
- https://hol.org/blog/cloudflare-clef-2
- https://madeinjapan.dev/news/cloudflare-clef-2-qwen4-decision-model
- https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/
- https://dirtystatic.com/articles/github-copilot-decision-models-enter-public-preview/
- https://ultrathink.ai/news/github-copilot-adds-decision-models
- https://eyssen.ai/blog/latest-ai-news-35/latest-ai-news-december-12-2026-649

---

### 4. Independent Benchmarks Push Back on the Astra Launch: Bottom-Quartile Accounting Score, Second Place on Agent Arena (Dec 12–13)

**What happened:** Two days after OpenAI's launch-table-driven GPT-6.3 Astra rollout, independent evaluators published results that complicate the story. **DualEntry's Accounting AI Benchmark** (Business Wire, December 13) tested 34 AI models on 101 real accounting tasks: **GPT-6.3 Astra scored 79.2% (80/101), ranking in the bottom quarter** — one task better than GPT-6.2 Astra (78.2%) but *below three older OpenAI models* (GPT-6.2 Sol 84.2%, GPT-6.1 Sol 81.2%, original GPT-6 Astra 81.2%). A full benchmark run cost **$124.97** ($0.412/task, fifth-most expensive); **Alibaba's open-weight Qwen4-35B-A3B scored 80.2% for $0.39 total, and Zhipu AI's open GLM-5.3 Flash scored 88.1% at roughly 1/69th of Astra's per-task cost**. Astra's weakest area was accounts receivable (41.7%, vs 91.7% for Gemini 4 Argon/Neon); its consistency score was 75.2%. DualEntry co-founder Benedict Dohmen: "For finance teams, newer and more expensive does not mean more accurate." Separately, on the **Arena Agent Arena index** (real agent tasks), **GPT-6.3 Astra in Max setting debuted at #2 with 1385 points — 46 behind Claude Fable 5.2 (Max) — at a median $4.00 per task vs $10.99 for Fable**; on Artificial Analysis's AA-Robotics v0.1 it scored 96 (+17 over 6.2 Astra), and Perplexity made it available to Max/Enterprise Max subscribers, reporting 84.6% on its WANDR test at $3.13/task (eYssen AI, Dec 12). OpenAI's head of Codex said model usage "has never grown this fast," with a temporary Saturday slowdown on ChatGPT plans (API unaffected). Vals AI's leaderboard also currently lists Astra at 91.83% on Code Migration v1.1 vs the 89.6% in OpenAI's launch table (AlCybr).

**Why it matters:** This is the healthiest possible dynamic: launch-day vendor benchmarks, then independent domain benchmarks within 48 hours that disagree with the marketing on vertical tasks. The accounting result is a concrete instance of the 2026 pattern — open-weight models matching or beating flagships on narrow professional work at 1–2 orders of magnitude lower cost — and the Agent Arena result shows Astra genuinely competing (and at ~1/3 the per-task cost) where it counts for agents. For buyers, the lesson is the DualEntry one: test models on the actual work, not the launch table.

**Sources:**
- https://finance.yahoo.com/technology/ai/articles/openais-flagship-gpt-6-3-122300344.html
- https://eyssen.ai/blog/latest-ai-news-35/latest-ai-news-december-12-2026-649
- https://alcybr.com/blog/openai-releases-gpt-6-3-astra-with-native-audio-and-video-inputs
- https://openai.com/index/introducing-gpt-6-3-astra/

---

### 5. The Week's Open-Weight Wave: Meta's Universal Brain Model, Muse Ember Price Cut, and 21 Verified Releases (Dec 7–13)

**What happened:** A week-count verified **21 AI model releases between December 7–13** — ten with downloadable weights, eleven behind apps/APIs/vetting (ChipDispatch). Highlights beyond Astra: **Meta posted Universal Brain Model v0.1 weights** under a non-commercial license, **pretrained on 113,000 hours of EEG, MEG, iEEG, fMRI, and fNIRS recordings** — an open foundation model for brain signals — and **cut Muse Ember 1.1 pricing 30% to $0.07/M input, $0.35/M output** (free window ends Dec 15), claiming an Artificial Analysis Index score of 41 vs 36 for the previous version and 37 for Claude Haiku 5.5. **Google shipped Nano Banana 3** (Dec 8): tap/doodle/prompt object editing, flat-image-to-layers splitting, hex-code recoloring, editable SVG text output, native 1K/2K with upscaling to 4K/8K, rolling out across the Gemini app, Search AI Mode, Flow, API, AI Studio, and partner tools including Adobe and Figma Weave — plus **Gemini Transcribe 1** (Dec 10, 93 languages, claimed 2.2% word error rate on Artificial Analysis, down from 2.6%) and **Transcribe Live 1** for streaming in 88 languages, ranked #1 for streaming on Voice Arena; the Magenta team also published **Magenta RealTime 3**, a 2.3B open-weights music model (CC BY 4.0) that plays accompaniment 320ms ahead of live audio and runs locally on a MacBook. Other verified releases: **Cohere Transcribe 2** (Apache 2.0, claimed 4.39% English WER), **Ai2's Vernier** weather model (cuts wind errors 59% vs NOAA's HRRR), **Tencent's WeMM-Embedding-Omni** family (0.9B–35B), **Midjourney V9** (Thinking mode + 4K upscaler), **Black Forest Labs FLUX 3.1 Video** (claimed #1 on two Design Arena boards), **Ideogram's gated 9.3B image editor**, **Grafana's O11y-1 Flash** (Qwen3.8-27B fine-tune for observability, claimed 81.3% on o11y-bench across three attempts vs 64.1% best baseline, Apache 2.0), **Niantic Spatial's Vega** (~15× faster 3D rebuilds), **Zyphra's ZAYA1.5-8B-Diffusion** (8.8B total/1.3B active, claimed 61.1% SWE-bench Verified, up to 2.1× faster decoding than autoregressive), **Thinking Machines' Inkling 2 Mini Base** (Apache 2.0 pruned-then-healed base checkpoint), and **Fireworks AI's Forge-cyber-1** — a DeepSeek V4.1 Flash fine-tune for repairing security flaws claiming 70.1% pass@1 on CWE-bench v2 vs 67.3% for Claude Opus 5.5 at ~$0.073/attempt vs $1.83, but with **no public weights and no API** (access only via a Cyber Access Program still in development). Funding notes: **Kaon** (AI models that decode brain activity) launched with a **$265M round led by a16z**; **Zoomlogi** (AI agents for biopharma logistics) raised a $23M Series A + $5M seed; per CTech, **Chainalysis is buying Gen Labs** (AI-agent payments) for ~$100M in stock (eYssen AI/Axios/CTech).

**Why it matters:** The week's pattern is breadth over hype: brain-signal foundation models, weather, music, transcription, observability, diffusion-based coding LLMs — open weights are spreading into every vertical, and the price floor keeps dropping (Muse Ember at $0.07/M, Solon at $0.021/M). Fireworks' Forge-cyber-1 is the one to watch on the security side: AI that *repairs* vulnerabilities at 1/25th the cost of frontier models, gated behind a vetting program, is both a remediation promise and a concentration risk.

**Sources:**
- https://chipdispatch.com/articles/openai-ships-gpt-6-3-astra-at-8-40-per-million-tokens
- https://aiholics.com/new-ai-models-this-week-2026-12-13
- https://eyssen.ai/blog/latest-ai-news-35/latest-ai-news-december-12-2026-649
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
- https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/
- https://www.axios.com/pro/health-tech-deals/2026/12/09/kaon-debut-265m-brain-mapping

---

## New Use Cases

- **Headless decision calls inside developer tooling.** GitHub Copilot's `decisions.ask` RPC and `copilot -p --decision` flag are aimed squarely at automation workflows: "checking whether an issue needs escalation, picking a tool or workflow, scoring an output" without spending a full chat turn (GitHub Changelog, Dec 12). Combined with Cloudflare Clef 2 on Workers AI (edge-routed triage with free output tokens) and Perplexity's pplx-decider in Nvidia NIM, the emerging pattern is *classification-as-infrastructure*: small, cheap, probability-returning models embedded in pipelines rather than chatbots in boxes.
- **AI-generated mathematics as a public, verifiable artifact.** OpenAI's openai/math repo (12 manuscripts + Lean formalizations, Dec 12) operationalizes a new use case: publishing AI research output with machine-checkable proofs so the community can verify rather than trust. Anthropic's Claude-assisted RH proof (certified by the Lean community in a day, Nov 21) showed the pipeline works; OpenAI's bulk release shows it can run at volume.
- **Observability agents for incident response.** Grafana's O11y-1 Flash (Dec 10, Apache 2.0) builds dashboards, writes queries, and investigates incidents, claiming 81.3% of o11y-bench tasks across three attempts vs 64.1% for the best Qwen3.8-27B baseline — a template for vertical open-weight agents that own a narrow operational job end-to-end.
- **Brain-signal foundation models.** Meta's Universal Brain Model v0.1 (113,000 hours of EEG/MEG/iEEG/fMRI/fNIRS) and Kaon's $265M-a16z launch point at a new applied-AI category: pretrained models over neural recordings for BCI research, clinical tooling, and neuro-interface products — previously each lab trained its own decoder from scratch.
- **AI agents that repair their own security debt.** Fireworks' Forge-cyber-1 (CWE-bench v2 70.1% claimed, ~$0.073/attempt) targets automated vulnerability *remediation* — paired with trending tools like BaaRai/ARTEX (autonomous pentesting) and cloudflare/security-audit-skill (86K+ stars), the "AI closes the security loop" use case is now visible across discovery, testing, and fixing, though Fireworks' gating (no public weights/API) keeps it vetted-access only.
- **Local-first, offline agent stacks for regulated teams.** PraisonAI (fully offline Python agent framework, example uses `ollama/llama3.2` with no API key) and Helix Foundry (runs entirely locally with Docker + Ollama/LM Studio, source-traceable knowledge graph with citations) both target teams whose data cannot leave the network — a growing counterweight to cloud-agent defaults.
- **Agent payments get compliance infrastructure.** Chainalysis's reported ~$100M acquisition of Gen Labs would put transaction-monitoring rails under autonomous agent payment flows — an early signal that "agent wallets" are becoming a regulated surface rather than a demo trick (CTech via eYssen AI).

---

## Top Rated GitHub Projects Leveraging Agentic/Gen AI

*Star counts and gains as displayed by the cited trending trackers on December 12–13, 2026; stars measure attention, not quality or fitness for use.*

- **BaaRai/ARTEX** — ★39.2K–39.5K, **+1.1K/day** (fastest-growing repo on GitHub Trending Dec 12–13). A self-hosted, LLM-driven **autonomous penetration-testing platform** in Go (AGPL-3.0): a planner splits goals into intents, workers run real tools, and every finding carries the captured HTTP request/response behind it. Keeps two linked graphs (what is known about the target; what was tried and why), supports human-approval gates by string/regex/argv rules, and since v0.7.1 (Dec 1) runs every task in a disposable worker container with read-only rootfs, no keys, no database, and per-task egress proxying. Model-agnostic (Anthropic/OpenAI-compatible endpoints or local Ollama). Offensive-security tooling for authorized targets only; the runner starts containers via the host Docker socket and an optional "turbo mode" auto-approves most requests. (GitHub Trending via luongnv.com digest, Dec 13; github.locker; upstar.dev) — https://github.com/BaaRai/ARTEX
- **microsoft/FreeHand** — ★11.2K, **+7.7K this week** (top-ranked AI-agent repo, Dec 7–13). "The bitter lesson, applied to agent harnesses": preset workflows help weaker models but hold frontier ones back, so FreeHand keeps only **one bash tool, a ~200-word prompt, model-managed context**, and meters for context/cost/time — nothing else. The strongest statement yet of the minimal-harness school. (upstar.dev weekly ranking, Dec 13; starpace.dev) — https://github.com/microsoft/FreeHand
- **cloudflare/security-audit-skill** — ★86.4K, **+1,416/day** (+51.8K in 53 days, ~977/day). A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings; the fastest cumulative gainer among security-tooling repos. (GitHub Trending via luongnv.com, Dec 13; RepoRadar monthly) — https://github.com/cloudflare/security-audit-skill
- **mksglu/context-mode** — ★38.1K, **+1,274/day** (+29.9% in 59 days). A free, local plugin that keeps tool output out of the coding agent's context window using a sandbox and SQLite FTS5 search — claims 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OpenCode, Gemini CLI, Copilot CLI and more; zero telemetry. (GitHub Trending via luongnv.com, Dec 13) — https://github.com/mksglu/context-mode
- **KKKKhazix/khazix-skills** — ★23.6K, **+321/day**. Seven Agent Skills (multi-model "agent-cast" collaboration, a leader skill that turns vague ideas into clear goals, disk-wide storage-analyzer, "neat-freak" doc/memory alignment) following the open Agent Skills standard, installable across 40+ agents (Claude Code, Codex, Cursor) as one marketplace plugin. A reference for how to split and write reusable skills. (quidproquo.cc digest, Dec 13) — https://github.com/KKKKhazix/khazix-skills
- **MervinPraison/PraisonAI** — ★10.1K, **+203/day**. Open-source Python agent framework built to run **fully offline** (example: `ollama/llama3.2`, no API key), split into separately installable packages for agents, bots, code, MCP, and training — aimed at regulated teams. An early-access "Private AI" program (sales-led, not in the open package) moves tasks to your own model only after quality tests pass. (quidproquo.cc digest, Dec 13) — https://github.com/MervinPraison/PraisonAI
- **HelixDB/helix-foundry** — ★2.5K. Connect company databases/SaaS/docs, let an agent draft an ontology, load it into HelixDB as one explorable knowledge graph where **every value traces to its source row or quote** — pitched as an open-source alternative to Palantir Foundry's ontology; runs entirely locally with Docker + Ollama/LM Studio; agents query via Helix MCP or the built-in Analyst. (quidproquo.cc digest, Dec 13) — https://github.com/HelixDB/helix-foundry
- **CopilotKit/OpenBot** — ★15.6K, +87.4% in 44 days; **v1.0.0 stable** (Nov 9) with 56 releases since Oct 30. Self-hostable workspace for AI coworkers: sign-in, tool permissions, action policies, and audit enforced at its API; per-user/bot VMs; any AG-UI-protocol agent plugs in; Helm charts for Kubernetes. Template is MIT but requires separately licensed Copilot Intelligence for production. (GitHub Trending via luongnv.com, Dec 13) — https://github.com/CopilotKit/OpenBot
- **wrong-nebula/sculta** — ★22.5K in 11 days. A **1.2 MB pure-Rust 3D modeling engine for AI agents** — an independent alternative to headless Blender with B-rep modeling, CLI, and MCP server. (upcurrent.dev, Dec 13) — https://github.com/wrong-nebula/sculta
- **Framework releases:** LangGraph **1.3.3** deprecates v3 event streaming; CrewAI **1.15.52** graduates conversational agents from experimental (quidproquo.cc, Dec 13). Top-starred agentic repos remain bytedance/deer-flow (★86.4K), microsoft/autogen (★62.0K), Tencent/WeKnora (★39.4K), zeroclaw-labs/zeroclaw (★33.8K), QwenLM/qwen-code (★31.3K) (momentum.bitsky.ai, Dec 12).

---

## Security & Remediation Watch

*Secondary section — carried forward from the main report. Focus: severe, newly disclosed or newly confirmed vulnerabilities with broad worldwide impact.*

### 🚨 DEADLINE TOMORROW (Dec 14) — Vite dev-server RCE CVE-2026-140097 (CVSS 9.1): Havoc C2 confirmed; KEV federal deadline is Dec 14

**What:** A critical, **actively exploited** pre-authentication RCE in **Vite**, the frontend build tool behind Astro, Nuxt, SvelteKit, and Remix (GHSA-p4f5-76q4-ffq7, CWE-116). Request-derived module identifiers from the `__vite-browser-external:<suffix>` and `__vite-optional-peer-dep:<suffix>` virtual modules are embedded into trusted generated JavaScript without escaping, letting a remote unauthenticated attacker inject an import that bypasses the `server.fs` allow list and reach code execution in the Node.js process via `new Worker` / `import.meta.glob` eval (bypassing hidden globals via `globalThis.process.getBuiltinModule`). **Only dev servers explicitly exposed to the network** (`--host` / `server.host`) are affected — localhost-bound servers and production static builds are not. CISA added it to KEV on **December 11** with a federal deadline of **December 14 — tomorrow** — and "Forensic triage required per BOD 26-04: Yes"; SSVC marks exploitation active, automatable, total technical impact. Exploitation timeline: first exploitation **December 1**, a backdoor December 2, **mass scanning from December 5 by 700+ source IPs**, and Unit 42 reported an intrusion on **December 10 delivering a Havoc C2 implant** via a Rust-based loader (`cellbudget.exe`, posing as a battery-management app, per Beazley/Unit 42). A public PoC exists. Shodan counted at least 15,225 internet-facing Vite servers worldwide (1,775 in the EU) as of Dec 12.
**Remediation:** upgrade to **Vite 6.4.6, 7.3.8, 8.1.7, 8.2.5, or 8.3.7** (and **vite-plus 1.5.1**); there are **no fixed releases for the 4.x/5.x lines** — move to a fixed line. Bind dev servers to loopback (`server.host: '127.0.0.1'`, never `--host 0.0.0.0`; in Docker use `'127.0.0.1:5173:5173'`, not `'5173:5173'`), check lockfiles for indirect Vite (e.g. via `@angular/build`), and **rotate every secret readable by an exposed dev server** (env files, cloud credentials) since December 1 — upgrading does not remove an attacker already inside.
- https://www.cisa.gov/news-events/alerts/2026/12/11/cisa-adds-one-known-exploited-vulnerability-catalog
- https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7
- https://labs.beazley.security/advisories/BSL-A1264
- https://incidenture.com/2026/vite-cve-2026-140097-exploited/
- https://cvetodo.com/cve/CVE-2026-140097
- https://ctipilot.ch/entries/2026-12-12/cve-2026-140097-vite-dev-server-request-injection-reads/

### 🚨 Ongoing — NemesIIS CVE-2026-142748 (CVSS 9.8): exploitation a week old and still active; 8+ exploit groups, web shells, stolen machine keys

**What:** Microsoft's December 8 Patch Tuesday fix for **NemesIIS (CVE-2026-142748, CWE-94 code injection in classic ASP.NET's dynamic compilation pipeline)** is being exploited at scale and **attacks continue**: Acronis TRU (Dec 11–12 update) has now seen **at least eight separate groups** using the exploit — some hitting the same server sequentially, so clearing one alert does not mean the server is clean — and on December 10–11 attackers began **writing web shells and stealing ASP.NET machine keys** on newly compromised servers, alongside password stealers and a remote-access implant that **reinstalls itself every five minutes via scheduled tasks**. Unit 42 measured the exposure: **1.2M+ internet-exposed ASP.NET instances across ~869K IPs** on affected .NET Framework lines in the week before the patch, **>90% of them on IIS**; Kevin Beaumont estimates ~3.7M potentially vulnerable internet-facing IIS servers from Shodan data. Huntress counted ~400 servers at ~200 organizations (3,374 compromised servers per yesterday's tally); one IR firm counted 2,261 hosts hit by December 10. Affects **.NET Framework 3.5, 4.6.2–4.7.2, 4.8, 4.8.1** on supported Windows 10/11 and Server 2016–2025 (researchers also list Server 2012/2012 R2, for which **Microsoft lists no fix**); default IIS installs with ASP.NET enabled are vulnerable out of the box, and code runs with the web app's permissions (SYSTEM on Exchange). CISA KEV since December 9, federal deadline **December 12 (passed)**, ransomware use flagged "Known." The vulnerability was discovered by Searchlight Cyber's Adam Kues with help from OpenAI's AI models and reported December 2 — six days before the fix.
**Remediation:** install the **December 8, 2026 .NET Framework security update** (per MSRC advisory) and **restart servers** (required when affected files are in use — the normal state on ASP.NET servers; the cumulative update alone does not fix it on most systems); Azure WAF custom rules are an interim complement, **not a replacement**; **rotate ASP.NET machine keys** (stolen keys survive patching), app-pool/service passwords, and connection strings; hunt from Dec 8 onward for `w3wp.exe` spawning cmd/powershell, unexpected `.aspx`/`.ashx` files (especially `_vti_*`), new scheduled tasks, Defender exclusions, and outbound to documented C2; **Windows Server 2012/2012 R2: no fix exists** — isolate or take offline; treat any internet-facing IIS/ASP.NET host unpatched before Dec 8 as potentially compromised and forensically triage.
- https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748
- https://www.acronis.com/en/blog/posts/critical-nemesiis-vulnerability-in-iis-and-aspnet-what-you-need-to-know/
- https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerability-impacting-aspnet-and-net-framework-requires-immediate-patching
- https://watchtowr.com/intelligence/nemesiis-microsoft-iis-remote-code-execution-cve-2026-142748/
- https://socradar.io/blog/nemesiis-iis-aspnet-rce-cve-2026-142748-patched/
- https://biscomputer.com/security-advisory-cve-2026-142748/
- https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748

### 🚨 Deadline TODAY (Dec 13) — Fortinet CVE-2026-147577, TeamCity CVE-2026-136858, IIS CVE-2026-105519

**What:** Three KEV entries hit their federal remediation deadline **today, December 13**: **CVE-2026-147577** (Fortinet FortiManager/FortiAnalyzer improper authentication, CVSS 9.6, exploited in the wild on FortiManager builds 8.0.1–8.0.2 and 7.6.8 — fix **8.0.3+/7.6.9+**; a second Fortinet flaw **CVE-2026-149137, CVSS 9.8**, reaches the 7.2 branch and should be swept in the same review); **CVE-2026-136858** (JetBrains TeamCity authorization bypass via user-controlled key, CVSS 9.1 — unauthenticated build-agent takeover and CI/CD secret theft; upgrade to **2026.1.7 / 2026.2.3 / 2026.3** or the security patch plugin, then rotate build secrets); and **CVE-2026-105519** (the IIS path-equivalence zero-day, CVSS 8.1 — December 10 out-of-band update + restart). Palo Alto PAN-OS SAML flaw **CVE-2026-0342** (CVSS 8.3, active exploit attempts confirmed against PA-Series/VM-Series/Panorama with SAML profiles) remains due **Dec 24**.
**Remediate now:** patch internet-facing FortiManager/FortiAnalyzer and TeamCity first — both are agent/credential stores whose compromise cascades into CI/CD and network infrastructure; verify the CVE-2026-105519 out-of-band update plus reboot landed everywhere.
- https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog
- https://securityaffairs.com/205223/hacking/u-s-cisa-adds-jetbrains-teamcity-fortinet-and-palo-alto-networks-pan-os-flaws-to-its-known-exploited-vulnerabilities-catalog.html

### 🚨 Carry-forward, still no permanent fix — Exchange OWA zero-day CVE-2026-145693 (CVSS 9.3, actively exploited)

**What:** Disclosed December 6 and added to KEV December 7, **CVE-2026-145693** is an XSS/spoofing flaw in **Exchange Server OWA**: a crafted email, opened by a user in OWA, executes JavaScript in that user's browser session — enough to **read or send mail as the user**. Microsoft confirms active exploitation ("Exploitation Detected"); Exchange Online is not affected, **Exchange Server SE at all update levels is**, and out-of-support 2016/2019 should be considered permanently vulnerable. **No permanent security update exists yet** (Microsoft says one is coming for SE); it was not fixed in the December Patch Tuesday wave (SecurityWeek).
**Remediation now:** enable the **Exchange Emergency Mitigation Service** on SE servers updated to June 2026+ (mitigation auto-applies via EEMS), or run the **EOMT tool specifying CVE-2026-42897** — the mitigation is identical to the May 2026 one, so servers that kept it are already protected; verify **M2.1.0** appears under `MitigationsApplied` (not `MitigationsBlocked`) via `Get-ExchangeServer | Format-List Name, MitigationsApplied, MitigationsBlocked`, and check with the Exchange Health Checker. The CSP-based mitigation **does not protect IE or Edge-in-IE-mode clients** — block those from OWA. If you installed Exchange SE CU1, the December 2026 security update is still required when released. CCB Belgium and CERT-EU (advisory 2026-023) both call for immediate mitigation verification; assume breach for exposed OWA servers without verified mitigation on/after Dec 6.
- https://msrc.microsoft.com/update-guide/en-US/advisory/CVE-2026-145693
- https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588
- https://www.cisa.gov/news-events/alerts/2026/12/07/cisa-adds-one-known-exploited-vulnerability-catalog
- https://digital.nhs.uk/cyber-alerts/2026/cc-4909
- https://www.cert.europa.eu/publications/security-advisories/2026-023

### ⚠️ KEV deadlines hit yesterday (Dec 12) — verify: Cisco SEG, F5 BIG-IP APM, Linux kernel, WhatsApp, F5 AI Guardrails

**What:** CISA's December 9 KEV additions carried **December 12 federal deadlines** (BOD 26-04 three-day windows with forensic triage; calendar days, weekends included):
- **CVE-2026-131530 — Cisco Secure Email Gateway** (AsyncOS 13.0–16.5): code injection in the Anti-Spam engine's email-header parsing → **root-level command execution** from a crafted email; patch per Cisco advisory cisco-sa-esa-code-inj-8zUTerfW.
- **CVE-2026-145717 — F5 BIG-IP APM** (17.1.x, 17.5.x, 21.1.0 with VDI profiles): eval injection → attacker code execution in the Traffic Management Microkernel; patch per F5.
- **CVE-2026-52910 — Linux kernel** (CVSS 7.8): BPF reuseport race condition → use-after-free, local privilege escalation to root; fixed stable versions **5.10.259, 5.15.210, 6.1.176, 6.6.143, 6.12.94, 6.18.36, 7.0.13, 7.1** (distro kernels may carry the patch under their own versioning).
- **CVE-2026-23871 — WhatsApp for Android/Business** (crafted Click-to-WhatsApp ad-reply leaks the device IP; update to **2.26.17.4+**) — due Dec 23.
- **CVE-2026-144435 — F5 AI Guardrails & Red Team** (SSRF when the non-default `CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL` is enabled; fixed before 10.160.5.1) — due Dec 23; note this is **AI tooling itself** in the KEV catalog.

Sources:
- https://www.cisa.gov/news-events/alerts/2026/12/09/cisa-adds-six-known-exploited-vulnerabilities-catalog
- https://aisecuritytimes.com/cybersecurity/cisa-kev-december-9-2026-six-exploited-vulnerabilities
- https://k4i.com/cisa-adds-6-exploited-vulnerabilities-in-cisco-microsoft-and-others-products-december-9-2026/

### ⚠️ Context — December Patch Tuesday: 1,541 flaws, four zero-days; Exchange zero-day still unpatched

Microsoft's December 2026 Patch Tuesday fixed **1,541 vulnerabilities including four zero-days** (BleepingComputer; Rapid7 counts 1,329 own-product CVEs with 811 in Windows; CrowdStrike counts 1,314 CVEs / 105 critical) — the largest release of 2026 — but **did not fix the actively exploited Exchange OWA zero-day** (CVE-2026-145693, above), per SecurityWeek. A separate related IIS flaw fixed the same day, **CVE-2026-145705** ("iis2bleed", CVSS 7.5, web-server memory leak over HTTP/2–HTTP/3; KB5134635 Server 2025 / KB5133464 2022 / KB5134640 2019), has no reported exploitation.

Sources:
- https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/
- https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/
- https://www.crowdstrike.com/en-us/blog/patch-tuesday-analysis-december-2026/

### 🔮 Watch — AI-driven offense and defense converging

Two trends from this week's research belong on the remediation radar: (1) **AI-discovered vulnerabilities are now a disclosure channel** — NemesIIS was found by Searchlight Cyber's Adam Kues *with help from OpenAI's AI models* and reported Dec 2, six days before the fix; and (2) **AI remediation tooling is being productized under vetting** — Fireworks' Forge-cyber-1 (70.1% CWE-bench v2, no public weights) and the KEV-listed F5 AI Guardrails SSRF show both sides of the AI-security loop maturing simultaneously. Meanwhile **ARTEX**, the AI attack framework Sophos observed running attack stages autonomously inside the NemesIIS wave, is itself now among the fastest-growing repos on GitHub Trending (★39.2K) — AI-driven offense is both in the wild and in the mainstream. Enterprises should expect AI-assisted exploit development against unpatched KEV entries and start treating "patched + forensically triaged" as the only acceptable state for internet-exposed assets.

**Also tracked (carried forward):** **TYPO3 CVE-2026-125160** due **Dec 14** (same day as the Vite entry); **Acronis Backup CVE-2026-87887** due **Dec 17**; **Shibboleth SP / OpenSAML SAML forgery CVE-2026-145755** (CVSS 9.1 — update OpenSAML C++ ≥ 3.3.2, disable the ECP endpoint); **WP Rocket unauthenticated RCE CVE-2026-125812** (CVSS 9.8, active exploitation, plugin on 5.5M+ sites — update ≥ 3.24.2 and hunt for planted `wp-media-*.php` files); **Veeam Service Provider Console** CVE-2026-58072/58073 (9.0/9.5, exploited per Canada's Cyber Centre — fix 9.3.0.35057); **Rejetto HFS CVE-2026-61500** (KEV-listed past due — upgrade or take offline); **Chrome P-256 CA distrust** (deadline Mar 15, 2027 — the renewal trap is live: 90-day certs issued from a P-256 CA on/after Dec 15 will break on the deadline date); SAP December Patch Day two CVSS 10.0s (Commerce Cloud yForms CVE-2026-120171, BTP Kyma API Gateway CVE-2026-120164).

---

## Sources

All URLs below were live-verified via HTTP check on December 13, 2026 (America/Los_Angeles), except where noted in the Compilation Note.

**AI research & models:**
- https://github.com/openai/math
- https://github.com/openai/math/commit/2c4c41bc28c6b9ea621a8ca587988cfff55c269c
- https://www.unite.ai/openai-adds-12-manuscripts-claiming-riemann-and-abc-proofs/
- https://cellcog.ai/blog/openai-abc-riemann-proofs/
- https://thedefiant.io/frontier/ai/openai-posts-12-math-preprints-including-a-riemann-claim
- https://aiweekly.co/alerts/openai-posts-12-preprints-claiming-abc-schanuel-riemann-proofs
- https://aleph-alpha.com/en/blog/bienenelfe-mini/
- https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini
- https://theailandscape.com/news/aleph-alpha-bienenelfe-mini-open-research-model
- https://aiexplorershub.com/news/2026-12-13-aleph-alpha-releases-bienenelfe-mini-an-open-english-german-research-model-that
- https://hol.org/blog/bienenelfe-mini
- https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai
- https://huggingface.co/Cloudflare/clef-2
- https://blog.cloudflare.com/clef-decision-models/
- https://ai123.com/newshub/20649
- https://hol.org/blog/cloudflare-clef-2
- https://madeinjapan.dev/news/cloudflare-clef-2-qwen4-decision-model
- https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/
- https://dirtystatic.com/articles/github-copilot-decision-models-enter-public-preview/
- https://ultrathink.ai/news/github-copilot-adds-decision-models
- https://finance.yahoo.com/technology/ai/articles/openais-flagship-gpt-6-3-122300344.html
- https://eyssen.ai/blog/latest-ai-news-35/latest-ai-news-december-12-2026-649
- https://chipdispatch.com/articles/openai-ships-gpt-6-3-astra-at-8-40-per-million-tokens
- https://aiholics.com/new-ai-models-this-week-2026-12-13
- https://alcybr.com/blog/openai-releases-gpt-6-3-astra-with-native-audio-and-video-inputs
- https://openai.com/index/introducing-gpt-6-3-astra/
- https://thebostonreport.com/2026/12/12/openai-gpt-6-3-astra-launch
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
- https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/
- https://www.axios.com/pro/health-tech-deals/2026/12/09/kaon-debut-265m-brain-mapping

**GitHub projects & trending:**
- https://github.com/BaaRai/ARTEX
- https://github.com/microsoft/FreeHand
- https://github.com/cloudflare/security-audit-skill
- https://github.com/mksglu/context-mode
- https://github.com/KKKKhazix/khazix-skills
- https://github.com/MervinPraison/PraisonAI
- https://github.com/HelixDB/helix-foundry
- https://github.com/CopilotKit/OpenBot
- https://github.com/wrong-nebula/sculta
- https://upcurrent.dev/trending-ai-github-repos/agents/
- https://luongnv.com/news/trending/index.html
- https://quidproquo.cc/posts/daily/2026-12-13-ai-agent-github-digest-en/
- https://upstar.dev/t/ai-agents
- https://momentum.bitsky.ai/t/agentic.html
- https://github.locker/topics/autonomous-agents
- https://starpace.dev/monthly/2026-12/coding-agents
- https://reporadar.spreix.com/reports/monthly/2026-12

**Security & remediation:**
- https://www.cisa.gov/news-events/alerts/2026/12/11/cisa-adds-one-known-exploited-vulnerability-catalog
- https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7
- https://labs.beazley.security/advisories/BSL-A1264
- https://incidenture.com/2026/vite-cve-2026-140097-exploited/
- https://cvetodo.com/cve/CVE-2026-140097
- https://ctipilot.ch/entries/2026-12-12/cve-2026-140097-vite-dev-server-request-injection-reads/
- https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748
- https://www.acronis.com/en/blog/posts/critical-nemesiis-vulnerability-in-iis-and-aspnet-what-you-need-to-know/
- https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerability-impacting-aspnet-and-net-framework-requires-immediate-patching
- https://watchtowr.com/intelligence/nemesiis-microsoft-iis-remote-code-execution-cve-2026-142748/
- https://socradar.io/blog/nemesiis-iis-aspnet-rce-cve-2026-142748-patched/
- https://biscomputer.com/security-advisory-cve-2026-142748/
- https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748
- https://msrc.microsoft.com/update-guide/en-US/advisory/CVE-2026-145693
- https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588
- https://www.cisa.gov/news-events/alerts/2026/12/07/cisa-adds-one-known-exploited-vulnerability-catalog
- https://digital.nhs.uk/cyber-alerts/2026/cc-4909
- https://www.cert.europa.eu/publications/security-advisories/2026-023
- https://www.cisa.gov/news-events/alerts/2026/12/09/cisa-adds-six-known-exploited-vulnerabilities-catalog
- https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog
- https://aisecuritytimes.com/cybersecurity/cisa-kev-december-9-2026-six-exploited-vulnerabilities
- https://k4i.com/cisa-adds-6-exploited-vulnerabilities-in-cisco-microsoft-and-others-products-december-9-2026/
- https://securityaffairs.com/205223/hacking/u-s-cisa-adds-jetbrains-teamcity-fortinet-and-palo-alto-networks-pan-os-flaws-to-its-known-exploited-vulnerabilities-catalog.html
- https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/
- https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/
- https://www.crowdstrike.com/en-us/blog/patch-tuesday-analysis-december-2026/
- https://www.cisa.gov/known-exploited-vulnerabilities-catalog

---

## Compilation Note

Compiled Sunday, December 13, 2026 (09:12–09:45 PST, America/Los_Angeles) by the ai-research cron job. Research pass covered Dec 12–13, 2026 via live web search across OpenAI's GitHub (openai/math + commit 2c4c41b), Unite.AI, The Defiant, cellcog.ai, aiweekly, Aleph Alpha, Hugging Face, The AI Landscape, aiexplorershub, hol.org, Cloudflare's changelog/blog, ai123, madeinjapan.dev, the GitHub Changelog, Dirty Static, Ultrathink, Yahoo Finance/Business Wire (DualEntry Accounting AI Benchmark), eYssen AI daily digest, ChipDispatch, AIholics, AlCybr, Google Blog, Grafana press, Axios Health Tech, upcurrent.dev, luongnv.com GitHub Trending digest (Dec 13), quidproquo.cc agent digest (Dec 13), upstar.dev, momentum.bitsky.ai, github.locker, starpace.dev, Reporadar, CISA KEV alerts (Dec 7/9/10/11), Unit 42, Acronis TRU, Beazley BSL-A1264, Watchtowr, SOCRadar, BisComputer, MSRC, NHS England, CERT-EU, SecurityAffairs, AISecurityTimes, K4i, BleepingComputer, SecurityWeek, CrowdStrike, and live URL verification of every source. All five advancement stories are new relative to the December 12 edition (which led on GPT-6.3 Astra's launch, Meta's PSIVal, Ai2's Molmo 3, Anthropic's Risk Report revision + Claude Duet GA, and Databricks Instructed-Retriever-2): today's leads — the openai/math bulk release, Bienenelfe-Mini, the Clef 2 + Copilot decision-model wave, the DualEntry/Agent Arena independent benchmark pushback, and the Meta Universal Brain Model + 21-release week wave — were not covered yesterday, as were the new use cases (headless decision calls, AI math as verifiable artifacts, observability agents, brain-signal foundation models, AI security remediation, offline agent stacks, agent-payments compliance). Security Watch updates yesterday's items with today's status (Vite KEV deadline now Dec 14 with 700+ IP mass scanning and the Havoc C2 timeline; NemesIIS at 8+ exploit groups with web shells and machine-key theft per Acronis TRU; the Fortinet/TeamCity/IIS trio now due today Dec 13; the Dec 9 KEV batch deadlines hit yesterday Dec 12) and carries forward the Exchange OWA zero-day, Shibboleth CVE-2026-145755, WP Rocket CVE-2026-125812, the Chrome P-256 renewal trap, and the remaining KEV calendar. Two referenced pages (CCB Belgium's CVE-2026-145693 advisory and Rapid7's Patch Tuesday post) returned 403/timeout to automated URL checks and were replaced with equivalent verified sources (Microsoft MSRC/Exchange team blog, NHS England, CERT-EU; BleepingComputer/CrowdStrike/SecurityWeek). Benchmark figures, star counts, and exploitation statistics are as reported by the cited outlets and were not independently reproduced.
