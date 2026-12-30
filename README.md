<div align="center">
  <img src="assets/banner.png" alt="Rama I: long-horizon architecture essays and historical design notes behind Dirgha" width="100%">

# Rama I: architecture archive

**The long-horizon design notes behind Dirgha, kept where they can be argued with.**

</div>

Dirgha is security, control and payment infrastructure for enterprise agents and robots. Every agent action gets a rule, an owner, and a receipt. This repository is the archive of how that position was reached and where it is meant to go. It contains no shipping software.

## What this is

An archive of essays, planning documents and architecture notes from 2026: how sovereign compute might be arranged, what verifiable execution requires, why the command line came before anything else, and which earlier plans were abandoned.

Nothing here is a release. For the software, use the product and its modules:

- **[`Dirgha-AI/dirgha`](https://github.com/Dirgha-AI/dirgha)**: the product, a local-first control plane for agents, Apache-2.0.
- **[`Dirgha-AI/lokahi`](https://github.com/Dirgha-AI/lokahi)**: source of Dirgha Guard, the deterministic policy gate.
- **[`Dirgha-AI/arniko`](https://github.com/Dirgha-AI/arniko)**: source of Dirgha Scan, pre-release security scanning.
- **[`Dirgha-AI/abundance`](https://github.com/Dirgha-AI/abundance)**: source of Dirgha Pay, agent spend authority.

The module map with recorded versions is [`docs/MODULES.md`](https://github.com/Dirgha-AI/dirgha/blob/main/docs/MODULES.md) in the product repository.

## What is in here

- **Architecture notes.** Sketches of a three-part arrangement: user-facing applications, a labour and compute market, and a physical layer of owned machines. The notes say which parts exist and which were moved out of scope.
- **Sovereign compute essays.** Why the enforcement path should not depend on a server the operator does not control, and what breaks when it does.
- **The verification argument.** Software stopped being the bottleneck. Verifiable execution is the constraint: deterministic rules, offline-checkable receipts and bounded spend. This is the thread that became Dirgha Guard, Dirgha Receipts and Dirgha Pay.
- **The early-command-line argument.** Why a CLI ships before a hosted product: it puts the gate and the receipt in the operator's hands on day one.
- **Historical planning.** April 2026 drafts under [`archive/`](archive/README.md), kept because a plan that was dropped is worth more than a memory of one.

## How to read it

Start with the architecture note, then the verification essay, then the archive if you want the road that was not taken. Each document carries the date it was written, and none has been rewritten to match what shipped afterwards. Where a document disagrees with the code, the code is right.

## Status and scope

- **Archive, not roadmap.** Documents describe intent at their date. Several proposals here were dropped or replaced, and the dates show which.
- **Archive only.** There is nothing to install, and no compatibility promise between an essay and the current product.
- **Named plans are historical.** Hardware, marketplace and compute proposals in the archive are not in the product and are not a plan of record.
- **Archived figures are dated.** Any figure quoted in an archived essay reflects its own date and should be checked against [`docs/MODULES.md`](https://github.com/Dirgha-AI/dirgha/blob/main/docs/MODULES.md) before reuse.

## Links

- **Dirgha:** [github.com/Dirgha-AI/dirgha](https://github.com/Dirgha-AI/dirgha) · **Website:** [dirgha.ai](https://dirgha.ai)
- **Security:** email [hello@dirgha.ai](mailto:hello@dirgha.ai) with `SECURITY` in the subject
- **Archive of April 2026 drafts:** [`archive/README.md`](archive/README.md)

Apache-2.0.
