# 🔬 Agentic AI & Generative AI Research Report — Wednesday, December 16, 2026

*Compiled Wednesday, December 16, 2026 (America/Los_Angeles) from a fresh research pass on December 15–16, 2026. Today's edition is led by **Google shipping Gemini Titanium, a frontier cybersecurity model distributed through a vetted "Fairwind Beacon" tier that found 100+ zero-days on critical internet systems in a 48-hour test (plus 140 previously unknown Chrome/Chromium vulns internally), priced at $6/$30 per million tokens and benchmarked at 92.2% pass@1 on SEC-Bench Pro**; **Physical Intelligence unveiling π1, an action-native robot foundation model that holds coherent action for ~7 minutes (~10× its predecessor) and transfers zero-shot to robot bodies it never trained on at >90% task progress — the same day Fortune reported developers using OpenAI's Skydive to drive robots in real time, igniting a "ChatGPT moment for robotics" debate**; **Anthropic's Institute publishing hard data on scaling agents: 43,000 internal Claude agents against 5,300 employees, week-plus work growing from 4% to ~70% of agent output March→October, and team-scaling factors of 0.38–0.91 showing agent teams buy speed, not proportionally more quality**; and **decision models going mainstream in one 48-hour stretch — Google's Gemini Decision 2 topping the Artificial Analysis Decision Index at 79 with 120–170ms latency, and NVIDIA's open 8B Nemotron 3.5 Decision at 18ms median per decision with cited enterprise results at CrowdStrike, Thoughtworks, and SAP**. Agentic commerce infrastructure also landed: Adobe's Commerce Business Agent (Dec 16) and Meta's Muse agent launching in India the same day. On the security side, CISA added the actively-exploited — now ransomware-linked — VMware vCenter auth bypass CVE-2026-123903 to the KEV catalog with a December 18 federal deadline after an AI-assisted attack stole SSO signing keys five days post-disclosure, and Oracle's December CSPU patched 797 vulnerabilities headlined by "Oracle24Shell" (CVE-2026-127507).*

*Figures below are as reported by the cited outlets and are not independently verified.*

---

## Top 5 Latest Advancements

### 1. Google Launches Gemini Titanium — a Frontier Cyber Model That Found 100+ Zero-Days in 48 Hours (Dec 16)

**What happened:** On December 16, Google announced **Gemini Titanium**, a frontier model for cyber defense released through a new access tier called **Fairwind Beacon**, described as "a new tier built for critical infrastructure defense and specialized security testing" (Google blog; aiweekly.co; VentureBeat; CNBC). In a 48-hour early test with five outside researchers and research groups, "what was going to be a routine testing session resulted in them discovering and reporting more than 100 zero-days on critical systems across the internet using Titanium." Google's internal usage numbers include **140 previously unknown Chrome/Chromium vulnerabilities**, a Wiz Red Agent run that found a critical cloud-access bypass in 15 minutes, and 99.05% binary reconstruction with Mandiant. Reported benchmarks: **92.2% pass@1 on SEC-Bench Pro** (vulnerability discovery), **63.5% on Chrome arbitrary-code-execution in ExploitBench PLUS**, **99.2% on SRE-Bench** reverse-engineering, and **0.0%/0.3% prompt-injection success rates** (single/multi-turn). Pricing is **$6 per million input tokens and $30 per million output**. Titanium rolls out to Fairwind Beacon partners via Google's API and the **CodeMender** agent, with planned expansion to Wiz Red Agent and other defensive agents; **eleven security vendors are testing it** (Armadin, Chainguard, CrowdStrike, Fortinet, Menlo Security, Palo Alto Networks, SentinelOne, Snowflake, Zscaler, Wiz, Mandiant Consulting). It is **not generally available**.

**Why it matters:** This is the first frontier-lab model productized specifically for security work at this capability level, and the 100-zero-days-in-two-days result shows AI-driven vulnerability discovery is already compressing attacker timelines — the Security section below documents an actor exploiting a vCenter flaw five days after disclosure, in an AI-assisted attack. Google's answer to the dual-use problem is structural: a vetted-access tier, near-zero measured prompt-injection success, and defensive-agent integrations only. Expect the same "score the options behind a vetted door" pattern to spread to other sensitive domains.

