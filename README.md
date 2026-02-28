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

## Proofs

### CORTEX OS

| File | Project | Description | Bitcoin Blocks |
|------|---------|-------------|---------------|
| `cortex-v0.6-cosmos-commit.ots` | CORTEX OS v0.6 "Cosmos" | 540-agent neural orchestration architecture | 938640, 938658, 938676 |
| `cortex-v0.6-7ug-commit.ots` | CORTEX Labs Corporate | 7 UG corporate structure | 938727 |

## How to Verify

Anyone can independently verify these timestamps:

### Option A: Command Line

```bash
pip install opentimestamps-client
ots info cortex-v0.6-cosmos-commit.ots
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

[OpenTimestamps](https://opentimestamps.org/) is a free, open-source project that creates verifiable timestamps using the Bitcoin blockchain. Calendar servers (finney.calendar.eternitywall.com, bob.btc.calendar.opentimestamps.org, etc.) aggregate hashes and pay the Bitcoin transaction fees.

---

**dz31ry** | [GitHub](https://github.com/dz31ry)
