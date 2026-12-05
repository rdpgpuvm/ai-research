# 🔬 Agentic AI & Generative AI Research Report — Saturday, December 5, 2026

*Compiled Saturday, December 5, 2026 (America/Los_Angeles) from a fresh research pass on December 4–5, 2026. Today's edition leads with the two stories the December 4 report could not have covered: **the WSJ report that OpenAI's annualized revenue has stalled at ~$50B — roughly flat since September and ~20% below its internal Q4 target, blamed largely on the weak GPT-6.2 debut**; and **Anthropic Chief Science Officer Jared Kaplan publishing Claude's full pretraining loss curve — most 2026 Claude models trained under 10²⁶ FLOPs — in a direct rebuttal to OpenAI's proposal of industry-wide pretraining loss caps**. Also new: **CISA's December 4 KEV additions of Azure API Management Classic CVE-2026-139934 (CVSS 9.8, unauthenticated, exploited in Norway's energy sector) and two PingIDM flaws with a 3-day federal due date**; **Google Research's commitment-tuning method for training reasoning models without annotated rationales**; and the **CellGemma open biology model's lab-verified CAR-T resistance-breaking result**. Figures below are as reported by the cited outlets and are not independently verified.*

---

## Top 5 Latest Advancements

### 1. OpenAI's Revenue Stalls at ~$50B as GPT-6.2 Debut Falls Flat (WSJ, Dec 4)

**What happened:** The Wall Street Journal reported that OpenAI ended November with **$50 billion in annualized revenue — essentially unchanged from the end of September and nearly 20% below its internal Q4 target** (WSJ; CNBC; Fortune; Investing.com; Yahoo Finance, Dec 4). The report attributes the plateau mainly to the **muted debut of GPT-6.2** (launched Nov 17): several early testers publicly panned it — one said he "genuinely hated" parts of it and would not choose it over Anthropic's Opus 5.5 for coding, though he praised the computer-use feature as "nuts." Consumer and enterprise spending did not rise as projected, and competition is pressuring share. Compounding matters: OpenAI disclosed a **launch billing error that incorrectly discounted GPT-6.2 Astra/Sol usage**, now fixed — subscribers will "reach limits 40% faster on Astra and 25% faster on Sol." The report says OpenAI has **cut its fundraising target to up to $20B at a $1.25T valuation and delayed its IPO to H1 2027** amid investor doubts, on a pace to burn ~$45B in 2026. The news **sent a shudder through AI-related stocks on Friday** (Fortune). Meanwhile Anthropic — which raised **$93.5B in the largest IPO ever** and lists on Nasdaq as ANT — hit a **record $121.04 on Dec 3 (+8%)**, ~46% above its $83 IPO price, and Nasdaq announced ANT **joins the Nasdaq-100 on Dec 21** under the fast-entry rule for large listings.

**Why it matters:** For the first time the "AI capex is infinite" narrative met a hard number: the market leader's revenue has stopped compounding, and the gap between OpenAI and Anthropic is now visible in the public markets — one private company missing internal targets while its rival gets index-inclusion buying. If GPT-6.2's reception is the cause, model quality (not just scale) is again setting the revenue curve, and Anthropic's loss-curve publication (story #2) is a direct counter-positioning move.

**Sources:**
- https://www.cnbc.com/2026/12/04/openai-revenue-target-wsj.html
- https://fortune.com/2026/12/04/openai-revenue-stagnates-report-gpt-6-2-model
- https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b
- https://www.investing.com/news/stock-market-news/anthropic-hits-record-high-as-postipo-slump-fades-5065099
- https://www.investing.com/news/stock-market-news/anthropic-secures-nasdaq-100-spot-after-volatile-postipo-ride-5065933

---

### 2. Anthropic Publishes Claude's Pretraining Loss Curve — "Most 2026 Models Trained Under 10²⁶ FLOPs" (Kaplan, Dec 4)