**Sources:**
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/
- https://aiweekly.co/alerts/google-debuts-gemini-titanium-cyber-model-on-fairwind-beacon
- https://venturebeat.com/security/google-gemini-titanium-cyber-defense-model/
- https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-model.html

---

### 2. Physical Intelligence Unveils π1 — a Robot Foundation Model That Stays Coherent for ~7 Minutes (Dec 16)

**What happened:** Physical Intelligence released **π1**, an "action-native" robot foundation model announced December 16 that learns language, reasoning, and physical skills together, so users can instruct a robot in plain English and the model reasons about the task and translates it into motor actions — including recovery when an initial attempt goes wrong (Fortune; pi.website; MLQ). π1 **maintains coherent action over roughly 7-minute task horizons — about 10× the ~39-second horizon of its π0.7 predecessor** — using an **8B-parameter** core understanding component with a mixture-of-transformers design (VL backbone + flow-matching action-generation expert + value expert for RL). In **zero-shot transfer to robot bodies never seen in training** (Dexmate Vega-1P, FANUC CRX-30iA), it completed **>90% of task progress versus 20–42% for π0.7**, and it scored **71.2 across 38 benchmarks**, near much larger frontier models (Gemini 4 Carbon 82.1, GPT-6.2 Astra 81.1). It is available as an **API beta to partners; no open weights**. The same day, Fortune reported that developers are already using OpenAI's **Skydive** (launched Monday) to control robots in real time: when Tutor Intelligence CEO Josh Gruenstein saw the announcement, his team had an AI agent build a robot-control web interface — and were trying it **20 minutes later**. MIT's Phillip Isola told Fortune that agents writing fast programs for frequent robot adjustments "happened this quickly" even to experts.

**Why it matters:** Long-horizon coherence and cross-embodiment transfer are the two bottlenecks for warehouse and manufacturing automation; π1's zero-shot transfer breaks the "retrain per robot" economics that has kept robot fleets proprietary. The Skydive-vs-π1 debate is the more interesting signal: general-purpose computer-use models are becoming a credible robotics prototyping layer, and the "ChatGPT moment for robotics" framing suggests the specialist/generalist boundary is dissolving faster than vendors planned.

**Sources:**
- https://fortune.com/2026/12/16/physical-intelligence-unveils-a-new-robot-brain-as-openais-skydive-fuels-talk-of-a-chatgpt-moment-for-robotics
- https://www.pi.website/research/pi1
- https://mlq.ai/news/physical-intelligence-pi1-robot-foundation-model/
- https://chipdispatch.com/news/physical-intelligence-pi1-7-minute-robot-tasks/

---

### 3. Anthropic: 43,000 Internal Claude Agents vs. 5,300 Employees — and Agent Teams Scale Sub-Linearly (Dec 15)

**What happened:** On December 15, the Anthropic Institute published **"Evidence from scaling agents,"** the first first-party data on how agent teams perform inside a frontier lab (anthropic.com; richard-brooks.com digest; The Next Web). Key figures: **43,000 agents run concurrently against 5,300 employees** (8:1, up from 30,000 in August); **work that would take a person a week or more grew from 4% to ~70% of agent output between March and October**; open-ended successful sessions went from 5% to 41%; **>99% of public messages are to/from agents**; agents author **>90% of merged changes to the main codebase**; and Claude led **26% of AI R&D work in August**. Team scaling factors across 14 tests on Claude Fable 5.2 landed between **0.38 and 0.91**, and a 100-agent team reached 95% of its final score **~10× faster** than a 10-agent team — speed, not proportionally more quality. The same day Anthropic put an **Auto model router into beta for Claude Enterprise**: admins can let Claude pick Haiku, Sonnet, or Opus 5.5 plus an effort level from each chat's first message; Anthropic says it was **roughly cost-neutral in testing**, with firms that defaulted to smaller models paying slightly more.

