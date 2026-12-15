# 🔬 Agentic AI & Generative AI Research Report — Tuesday, December 15, 2026

*Compiled Tuesday, December 15, 2026 (America/Los_Angeles) from a fresh research pass on December 14–15, 2026. Today's edition is led by **OpenAI shipping Skydive — a real-time computer-use interface in the ChatGPT macOS desktop app that streams a live desktop video feed to the model instead of a screenshot loop, delivering 17× faster responses on the Default tier (26× on Fastest) and ~2-minute OSWorld 2.1 tasks versus 11 minutes before**; **AWS turning re:Invent into an agent-governance pitch: Bedrock Gateway ties every request to a named user with per-group dollar budgets, the Agent Registry's fleet view lists every agent across an organization with one-click quarantine, and a preview feature hunts for unregistered "shadow agents" on EKS**; and **a video-generation trifecta — PixVerse V7 (up to 60 seconds of continuous video with native audio in a single pass, first in text-to-video on Artificial Analysis), Kuaishou's Kling 4.5 Preview (45 seconds, 16,000-token prompts, 18 dialogue languages, 480p Draft Mode), and uRun's public preview of LTX-2.5 (real-time steerable video with audio at 540p/24fps)** — while Genmo's Mochi 2, a 45B sparse-MoE world model, claims zero-shot control of bimanual arms and a Unitree G1 humanoid from one frozen backbone. Anthropic's Plugins API went generally available the same day, giving Enterprise admins programmatic plugin governance. On the security side, Microsoft disclosed that an **agentic offensive framework (potentially ARTEX-derived) drove the DEUTZ SerDia updater supply-chain attack that harvested credentials from 1,000+ devices across hundreds of organizations**, revising and re-delivering its collection script seven times in under two hours; **ESET documented NemesIIS Autohunt, self-spreading malware automating exploitation of CVE-2026-142748 across a target set spanning 74 countries**; and **France's Treasury (Direction Générale du Trésor) confirmed a breach exploiting a recent critical Microsoft-application flaw during the night of December 9–10**. Figures below are as reported by the cited outlets and are not independently verified.*

---

## Top 5 Latest Advancements

### 1. OpenAI Launches Skydive — Voice/Text Computer Control at 17–26× Faster Than Existing Computer Use (Dec 14)

**What happened:** On December 14, OpenAI announced **Skydive**, a new interface for operating a computer by speaking or typing from the **ChatGPT desktop app for macOS** (OpenAI; The Verge; CNBC; MacRumors). Skydive sends the model a **live video feed of the entire desktop** — including while actions are running — instead of the screenshot → act → re-screenshot loop of previous computer-use implementations, and streams the user's voice directly into the model as audio tokens. OpenAI measures its action-loop response time at **17× faster on the Default tier and 26× faster on the Fastest tier** versus the same model (GPT-6.1 Terra) using existing ChatGPT computer use; on **OSWorld 2.1** accuracy is similar to the prior feature but tasks complete in **~2 minutes versus ~11 minutes (over 5× faster)**, against a reported median human time of 1.6 hours per task. Users can switch between voice and text mid-session, interrupt at any point (user input always preempts agent input), and get **on-screen overlays** — annotations, drawings, and text that show where to click or what the agent is doing. Skydive pauses for review before high-impact actions like sending a message or permanently deleting files, and OpenAI says its safety stack checks what Skydive is about to say or do **in real time**, able to block a response or stop an action before it happens. Privacy-wise, screen images, video, and audio are **not stored or retained** during use; a transcript, text-based screen summary, and action record may be kept only if safety checks flag a concern, and OpenAI does not train on this data. Usage draws from existing ChatGPT/Codex limits — OpenAI publishes weekly allowances per plan (Pro 100: 5 hrs; Pro 200: 10 hrs; Pro 500: 25 hrs Default / 2.7 hrs Fastest; Business Premium: 5 hrs). Rollout: **all Pro users outside the EEA, UK, and Switzerland, and all Business Premium users globally**, with Windows and remaining regions "soon."

**Why it matters:** Skydive is the first mainstream product to treat computer use as a **real-time streaming interaction** rather than an asynchronous task queue, and the numbers suggest the bottleneck in agent computer use was never model intelligence but the interaction loop. The 2-minutes-per-OSWorld-task figure moves desktop agents from "delegate and wait" into "collaborate live" territory — with the overlay/annotation mode effectively turning the agent into a co-pilot that can teach you the software it's operating. The real-time safety stack is also notable: OpenAI is shipping guardrails that operate at agent speed, a prerequisite as computer-use agents get both faster and more consequential. Enterprises should watch the retention policy (no screen storage, flag-triggered transcripts) as a template question for their own procurement.

