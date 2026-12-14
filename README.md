<div align="center">

```
   ___  _  _ _   _ ___  ____  ____  
  / _ \| \| | | | | _ \/ __ \/ ___| 
 | | | | .` | |_| |   / / _` \___ \ 
 | |_| | |\ |  _  | |\ \ \__, |___) |
  \___/|_| \_|_| |_|_| \_\____/____/  
```

# Onuros Network

### The Post-Quantum, Shielded Proof-of-Work Layer-1 Blockchain

[![Devnet Status](https://img.shields.io/badge/devnet-live%20(55k%2B%20blocks)-00f2fe.svg?style=flat-square)](https://explorer.onuros.com)
[![Consensus](https://img.shields.io/badge/consensus-LWMA%20PoW%20(5.0s)-10b981.svg?style=flat-square)](https://onuros.com/network/)
[![Signatures](https://img.shields.io/badge/signatures-NIST%20L3%20MAYO--3%20(616B)-purple.svg?style=flat-square)](https://onuros.com/whitepaper/)
[![ZK Prover](https://img.shields.io/badge/zero--knowledge-Plonky3%20%7C%20KoalaBear-blue.svg?style=flat-square)](https://onuros.com/privacy/)
[![Fair Launch](https://img.shields.io/badge/fair%20launch-0%25%20Premine%20%7C%200%25%20Presale-orange.svg?style=flat-square)](https://onuros.com/about/)
[![License](https://img.shields.io/badge/license-MIT%2FApache--2.0-lightgrey.svg?style=flat-square)](LICENSE)

[Website](https://onuros.com) • [Devnet Explorer](https://explorer.onuros.com) • [Developer Docs](https://onuros.com/docs/) • [Whitepaper](https://onuros.com/whitepaper/) • [Mining Guide](https://onuros.com/mining/) • [X / Twitter](https://x.com/OnurosNetwrok)

</div>

---

## ⚡ Overview

**Onuros** is an open, post-quantum proof-of-work blockchain engineered with mandatory recursive zero-knowledge shielding, accessible consumer GPU mining, and sub-second execution. 

Unlike legacy privacy networks constrained by degrading decoy sets (RingCT) or optional transparent pools, Onuros enforces **100% shielded state transitions from Block 0** while permanently future-proofing transaction histories against Shor's quantum algorithm.

---

## 🛡️ Protocol Architecture Highlights

* **NIST Level 3 MAYO-3 Signatures:** Multivariate quadratic digital signatures achieving an ultra-compact **616-byte footprint** (5.4× smaller than lattice-based alternatives).
* **Recursive Plonky3 STARKs over KoalaBear:** Fast recursive zero-knowledge proving over the 31-bit KoalaBear prime field ($p = 2^{31} - 2^{24} + 1$), enabling **sub-2ms SIMD-vectorized proof verification** (`< 2.0 ms`).
* **5.0-Second Cadence & Fast Finality:** Decoupled Wormhole consensus pipeline regulated by 60-window Linear Weighted Moving Average (LWMA) difficulty adjustment with hard reorg bounds (`MAX_REORG_DEPTH = 100`).
* **OIP-1 Three-Tier State Storage:** Retains full consensus state and 116-byte compact note outputs permanently for trustless seed-phrase wallet recovery, bounding annual growth to just **~1.25 GB/year** with opt-in witness pruning (`--prune`).
* **Bitcoin-Style Halving Emission & 25.2M Hard Cap:** Initial block reward of **`0.50 ONRS`** halving cleanly every 4 years (`25,228,800 blocks` at 5.0s cadence) across 26 eras (~104 years) to an exact hard cap of **`25,228,800 ONRS`**.
* **100% Pure Fair Launch:** Exactly **0.00% Premine**, 0% Presale, and 0% Foundation Tax. Genesis contains zero spendable coins. Mining begins under identical public difficulty at Block 1.

---

## 🚀 10-Second Node Quickstart (Linux x86_64)

Spin up an automated, production-grade consensus validator daemon connected to the live devnet:

```bash
curl -sSf https://onuros.com/install.sh | sudo bash
```

Check node sync progress:
```bash
curl -s http://127.0.0.1:8545/v1/chain/tip
```

---

## 📦 Core Ecosystem Repositories

| Repository | Description | Primary Language |
| :--- | :--- | :---: |
| **[`onuros-core`](https://github.com/onurosnetwork/onuros-core)** | Flagship consensus daemon, Plonky3 AIR circuits, and embedded storage engine | `Rust` |
| **[`onuros-miner`](https://github.com/onurosnetwork/onuros-miner)** | Standalone GPU/CPU miner with built-in PPLNS mini-pool share coordinator | `Rust / C++` |
| **[`onuros-wallet`](https://github.com/onurosnetwork/onuros-wallet)** | Native desktop GUI client with zero-scan BIP 158 compact filter balance recovery | `Rust / WebAssembly` |
| **[`onuros-explorer`](https://github.com/onurosnetwork/onuros-explorer)** | Real-time block explorer, client WebAssembly proving suite, and web wallet | `TypeScript / Rust / Wasm` |
| **[`onuros-mayo`](https://github.com/onurosnetwork/onuros-mayo)** | Pure-Rust implementation of the NIST IR 8610 Level 3 MAYO-3 signature scheme | `Rust` |

---

## 🌐 Official Network Endpoints & Topologies

```
Network Name       : Onuros Public Devnet
Active Height      : 55,160+ Blocks Confirmed
Public RPC Server  : https://explorer.onuros.com/v1 (Port 8545)
P2P Bootstrap Seed : 15.235.81.241:9000 (TCP Encrypted Gossip)
Explorer & Web UI  : https://explorer.onuros.com
Target Block Time  : 5.0 Seconds (60-window LWMA DAA)
Minimum Network Fee: 0.001 ONRS (100,000 Atomic Units)
```

---

<div align="center">

**Built for the next century of financial privacy.**  
Dual-licensed under [MIT](LICENSE) and [Apache 2.0](LICENSE).

</div>