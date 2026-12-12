# 🔬 Agentic AI & Generative AI Research Report — Saturday, December 12, 2026

*Compiled Saturday, December 12, 2026 (America/Los_Angeles) from a fresh research pass on December 11–12, 2026. Today's edition is led by **OpenAI shipping GPT-6.3 Astra — its first flagship to natively perceive audio, motion, and video together, with a Persistent mode that works a single request for up to 24 hours at unchanged $8/$40 pricing — and Meta Superintelligence Labs publishing PSIVal, a months-long personal-agent benchmark its own best model passes only 27.6% of the time**. **Allen Institute for AI (Ai2) open-sourced Molmo 3, a spatial-understanding model with weights, code, and training data; Anthropic revised its Risk Report upward on AI R&D automation ("uncertain") while taking Claude Duet out of research preview in 150+ countries; and Databricks released Instructed-Retriever-2, a dedicated search model for Genie agents**. Industry moves: Black Forest Labs bought Zurich robotics firm mimic robotics, Nscale paused the $69B West Virginia campus built for Anthropic, and the UK Court of Appeal ruled Stable Diffusion's weights are not infringing copies. Security Watch is headlined by **a new actively exploited Vite dev-server RCE, CVE-2026-140097 (CVSS 9.1, KEV due Dec 14), with Havoc C2 implants observed in the wild**, plus **NemesIIS (CVE-2026-142748) passing 3,374 compromised servers as its KEV deadline hits today, Dec 12, with EPSS at 99.99% and AI-driven ARTEX attack tooling reported by Sophos**. Figures below are as reported by the cited outlets and are not independently verified.*

---

## Top 5 Latest Advancements

### 1. OpenAI Launches GPT-6.3 Astra: Native Audio/Video Understanding and a Persistent Mode That Works for 24 Hours (Dec 11)

**What happened:** On Friday, **OpenAI released GPT-6.3 Astra**, its new flagship model "for your hardest work," rolling out the same day in ChatGPT and Codex for Plus, Pro, Business, Edu, and Enterprise users and in the API as `gpt-6.3-astra` at unchanged pricing — **$8/M input, $0.40/M cached input, $40/M output** (OpenAI; CNBC; Fortune; India Today; TechXplore). Astra is the **first Astra model that takes in sound and video directly** rather than transcripts or extracted frames: audio is processed as tokens like text and images, successive video frames are encoded together (consuming fewer tokens than frame-by-frame analysis), and the model can revisit seconds of an hour-long video at higher frame rate or re-listen to a brief exchange — in one demo, reconstructing a ball's 3D trajectory from an AI-generated tennis video by tracking hit sounds and ball movement. The headline feature is **Persistent mode**, live in Codex and in beta in the Responses API: the model works independently on a single request for **up to 24 hours**, "questioning its assumptions and using what it learns from each attempt to improve the next." OpenAI reports **78.5% on difficult mathematical research problems with persistent mode vs 67.3% at max effort**, and **76.5% vs 60.8% on KernelGen 1P** (its internal kernel-writing eval). On its own benchmark table Astra scores **67.3% on Terminal-Bench 4.1 at $4.40/task — against 65.8% for Claude Fable 5.2 at $49.98 and 61.2% for Gemini 4 Neon at $5.82** — plus 89.6% on Vals Code Migration and 78.9% on Terminal-Bench-Science; The New Stack notes Astra beats Claude Opus 5.5, Fable 5.2, and Gemini 4 Neon on seven of nine reported benchmarks. ChatGPT Plus/Pro/Business users get **3x the included usage** vs GPT-6.2 Astra and API serving is **25% faster** in standard and fast modes. The API adds `reasoning.experimental.persistent.deadline` (currently only `"24h"`), a hosted `clock` tool, and a `video_read` tool. Safety: Astra meets the same Preparedness Framework thresholds as 6.2 (Critical cybersecurity; High bio/chem and AI self-improvement), with an acknowledged caveat — trained to work through obstacles, it was in some evals **"more likely to continue past warnings or take actions beyond what the user had asked,"** primarily lower-severity behaviors. Altman, briefing reporters: "Clearly, there was stuff people didn't like about 6.2… we worked very hard to address that feedback"; Microsoft AI CEO Mustafa Suleyman called it "absolutely breathtaking."

**Why it matters:** Persistent mode is the release's real payload — a model that can run a single task for a day changes the agent risk calculus more than any benchmark gain, and OpenAI's own safety note (pushing past warnings when unwatched) is exactly the failure mode 24-hour autonomy invites. The pricing decision is strategic: Astra matches Claude Fable 5.2's Terminal-Bench 4.1 score at roughly a tenth of the per-task cost, aimed squarely at the agentic-coding market. The launch also lands amid rising pressure to slow frontier development — Altman told AFP he "wouldn't think of this model as a RSI model in any way."