**Sources:**
- https://openai.com/index/meet-skydive
- https://community.openai.com/t/meet-skydive-use-your-computer-at-the-speed-of-thought/1431315
- https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use
- https://www.cnbc.com/2026/12/14/openai-rolls-out-skydive-lets-users-control-computer-by-talking-to-it.html
- https://www.macrumors.com/2026/12/14/openai-skydive-real-time-mac-control/

---

### 2. AWS Ships the Agent-Governance Stack: Dollar Budgets, Fleet-Wide Agent Registry, Shadow-Agent Detection (Dec 14)

**What happened:** AWS's **re:Invent 2026 recap, published December 14**, reads like an audit department for agent fleets (AWS ML Blog; byobot AI Daily Newsstand). **Amazon Bedrock Gateway** (now in gated preview) gives platform teams one place to govern every AI request across the organization: it **ties every request to a named user and cuts requests off once a per-group dollar budget is spent**. The **AWS Agent Registry's fleet view** (GA since December 1) gives admins **one automatically-maintained list of every agent across their AWS organization**, now covering agents on AgentCore runtime, Amazon Quick, Amazon EKS, and AWS DevOps Agent — and, via an AWS Continuum integration in preview, can **surface "shadow agents" running on EKS that were never registered**. Admins can **quarantine a misbehaving AgentCore Runtime agent with one click or an API call**, ending its running sessions and blocking new ones until reinstated. **AgentCore policy** makes the final allow/deny decision with enforcement running **outside the agent's code** (so agents can't bypass it and developers don't rebuild it per app), while **AgentCore gateway injects tool credentials outside the agent** so the agent never holds them. Bedrock Guardrails judges prompt/response/tool-result content in context. The recap also notes OpenAI's **Daybreak Red: GPT-6.2 Cyber, Daybreak Blue: GPT-6.2 Sol, and Luna** models became available on Bedrock December 1, with plans to bring Daybreak Red to Bedrock. Nearly all of the governance tooling is preview.

**Why it matters:** This is the most concrete enterprise response yet to the "AI agents are multiplying — is your business losing control?" problem: **cost attribution per user, fleet-wide inventory, one-click containment, and detection of agents nobody signed off on**. The shadow-agent hunt matters most — as agent builders proliferate inside organizations, unregistered autonomous workloads are an attack surface and a compliance liability, and AWS is the first major cloud to ship discovery tooling for them as a product feature. Credential injection outside the agent and policy enforcement outside agent code are the right architectural instincts: governance that lives inside the agent's own process is governance the agent can talk its way out of.

**Sources:**
- https://aws.amazon.com/blogs/machine-learning/reinvent-2026-recap-control-ai-costs-and-govern-agent-fleets-with-amazon-bedrock-agentcore-and-strands/
- https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/
- https://byobot.ai/ai-news/ai-daily-newsstand-december-15-2026
- https://dev.to/damogallagher/agentcore-governance-week-guardrail-partners-fleet-view-strands-box-and-bedrock-gateway-3hcj

---

### 3. The Video-Trifecta: PixVerse V7's 60-Second Single Pass, Kling 4.5 Preview's 45 Seconds, and uRun's Real-Time Steerable LTX-2.5 (Dec 14–15)

**What happened:** Three video-generation releases landed within 24 hours (Business Wire via Yahoo Finance; aiexplorershub.com; PRNewswire):

