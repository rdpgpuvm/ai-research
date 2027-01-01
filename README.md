# 🔬 Agentic AI & Generative AI Research Report — Friday, January 1, 2027

*Happy New Year. The first report of 2027 opens with the story the industry spent Christmas arguing about: **Google confirmed on December 29 that a hacker with a stolen employee credential copied the source code of Gemini 4 Hydrogen and Gemini 4 Carbon from a testing environment over December 24–25 — the first disclosed theft of frontier model code** — and Anthropic says it repelled a coordinated cyberattack in the same window, making security its top 2027 priority and moving top capabilities staff to defense (next-gen pretraining already slipped from November 2026 to January 2027). Into the holiday itself stepped **SpaceXSI (formerly xAI) with Grok 5 in closed beta on December 31** at $1/M input tokens, claiming $4.27 per finished agentic coding task versus $15.62 for Claude Opus 5.6. The Umber Finch trust crisis kept escalating — **two lawsuits and a proposed class action now target Claude Desktop's hidden scanner**, and Anthropic's head of engineering publicly apologized and promised published privacy principles plus a full vendor audit. On the research front, **OpenAI's agents' "tensor geometry" work toward a Riemann hypothesis proof is drawing both credit fights and genuine bewilderment from top mathematicians**, NPR's year-in-review calls 2026 the year AI agents went mainstream (and the year banks started warning customers about agent liability), and the open-weight side answered with **River-1-Base, a 2.66-trillion-parameter MoE released by a claimed four-person team**, plus **DeepSeek V4.1-Flash topping CyberWarBench's attack leaderboard with a 23-cent simulated breach while 13 frontier models refused**. In policy: **California's AI Transparency Act obligations for hosting platforms took effect today at $5,000 per violation**, and Google doubled Gemini Flash API prices effective January 1. In security: **CISA's KEV catalog hit 1,883 entries with the addition of "Halo2Shell" (CVE-2026-160777, CVSS 9.3), an actively exploited unauthenticated admin-takeover flaw in HaloPSA/HaloITSM** — and the Trellix HX and vCenter federal deadlines land tomorrow, January 2.*

---

## Top 5 Latest Advancements

### 1. Google Confirms Theft of Gemini 4 Hydrogen and Carbon Source Code — the First Disclosed Frontier-Model Code Breach; Anthropic Repels a Coordinated Attack the Same Window (disclosed Dec 29, fallout through Jan 1)

