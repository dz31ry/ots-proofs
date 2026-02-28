# OTS Proofs — Cryptographic IP Timestamps

Public, blockchain-anchored proof of authorship for software created by [dz31ry](https://github.com/dz31ry).

## What This Is

This repository contains **OpenTimestamps (.ots) proof files** — cryptographic receipts that anchor SHA256 hashes of source code commits into the **Bitcoin blockchain**.

These files prove that specific code existed at a specific point in time, without revealing the code itself.

## What These Files Contain

Each `.ots` file contains:
- A SHA256 hash of a git commit
- A Merkle tree path linking that hash to a Bitcoin block header
- The Bitcoin block number where the proof is anchored

**These files do NOT contain source code, passwords, or any proprietary information.** They are pure mathematical proofs.

## Proofs by Product

### CORTEX Labs — [`cortex-labs/`](cortex-labs/)

Neural orchestration platform and corporate structure.

| File | Description | Commit | Bitcoin Blocks | Status |
|------|-------------|--------|---------------|--------|
| `cortex-v0.6-cosmos-commit.ots` | v0.6 "Cosmos" architecture (540 agents, 8 planets) | `3edf0c3` | 938640, 938658, 938676 | Confirmed |
| `cortex-v0.6-7ug-commit.ots` | 7 UG corporate structure + project registry | `63f36d7` | 938727 | Confirmed |

### StudioZone — [`studiozone/`](studiozone/)

Full-stack SaaS platform. Next.js 16, PostgreSQL, Stripe, Firebase.

| File | Description | Commit | Status |
|------|-------------|--------|--------|
| `latest-commit.ots` | Latest codebase snapshot | `f03ede8` | Pending (1-2h) |

### MedRecruitment — [`medrecruitment/`](medrecruitment/)

Medical recruiting platform. AI sourcing, WHO compliance, MCP servers.

| File | Description | Commit | Status |
|------|-------------|--------|--------|
| `latest-commit.ots` | Latest codebase snapshot | `6c86d01` | Pending (1-2h) |

### CodeRecruitment — [`coderecruitment/`](coderecruitment/)

Tech recruiting platform. Skill matching, GitHub scoring, MCP server.

| File | Description | Commit | Status |
|------|-------------|--------|--------|
| `latest-commit.ots` | Initial skeleton | `b01b80c` | Pending (1-2h) |

### VentureFlow — [`ventureflow/`](ventureflow/)

Private capital and consulting platform. Next.js 16, Framer Motion, MDX.

| File | Description | Commit | Status |
|------|-------------|--------|--------|
| `latest-commit.ots` | $200K feature expansion | `b719da9` | Pending (1-2h) |

## How to Verify

Anyone can independently verify these timestamps:

### Option A: Command Line

```bash
pip install opentimestamps-client
ots info studiozone/latest-commit.ots
ots verify studiozone/latest-commit.ots   # requires Bitcoin node or web lookup
```

### Option B: Web Verifier

Upload the `.ots` file at [opentimestamps.org](https://opentimestamps.org/) — no installation required.

### Option C: Manual Bitcoin Verification

1. Run `ots info <file>.ots` to get the Bitcoin block number
2. Look up the block on any Bitcoin explorer (e.g., blockstream.info)
3. Verify the merkle root matches

## Legal Standing

OpenTimestamps proofs are mathematically unforgeable. The Bitcoin blockchain serves as an independent, decentralized time witness that no party can manipulate. Combined with the original source code (held privately), these proofs establish temporal priority of authorship.

## About OpenTimestamps

[OpenTimestamps](https://opentimestamps.org/) is a free, open-source project that creates verifiable timestamps using the Bitcoin blockchain. Calendar servers aggregate hashes into Merkle trees and anchor them in Bitcoin transactions — completely free for end users.

---

**dz31ry** | [GitHub](https://github.com/dz31ry)