**Why it matters:** This is the clearest public evidence that the bottleneck has moved from model capability to **agent-team orchestration**: sub-linear team scaling means adding agents buys throughput and latency wins, not linear quality gains — which is precisely the problem decision models (item 4) and routing layers are meant to solve. The Auto router is the same pattern applied to model selection: effort and tier selection becoming model-managed rather than human-configured.

**Sources:**
- https://www.anthropic.com/institute/scaling-agents
- https://claude.com/resources/articles/auto-model-router
- https://richard-brooks.com/ai-news/2026-12-16.md
- https://www.thenextweb.com/news/anthropic-43000-claude-agents-5300-employees

---

### 4. Decision Models Go Mainstream: Gemini Decision 2 and NVIDIA's Open Nemotron 3.5 Decision (Dec 15)

**What happened:** Two decision-model releases in two days crystallized a new model category — small, fast models that **pick among options and return probabilities**, used as the routing/safety layer inside agent stacks (blog.google; NVIDIA developer blog; TechCrunch; Artificial Analysis). **Google's Gemini Decision 2** (API) **topped the Artificial Analysis Decision Index at 79** (tied for first, +13 over Decision 1's 66) with **120–170ms latency, 256K context, and $0.10/M input tokens with $0 output**; Google says it has handled **30B+ decisions since November** and powers YouTube's recommendation surfaces. **NVIDIA released Nemotron 3.5 Decision**, an **open 8B model** (8.49B, Ministral 3 dense backbone, 128K context, OpenMDW 1.1 license) with a **median 18ms per decision on an RTX PRO 6000** and an AA Decision Index of 66 — tied for first among open weights under 10B. Cited enterprise results: **CrowdStrike saw 15% accuracy gains at ~1/5 the compute**; Thoughtworks' banking safety-check pipeline ran **0.48s vs 14.2s per message**; **SAP processed 4,062 invoice decisions at 98.7% accuracy**. Decision models now account for **>20% of OpenRouter requests** (mid-September to late October).

**Why it matters:** Decision models move the expensive frontier call off the hot path: routine routing, gating, and safety checks run in milliseconds on small models, with low-confidence calls escalated to a large model or a human. With Anthropic's Auto router (item 3) shipping the same day, the "decision layer" is becoming the default architecture for agent fleets — and the open Nemotron release means teams can own that layer.

**Sources:**
- https://blog.google/products/gemini/gemini-decision-2/
- https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/
- https://techcrunch.com/2026/12/15/nvidia-nemotron-3-5-decision-open-model/
- https://artificialanalysis.ai/decision-index

---

### 5. Agentic Commerce Infrastructure Lands: Adobe's Commerce Business Agent and Meta's Muse in India (Dec 16)

**What happened:** On December 16, Adobe announced the **Adobe Commerce Business Agent** and related CX Enterprise innovations to help brands engage the rise of personal AI shopping agents (Adobe newsroom; Reuters). The agent **identifies and recognizes consumer shopping agents, extracts intent signals, and delivers tailored pricing and shopping experiences**, with optimization tools that track agent traffic, pinpoint website friction, and recommend fixes — plus platform-level privacy/governance extended to the agent. Adobe also committed to agentic commerce standards (**UCP and ACP**, building on its earlier **AP2** support) and the Personal Agent Protocol work with Sierra and Meta. The same day, **Meta launched its Muse AI agent in India** — its largest market — via **iOS and WhatsApp**, days after blocking rival general-purpose agents (including Instinct) from WhatsApp's business platform under a policy now drawing **antitrust scrutiny in the EU and Brazil** (Reuters via Yahoo Finance). Muse offers a **free tier plus paid plans at ₹1,599 (~$17.38) and ₹8,999 (~$97.82) per month**, with ~20 brand connectors at launch (Zomato, Swiggy, Blinkit, BigBasket, MakeMyTrip, BookMyShow, Paytm Travel, Urban Company, and others) and UPI-backed payments; Zuckerberg says Android follows soon.