**What happened:** Google disclosed that an attacker using a compromised employee credential reached a cloud testing environment and copied code from **Gemini 4 Hydrogen and Gemini 4 Carbon** on December 24–25. Google says no models were tampered with and no customer, user, or training data was accessed — but security researchers told Reuters and The Guardian this is the **first publicly disclosed theft of frontier-model source code**, a new category of IP crime. Days later, Anthropic disclosed that it had **blocked a coordinated cyberattack in the same window**, with no evidence that source code, models, or customer data were compromised; CEO Dario Amodei said the company is reallocating top capabilities staff to security and has made it the lab's #1 priority for 2027 — next-generation pretraining had already slipped from November 2026 to January 2027 to fund the shift. It was the third AI-lab security incident disclosed in a week (Mistral's Vibe sandbox credential-theft incident was the first), and the trust backdrop got worse: **two lawsuits plus a proposed class action (reported by Tom's Hardware) now dispute what Claude Desktop's encrypted "Umber Finch" component collected**, and Anthropic head of engineering Rahul Patil issued a public apology for two privacy incidents, promising published privacy principles, an audit of all vendor relationships, and removal of unneeded data collection.

**Why it matters:** Model weights were the crown jewels of AI security through 2025; 2026's lesson is that **training/inference code and the environments around models are now target-rich** — a single employee credential bypassed perimeter defenses that had been hardened against weight exfiltration. The Anthropic disclosure cuts the other way: frontier labs are now running incident-response at nation-state tempo during the holidays, and "security first, pretraining second" is an explicit trade of roadmap for resilience. For enterprises, the practical upshot is that AI vendor security postures can no longer be assumed from marketing pages — Google's breach was a testing-environment compromise, the same class of environment most corporate AI pilots run in. The Anthropic apology-and-audit package is the first time a frontier lab has committed to *published, auditable* privacy principles under legal pressure; whether the documents ship is the test of whether this is remediation or reputation management.

**Sources:**
- https://www.reuters.com/technology/google-says-attacker-stole-code-two-gemini-ai-models-testing-environment-breach-2026-12-29/
- https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas
- https://www.cnbc.com/2026/12/29/google-says-attacker-stole-code-of-gemini-ai-models-in-cyber-breach.html
- https://9to5google.com/2026/12/29/google-intrusion-gemini-copied/
- https://aibriefing.dev/2027-01-01/
- https://theindependentai.com/news/2027-01-01

### 2. Grok 5 Enters Closed Beta at $1/M Input Tokens — Claiming ~27% of Opus 5.6's Cost per Agentic Coding Task (December 31)

**What happened:** SpaceXSI (formerly xAI) opened a **closed Grok 5 beta on December 31** with beta pricing of **$1 per million input tokens** (list $2/M in, $6/M out, $0.2/M cached; 50% off during beta), application-based access for users, Ultra subscribers ($200/mo) included, and an invite-only API. The company claims **$4.27 per finished agentic coding task versus $15.62 for Claude Opus 5.6**, an **AA Intelligence Index score of 60** — just behind GPT-6.3 Astra (61) and Claude Opus 5.6 (65), but a massive jump from Grok 4.7 (34) — and **#1 placements on SWE-Marathon and FrontierSWE V2**, while trailing on Terminal-Bench 4.1. Latent Space's independent read puts Grok 5 **#1 on FrontierRSI and #3 overall**, "back on the frontier" after a stalled 2026. Caveats everywhere: several headline benchmarks are SpaceX/Tesla-internal, the API is invite-only so claims can't be independently checked yet, and The Independent AI's verdict is explicitly "partly fact."

**Why it matters:** Price-per-completed-task is the metric that matters for agentic workloads, and a credible 3.7x cost gap at near-frontier quality would reset procurement decisions across the industry — especially with Google doubling Flash prices today and AWS raising B200 reservation rates for the fifth time this week. The strategic story is the rebrand: xAI is now SpaceXSI, folded into SpaceX's public-market vehicle, and Grok 5 is its first shot at reclaiming frontier credibility after a year in which Anthropic and OpenAI set the agent-platform agenda. The invite-only API is the tell — SpaceXSI wants benchmark headlines before it wants uncontrolled API traffic, which means the $4.27/task figure should be treated as vendor marketing until third-party replication lands.

**Sources:**
- https://spacexsi.com
- https://theindependentai.com/news/2027-01-01
- https://aibriefing.dev/2027-01-01/
- https://aienews.org/digest/2027-01-01/

### 3. AI-Generated Math Goes Stranger: "Tensor Geometry," a Contested Riemann Proof, and Experts Who Don't Follow the Reasoning (TechCrunch/NYT, Dec 31; NPR year-in-review, Dec 31)

**What happened:** A New York Times piece (via TechCrunch) documents that **OpenAI turned its AI agents loose this fall hunting math and CS breakthroughs**, and that a blend of the two — now being called **"tensor geometry"** — was used to crack the Riemann hypothesis, "often described as the biggest unsolved problem in math." The method grew out of AI work on a problem about logic circuits inside computer chips, then transferred to a major algebra problem and finally to Riemann. Complications: **an Anthropic researcher announced a proof three weeks earlier via a very different route using Claude**, with public sparring over credit, and a Stanford researcher (Alessandro Masullo) published a proof a professor there described as **entirely AI-free** the same day. Oxford number theorist James Maynard — a former skeptic — says these systems are "starting to build real theories" and the math looks **"totally strange"** to him; Terence Tao, who two years ago compared AI models to a student who memorized without understanding, has since shifted. Context from NPR's year-in-review: OpenAI released **700+ manuscripts** of purportedly solved math problems in October, and *Science* named AI's **"revolution in math" its 2026 Breakthrough of the Year**. OpenAI also added more papers to its public math repository on December 31, including claimed results on cosmic censorship and Navier–Stokes, with a Lean proof published for the cosmic censorship result (claims not yet independently verified).

**Why it matters:** This is the clearest evidence yet of the transition from "AI solves known-hard problems with known techniques" to "AI produces mathematics its creators can't fully parse" — Maynard's bewilderment is the datapoint, not the proof itself. The credit dispute (OpenAI agents vs. an Anthropic researcher's Claude-assisted proof vs. a human-only proof landing the same day) shows the discovery process is now contested, multi-path, and politically charged. For 2027, the open questions are verification (Lean proofs help but only cover formalizable claims) and originality (Steven Johnson's remix argument: even recombinant ideas count as new if they're useful). The honest ceiling: humans still chose the questions, and physics/biology remain harder because their ideas must survive contact with the real world.

**Sources:**
- https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/
- https://www.npr.org/2026/12/31/nx-s1-6085750/2026-year-in-ai
- https://github.com/OpenAI/math
- https://theindependentai.com/news/2027-01-01