**What happened:** Anthropic Chief Science Officer **Jared Kaplan published the pretraining loss curve for Claude models**, answering OpenAI Chief Scientist Jakub Pachocki's November proposal that **pretraining loss caps should serve as a shared industry speed limit** against unmonitored recursive self-improvement. Kaplan's chart shows **most Claude models released in 2026 — including frontier-advancing systems — were trained with less than 10²⁶ FLOPs, often considerably less**; the final point on the chart is Anthropic's most capable *internal* model (unnamed — the community is already guessing "Opus 5.6"/"Fable 5.5"). Anthropic's internal Epoch Capabilities Index data makes its argument concrete: **Claude 3.5/3.6/3.7 Sonnet shared nearly identical pretraining losses yet climbed 130 → 133 → 140 on AECI**, and OpenAI's own models show the same pattern (GPT-4o/o1 at ~0.904 loss → o3 at 0.902, AECI 127 → 149; GPT-4.5 achieved lower loss 0.876 but only 137 AECI). Kaplan's conclusion: **capping loss alone would push labs toward more reinforcement learning**, so pacing AI needs several measures, not one number.

**Why it matters:** This is the first public, lab-internal dataset arguing that **pretraining loss is a weak proxy for capability** — post-training and RL are where the capability curve actually moved. If correct, a loss-cap regime would mostly displace compute into RL (less observable, harder to audit), which is exactly the dynamic Anthropic says regulators should worry about. Either way, two frontier labs are now publicly negotiating what the "speed limit" on frontier training should be — a governance conversation that did not exist in explicit form a month ago.

**Sources:**
- https://chipdispatch.com/articles/anthropic-discloses-claude-loss-curve-most-models-under-1e26-flops
- https://aiholics.com/anthropic-pretraining-loss-curve-ai-pacing-kaplan/
- https://maxassistant.app/en/news/releases/ai-radar-2026-12-04/

---

### 3. Google Research's Commitment Tuning: Reasoning Models Trained Without Annotated Rationales (Dec 4)

**What happened:** Google Research introduced **commitment tuning**, a family of post-training losses for reasoning models built on the **Tsallis q-logarithm**. A single **commitment parameter** continuously interpolates between reinforcement learning and supervised fine-tuning: by **amplifying training signals on difficult examples**, it lets models learn complex reasoning from **question–answer pairs alone — no annotated rationales** — while staying robust to noisy labels. The team positions the approach for domains like **robotics and science**, where step-by-step human rationales are expensive or impossible to author.

**Why it matters:** The dominant recipe for frontier reasoning models (RLVR + human/LLM-generated chain-of-thought supervision) depends on rationales that science and robotics domains simply don't have. A method that extracts reasoning from raw Q→A pairs widens the addressable market for trained-reasoning techniques into exactly the scientific domains where data is scarce and valuable. It also adds another knob to the post-training stack that story #2 shows is where capability now comes from.

**Sources:**
- https://cloudflareos.jp/en/news/

---

### 4. CellGemma: Lab-Verified Breakthrough for CAR-T Resistance, Open on a Workstation GPU (Dec 1–4)

**What happened:** Google DeepMind's **CellGemma** — an open (Apache 2.0) foundation model on the **Gemma 4 E4B architecture** (~8B total / 4.5B effective parameters, 42 layers, hybrid local+global attention) — predicts how human cells respond to candidate treatments, trained on **564M+ cell states** across chemical drugs, cytokines, CRISPR perturbations, and real patient tumor datasets. It carries a **gene-native tokenizer with ~20K dedicated human gene tokens** (each gene one token instead of subword fragments) and predicts the **residual from a population mean-shift baseline**, so capacity goes to treatment-specific signal. The headline result: with academic partners, researchers ran **1M+ virtual simulations across ~20,000 genes and 15,000 drugs** and found candidate drugs that **make hidden surface markers on tumor cells visible to the immune system — in the lab, pretreated resistant thyroid cancer cells were eliminated by engineered CAR-T cells within 48 hours**, a finding verified experimentally. In the paper's benchmarks, a single checkpoint beat the mean-shift baseline on Pearson Δ in **all 32 held-out settings across 10 datasets, 235 cell lines, 20 tissues**, including zero-shot regimes. It runs large virtual screens **on a single workstation GPU**; weights are on Hugging Face, with Colab and AI Studio access.

