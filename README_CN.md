<div align="center">

<img src="assets/logo.svg" alt="Solana Keygen Generator" width="680"/>

# Solana Vanity Keygen

**Solana Ed25519 靓号密钥对生成器（Python 多线程 + 可选 OpenCL GPU 加速）**

<p>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.8%2B-3776ab?style=flat-square&logo=python&logoColor=white" alt="Python"/></a>
  <a href="https://solana.com/"><img src="https://img.shields.io/badge/Solana-Ed25519_Base58-14f195?style=flat-square" alt="Solana Ed25519"/></a>
  <img src="https://img.shields.io/badge/Backend-solders_(Rust)_+_OpenCL-f97316?style=flat-square" alt="solders + OpenCL"/>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-eab308?style=flat-square" alt="License: MIT"/></a>
</p>

<p>
  <a href="README.md">English</a> | <strong>简体中文</strong>
</p>

<p>
  <a href="#快速开始">快速开始</a> ·
  <a href="#命令行参数">命令行参数</a> ·
  <a href="#搜索难度参考">难度参考</a> ·
  <a href="#并发搜索架构">架构原理</a> ·
  <a href="#常见问题">常见问题</a>
</p>

</div>

---

> [!CAUTION]
> **私钥安全提醒**：生成的私钥是钱包资产的唯一凭证。强烈建议在**离线环境**运行重要钱包的靓号生成，并及时清理终端历史记录。

## 项目概述

基于 `solders`（Solana Rust SDK 的 Python 绑定）实现的 Solana Ed25519 靓号地址生成工具：

- **前后缀灵活匹配**：支持公钥前缀、后缀或前后缀组合匹配（Base58 区分大小写）。
- **低锁竞争多线程**：默认 16 线程并行搜索，每累计 100 次批量更新全局计数器。
- **实时速度与 ETA**：每秒刷新尝试次数、实时/平均算力与基于 $(1/58)^N$ 的预计剩余时间。
- **即拿即用私钥**：输出标准 64 字节 Base58 私钥，可直接导入 Phantom / Solflare。
- **可选 GPU 加速**：内置第三方 OpenCL 版本 [`SolVanityCL-master/`](SolVanityCL-master) 应对 5～6 位以上长靓号。

---

## 快速开始

### 1. 安装依赖

```bash
git clone https://github.com/Past-Tang/solana-keygen.git
cd solana-keygen
pip install solders base58
```

### 2. 运行 CPU 多线程版本

```bash
# 生成以 "ABC" 开头的公钥
python main.py -prefix ABC

# 生成以 "xyz" 结尾的公钥
python main.py -suffix xyz

# 同时指定前后缀并开启 32 线程
python main.py -prefix AB -suffix CD -num_threads 32
```

### 运行输出示例

```text
$ python main.py -prefix ABC -num_threads 16

当前进度: 1,234,567 次尝试 | 实时速度: 45,000次/秒 | 平均速度: 42,000次/秒 | 已运行: 29秒 | 预计剩余时间: 2.35分钟

==================================================
Found matching keypair after 2,345,678 attempts!
Public Key: ABCxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Private Key: 5xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
==================================================
```

### 可选：GPU 加速版本 (`SolVanityCL`)

```bash
cd SolVanityCL-master
pip install -r requirements.txt
python main.py --help
```

---

## 命令行参数

| 参数 | 类型 | 默认值 | 说明 |
| :--- | :--- | :---: | :--- |
| `-prefix` | `string` | `None` | 公钥前缀（Base58，不含 `0`/`O`/`I`/`l`） |
| `-suffix` | `string` | `None` | 公钥后缀（Base58） |
| `-num_threads` | `int` | `16` | 并发线程数 |

---

## 搜索难度参考

| 条件总长度 | 预期尝试次数 | 16 线程 (~40K/s) 预计耗时 |
| :---: | ---: | :--- |
| 1 位 | ~58 | 瞬间 |
| 2 位 | ~3,364 | `< 1 秒` |
| 3 位 | ~195,112 | `~5 秒` |
| 4 位 | ~11,316,496 | `~5 分钟` |
| 5 位 | ~656,356,768 | `~4.5 小时` |
| 6 位 | ~380 亿 | `~11 天`（建议改用 GPU 版本） |

---

## 并发搜索架构

```mermaid
flowchart LR
    M["main.py<br/>参数解析 & 1Hz 状态监控"] --> W["工作线程 1..N<br/>solders.Keypair()"]
    W -->|每 100 次批量加锁累加| C["全局尝试计数器"]
    W -->|命中前缀/后缀| E["threading.Event.set()<br/>停止全部线程并输出 Base58 密钥对"]
    C --> M
```

---

## 常见问题

<details>
<summary><b>输出的私钥格式是什么？</b></summary>

Base58 编码的 64 字节完整密钥（前 32 字节私钥 + 后 32 字节公钥），可直接导入 Phantom、Solflare 等主流 Solana 钱包。

</details>

<details>
<summary><b>搜索太慢怎么加速？</b></summary>

可调高 `-num_threads`、将前后缀总长度控制在 3～4 位以内，或切换至 `SolVanityCL-master/` 使用 OpenCL GPU 加速。

</details>

---

## 许可证与免责声明

本项目基于 [MIT License](LICENSE) 开源，仅供学习与研究使用，请妥善保管生成的私钥。