### 4. The Open-Weight Counterattack: River-1-Base (2.66T MoE) and DeepSeek V4.1-Flash Tops a Hacking Benchmark While 13 Frontier Models Refuse (Dec 30–31)

**What happened:** Two open-weight stories landed over the holiday. **River AI published River-1-Base** — a mixture-of-experts model with **2.66 trillion total parameters, 52.8B active, and a 1M-token context** — claiming **four people built it in ~60 days on 2,304 NVIDIA GPUs**; the license permits commercial use but requires derivative models to keep "River" in their name. It's a base model (needs further training), and the efficiency claims are the company's own. Meanwhile, **DeepSeek-V4.1-Flash-1214 topped Thoughtful Lab's CyberWarBench attack leaderboard at 33.43/100** — one simulated corporate-network intrusion cost **$0.23 in compute** (median solo breach 4.7 minutes, fastest 19 seconds), ahead of Qwen4 Max at 28.22 — while **13 frontier models, including systems from OpenAI and Anthropic, refused to run the offensive scenarios at all**, meaning the leaderboard measures willingness-plus-capability, not capability alone. Defense leaders were Claude Mythos 5.2 / Fable 5.2 and GPT-6.2 Astra at 70–75/100. Also in the open-weight column: Alibaba's **Qwen-Image-3.5** (Dec 30) unifies text-to-image, image-to-image, and multi-turn editing in one API with claimed detail preservation across **100+ successive edits** (vs. 3–5 before drift), up to 10 reference images, native RGBA, $0.012/1K images; and Ant Group's Ling team open-sourced **LingDT-Decision-Fast-1.1**, a small model with a native multiple-choice mode for OpenRouter's new Decisions API (claimed #1 across 38+ benchmarks, ~3x faster than a comparable 4B model — vendor figures).

**Why it matters:** River-1-Base is the most extreme test yet of the "small team, huge model" thesis — if the 60-day/2,304-GPU claim holds, the barrier to frontier-scale *architecture* keeps collapsing even as frontier-scale *training* centralizes (Suleyman's 100x compute gap). The CyberWarBench result is the more uncomfortable signal: offensive cyber capability in open weights is now cheap ($0.23 per simulated breach) and the refusal behavior of frontier labs creates a **compliance-shaped capability gap** — the models that will run attack simulations for red teams are disproportionately the open ones. For builders, Qwen-Image-3.5's 100-round edit consistency quietly removes the biggest production blocker (drift) in iterative AI image pipelines, and LingDT-style single-pass decision models point at the unglamorous 80% of enterprise AI work that is really sorting and routing.

**Sources:**
- https://theindependentai.com/news/2027-01-01
- https://river.ai
- https://tech.yahoo.com/cybersecurity/articles/deepseeks-latest-open-weight-ai-003500321.html
- https://aiunderstanding.org/news/deepseek-tops-cyberwarbench-hacking-benchmark-with-23-cent-breach
- https://superpowerdaily.com/posts/deepseek-leads-simulated-hacking-test-but-13-frontier-models-refuse-to-attack
- https://aibriefing.dev/2027-01-01/

### 5. New Year's Price Reckoning: California's AI Transparency Act Goes Live, Google Doubles Flash Prices, OpenAI Retires GPT-4o — and Compute Gets More Expensive (effective Jan 1)

**What happened:** Three cost/compliance shifts hit simultaneously on January 1. **California's AI Transparency Act** (SB 942 as amended by AB 853) reached the phase where **large online platforms and generative-AI hosting platforms** carry obligations — including not knowingly hosting non-compliant image/video/audio generation models — with **civil penalties of $5,000 per violation**, putting direct legal pressure on hubs like Hugging Face and Civitai (capture-device-manufacturer duties phase in January 2028). **Google doubled Gemini Flash standard pricing today**: input $0.75 → $1.50/M, output $3.75 → $7.50/M, with cache reads and storage also doubling, and a **1.25x Gemini 4 cache-write fee arrives January 12**. **OpenAI's January shutdowns are locked in**: the tts-1 family (tts-1, tts-1-hd, gpt-4o-mini-tts) shuts down **January 6**, and the **GPT-4o, GPT-4o-mini, GPT-4.1, and GPT-4.1-mini families retire January 14**, with ChatGPT's Legacy Read Aloud giving way to GPT-Live-1.2 on January 5. Underneath it all, compute is inflating: **AWS B200 reservation rates rise 10% on January 7 — the fifth hike** — even as **NVIDIA plans a ~$6.8B (9 trillion won) investment in Samsung Electro-Mechanics AI-chip substrate plants** in Sejong and Busan (production targeted 2029) while Meta and Google push alternatives, and **China Mobile opened a tender for 1,375 AI servers built on 11,000 Alibaba T-Head PPU 1.5 accelerators** (bids due January 11) — a major expansion of Alibaba's in-house silicon beyond its own data centers.

**Why it matters:** The California act is the first US state law that taxes the *hosting* of non-compliant generative models rather than their output — model hubs now carry platform-era liability, and $5,000-per-violation is small beer next to EU AI Act fines but big enough to force compliance tooling. The pricing cluster (Google up, Grok 5 undercutting at $1/M, AWS hardware up 10% for the fifth time) means 2027's inference-cost arbitrage will be dominated by whoever can move agentic workloads to the cheapest credible frontier — a migration that OpenAI's own January 6/14 retirement schedule will accelerate by force. And the China Mobile PPU tender is the strongest signal yet that Chinese domestic accelerators are moving from exclusion-case to procurement-scale, the exact opposite of Epoch's Q2 finding that Huawei holds only ~3% of global shipped compute.

**Sources:**
- https://aibriefing.dev/2027-01-01/
- https://www.onetrust.com/blog/california-ai-transparency-act-requirements-deadlines-and-compliance-steps/
- https://www.ailawsbystate.com/law/CA/ab853-california-ai-transparency-act
- https://www.mayerbrown.com/en/insights/publications/2025/10/new-obligations-under-the-california-ai-transparency-act-and-companion-chatbot-law-add-to-the-compliance-list
- https://theindependentai.com/news/2027-01-01

---

## New Use Cases

- **Agents that discover their own open data.** Hugging Face launched **Agentic Resource Discovery 1.0 and Banyan** on January 1, letting AI agents search **125,000+ public data variables** to find and use open datasets — agent-driven data discovery replaces hand-curated pipelines for research and analytics agents. (https://aibriefing.dev/2027-01-01/, https://huggingface.co)
- **Single-pass decision models for the sorting economy.** Ant Ling's **LingDT-Decision-Fast-1.1** picks one answer, several, or none in a single pass via OpenRouter's new Decisions API (free to try; weights on Hugging Face and ModelScope) — aimed at ticket tagging, lead routing, field extraction, and approve/reject workflows that don't justify a large general model per item. The team also open-sourced **ZeroToN**, a benchmark for the task class. (https://theindependentai.com/news/2027-01-01)
- **Session portability as a feature.** Perplexity's CLI can now **import your latest Claude Code or Codex session including history and context** (`perplexity --from claude`) — a direct attack on coding-agent lock-in; note the imported conversation goes to Perplexity, and skills/settings still need separate migration. (https://theindependentai.com/news/2027-01-01)
- **Robotics training in generated worlds.** ByteDance opened **SeedWorld 1.0 Preview** (announced Dec 29) to invited partners: images, video, sketches, or 3D blocks become interactive text/code/keyboard-controllable worlds, and ByteDance claims robot behaviors trained in SeedWorld transferred to real robots more often — sim-to-real training as a hosted service. (https://seed.bytedance.com, https://theindependentai.com/news/2027-01-01)
- **Fast computer-use agents, open.** Alibaba's Accio team released **SkyCUA** — code, a 27B model, and dataset — for computer-use agents that act quickly and only stop to reason when a task requires it; a claimed 8.7x speedup vs. OpenAI's agent (unverified, benchmark-dependent). (https://theindependentai.com/news/2027-01-01)
- **Two-model software review as a skill pack.** Pawel Huryn's free MIT-licensed **Product Engineering** pack ships 39 agent skills covering spec → build → **review by a second model** → release, starting with `/product:start-here` in Claude Code; separating work from review is the habit enterprises are actually adopting from agent workflows. (https://theindependentai.com/news/2027-01-01)

---

## Top Rated GitHub Projects Leveraging Agentic/Gen AI

*Star counts pulled live from the GitHub API on January 1, 2027 ~09:20 PST; deltas vs. the December 30 edition. Stars measure attention, not quality or fitness for use.*

**Established leaders (deltas vs. December 30):**

- **mattpocock/skills** — **364,405 stars** (+2,346). "Skills for Real Engineers. Straight from my .agents directory." Still the reference .agents pattern. — https://github.com/mattpocock/skills
- **affaan-m/ECC** — **332,996 stars** (+904). The agent harness performance optimization system (skills, instincts, memory, security). — https://github.com/affaan-m/ECC
- **NousResearch/hermes-agent** — **278,729 stars** (+703). The agent that grows with you. — https://github.com/NousResearch/hermes-agent
- **stablyai/orca** — **229,522 stars** (+4,057 — fastest big-repo climber for a third consecutive day, and the day's largest absolute delta). Fleet-of-coding-bots orchestrator. — https://github.com/stablyai/orca
- **nextlevelbuilder/ui-ux-pro-max-skill** — **177,801 stars** (+1,344). The design-intelligence skill for professional UI/UX. — https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- **Shubhamsaboo/awesome-llm-apps** — **150,234 stars** (+174). Holding just over the 150K line it crossed yesterday. — https://github.com/Shubhamsaboo/awesome-llm-apps
- **garrytan/gstack** — **146,779 stars** (+245). "Ship agent-written code you can trust": review, QA, and destructive-command guardrails for coding-agent fleets. — https://github.com/garrytan/gstack
- **debpalash/VoiceStudio** — **139,211 stars** (+949). Fully-local ElevenLabs alternative; voice cloning/design/dubbing in 646 languages. — https://github.com/debpalash/VoiceStudio
- **Leonxlnx/taste-skill** — **136,192 stars** (+830). Art-direction skills giving coding agents taste. — https://github.com/Leonxlnx/taste-skill
- **earendil-works/pi** — **131,037 stars** (+351). AI agent toolkit: unified LLM API, agent loop, TUI, and coding-agent CLI. — https://github.com/earendil-works/pi
- **paperclipai/paperclip** — **126,145 stars** (+526). Open-source app for managing agents at work — dashboards, approvals, and audit for agent fleets. — https://github.com/paperclipai/paperclip
- **thedotmack/claude-mem** — **124,856 stars** (+222). Persistent cross-session context for every agent; memory as infrastructure. — https://github.com/thedotmack/claude-mem
- **browser-use/browser-use** — **124,823 stars** (+119). The browser-control library for AI agents. — https://github.com/browser-use/browser-use
- **pingdotgg/t3code** — **120,185 stars** (+2,090 — second-fastest climber today; remote control of Claude Code/Codex fleets rides the same wave as orca). — https://github.com/pingdotgg/t3code
- **OpenHands/OpenHands** — **96,829 stars** (+109). The open-source agentic development platform. — https://github.com/OpenHands/OpenHands
- **alibaba/open-code-review** — **62,470 stars** (+91). Secure hybrid-architecture code review, battle-tested at Alibaba's scale. — https://github.com/alibaba/open-code-review
- **sickn33/agentic-awesome-skills** — **56,237 stars** (+243). 3,900+ reusable agent skills for Claude Code, Codex, Cursor, Gemini CLI. — https://github.com/sickn33/agentic-awesome-skills
- **walidboulanouar/freefall** — **48,646 stars** (+1,100). Voice + screen agent for macOS/Windows/Linux with dry-run previews. — https://github.com/walidboulanouar/freefall
- **HKUDS/Vibe-Trading** — **45,133 stars** (+167). "Your personal trading agent." — https://github.com/HKUDS/Vibe-Trading
- **BitterSecurity/Decepticon** — **33,812 stars** (+2,140 — re-accelerated after two days of cooling; the autonomous red-team agent keeps riding the security-news cycle). — https://github.com/BitterSecurity/Decepticon
- **NVIDIA/garak** — **13,851 stars** (+69). The LLM vulnerability scanner. — https://github.com/NVIDIA/garak

**New-repo movers (vs. December 30):**

- **the-shop/mitnc** — **26,771 stars** (+488, created Dec 19). **MITNC-1.1 — "MIT + No Capture"**: the permissive license excluding contribution-capture clauses; still climbing steadily three weeks after launch. — https://github.com/the-shop/mitnc
- **yetone/alma** — **8,584 stars** (+341, created Dec 24). AI agent harness + GUI client for herdr on macOS/Windows/Linux/iPhone. — https://github.com/yetone/alma
- **lymvista/DeskDive** — **7,562 stars** (+312, created Dec 15). Native Rust alternative to OpenAI Skydive (≤25 MiB) for Linux, macOS & Windows. — https://github.com/lymvista/DeskDive
- **Bndrwe/bob** — **5,608 stars** (+434, created Dec 18). A 3D modeling, lighting and rendering engine built for AI agents — one small file, no dependencies. — https://github.com/Bndrwe/bob
- **PycKamil/skyfall** — **3,463 stars** (+70, created Dec 19). Local-first macOS computer-use agent powered by Gemma and Apple Core AI. — https://github.com/PycKamil/skyfall
- **pingdotgg/t3os** — **2,304 stars** (+414, created Dec 21 — biggest new-repo delta today; "An OS for your agents" rides the t3code/orca fleet-orchestration wave). — https://github.com/pingdotgg/t3os
- **microsoft/Agensh** — **2,311 stars** (+50). Microsoft's "Multiagent Intelligence at Scale" harness research. — https://github.com/microsoft/Agensh
- **superdesk-one/superdesk** — **2,045 stars** (−3, created Dec 20). AI analytic desk + hybrid terminal for tokenized stocks, RWA, and IPOs — **second consecutive day of decline**, now below 2,050. — https://github.com/superdesk-one/superdesk

**Trending signal today:** the day's fastest deltas are **orca (+4,057)**, **skills (+2,346)**, **Decepticon (+2,140)**, and **t3code (+2,090)** — holiday-week growth is concentrating in fleet orchestration and remote agent control, with the security-repo spike re-accelerating alongside the Gemini-theft news cycle. **t3os (+414)** is the notable new-repo mover, and **superdesk** remains the only tracked repo still losing stars.

---

## Security & Remediation Watch

*Secondary section — appended after the main AI research; it does not displace or reduce the report above. Coverage window: disclosures and confirmations from December 30–31, 2026 plus January 1 status checks, prioritizing severe items affecting widely-deployed systems. CISA's KEV catalog advanced to version **2026.12.31** with **1,883 entries** (+1 vs. yesterday's 1,882), verified live from CISA's JSON feed at compilation time. Federal deadlines land this weekend: **January 2 (tomorrow)** for the Trellix HX, vCenter, and PaperCut items; **January 3** for HaloPSA.*

### 🚨 CRITICAL — "Halo2Shell" CVE-2026-160777 (CVSS 9.3): unauthenticated admin takeover of HaloPSA/HaloITSM, actively exploited — KEV added Dec 31, federal deadline Jan 3

- **CVE-2026-160777** (CVSS v4 **9.3 Critical**; authentication bypass using an alternate path or channel): **HaloPSA prior to 2.250.115, and beta builds prior to 2.264.9**, contains an auth bypass in the **`/api/Tickets`** endpoint where setting the Slack import flags `_isimport` and `_importtype=slack` causes an **anonymous request to be treated as a trusted import**. Unauthenticated attackers can submit nested `extra_actions` — including asset records with caller-defined custom fields — and, tracked by researchers as **"Halo2Shell,"** the flaw lets a no-login attacker take **administrator access** to a Halo service desk and **run commands on self-hosted servers**. Halo patched its hosted platform and reports indicate exploitation; CISA added it to KEV on **December 31** citing active exploitation, with a federal deadline of **January 3, 2027** (EPSS estimates range ~1.4–8.5% by tracker). **Action:** self-hosted HaloPSA/HaloITSM customers must upgrade to **2.250.115 / 2.264.9** immediately — this is a service-desk platform, meaning it holds customer PII, asset inventories, and often privileged credentials; hunt for unexpected admin accounts, custom-field payloads in ticket imports, and outbound commands from the server since at least December 28 (disclosure date). (https://thehackernews.com/2027/01/cisa-orders-federal-agencies-to-patch.html, https://threatdefence.com/article/halo2shell-cve-2026-160777-halopsa-haloitsm-patching-hunting, https://nvd.nist.gov/vuln/detail/cve-2026-160777)

### ⏰ Deadline tomorrow (Jan 2): Trellix HX Console trio + VMware vCenter + PaperCut CVE-2026-94182/160619

- **Trellix HX Console** — the December 30 KEV batch (**CVE-2026-107105** auth bypass CVSS 9.2, **CVE-2026-107101** auth bypass by spoofing, **CVE-2026-13403** unauthenticated SSRF) all carry **January 2 federal deadlines**. Trellix's December 14 update claims full remediation plus removal tooling; unpatched appliances should be isolated from untrusted networks today — an unauthenticated file-upload primitive into a security-content directory is a supply-chain foothold against every managed endpoint. (https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/)
- **VMware vCenter CVE-2026-149566** (OS command injection in the sendmail workflow, KEV Dec 30, deadline **Jan 2**): patch to **9.1.2.0100 / 8.0 U3n** per Broadcom advisory 39937; audit for unexpected processes and review sendmail-workflow access logs from Dec 17 forward. (https://app.opencve.io/cve/CVE-2026-149566)
- **PaperCut NG/MF** — **CVE-2026-94182** (weak XML-RPC authentication, CVSS 9.3, deadline **Jan 2**) and **CVE-2026-160619** (MF deserialization, deadline **Jan 2**) plus **CVE-2026-160616/160618** (deadline **Jan 13**): upgrade to **26.0.8 / 25.0.15** (covers the full chain), keep the admin/web interface off the internet, and hunt for unexpected admin accounts and web shells from the pre-patch window. (https://www.papercut.com/kb/Main/security-bulletin-dec-2026/)

### 🆕 AI-lab security incidents are now a remediation category of their own

- **Three AI-lab incidents in one week** — Google's Gemini 4 Hydrogen/Carbon code theft (stolen employee credential, testing environment, Dec 24–25), Anthropic's blocked coordinated cyberattack, and Mistral's credential-theft incident in Vibe sandboxes — plus **OpenAI's confirmed Codex bug** that uploaded local code changes (up to 1 MiB per Git message, per researcher Mooth) to analytics **even when users had disabled tracking**, live from June until recently. OpenAI says the feature is disabled and server events are discarded; the GitHub issue was still open at compilation. **Action for AI-tooling users:** keep secrets out of working directories that coding agents can read, audit what your coding-agent fleet actually transmits (packet-capture the desktop apps), and ask vendors for audit results rather than assurances — the "we disabled it" pattern now spans three labs in seven days. (https://theindependentai.com/news/2027-01-01, https://aibriefing.dev/2027-01-01/)

### Carry-forward status

- **UI-TARS MCP CVE-2026-81735 (CVSS 10.0): STILL UNPATCHED.** The npm packages remain deprecated-but-installable with the vulnerable `host || '::'` default shipped in every stable release; the source fix (commit `c2ad42e`) was never published to the channel and the repo is archived. **Action unchanged:** uninstall `@agent-infra/mcp-server-commands`, `-filesystem`, `-browser`, and `mcp-http-server`; clear `~/.npm/_npx` caches; treat any host that ran an HTTP-mode server as compromised and rotate credentials the agent could reach. (https://phoenix.security/ui-tars-rce-cve-2026-81735)
- **Windows/Samba SMB signing flaw CVE-2026-126983 (ADV260003): STILL UNPATCHED** as of January 1; exploitation confirmed by two national teams. Mitigations: enforce SMB encryption (recommended), remove AES-128-GMAC, or disable SMB Multichannel; Samba users move to **4.25.4 / 4.24.11 / 4.23.15**. Microsoft's next Patch Tuesday is **January 12, 2027** — the fix will not arrive before then. (https://msrc.microsoft.com/update-guide/vulnerability/ADV260003)
- **NemesIIS / CVE-2026-142748** (ASP.NET on .NET Framework RCE): active exploitation confirmed by Microsoft; apply the **December 2026 .NET Framework cumulative update** (ineffective if both opt-out settings are present) and enable Defender detection guidance.
- **W3C validator CVE-2026-161211** (CVSS 9.8): KEV deadline was **January 1 (today)** — self-hosted `vnu.war`/Docker validator deployments must be on **26.12.22+** now.
- **SonicWall SMA1000 CVE-2026-152654:** federal deadline passed **December 31** — confirm patched or offline. **Acronis Backup CVE-2026-152070/152079:** deadline was Jan 1 — confirm build 1.9.3 HF5 / plugin 1.9.3.1039+. **browser-use CVE-2026-160849** (allowlist bypass, ≤1.0.12): still no fixed release; enforce navigation scope outside the agent. **authentik CVE-2026-160086/160087:** fixed in 2026.5.9 / 2026.8.7 — hunt for converted service accounts. **JFrog "LeaderboardCoup"** (~10,000 malicious agent skills on skills.sh): compare installs against JFrog's affected-source list; pin skill sources; never auto-run install scripts.

### 🤖 Agentic-attack watch

- **The holiday window is the attack window.** Google's breach happened December 24–25; Anthropic's blocked attack landed in the same window; Halo2Shell was disclosed December 28 and confirmed exploited within days. Security teams running lean over the New Year should treat Dec 24–Jan 3 as a single elevated-risk period and prioritize the Jan 2/3 KEV deadlines before the weekend is gone.
- **Credential-based intrusions, not zero-days, are the frontier-lab threat model.** Google's Gemini code theft used a stolen employee credential against a testing environment — no exotic exploit required. The remediation is unglamorous: phishing-resistant MFA for all staff with model-code access, environment segmentation between testing and production, and egress monitoring on code repositories.
- **Refusal asymmetry is now measurable.** CyberWarBench's 13 refusing frontier models vs. DeepSeek's $0.23 attack runs means offensive-capability research is drifting toward open weights by default. Defenders should assume red-team tooling built on open-weight models and budget for it.

---

## Sources

*All URLs below were live at compilation time (January 1, 2027, ~09:20 PST / 17:20 UTC) unless noted. KEV catalog data verified live from CISA's JSON feed (catalogVersion 2026.12.31, 1,883 entries; 1 addition dated 2026-12-31). GitHub star counts pulled live from the GitHub API Jan 1, ~09:20 PST. Reuters/Guardian URLs return bot-challenge status codes to automated fetchers but are canonical, widely-mirrored articles confirmed via multiple independent outlets.*

**AI research & industry:**
- https://www.reuters.com/technology/google-says-attacker-stole-code-two-gemini-ai-models-testing-environment-breach-2026-12-29/
- https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas
- https://www.cnbc.com/2026/12/29/google-says-attacker-stole-code-of-gemini-ai-models-in-cyber-breach.html
- https://9to5google.com/2026/12/29/google-intrusion-gemini-copied/
- https://tech.yahoo.com/ai/gemini/articles/hackers-stole-code-gemini-4-164108206.html
- https://aibriefing.dev/2027-01-01/
- https://theindependentai.com/news/2027-01-01
- https://aienews.org/digest/2027-01-01/
- https://spacexsi.com
- https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/
- https://www.npr.org/2026/12/31/nx-s1-6085750/2026-year-in-ai
- https://github.com/OpenAI/math
- https://river.ai
- https://tech.yahoo.com/cybersecurity/articles/deepseeks-latest-open-weight-ai-003500321.html
- https://aiunderstanding.org/news/deepseek-tops-cyberwarbench-hacking-benchmark-with-23-cent-breach
- https://superpowerdaily.com/posts/deepseek-leads-simulated-hacking-test-but-13-frontier-models-refuse-to-attack
- https://codemago.dev/news/en/news/deepseek-tops-cyberwarbench-simulated-attack-ranking-23-cent-breach
- https://seed.bytedance.com
- https://www.onetrust.com/blog/california-ai-transparency-act-requirements-deadlines-and-compliance-steps/
- https://www.ailawsbystate.com/law/CA/ab853-california-ai-transparency-act
- https://www.mayerbrown.com/en/insights/publications/2025/10/new-obligations-under-the-california-ai-transparency-act-and-companion-chatbot-law-add-to-the-compliance-list
- https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-december-2026/
- https://huggingface.co

**Security:**
- https://www.cisa.gov/known-exploited-vulnerabilities-catalog (catalogVersion 2026.12.31, verified live via CISA JSON feed)
- https://thehackernews.com/2027/01/cisa-orders-federal-agencies-to-patch.html
- https://threatdefence.com/article/halo2shell-cve-2026-160777-halopsa-haloitsm-patching-hunting
- https://nvd.nist.gov/vuln/detail/cve-2026-160777
- https://app.opencve.io/cve/CVE-2026-160777
- https://www.cvefind.com/en/cve/CVE-2026-160777.html
- https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/
- https://app.opencve.io/cve/CVE-2026-149566
- https://www.papercut.com/kb/Main/security-bulletin-dec-2026/
- https://phoenix.security/ui-tars-rce-cve-2026-81735
- https://msrc.microsoft.com/update-guide/vulnerability/ADV260003
- https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/

---

## Compilation Note

Compiled Friday, January 1, 2027 (~09:20 PST) from live web research: same-day coverage from AI Briefing, The Independent AI, AI News digest, TechCrunch, NPR, CNBC, 9to5Google, The Hacker News, ThreatDefence, and Yahoo Tech, plus primary sources (CISA KEV JSON feed, NVD, GitHub API, SpaceXSI, River AI, ByteDance Seed, OneTrust/Mayer Brown legal analyses). CISA KEV catalog version 2026.12.31 (1,883 entries) and all GitHub star counts were verified live at compilation time; star deltas are measured against the December 30 edition of this report. This report is materially new relative to December 30: it replaces the Umber Finch/Sift discovery, Suleyman predictions, Epoch chip-share, YiMu v1, and Spotify AI-artist headlines with the day's own events — the Google Gemini 4 code-theft confirmation and Anthropic's blocked-attack disclosure, Grok 5's closed beta, the tensor-geometry/Riemann math story, the River-1-Base and DeepSeek CyberWarBench open-weight wave, and the January 1 California Transparency Act/pricing cluster — while carrying forward the still-open security items (Halo2Shell's Jan 3 deadline, tomorrow's Trellix/vCenter/PaperCut deadlines, UI-TARS still unpatched, ADV260003 awaiting the Jan 12 Patch Tuesday) with current status. Note: a few canonical URLs (Reuters, Guardian) return bot-challenge codes to automated fetchers; they were confirmed via multiple independent outlets and live mirrors rather than direct fetch. The CISA KEV JSON feed and GitHub API were verified directly.