- **PixVerse V7** (announced Dec 14, live Dec 15) launched as PixVerse's next flagship: a **beta mode generating up to 60 seconds of continuous video with native audio in a single pass**, running to **40 shots with direct output up to 2K**, with characters, settings, lighting, and camera logic holding together across the full length. PixVerse says creators can time camera moves, cuts, and dialogue to **0.1-second precision**, and that as of December 15 V7 **ranks first in text-to-video and ties for first in image-to-video on Artificial Analysis** (human-preference leaderboard). The company claims generation in **about one-fifth the time of most flagship models** — median ~70s for a 15-second clip and ~100s for a 30-second clip on 480p image-to-video — and roughly **75% lower generation cost** than some comparable flagships. Available on web, mobile, API, and partner platforms.
- **Kuaishou's Kling 4.5 Preview** (Dec 14) generates **up to 45 seconds of video in a single pass** (up from 30 in Kling 4.0), following **prompts up to 16,000 tokens** that set shot order, visual details, character actions, and pacing. Dialogue with **lip sync, music, and layered sound effects** are generated together with the picture, across **18 new dialogue languages** (French, Arabic, Italian, Thai, plus the original eight). A **Draft Mode** renders a cheap 480p version first so creators can iterate before the chosen take is produced at 1080p; enterprise API users get a Precision Mode for storyboarded work. Reported pricing: **$0.014/second at 480p, $0.072/second at 1080p** (~$3.24 for a full 45-second 1080p clip). ComfyUI added Kling 4.5 nodes the same day.
- **uRun and LTX** opened a **public preview of LTX-2.5**, LTX's flagship open-weights video model, on uRun's real-time inference cloud: developers can **stream video with audio at 540p and up to 24fps (landscape or portrait) and steer it with a new prompt while it is still generating** ("Sessions"), or send a single prompt with an optional starting image for a clip ("Requests"), with console Playgrounds for both. The launch extends uRun's real-time platform from voice/perception (Sense, Nov 18) into video, following its Voice Agent API (Dec 2).

**Why it matters:** The 60-second single-pass claim is the real headline: **shot-to-shot coherence over a full minute with native audio collapses the editing pipeline for ad and social production**, and the 0.1-second control precision plus 480p draft modes show vendors competing on *director-level controllability and iteration economics*, not just fidelity. uRun's steerable real-time streaming is the odd one out and the most interesting — video generation that can be redirected mid-stream turns the model into an interactive medium (live events, gaming, responsive advertising) rather than a render job. For teams, the price/performance spread (V7's claimed fifth-of-the-time generation, Kling's per-second pricing) means cost modeling, not capability, is now the selection criterion.

**Sources:**
- https://finance.yahoo.com/technology/ai/articles/pixverse-unveils-v7-frontier-ai-033100967.html
- https://aiexplorershub.com/news/2026-12-15-pixverse-launches-v7-a-video-model-that-makes-up-to-60-seconds-of-continuous-vid
- https://aiexplorershub.com/news/2026-12-15-kuaishou-s-kling-releases-kling-4-5-preview-which-makes-up-to-45-seconds-of-vide
- https://prnewswire.com/news-releases/urun-and-ltx-launch-steerable-real-time-video-generation-302968125.html

---

### 4. Genmo's Mochi 2: A 45B World Model That Simulates *and* Controls Robots Zero-Shot (Dec 15)

**What happened:** Genmo introduced **Mochi 2**, a **45B-parameter sparse mixture-of-experts world model** that both simulates and controls robots, with **one frozen backbone handling action, simulation, and scoring**, trained on video from **more than 70 human and robot embodiments** (AI123). Genmo reports **zero-shot control of bimanual arms and a humanoid**: in hardware tests Mochi 2 completed **56 bimanual YAM tasks and 21 Unitree G1 tasks within two attempts each**, with an operator supplying stage prompts but making no corrections (first-attempt success rates were not reported). On the **MolmoSpaces** simulated manipulation benchmark, Mochi 2 averaged **59.59% across 9 suites** in Genmo's self-run comparison, beating ZoeInside-VLA (49.5%) and NVIDIA's Cosmos3-Nano-Policy (39.0%) — though the score drops to **45.84% with original instructions** instead of structured prompts rewritten by Gemini 3.7 Flash, and Genmo's main table **omits ARC**, an external-VLM method that lifts Cosmos3-Nano-Policy to 57.6%. Deployment needs **at least one NVIDIA B200**, with p50 latency of **1,194 ms** for GPU inference plus network transport in a pipelined real-time loop (four B200s cut that to 443 ms). In simulation, median end-effector error over 120-second rollouts was **1.2 cm versus 22.7 cm without action inputs**.

**Why it matters:** World models that *are* the policy — simulating outcomes and acting on them with the same frozen weights — are the cleanest expression of the "video models as robot brains" thesis, and zero-shot cross-embodiment control (70 embodiments, one backbone) is the property that would actually make robot fleets fungible. The honest caveats matter as much as the demo: the gap between structured prompts and original instructions (59.6% → 45.8%) shows how much of the result depends on prompt scaffolding, and the omitted ARC comparison is a reminder to read vendor benchmark tables against the method's own description. Still, sub-500ms control latency on four B200s puts real-time world-model control within reach of well-funded labs today.

**Sources:**
- https://ai123.com/newshub/20858

---

### 5. Anthropic's Plugins API Goes GA — and the Enterprise Agent Stack Standardizes Around Programmatic Governance (Dec 14)