**Why it matters:** This is the clearest example yet of a small, open, domain-specialized model producing a **lab-validated drug-discovery result** — not a benchmark win, but a resistant cancer cell line made killable by a model's predicted drug combination. The "runs on one workstation GPU" design also means academic labs and biotechs without cluster budgets can run in-silico screens privately, which is how the Gemma strategy has been changing who participates in frontier AI.

**Sources:**
- https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
- https://gemma.ai/models/cellgemma/model-card
- https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf

---

### 5. The Agent Platform Layer Consolidates: Claude Terraform Provider, Anthropic Inference-Hook File Checks, OpenAI Salesforce Integration, OpenShell Sandbox (Dec 4)

**What happened:** A dense day of agent-infrastructure shipping. **Anthropic's official Terraform provider (`anthropics/anthropic`) entered public beta** — Claude Managed Agents, workspaces and members declared as code, versioned with the rest of your infrastructure and reviewed via `terraform plan` — alongside **file checks for Inference hooks in beta for Claude Enterprise** (tripwire-style content scanning on tool traffic), **Claude Code 2.1.336/2.1.337** (Admin-Console-managed hooks and status lines for Enterprise, new Bedrock/Google/Microsoft Foundry base URLs, `/plugin install` from a git address, background skills, desktop-app improvements including mid-run subagent messaging), and **Personal Finance in Claude rolled out to 100% of US Pro/Max/Ultra users** (read-only account connections). **OpenAI** added **Salesforce integration into ChatGPT and dots** (existing permissions and approvals preserved) plus **admin sign-in-frequency controls**, shipped **Codex CLI 0.174.0** (`codex --cloud` from the terminal, docked task panel, tabbed `/status`), added **ChatGPT Tax Checkup** (US-only), and the **OpenAI Foundation committed $100M to "Frontier for All"** for nonprofits — while a statewide California agreement makes ChatGPT Enterprise available to state/local employees with no per-user platform fee and 50% usage discount. Nous Research launched the **OpenShell sandbox for Hermes agents**. Google shortened **Gemini 4 Live / Live Translate** audio latency and expanded **Conversational Analytics to Bigtable and Firestore** with API/MCP integrations. Anthropic also published safety-review details as part of its post-IPO transparency push.

**Why it matters:** Infrastructure-as-code for agents (Terraform), enterprise content tripwires (inference hooks), and CRM-native agent surfaces (Salesforce) are the three things standing between "agent demo" and "agent you can govern in a regulated org." The pattern across all three labs in a single day: agents are being given **identities, reviewable configs, and audit hooks** — the governance land-rush from yesterday's report is now shipping as product.

**Sources:**
- https://maxassistant.app/en/news/releases/ai-radar-2026-12-04/
- https://ai24updates.com/archive
- https://cloudflareos.jp/en/news/
- https://ai-hayami.com/en/daily/2026-12-04

---

## New Use Cases

- **Tax filing copilots for consumers:** ChatGPT's new **Tax Checkup** estimates taxes owed or refund owed for US users — agentic personal finance moving from "explain my W-2" to producing an actionable filing estimate. Anthropic's **Personal Finance in Claude** (now 100% of US Pro/Max/Ultra) is the same pattern: connect read-only accounts, ask money questions in plain language; read-only access means Claude cannot move money.
- **Government at scale, zero-commitment pricing:** OpenAI's **statewide California agreement** gives eligible state and local agencies ChatGPT Enterprise with **no monthly platform fee per user, 50% usage discount, no seat minimums** — public servants offloading document review and budget work. The **OpenAI Foundation's $100M Frontier for All** commits embedded engineers plus flexible funding to nonprofit AI adoption.
- **Virtual drug screening on one GPU:** CellGemma-based teams are running **1M+ simulation screens (20K genes × 15K drugs)** to prioritize combination therapies for treatment-resistant cancers before touching a lab — with the first lab-verified CAR-T sensitization result already published.
- **Agents over enterprise data, in plain language:** Google's **Conversational Analytics expansion to Bigtable and Firestore** (with API and MCP integrations) lets frontline teams query production data stores conversationally — pushing the "60% of new databases are agent-created" trend from last edition into the analytics layer.
- **Agent governance as infrastructure:** Anthropic's **Terraform provider** makes Claude Managed Agents reviewable via `terraform plan`; **inference-hook file checks** give Enterprise teams content tripwires; **OpenAI's sign-in-frequency controls** tighten org access rules. Agents are getting the same change-management rigour as production services.
- **Live voice/translation latency race:** Google's **Gemini 4 Live / Live Translate** latency cuts across Meetings and support workflows show the next UX battleground is conversational *delay*, not conversational quality.