**Why it matters:** Commerce is the first vertical where agent traffic is large enough to require its own infrastructure — recognition, intent extraction, pricing rules, and friction analytics. Adobe's move **legitimizes agent traffic instead of blocking it**, while Meta's India launch plus the WhatsApp exclusivity fight shows the consumer-agent channel is now a platform war with regulatory dimensions.

**Sources:**
- https://news.adobe.com/news/2026/12/adobe-unveils-new-tools
- https://www.reuters.com/business/adobe-launches-ai-agent-help-brands-sell-via-personal-shopping-agents-2026-12-16/
- https://finance.yahoo.com/news/meta-launches-muse-ai-agent-053501151.html
- https://business.adobe.com/blog/adobe-commerce-commits-to-agentic-commerce-standards

---

## New Use Cases

- **South Korea gives ~52 million citizens free AI agents on domestic models ("AI for All").** Launched December 15 via SK Telecom (**A.ll**), KT (**EeumCube**), and Kakao (**Dr. TalkTalk**), running on homegrown models — SK Telecom's A.X K2, Kakao's Kanana, LG AI Research's EXAONE — with foreign models allowed only when necessary. Citizens reach agents through **phone calls, texts, mobile apps, KakaoTalk, and TV** (deliberately reaching elderly and digitally underserved users); tasks include booking KTX tickets, checking benefit eligibility, issuing government certificates, and **making calls on the user's behalf**. The government will spend **₩250B (~$189M) next year** for unlimited free access through at least 2030, with a public testing program (accuracy, bias, safety) running through December 30. Caveat from the coverage: Artificial Analysis scores the underlying models at **8–11 on its intelligence index vs 65** for the top Anthropic model, despite the science minister's "nearly 90% of paid foreign services" claim (Fortune; Yonhap; Korea Times; Bloomberg).
- **Robot control from a general-purpose model.** Tutor Intelligence's team used OpenAI's Skydive to have an agent build a robot-control web interface in **20 minutes**, then drove a robot in real time — evidence that computer-use models are becoming a robotics prototyping layer even as dedicated models like π1 ship (Fortune).
- **Open-source coding agents with inspectable harnesses.** Sakana AI open-sourced **Sakana Code** (Apache 2.0: core engine + CLI, three permission tiers from read-only to full access, replaceable control loop/tools/middleware) paired with **Fugu Max v2**, a paid orchestration model that routes work across models and reroutes after failures. At the highest effort setting it averaged **75.4% across five benchmarks at ~$0.57 per task**, with Fugu Max v2 priced at **$1/$4.50 per million input/output tokens ($0.10 cached)** — a customizable alternative to Claude Code/Codex harnesses (sakana.ai; aiweekly.co; superpowerdaily.com).
- **EU algorithmic-management rules for AI-managed workforces.** The European Commission proposed a **Quality Jobs Act** that would bar dismissals decided solely by an algorithm and give workers a right to explanation and human review; the European Parliament separately approved **jail terms (up to 2 years)** for building/adapting/sharing AI that produces child abuse images, with member states given 3 years to transpose. Both matter for anyone deploying agent workforces or image models in Europe (European Commission; Le Monde).
- **Autonomous security testing as a product category.** Google's Titanium + CodeMender rollout, Wiz Red Agent's **15-minute critical cloud-access-bypass find**, and the fast-rising open-source **Decepticon** agent (below) all point to autonomous pentesting/red-teaming becoming a standard enterprise control rather than a research demo (aiweekly.co; gitstock.ai).

---

## Top Rated GitHub Projects Leveraging Agentic/Gen AI

*Star counts and daily gains from GitHub trending trackers as of December 15–16, 2026; stars measure attention, not quality or fitness for use. This edition rotates to repos surfacing in the Dec 15–16 trending cycle; yesterday's list (stitch-skills, ARTEX, last30days-skill, orca, gstack, sculta, langchain, ComfyUI) remains the reference for the prior day.*