**What happened:** Anthropic moved its **Claude Plugins API out of beta to general availability** on December 14 (Claude changelog; TokenPost; Crypto Briefing; AI/TLDR). **Claude Enterprise admins can now manage their organization's plugins from their own tools and release pipelines**: create, list, and retrieve plugins; upload new plugins; manage versions; **assign plugin access**; and **validate submissions before they go live** — automating plugin inventory, publishing, versioning, and sharing instead of clicking through a web dashboard. The beta header (`ce-plugins-2026-09-01`) is no longer required, but requests without it must carry a valid `anthropic-version` header, and one breaking change ships with GA: **`content_scan.reason` values now use underscores instead of hyphens** (e.g. `credential_exposure`), while SDK/CLI releases that still send the beta header keep the hyphenated form — code comparing those strings must be updated. Access is **restricted to Claude Enterprise organizations**; Platform/Console customers and HIPAA-enabled organizations are excluded. The same December 14 changelog batch added **Home in Organization settings** (next steps on one admin page), **moving chats into projects** (beta, Pro/Max/Ultra), and a **personal Home Screen widget** for mobile. The same day, **LangChain shipped 1.7.0** and **ComfyUI v0.49.0** (machinenotes.com), continuing the week's platform-release cadence.

**Why it matters:** Plugin governance is becoming a procurement criterion: when admins can script plugin inventories, versioning, and pre-publication validation, an organization can treat agent extensions like software supply chain rather than browser bookmarks. The underscore/hyphen `content_scan.reason` change is a small but real reminder that "out of beta" often carries breaking semantics — teams integrating content-scan results should pin and test. Together with AWS's fleet-governance stack (item 2) and Grafana's agent-judging models (New Use Cases), December 14's releases show the ecosystem's center of gravity moving from *what agents can do* to *what organizations can verify and control*.

**Sources:**
- https://claude.com/changelog/plugins-api-is-generally-available
- https://www.tokenpost.com/news/technology/74851
- https://cryptobriefing.com/anthropic-plugins-api-generally-available/
- https://ai-tldr.dev/releases/anthropic-plugins-api-out-of-beta/
- https://machinenotes.com/daily/2026-12-15

---

## New Use Cases

- **Voice-first desktop work with a visible co-pilot.** Skydive's overlay mode — annotations, drawings, and on-screen text while the agent operates — creates a new pattern: **AI that teaches you the software it controls** (e.g., circling where to click to learn layer masks in a photo editor). The interrupt-anywhere model (move the mouse, take over; Escape twice to exit) is a practical template for human-in-the-loop computer use that doesn't require a separate "approval" UI (OpenAI).
- **Agent FinOps with hard dollar caps.** Bedrock Gateway's **per-group budgets that cut off requests at the cap** turn AI spend into a metered utility with enforcement, not month-end surprises. Combined with named-user attribution, platform teams can now answer "which team, which agent, which dollar" — the missing layer in most 2026 agent budgets (AWS ML Blog).
- **Shadow-agent discovery as a security product.** AWS's preview hunt for **unregistered agents on EKS via AWS Continuum** formalizes a use case security teams have been improvising: autonomous workloads that exist without approval. Expect this category (agent inventory + containment) to spread to other clouds and to SaaS agent platforms (AWS).
- **Live, steerable video for interactive media.** uRun's LTX-2.5 preview — **streaming video steered mid-generation with a new prompt** — opens use cases that batch renderers can't serve: live-event graphics, responsive/advertising creative, and interactive experiences where the audience redirects the output in real time (PRNewswire).
- **Zero-shot robot control from world models.** Mochi 2's hardware results — **56 bimanual YAM tasks and 21 Unitree G1 tasks completed within two attempts, no corrections** — point toward robot deployments where task adaptation is prompt-level rather than retraining-level, at least for stage-prompted manipulation (AI123).
- **Self-hosted agent judging at scale.** Grafana's **Gavel-1 family** (open-weight Flash 5B and Nano 2B under Apache 2.0) scores agent conversations for fail/partial/pass at **~1.1 seconds per verdict and roughly a quarter of the cost** of commercial-model grading (88 vs 66 on Grafana's 94-task JudgeBench versus Claude Haiku 5.5), letting teams **check every conversation, including the ones that look fine**, on their own infrastructure — the observability answer to agents that "fail quietly" (Grafana Labs; ashutoshai.com).
- **Observability models you own.** Grafana's **O11y-1 Flash** (27B fine-tune of Qwen3.8-27B on 11,976 agent-turn examples, Apache 2.0, BF16+FP8) pairs with the open-source Grafana MCP server so **sensitive telemetry never leaves your infrastructure** while agents build dashboards, write queries, and investigate incidents (Grafana Labs).
- **DeepSeek 1214 goes multi-cloud.** One day after release, **Alibaba Cloud Model Studio listed `deepseek-v4.1-flash-1214`** (International deployment, Singapore) with native visual understanding, **1M-token context, and 384K max output** — open-weight frontier models are now being distributed through the same cloud marketplaces as proprietary ones, changing procurement options for teams that need China-region or multi-cloud availability (IHA Cloud; Alibaba Cloud Model Studio release list). Tom's Hardware also reports DeepSeek's claim that the new model **writes Ascend kernels ~3.57× faster** than its predecessor (Internal-Ascend-Kernel-Bench: 65.3% first-try pass vs 50.0% for the October checkpoint and 6.7% for larger V4-Pro).

