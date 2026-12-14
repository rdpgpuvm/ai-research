# 🔬 Agentic AI & Generative AI Research Report — Monday, December 14, 2026

*Compiled Monday, December 14, 2026 (America/Los_Angeles) from a fresh research pass on December 13–14, 2026. Today's edition is led by **DeepSeek shipping V4.1-Flash-1214 — an MIT-licensed ~763B-parameter checkpoint whose headline feature is parallel tool calling, lifting Terminal-Bench 4.1 from 39.2 to 61.1 and OSWorld V2.1 from 74.9 to 83.3 in a single release**; **the OpenAI Riemann-hypothesis story taking its first independent turn: MIT's Andrew Sutherland rebuilt the claimed proof's 199,784 lines of Lean in a network-isolated sandbox and reported every check passing, while number theorists warn the formal statements and manuscripts still need human review**; and **the Allen Institute revealing at NeurIPS that its next fully-open Olmo — a 72.6B MoE with 4.1B active — pretrained on 14T tokens in 17.8 days on 3,072 Cloud TPUs, matching Olmo 3 32B with roughly 70% less compute**. Meta's new Mini-Frontier-Lab benchmark lands a sober counterweight to agent hype: eight frontier agents hit expert-level results in just **3.4% of 464 realistic LLM-training trials** (1.1% overall). The open-research wave continues with **Thinking Machines' Inkling 2 Mini Base (26.4B looped-MoE base checkpoint, Apache 2.0)**, **DeepMind's AlphaFold Kinome (154.7M kinase predictions)**, and **Alibaba's Qwen-SVG (generates images, animation, text, and audio as code)**. Security Watch is headlined by **NemesIIS (CVE-2026-142748) escalation: Unit 42 observed Sorry ransomware deployed through the flaw on an Exchange server — a fully in-memory chain that encrypts within seconds — plus four more exploit clusters on Dec 12–13, with Huntress counting 3,395+ impacted servers**, the **Vite dev-server RCE CVE-2026-140097 whose CISA KEV federal deadline is TODAY (Dec 14)**, and **a fresh Dec 14 disclosure batch including a CVSS 9.9 path-traversal flaw in the open-gsd gsd-core MCP server (CVE-2026-150804)** plus a Watchtower notice that **Langflow code-execution flaws (CVE-2026-93680/CVE-2026-10134) are being exploited with ~2,314 internet-facing systems still vulnerable**. Figures below are as reported by the cited outlets and are not independently verified.*

---

## Top 5 Latest Advancements

### 1. DeepSeek Releases V4.1-Flash-1214 — Parallel Tool Calls, Big Agentic Jumps, MIT Weights (Dec 14)

