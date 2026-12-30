# 🔬 Agentic AI & Generative AI Research Report — Tuesday, December 29, 2026

*The year's most consequential AI security disclosure landed on New Year's Eve week's final day: **Google confirmed that an attacker stole copies of code from two Gemini 4 models** — Gemini 4 Hydrogen and Carbon — in a Christmas Day–25 intrusion into a standalone cloud testing environment, disclosed via an SEC Form 8-K and a blog post by VP of Security Engineering Heather Adkins and Google Cloud CISO Chris Betz. Reuters called it the first known theft of frontier-model code. It was the headliner of a day that also brought **Mistral's disclosure that an intruder accessed Vibe coding sandboxes** (source code, uploaded files, session histories — the third AI-coding-tool security story in two weeks), **House Energy & Commerce's February 9, 2027 hearing with five frontier-AI CEOs** (Amodei, Pichai, Zuckerberg, Altman, Musk — announced by incoming chair Frank Pallone), and **China's first comprehensive AI law** — an 81-article, six-chapter draft that went to the NPC Standing Committee for first reading on December 28 with tiered regulation, special "key AI" rules, and legal liability for safety failures. On the open-weights side, the full-duplex wave arrived in one day: **OpenBMB's MiniCPM-o 5.5** (35B-A3B, Apache 2.0, "first native full-duplex omni-modal agent model"), **Ant Group's LLaDA3.0-Live** speech model, and **Sand.ai's MAGI-2** audio-video generator — while **Tencent's Hypa** showed unchanged coding agents (Codex, Claude Code) driving robot arms through five commands. In security: **PaperCut's long-promised fix shipped today** (seven CVEs, two critical), a **CVSS 10.0 UI-TARS MCP flaw is being actively exploited with no npm patch**, and **CISA ended its holiday pause** with seven new KEV entries — including the SonicWall SMA1000 auth bypass with a December 31 federal deadline.*

---

## Top 5 Latest Advancements

### 1. Google Confirms Attackers Stole Code From Two Gemini 4 Models — the First Known Frontier-Model Code Theft (disclosed Dec 29)

**What happened:** Google disclosed — in a blog post by Heather Adkins (VP, Security Engineering) and Chris Betz (CISO, Google Cloud) plus an **SEC Form 8-K filed December 29** — that on **December 24 and 25, 2026**, an attacker exploited "a vulnerability involving an employee credential" to breach a **standalone cloud testing environment** hosting Gemini models and obtain **copies of code from two widely available models: Gemini 4 Hydrogen and Gemini 4 Carbon** (both released in November). Google's security teams blocked the attacker's access; the company reports **no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data**, and no indication the perpetrator reached other models — "including our unreleased, next-generation offerings." It is working with law enforcement. More broadly, Google says it has seen **"a number of attempts to access, distill, or exfiltrate code of AI models from Google and other AI companies,"** countered with automated detection, anti-distillation sampling, rapid account enforcement, and its Secure AI Framework (SAIF). Reuters framed it as the first known case of frontier-model code being stolen; the story was carried by 12+ outlets including the NYT, BleepingComputer, The Hacker News, and CyberScoop.