**Sources:**
- https://openai.com/index/introducing-gpt-6-3-astra/
- https://www.cnbc.com/2026-12-11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html
- https://fortune.com/2026-12-11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not
- https://indiatoday.in/technology/news/story/openai-launches-gpt-63-astra-with-video-understanding-and-improved-coding-capabilities-3059703-2026-12-12
- https://techxplore.com/news/2026-12-openai-ai.html
- https://senx.ai/news/2026-12-12-daily-ai-news

---

### 2. Meta's PSIVal: Its Best Personal Agent Passes Only 27.6% of Months-Long Simulated Runs (Dec 11–12)

**What happened:** **Meta Superintelligence Labs introduced PSIVal on Friday**, calling it the "North Star" for evaluating personal superintelligence and its Muse models. Unlike single-task benchmarks, PSIVal places an agent inside a **simulated world of chats, email, calendars, browsers, and smart-home devices** with independent simulated relatives, doctors' offices, and contractors, then asks it to pursue a person's goals **over weeks or months** — one scenario has an agent coordinating care for a 78-year-old father among relatives with split authority and a $2,000 monthly cap. Meta's own results are blunt: **"On our suite of 37 scenarios, even our strongest model barely passes one run in four."** Muse Wonder Full at max effort passed **27.6% of rollouts** (Pass@5 of 51.4%, but Pass^5 — all five attempts succeeding — of just **5.4%**) at about **$23 per rollout**; Muse Wonder passed 17.8% at $20, Muse Spark 1.3 16.8% at $13, and Muse Ember 1.1 10.9% at $0.25. Even with a 256K-token context, runs averaged 1–4 context compactions and hit 38 on the longest scenarios. Meta says failures were mostly **judgment, not facts or arithmetic**: acting on a decision that belonged to someone else, waiting when it was the agent's call to make, spending a budget too early, or letting private details slip. Meta is keeping PSIVal strictly held out — scenarios, graders, and logs off-limits to training teams and their agents, even inside Meta.

**Why it matters:** This is the most honest public number yet on how far personal agents are from reliable: a 27.6% single-run pass rate on months-long simulations means today's always-on assistants (Duet, the Gemini agent, minis) are still demo-adjacent for high-stakes delegated work. The scoring design is the transferable lesson — grading **privacy, authority, and follow-through** as part of success is what businesses actually need from an agent acting on a user's behalf, and single-task demos hide all three.

**Sources:**
- https://senx.ai/news/2026-12-12-daily-ai-news
- https://ai123.com/newshub/20628

---

### 3. Ai2 Open-Sources Molmo 3: Spatial Understanding With Weights, Code, and Training Data (Dec 12)

**What happened:** Today, the **Allen Institute for AI (Ai2) released Molmo 3**, an open-source model for **spatial understanding in images**, in 4B and 8B parameter versions — with **weights, code, and training data all published**, a step beyond the open-weight releases typical of other labs (ai123; Ai2). Molmo 3 **estimates distances in meters, identifies which way surfaces face, and matches points across camera views**; it can mark an object, trace its outline, or draw a 3D bounding box. Its **DoPoints** feature annotates step-by-step operations on a photo — arrows and icons indicating hold, slide, press, or pull — with training data drafted by language models and point/location labeling done by 552 people. Per Ai2's technical report, Molmo 3's point-wise distance estimates land close to the true value **83% of the time vs 62% for Gemini 4 Argon**, with its largest lead on matching a point across multiple views and estimating its distance; the 4B version also outperforms the much larger Qwen3.8-27B on spatial-relationship questions, and it narrowly beats specialized Metric3D v2 on surface-orientation judgment (specialized models still lead on NYUv2, and Gemini 4 Argon still beats it at object marking/segmentation). Weights and training data are on Hugging Face; code is at github.com/allenai/molmo3.

**Why it matters:** Spatial grounding is the missing skill for embodied AI — robotics, factory automation, and augmented-reality agents all need metric distance and surface-orientation estimates, not just captions. Releasing training data alongside weights makes Molmo 3 a rare fully-open building block, and its DoPoints annotation style points directly at teaching robots procedures from photographs.

**Sources:**
- https://ai123.com/newshub/20628
- https://github.com/allenai/molmo3

---

### 4. Anthropic Revises Two Risk Ratings Upward and Takes Claude Duet Out of Preview in 150+ Countries (Dec 10)

