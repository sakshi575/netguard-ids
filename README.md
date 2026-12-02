<div align="center">

# 🛡️ NetGuard IDS

**Lightweight, Python-Based Network Intrusion Detection & Security Toolkit**

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Security](https://img.shields.io/badge/Domain-Network%20Security-D9381E?style=for-the-badge&logo=shieldsdotio&logoColor=white)](#)
[![PCAP Analysis](https://img.shields.io/badge/Traffic-Live%20%26%20PCAP-2EA44F?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

*Real-time packet sniffing, host/port reconnaissance, and rule-based anomaly detection in a clean modular architecture.*

[Features](#-key-features) • [Architecture](#-project-architecture) • [Quick Start](#-quick-start) • [Usage](#-usage-examples) • [Testing](#-testing--validation)

</div>

---

## 📖 Overview

**NetGuard IDS** is a modular Intrusion Detection System (IDS) built in Python for security engineers, students, and researchers. It combines **active network reconnaissance**, **live packet capture**, and **offline `.pcap` forensics** to detect suspicious network behaviors and generate actionable security alerts.

---

## ✨ Key Features

| Module | Capability | Description |
| :--- | :--- | :--- |
| **`sniffer.py`** | **Packet Sniffing** | Captures live traffic from network interfaces and parses offline `.pcap` capture files. |
| **`detectors.py`** | **Threat Detection** | Evaluates packet headers and payloads against signature rules and anomaly thresholds. |
| **`scanner.py`** | **Network Scanner** | Discovers active hosts and enumerates open ports across target networks. |
| **`alerts.py`** | **Alert Engine** | Formats, prioritizes, and logs security alerts when malicious patterns trigger. |
| **`cli.py`** | **CLI Interface** | Unified command-line runner for switching between live monitoring, scanning, and PCAP replay. |

---

## 🗂️ Project Architecture

```text
netguard-ids/
├── main.py                  # 🚀 Application entry point
├── requirements.txt         # 📦 Python dependencies
├── sample_attack.pcap       # 🧪 Pre-built attack traffic capture for instant testing
├── LICENSE                  # 📄 Project license
├── netguard/                # 🧠 Core IDS package
│   ├── __init__.py
│   ├── cli.py               #    Command-line argument parser & workflow router
│   ├── sniffer.py           #    Live interface sniffing & PCAP ingestion
│   ├── scanner.py           #    Host discovery & port scanning utilities
│   ├── detectors.py         #    Intrusion detection rules & anomaly logic
│   └── alerts.py            #    Structured alert generation & reporting
└── tests/                   # ✅ Automated verification suite
    ├── make_sample_pcap.py  #    Synthetic attack traffic generator
    └── test_detectors.py    #    Unit tests for detection rules
