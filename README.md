<div align="center">

<img src="assets/logo.svg" alt="Solana Keygen Generator" width="680"/>

# Solana Vanity Keygen

**Multi-Threaded Solana Ed25519 Vanity Address Generator (Python CPU + Optional OpenCL GPU)**

<p>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.8%2B-3776ab?style=flat-square&logo=python&logoColor=white" alt="Python"/></a>
  <a href="https://solana.com/"><img src="https://img.shields.io/badge/Solana-Ed25519_Base58-14f195?style=flat-square" alt="Solana Ed25519"/></a>
  <img src="https://img.shields.io/badge/Backend-solders_(Rust)_+_OpenCL-f97316?style=flat-square" alt="solders + OpenCL"/>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-eab308?style=flat-square" alt="License: MIT"/></a>
</p>

<p>
  <strong>English</strong> | <a href="README_CN.md">简体中文</a>
</p>

<p>
  <a href="#quick-start">Quick Start</a> ·
  <a href="#cli-options">CLI Options</a> ·
  <a href="#difficulty--eta-reference">Difficulty & ETA</a> ·
  <a href="#how-it-works">How It Works</a> ·
  <a href="#faq">FAQ</a>
</p>

</div>

---

> [!CAUTION]
> **Private Key Security**: Always generate production wallet keypairs on an **offline / air-gapped** machine, store the output key securely, and clear your terminal history afterward.

## Overview

Generate custom Solana Ed25519 vanity keypairs matching any Base58 **prefix**, **suffix**, or **both**:

- **Fast CPU Search ([`main.py`](main.py))**: Built on `solders` (Rust bindings for Solana) and `ThreadPoolExecutor` (16 threads by default) with batched counter updates to minimize lock contention.
- **Live Speed & ETA Monitor**: Refreshes every second with total attempts, instantaneous/average keypairs per second, elapsed time, and Base58 probability ETA.
- **Wallet-Ready Output**: Prints the 64-byte Base58 private key ready to import into Phantom or Solflare.
- **Optional GPU Acceleration**: Bundles [`SolVanityCL-master/`](SolVanityCL-master) (OpenCL GPU vanity generator) for longer 5–6+ character targets.

---

## Quick Start

### 1. Install

```bash
git clone https://github.com/Past-Tang/solana-keygen.git
cd solana-keygen
pip install solders base58
```

### 2. Run CPU Multi-Threaded Search

```bash
# Match prefix "ABC"
python main.py -prefix ABC

# Match suffix "xyz"
python main.py -suffix xyz

# Match both prefix and suffix with 32 threads
python main.py -prefix AB -suffix CD -num_threads 32
```

### Example Output

```text
$ python main.py -prefix ABC -num_threads 16

当前进度: 1,234,567 次尝试 | 实时速度: 45,000次/秒 | 平均速度: 42,000次/秒 | 已运行: 29秒 | 预计剩余时间: 2.35分钟

==================================================
Found matching keypair after 2,345,678 attempts!
Public Key: ABCxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Private Key: 5xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
==================================================
```

### Optional: OpenCL GPU Mode (`SolVanityCL`)

```bash
cd SolVanityCL-master
pip install -r requirements.txt
python main.py --help
```

---

## CLI Options

| Flag | Type | Default | Description |
| :--- | :--- | :---: | :--- |
| `-prefix` | `string` | `None` | Desired Base58 public-key prefix (case-sensitive) |
| `-suffix` | `string` | `None` | Desired Base58 public-key suffix (case-sensitive) |
| `-num_threads` | `int` | `16` | Number of worker threads |

---

## Difficulty & ETA Reference

Solana addresses use the 58-character Base58 alphabet (excluding `0`, `O`, `I`, `l`), so expected attempts scale as $58^N$:

| Pattern Length | Expected Attempts | Estimated Time (~40K keys/s, 16 threads) |
| :---: | ---: | :--- |
| 1 char | ~58 | Instant |
| 2 chars | ~3,364 | `< 1 sec` |
| 3 chars | ~195,112 | `~5 sec` |
| 4 chars | ~11,316,496 | `~5 min` |
| 5 chars | ~656,356,768 | `~4.5 hours` |
| 6 chars | ~38,068,692,544 | `~11 days` (use GPU mode) |

---

## How It Works

```mermaid
flowchart LR
    M["main.py<br/>CLI & Monitor Thread (1 Hz)"] --> W1["Worker 1..N<br/>solders.Keypair()"]
    W1 -->|Batch every 100 keys| L["Lock-Protected Global Counter"]
    W1 -->|Prefix / Suffix Match| E["threading.Event.set()<br/>Stop All Workers & Print Base58 Keypair"]
    L --> M
```

---

## FAQ

<details>
<summary><b>What format is the output private key?</b></summary>

A Base58-encoded 64-byte Solana keypair (32-byte secret key + 32-byte public key), compatible with Phantom, Solflare, and Solana CLI tooling.

</details>

<details>
<summary><b>Why is a 5–6 character pattern slow on CPU?</b></summary>

Each extra Base58 character multiplies expected work by 58×. Increase `-num_threads`, shorten the pattern to 3–4 characters, or switch to the bundled OpenCL GPU backend (`SolVanityCL-master/`).

</details>

---

## License

Released under the [MIT License](LICENSE). Provided strictly for educational and research use.
