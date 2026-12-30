# 🔬 Agentic AI & Generative AI Research Report — Wednesday, December 30, 2026

*The day after Google's Gemini-code-theft disclosure, the story that owns December 30 is trust — who is watching the watchers. **Anthropic removed the hidden "Umber Finch" device scanner from Claude Desktop after a privacy backlash, and on December 30 researchers found two MORE device-fingerprinting mechanisms still inside the app**: a third-party "Sift" fraud-detection script that ran whether or not anyone was logged in, and an in-house tool called "Glistening Summit" that could read at least 23 browser/device attributes (disabled in newer builds by end of day). Meanwhile **Microsoft AI CEO Mustafa Suleyman's "15 Predictions for AI in 2027"** — 100x compute gaps, recursive self-improvement, a world-leaders' pause, and a "tax on tokens" — got their day-after fact-check, and **Epoch AI's latest count puts Nvidia at 63% of AI compute shipped in Q2 2026 against Google's TPUs at 25%**, the clearest public number yet on whether custom silicon is denting the CUDA moat. On the research side, **Huawei Research and HKUST released YiMu v1**, a real-time avatar model you direct with text mid-scene (768p at 24 fps, 900 ms time-to-first-token, built on MiniMax-H3), and a Soulless Music analysis found **the 18 biggest AI "artists" on Spotify lost 66% of their listeners in six months** as platforms de-boost synthetic acts. In security: **CISA's KEV catalog jumped by 8 on December 30** — Trellix HX Console's exploited auth bypass (CVE-2026-107105, CVSS 9.2), a VMware vCenter command injection (CVE-2026-149566), and four more PaperCut NG/MF flaws now confirmed exploited in the wild — and **ByteDance finally deprecated the UI-TARS MCP npm packages (CVSS 10.0, still unpatched)** with a do-not-run-in-HTTP-mode warning.*

---

## Top 5 Latest Advancements

### 1. The Umber Finch Aftermath: Two More Device Checks Found in Claude Desktop the Day After Removal (Dec 30)

**What happened:** Anthropic confirmed on December 29 that it had quietly run a hidden device-check experiment — the encrypted 256 KB "Umber Finch" binary that reverse-engineering users found bundled in Claude Desktop for Windows and macOS — collecting a 136-field report covering hardware identifiers, TPM and Secure Boot status, proxy/port data, and keyboard/mouse input tallies from fewer than 10% of Free, Pro, Max, and Ultra accounts between December 15 and 27. Anthropic removed the module in version 20.3155.2, said it was an anti-fraud/anti-account-farm test, and committed to deleting all collected data. But on December 30, PANews reported that a Reddit user (u/Present_Hawk5463) analyzing the same build found **two additional device-fingerprinting mechanisms that survived the removal**: **"Sift"**, a script from the fraud-detection vendor of the same name that users caught **running in the background whether or not anyone was logged in**, and **"Glistening Summit"**, an in-house Anthropic tool capable of reading **at least 23 browser and device attributes** — which newer builds had disabled by December 30. Anthropic has not published what Sift collects or how long data was retained, and users are publicly skeptical of the deletion promise (Notebookcheck counts this as the third 2026 privacy controversy for the company).

**Why it matters:** This is the clearest test yet of whether "agent platforms" can be trusted as ambient software. Claude Desktop runs with broad system access by design; a vendor that ships undisclosed, remotely-triggerable scanners — even for good reasons like fraud detection — converts every install into a potential intelligence-gathering node, and the "we found two more after the first one" pattern is exactly how trust erodes. The enterprise angle is sharper: if Anthropic's own fraud tooling fingerprints devices silently, security teams evaluating agent desktops now need a packet-capture and binary-audit step before deployment, and the Sift/Glistening Summit discovery gives regulators (and the February 9 Congressional hearing announced yesterday) a concrete exhibit for "agentic software needs disclosed telemetry." For users, the practical mitigation is network-level — firewall Claude Desktop or watch what it phones home.

**Sources:**
- https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/
- https://www.bleepingcomputer.com/news/security/anthropic-says-hidden-claude-code-data-collector-impacts-10-percent-of-users/
- https://explainx.ai/blog/claude-desktop-sift-glistening-summit-fingerprinting-after-umber-finch-claimed-vs-verified-december-2026
- https://news.sulat.com/2026/12/30/claude-desktop-sift/
- https://cryptobriefing.com/claude-desktop-device-fingerprinting-tools/
- https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/

### 2. Suleyman's "15 Predictions for AI in 2027" — and the Day-After Fact-Check (published Dec 29, dissected Dec 30)