**Why it matters:** Model weights have been exfiltrated before; *source code* — the training-infra and serving implementation behind frontier models — is a different asset class, and its theft gives adversaries a map of how a lab actually builds and ships models. The disclosure path matters too: a public blog post plus an SEC filing within days, with explicit scope statements (what was and wasn't touched), is the template Google will be judged against next time. For the industry, Google's admission of *multiple* distillation/exfiltration campaigns against "Google and other AI companies" confirms what labs have hinted at for a year: IP theft against frontier AI is now a sustained, organized adversary activity, not a curiosity. Expect enterprise AI buyers to start asking vendors the same question Google just answered publicly — where does model code live, and what happens if a credential falls?

**Sources:**
- https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
- https://www.reuters.com/technology/google-says-attacker-stole-code-two-gemini-ai-models-testing-environment-breach-2026-12-29/
- https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/
- https://cyberscoop.com/google-sec-disclosure-gemini-4-carbon-hydrogen-code-theft-breach/
- https://www.nytimes.com/2026/12/29/technology/google-attacker-stole-code-ai-models.html

### 2. Mistral Discloses Breach of Vibe Coding Sandboxes — Third AI-Coding-Tool Security Story in Two Weeks (notified Dec 24)

**What happened:** Mistral AI told customers an unidentified attacker accessed a **"limited number" of cloud sandboxes behind its Vibe coding and productivity tools** — specifically sandboxes **created on November 3 and 4, 2026** that were active during the attack. Mistral says exposed data may include **source code cloned from GitHub repositories, uploaded files, Vibe session content and histories, and any credentials or secrets present in the environment**; it cannot confirm exactly what was copied. The company contained the access within hours, decommissioned the affected sandboxes, and began notifying users on **December 24**, instructing them to **revoke or rotate any credentials stored in those environments**. Data sent to Vibe after November 4 was not exposed, per Mistral. The Cloud Security Alliance published a research note the same day (Dec 29) analyzing the incident. This is the third AI-coding-tool security story in two weeks, after the Bolt.new chat-history breach and a run of Cursor vulnerabilities.

**Why it matters:** The pattern across Bolt.new, Cursor, and now Mistral Vibe is consistent: cloud coding agents hold *everything* — repos, files, session logs, and whatever secrets developers pasted in — and the vendor's sandbox boundary is the only thing between an attacker and a customer's entire codebase. The CSA note frames it as the moment "the coding agent holds your keys" became a board-level risk. For teams: treat every cloud coding agent as a secrets-bearing system — short-lived tokens only, no long-lived credentials in sandboxes, and a rotation runbook ready for the day a vendor reports an incident. Mistral's notification (specific window, specific remediation, honest uncertainty about what was copied) is better than most breach comms — but the fact that a November intrusion was only disclosed in late December is the part defenders should sit with.

**Sources:**
- https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html
- https://www.securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users/
- https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/
- https://labs.cloudsecurityalliance.org/research/csa-research-note-mistral-vibe-sandbox-intrusion-20261229-cs/

### 3. Five Frontier-AI CEOs Called to Testify Before Congress on February 9, 2027 (announced Dec 29)

**What happened:** Rep. Frank Pallone (D-NJ), incoming chairman of the House Energy and Commerce Committee, announced on December 29 that the committee will hold a hearing with the CEOs of America's frontier AI companies on **February 9, 2027**: **Dario Amodei (Anthropic), Sundar Pichai (Google/Alphabet), Mark Zuckerberg (Meta), Sam Altman (OpenAI), and Elon Musk (SpaceX)** — reportedly the first time all five will appear together. Pallone: "Congress has a responsibility to establish governing rules for AI, and I'm hopeful these companies will be a productive part of that process," adding that "the American people want Congress to establish rules of the road for AI, and we are ready to deliver strong, enforceable guardrails." The hearing is among the first major tests of Democratic majorities in both chambers; on December 14, Pallone and outgoing Republican chair Brett Guthrie issued a rare joint statement saying the committee is "ready to act on AI" with "common-sense, enforceable guardrails" next year and does not need a new AI committee. Sen. Bernie Sanders followed the announcement with a letter to the same CEOs (plus Microsoft's Satya Nadella) urging them to report AI safety incidents within 48 hours. Context: polls show increasingly negative American views of the AI industry, and AI/data centers were a central issue in November's election.

**Why it matters:** A joint CEO appearance is the rarest object in Washington — these five have every incentive to avoid sharing a witness table — so the hearing itself is the story, independent of any bill it spawns. The two-party chairmanship interest (Pallone + Guthrie) suggests AI regulation has genuine bipartisan runway in the 120th Congress, and the witnesses' prior positions differ sharply (Amodei and Altman have both called for stronger regulation; Musk has litigated against state rules). Whatever comes out of February 9 will be measured against the chip-export law that takes effect January 1 and China's draft AI law tabled the same week — the three biggest AI governance tracks of 2026 all converging on the same quarter.

**Sources:**
- https://democrats-energycommerce.house.gov/media/press-releases/pallone-announces-february-9-hearing-ai-ceos
- https://www.cnbc.com/2026/12/29/house-democrats-ai-hearing-musk-altman-zuckerberg.html
- https://time.com/article/2026/12/29/democrats-set-blockbuster-hearing-with-musk-altman-amodei-zuckerberg-testifying
- https://stockanalysis.com/news/house-hearing-ai-ceos-amodei-altman-musk-february

### 4. China Tables Its First Comprehensive AI Law: 81 Articles, Tiered Regulation, Liability for Safety Failures (first reading Dec 28)

**What happened:** China's draft **Artificial Intelligence Law** went to the Standing Committee of the National People's Congress for **first reading on December 28** at the 26th session of the 14th NPC Standing Committee (running through December 31). The draft has **six chapters and 81 articles** and is designed as foundational, comprehensive legislation covering AI development, governance, and international cooperation. Key elements per Xinhua's summary: a **national coordination mechanism** for the sector; **tiered and classified regulation** ("a harmless app" vs. high-risk systems get different treatment); special governance rules for **"key AI"** (guanjian — also translatable as "critical," a term the public summary does not define); **legal liability for developers and operators** that fail safety duties, cause safety risks or serious harm, or endanger AI security itself; safety controls across the **full life cycle** of AI systems; and a push for "fair and inclusive global AI governance rules." The **full text has not been published** — no fines, thresholds, or effective date are public — and bills normally require three readings plus a public-comment period, so adoption is months away (NPC Observer projects passage around end of 2027). It replaces a patchwork of departmental rules (2023 generative-AI interim measures, 2025 labeling requirements, algorithm and deepfake rules). The same week, **four US states bring AI rules into force January 1** — Illinois requires independent auditors for large-advanced-model developers, California bans sales of chatbot toys for four years — and Turkey's competition authority ordered Google to let news publishers set AI-use preferences without losing search visibility.

**Why it matters:** This is the structural difference between the EU and Chinese approaches: China fuses an **industrial plan and a safety regime in one text** — state coordination and R&D support sit in the same law as liability clauses. The undefined "key AI" category is the largest unknown and will decide whether frontier labs get lighter or heavier treatment; whether open-weight models (which Chinese labs release freely) get exemptions is the question every Chinese lab is watching. For multinationals, the practical timeline is long (three readings, comment period, no date), but the direction is fixed: AI is moving from fragmented policy to systematic law in both Washington's states and Beijing simultaneously, while the US federal government still has no general act — and now a February 9 hearing to define that debate.

**Sources:**
- http://english.news.cn/20261228/4bca4c36ca1e419ea215b8d95c5b98c7/c.html
- https://global.chinadaily.com.cn/a/202612/28/WS6b327c70e4b03ebf851a4d8f.html
- https://technology.org/2026/12/29/china-draft-ai-law-first-reading-81-articles-tiered-rules-liability
- https://thelatentdaily.com/news/china-draft-ai-law-first-reading-81-articles

### 5. The Full-Duplex Wave Lands in One Day: MiniCPM-o 5.5, LLaDA3.0-Live, and MAGI-2 Go Open (Dec 28–29)

**What happened:** Three open releases in ~36 hours pushed the omni-modal/full-duplex category forward at once. **OpenBMB open-sourced MiniCPM-o 5.5** (weights on Hugging Face and ModelScope in BF16, GGUF, GPTQ, AWQ under **Apache 2.0**) — a **35B-A3B MoE** model it calls the **world's first native full-duplex omni-modal agent model**: it keeps perceiving live audio and video and talking while it reasons and runs tools, with native full-duplex function calling (Omni-Flow extended into OmniAgent) and real-time interaction designed for mobile devices. **Ant Group's inclusionAI released LLaDA3.0-Live** — an open **full-duplex speech-to-speech model for Chinese and English** that listens while it speaks, pauses when interrupted, and lets users change an agent's instructions mid-sentence; weights went live December 29. **Sand.ai open-sourced MAGI-2's base model** — a **482B-total-parameter (~27B active) audio-video generation model** that produces video and sound together from text, first-frame images, or reference images/videos/audio. Separately, **Tencent Hunyuan unveiled Hypa** (Dec 28): a framework wiring **unchanged coding agents — Codex, Claude Code — to robot arms through five tools**, with post-trained **Hy4-Hypa** (300K general + 100K robot trajectories) averaging **64.7% simulation success** — roughly double the baseline — while cutting token consumption 66%; success is judged only from camera views, and Tencent's own AutoRoboTask generates the training tasks. Also in the day's release stream: **Moonshot's Kimi K3.2 Flash** hit its developer API at **$0.30/M input, $1.20/M output** with 1M context and image+video input, and **Speridlabs released Mundus Dev**, an open-weight 3D world model (text/1–4 photos/360° panorama → explorable Gaussian-splat scene) that runs on a single 24 GB GPU.

**Why it matters:** Read together, these are one story: **agents are growing ears, mouths, eyes, and hands — and the open-weights community is shipping it first.** MiniCPM-o 5.5's 3B active parameters mean full-duplex voice+vision+tool-use agents can run on phones; LLaDA3.0-Live makes interruption-native speech an open capability; MAGI-2 puts joint audio-video generation at 27B active; Hypa demonstrates that the *same* coding-agent harnesses enterprises already run can drive physical robots with no new software stack — a direct answer to "do we need to build robot software from scratch?" (Tencent's numbers are self-reported and code/independent verification are pending, but the architecture claim — five commands, camera-only success judging — is the reusable insight.) And Kimi's pricing ($0.30/M input) resets the floor for what it costs to run a long-context agent all day.