**What happened:** On December 14, DeepSeek released **DeepSeek-V4.1-Flash-1214**, an upgrade to its open-weight V4.1-Flash line, with weights on Hugging Face and ModelScope under the **MIT license** for both repository and weights (Hugging Face; ModelScope; The Decoder; AI/TLDR; TPS Report). The Hugging Face model page lists **763B parameters** (Interconnects via TechMeme describes it as a 550B MoE; Unsloth's local-run guide describes a **552B backbone plus 196B "Engram" parameters** with SSD-offload support), a **1M-token context window**, recommended max_tokens of 256K+, and temperature/top_p of 1.0. The headline change is **parallel tool calling**: the model can fire several independent tool requests in one round trip instead of sequentially, which DeepSeek says cuts wall-clock time on multi-step agentic work while total output length stays similar to its predecessor. Official model-card numbers vs. the October 1017 checkpoint: **Terminal-Bench 4.1: 39.2 → 61.1** (Minimax M4: 56.6, Kimi K3.1 Pro: 68.2, GPT 6.2 Sol: 61.5, Claude Opus 5.5: 66.4); **Terminal-Bench Science 0.1: 11.3 → 46.5**; **OSWorld V2.1: 74.9 → 83.3**; **THU-ResearchMath (private Tsinghua set, 65 research-level problems): 42.7 → 65.7**; **SWE-sweep: 4.9 → 13.1**. DeepSeek says it was **jointly trained on NVIDIA and Ascend 950DT GPUs** (AIBriefs) — notable given US export restrictions on China — and presents gains on two internal self-improvement benchmarks (Internal-RSI-Infra-Bench, Internal-Ascend-Kernel-Bench) as progress toward models that assist their own training, though no details were given. For computer use, the model works with **DeepSeek Harness, Codex, Claude Code, and OpenCode** via DSH CUA, Trycua, and Codex CUA backends (AI/TLDR). DeepSeek also shipped **DeepSeek-recipe**, a set of Rust libraries with Python bindings that translate Messages/Chat Completions/Responses API formats into DeepSeek's internal conversation format and parse reasoning steps, tool calls, and images (The Decoder). The API name stays **`deepseek-flash`** with unchanged pricing; the older `deepseek-v4-flash` and `deepseek-v4-flash-vision-exp` names now route to 1214 at the Flash rate. One availability caveat: the model is **not currently offered through EU in-region routing** (rclabs AI Daily). DeepSeek itself concedes the model still trails leading proprietary models, and The Decoder notes the update came relatively late this cycle while OpenAI and Anthropic gear up their next midrange generation.

**Why it matters:** This is the clearest signal yet that the open-weight race has shifted from raw benchmark scores to **agent throughput economics** — parallel tool calls attack the wait-time that dominates real agentic workloads, and a 22-point Terminal-Bench jump in one checkpoint suggests post-training iteration speed, not scale, is where the gap is closing. The joint NVIDIA/Ascend training claim, if it holds up, is a meaningful data point on China's compute-sovereignty path. For teams building agents, an MIT-licensed, 1M-context model that beats its predecessor on every listed agentic benchmark — and ships a prompt-encoding reference for self-hosting — lowers the bar for running capable agent models on your own infrastructure.

**Sources:**
- https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
- https://modelscope.cn/models/deepseek-ai/DeepSeek-V4.1-Flash-1214
- https://the-decoder.com/deepseeks-v4-1-flash-1214-update-speeds-up-agents-with-parallel-tool-calls-and-expanded-computer-control/
- https://ai-tldr.dev/releases/deepseek-v4-1-flash-1214/
- https://tpsreport.news/news/deepseek-v4-1-flash-1214-763b-1m-context-mit
- https://unsloth.ai/docs/models/deepseek-v4.1-flash
- https://aibriefs.news/ai-news-today
- https://api-docs.deepseek.com/guides/computer_use/

---

### 2. OpenAI's Extended-RH Proof Passes Independent Lean Checks — With Human Review Still Ahead (Dec 13)

**What happened:** The follow-up to Saturday's bulk math release arrived Sunday: **MIT mathematician Andrew Sutherland ran OpenAI's claimed extended Riemann hypothesis proof through independent machine verification and reported every test he ran passed** (Autonomous Observer; ryanhan.ai; The Decoder; deskofai/The Information). Sutherland **rebuilt the proof's 199,784 lines of Lean in a sandbox with no network access**, and two independent checkers accepted all **2,008 modules** they replayed — a count that includes a companion proof of the abc conjecture posted the same day. His verification log is public at math.mit.edu/~drew/erh/. Critically, Sutherland is precise about what this does and does not settle: the statements he checked are **OpenAI's own translations of the problems into Lean**, and "whether they say what the papers claim is a separate question, not settled by these checks." Nothing has been peer reviewed. Number theorist **Abhishek Saha says the proof bears little resemblance to human mathematics** (The Decoder called it "a psychedelic dream conjured up by a superhuman AI" in its headline), and OpenAI itself labels the collection "raw research data, rather than polished academic papers." deskofai's analysis of the repository adds scale context: **748 manuscripts in 379 families**, produced by an unnamed internal model posed ~4,000 problems at roughly **three hours of ChatGPT Pro thinking compute per result**, with **about 42% of top-line results formalized** — and OpenAI's own README warns that "some of the unformalized results could have issues." OpenAI's release history notes that on **December 7, Anthropic mathematician Levent Alpöge announced he and a colleague had used Claude to obtain results on several of the same problems** by publishing formal Lean statements; OpenAI writes that it "defer[s] to the math community completely on matters of credit, precedence, and concurrent work." The business backdrop turned sour the same weekend: **The Wall Street Journal reports OpenAI missed nearly all of its November revenue targets — enterprise 42% below plan, total revenue up only ~3% from October — tying much of the miss to the weak reception of GPT-6.2 Astra**, after which GitHub, Jane Street, and OpenRouter cut spending (aiproplaybook via WSJ).

**Why it matters:** This is the first real test of the emerging "AI produces, machines verify, humans interpret" pipeline at frontier-math scale — and it exposes the gap precisely: formal checking is now fast enough to keep up with AI-generated proofs (200K lines verified in a day), but **semantic review — does the Lean statement actually encode the mathematician's claim, and is the argument comprehensible — remains entirely human and entirely unstarted**. The credit question is live too: two labs racing the same conjectures with AI, with precedence settled by who published formal statements first. Enterprises should watch this pipeline as a template for any domain where generation outpaces review; the bottleneck is now trust, not compute.

**Sources:**
- https://autonomousobserver.com/story/tech-openai-claims-a-riemann-proof-and-a-machine-check-passes
- https://math.mit.edu/~drew/erh/
- https://ryanhan.ai/news/2026-12-13
- https://deskofai.com/news/openai-posts-new-math-solutions-including-approach-to-riemann-hypothesis
- https://aiproplaybook.com/top-ai-stories/2026-12-13
- https://github.com/openai/math

---

### 3. Ai2 Pretrains Next Open Olmo on 3,072 TPUs in 17.8 Days — 70% Less Compute for Olmo 3 32B-Class Quality (Dec 13)

**What happened:** At NeurIPS in Atlanta, the **Allen Institute for AI (Ai2) shared an early look at its next fully-open Olmo model** in a post written with Google Cloud (aiexplorershub.com): a **mixture-of-experts with 72.6B total parameters and 4.1B active per token** — each expert layer routes each token to **8 of 256 routed experts plus one shared expert**. Ai2 pretrained it on **14 trillion tokens in 17.8 days on a single slice of 3,072 Cloud TPU v4 chips**, using JAX, MaxText, and Google's Pathways, after verifying that MaxText and Ai2's own PyTorch trainer produced matching loss curves. The efficiency telemetry is unusually candid: of 422 wall-clock hours, **96.3% went to training steps and only 2.0% to recovering from unplanned restarts**, with peak model FLOPs utilization rising from 12% to ~30%. Architecturally it **mixes full attention in every eighth layer with Kimi Delta Attention (a linear-attention method) in the rest** — a hybrid-attention recipe at open-model scale. Ai2 says preliminary evaluations put it **on par with or better than Olmo 3 32B with roughly 70% less training compute**. Pretraining ended November 18; reinforcement learning is underway, and Ai2 targets an **early 2027 release** with full openness (weights, data, and recipe commitments to be confirmed at release).

**Why it matters:** Fully-open pretraining is expensive enough that most "open" models are actually fine-tunes of someone else's pretraining run. Ai2 publishing a from-scratch 14T-token run with restart rates, MFU curves, and a TPU-vs-PyTorch loss-match check is the kind of operational transparency that lets the rest of the field replicate — and the 70%-compute claim, if it survives RL and full evals, undercuts the assumption that frontier-class open models require frontier-class budgets. The hybrid linear/full attention mix is also a concrete data point for anyone betting that long-context costs can be tamed architecturally rather than thrown at hardware.

**Sources:**
- https://aiexplorershub.com/news/2026-12-13-ai2-pretrains-its-next-open-olmo-a-72-6b-mixture-of-experts-model-on-3-072-googl
- https://www.allenai.org/blog (Ai2 blog, NeurIPS post)

---

### 4. Meta's Mini-Frontier-Lab: Frontier Agents Reach Expert Level in 3.4% of Real LLM-Training Trials (Dec 13)

**What happened:** Meta researchers released **Mini-Frontier-Lab**, a benchmark described in an arXiv paper (arXiv:2612.17333), measuring how frontier AI agents perform on **realistic LLM training research** (wisevoter.com). The suite has **29 open-ended tasks spanning pre-training to model serving**; each agent got **3–14 hours per task on an 8-GPU node**. **Eight frontier agents ran 464 trials total**, and the results are humbling: the **top performer, Claude Fable 5.2, cleared the expert-level bar twice in 58 attempts** (3.4% of its trials), while the **overall success rate was 1.1% — five completions out of 464 trials**. Agents **switched approach only ~4% of the time** after seeing results, mostly repeating strategies they had already tried rather than exploring. In the full-loop scenario — build a chat model from scratch end-to-end — **five of seven agents produced working chat models of 0.97B to 2.14B parameters**, but **none of the produced models solved any of the 2,055 terminal tasks** used for evaluation.

**Why it matters:** This is the most direct published measurement yet of the gap between agent-demo narratives and agent performance on the work AI labs actually do. The 1.1% success rate and the 4% strategy-switching figure together suggest today's agents are **persistent but not exploratory** — they grind rather than hypothesize, which is exactly the failure mode you'd expect from systems optimized for benchmark-shaped tasks. For anyone budgeting agentic AI for research automation, the study is a reality check: expert-level autonomy in open-ended ML engineering is still rare, and the productive pattern remains agent-assisted, human-directed.

**Sources:**
- https://wisevoter.com/world/2026/12/13/meta-benchmark-ai-agents-llm-training-research
- https://arxiv.org/abs/2612.17333

---

### 5. The Open-Research Tooling Wave: Inkling 2 Mini Base, AlphaFold Kinome, Qwen-SVG, Gemini Mini-Agents, and a 45-Second Video Model (Dec 13–14)

**What happened:** A dense cluster of open and enterprise releases over the weekend rounds out the picture (TLDR AI; thekush.codes daily brief; rclabs AI Daily; The Decoder; MarkTechPost; The Next Web; AIBriefs):

- **Thinking Machines released Inkling 2 Mini Base** — the **26.4B-parameter looped-MoE base checkpoint** from which Inkling 2 Mini was post-trained — under **Apache 2.0 on Hugging Face and Tinker**, explicitly "to facilitate open research into model character and alignment." Releasing the *pre*-post-training base is rare; it lets small labs study how alignment changes model behavior without guessing at the starting point (TLDR AI; MarkTechPost).
- **Google DeepMind released AlphaFold Kinome**, an AlphaFold 3-based model that **ranks which serine/threonine kinase phosphorylates a protein site**, shipping **154.7 million predictions across six species** in the AlphaFold Database (MarkTechPost) — a proteomics-scale resource extending the AlphaFold line from structure to signaling.
- **Alibaba's Qwen team unveiled Qwen-SVG**, a model that generates **images, animation, subtitles, text, and sound entirely as code** — SVG plus a custom audio format called CodeAudio — with no benchmarks or specs published yet (The Decoder).
- **Google shipped Gemini "mini" agents for Workspace** (onboarding, pipeline reports, launch readiness, no custom code; personal minis in preview for recurring multi-step background tasks) and **Antigravity v2.39.0** (conversation fork, personal Gemini API key support) (The Decoder).
- **Alibaba's ATH lab launched HappyWan**, generating **up to 45 seconds of video with synchronized dialogue, music, and sound effects in one pass**, guided by up to 70 multimodal references, already live on Runway, Pika, CapCut, fal, and Vercel AI Gateway (AIBriefs).
- **Hugging Face Papers listed LingSante-3.1-flash**, an open-weight **560B-total / 25B-active MoE designed for medical reasoning and professional judgment** (thekush.codes daily brief) — continuing the vertical-MoE trend where domain models get flagship-scale total parameters but small active footprints.

**Why it matters:** The through-line is **specialization of the open stack**: base checkpoints for alignment research, structure-to-signaling proteomics models, code-as-media generators, and vertical medical MoEs. None of these are flagship headline releases; together they show the ecosystem filling in the layers *around* the chatbots — which is where most production agent systems actually live.

**Sources:**
- https://ai.tldr.tech/p/2026-12-14-tldr-ai
- https://www.thekush.codes/news/md
- https://daily.rclabs.in/day/2026-12-14
- https://marktechpost.com (AlphaFold Kinome, Inkling 2 Mini Base coverage)
- https://the-decoder.com (Qwen-SVG, Gemini mini-agents coverage)
- https://aibriefs.news/ai-news-today

---

## New Use Cases

- **Agent-driven hardware bring-up without APIs.** Historian Mark Humphries had **GPT-6.3 Astra drive a ScanPro 3000 robotic microfilm scanner** through its desktop software: it learned the controls in ~20 minutes, wrote its own control script, saved a reusable skill, and scanned a reel in under two hours at ~5M tokens (~$0.50) per reel, adjusting focus and zoom via Computer Use (The Decoder; ryanhan.ai). The pattern — computer use as a universal interface for lab and archive hardware that has no API — extends directly to microscopy, oscilloscopes, and legacy instrumentation.
- **AI agents completing a full chip design in hours.** At **Eindhoven University of Technology and its EAISI institute**, AI agents on the university's Spike-1 supercomputer took a neuromorphic chip (RISC-V processor + spiking-neural-network accelerator) from hardware logic code to finished pre-production design: agents wrote the logic, ran tests, parsed simulation logs, found and fixed errors, and **recompute-and-verify the whole design in under three hours after any edit** — work a human specialist needs months for. Models are open-weight and run entirely inside university infrastructure; the chip passes pre-production checks with factory handoff scheduled for early 2027 (karmazinmedia.com).
- **Honest small models with rule-based safety layers.** London-based **Kantesti released Kantesti Insight 1** — a LOINC lab-test mapper, a 2B-parameter Gemma 4 fine-tune that explains blood-test reports as structured data, and two fully-synthetic datasets covering 15 native report styles. Its own numbers are the interesting part: **alone the model caught only 40% of emergency cases; with a rule-based safety layer checking critical values afterward, it caught all of them** (toolsift.ai). A template for deploying small models where the safety-critical work is done by old-fashioned rules, not the model.
- **Parallel tool calling as a production pattern.** DeepSeek's 1214 release operationalizes **parallel tool calls** for coding and computer-use agents (read multiple files in one round trip), and ships **DeepSeek-recipe** Rust/Python libraries so applications can normalize Messages/Chat Completions/Responses formats into one internal representation (The Decoder; AI/TLDR). Expect agent frameworks to adopt the same fan-out pattern regardless of model vendor — it's the difference between wall-clock minutes and hours on multi-step tasks.
- **Identity checks for open-weight distribution.** The **TRACE Act** (Reps. Gottheimer and Moolenaar) would require platforms like Hugging Face and GitHub to verify who uploads or downloads covered models — government ID to upload; name, country, affiliation, verified email and phone to download, **including command-line pulls** — with coverage triggered by foreign origin plus a Commerce-set total-parameter cutoff, and fines up to $50K for platforms and $10K for users (Semafor via AINews; ryanhan.ai). If enacted, `git clone` and `huggingface-cli download` become identity-bound surfaces for large models — a structural change for open-weight distribution that teams should watch.
- **OpenAI's sales miss as a buying signal.** With WSJ reporting **OpenAI's enterprise business 42% below November plan** and customers like GitHub, Jane Street, and OpenRouter cutting spend after GPT-6.2 Astra (aiproplaybook via WSJ), enterprise AI buyers now have documented leverage: flagship-model reception is measurable, and multi-vendor strategies are being exercised at the top of the market.

---

## Top Rated GitHub Projects Leveraging Agentic/Gen AI

*Star counts and gains as displayed by the cited trending trackers on December 13–14, 2026; stars measure attention, not quality or fitness for use. This edition rotates to repos surfacing in the Dec 13–14 trending cycle; yesterday's list (ARTEX, FreeHand, security-audit-skill, context-mode, khazix-skills, PraisonAI, helix-foundry, OpenBot, sculta) remains the reference for the prior day.*

- **deepseek-ai/DeepSeek-V4.1-Flash-1214** — Trending #1 model release of Dec 14 (rclabs AI Daily; Hugging Face trending). MIT-licensed ~763B-parameter checkpoint with 1M context, parallel tool calling, and computer-use backends (DSH CUA, Trycua, Codex CUA); Unsloth shipped Dynamic GGUF quants the same day, including 1-bit builds that run on 128GB RAM with Engram on SSD. The reference open-weight agent model of the week. — https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
- **deepseek-ai/DeepSeek-recipe** — New Rust libraries with Python bindings (announced with 1214) that translate Messages/Chat Completions/Responses API formats into DeepSeek's internal conversation format, encode prompts/token IDs for V4 and V4.1, and parse reasoning steps, tool calls, images, and generation settings — application-level plumbing for multi-API agent stacks (The Decoder). — https://github.com/deepseek-ai (recipe repo, per Dec 14 announcement)
- **langchain-ai/langgraph** — Actively developed (commits Dec 8–13, including checkpoint-postgres httpx2 bumps and Docker Hub OIDC CI migration); the resilient-agent orchestration framework remains the most-committed large agent repo in the trending cycle (GitHub). — https://github.com/langchain-ai/langgraph
- **weave-os/router** — Featured in the Dec 13 "AI GitHub repos blowing up" cycle (RoboNuggets top-10); a routing layer for agent traffic, reflecting the growing "agent infrastructure" category alongside skills and memory repos. — https://github.com/weave-os/router
- **NousResearch/hermes-agent** — Featured in the same Dec 13 top-10 cycle; the agent framework behind this report's own runtime, notable for skill/plugin-driven extensibility and multi-profile operation. — https://github.com/NousResearch/hermes-agent
- **zed-industries/gpui** — ★-ranked #6 in the Dec 13 cycle; Zed's native Rust UI framework, increasingly the substrate for AI-native editor and agent-UI work. — https://github.com/zed-industries/gpui
- **langbot-app/LangBot** — ★-ranked #5 in the Dec 13 cycle; multi-platform LLM agent/robot framework with plugin ecosystem, popular for ChatGPT-style assistants across messaging platforms. — https://github.com/langbot-app/LangBot
- **koala73/worldmonitor** — ★-ranked #7 in the Dec 13 cycle; open-source monitoring/alerting agent stack. — https://github.com/koala73/worldmonitor
- **CopilotKit/OpenBot** — ★15.6K, +87.4% in 44 days (upstar.dev weekly, Dec 13); v1.0.0 stable with 56 releases since Oct 30. Self-hostable workspace for AI coworkers with sign-in, tool permissions, action policies, audit at its API, per-user/bot VMs, and AG-UI-protocol agent plug-in. — https://github.com/CopilotKit/OpenBot
- **Context: the AI-project count milestone.** Stanford HAI's 2026 AI Index counts **5.6 million AI-related projects on GitHub**, roughly five years' growth in two years (reddit.com/r/OpenSourceAI citing HAI) — the long tail of agentic tooling is now measured in millions, which makes the curated lists above more useful, not less.

---

## Security & Remediation Watch

*Secondary section — appended after the main AI research. Coverage window: disclosures and confirmations from December 11–14, 2026, prioritizing severe items affecting widely-deployed systems.*

### 🚨 Deadline TODAY (Dec 14) — Vite dev-server RCE CVE-2026-140097 (CVSS 9.1): CISA KEV federal due date is today; Havoc implant confirmed in the wild

**CVE-2026-140097** (GHSA-p4f5-76q4-ffq7, GitHub CNA score **9.1 CVSS v4.0**; Red Hat 8.1 CVSS v3.1 citing high attack complexity) is a critical flaw in the **Vite dev server**: two virtual modules (`__vite-browser-external`, `__vite-optional-peer-dep`) embed request-URL text without escaping, letting an **unauthenticated** attacker inject code, read files outside the `server.fs` allow list, and reach Vite's eval-based parsing of `import.meta.glob`/`new Worker` options — executing code in the dev server's Node.js process (CSA Labs; Corgea; aisecuritytimes; Rescana). **Affected:** vite 4.0.0–6.4.5, 7.0.0–7.3.7, 8.0.0–8.1.6, 8.2.0–8.2.4, 8.3.0–8.3.6; vite-plus ≤1.5.0 — **only when the dev server is explicitly network-exposed** (`--host` flag or `server.host` config; default is localhost-only, and production builds are not affected). **Fixed Nov 9, 2026** in vite 6.4.6, 7.3.8, 8.1.7, 8.2.5, 8.3.7 and vite-plus 1.5.1. **CISA added it to KEV on Dec 11 with a federal remediation due date of TODAY, December 14**, flagged for forensic triage under BOD 26-04. Unit 42 (Dec 10) documented in-the-wild exploitation: a single unauthenticated GET → steganographic Rust loader (`cellbudget.exe`, implant hidden in a table of battery-chemistry data) → **in-memory Havoc Demon implant** beaconing over HTTPS disguised as Kubernetes API traffic, with privilege-escalation tooling and a kernel-driver dropper staged on the same server. VulnCheck dates first exploitation to Dec 1; ~15,100+ internet-facing Vite/vite-plus systems per Shodan estimates (ReconX Watchtower, Dec 14). **Remediation:** upgrade to the fixed release in every project *and commit the lockfile* (Vite 8 fixes depend on Rolldown 1.2.17/1.1.7); keep dev servers bound to localhost; **Vite 4/5 have no patched release — those lines must upgrade to 6.4.6+**; hosts reachable from outside since at least Nov 10 should be treated as potentially compromised (look-back to Nov 10; Dec 1 for exploitation window per VulnCheck), hunt for Unit 42 IOCs, and rotate any secrets the server could read.

### 🚨 Escalating — NemesIIS CVE-2026-142748 (CVSS 9.8): Sorry ransomware deployed through the flaw; 3,395+ servers hit; machine-key theft and five exploit clusters

**CVE-2026-142748 ("NemesIIS")** — unauthenticated RCE in classic ASP.NET on .NET Framework 3.5, 4.6.2–4.8.1 (Windows 10/11, Server 2016–2025; ASP.NET Core and .NET 5+ not affected) — has escalated from web-shell activity to **ransomware**. Unit 42's Dec 11 brief (updated Dec 12) reports that on **December 12 an attacker exploited the flaw to deploy Sorry ransomware (`.sorry` extension) to a vulnerable Exchange server**: exploitation → in-memory .NET loader (payload URL in a rotating custom header: X-ATOUXL/X-BEEWOS/X-XPRKPD/X-JBWHIR) → **MSBuild.exe with inline C# task** → in-memory encryptor (FileEncryptor20) → RSA-2048 + per-file AES-256 encryption, **with encryption beginning within seconds and no ransomware executable written to disk** (Exchange app pools run as LocalSystem, so everything runs inside Microsoft-signed processes). Between Dec 12–13 Unit 42 observed **four additional clusters** on an unpatched honeypot Exchange server: a second Sorry deployment (~45 min after the exploit path reopened), a hidden administrator account, a disguised cryptominer, and a failed cryptominer attempt — the last two **disabled the exploit path without patching, so a server that stops responding to probes is not necessarily safe**. **Huntress counts at least 3,395 servers in ~3,066 organizations** impacted as of Dec 12 (up from 3,247 on Dec 10), with ransomware first seen Dec 12 on **Windows Server 2012 R2 hosts — EOL since October 2026's final ESU, receiving no fixes** (Sophos confirms 2012 R2 gets no patch). CISA confirmed Dec 12 that the flaw is being used in ransomware attacks; KEV federal deadline was Dec 12. Companion flaws to patch in the same window: **CVE-2026-145705 ("IIS2Bleed")**, an http.sys out-of-bounds read that can leak ASP.NET machine keys (fixed in the December cumulative update), and **CVE-2026-105519**, the out-of-band IIS access-restriction bypass (CVSS 8.1, exploited, fixed Dec 10 in KB5143578–KB5143588 including hotpatch; "you are not protected until the restart is complete"). **Remediation (Unit 42/Huntress/CISA):** apply the Dec 8 .NET Framework updates **and restart** (reboot matters — patched components stay vulnerable in memory until restart; an IIS reset or app-pool recycle is not enough); install the Dec 10 out-of-band IIS update for CVE-2026-105519 and the December cumulative for IIS2Bleed; **rotate ASP.NET machineKeys synchronously across all servers** (theft observed in post-exploitation; stolen keys allow re-access after patching, and rotating keys alone does not evict an attacker); treat `w3wp.exe` spawning `MSBuild.exe` as a high-fidelity compromise indicator; prioritize internet-facing Exchange, SharePoint, RD Web, Citrix, and WSUS; EOL Windows Server 2012 R2 hosts must be isolated/rebuilt, not patched.

### 🆕 Disclosed Dec 14 — open-gsd gsd-core MCP server path traversal (CVE-2026-150804, CVSS 9.9) and a heavy Chrome/CVE batch

**CVE-2026-150804 (CVSS 9.9)**: the **open-gsd gsd-core `gsd-mcp-server` component fails to validate filesystem paths in `createStateIO`, allowing remote attackers to read or write arbitrary files** via path traversal — network vector, low privileges, no user interaction (CVE Brief, Dec 14). This is an **MCP server component** — i.e., AI-tooling infrastructure — and the 9.9 score with no-interaction traversal makes any exposed gsd-mcp deployment an immediate review item: upgrade per vendor guidance, restrict network exposure of MCP servers, and audit for unexpected file writes. CVE Brief's Dec 14 snapshot also notes **at least nine Chrome CVEs rated 9.6** disclosed Dec 8 (including CVE-2026-141803 and CVE-2026-141806, scored Dec 10 after disclosure without a score) — 17 critical CVEs yesterday, down 48% from the prior day but still a heavy browser-patch cadence; ensure Chrome endpoints are on current Stable and actually restarted. Also published Dec 14: **XWiki Pro Macros CVE-2026-151563 (9.3)** and CVE-2026-151414 (8.7) — failure to sanitize paired delimiters; **Nagios XI SSRF CVE-2026-150218 (8.6)**; **OpenVPN CVE-2026-135412 (8.7)**; and router/NAS command-injection batches (Ruijie ReyeeOS CVE-2026-151156, 10.0; TRENDnet TEW-635BRM CVE-2026-151115/116/117/118, 9.9–10.0; TOTOLINK A950RG CVE-2026-150795, 10.0 MQTT stack overflow) — edge-device firmware with unauthenticated RCE should be updated or taken off the internet immediately (cybersecbulletin.com; cvebrief.com).

### ⚠️ AI-workflow infrastructure under fire — Langflow exploit reports (Dec 14 watchtower notice) and the October CVE family

ReconX Watchtower's Dec 14 notice flags **Langflow: code-execution and auth-bypass flaws (CVE-2026-93680, CVE-2026-10134) reported exploited, fixes in 1.10.0–1.12.3**, rated 10.0 Critical, with **≥2,367 internet-facing Langflow OSS systems and ≈2,314 still vulnerable** per Shodan (watchtower.prociso.com, published 14/12/2026). Background from IBM's bulletin and CSA: **CVE-2026-93680 (9.8, auth bypass)** and **CVE-2026-110186 (9.8, unauthenticated RCE via improper control of code generation)** affect **every Langflow release 1.0.0–1.12.8**; the only fix is **1.13.0** (released Oct 22 — note 1.12.8 shipped the same day and remains vulnerable; there is no patched 1.12.x branch). Rapid7 published Metasploit modules for the family in October, including **CVE-2026-10134 (CVSS 10.0, unauthenticated RCE via public-flow builds through PythonCodeStructuredTool, fixed in 1.10.0)**; `LANGFLOW_AUTO_LOGIN` was on by default in 1.12.8 and signs callers in as superusers. Six earlier Langflow CVEs are already in CISA KEV. **Remediation:** inventory every Langflow deployment (`pip show langflow`, `/api/v1/version`, image tag); upgrade to a pinned 1.13.x (`pip install --upgrade "langflow==1.13.0"` or `langflowai/langflow:1.13.0`); back up DB/secret key/files first and prepare auto-login accounts for password sign-in (1.13.0 turns auto-login off by default); if you cannot upgrade within hours, bind to 127.0.0.1 or put an authenticating reverse proxy in front of every path including `/api/v1/mcp/`; check whether `/api/v1/mcp/sse` answers unauthenticated requests; review public flows' `tool_code` for unauthorized edits; rotate API keys and DB credentials the instance could read. **The broader lesson: AI workflow builders (Langflow, n8n-class tools, MCP servers) are now a primary target class — treat them with production-grade exposure controls.**

### 🚨 Carry-forward, still no permanent fix — Exchange OWA zero-day CVE-2026-145693 (CVSS 9.3, actively exploited)

The **Exchange Server OWA zero-day CVE-2026-145693** (cross-site scripting, exploited in attacks, CISA KEV since Dec 8 with a federal deadline that passed Dec 10) **still has no permanent patch on MSRC** as of this writing (itlab.cl; BleepingComputer; yesterday's report carried the same status). Microsoft's Exchange blog guidance remains the mitigation path; organizations should apply any interim mitigations published, monitor for OWA-side XSS indicators, and treat unpatched internet-facing Exchange as the highest-risk asset class this week — especially given that NemesIIS ransomware activity above is also landing on Exchange servers.

### ⚠️ KEV deadlines passed this week — verify completion

CISA added **14 KEV entries Dec 4–10, 11 with three-day deadlines** (changeriskintel.com week-50 digest). Deadlines that have now passed and should be verified as remediated: **NemesIIS CVE-2026-142748** (Dec 12 — see escalation above), **Cisco Secure Email Gateway CVE-2026-131530** (Anti-Spam engine code injection, root from one crafted email, no workarounds — update engine to **3.13.3-118+**; cloud gateway customers already patched by Cisco), **F5 BIG-IP APM CVE-2026-145717** (9.8 eval injection in TMM with VDI profiles — hotfixes for 21.1.0, 17.5.0–17.5.1, 17.1.0–17.1.3), **Linux kernel BPF reuseport race CVE-2026-52910** (7.8 — apply kernel security update), **IIS CVE-2026-105519** (Dec 13 — out-of-band update + restart), **Fortinet FortiManager/FortiAnalyzer CVE-2026-147577** (9.6 unauthenticated admin commands, exploited — fixed in 8.0.3 / 7.6.9 incl. cloud; 7.4/7.2 not affected), **JetBrains TeamCity CVE-2026-136858** (auth bypass — 2026.3 / 2026.2.3 / 2026.1.7), **Palo Alto PAN-OS CVE-2026-0342** (crypto-signature verification), and **Acronis Backup CVE-2026-87887** (deadline Dec 17 — fix in 1.8.12 / 1.9.3; keep isolated network segment + immutable offline copies). Still open with later deadlines: **WhatsApp Android CVE-2026-23871** and **F5 AI Guardrails/Red Team CVE-2026-144435** (SSRF when `CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL=True`; fix 10.160.5.1) — both due **Dec 23**. Also note **HashiCorp suspended HCP Terraform on Dec 9 after finding unauthorized access**, halting every pipeline that applies infrastructure through it (changeriskintel.com) — a supply-chain reminder that CI/CD control planes are single points of failure.

### 🔮 Watch — AI-driven offense and defense converging

OpenAI reports **GPT-6.3 Astra achieved code execution in Chrome's renderer on 90% of recent bugs, up from 60% for GPT-6.2 Astra**, meeting OpenAI's "Critical" cyber threshold (rclabs digest, Dec 13) — offensive capability growth that pairs with the defensive side (Cloudflare's security-audit-skill, Fireworks' Forge-cyber remediation model, and the Langflow/NemesIIS activity above showing attackers already chaining AI-era infrastructure flaws). Meanwhile the **TRACE Act** (identity checks for open-weight model uploads/downloads, fines to $50K) would put the first federal identity requirements on the open-weight distribution chain. Both trends say the same thing: the AI stack is now squarely inside the threat model, in both directions.

---

## Sources

*All URLs below were live at compilation time (December 14, 2026, ~09:00 PST) unless noted.*

**AI research & releases:**
- https://the-decoder.com/deepseeks-v4-1-flash-1214-update-speeds-up-agents-with-parallel-tool-calls-and-expanded-computer-control/
- https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
- https://modelscope.cn/models/deepseek-ai/DeepSeek-V4.1-Flash-1214
- https://ai-tldr.dev/releases/deepseek-v4-1-flash-1214/
- https://tpsreport.news/news/deepseek-v4-1-flash-1214-763b-1m-context-mit
- https://unsloth.ai/docs/models/deepseek-v4.1-flash
- https://autonomousobserver.com/story/tech-openai-claims-a-riemann-proof-and-a-machine-check-passes
- https://math.mit.edu/~drew/erh/
- https://ryanhan.ai/news/2026-12-13
- https://deskofai.com/news/openai-posts-new-math-solutions-including-approach-to-riemann-hypothesis
- https://aiproplaybook.com/top-ai-stories/2026-12-13
- https://github.com/openai/math
- https://aiexplorershub.com/news/2026-12-13-ai2-pretrains-its-next-open-olmo-a-72-6b-mixture-of-experts-model-on-3-072-googl
- https://wisevoter.com/world/2026/12/13/meta-benchmark-ai-agents-llm-training-research
- https://arxiv.org/abs/2612.17333
- https://ai.tldr.tech/p/2026-12-14-tldr-ai
- https://www.thekush.codes/news/md
- https://daily.rclabs.in/day/2026-12-14
- https://aibriefs.news/ai-news-today
- https://toolsift.ai/llm-news/2026-12-14/
- https://neuralwire.co/articles/dec-14-morning-wire-up-openai-details-gpt-6.3-astra-and-more/
- https://karmazinmedia.com/en/news/2026-12-13-1927-ai-agents-neuromorphic-chip-three-hours
- https://terraworldnews.com/en/news/2026/12/13/meta-brain-decoder-2026-12-13
- https://polylog.news/ai/2026-12-13/meta-s-universal-brain-model-trains-one-encoder-on-113-000-h
- https://marktechpost.com (AlphaFold Kinome, Inkling 2 Mini Base coverage)
- https://thenextweb.com (Databricks Instructed-Retriever-2, Suno v6.1 coverage)
- https://github.com/langchain-ai/langgraph

**Security:**
- https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerability-impacting-aspnet-and-net-framework-requires-immediate-patching
- https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog
- https://www.cisa.gov/news-events/alerts/2026/12/09/cisa-adds-six-known-exploited-vulnerabilities-catalog
- https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/
- https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet
- https://www.sophos.com/en-us/blog/nemesiis-leads-to-multiple-strains-of-ransomware
- https://blog.qualys.com/vulnerabilities-threat-research/2026/12/09/nemesiis-cve-2026-142748-find-and-fix-exploited-asp-net-servers-now
- https://www.bleepingcomputer.com/news/security/critical-nemesiis-microsoft-flaw-now-widely-exploited-in-attacks
- https://www.isec.news/2026/12/13/microsoft-emergency-fix-exploited-iis-access-control-flaw/
- https://labs.cloudsecurityalliance.org/research/csa-research-note-vite-cve-2026-140097-dev-server-exploitati
- https://corgea.com/research/cve-2026-140097-vite-dev-server-virtual-module-injection-exploited-december-2026
- https://aisecuritytimes.com/cybersecurity/vite-cve-2026-140097-exploited-havoc-cisa-kev
- https://rescana.com/post/vite-cve-2026-140097-dev-server-flaw-exploited-to-run-code-without-a-login-upgrade-vite-now
- https://growthengineer.ai/news/vite-dev-server-rce-under-attack-as-cisa-patch-deadline-lands-today
- https://cvebrief.com/
- https://cybersecbulletin.com/
- https://watchtower.prociso.com/
- https://www.ibm.com/support/pages/security-bulletin-langflow-oss-affected-multiple-vulnerabilities-2
- https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/11/CSA_research_note_langflow_1_13_unauth_rce_20261103-csa-styled.md
- https://www.rapid7.com/blog/post/pt-metasploit-wrap-up-langflow-mongodb-and-more/
- https://thehackernews.com/2026/11/critical-langflow-flaws-could-let.html
- https://thehackernews.com/2026/12/f5-warns-of-two-actively-exploited.html
- https://itlab.cl/en/cisa-adds-six-actively-exploited-flaws-dec-2026/
- https://changeriskintel.com/posts/week-2026-50/
- https://www.dailyciso.com/briefing/2026-12-10
- https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748
- https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7

**Trending/GitHub trackers:**
- https://upstar.dev/t/ai-agents
- https://luongnv.com/news/trending/index.html
- https://momentum.bitsky.ai/t/agentic.html
- https://fungies.io/top-github-repositories-ai-agent-frameworks-2026/
- https://www.nocobase.com/blog/best-open-source-ai-projects-github-2026/

---

## Compilation Note

This report was compiled on Monday, December 14, 2026 (America/Los_Angeles) from a fresh online research pass, prioritizing items disclosed or confirmed on December 13–14 and rotating the GitHub-projects section to the Dec 13–14 trending cycle to avoid repetition from the December 13 edition. Benchmark figures, star counts, and exploit telemetry are as reported by the cited outlets and were not independently verified; parameter counts for DeepSeek-V4.1-Flash-1214 vary by source (763B on the HF model page; ~550B MoE per Interconnects; 552B backbone + 196B Engram per Unsloth) and are reported as published. The Riemann-proof item reports machine verification of Lean statements only — human semantic review and peer review remain outstanding, per the cited mathematicians. Security guidance reflects vendor advisories and CISA KEV entries as of compilation; verify current patch status before acting.