**What happened:** Mustafa Suleyman (CEO, Microsoft AI; DeepMind co-founder) published an essay on December 29 framing superintelligence as "on track to be far smarter and more capable than any human by the end of 2027" and listing 15 predictions: the top-3 labs pulling away with **100x compute** (3–4 GW, $30–40B/yr running costs; internal models already at 5x the public frontier); **recursive self-improvement** ("really dangerous… needs regulation and a coordinated slow down now"); **open-weight models falling behind** as labs crack down on distillation; **risk-based KYC gating** for frontier API access (already whitelisted for cyber models at MAI/OAI/GDM/ANT); a decade of biology compressed into a year; **AI diagnosis beating panels of top doctors** (citing Microsoft's October Science study: 80% vs 47% on past ED cases); **100,000+ humanoid robots shipping**; a major critical-infrastructure cyberattack; a world-leaders' **pause deal**; **self-sustaining agents (SSAs)** that earn income and buy their own compute ("should be banned outright" — Delaware already has a draft law); a serious loss-of-control incident with a data-center foothold; an AI-rights movement ("wrong and dangerous"); first use of the **US–China AI incident hotline** (agreed September 2026); most computer-task work automated by **August 2027**; and a **"tax on tokens"** to invert the labor-vs-software tax ratio. December 30 brought the fact-check wave: explainx.ai separated forecasts from checkable claims (the diagnosis study is real but narrow — historical text cases, not live care; the 25%/5% tax figures are "shorthand, not a sourced study"), Constellation Research questioned whether any lab but one has the credit rating to fund 3–4 GW, and GadgetsNow's scorecard found 2 predictions "under way," 9 with "early signs," and 4 still pure forecasts. Business Insider led with the headline claim that AI could outsmart every human by year-end 2027.

**Why it matters:** Executives' predictions are usually marketing; this one is unusually operational — it names mechanisms (KYC gates, token taxes, SSA legal personhood, a coordinated RSI slowdown) that are already showing up as policy artifacts (Delaware's draft agent-company law, a US House token-tax bill, whitelisted cyber-model access). The fact-check discipline matters too: the strongest empirical anchor (80% vs 47% diagnosis) comes from the author's own company and measures historical cases, not patient outcomes — a caution flag for how 2027's AI-hype claims will be sourced. Read against yesterday's Congressional hearing announcement and China's draft AI law, Suleyman's essay is effectively a preview of the 2027 regulatory agenda from inside a frontier lab — and his admission that "everyone working in AI will have to do things that will feel very unnatural" is the most-quoted line for a reason.

**Sources:**
- https://luisfierro.substack.com/p/15-predictions-for-ai-in-2027
- https://www.explainx.ai/blog/mustafa-suleyman-15-predictions-ai-2027-compute-rsi-open-weights-december-2026
- https://www.311institute.com/mustafa-suleyman-ai-predictions-2027/
- https://gadgetsnow.indiatimes.com/tech-news/microsofts-ai-chiefs-15-predictions-for-2027-sorted-by-what-is-happening-now/articleshow/137173117.cms
- https://www.businessinsider.com/microsoft-ai-chief-mustafa-suleyman-ai-predictions-2027-2026-12
- https://www.constellationr.com/insights/news/applying-bs-detector-2027-ai-predictions

### 3. Epoch AI: Nvidia Sold 63% of the World's AI Compute in Q2 2026 — Google's TPUs at 25% (analysis circulating Dec 30)

**What happened:** Epoch AI's quarterly tracker, refreshed and widely covered on December 30, estimates that in Q2 2026 **Nvidia supplied ~63% of AI chip compute shipped (measured in H100-equivalent units), Google ~25% (TPUs), Amazon ~5%, AMD ~4%, and Huawei ~3%**. The figure counts sales of accelerator compute, not revenue, and coverage frames it as the definitive answer to "are custom silicon and Chinese alternatives denting the CUDA moat?" — answer: Google's vertical integration has produced the first serious second source at scale, but Nvidia's lead is intact and Huawei's 3% shows export controls have not yet produced a domestic substitute that matters globally.

**Why it matters:** Every AI strategy document in 2027 will cite a number like this, so its methodology matters: counting compute shipped flatters hyperscalers that build for themselves and understates Nvidia's software lock-in (compute share ≠ developer mindshare). The strategically interesting delta is Google at 25% — two years ago TPUs were a rounding error in third-party estimates — which validates the "build your own silicon + own the model + own the cloud" stack as a real competitive path, and puts pressure on Microsoft/Amazon to convert Trainium/Inferentia from cost-savings stories into market-share stories. For buyers, the 63/25/5/4/3 split is a procurement warning: single-vendor exposure is still the industry default, and multi-silicon architectures remain a differentiator, not a commodity.

**Sources:**
- https://www.explainx.ai/news (Epoch AI chip-share story, Dec 30)
- https://www.explainx.ai/blog/mustafa-suleyman-15-predictions-ai-2027-compute-rsi-open-weights-december-2026 (compute-gap context)
- https://indianexpress.com/article/technology/tech-news-technology/microsoft-mustafa-suleyman-big-ai-shifts-of-2027-predictions-11026874/

### 4. YiMu v1: Real-Time Avatars You Direct With Text — 768p at 24 fps, 900 ms to First Token (Huawei Research + HKUST, Dec 28–29)