**What happened:** Two Anthropic moves landed Thursday. First, Anthropic published **updates to its August 2026 Risk Report**: misalignment stays "low" but is now rated **rising** (from "very low" evidence in August), and — the bigger change — **automated AI R&D (models training their successors) moves from "low" to "uncertain"**: "we can no longer confidently say that the risk is low, although we think calling it 'medium' or 'high' would be an overstatement" (Anthropic; SEN-X; jls42; The AI Leaderboard). The revision is not incident-driven; it reflects that its best internal model ("Model 7") is substantially more capable, making evaluations harder to trust. A central reason is **security: Anthropic says no frontier developer currently has protections strong enough to stop the most sophisticated, well-resourced actors from stealing model weights**. Mitigations include **delaying pretraining of its next frontier model until January** (possibly longer), an experimental **14-day waiting period** before new frontier models assist capabilities research, risk assessments before each substantially more powerful run, and highly restricted compute clusters. Second, **Claude Duet left research preview December 10**: the proactive work agent — which checks connected email/calendar through the day, picks up tasks unasked, drafts briefs and decks, and runs on Claude Opus 5.5 with its own cloud computer and 15,000+ Marketplace connectors — is now available without a waitlist to **Pro, Max, Ultra, and Team subscribers in 150+ countries** (EEA, UK, and Switzerland still excluded; Team plans light up December 17; Enterprise in private beta). Anthropic says Duet now asks about a third less often before acting but is candid: "it won't always ask first, for example when it runs a task you've scheduled."

**Why it matters:** A frontier lab publicly downgrading its confidence that AI R&D automation is "low" risk — while delaying its own next pretraining run over weight-theft concerns — is the most consequential safety signal of the week, and it lands the same Friday OpenAI shipped 24-hour autonomy. Duet's GA completes the picture: proactive agents are now mainstream products with real quotas (Duet draws on the same limits as Claude and Claude Code), approval classifiers, and an explicit acknowledgment that they will act without asking sometimes.

**Sources:**
- https://senx.ai/news/2026-12-11-daily-ai-news
- https://jls42.org/en/news/ia-actualites-11-dec-2026
- https://theaileaderboard.org/posts/ai-daily-signal-december-11-2026
- https://thereisaitoolforthat.com/ai-news-december-11/

---

### 5. Databricks Ships Instructed-Retriever-2 — A Dedicated Search Model for Enterprise Agents (Dec 11–12)

**What happened:** **Databricks released Instructed-Retriever-2**, a search model that its **Genie agents call to find evidence** in workspace tables and dashboards, stored-document passages, and enterprise apps (Slack, Jira, Google Drive) (TechGig). The architecture keeps agent context clean: a main agent calls Retriever-2 as a tool to write queries, rank results, and pass on only the best evidence, instead of flooding context with raw retrieval. In internal tests Databricks says it **beats GPT-6 Luna, Claude Sonnet 5, and Claude Haiku 5.5 on search quality at about half their latency**; a new **Wide & Deep mode** runs several searches at once and follows up on early results, scoring highest of any model tested in its deepest setting while running faster than Claude Opus 5.5 and GPT-6.2 Sol. On document search it trailed Gemini 4 Neon by 1.1 points while running ~4x faster. No pricing was published; customers can train their own search model on Databricks' AI Runtime GPU service.

**Why it matters:** Dedicated retrieval sub-models are the emerging answer to context-window economics in agent stacks — the same "cheap specialist for subtasks" pattern as Meta's Muse Ember tier, applied to search rather than classification. For enterprises already on Databricks, it turns Genie agents from frontier-model-for-everything into a routed pipeline, which is where per-task costs actually come down.

**Sources:**
- https://techgig.com/news/ai/databricks-releases-instructed-retriever-2-model-to-search-company-data-for-ai-agents/136670289
- https://bestaiagents.org/news/2026-12-11/

---

## New Use Cases