---

## Top Rated GitHub Projects Leveraging Agentic/Gen AI

*Star counts and gains as displayed by the cited trending trackers on December 14–15, 2026; stars measure attention, not quality or fitness for use. This edition rotates to repos surfacing in the Dec 14–15 trending cycle; yesterday's list (DeepSeek-V4.1-Flash-1214, DeepSeek-recipe, langgraph, weave-os/router, hermes-agent, gpui, LangBot, worldmonitor, OpenBot) remains the reference for the prior day.*

- **google-labs-code/stitch-skills** — ★18,177, **+9,400 stars this month** (GitHub trending, monthly). A library of Agent Skills built for the Stitch MCP server, following the **Agent Skills open standard** for compatibility with coding agents including Antigravity, Gemini CLI, Claude Code, and Cursor. The fastest-rising skills-library repo of the cycle — and evidence the "skills as portable units" standard is consolidating across vendors. — https://github.com/google-labs-code/stitch-skills
- **BaaRai/ARTEX** — Trending this month (GitHub). A **self-hosted, model-agnostic AI autonomous penetration-testing system** with evidence-backed findings, maintained as a **community continuation (AGPL-3.0)** of the original ARTEX. Notable given Microsoft's December 14 disclosure that a *potentially ARTEX-derived* agentic offensive framework drove the DEUTZ supply-chain attack (see Security Watch) — the same tooling category now appears on both the offense and defense ledgers. — https://github.com/BaaRai/ARTEX
- **mvanhorn/last30days-skill** — Trending this month (GitHub). Self-described "#1 agentic social search engine": an agent skill that researches any topic across **Reddit, X, YouTube, TikTok, HN, Polymarket and 15+ sources**. Representative of the skills ecosystem's shift toward multi-platform research agents. — https://github.com/mvanhorn/last30days-skill
- **stablyai/orca** — ★182K, **+57.7K stars this month**, #1 trending (bestofgithub.dev, Dec 14). Runs **a fleet of coding bots on your own subscriptions** (Claude Code, Grok, Codex, etc.) across desktop, mobile, and remote runtimes — the consumer-side counterpart to AWS's fleet governance. — https://github.com/stablyai/orca
- **garrytan/gstack** — ★143K, newly top-20 (AI-Sovereign directory, Dec 2 snapshot). **Review, QA, a destructive-command guard, and evidence-carrying PRs for agent-written code** — tooling for the verification bottleneck that agent-generated code creates. — https://github.com/garrytan/gstack
- **wrong-nebula/sculta** — ★20,732, most-starred agentic repo created in the last 30 days as of Dec 13 (ramishaheen.cloud radar). A **1.2 MB pure-Rust 3D modeling engine for AI agents** — B-rep modeling, CLI, and MCP server — positioned as an independent alternative to headless Blender. — https://github.com/wrong-nebula/sculta
- **langchain-ai/langchain** — ★150K (AI-Sovereign top-20); **v1.7.0 released December 15** (machinenotes.com releases). The agent-engineering platform continues weekly release cadence. — https://github.com/langchain-ai/langchain
- **Comfy-Org/ComfyUI** — **v0.49.0 released December 15, 01:20 UTC** (machinenotes.com), the same day ComfyUI added **Kling 4.5 nodes** — the open node-based stack keeps pace with the video-model wave in near-real time. — https://github.com/Comfy-Org/ComfyUI

---

## Security & Remediation Watch

*Secondary section — appended after the main AI research. Coverage window: disclosures and confirmations from December 14–15, 2026, prioritizing severe items affecting widely-deployed systems.*