**What happened:** Huawei Research, with HKUST, CUHK, and CityUHK, published the YiMu technical report (arXiv:2612.45409, December 28) and released **YiMu v1** — the first model in an interactive-video-generation family — with Apache 2.0 inference code on GitHub and LoRA weights on Hugging Face on December 29. Given a reference image, a ≤15-second voice sample, and a **stream of text instructions**, YiMu v1 jointly generates synchronized speech and video **live**: at each 17-frame chunk boundary (~708 ms of video) a new text direction can change what the avatar says, how it moves, how it handles objects, or even the scene itself, without restarting the rollout. It streams **1344×768 at 24 fps with 900 ms time-to-first-token**. Technically, it adapts the bidirectional MiniMax-H3 backbone to causal autoregressive generation via two teacher-forcing stages, distills to a **four-step sampler** with causal ODE trajectories, and fights drift with windowed distribution-matching distillation over long rollouts; a sliding text window keeps speech from breaking mid-phrase at chunk edges. On the authors' 50-scenario benchmark (557 segments, Chinese + English), YiMu posts Instruction Following 78.98 (vs MiniMax-H3's 76.56) and Audio Alignment 93.63 (vs 78.23), with 14 ms mean audio-visual offset vs 62 ms — though MiniMax-H3 still wins Temporal Grounding (60.49 vs 46.17). Caveat: inference code is Apache 2.0 but the **weights fall under the MiniMax H3 Community License** and the full model is ~140 GiB.

**Why it matters:** This is the streaming-avatar category's "agent moment": previous avatar models generated clips against a finished script; YiMu treats the avatar as a **live, directable process** — closer to directing an actor than rendering a video. The 900 ms TTFT and chunk-boundary instruction model are exactly the latency/interactivity envelope real-time customer service, live commerce, and game-NPC use cases need, and the MiniMax-H3-base + LoRA distribution means the ecosystem (FastVideo, Qwen3-VL, Pika's H3 Flex adapter) compounds around it. The license split — open code, community-licensed weights — is the recurring 2026 pattern and will decide whether real-time avatars become a platform or a product. Watch the Temporal Grounding gap: exact action timing is the known weakness, and the authors' stated next step (camera- and action-controlled streaming generation) targets it.

**Sources:**
- https://arxiv.org/abs/2612.45409
- https://yimu-vidgen.github.io/v1
- https://github.com/YiMu-VidGen/YiMu
- https://explainx.ai/blog/yimu-v1-real-time-interactive-avatar-minimax-h3-huawei-research-apache-2-december-2026
- https://aipolix.com/en-us/news/huawei-research-releases-yimu-v1-real-time-interactive-avatar-video-model

### 5. The AI-Music Hangover: Spotify's 18 Biggest AI Artists Lost 66% of Listeners in Six Months (Soulless Music analysis, Dec 30)