- **BitterSecurity/Decepticon** — ~15–17k stars, **+1,689/day** (one of GitHub's fastest risers this week; gitstock.ai trending). An **autonomous AI hacking agent** that plans and executes multi-step security tests against authorized targets, reporting **98.08% on the XBOW benchmark**, with a self-hosted web workspace and a Rust rewrite in progress. The poster child for the agentic-security trend above — and a reminder that the same capability is a threat (see Security Watch). — https://github.com/BitterSecurity/Decepticon
- **heygen-com/hyperframes** — ~106k stars, **+3,188/day** (gitstock.ai). HeyGen's framework for **compositing video from HTML** — agents generate and render motion graphics programmatically instead of through a GUI editor. — https://github.com/heygen-com/hyperframes
- **NousResearch/hermes-agent** — ~273k stars, +671/day (gitstock.ai). Nous Research's agent framework — tool use, persistent memory, and multi-channel operation; the backbone of this report's own automation. — https://github.com/NousResearch/hermes-agent
- **codesignal/t3code** — ~101k stars, **+8.2k/week** (gitstock.ai). CodeSignal's open coding-agent harness; grew fast on the back of the open-agent wave (Sakana Code, free-claude-code). — https://github.com/codesignal/t3code
- **wrong-nebula/sculta** — ~27k stars, **+1,876/day** (gitstock.ai). A **self-hosted runtime for AI agents** with a ~1.2MB pure-Rust 3D modeling engine — agents that design and inspect geometry locally. — https://github.com/wrong-nebula/sculta
- **mkreyman/context-mode** — ~41k stars, +970/day (gitstock.ai). MCP plugin that **compresses tool output for coding agents** — directly addresses the context-window tax that agent teams (item 3) make expensive. — https://github.com/mkreyman/context-mode
- **stablyai/orca** — ~186k stars, +3.1k/day (gitstock.ai). An **agent development environment** for running parallel coding agents with review gates. — https://github.com/stablyai/orca
- **Ziyao520/Kronos** — ~49k stars, +321/day (gitstock.ai). **Foundation model for financial candlesticks** — agentic trading research continues to cluster here. — https://github.com/Ziyao520/Kronos

---

## Security & Remediation Watch

*Secondary section — appended after the main AI research; it does not displace or reduce the report above. Coverage window: disclosures and confirmations from December 15–16, 2026, prioritizing severe items affecting widely-deployed systems.*

### 🚨 NEW (Dec 15–16) — VMware vCenter CVE-2026-123903 (CVSS 9.8, CISA KEV): AI-assisted attack stole SSO signing keys; now exploited in ransomware campaigns

CISA added **CVE-2026-123903** to the Known Exploited Vulnerabilities catalog on **December 15** with a federal remediation deadline of **December 18** (SecurityWeek; BleepingComputer; Stackurity; CyberSecurityNews). It is an **authentication bypass (CWE-287) in the vmdir SSO directory service**: an unauthenticated network attacker can skip authentication and perform privileged directory operations. Broadcom patched November 24 in vCenter **9.1.2, 9.0.2.0300, and 8.0 U3m** (VMware Cloud Foundation → 5.2.5; Telco Cloud Platform → KB463501); **no workaround exists** — restrict management-network exposure while patching. Hive Pro documented an **AI-assisted attack five days after disclosure**: the actor cloned the public PoC on a rented VPS, stripped its safety checks and rollback, and on November 29 hit an unpatched, web-accessible vCenter appliance in Japan — planting a rogue **"svcmon" administrator account** and, **within 69 seconds of first exploitation, dumping 1,500+ SSO directory entries** plus the **Kerberos master key and STS SAML signing private key** (usable to forge SAML tokens for any user) and SRP password verifiers for 28 accounts. BleepingComputer reports (December 16) that **ransomware gangs are now exploiting the flaw**. This is the second critical vmdir auth bypass this year after **CVE-2026-123890** (exploited as a zero-day by a suspected Chinese actor). **Remediation:** patch to the fixed releases; hunt for rogue admin accounts and privileged-group changes (the svcmon account persists even after patching); **rotate SSO/SAML/Kerberos secrets and all credentials** if compromise is suspected; preserve vCenter and identity logs and open an IR investigation rather than closing on patch alone.

### 🚨 NEW (Dec 15) — ONLYOFFICE Workspace CVE-2026-142119 (CVSS 9.8, CISA KEV): zero-day since early October

Added to KEV the same day as the vCenter flaw, with the same **December 18** federal deadline. Reported **exploited as a zero-day since early October** (daily.dev/BleepingComputer summary). **Remediation:** upgrade to **12.9.0** or later immediately.

### 🚨 NEW (Dec 16) — Oracle December CSPU: 797 fixes headlined by "Oracle24Shell" CVE-2026-127507 (CVSS 9.8)

Oracle's December 2026 Critical Security Patch Update patches **797 vulnerabilities** across its stack; the headline item is **CVE-2026-127507**, a **critical integer underflow in XML DB (XDB) Authorization-header parsing in Oracle Database**, remotely exploitable (SecurityWeek; Tenable FAQ, December 16). **Remediation:** apply the December CSPU to all Oracle Database instances; prioritize internet-facing XDB endpoints.

### 🚨 NEW (Dec 16) — Google Chrome CVE-2026-153285: use-after-free in Navigation, raised to CRITICAL (9.6) the day the fix shipped

Affects **Chrome before 159.0.8154.107**; remote code execution outside the sandbox is possible (SecurityOnline CVE Watchtower; Rapid7; Chrome Releases blog). No exploitation confirmed yet, but the CVSS was raised from 0.0 to **9.6/CRITICAL on December 16** the same day the stable-channel update shipped. A sibling issue, **CVE-2026-153284** (use-after-free in SiteIsolation, same fix version), is also documented in NVD. **Remediation:** update Chrome to **159.0.8154.107 or later** now.

### ⚠️ Carried forward — Microsoft IIS/.NET "NemesIIS" CVE-2026-142748: still the most-widely exploited flaw of the cycle

The NYDFS alert (December 10) documents **widespread exploitation of unauthenticated RCE against IIS servers running ASP.NET**; entities are urged to patch per Microsoft's update guide, **rotate ASP.NET machine keys and credentials**, and treat WAFs as limited mitigation only (DFS; ESET Autohunt coverage from yesterday's report). Unpatched, internet-facing IIS/ASP.NET systems should be isolated and treated as potentially compromised.