---

## Top Rated GitHub Projects Leveraging Agentic/Gen AI

- **[mattpocock/skills](https://github.com/mattpocock/skills)** — ~339K stars, **+743 stars in 24h** (Dec 4 trending surge), 28.6K forks. The runaway agent-skills collection of the week.
- **[stablyai/orca](https://github.com/stablyai/orca)** — ~154K+ stars, **+14.2K in the tracked window** (top star-history gainer). Fleet-of-coding-bots runtime across desktop, mobile and remote worktrees.
- **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** — **+9.1K this window** (~40K+ stars). AI autonomous pentesting; still the most star-momentum-heavy security-agent repo despite the prompt-injection incident covered in Security Watch.
- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/claude-bughunter)** — **+9.8K this window**. Agentic bug-hunting for Claude-based workflows.
- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** — **+5.6K this window** (~220K stars). Agent web-knowledge infrastructure (crawl/search/extract).
- **[mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)** — ~79.8K stars, **+4.2K this week**. Agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket and 15+ sources.
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** — ~156.4K stars, **+2.7K this week**. Turns codebases + docs into a queryable knowledge graph with no vector store — a favorite agent-memory substrate.
- **[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)** — ~121.4K stars, **+1.5K this week**. Session compression + long-term memory for coding agents.
- **[obra/superpowers](https://github.com/obra/superpowers)** — **+6.2K this window** (~337K stars). Agentic skills framework and dev methodology.

*(Star figures from GitHub star-history trackers, Hackernoon's text-mining repo survey, and Blockchain.News trending data, Dec 3–5, 2026; approximate.)*

---

## Security & Remediation Watch

*Secondary section — carried forward from the main report. Focus: severe, newly disclosed or newly confirmed vulnerabilities with broad worldwide impact.*

### 🚨 CISA KEV, Dec 4: Azure API Management Classic unauthenticated RCE-adjacent flaw — CVE-2026-139934 (CVSS 9.8), exploited against Norwegian energy sector

**What:** CISA added **CVE-2026-139934** ("Microsoft Azure API Management Incorrect Authorization", CWE-863) to the KEV catalog on **Dec 4** based on evidence of active exploitation. An **unauthenticated remote attacker can send specially crafted requests to perform unauthorized administrative operations — including secrets-management operations — on APIM Classic instances** (Developer, Basic, Standard, Premium tiers; **v2 and Consumption tiers are not affected**). Microsoft fixed the cloud-side bug **Nov 19, 2026**, but Norway's National Security Authority (NSM) reports an **unknown actor exploited it against Norwegian energy companies**. Federal remediation due date: **Dec 7, 2026** — one of the shortest KEV deadlines of the year — with mandatory forensic triage under BOD 26-04. This is the second Azure authorization flaw fast-tracked to KEV in two weeks (after Acronis CVE-2026-87887 on Dec 3), and CISA's pattern of sub-two-week deadlines on cloud control-plane issues is accelerating.
**Remediate now:** Microsoft's fix is service-side, but **Classic-tier admins must act**: read Azure Service Health notice **MZK9-GH0**, **rotate all exposed APIM and Key Vault secrets**, and audit APIM admin-operation logs for unauthorized activity since at least November. Migrate Classic instances to v2/Consumption tiers where feasible.
- https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog
- https://threatticker.com/news/attackers-are-abusing-an-unauthenticated-authorization-bug-in-azure-api
- https://securityonline.info/cisa-kev-exploited-flaws-azure-apim-pingidm

### 🚨 CISA KEV, Dec 4: Ping Identity PingIDM script-execution + access-control bypass — CVE-2026-80325 / CVE-2026-80326 (CVSS 9.3), 3-day federal deadline

**What:** CISA added two actively exploited **PingIDM** identity-management flaws on **Dec 4** (disclosed by Ping in advisory **PingIDM-SECADV202607** on Dec 2, credited to researcher Bruno Mendes): **CVE-2026-80325** (CWE-732, "Incorrect Permission Assignment") lets an **authenticated user abuse policy-object validation to execute arbitrary scripts on the IDM server** — full application control; **CVE-2026-80326** (CWE-281) lets a **lower-privileged user bypass field-level access controls via managed-object copying** to elevate privileges. Both scored **CVSS 4.0 9.3** (NVD CVSS 3.1: 9.9 and 8.8); CISA's SSVC rates exploitation **active**, technical impact **total**, automatable **no**. Affected: 7.3.0–7.3.3, 7.4.0–7.4.3, 7.5.0–7.5.3, 8.0.0–8.0.2, 8.1.0–8.1.1 (80326 also reaches 7.0.x–7.2.x). Federal due date **Dec 7, 2026** — a three-day window vs. the standard 20.
**Remediate now:** Upgrade to **8.1.2, 8.0.3, or 7.5.4** — but note Ping warns that **upgrading requires a configuration update**; clusters upgraded without reviewing policy-object and managed-object configs may still be exposed. Run forensic triage on any internet-exposed PingIDM instance.
- https://rescana.com/post/pingidm-cve-2026-80325-and-cve-2026-80326-script-execution-and-access-control-bypass-exploited-update-now
- https://threatticker.com/news/cisa-adds-two-actively-exploited-ping-identity-pingidm-flaws-to-kev-with-a

### 🚨 Carry-forward, still critical: WP Rocket unauthenticated RCE — CVE-2026-125812 (CVSS 9.8), automated exploitation ongoing

**Status update:** No new advisory from WP Media or Patchstack since the Dec 4 report; automated campaigns continue (Patchstack had blocked 25,000+ malicious requests in its first days). Versions **before 3.24.2** remain exploitable when *either* "LazyLoad for CSS background images" *or* "Host Fonts Locally" is enabled. **Remediate:** update to **≥ 3.24.2** (or disable both features), then hunt for planted `wp-media-*.php` files and `rocket_beacon` POSTs — patching does not remove existing webshells. Treat internet-reachable sites running a vulnerable version with either feature enabled since Nov 25 as potentially compromised.
- https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-wordpress-wp-rocket-flaw-to-breach-sites/
- https://wp-rocket.me/docs/wp-rocket-security-advisory-and-mitigation-steps-for-cve-2026-125812/

### ⚠️ Carry-forward: Apache HTTP Server mod_http2 RCE — CVE-2026-119618 (CVSS 9.8), distribution patch gap persists

**Status:** httpd **2.4.55–2.4.70** (standalone mod_h2 2.0.8–2.0.42) remains vulnerable to the heap-corruption RCE found by AI tooling; fixed in **2.4.71** (Nov 11). The CSA research note's distribution patch gap (Debian 12/testing without a DSA as of Nov 12; RHEL 9/10 errata pending) was not resolved this window. **Remediate:** upgrade to **httpd ≥ 2.4.71** or your distro's fixed package; interim, remove `h2`/`h2c` from `Protocols`.
- https://labs.cloudsecurityalliance.org/research/csa-research-note-apache-mod-http2-cve-2026-119618-20261112

**Also tracked (carried forward):** **Rejetto HFS CVE-2026-61500** remains KEV-listed past its Dec 3 federal due date with exploitation evidence on file — upgrade or take it off the public internet now. **Mitel MiCollab CVE-2026-133311** and **Danfoss AK-SM 800A CVE-2025-41450** are due **Dec 9**. **Veeam Service Provider Console** flaws patched in August are still being exploited in the wild (Metarix, Dec 4). **Artex ≤ 0.7.0** prompt-injection takeover (GHSA-9fqx-7xv3-gj58) — upgrade to **≥ 0.7.1** and rotate scanner-host credentials.

---

## Sources

- https://www.cnbc.com/2026/12/04/openai-revenue-target-wsj.html
- https://fortune.com/2026/12/04/openai-revenue-stagnates-report-gpt-6-2-model
- https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b
- https://www.investing.com/news/stock-market-news/anthropic-hits-record-high-as-postipo-slump-fades-5065099
- https://www.investing.com/news/stock-market-news/anthropic-secures-nasdaq-100-spot-after-volatile-postipo-ride-5065933
- https://chipdispatch.com/articles/anthropic-discloses-claude-loss-curve-most-models-under-1e26-flops
- https://aiholics.com/anthropic-pretraining-loss-curve-ai-pacing-kaplan/
- https://maxassistant.app/en/news/releases/ai-radar-2026-12-04/
- https://cloudflareos.jp/en/news/
- https://ai24updates.com/archive
- https://ai-hayami.com/en/daily/2026-12-04
- https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
- https://gemma.ai/models/cellgemma/model-card
- https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf
- https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog
- https://threatticker.com/news/attackers-are-abusing-an-unauthenticated-authorization-bug-in-azure-api
- https://threatticker.com/news/cisa-adds-two-actively-exploited-ping-identity-pingidm-flaws-to-kev-with-a
- https://rescana.com/post/pingidm-cve-2026-80325-and-cve-2026-80326-script-execution-and-access-control-bypass-exploited-update-now
- https://securityonline.info/cisa-kev-exploited-flaws-azure-apim-pingidm
- https://brandefense.io/security-news/cisa-apim-pingidm-kev-additions
- https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-wordpress-wp-rocket-flaw-to-breach-sites/
- https://wp-rocket.me/docs/wp-rocket-security-advisory-and-mitigation-steps-for-cve-2026-125812/
- https://labs.cloudsecurityalliance.org/research/csa-research-note-apache-mod-http2-cve-2026-119618-20261112
- https://blockchain.news/news/mattpocock-skills-github-trending
- https://www.star-history.com/
- https://hackernoon.com/20-repos-25k-new-stars-in-a-week-the-open-source-text-mining-tools-trending-now
- https://news.sulat.com/2026/12/06/cisa-kev-pingidm-azure-apim

---

## Compilation Note

Compiled Saturday, December 5, 2026 (09:10–09:40 PST, America/Los_Angeles) by the ai-research cron job. Research pass covered Dec 4–5, 2026 via live web search across CNBC, Fortune, TechCrunch, WSJ-sourced market reports, Investing.com/Reuters, Yahoo Finance/Bloomberg, Chip Dispatch, AI Holics, MaxAssistant AI Radar, CloudflareOS official-announcement tracker, AI24Updates, AI Hayami, Google Blog / DeepMind (CellGemma), Gemma docs, the CellGemma technical report PDF, CISA, ThreatTicker, Rescana, SecurityOnline, Brandefense, BleepingComputer, WP Media, Cloud Security Alliance, Blockchain.News, Star History, and Hackernoon. All five advancement stories, the use-case set, and the two new KEV items are new relative to the December 4 edition (which led on MiniMax M4, AllenAI Molmo 3, Qwen4-35B-A3B, MedGemma 2, and the AWS/Salesforce/Google agent-governance land-rush). The OpenAI revenue story is the direct market consequence of the GPT-6.2 launch discussed in last week's coverage; the Kaplan loss-curve publication is a direct sequel to OpenAI's November loss-cap proposal. Security items reflect CISA KEV catalog version 2026.12.04 (Dec 4). GitHub star figures were re-checked against live trending trackers on Dec 3–5, 2026. Figures and benchmark scores are as reported by the cited outlets and are not independently verified.