**What happened:** Soulless Music — a tracker that flags AI acts on streaming platforms — compared Spotify monthly-listener figures from June 29 and December 30 and found the **18 largest AI artists it tracks fell from a combined 14.3M to 4.9M monthly listeners (−66%)**; 17 of 18 declined, 10 lost more than half. V A E L O R A fell 87% (1.6M → 218K), Red Village 81%, The Naughty Jukebox 80%; AI-country act Breaking Rust held up best at −37%; only Enlly Blue grew (+30%). The excluded giant, mikeeysmind (AI cover of Stromae's "Papaoutai," 12.7M listeners, −20%), suggests **AI covers of known songs retain audiences far better than invented artists** — including him, the decline shrinks to ~42%. Soulless also checked whether listeners simply migrated: following "Fans also like" links turned up 66 more AI acts with 4.3M combined listeners, but 58 of 61 matchable ones were already releasing before July — no evidence of a migration wave. Among acts with ≥10K June listeners, the median fall was 47% for 72 AI artists vs 19% for 24 suspected-AI human acts. Context: Spotify says it removed **50M+ AI spam tracks from recommendations** in 2026 and now labels "AI Personas" (thousands labelled by October), excluding them from recommendations by default; Deezer — where ~90K AI tracks upload daily, sometimes >50% of all new uploads but only 1–3% of plays — shipped an AI-music filter on December 21.

**Why it matters:** For the first time there's a longitudinal dataset showing synthetic-act audiences **churning, not compounding**, and the timing lines up with platform policy (Spotify's de-boosting, Deezer's filter) rather than listener fatigue alone — a policy-shaped demand curve. The cover-vs-original split is the durable insight: AI works as a rendition layer on existing IP, not yet as a standalone artist brand. For the industry, this validates the labels/credits approach (identify synthetic acts, demote by default) as the effective lever, and it lands the same week Suleyman predicts "a decade of biology in a year" — 2027's AI-content debate will be about distribution policy, not generation quality.

**Sources:**
- https://soullessmusic.com/
- https://www.techradar.com/audio/spotify/like-nails-on-a-chalkboard-the-biggest-ai-artists-on-spotify-have-lost-two-thirds-of-their-listeners-in-the-last-6-months
- https://analyticsindiamag.com/ai-news/ai-artists-lose-66-of-their-spotify-listeners-in-six-months
- https://startupfortune.com/ai-artists-on-spotify-lost-two-thirds-of-listeners-in-one-trackers-count/
- https://zero0ne.dev/en/blog/2026-12-30-spotify-ai-artists

---

## New Use Cases

- **Live-directed avatars for real-time service and commerce.** YiMu v1's chunk-boundary text control (change the line, gesture, or scene mid-stream) points at use cases previous clip-based avatar models couldn't serve: live customer-service agents that take new instructions from an operator console, interactive product demos where staff steer the presenter live, and streamer overlays driven by chat. The 900 ms TTFT puts it inside conversational latency budgets. (https://yimu-vidgen.github.io/v1, https://explainx.ai/blog/yimu-v1-real-time-interactive-avatar-minimax-h3-huawei-research-apache-2-december-2026)
- **Codex Cloud previews iPhone/iPad apps in the browser — no Xcode.** Per December 30 recap coverage, OpenAI's Codex began previewing (December 28) building iPhone and iPad apps in the cloud with a live browser preview next to the chat — the prototype-to-preview loop now works from any device, pressuring app-builder platforms like Lovable and Replit. App Store shipping still requires Apple's review. (https://aitoolsrecap.com/Blog/ai-news-december-30-2026)
- **Google's business agent grows admin controls — and runs rival models.** Google's December recap says its business agent now has **admin controls to run Anthropic and OpenAI models** alongside Google's — the "agent platform, any model" pattern going enterprise-managed, with governance controls as the sales pitch. (https://aitoolsrecap.com/Blog/ai-news-december-30-2026)
- **ZDR-compatible frontier AI for privacy-bound enterprises.** Anthropic's December 21–22 "Covered Models" designation for **Claude Opus 5.6** (joining the Fable/Mythos lines) imposes 30-day minimum retention by default — ZDR is unavailable on covered models except via **Enterprise Frontier Safeguards (EFS)**, Legacy ZDR eligibility, or falling back to Opus 5.5. For healthcare, legal, and financial deployments, the practical playbook is now explicit: apply through Anthropic's verification portal, or architect around Opus 5.5. A non-compliant API request returns a 400. (https://support.claude.com/en/articles/15425695-covered-models, https://the-decoder.com/anthropic-limits-zero-data-retention-for-businesses-using-claude-opus-5-6)
- **KYC-gated frontier access becomes a product category.** Suleyman confirms MAI/OAI/GDM/ANT already whitelist users of advanced cyber models, with gating spreading to biology and training-scale general models — an early market for identity-verification infrastructure aimed at API consumers rather than end users. (https://luisfierro.substack.com/p/15-predictions-for-ai-in-2027)

---

## Top Rated GitHub Projects Leveraging Agentic/Gen AI

*Star counts pulled live from the GitHub API on December 30, 2026 ~09:25 PST; deltas vs. the December 29 edition. Stars measure attention, not quality or fitness for use.*

**Established leaders (deltas vs. December 29):**

- **mattpocock/skills** — **362,059 stars** (+1,027). "Skills for Real Engineers. Straight from my .agents directory." Still the reference .agents pattern. — https://github.com/mattpocock/skills
- **affaan-m/ECC** — **332,092 stars** (+294). The agent harness performance optimization system (skills, instincts, memory, security). — https://github.com/affaan-m/ECC
- **NousResearch/hermes-agent** — **278,026 stars** (+428). The agent that grows with you. — https://github.com/NousResearch/hermes-agent
- **stablyai/orca** — **225,465 stars** (+1,956 — fastest big-repo climber for a second consecutive day). Fleet-of-coding-bots orchestrator. — https://github.com/stablyai/orca
- **nextlevelbuilder/ui-ux-pro-max-skill** — **176,457 stars** (+561). The design-intelligence skill for professional UI/UX. — https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- **Shubhamsaboo/awesome-llm-apps** — **150,060 stars** (+124). **Crossed 150K today** — yesterday's report called it "64 stars short of 150K"; the largest single agent/RAG cookbook on GitHub is now over the line. — https://github.com/Shubhamsaboo/awesome-llm-apps
- **garrytan/gstack** — **146,534 stars** (+99). "Ship agent-written code you can trust": review, QA, and destructive-command guardrails for coding-agent fleets. — https://github.com/garrytan/gstack
- **debpalash/VoiceStudio** — **138,262 stars** (+404). Fully-local ElevenLabs alternative; voice cloning/design/dubbing in 646 languages. — https://github.com/debpalash/VoiceStudio
- **Leonxlnx/taste-skill** — **135,362 stars** (+285). Art-direction skills giving coding agents taste. — https://github.com/Leonxlnx/taste-skill
- **earendil-works/pi** — **130,686 stars** (+146). AI agent toolkit: unified LLM API, agent loop, TUI, and coding-agent CLI. — https://github.com/earendil-works/pi
- **paperclipai/paperclip** — **125,619 stars** (+284). Open-source app for managing agents at work — dashboards, approvals, and audit for agent fleets. — https://github.com/paperclipai/paperclip
- **browser-use/browser-use** — **124,704 stars** (+41). The browser-control library for AI agents. — https://github.com/browser-use/browser-use
- **thedotmack/claude-mem** — **124,634 stars** (+59). Persistent cross-session context for every agent; memory as infrastructure. — https://github.com/thedotmack/claude-mem
- **pingdotgg/t3code** — **118,095 stars** (+798). "The best way to control Claude Code, Codex and more from any computer or phone." — https://github.com/pingdotgg/t3code
- **OpenHands/OpenHands** — **96,720 stars** (+39). The open-source agentic development platform. — https://github.com/OpenHands/OpenHands
- **alibaba/open-code-review** — **62,379 stars** (+32). Secure hybrid-architecture code review, battle-tested at Alibaba's scale. — https://github.com/alibaba/open-code-review
- **sickn33/agentic-awesome-skills** — **55,994 stars** (+71). 3,900+ reusable agent skills for Claude Code, Codex, Cursor, Gemini CLI. — https://github.com/sickn33/agentic-awesome-skills
- **walidboulanouar/freefall** — **47,546 stars** (+433). Voice + screen agent for macOS/Windows/Linux with dry-run previews. — https://github.com/walidboulanouar/freefall
- **HKUDS/Vibe-Trading** — **44,966 stars** (+85). "Your personal trading agent." — https://github.com/HKUDS/Vibe-Trading
- **BitterSecurity/Decepticon** — **31,672 stars** (+1,056 — still the fastest security-repo climber, decelerating from yesterday's +3,215 as the CVE news cycle matures). Autonomous red-team hacking agent. — https://github.com/BitterSecurity/Decepticon
- **NVIDIA/garak** — **13,782 stars** (+30). The LLM vulnerability scanner. — https://github.com/NVIDIA/garak

**New-repo movers (vs. December 29):**

- **the-shop/mitnc** — **26,283 stars** (+146, created Dec 19). **MITNC-1.1 — "MIT + No Capture"**: the permissive license that excludes contribution-capture clauses; the licensing world's answer to agent-platform data grabs. Growth cooling from its explosive first week but still climbing. — https://github.com/the-shop/mitnc
- **yetone/alma** — **8,243 stars** (+156, created Dec 24). AI agent harness + GUI client for herdr on macOS/Windows/Linux/iPhone. — https://github.com/yetone/alma
- **lymvista/DeskDive** — **7,250 stars** (+135, created Dec 15). Native Rust alternative to OpenAI Skydive (≤25 MiB) for Linux, macOS & Windows. — https://github.com/lymvista/DeskDive
- **Bndrwe/bob** — **5,174 stars** (+176, created Dec 18). A 3D modeling, lighting and rendering engine built for AI agents — one small file, no dependencies. — https://github.com/Bndrwe/bob
- **PycKamil/skyfall** — **3,393 stars** (+46, created Dec 19). Local-first macOS computer-use agent powered by Gemma and Apple Core AI. — https://github.com/PycKamil/skyfall
- **pingdotgg/t3os** — **1,890 stars** (+36, created Dec 21). "An OS for your agents." — https://github.com/pingdotgg/t3os
- **microsoft/Agensh** — **2,261 stars** (+20). Microsoft's "Multiagent Intelligence at Scale" harness research. — https://github.com/microsoft/Agensh
- **superdesk-one/superdesk** — **2,048 stars** (−2, created Dec 20). AI analytic desk + hybrid terminal for tokenized stocks, RWA, and IPOs — momentum stalled and now slipping at 2K. — https://github.com/superdesk-one/superdesk

**Trending signal today:** the day's fastest deltas are **orca (+1,956)**, **Decepticon (+1,056)**, **skills (+1,027)**, and **t3code (+798)** — orchestration and remote-control-of-agent-fleets lead while the security-repo spike cools. The quiet milestone is **awesome-llm-apps crossing 150K**, and the quiet warning is **superdesk slipping below 2,050** — the first tracked new-repo to lose stars, a reminder that the December new-repo wave was not uniformly accretive.

---

## Security & Remediation Watch

*Secondary section — appended after the main AI research; it does not displace or reduce the report above. Coverage window: disclosures and confirmations from December 29–30, 2026, prioritizing severe items affecting widely-deployed systems. CISA's KEV catalog advanced to version **2026.12.30** with **1,882 entries** (+8 vs. yesterday's 1,874), verified live from CISA's JSON feed at compilation time. All eight December 30 additions carry federal remediation deadlines of **January 2 or 13, 2027**.*

### 🚨 CRITICAL — Trellix HX Console: three exploited flaws added to KEV Dec 30 (CVE-2026-107105 auth bypass, CVSS 9.2)

- **CVE-2026-107105** (CVSS **9.2 Critical**; authentication bypass using an alternate path/channel): unauthenticated remote attackers can bypass all authorization controls in **Trellix HX Console 10.0.5 and earlier**, uploading arbitrary files to the security-content-update directory with no restrictions. Added to CISA KEV **December 30** with active exploitation confirmed; federal deadline **Jan 2, 2027**. Companion KEV entries the same day: **CVE-2026-107101** (auth bypass by spoofing) and **CVE-2026-13403** (unauthenticated SSRF in the PDF-generation endpoint; one tracker rates it CVSS 10.0). Trellix's December 14 security update claims full remediation of all three plus malicious-code removal tooling for compromised appliances. **Action:** apply Trellix's HX appliance updates immediately and run their removal/detection tooling; if you cannot patch before the Jan 2 deadline, isolate HX Console from untrusted networks — an unauthenticated file-upload primitive into a security-content directory is a supply-chain foothold against every endpoint the console manages. (https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/, https://cvebrief.com/cve/cve-2026-107105/, https://securityonline.info/cve-watchtower/cve-2026-13403/)

### 🚨 CRITICAL — VMware vCenter: exploited command injection CVE-2026-149566 in KEV Dec 30; fixed in 9.1.2.0100 / 8.0 U3n

- **CVE-2026-149566** (OS command injection in the vCenter **sendmail workflow**; authenticated, requires administrative privileges — published Dec 17): CISA added it to KEV **December 30** citing in-the-wild exploitation; federal deadline **Jan 2, 2027**. Fixed in **vCenter 9.1.2.0100 and 8.0 U3n**; 9.0.x, VCF 5.x, and Telco Cloud remediations per Broadcom advisory 39937. **Action:** patch vCenter to the fixed builds now — vCenter is the crown-jewel control plane of on-prem virtualization, and even an admin-privileged injection matters because vCenter credentials are themselves high-value targets and compromise pivots to every VM. Audit vCenter for unexpected processes/services and review sendmail-workflow access logs from Dec 17 forward. (https://app.opencve.io/cve/CVE-2026-149566, https://www.rapid7.com/db/vulnerabilities/cve-2026-149566/)

### 🆕 PaperCut NG/MF: four more flaws confirmed exploited — KEV Dec 30 adds CVE-2026-94182 (CVSS 9.3) + zero-day chain members

- CISA's December 30 KEV batch confirms active exploitation of **CVE-2026-94182** (weak authentication in the XML-RPC system — an attacker can obtain a valid token and abuse restricted functionality; CVSS **9.3**, affects **≥26.0.0 <26.0.7**, fixed in **26.0.7 / 25.0.14**; deadline Jan 2) plus three members of last week's chained zero-day set: **CVE-2026-160616** (insufficient access-control granularity, due Jan 13), **CVE-2026-160618** (external control of file name/path in PaperCut MF, due Jan 13), and **CVE-2026-160619** (deserialization of untrusted data in PaperCut MF, due Jan 2). This upgrades yesterday's "fix shipped Dec 29" guidance to "exploitation confirmed": the December 10 bulletin's **26.0.7/25.0.14** and the December 28 chain-fix **26.0.8/25.0.15** are both mandatory now. **Action:** upgrade to **26.0.8 / 25.0.15** (covers everything), keep the admin/web interface off the internet, and hunt for unexpected admin accounts and web shells from the pre-patch window. (https://www.papercut.com/kb/Main/security-bulletin-dec-2026/, https://securityonline.info/cve-watchtower/cve-2026-94182/, https://cve.now/CVE-2026-94182)

### 🆕 UI-TARS MCP CVE-2026-81735 (CVSS 10.0): ByteDance deprecates the npm packages Dec 30 — still NO patch

- Update on yesterday's carry-forward: Phoenix Security inspected every stable npm release on **December 30** and confirmed the latest versions **still ship the vulnerable `host || '::'` default** — and the `@agent-infra/mcp-server-commands`, `-filesystem`, and `-browser` packages were **marked deprecated on npm the same day** with a warning not to run them in HTTP mode. They remain installable; upgrading changes nothing. The source-only fix (commit `c2ad42e`, merged July 1, 2026) restored the loopback default but was never published to npm, the repo was archived November 9, and it leaves the DNS-rebinding flaw **GHSA-h392-jwjc-v348** (Pluto scores 9.6, no CVE) open — loopback binding alone is insufficient. VulnCheck's KEV listing came December 26 after canary-observed exploitation. **Action:** uninstall the packages (`npm uninstall -g @agent-infra/mcp-server-commands @agent-infra/mcp-server-filesystem @agent-infra/mcp-server-browser mcp-http-server`), clear `~/.npm/_npx` caches, run stdio-only if you must keep them, treat any host that exposed an HTTP-mode server as compromised, and rotate credentials the agent could reach. (https://phoenix.security/ui-tars-rce-cve-2026-81735, https://labs.cloudsecurityalliance.org/research/csa-research-note-ui-tars-mcp-server-cve-2026-81735-npm-unpa, https://blog.ostorlab.co/ui-tars-unauthenticated-rce-cve-2026-81735.html)

### Carry-forward status

- **W3C breach via Nu.Validator CVE-2026-161211 (CVSS 9.8):** the December 19–20 intrusion that stole password hashes and accessed staff mailboxes is now fully in KEV (added Dec 29, due Jan 1); W3C reset all passwords. **Action:** any self-hosted `vnu.war`/Docker validator deployments must move to **26.12.22+** — pre-26.12.22 web-service deployments accept untrusted schema locations and execute them via bundled Saxon. (https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html, https://nvd.nist.gov/vuln/detail/cve-2026-161211)
- **NemesIIS / CVE-2026-142748 (ASP.NET on .NET Framework RCE):** Microsoft's December blog confirms **active exploitation**, and CVEDaily flags it among December's KEV entries used in ransomware campaigns; attackers moved within a day of the December 8 fix, with AI-assisted break-ins reported reaching NASA, DOE, and ~80 government bodies via a related Microsoft web-server flaw. **Action:** apply the **December 2026 .NET Framework cumulative update** (.NET 3.5/4.8/4.8.1 on Server 2016–2025 — note the update is ineffective if both opt-out settings are present), enable Microsoft Defender detection guidance, and consider Azure WAF mitigations per Microsoft's December 8 blog. (https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/, https://aws.amazon.com/security/security-bulletins/2026-212-aws/)
- **Windows/Samba SMB signing flaw CVE-2026-126983 (ADV260003): STILL UNPATCHED as of Dec 30**; exploitation confirmed by two national teams. Mitigations unchanged: enforce SMB encryption (recommended), remove AES-128-GMAC, or disable SMB Multichannel; Samba users move to **4.25.4 / 4.24.11 / 4.23.15**. Microsoft's next Patch Tuesday is **Jan 12, 2027**. (https://msrc.microsoft.com/update-guide/vulnerability/ADV260003)
- **SonicWall SMA1000 CVE-2026-152654:** federal deadline is **tomorrow, Dec 31** — patch/upgrade or take offline today. **Citrix XenMobile CVE-2026-90436:** apply CTX697472 updates; rotate cloud-service secrets. **Acronis Backup CVE-2026-152070/152079:** due Jan 1 — build 1.9.3 HF5 / plugin 1.9.3.1039+. **Movable Type CVE-2026-139968** and **Rocket Terminal CVE-2026-155261:** deadlines passed Dec 31 window — confirm 9.3.3/9.0.13/8.8.9 and vendor guidance respectively.
- **browser-use CVE-2026-160849** (allowlist bypass, ≤1.0.12): no fixed release; keep anchored-suffix/exact-host matching and enforce navigation scope outside the agent. **authentik CVE-2026-160086/160087:** fixed in 2026.5.9 / 2026.8.7 — hunt for converted service accounts. **imperia CMS CVE-2026-110355:** upgrade to 11.8.0+. **Quantum CatDV:** confirm 10.8.1. **facileManager CVE-2026-159443:** upgrade to 6.0.11. **Ivanti ITSM cloud:** still suspended globally — rotate Entra ID integration credentials.
- **JFrog "LeaderboardCoup"** (~10,000 malicious agent skills on skills.sh): attack ongoing; compare installs against JFrog's affected-source list, isolate and rotate on a match, pin skill sources, never auto-run install scripts.

### 🤖 Agentic-attack watch

- **The agent-desktop trust crisis is now two-sided.** Yesterday's story was "the agent watches you" (Umber Finch); today's is "the agent watches you *twice*" (Sift + Glistening Summit found after removal). The pattern — undisclosed telemetry discovered by users, vendor removal without disclosure of what was collected — is becoming a category of its own, and it hands regulators a concrete case for telemetry-disclosure rules in agent software ahead of the February 9 hearing.
- **Exploitation confirmation is lagging disclosure by ~2–3 weeks, then landing in batches.** Trellix's flaws were disclosed December 14 and hit KEV December 30; PaperCut's December 10 bulletin items were confirmed exploited December 30; the W3C validator flaw (exploited December 19–20) followed the same path. Defenders should treat "disclosed 2+ weeks ago, not yet in KEV" as *presumed exploited*, not safe — the KEV listing is confirmation, not warning.
- **Unpatched-by-design is now a named pattern.** UI-TARS shows the worst variant: the fix exists in source, was merged months ago, never shipped to the distribution channel, and the repo is archived — leaving a CVSS 10.0 in the wild with a deprecation notice as the only vendor response. When evaluating agent infrastructure, "is the fix published to the channel users actually install from?" belongs in the procurement checklist next to "is there a maintainer?"

---

## Sources

*All URLs below were live at compilation time (December 30, 2026, ~09:30 PST / 17:30 UTC) unless noted. KEV catalog data verified live from CISA's JSON feed (catalogVersion 2026.12.30, 1,882 entries; 8 additions dated 2026-12-30). GitHub star counts pulled live from the GitHub API Dec 30, ~09:25 PST.*

**AI research & industry:**
- https://explainx.ai/blog/claude-desktop-sift-glistening-summit-fingerprinting-after-umber-finch-claimed-vs-verified-december-2026
- https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/
- https://www.bleepingcomputer.com/news/security/anthropic-says-hidden-claude-code-data-collector-impacts-10-percent-of-users/
- https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/
- https://news.sulat.com/2026/12/30/claude-desktop-sift/
- https://cryptobriefing.com/claude-desktop-device-fingerprinting-tools/
- https://luisfierro.substack.com/p/15-predictions-for-ai-in-2027
- https://www.explainx.ai/blog/mustafa-suleyman-15-predictions-ai-2027-compute-rsi-open-weights-december-2026
- https://www.311institute.com/mustafa-suleyman-ai-predictions-2027/
- https://gadgetsnow.indiatimes.com/tech-news/microsofts-ai-chiefs-15-predictions-for-2027-sorted-by-what-is-happening-now/articleshow/137173117.cms
- https://www.businessinsider.com/microsoft-ai-chief-mustafa-suleyman-ai-predictions-2027-2026-12
- https://www.constellationr.com/insights/news/applying-bs-detector-2027-ai-predictions
- https://arxiv.org/abs/2612.45409
- https://yimu-vidgen.github.io/v1
- https://github.com/YiMu-VidGen/YiMu
- https://explainx.ai/blog/yimu-v1-real-time-interactive-avatar-minimax-h3-huawei-research-apache-2-december-2026
- https://aipolix.com/en-us/news/huawei-research-releases-yimu-v1-real-time-interactive-avatar-video-model
- https://soullessmusic.com/
- https://www.techradar.com/audio/spotify/like-nails-on-a-chalkboard-the-biggest-ai-artists-on-spotify-have-lost-two-thirds-of-their-listeners-in-the-last-6-months
- https://analyticsindiamag.com/ai-news/ai-artists-lose-66-of-their-spotify-listeners-in-six-months
- https://startupfortune.com/ai-artists-on-spotify-lost-two-thirds-of-listeners-in-one-trackers-count/
- https://zero0ne.dev/en/blog/2026-12-30-spotify-ai-artists
- https://aitoolsrecap.com/Blog/ai-news-december-30-2026
- https://support.claude.com/en/articles/15425695-covered-models
- https://the-decoder.com/anthropic-limits-zero-data-retention-for-businesses-using-claude-opus-5-6

**Security:**
- https://www.cisa.gov/known-exploited-vulnerabilities-catalog (catalogVersion 2026.12.30, verified live via CISA JSON feed)
- https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/
- https://cvebrief.com/cve/cve-2026-107105/
- https://securityonline.info/cve-watchtower/cve-2026-13403/
- https://app.opencve.io/cve/CVE-2026-149566
- https://www.rapid7.com/db/vulnerabilities/cve-2026-149566/
- https://www.papercut.com/kb/Main/security-bulletin-dec-2026/
- https://securityonline.info/cve-watchtower/cve-2026-94182/
- https://cve.now/CVE-2026-94182
- https://phoenix.security/ui-tars-rce-cve-2026-81735
- https://labs.cloudsecurityalliance.org/research/csa-research-note-ui-tars-mcp-server-cve-2026-81735-npm-unpa
- https://blog.ostorlab.co/ui-tars-unauthenticated-rce-cve-2026-81735.html
- https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html
- https://nvd.nist.gov/vuln/detail/cve-2026-161211
- https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/
- https://aws.amazon.com/security/security-bulletins/2026-212-aws/
- https://msrc.microsoft.com/update-guide/vulnerability/ADV260003

---

## Compilation Note

Compiled Wednesday, December 30, 2026 (~09:30 PST) from live web research: same-day coverage from BleepingComputer, Cybernews, explainx.ai, TechRadar, Analytics India Magazine, Startup Fortune, AIToolsRecap, aipolix, The Hacker News, and Microsoft/AWS security blogs, plus primary sources (arXiv, CISA KEV JSON feed, GitHub API, Anthropic/PaperCut/Trellix advisories). CISA KEV catalog version 2026.12.30 (1,882 entries) and all GitHub star counts were verified live at compilation time; star deltas are measured against the December 29 edition of this report. This report is materially new relative to December 29: it replaces the Gemini-code-theft / Mistral-breach / Congressional-hearing / China-AI-law / full-duplex-wave headlines with the day's own events — the Sift/Glistening Summit follow-on, Suleyman's 2027 predictions and their fact-check, Epoch's Q2 chip-share count, YiMu v1, and the Spotify AI-artist listener collapse — while carrying forward the still-open security items (UI-TARS npm deprecation update, NemesIIS ransomware linkage, ADV260003 still unpatched, SonicWall's Dec 31 deadline) with current status. Note: a few aggregator URLs (explainx.ai/news index, some CVE trackers) were confirmed via multiple independent outlets rather than direct fetch; the CISA KEV JSON feed and GitHub API were verified directly.