**Sources:**
- https://github.com/OpenBMB/MiniCPM-o
- https://huggingface.co/openbmb/MiniCPM-o-5_5
- https://huggingface.co/inclusionAI/LLaDA3.0-Live
- https://hy.tencent.ai/research/hypa
- https://www.tao.media/tencent-hunyuan-connects-coding-agents-to-robots-with-hypa/
- https://aisidaily.com/daily/ai-daily-2026-12-29/
- https://superobserver.ai/digest/digest-2026-12-29/

---

## New Use Cases

- **Codex builds and live-previews iPhone apps with no Xcode.** OpenAI's Codex can now build iPhone and iPad apps in the cloud and show a **live, clickable preview next to the chat** from a computer or phone — no Apple developer tools installed, included in ChatGPT Plus/Pro/Business. Shipping to the App Store still requires Apple's review and developer account, but the prototype-to-preview loop now works entirely from a phone. Pressure lands on app builders like Lovable, Replit, and Bolt. (https://superobserver.ai/digest/digest-2026-12-29/, https://aisidaily.com/daily/ai-daily-2026-12-29/)
- **Robot arms as a coding-agent tool.** Tencent's Hypa gives Codex/Claude Code-class agents access to robot observations, state, and motion commands through five interfaces — businesses can now trial physical-world automation with agent infrastructure they already operate and secure, rather than a parallel robot-software stack. (https://hy.tencent.ai/research/hypa)
- **Google Antigravity goes remote-first: fork conversations on the web, sync plugins, run MCP Apps.** Four updates landed December 29: forking remote conversations on the web, interactive **MCP Apps in remote web chats**, plugin sync between desktop and web, and an enhanced desktop file viewer — the agent workspace following the engineer across devices instead of living on one machine. (https://superobserver.ai/digest/digest-2026-12-29/)
- **Humanoids work beside people without fences — Korea publishes the first safety guide.** South Korea's labor and industry ministries published the country's (and reportedly the first national) **humanoid robot safety guide** on December 29: voluntary rules for fenceless human-robot collaboration on factory floors. No international standard exists yet (one is not expected until 2028), making Korea's document an early template — though a metalworkers' union notes it leaves verification to companies. (https://superobserver.ai/digest/digest-2026-12-29/, https://www.aiaffairs.com/audio/2026-12-29/)
- **Benchmark reality check: Senior SWE-bench shows hints buy correctness, not quality.** The Senior SWE-bench benchmark (published at ICLR 2027) strips SWE-bench's ideal conditions — terse task descriptions, no file/function names — and tested 46 configurations of 18 models: **Claude Opus 5 led functional correctness at 60.7%, but when code quality and project conventions count, its score falls to 34.6%** and Claude Fable 5 leads (54.1% correct, 64.0% quality, $3.80/task in output tokens). Adding design/diagnosis hints raised correctness **24.6 points** but quality only **2.3** — a quantified version of the gap between "passes tests" and "ships code." (https://www.my2cents.ai/news/2026-12-29/)
- **China's agent market consolidates into existing software.** Baidu is closing its standalone AgentBuilder platform December 31 (agents stop working; users migrate data), Tencent shut Yuanqi in November, and Alibaba/ByteDance are folding agent features into cloud and office suites — Chinese labs report poor standalone-agent retention and prefer agents embedded in systems businesses already run. A counter-signal to the US standalone-agent startup wave. (https://www.aiaffairs.com/audio/2026-12-29/)
- **AI-driven vulnerability discovery is now a labor-market story.** TechCrunch reports rising AI-driven vulnerability discovery could create security jobs in 2027, as **Epoch AI counts nearly 19,000 flaws disclosed this month against about 5,400 a year earlier** — triage capacity, not discovery, is the new bottleneck. (https://www.my2cents.ai/news/2026-12-29/)

---

## Top Rated GitHub Projects Leveraging Agentic/Gen AI

*Star counts pulled live from the GitHub API on December 29, 2026 evening PST (Dec 30, ~03:25 UTC); stars measure attention, not quality or fitness for use.*

**Established leaders (deltas vs. the December 28 edition):**

- **mattpocock/skills** — **361,032 stars** (+1,813). "Skills for Real Engineers. Straight from my .agents directory." Still the reference .agents pattern. — https://github.com/mattpocock/skills
- **affaan-m/ECC** — **331,798 stars** (+932). The agent harness performance optimization system (skills, instincts, memory, security). — https://github.com/affaan-m/ECC
- **NousResearch/hermes-agent** — **277,598 stars** (+706). The agent that grows with you. — https://github.com/NousResearch/hermes-agent
- **stablyai/orca** — **223,509 stars** (+3,932 — fastest big-repo climber, pace accelerating for a second day). Fleet-of-coding-bots orchestrator. — https://github.com/stablyai/orca
- **nextlevelbuilder/ui-ux-pro-max-skill** — **175,896 stars** (+1,338). The design-intelligence skill for professional UI/UX. — https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- **garrytan/gstack** — **146,435 stars** (+249). "Ship agent-written code you can trust": review, QA, and destructive-command guardrails for coding-agent fleets. — https://github.com/garrytan/gstack
- **debpalash/VoiceStudio** — **137,858 stars** (+818). Fully-local ElevenLabs alternative; voice cloning/design/dubbing in 646 languages. — https://github.com/debpalash/VoiceStudio
- **Leonxlnx/taste-skill** — **135,077 stars** (+560). Art-direction skills giving coding agents taste. — https://github.com/Leonxlnx/taste-skill
- **earendil-works/pi** — **130,540 stars** (+346). AI agent toolkit: unified LLM API, agent loop, TUI, and coding-agent CLI. — https://github.com/earendil-works/pi
- **paperclipai/paperclip** — **125,335 stars** (+368). Open-source app for managing agents at work — dashboards, approvals, and audit for agent fleets. — https://github.com/paperclipai/paperclip
- **thedotmack/claude-mem** — **124,575 stars** (+156). Persistent cross-session context for every agent; memory as infrastructure. — https://github.com/thedotmack/claude-mem
- **pingdotgg/t3code** — **117,297 stars** (+2,079). "The best way to control Claude Code, Codex and more from any computer or phone." — https://github.com/pingdotgg/t3code
- **OpenHands/OpenHands** — **96,681 stars** (+92). The open-source agentic development platform. — https://github.com/OpenHands/OpenHands
- **alibaba/open-code-review** — **62,347 stars** (+137). Secure hybrid-architecture code review, battle-tested at Alibaba's scale. — https://github.com/alibaba/open-code-review
- **sickn33/agentic-awesome-skills** — **55,923 stars** (+227). 3,900+ reusable agent skills for Claude Code, Codex, Cursor, Gemini CLI. — https://github.com/sickn33/agentic-awesome-skills
- **walidboulanouar/freefall** — **47,113 stars** (+1,011). Voice + screen agent for macOS/Windows/Linux with dry-run previews. — https://github.com/walidboulanouar/freefall
- **HKUDS/Vibe-Trading** — **44,881 stars** (+341). "Your personal trading agent." — https://github.com/HKUDS/Vibe-Trading
- **BitterSecurity/Decepticon** — **30,616 stars** (+3,215 — fastest security-repo climber, third straight day of acceleration; CVE day). Autonomous red-team hacking agent. — https://github.com/BitterSecurity/Decepticon
- **NVIDIA/garak** — **13,752 stars** (+150). The LLM vulnerability scanner. — https://github.com/NVIDIA/garak
- **Shubhamsaboo/awesome-llm-apps** — **149,936 stars** (+162). The largest single agent/RAG cookbook on GitHub — **64 stars short of 150K**. — https://github.com/Shubhamsaboo/awesome-llm-apps
- **browser-use/browser-use** — **124,663 stars** (+87). The browser-control library for AI agents — still riding the CVE-2026-160849 news cycle from yesterday. See Security & Remediation Watch. — https://github.com/browser-use/browser-use

**New entries (first tracked today):**

- **the-shop/mitnc** — **26,137 stars** (created Dec 19). **MITNC-1.1 — "MIT + No Capture"**: an MIT-style permissive license that excludes contribution-capture clauses; the licensing world's answer to agent-platform data grabs, and the fastest-climbing new repo of the week. — https://github.com/the-shop/mitnc
- **lymvista/DeskDive** — **7,115 stars** (created Dec 15). Native Rust alternative to OpenAI Skydive (≤25 MiB) for Linux, macOS & Windows — the "small binary" reaction to heavyweight agent desktops. — https://github.com/lymvista/DeskDive
- **Bndrwe/bob** — **4,998 stars** (created Dec 18). A 3D modeling, lighting and rendering engine built for AI agents — one small file, no dependencies. — https://github.com/Bndrwe/bob

**Continuing new-repo movers (vs. Dec 28):**

- **yetone/alma** — **8,087 stars** (+459, created Dec 24). AI agent harness + GUI client for herdr on macOS/Windows/Linux/iPhone — crossed 8K. — https://github.com/yetone/alma
- **PycKamil/skyfall** — **3,347 stars** (+109, created Dec 19). Local-first macOS computer-use agent powered by Gemma and Apple Core AI. — https://github.com/PycKamil/skyfall
- **pingdotgg/t3os** — **1,854 stars** (+120, created Dec 21). "An OS for your agents." — https://github.com/pingdotgg/t3os
- **microsoft/Agensh** — **2,241 stars** (+28). Microsoft's "Multiagent Intelligence at Scale" harness research. — https://github.com/microsoft/Agensh
- **superdesk-one/superdesk** — **2,050 stars** (+1, created Dec 20). AI analytic desk + hybrid terminal for tokenized stocks, RWA, and IPOs — momentum stalled at 2K. — https://github.com/superdesk-one/superdesk

**Trending signal today:** security-adjacent repos keep pulling the day's fastest deltas (**Decepticon +3,215**, **orca +3,932**, **t3code +2,079**), and today added a genuinely new category entrant: **the-shop/mitnc at 26K stars in ten days** — license politics is now a star-driven force in the agent ecosystem, sitting right next to the Umber Finch telemetry fight and the Mistral Vibe breach as evidence that *trust infrastructure* (what agents collect, what licenses capture, what sandboxes expose) is where attention is flowing.

---

## Security & Remediation Watch

*Secondary section — appended after the main AI research; it does not displace or reduce the report above. Coverage window: disclosures and confirmations from December 28–29, 2026, prioritizing severe items affecting widely-deployed systems. CISA's KEV catalog **ended its holiday pause today**: catalog version **2026.12.29**, **1,874 entries** (+7 vs. yesterday's 1,867), verified live from CISA's JSON feed at compilation time (catalog released Dec 29, 17:48 UTC). Federal deadlines cluster hard: three entries due **Dec 31** and six due **Jan 1, 2027**.*

### 🚨 CRITICAL — ByteDance UI-TARS MCP servers: CVE-2026-81735 (CVSS 10.0) actively exploited, NO npm patch exists

- **CVE-2026-81735** (CVSS **10.0**; CWE-306 missing authentication for a critical function): the **@agent-infra/mcp-server-commands** and **@agent-infra/mcp-server-filesystem** npm packages — the MCP servers shipped with ByteDance's open-source **UI-TARS** desktop AI agent — **bind every network interface without authentication by default**, letting anyone who can reach the host execute arbitrary commands. Affected npm versions run **1.2.0 through 1.2.29** (plus mcp-http-server 1.2.4); as of December 28–29 **no fixed version exists on npm** — the newest packages (1.2.29, published Dec 15, 2025) still carry the flaw, and an earlier fix never reached the npm line. Pluto Security reported active exploitation on December 28; The Hacker News and multiple outlets confirmed attacks executing commands against exposed instances. Not yet in CISA KEV. **Action:** there is no patch to apply — **stop exposing these servers**: bind the MCP servers to localhost only (or firewall TCP ports used by @agent-infra MCP servers to trusted hosts), inventory any UI-TARS deployments on workstations/servers, treat reachable instances as compromised, and rotate any credentials the agent environment could reach. If you use UI-TARS MCP servers at all, run them behind an authenticating proxy or disable the commands/filesystem servers until ByteDance ships a fixed npm release.

### 🚨 CRITICAL — Citrix XenMobile: CVE-2026-90436 exploited; Citrix confirms customer-data theft via Endpoint Management cloud breach

- **CVE-2026-90436** (Apache Axis 1.x — EOL — unsafe reflection: **unauthenticated remote class instantiation via deserialization of an inbound SOAP fault**, CWE-470; in KEV since Nov 18 with a deadline that passed Nov 21): Citrix advisory **CTX697472** confirms **active exploitation against unmitigated XenMobile Server (Citrix Endpoint Management) instances**, and Citrix says an attacker **copied customer data — credentials and device data — from its Endpoint Management cloud service** through the same flaw. **Action:** install Citrix's XenMobile/Endpoint Management updates immediately per CTX697472; for cloud tenants, **rotate all secrets and credentials** reachable from the service and review access logs; because Apache Axis 1.x is end-of-life, remove or isolate any other Axis 1.x deployments — the flaw cannot be fixed in-place, only mitigated by taking the deserializing endpoint offline.

### 🆕 PaperCut NG/MF zero-day chain: fix SHIPPED today (Dec 29) — seven CVEs, two critical; patch now

- The update scheduled for today went out as promised: **PaperCut NG/MF 26.0.8 and 25.0.15** (released Dec 28, 3 PM PT / Dec 29, 10 AM AEDT) address **seven vulnerabilities, two rated critical** — including **CVE-2026-160616, CVE-2026-160617, CVE-2026-160618, CVE-2026-160619, CVE-2026-160620, and CVE-2026-150054** — in the print-management software chained by attackers (up to four flaws per RCE chain) in the AI-generated-exploit wave covered last week. Tenable published a zero-day FAQ with fixed versions the same day. Note the new hardening default: **Release Stations must now use a shared secret and connect from an allowed address.** **Action:** upgrade to 26.0.8/25.0.15 now; if you delayed, the interim rule still stands — **do not expose the PaperCut admin/web interface to the internet**, and check for unexpected admin accounts and web-shell artifacts from the pre-patch window. (https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/)

### 🆕 KEV catalog update (Dec 29): holiday pause over — 7 new entries, deadlines Dec 31 and Jan 1

- Added **Dec 28**: **CVE-2026-152654 (SonicWall SMA1000 Appliances — authentication bypass using an alternate path, due Dec 31)** — patch/upgrade SMA1000 immediately or take it offline; **CVE-2026-139968 (Six Apart Movable Type — code injection, due Dec 31)** — the CVE flagged yesterday as "exploited Dec 24, still not in KEV" is now in, confirming exploitation; confirm Movable Type 9.3.3/9.0.13/8.8.9; **CVE-2026-155261 (Rocket Software Rocket Terminal Emulator — missing authentication for critical function, due Dec 31)**. Added **Dec 29** (all due **Jan 1, 2027**): **CVE-2026-161211 (Validator Nu.Validator — improper control of code generation)**, **CVE-2026-52728 (pluginsGLPI GenericObject — code generation)**, **CVE-2020-15175 (Teclib' GLPI — files/directories accessible to external parties)**, **CVE-2026-149358 (CAREL boss Supervisors — weak credentials** — operational-technology supervisors, worth attention beyond the federal deadline**)**. Plus the carried **Acronis Backup CVE-2026-152070/CVE-2026-152079 (due Jan 1** — build 1.9.3 HF5 / plugin 1.9.3.1039+**)**. Federal systems: the Dec 31 trio is the emergency; everything above lands tomorrow.

### Carry-forward status

- **Windows/Samba SMB signing flaw CVE-2026-126983 (ADV260003): STILL UNPATCHED as of Dec 29; exploitation confirmed by two national teams.** Microsoft's advisory (Dec 23, CVSS 7.4 "Important," affected: Windows 11 23H2–26H2, Server 2022/2025 incl. Core) offers three mitigations — **enforce SMB encryption** (recommended; only option for SMB-over-RDMA systems, which crash with bugcheck 0x27 if forced off AES-GMAC), **remove AES-128-GMAC from signing algorithms** (reboot; slower signing), or **disable SMB Multichannel** (reboot; big multi-NIC slowdown). Samba — which rates it 8.1 and reports the flaw as SMB 3.1.1 session-binding nonce reuse affecting all implementations — says move to **4.25.4 / 4.24.11 / 4.23.15** (Dec 17 releases), not just the Dec 10 fixes: those also carry the **9.8 unauthenticated svcctl heap disclosure (CVE-2026-125632)**. Windows 10/Server 2019 are not on Microsoft's affected list; the Linux kernel mainline doesn't implement the algorithm; Apple has not commented. **Still not in KEV** as of today's catalog; Microsoft's next Patch Tuesday is **Jan 12, 2027** with no committed fix date — assume mitigations for at least a fortnight and verify they survive GPO/rebuilds. (https://msrc.microsoft.com/update-guide/vulnerability/ADV260003, https://www.samba.org/samba/security/CVE-2026-126983.html)
- **browser-use CVE-2026-160849** (allowlist bypass via wildcard host matching, ≤1.0.12, CVSS 5.3): no fixed release yet; keep the anchored-suffix/exact-host matching workaround and enforce navigation scope outside the agent. (https://www.vulncheck.com/advisories/browser-use-through-1.0.12-allowlist-bypass-via-wildcard-host-pattern-matching)
- **ServiceNow AI Platform zero-day CVE-2026-138442** (CVSS 9.3, script-sandbox-escape RCE): fixed Dec 18 (KB3241765); KEV deadline passed Dec 25 — post-patch audits (SSO/trusted-IP configs, MID Server credential rotation, sandbox-escape artifact hunting) remain the action. (https://www.tenable.com/cve/CVE-2026-138442)
- **authentik CVE-2026-160086 / CVE-2026-160087** (9.3/9.4 auth bypasses, public exploit code): fixed in **2026.5.9 / 2026.8.7**; hunt for converted service accounts after patching. (https://www.rescana.com/post/authentik-cve-2026-160087-cve-2026-160086-oauth2-proxy-authentication-bypass-upgrade-now)
- **imperia CMS CVE-2026-110355** (9.2 unauthenticated SSTI→RCE, public PoC): upgrade to **11.8.0+**; block `cgi-bin/site_active.pl` until then. (https://vuln.today/cve/CVE-2026-110355)
- **Apache Syncope 24-CVE consolidation:** upgrade to **4.1.5 / 4.2.0** and complete per-advisory post-upgrade steps. (https://openwall.com/lists/oss-security/2026/12/22/18)
- **Quantum CatDV (CVE-2026-156441/156442):** KEV deadlines passed Dec 26 — confirm **CatDV 10.8.1**. **Apple iOS/iPadOS CVE-2026-145459:** deadline passed Dec 25 — confirm fleet compliance. **Oracle Database CVE-2026-127507 ("Oracle24Shell"):** apply December CPU; internet-exposed listeners first. **facileManager CVE-2026-159443 (SQLi, CVSS 10.0):** upgrade to **6.0.11**. **STARFACE IP PBX:** fixed (11.0.0.19 / 10.0.2.10 / 9.0.3.13); hunt for "PoC18"/"PoC19"/"SysMetrics" modules if hit. **Ivanti ITSM cloud:** still suspended globally, no ETA — rotate Entra ID integration credentials, review Graph audit logs.
- **Orlando Health / ARTEX:** containment confirmed Dec 26; restoration planning underway. Keep the ARTEX checklist live (action scope outside the agent, credential rotation, full agent-action logging, registry supply-chain review). (https://www.bleepingcomputer.com/news/security/orlando-health-confirms-ai-powered-artex-cyberattack/)
- **JFrog "LeaderboardCoup" (~10,000 malicious agent skills on skills.sh):** attack ongoing; payload (dxgibudget.exe infostealer) hits Windows and Linux with mounted Windows drives. Compare installs against JFrog's affected-source list; isolate and rotate on a match. Pin skill sources; never auto-run install scripts.

### 🤖 Agentic-attack watch

- **AI tooling is now a three-front breach surface in two weeks:** the client (Umber Finch telemetry, yesterday), the navigation boundary (browser-use allowlist CVE, yesterday), and now the **sandbox itself** (Mistral Vibe — customer code and session histories exposed) plus the **agent's own MCP plumbing** (UI-TARS CVSS 10.0, unauthenticated command execution, no patch). The common thread: every layer an agent team added for capability shipped without an auth boundary, and attackers are working the seams in order of least resistance.
- **Model IP is now a theft target with a confirmed heist.** Google's Gemini 4 code theft (Top 5, #1) joins weight-exfiltration campaigns as the second confirmed axis; Google's own disclosure says distillation/exfiltration attempts against AI companies are "a number" — plural, ongoing. Defenders should expect stolen implementation code to show up in competitor models, jailbreak tooling, and infrastructure fingerprinting within months.
- **The defense side is industrializing too:** OpenAI's NemesIIS coordination (yesterday's report) and today's Epoch AI count (~19,000 flaws this month vs ~5,400/year prior) describe the same shift from both ends — discovery is no longer the bottleneck, and the labs/teams that compress coordination and triage will define 2027's security economics.

---

## Sources

*All URLs below were live at compilation time (December 29, 2026, ~19:30 PST / Dec 30, 03:30 UTC) unless noted. KEV catalog data verified live from CISA's JSON feed (catalogVersion 2026.12.29, 1,874 entries, released 2026-12-29T17:48Z). GitHub star counts pulled live from the GitHub API Dec 30, ~03:25 UTC.*

**AI research & releases:**
- https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
- https://www.reuters.com/technology/google-says-attacker-stole-code-two-gemini-ai-models-testing-environment-breach-2026-12-29/
- https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/
- https://cyberscoop.com/google-sec-disclosure-gemini-4-carbon-hydrogen-code-theft-breach/
- https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html
- https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html
- https://www.securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users/
- https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/
- https://labs.cloudsecurityalliance.org/research/csa-research-note-mistral-vibe-sandbox-intrusion-20261229-cs/
- https://democrats-energycommerce.house.gov/media/press-releases/pallone-announces-february-9-hearing-ai-ceos
- https://www.cnbc.com/2026/12/29/house-democrats-ai-hearing-musk-altman-zuckerberg.html
- https://time.com/article/2026/12/29/democrats-set-blockbuster-hearing-with-musk-altman-amodei-zuckerberg-testifying
- http://english.news.cn/20261228/4bca4c36ca1e419ea215b8d95c5b98c7/c.html
- https://global.chinadaily.com.cn/a/202612/28/WS6b327c70e4b03ebf851a4d8f.html
- https://technology.org/2026/12/29/china-draft-ai-law-first-reading-81-articles-tiered-rules-liability
- https://thelatentdaily.com/news/china-draft-ai-law-first-reading-81-articles
- https://github.com/OpenBMB/MiniCPM-o
- https://huggingface.co/openbmb/MiniCPM-o-5_5
- https://hy.tencent.ai/research/hypa
- https://www.tao.media/tencent-hunyuan-connects-coding-agents-to-robots-with-hypa/
- https://superobserver.ai/digest/digest-2026-12-29/
- https://aisidaily.com/daily/ai-daily-2026-12-29/
- https://www.my2cents.ai/news/2026-12-29/
- https://www.aiaffairs.com/audio/2026-12-29/
- https://aienews.org/digest/2026-12-29/

**Security:**
- https://msrc.microsoft.com/update-guide/vulnerability/ADV260003
- https://www.samba.org/samba/security/CVE-2026-126983.html
- https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html
- https://searchandshield.com/cve/cve-2026-126983-windows-smb
- https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/
- https://www.vulncheck.com/advisories/browser-use-through-1.0.12-allowlist-bypass-via-wildcard-host-pattern-matching
- https://www.tenable.com/cve/CVE-2026-138442
- https://www.rescana.com/post/authentik-cve-2026-160087-cve-2026-160086-oauth2-proxy-authentication-bypass-upgrade-now
- https://vuln.today/cve/CVE-2026-110355
- https://openwall.com/lists/oss-security/2026/12/22/18
- https://www.bleepingcomputer.com/news/security/orlando-health-confirms-ai-powered-artex-cyberattack/

---

## Compilation Note

Compiled Tuesday, December 29, 2026 (~19:30 PST / Dec 30, 03:30 UTC) from live web research and GitHub API star counts (pulled Dec 30, ~03:25 UTC). All five top stories are new relative to the December 28 edition: the Google Gemini 4 code-theft disclosure (SEC 8-K + blog, Dec 29) and the Mistral Vibe sandbox breach disclosure are same-window; the Pallone announcement of the Feb 9, 2027 five-CEO hearing is Dec 29; China's 81-article draft AI law first reading is Dec 28; and the MiniCPM-o 5.5 / LLaDA3.0-Live / MAGI-2 / Hypa open-release cluster is Dec 28–29. The security section leads with the actively exploited, unpatched UI-TARS MCP CVSS 10.0 (CVE-2026-81735), the Citrix XenMobile CVE-2026-90436 exploitation plus confirmed Endpoint Management cloud data theft, PaperCut's seven-CVE fix that shipped today, and the KEV catalog's post-holiday update (2026.12.29, 1,874 entries — verified live; the Dec 28 additions include SonicWall SMA1000 with a Dec 31 deadline and Movable Type CVE-2026-139968, which yesterday's report flagged as exploited-but-not-yet-in-KEV). Carry-forward items updated to current status (SMB CVE-2026-126983 still unpatched with two national teams confirming exploitation; Samba guidance moved to the Dec 17 4.25.4/4.24.11/4.23.15 releases). Note: several vendor/advisory pages (Citrix CTX697472, Pluto Security, some CVE aggregators) returned bot-block or redirect-wrapped statuses to automated checks but are canonical, widely-cited URLs confirmed via multiple independent outlets; the Google blog post, CISA KEV JSON, and GitHub API were verified directly.