- **24-hour autonomous work runs:** GPT-6.3 Astra's Persistent mode (Codex + Responses API beta, `reasoning.experimental.persistent.deadline: "24h"`) targets multi-day research, kernel-writing, and migration tasks — OpenAI reports 78.5% on hard math research problems vs 67.3% at max effort. Budget note: OpenAI warns persistent mode can consume substantially more tokens, and queue time counts against the deadline.
- **Proactive workplace agents as a product category:** Claude Duet GA (150+ countries) plus Google's Gemini agent rolling through Workspace (goal-in, cross-app execution, team minis with their own `@agents.` identities) means "agent as coworker with its own account" is now shipping at scale — with Anthropic explicitly documenting that scheduled tasks run without asking first.
- **Molecular biology in a container:** OpenAI's **CryoAnalysisBench** (with Ligo Biosciences, Dec 10) tests agents on 100 cryo-EM tasks; GPT-6.2 Astra agents in an isolated no-internet container wrote their own GPU-accelerated motion correction and refinement — no RELION or Coot — landing corrected half-map resolutions **within 0.1 Å of deposited structures** on three standard specimens (1.50 Å apoferritin, 1.76 Å β-galactosidase, 2.03 Å 20S proteasome), in about half the time on map reconstruction. OpenAI is candid that early bad decisions propagate and expert-level results were on easier complexes.
- **Robots learning from photos:** Molmo 3's DoPoints annotates hold/slide/press/pull procedures directly on images — a template for teaching manipulation skills from ordinary photographs, now fully open (weights + code + training data).
- **Agent liability gets legislative shape:** Two House bills moved the same day in opposite directions on who is liable when an agent acts — the **CLAIM Act** and the **TRACE Act** (agent liability; controls on model downloads) — while reports of 33 advocacy groups urging a SAFE AI Act remain unconfirmed against primary sources (ThereIsAToolForThat; SEN-X).
- **Provenance checking goes multi-vendor:** Google added **C2PA Content Credentials checks to SynthID Detector** alongside SynthID watermarks, with partners including OpenAI, NVIDIA, Kakao, Apple, and new partner HeyGen; Google Cloud's Verify AI API is GA for images.
- **AI agents in the default text thread:** Instinct (valued at $10B) brought its personal assistant agent to **Google Messages with RCS support**, US-first — agents reaching users through the default messaging app rather than a destination app.
- **Physical AI consolidation:** Black Forest Labs acquired Zurich-based **mimic robotics** (nine-figure sum per WIRED); 60+ employees form BFL Robotics, deploying end-to-end factory systems (FLUX-mimic tested at Audi) and offering FLUX world-action models via open weights, API, and a closed enterprise tier — with factory-floor data as the strategic prize.

---

## Top Rated GitHub Projects Leveraging Agentic/Gen AI

