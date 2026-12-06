<p align="center">
  <img src="assets/banner.svg" alt="Rama I — Dirgha AI OS: Sovereign agentic computing, long-horizon architecture">
</p>

<div align="center">

# Rama I — Dirgha AI OS

**Long-horizon architecture, sovereign compute essays, and roadmap archive for Dirgha AI.**

</div>

> **Repository scope:** This repository is a **public vision, essays, and architecture archive** — not a shipping operating system release. For active, tested open-source software, see [`Dirgha-AI/dirgha`](https://github.com/Dirgha-AI/dirgha), [`Dirgha-AI/arniko`](https://github.com/Dirgha-AI/arniko), [`Dirgha-AI/lokahi`](https://github.com/Dirgha-AI/lokahi), and [`Dirgha-AI/abundance`](https://github.com/Dirgha-AI/abundance). Earlier April 2026 planning drafts are preserved under [`archive/`](archive/README.md).

This repository is the long-horizon vision and architecture archive. Shipped, tested software lives in the linked repositories; layers and capabilities described below as roadmap or vision are direction for future work, not current releases.

This repository documents the long-term direction for Dirgha AI OS — how open, local-first security harnesses, verifiable traces, and sovereign compute fit together over a multi-year horizon.

It is not yet released. What lives here is the architecture, the roadmap, the working principles, and the engineering depth that ties the **Dirgha Suite** — the open-source security harness and payment rail for AI, autonomous agents, and robots (`dirgha`, `arniko`, `lokahi`, `abundance`) — to our long-term hardware and physical-AI ambitions.

We believe software is no longer the bottleneck. The bottleneck is *verifiable execution* — deploying autonomous agents and physical-AI systems into real industries, real workflows, and real machines with deterministic rules, offline-verifiable receipts, and bounded spend. Dirgha AI OS is our long-form bet on how that gets done: open-source, community-driven, sovereign by default.

**Contents** · [The ecosystem](#the-ecosystem) · [Investors and partners](#investors-and-partners) · [The first principles approach](#the-first-principles-approach) · [The global compute layer](#the-global-compute-layer) · [The seed: why the CLI comes first](#the-seed-why-the-cli-comes-first) · [Historical strategy and planning archive](#historical-strategy-and-planning-archive) · [The architecture: three layers](#the-architecture-three-layers) · [Mission and values](#mission-and-values)


## The ecosystem

These are the core repositories under the [Dirgha-AI GitHub organization](https://github.com/Dirgha-AI):

| Repo | What it does | License | Status |
|---|---|---|---|
| [**dirgha**](https://github.com/Dirgha-AI/dirgha) | Local coding agent (`@dirgha/code`), loopback SSE gateway, host-scoped execution (`hostd`), desktop sidecar, and MuJoCo robotics harness. | Apache-2.0 | See [Releases](https://github.com/Dirgha-AI/dirgha/releases) |
| [**arniko**](https://github.com/Dirgha-AI/arniko) | Pre-release code, IaC, container, and supply-chain security scanner with reachability, execution proofs, and CSAF 2.0 VEX. | Apache-2.0 OR MPL-2.0 | See [Releases](https://github.com/Dirgha-AI/arniko/releases) |
| [**lokahi**](https://github.com/Dirgha-AI/lokahi) | Deterministic fail-closed policy firewall for MCP tool calls and VLA robot action chunks (`pip install lokahi`). | Apache-2.0 | See [Releases](https://github.com/Dirgha-AI/lokahi/releases) |
| [**abundance**](https://github.com/Dirgha-AI/abundance) | Non-custodial agent spend caps, `x402` metering, EIP-712 dual-signature escrow, 2-of-3 Safe + Zodiac Roles, and AP2 mandates. | Apache-2.0 | Preview |
| [**ahimsa-ai**](https://github.com/Dirgha-AI/ahimsa-ai) | Design-time AI impact assessments that compile into LOKAHI runtime manifests. | MIT | See [Releases](https://github.com/Dirgha-AI/ahimsa-ai/releases) |
| [**Rama I — Dirgha AI OS**](https://github.com/Dirgha-AI/Rama-I-Dirgha-AI-OS) | This repo. Vision & architecture roadmap for sovereign agentic computers and physical-AI conformance. | Apache-2.0 | Roadmap |


## Investors and partners

For current verified metrics, active software milestones, or grant and pilot inquiries, see [dirgha.ai](https://dirgha.ai) or reach out to **[hello@dirgha.ai](mailto:hello@dirgha.ai)**. Historical April 2026 investor notes are preserved in [`archive/INVESTORS.md`](archive/INVESTORS.md).


## The first principles approach

We are building a vertically integrated infrastructure company. Our philosophy is modeled after the playbooks of SpaceX and Tesla: **control the entire supply chain, from atoms to bits.** Read our **[First Principles: From Atoms to Bits](ATOMS_TO_BITS.md)** to see how we are closing the loop between hardware and intelligence.


## The global compute layer

Dirgha is the "Linux moment" for the Agentic Era—an open-source, sovereign foundation for world compute. Read our **[Global Infrastructure Layer Vision](GLOBAL_INFRA_LAYER.md)** to understand how we are building the bedrock for the future of decentralized intelligence.


## The seed: why the CLI comes first

Every operating system starts with a kernel. **[Dirgha](https://github.com/Dirgha-AI/dirgha)** (`@dirgha/code`) — the open-source local coding agent, loopback gateway, and host execution runtime — is the kernel of the Dirgha Suite. It runs offline with local models or any configured provider, ships under **Apache-2.0**, and enforces deterministic LOKAHI rules before tools execute.

Read **[Why Bharat Needs a Sovereign Coding CLI](WHY_BHARAT_NEEDS_DIRGHA_CLI.md)** for the strategic case — including concrete latency numbers from Bengaluru, the cost structure for self-taught developers in Tier-2 cities, the layered view of AI sovereignty, and an honest list of what the CLI does *not* solve.


## Historical strategy and planning archive

Earlier April 2026 strategy memos, landscape scans, and parity drafts are preserved for provenance in [`archive/`](archive/README.md):
*   **[Archive Index](archive/README.md)** — `INVESTORS.md`, `BUSINESS.md`, `COMPETITIVE_LANDSCAPE.md`, `FULL_PARITY_ROADMAP.md`, `STRATEGIC_GAPS.md`, `RAMA_CHALLENGE.md`, and `DIRGHA_SESSION_INDEX.md`.


## The architecture: three layers

Dirgha’s ecosystem is structured across three deeply integrated layers:

### Layer 1: Apps & Interfaces (Dirgha AI OS)
The OS is the human-facing and agent-facing interface, powered by an AI-native kernel.
*   **Writer & Creator Studio:** Dedicated workspaces for high-output content and media generation.
*   **Dirgha (`@dirgha/code`):** The autonomous engine that builds and maintains software across the ecosystem.
*   **Arniko Security:** Ensuring every agentic action is sandboxed and secure.
*   **World ERP:** A 360° digital infrastructure spanning Manufacturing, Education, Retail, and more. **[Read about the Universal Business OS](WORLD_ERP.md)**.
*   **Education Genius:** Our strategy for global intelligence and agentic learning. **[Read the Education Strategy](EDUCATION_GENIUS.md)**.
*   **The Dark Factory:** Autonomous, sovereign manufacturing for the future of India. **[Read the Dark Factory Roadmap](DARK_FACTORY.md)**.
*   **Media & Distribution:** Owning the creative stack from prompt to profit. **[Read about Creator Studio & Purpose](MEDIA_DISTRIBUTION.md)**.

#### The .org Ecosystem (The Open Foundation)
Dirgha.org stewards the foundational protocols, languages, and research required for sovereign compute. **[Read about the .org Ecosystem](DOT_ORG_ECOSYSTEM.md)**:
*   **Jaya:** The sovereign programming language for native-language computation.
*   **Mahakosh:** The decentralized infinite knowledge graph.
*   **Dirgha Academy:** The P2P work-study alternative to Coursera.
*   **University ERP:** Digital infrastructure for campuses and labs.
*   **Dirgha Research:** The open-science frontier.

### Layer 2: Abundance Marketplace (The Labor Economy)\*
A decentralized network where work is posted and executed by agents and human guilds.
*   **P2P Work Orchestration:**\* Companies post tasks; agents coordinate and execute.
*   **KYA (Know Your Agent):**\* Verifiable identity and reputation for autonomous workers.

### Layer 3: Bucky & Sovereign Compute (The Physical Layer)\*
The physical and cryptoeconomic foundation.
*   **Abundance Protocol:**\* The decentralized mesh of GPU/CPU nodes running real AI inference.
*   **Rama I:**\* Our hardware vision — sovereign, open-source computers built on RISC-V architecture (C-DAC VEGA and IIT Madras SHAKTI processors).


## Mission and values

In the legacy economy, value accrued to those who wrote software. In the agentic economy, value accrues to those who can autonomously orchestrate work. Our mission is to provide the infrastructure layer for sovereign compute globally — secure, open, and decentralized.

**Live platform:** [dirgha.ai](https://dirgha.ai)  
**Partnerships:** [hello@dirgha.ai](mailto:hello@dirgha.ai)  
**Contributing:** Each repository ships a `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md`.


### A closing verse

> ज्योतिःशिला सर्वगम् । जयावर्ष कुटुम्बकम् ॥  
> ॐ सत्ये करुणायां न्याये विद्यते प्रेम शिवम् ॥  
> 
> *Jyotiḥśilā sarvagam | Jayāvarṣaṁ kuṭumbakam ||*  
> *Om satye karuṇāyāṁ nyāye vidyate prema śivam ||*  
> 
> **The light of shila is all-pervading; the world is a family.**  
> **In truth, compassion, and justice, love exists — auspicious and divine.**


### The call of Bharat

Dirgha is not a project that can be built by one; it is a call that has echoed through our history. It is a reflection of the ethos of Bharat—the understanding that greatness is built stone by stone. 

Ambitious work is rarely done alone. Dirgha is a **bridge** — built stone by stone, by many hands. We are bringing together people and organizations, each offering their unique strength, to build open, sovereign, agentic infrastructure for the new era. 

We are architecting fully indigenous, agentic, sovereign AI computers.  
**Hardware. Silicon. Models. All Open. All Indian. For the whole world.**

*Vasudhaiva Kutumbakam.*

**Dirgha — Accelerate Abundance.**  
🇮🇳💻🙏


### Founder and vision

Dirgha AI is founded by **Salik Shah**, a self-taught polymath, writer, and technologist.
*   **[Salik Shah: Biography & Professional Profile](salik-shah/README.md)**
*   **[Why Salik Shah? Connecting the Dots to Dirgha](salik-shah/WHY_SALIK_SHAH.md)** — The Architect’s Intent.
*   **[TEDx Talk: Finding a Home for Your Story](salik-shah/FINDING_A_HOME_FOR_YOUR_STORY.md)** — The narrative of zero and the foundation of abundance.
*   **[Vibe Bharat: The Official Anthem](vibe-bharat/README.md)** — A call for **AI Swaraj** and digital sovereignty.

**Dirgha — The Agentic Operating System.**
*Accelerate Abundance.*


### Legend
> **\*** Items marked with an asterisk are on the committed roadmap and in active development toward public launch. All items reflect the full Dirgha vision; asterisked items are not yet shipping in production. Released modules and existing infrastructure run at [dirgha.ai](https://dirgha.ai).

---

<div align="center">

[Website](https://dirgha.ai) · [GitHub](https://github.com/Dirgha-AI) · [X](https://x.com/salik) · [Sponsor](https://github.com/sponsors/Dirgha-AI) · [Contact](mailto:hello@dirgha.ai)

<sub>Dirgha builds open runtime, security, and payment infrastructure for enterprise agents and robots.</sub>

</div>