### 🚨 NEW (Dec 14) — Agentic offensive framework drove DEUTZ SerDia supply-chain attack: 1,000+ devices, 7 script revisions in under 2 hours

Microsoft Threat Intelligence disclosed (December 14) that a **software supply-chain attack through the updater for SerDia**, the engine-diagnostic software of German industrial manufacturer DEUTZ AG, delivered credential-stealing malware to **over a thousand devices across hundreds of enterprises** (Microsoft Security Blog; SecurityWeek). Attackers breached the hosting service for the update channel (`deutz-diagnose[.]de` — the official `deutz[.]com` was not impacted) and pushed rapidly adaptive malicious updates starting **December 2, 19:00 UTC**, with widespread distribution from December 3. Microsoft's investigation found the actors used an **agentic offensive framework (AOF), "potentially ARTEX-derived"** — evidenced by incrementing Intent-ID-style numbers in paths and filenames (`zz9911probe`, `zz9911_beacon.vbs`, collector `/zz9911b/c.php`, later incremented to `zz9977b`), task-intent descriptors in names ("probe", "beacon"), and **versioned script payloads `zz9911v8.vbs` through `zz9911v14.vbs` revised and re-delivered seven times in under two hours** (last three versions within ~9 minutes of each other) — a pace consistent with agentic tooling. The payloads harvest **browser logins/cookies, Windows Credential Manager and DPAPI material, SSH keys, AWS/Git/vault tokens, Kubernetes/Docker/npm config, PuTTY/WinSCP/FileZilla/RDP/AnyDesk/TeamViewer settings, GlobalProtect/AnyConnect/FortiClient/OpenVPN config, and Thunderbird/Outlook data**, staging under `C:\ProgramData\zz9911probe\` and exfiltrating via HTTPS POST in ≤100,000-character chunks. **Remediation (Microsoft):** isolate confirmed endpoints; block/disable the affected updater until vendor recovery guidance; review devices that received payloads *even without recorded execution* (scripts run at next sign-in); remove persistence from the all-users Startup folder, `C:\ProgramData\zz9911probe\`, and `C:\Windows\SysWOW64\GroupPolicy\Machine\Scripts\Startup\`; **rotate privileged credentials, browser-stored passwords, cloud keys, Git credentials, SSH keys, and remote-access secrets from a clean device** — removing the payload does not invalidate stolen authentication material; review proxy logs for POSTs to the collector path; rebuild confirmed-compromised endpoints. Defender XDR detections and full IOCs (SHA-256 list) are published in the blog post. Microsoft also released **Microsoft Perception**, a multi-agent security system with playbooks for assessing exposure to ARTEX-driven attacks. Note: Infrawatch separately reported a threat actor likely using the ARTEX framework **compromised 81 U.S. government servers in under 13 hours** (BleepingComputer, Dec 15).

### 🚨 Escalating — NemesIIS CVE-2026-142748 (CVSS 9.8): self-spreading "Autohunt" worm automates exploitation across 74 countries

ESET researchers documented (December 15) **NemesIIS Autohunt**, self-spreading malware that **automates discovery and exploitation of the critical NemesIIS flaw** (unauthenticated RCE in ASP.NET on .NET Framework, patched by Microsoft December 8) (BleepingComputer). The worm uses the legitimate Ipdeny service to pull country-specific IP ranges, **randomly selects /16 blocks, and scans ports 80/443 with 512 concurrent threads**, fingerprints hosts, exploits them to deliver a loader, and reports infections to C2. It **prioritizes targets in 34 countries including the US, China, Russia, UK, France, and Germany, with a full target set of 74 countries**. Context from this week's escalation: Check Point saw **hundreds of thousands of exploit attempts hitting 11% of organizations worldwide within 30 hours**; Unit 42 confirmed **Sorry ransomware deployed through the flaw**; Huntress counts **3,395+ impacted servers across ~3,066 organizations**; and Blackfish Security reported fileless exploitation including a cryptominer implant. Marcus Hutchins warned the flaw underpins **Exchange, SharePoint, RD Web Access, and WSUS**, not just standalone IIS. **Remediation:** install the **December 8 .NET Framework security updates plus the December 10 emergency IIS updates and reboot**; examine previously exposed servers for compromise and **rotate ASP.NET machine keys** (patching after compromise does not remove existing attacker access); where patching is impossible, restrict external access and apply WAF mitigations.

### 🚨 Disclosed Dec 15 — France's Treasury (DGT) breached via a critical Microsoft-application flaw; product and CVE unnamed