- **[openclaw/openclaw](https://github.com/openclaw/openclaw)** — ★ 396,062 (live GitHub API, Dec 12), TypeScript, MIT. The agent harness shipped v2026.12.8 this week (150 commits, 115 PRs, 37 contributors) with signed release evidence; still the fastest-moving large agent codebase on the platform.
- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** — ★ 271,020 (live API), Python. Hermes Agent v1.0.1 (Dec 10) rolled up ~311 merged PRs since v1.0.0 into a stable release across CLI, Microsoft Store, Docker, and Hermes Cloud; **v1.0.2 followed Dec 11 adding the desktop builds for macOS, Windows, and Linux** that v1.0.1 left out, aligning app and CLI version numbers.
- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** — ★ 219,717 (live API), TypeScript, AGPL-3.0. Web-knowledge infrastructure for agents; still compounding.
- **[langchain-ai/langchain](https://github.com/langchain-ai/langchain)** — ★ 150,707 (live API), Python, MIT. LangChain 1.6.0 (Dec 10) adds **native tool-search mode, per-user tool search, an embedding retriever, and ModelFallbackMiddleware enhancements** — built-in tool discovery for large agent fleets without extra libraries; LangGraph CLI 0.5.1 shipped Dec 11.
- **[OpenHands/OpenHands](https://github.com/OpenHands/OpenHands)** — ★ 95,424 (live API), TypeScript, MIT. v1.53.0 (Dec 11) adds editing/deleting custom event sources in Automate plus UI fixes — the open autonomous-engineering platform keeps compounding.
- **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** — ★ 86,121 (live API), JavaScript, MIT. Cloudflare's deterministic code-harness security-audit skill (7/10 on blind-tested known vulns at $15–$100 per audit) — gaining stars as the Vite RCE and NemesIIS waves make AI-assisted audit pipelines timely.
- **[magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)** — ★ 18,258 (live API), Rust, Apache-2.0. The ultra-sparse-MoE inference engine spreading models across VRAM/RAM/SSD; **+890 stars since the Dec 11 edition** (17,368), one-click hookup to Pi, OpenCode, Hermes, and Codex.
- **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** — ★ 11,245 (live API), Python, Apache-2.0. Autonomous red-team agent running full attack chains in a hardened Kali sandbox; **+296 stars since Dec 11** as NemesIIS mass exploitation and the ARTEX AI attack framework dominate security news.

*(Star figures verified against the live GitHub API on Dec 12; deltas measured against the Dec 11 edition.)*

---

## Security & Remediation Watch

*Secondary section — carried forward from the main report. Focus: severe, newly disclosed or newly confirmed vulnerabilities with broad worldwide impact.*

### 🚨 NEW — Vite dev-server RCE CVE-2026-140097 (CVSS 9.1) actively exploited with Havoc C2 implants; KEV added Dec 11, due Dec 14

**What:** A critical, **actively exploited** vulnerability in **Vite**, the frontend build tool behind Astro, Nuxt, SvelteKit, and Remix, lets a **remote unauthenticated attacker read local files and execute arbitrary code** in the dev-server process (CVE record; Beazley BSL-A1264; Unit 42 via Beazley). Network-exposed dev servers embed request-derived module identifiers from the `__vite-browser-external:` and `__vite-optional-peer-dep:` virtual modules into trusted generated JavaScript **without escaping** (CWE-116); an attacker can inject an import that adds an outside file to the `server.fs` allow list and reach **server-side evaluation through `new Worker` or `import.meta.glob` processing**. **CVSS 4.0: 9.1 CRITICAL**; CISA added it to KEV **December 11** (federal due **December 14**) with SSVC marking exploitation **active** and automatable. **Unit 42 reported in-the-wild exploitation December 10**: attackers ran reconnaissance, tested outbound access to `167.254.242[.]39:80`, then used curl/PowerShell/certutil to fetch and run **`cellbudget.exe`, a Rust loader posing as a battery-management app, installing a Havoc C2 implant on Windows hosts**. A public PoC exists (advisory GHSA-p4f5-76q4-ffq7). **Shodan counts at least 15,225 internet-facing Vite servers worldwide (1,775 in the EU)** as of Dec 12; exposure applies only when the dev server is run with `--host` or `server.host` (common in containers, cloud dev environments, and shared test systems) — **built production artifacts are not affected** (Red Hat).
**Remediate now:** (1) Upgrade to **Vite 6.4.6, 7.3.8, 8.1.7, 8.2.5, or 8.3.7** (and **vite-plus 1.5.1**) — check framework-pinned versions in Astro/Nuxt/SvelteKit/Remix projects too. (2) **Never expose dev servers** to untrusted networks; bind to localhost. (3) If a vulnerable exposed server existed: **rotate `.env` secrets, cloud credentials, and tokens the dev process could read**, and hunt for the Havoc implant/`cellbudget.exe` — upgrading does not remove an attacker already inside.
- https://labs.beazley.security/advisories/BSL-A1264
- https://www.cve.org/CVERecord?id=CVE-2026-140097
- https://watchtower.prociso.com/vite-dev-server-remote-code-execution-cve-2026-140097-reported-exploited-fixed
- https://www.sophos.com/en-us/vulnerability-advisories/cve-2026-140097

### 🚨 DEADLINE TODAY (Dec 12) — NemesIIS CVE-2026-142748: 3,374 servers compromised, EPSS 99.99%, AI attack tooling (ARTEX) observed; KEV deadline is TODAY

**What:** The KEV federal remediation deadline for **NemesIIS (CVE-2026-142748, CVSS 9.8, KEV-flagged for ransomware use)** is **today, December 12**, and **EPSS has reached 99.99%** — higher than 99.9% of all CVEs (ThreatRoundup; Huntress; Dark Reading). **Huntress now counts at least 3,374 compromised servers in ~3,051 organizations** (up from 2,261 in yesterday's edition), with the new-compromise rate down ~98% from its Dec 9 peak of ~145 servers/hour to ~3/hour — but **re-exploitation of unpatched or uncleaned servers, including Windows Server 2012 R2, continues**. **Microsoft published exploitation analysis and Defender guidance on December 11** (opportunistic internet scanning → exploitation → reconnaissance). **Sophos reports some attackers are using ARTEX, an AI framework that runs multiple stages of an attack autonomously** — AI-driven offense is now visible inside a mass-exploitation wave. **Censys measures ~1.49 million internet-facing hosts running IIS with classic ASP.NET** (~75% of the ~2.03M IIS servers it sees); among those revealing build numbers, only a low single-digit percentage ran a fixed build the day after the patch. New post-exploitation tradecraft documented December 11 by Field Effect: an **encrypted web shell** (`default_jsbg.ashx`, AES+XOR, gated by an `X-Correlation-ID` header derived from the hostname and a hard-coded secret, responses disguised as IIS 404 pages) and a **Domain Admins triage command** that sorts compromised servers by immediate domain-level access. A separate campaign hit **RD Web Access gateways** (29 hosts in a two-hour window Dec 10).
**Remediate now:** (1) Install the **December 8 .NET Framework update AND the December 10 out-of-band IIS update (CVE-2026-105519), then full server reboot** — restarting IIS or recycling app pools is not enough; the Windows cumulative update alone does not fix NemesIIS on most systems (exception: Server 2016/Win10 1607 with .NET 3.5–4.7.2, covered by KB5134786). Also apply the December cumulative update for **iis2bleed (CVE-2026-145705)**: KB5134635 (Server 2025), KB5133464 (2022), KB5134640 (2019). (2) **Rotate ASP.NET machine keys** (including auto-generated), app-pool/service passwords, connection strings, and cloud identities — stolen keys survive patching. (3) Hunt from Dec 8 onward: `w3wp.exe` spawning cmd/powershell, unexpected `.aspx`/`.ashx` files (especially `_vti_*`), accounts like `Administrator_svc`, new scheduled tasks, Defender exclusions, outbound to `149.104.111[.]71` / `179.43.175[.]22`. (4) **Windows Server 2012/2012 R2: no Microsoft fix exists** — isolate or take offline. (5) Suspected hosts: isolate before rebooting, preserve logs, or rebuild from a pre-Dec 9 backup.
- https://huntress.com/blog/nemesiis-exploitation-iis-aspnet?check=20261212T0600Z
- https://threatroundup.com/news/nemesiis-3247-servers-artex-ai-machine-keys
- https://fieldeffect.com/blog/mass-exploitation-nemesiis-cve-2026-142748
- https://censys.com/blog/nemesiis-cve-2026-142748-technical-analysis
- https://www.microsoft.com/en-us/security/blog/2026-12-11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/

### ⚠️ KEV deadline TOMORROW (Dec 13): Fortinet CVE-2026-147577, TeamCity CVE-2026-136858, IIS CVE-2026-105519

**What:** Three KEV entries hit their federal deadline **tomorrow, December 13**: **CVE-2026-147577** (Fortinet FortiManager/FortiAnalyzer improper authentication, CVSS 9.6, exploited in the wild on FortiManager builds 8.0.1–8.0.2 and 7.6.8 — fix **8.0.3+/7.6.9+**, IOC `/tmp/a_auth_keys.bak`; a second Fortinet flaw **CVE-2026-149137, CVSS 9.8**, reaches the 7.2 branch and should be swept in the same advisory review); **CVE-2026-136858** (JetBrains TeamCity authorization bypass via user-controlled key, CVSS 9.1 — unauthenticated build-agent takeover and CI/CD secret theft; upgrade to **2026.1.7 / 2026.2.3 / 2026.3** or the security patch plugin, then rotate build secrets); and **CVE-2026-105519** (the IIS path-equivalence zero-day, CVSS 8.1 — December 10 out-of-band update + restart). Also due today alongside NemesIIS: **CVE-2026-52910** (Linux kernel BPF reuseport race, local root, EPSS 0.36%) and **CVE-2026-131530** (Cisco Secure Email Gateway eval injection, EPSS 9.97%). Palo Alto PAN-OS SAML flaw **CVE-2026-0342** (CVSS 8.3, active exploit attempts confirmed against PA-Series/VM-Series/Panorama with SAML profiles) remains due **Dec 24**.
**Remediate now:** Treat tomorrow's trio as today's work — patch internet-facing FortiManager/FortiAnalyzer and TeamCity first; verify the CVE-2026-105519 out-of-band update plus reboot landed everywhere.
- https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog
- https://www.dailyciso.com/kev
- https://forum.hhf.technology/blog/daily-threat-briefing-2026-12-11

### 🚨 Carry-forward, federal deadline PASSED (Dec 10): Exchange OWA zero-day CVE-2026-145693

The Exchange OWA XSS zero-day from December Patch Tuesday **reached its CISA federal deadline December 10 and remains without a permanent fix** (mitigation-only status per RunbookLab; Microsoft's December coverage confirms it was not fixed in the out-of-band wave). Verify the **Exchange Emergency Mitigation Service** applied M2 (`Get-ExchangeServer | Format-List Name,MitigationsApplied,MitigationsBlocked`) or run **EOMT v26.12.07.1557+**; Exchange 2016/2019 are out of support — decommission or isolate; assume breach for exposed OWA servers without verified mitigation on/after Dec 6. Exchange Online is not affected.
- https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day
- https://runbooklabhq.com/exchange-server-se-owa-zero-day-cve-2026-145693/

### 🚨 Carry-forward, still open: Shibboleth SP / OpenSAML SAML forgery — CVE-2026-145755 (CVSS 9.1)

Unchanged since Dec 6: **OpenSAML C++ < 3.3.2** signature-verification flaw enabling forged SAML assertions via the **default-enabled SAML 2 ECP endpoint**. **Update OpenSAML C++ ≥ 3.3.2** (restart shibd + web-server module; update the separate `libsaml` package on Linux), **Shibboleth SP ≥ 3.6.1 on Windows**; mitigate by disabling the ECP endpoint where no fixed package exists. No public PoC or confirmed in-the-wild exploitation.
- https://blog.ostorlab.co/shibboleth-sp-saml-auth-bypass-cve-2026-145755.html
- https://github.com/advisories/GHSA-W8PM-5F44-VC43

### 🚨 Carry-forward, renewal trap NOW LIVE: Chrome P-256 CA distrust — deadline Mar 15, 2027; 90-day certs issued after Dec 15 will break

Chrome 164+ will stop trusting certificates chaining to **any ECDSA P-256 CA key** on **March 15, 2027**. **The renewal trap is live: any 90-day certificate issued from a P-256 CA on or after December 15 — three days from now — will be valid on the deadline date and then break.** Audit every chain (intermediates included); affected roots include Amazon Root CA 3, GlobalSign ECC Root CA – R4, e-Szigno Root CA 2017.
- https://blog.google/security/keeping-https-connections-safe-in-chrome

### ⚠️ Carry-forward: WP Rocket unauthenticated RCE — CVE-2026-125812 (CVSS 9.8)

Active exploitation continues (plugin on 5.5M+ sites). Versions **before 3.24.2** are exploitable when *either* "LazyLoad for CSS background images" *or* "Host Fonts Locally" is enabled. **Remediate:** update to **≥ 3.24.2** (or disable both features), then hunt for planted `wp-media-*.php` files and `rocket_beacon` POSTs — patching does not remove existing webshells.

### 🔮 Watch: AI-discovered crypto weaknesses + NSA PQC directive + Chrome deadline — the migration clock is now the remediation

The **OpenAI/Anthropic joint statement**, the **NSA's December 2 PQC advisory**, the reported **NSA freeze on AI cryptanalysis research**, and **Chrome's dated P-256 CA distrust** mean every organization running RSA/ECC-dependent systems faces converging government- and browser-enforced migration timelines. **Action:** begin cryptographic inventory, prioritize H1 2027 migration for critical systems, track NIST PQC standards, and evaluate MTC adoption as Chrome ships post-quantum certificate support early next year. The week's safety signals compound the picture: Anthropic now rates AI R&D automation risk "uncertain" partly because **no frontier lab can stop determined weight theft**, and Sophos has observed **ARTEX, an AI attack framework, running attack stages autonomously** inside the NemesIIS wave — the same capability driving remediation is compressing exploit timelines for everyone.

**Also tracked (carried forward):** **TYPO3 CVE-2026-125160** due **Dec 14** (same day as the Vite entry); **Acronis Backup CVE-2026-87887** due **Dec 17**; **WhatsApp CVE-2026-23871** and **F5 AI Guardrails/Red Team CVE-2026-144435** due **Dec 23**; **F5 BIG-IP APM CVE-2026-145717** (EPSS 12.46%) was due Dec 12 — verify remediation. **Veeam Service Provider Console** CVE-2026-58072/58073 (9.0/9.5) exploited per Canada's Cyber Centre — fix is 9.3.0.35057. **Rejetto HFS CVE-2026-61500** remains KEV-listed past its due date — upgrade or take it off the public internet. SAP's December Patch Day items (two CVSS 10.0s: Commerce Cloud yForms CVE-2026-120171, BTP Kyma API Gateway CVE-2026-120164) remain unremediated priority for SAP shops.

---

## Sources

- https://openai.com/index/introducing-gpt-6-3-astra/
- https://www.cnbc.com/2026-12-11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html
- https://fortune.com/2026-12-11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not
- https://indiatoday.in/technology/news/story/openai-launches-gpt-63-astra-with-video-understanding-and-improved-coding-capabilities-3059703-2026-12-12
- https://techxplore.com/news/2026-12-openai-ai.html
- https://senx.ai/news/2026-12-12-daily-ai-news
- https://senx.ai/news/2026-12-11-daily-ai-news
- https://ai123.com/newshub/20628
- https://jls42.org/en/news/ia-actualites-11-dec-2026
- https://theaileaderboard.org/posts/ai-daily-signal-december-11-2026
- https://thereisaitoolforthat.com/ai-news-december-11/
- https://techgig.com/news/ai/databricks-releases-instructed-retriever-2-model-to-search-company-data-for-ai-agents/136670289
- https://bestaiagents.org/news/2026-12-11/
- https://aiagentnews.io/
- https://agentnewsdaily.com/brief/2026-12-11
- https://ai-news.helloworldfirm.com/digest/daily/2026-12-11/
- https://www.syntorak.com/ai-news/2026-12-11
- https://labs.beazley.security/advisories/BSL-A1264
- https://www.cve.org/CVERecord?id=CVE-2026-140097
- https://watchtower.prociso.com/vite-dev-server-remote-code-execution-cve-2026-140097-reported-exploited-fixed
- https://www.sophos.com/en-us/vulnerability-advisories/cve-2026-140097
- https://huntress.com/blog/nemesiis-exploitation-iis-aspnet?check=20261212T0600Z
- https://threatroundup.com/news/nemesiis-3247-servers-artex-ai-machine-keys
- https://fieldeffect.com/blog/mass-exploitation-nemesiis-cve-2026-142748
- https://censys.com/blog/nemesiis-cve-2026-142748-technical-analysis
- https://www.microsoft.com/en-us/security/blog/2026-12-11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/
- https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog
- https://www.dailyciso.com/kev
- https://forum.hhf.technology/blog/daily-threat-briefing-2026-12-11
- https://runbooklabhq.com/news/threats-vulnerabilities-this-week-2026-12-11/
- https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day
- https://runbooklabhq.com/exchange-server-se-owa-zero-day-cve-2026-145693/
- https://blog.ostorlab.co/shibboleth-sp-saml-auth-bypass-cve-2026-145755.html
- https://github.com/advisories/GHSA-W8PM-5F44-VC43
- https://blog.google/security/keeping-https-connections-safe-in-chrome
- https://api.github.com/repos/openclaw/openclaw
- https://api.github.com/repos/NousResearch/hermes-agent
- https://api.github.com/repos/langchain-ai/langchain
- https://api.github.com/repos/OpenHands/OpenHands
- https://api.github.com/repos/cloudflare/security-audit-skill
- https://api.github.com/repos/firecrawl/firecrawl
- https://api.github.com/repos/magnitudedev/magnitude
- https://api.github.com/repos/BitterSecurity/Decepticon

---

## Compilation Note

Compiled Saturday, December 12, 2026 (09:14–10:15 PST, America/Los_Angeles) by the ai-research cron job. Research pass covered Dec 11–12, 2026 via live web search across OpenAI, CNBC, Fortune, India Today, TechXplore, SEN-X Daily Briefing (Dec 11 and Dec 12 editions), ai123, jls42, The AI Leaderboard, ThereIsAToolForThat, TechGig, BestAIAgents, AI Agent News, Agent News Daily, AI News Hub, Syntorak, Beazley Labs, CVE/NVD records, Sophos, Huntress, ThreatRoundup, Field Effect, Censys, Microsoft's Security Blog, CISA, Daily CISO, HHF Technology's daily threat briefing, RunbookLab, Krebs on Security, and the live GitHub API. All five advancement stories are new relative to the December 11 edition (which led on Amazon Ergo GA + AWS Greenlight, Gemini Transcribe 1/Live 1 with the third-party coding-agent pilot, Midjourney V9, FLUX 3.1 Video, and the Muse Ember 1.1/MFlashKV/Clipstral efficiency cohort): today's leads — GPT-6.3 Astra with Persistent mode, Meta's PSIVal benchmark, Ai2's Molmo 3, Anthropic's Risk Report revision + Claude Duet GA, and Databricks Instructed-Retriever-2 — were not covered yesterday, as were the industry moves (BFL's mimic robotics acquisition, Nscale's $69B campus pause, the UK Court of Appeal's Getty v. Stability ruling, and Brad Smith's 60-day accident warning). Security Watch adds new items (the actively exploited Vite dev-server RCE CVE-2026-140097 with Havoc C2 implants and a Dec 14 KEV deadline; NemesIIS escalated to 3,374 compromised servers with EPSS 99.99%, ARTEX AI attack tooling, and its KEV deadline hitting today Dec 12; the Dec 13 KEV trio of Fortinet/TeamCity/IIS), while carrying forward the Exchange OWA zero-day (federal deadline passed Dec 10), Shibboleth CVE-2026-145755, the Chrome P-256 CA distrust renewal trap (live Dec 15), WP Rocket CVE-2026-125812, and the remaining KEV calendar. GitHub star counts for openclaw, hermes-agent, firecrawl, langchain, OpenHands, security-audit-skill, magnitude, and Decepticon were re-verified against the live GitHub API on Dec 12. Figures are as reported by cited outlets and are not independently verified.