### ⚠️ Carried forward — Azure API Management CVE-2026-139934 (9.8) and Exchange Server CVE-2026-145693 (9.3), actively exploited

CSA Singapore (December 9): APIM — crafted requests enable administrative operations including secrets management; **Microsoft remediated at platform level** (verify). Exchange 2016/2019/Subscription Edition — spoofing to read/send mail as users; **mitigation only until a permanent update ships**; rotate exposed credentials (CSA Singapore al-2026-178).

### ⚠️ AI-tooling watch — Vite supply-chain flaw still being used to steal AI-vendor credentials

**CVE-2026-140097** (9.1, KEV since December 11) is being exploited to harvest **Claude/Codex credential files and OpenAI/Anthropic/Gemini API keys** from 700+ IPs (yesterday's report; KEV trackers). If you run Vite-based dev infrastructure, patch and **rotate any AI API keys stored in CI or dev environments**.

---

## Sources

*All URLs below were live at compilation time (December 16, 2026, ~09:00 PST) unless noted.*

**AI research & releases:**
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/
- https://aiweekly.co/alerts/google-debuts-gemini-titanium-cyber-model-on-fairwind-beacon
- https://venturebeat.com/security/google-gemini-titanium-cyber-defense-model/
- https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-model.html
- https://fortune.com/2026/12/16/physical-intelligence-unveils-a-new-robot-brain-as-openais-skydive-fuels-talk-of-a-chatgpt-moment-for-robotics
- https://www.pi.website/research/pi1
- https://mlq.ai/news/physical-intelligence-pi1-robot-foundation-model/
- https://chipdispatch.com/news/physical-intelligence-pi1-7-minute-robot-tasks/
- https://www.anthropic.com/institute/scaling-agents
- https://claude.com/resources/articles/auto-model-router
- https://www.thenextweb.com/news/anthropic-43000-claude-agents-5300-employees
- https://richard-brooks.com/ai-news/2026-12-16.md
- https://blog.google/products/gemini/gemini-decision-2/
- https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/
- https://techcrunch.com/2026/12/15/nvidia-nemotron-3-5-decision-open-model/
- https://artificialanalysis.ai/decision-index
- https://news.adobe.com/news/2026/12/adobe-unveils-new-tools
- https://www.reuters.com/business/adobe-launches-ai-agent-help-brands-sell-via-personal-shopping-agents-2026-12-16/
- https://business.adobe.com/blog/adobe-commerce-commits-to-agentic-commerce-standards
- https://finance.yahoo.com/news/meta-launches-muse-ai-agent-053501151.html
- https://fortune.com/2026/12/16/south-korea-free-ai-agents-homegrown-models
- https://en.yna.co.kr/view/AEN20261215001300320
- http://www.koreatimes.co.kr/business/tech-science/20261214/cover-story-korea-debuts-state-backed-ai-agents-for-free-public-use
- https://www.bloomberg.com/news/articles/2026-12-14/south-korea-to-offer-ai-agent-access-via-text-calls-and-apps
- https://sakana.ai/sakana-code-release/
- https://aiweekly.co/alerts/sakana-ai-ships-sakana-code-coding-agent-for-fugu-max
- https://superpowerdaily.com/posts/sakana-ai-releases-an-open-coding-agent-paired-with-automatic-model-routing
- https://ec.europa.eu/commission/presscorner/detail/en/ip_26_2807
- https://www.lemonde.fr/en/international/article/2026/12/15/eu-toughens-laws-to-jail-designers-of-ai-that-produces-child-sex-abuse-content_6804423_4.html

**Security:**
- https://www.securityweek.com/critical-vmware-vcenter-flaw-exploited-in-ai-assisted-attack/
- https://www.bleepingcomputer.com/news/security/cisa-vmware-auth-bypass-flaw-now-exploited-in-ransomware-attacks/
- https://stackurity.ai/blog/vmware-vcenter-cve-2026-123903-exploited-directory-auth-bypass/
- https://cybersecuritynews.com/vmware-vcenter-vulnerability-cve-2026-123903/
- https://daily.dev/posts/cisa-warns-of-critical-vmware-vcenter-server-flaw-exploited-in-attacks-wukwp6omt
- https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- https://www.securityweek.com/oracle-patches-797-vulnerabilities-with-december-2026-cspu/
- https://www.tenable.com/blog/oracle24shell-cve-2026-127507-frequently-asked-questions-about-remote-code-execution
- https://securityonline.info/cve-watchtower/cve-2026-153285/
- https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_0515809033.html
- https://www.rapid7.com/db/vulnerabilities/cve-2026-153285/
- https://nvd.nist.gov/vuln/detail/CVE-2026-153284
- https://www.dfs.ny.gov/industry_guidance/industry_letters/il20261210-Critical-Vulnerability-MS-Framework
- https://www.csa.gov.sg/alerts-and-advisories/alerts/al-2026-178

**Trending/GitHub trackers:**
- https://gitstock.ai/trending
- https://github.com/trending

---

## Compilation Note

This report was compiled on Wednesday, December 16, 2026 (America/Los_Angeles) from a fresh online research pass, prioritizing items disclosed or confirmed on December 15–16 and rotating the GitHub-projects section to the Dec 15–16 trending cycle to avoid repetition from the December 15 edition. Benchmark figures, star counts, latency measurements, pricing, and exploit telemetry are as reported by the cited outlets and were not independently verified; Gemini Titanium benchmarks and internal Chrome-vuln counts are Google's own, π1 results are Physical Intelligence's (API beta, not independently reproducible), and the Anthropic scaling figures are self-reported. The Korea "AI for All" capability claims come from the operators' own evaluations; the Artificial Analysis index gap (8–11 vs 65) is noted as a counterpoint. Security guidance reflects vendor advisories, CISA KEV catalog entries, and national-CERT alerts as of compilation; verify current patch status before acting.