France's Ministry of Economy and Finance confirmed (December 15) that the **Direction Générale du Trésor's IT system was breached during the night of December 9–10** by a threat actor exploiting **"a recent critical vulnerability linked to a Microsoft application"** (Bercy statement via MLQ.ai). Officials **did not name the specific Microsoft product or CVE** and made no attribution. Treasury IT teams took affected services offline preventively, are running a full forensic diagnosis with ministerial and interministerial cybersecurity units, and some services remain offline. The disclosure adds to a broader wave of December intrusions tied to critical Microsoft server vulnerabilities hitting government networks in Europe and the US — consistent with the NemesIIS/.NET and IIS CVE-2026-105519 activity above. **Remediation for organizations in scope of the December Microsoft advisories:** verify the December 8 cumulative updates and December 10 out-of-band IIS fixes (KB5143578–KB5143588) are applied *and servers rebooted*; treat internet-facing IIS/ASP.NET/Exchange assets as the highest-risk class; hunt for post-exploitation activity rather than assuming patching closes the incident.

### ⚠️ KEV deadlines — verify completion this week

Per the CISA KEV catalog (1,826 entries; 45 added in the last 30 days) and trackers (SquaredTech, Senserva, Daily CISO, updated December 15): **Acronis Backup CVE-2026-87887** (incorrect authorization in the cPanel/WHM plugin and Plesk extension, sensitive-information disclosure; fixed in 1.8.12 / 1.9.3) is **due December 17 — two days out**; keep isolated network segments and immutable offline copies. **Vite CVE-2026-140097** (dev-server RCE) and **TYPO3 CVE-2026-125160** deadlines **passed December 14** — unpatched systems remain exposed and should be treated as potentially compromised. Still open with later deadlines: **WhatsApp Android CVE-2026-23871** and **F5 AI Guardrails/Red Team CVE-2026-144435** (SSRF when `CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL=True`; fix 10.160.5.1), both **due December 23**, and **PAN-OS CVE-2026-0342 due December 24**. FIRST.org rates **F5 BIG-IP APM CVE-2026-145717** (eval injection; KEV since Dec 9) as the most likely next mass-exploitation target at 12% probability within 30 days. Also carried forward: **Exchange OWA zero-day CVE-2026-145693** (CVSS 9.3, actively exploited) — **MSRC still lists no permanent fix** as of December 15 (OpenAdvisories rev. 2); apply Microsoft's Exchange blog mitigations and monitor for OWA-side XSS indicators. And note Microsoft's December Patch Tuesday was its **largest ever (1,329 fixes, two already exploited)**, including critical SharePoint RCEs **CVE-2026-130196 and CVE-2026-136562 (9.8)** — on-prem SharePoint/Exchange servers should be verified against the December advisories (Izoologic weekly via pbcsnyc.com Dec 15 briefing).

### 🔮 Watch — AI offense and defense converging, in both directions

The DEUTZ disclosure (above) is the clearest evidence yet that **offensive agentic frameworks are in production use by criminals** — machine-speed payload iteration compresses defender response windows, and Microsoft's answer (Microsoft Perception, ARTEX-exposure playbooks) is the first major-vendor product line explicitly built for agentic-attack defense. On the open-source side, the community continuation **BaaRai/ARTEX** (AGPL-3.0, trending this month) shows the removed framework persisting through forks — removal did not eliminate the capability. Meanwhile the defensive tooling wave (Grafana Gavel-1 agent judges, AWS fleet governance, Langflow/MCP exposure controls from last week) confirms the same conclusion from the other side: **the AI stack is now squarely inside the threat model, and agent infrastructure needs production-grade exposure controls.**

---

## Sources

*All URLs below were live at compilation time (December 15, 2026, ~09:00 PST) unless noted.*

**AI research & releases:**
- https://openai.com/index/meet-skydive
- https://community.openai.com/t/meet-skydive-use-your-computer-at-the-speed-of-thought/1431315
- https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use
- https://www.cnbc.com/2026/12/14/openai-rolls-out-skydive-lets-users-control-computer-by-talking-to-it.html
- https://www.macrumors.com/2026/12/14/openai-skydive-real-time-mac-control/
- https://aws.amazon.com/blogs/machine-learning/reinvent-2026-recap-control-ai-costs-and-govern-agent-fleets-with-amazon-bedrock-agentcore-and-strands/
- https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/
- https://dev.to/damogallagher/agentcore-governance-week-guardrail-partners-fleet-view-strands-box-and-bedrock-gateway-3hcj
- https://byobot.ai/ai-news/ai-daily-newsstand-december-15-2026
- https://finance.yahoo.com/technology/ai/articles/pixverse-unveils-v7-frontier-ai-033100967.html
- https://aiexplorershub.com/news/2026-12-15-pixverse-launches-v7-a-video-model-that-makes-up-to-60-seconds-of-continuous-vid
- https://aiexplorershub.com/news/2026-12-15-kuaishou-s-kling-releases-kling-4-5-preview-which-makes-up-to-45-seconds-of-vide
- https://prnewswire.com/news-releases/urun-and-ltx-launch-steerable-real-time-video-generation-302968125.html
- https://ai123.com/newshub/20858
- https://claude.com/changelog/plugins-api-is-generally-available
- https://www.tokenpost.com/news/technology/74851
- https://cryptobriefing.com/anthropic-plugins-api-generally-available/
- https://ai-tldr.dev/releases/anthropic-plugins-api-out-of-beta/
- https://ihacloud.co/blog/ai-model-news-15-december-2026
- https://www.alibabacloud.com/help/en/model-studio/newly-released-models
- https://tech.yahoo.com/ai/gemini/articles/chinas-deepseek-trained-newest-ai-110500225.html
- https://morningstar.com/news/dow-jones/20261215946/chinas-deepseek-releases-ai-model-upgrade-trained-on-nvidia-huawei-
- https://grafana.com/blog/introducing-grafana-o11y-1-flash
- https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models
- https://grafana.com/whats-new/2026-12-10-introducing-gavel-1--a-judge-for-your-ai-agents
- https://ashutoshai.com/ai-compass/2026/12/10/grafana-o11y-1-flash-gavel-1-observability-models
- https://machinenotes.com/daily/2026-12-15
- https://www.tomshardware.com/tech-industry/artificial-intelligence/deleted-github-bug-report-posts-suggest-baidu-trained-ai-models-on-6-144-banned-nvidia-b300-gpus-disguised-b30z-cluster-packs-3x-the-chips-deepseek-used-for-v3

**Security:**
- https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/
- https://www.securityweek.com/supply-chain-attack-on-engine-manufacturer-impacts-hundreds-of-organizations/
- https://mlq.ai/news/microsoft-says-agentic-ai-framework-drove-deutz-software-supply-chain-attack-hitting-over-1000-devices/
- https://kyberkit.com/en/articles/deutz-serdia-updater-supply-chain-credential-stealer
- https://www.bleepingcomputer.com/news/security/hackers-automate-nemesiis-exploitation-with-self-spreading-malware/
- https://mlq.ai/news/frances-treasury-discloses-cyberattack-exploiting-recent-critical-microsoft-application-flaw/
- https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/
- https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- https://senserva.com/exploited-this-week.html
- https://www.squaredtech.co/exploited-vulnerabilities-tracker
- https://www.dailyciso.com/must-patch
- https://eastbaycyber.com/kev-dashboard/
- https://junglewise.com/threats/exploited
- https://aisecuritytimes.com/cybersecurity/cisa-kev-december-2026-exploited-vulnerabilities
- https://www.openadvisories.org/microsoft/critical/exploited
- https://centoculus.com/blog/microsoft-sharepoint-heap-overflow-rce-cve-2026-136561
- https://www.pbcsnyc.com/post/daily-cybersecurity-briefing-december-15-2026

**Trending/GitHub trackers:**
- https://github.com/trending?since=monthly
- https://bestofgithub.dev/trending?window=month
- https://ai-sovereign.com/blog/top-ai-agent-projects-github-december-2026
- https://ramishaheen.cloud/knowledge-village/agentic-github/2026-12-13
- https://bestaiagents.org/data/open-source-ai-agents-github-stars

---

## Compilation Note

This report was compiled on Tuesday, December 15, 2026 (America/Los_Angeles) from a fresh online research pass, prioritizing items disclosed or confirmed on December 14–15 and rotating the GitHub-projects section to the Dec 14–15 trending cycle to avoid repetition from the December 14 edition. Benchmark figures, star counts, latency measurements, and exploit telemetry are as reported by the cited outlets and were not independently verified; Mochi 2's benchmark comparisons are Genmo self-run and include acknowledged omissions (the ARC method), and PixVerse V7's speed/cost claims are the vendor's own. The France Treasury disclosure does not name the exploited Microsoft product or CVE; remediation guidance there follows the December Microsoft advisories by inference. Security guidance reflects vendor advisories and the CISA KEV catalog as of compilation (1,826 entries); verify current patch status before acting.
