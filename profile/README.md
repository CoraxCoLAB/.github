<div align="center">

# Corax CoLAB

**Intelligent Automation, Edge AI, Robotics & Post-Quantum Security — From Silicon to Soil**

[![Website](https://img.shields.io/badge/Website-coraxcolab.com-0A66C2?style=for-the-badge&logo=google-chrome&logoColor=white)](https://coraxcolab.com)
[![Focus](https://img.shields.io/badge/Focus-Post--Quantum_Security-6B21A8?style=for-the-badge&logo=shield&logoColor=white)](#-corax-post-quantum-security-suite)
[![Edge AI](https://img.shields.io/badge/Edge_AI_%26_Robotics-ROS_2_%7C_Hailo--8L-0F766E?style=for-the-badge&logo=ros&logoColor=white)](#-engineering--mission)
[![Platform](https://img.shields.io/badge/Platform-Linux_%7C_ARM64-E95420?style=for-the-badge&logo=linux&logoColor=white)](#-engineering--mission)
[![Open Source](https://img.shields.io/badge/Open_Source-Apache_2.0_%7C_MIT-16A34A?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](#-corax-post-quantum-security-suite)

</div>

---

**Corax CoLAB** is a deep-tech engineering lab based in Gothenburg, Sweden, building resilient open-source infrastructure at the intersection of **post-quantum cryptography**, **autonomous edge AI**, and **industrial & agricultural robotics**.

---

## 🛡️ Corax Post-Quantum Security Suite

Quantum-resilient security requires defense in depth across every layer of the compute stack—from kernel entropy generation and source-code auditing to edge telemetry and cloud quantum workloads.

```mermaid
flowchart LR
    subgraph Kernel["1. Kernel & Hardware Entropy"]
        QE["qentropyd\n(QRNG XOR-Mix + NIST 800-22/90B)"]
    end

    subgraph SupplyChain["2. Source & CI/CD Supply Chain"]
        CB["cbom-guard\n(Tree-sitter AST + CycloneDX 1.6 CBOM + SARIF)"]
    end

    subgraph Edge["3. Edge & Robotics Telemetry"]
        PQ["pq-edge-bridge\n(ML-KEM-768 + ML-DSA-65 + MQTT/ROS 2)"]
    end

    subgraph QuantumCloud["4. Cloud Quantum Workloads"]
        QC["qcloak-proxy\n(Qiskit Obfuscation + Circuit Cutting)"]
    end

    QE -->|"Hardened /dev/urandom"| PQ
    CB -->|"Audits Cryptographic Posture"| PQ
    CB -->|"Audits Cryptographic Posture"| QC
    PQ -->|"PQC-Authenticated Edge Data"| QuantumCloud
```

### Suite Overview

| Repository | Purpose | Key Capabilities & Standards | License |
| :--- | :--- | :--- | :--- |
| [**`pq-edge-bridge`**](https://github.com/CoraxCoLAB/pq-edge-bridge) | Post-Quantum Telemetry Bridge for Edge & IoT | `ML-KEM-768`, `ML-DSA-65`, MQTT, ROS 2, SQLite store-and-forward | `Apache-2.0` |
| [**`cbom-guard`**](https://github.com/CoraxCoLAB/cbom-guard) | Automated PQC Codebase Scanner & GitHub Action | Tree-sitter AST, CycloneDX 1.6 CBOM, SARIF, Python / C++ / Go / JS / X.509 | `MIT` |
| [**`qcloak-proxy`**](https://github.com/CoraxCoLAB/qcloak-proxy) | Privacy Proxy for Cloud Quantum Computers | Qiskit obfuscation, circuit cutting, FastAPI, `BackendV2` plugin | `Apache-2.0` |
| [**`qentropyd`**](https://github.com/CoraxCoLAB/qentropyd) | Self-Verifying Quantum Entropy Daemon for Linux | QRNG XOR-mixing, NIST SP 800-22 / 90B gate, `ioctl`/paranoid `/dev/urandom`, Prometheus | `MIT` |

---

## ⚙️ Engineering & Mission

<details>
<summary><strong>🔬 Our Engineering Philosophy</strong></summary>

- **Zero-Mock Production Code**: We ship real implementations, real cryptographic primitives, and deterministic hardware/protocol integrations—never stubbed pipelines or simulated security guarantees in production paths.
- **ARM64 & Edge-First Optimization**: Every daemon, bridge, and inference pipeline is designed to run reliably on constrained edge targets (such as Raspberry Pi 5 and industrial ARM64 nodes) with predictable memory, CPU, and disk footprints.
- **Open Standards Alignment**: We build directly against peer-reviewed and ratified specifications, including **NIST FIPS 203** (ML-KEM), **NIST FIPS 204** (ML-DSA), **NIST SP 800-22 / 800-90B**, **CycloneDX 1.6**, **SARIF 2.1.0**, and **ROS 2**.
- **Strict Quality Gates**: All Python repositories enforce Python 3.11+, `ruff` linting/formatting, strict `mypy` type checking, and `pytest` verification.

</details>

<details>
<summary><strong>🌱 Broader Deep Tech & AgTech Mission</strong></summary>

Beyond post-quantum security tooling, Corax CoLAB engineers sovereign, local-first cyber-physical systems—**from silicon to soil**:

- **GAP (Green Automated Platform)**: 100% on-premises orchestration platform with decentralized CBBA swarm task auctioning, kernel-level **B.A.T.M.A.N.-adv** Layer-2 mesh (`bat0`), **AAS v3.0 / RAMI 4.0** digital twins, and **ROS 2 Jazzy + Gazebo Harmonic** Sim2Real pipelines.
- **4-Unit Autonomous Swarm**: **GAPbot** (18-DOF bionic hexapod with STANAG 4680 SFCW GPR/EMI demining & VRA), **GAPcrawler** (18.5 kg tracked manipulator with 30 kg crane & Ultrasonic NDT), **GAPdrone** (14.2 kg MTOW UAV with 5.5 kg magnetic airlift winch, FLIR thermal & FAST-LIO2 SLAM), and **GAPpod** (2.4 kW solar off-grid base station with <45s pneumatic battery swap).
- **Sub-15ms Edge AI**: Deploying computer vision and sensor fusion on **Raspberry Pi 5** and **Hailo-15/8L** NPUs (26 TOPS) with zero cloud dependency.
- **More Open Source**: Explore the public GAP Ecosystem showcase ([`CoraxCoLABs-GAP-GreenAutomatedPlatform---GAPbot`](https://github.com/PelleNybe/CoraxCoLABs-GAP-GreenAutomatedPlatform---GAPbot)) and [`Crypto-MCP-Server---by-Corax-CoLAB`](https://github.com/PelleNybe/Crypto-MCP-Server---by-Corax-CoLAB).

</details>

---

## 🧭 Organization & Community Standards

All repositories under **Corax CoLAB** inherit organization-wide governance, security, and contribution standards:

- 📜 [**Contributing Guidelines**](https://github.com/CoraxCoLAB/.github/blob/main/CONTRIBUTING.md) — Python 3.11+, `uv`/`pip`, `ruff`, `mypy`, `pytest`, and Conventional Commits
- 🔐 [**Security Policy**](https://github.com/CoraxCoLAB/.github/blob/main/SECURITY.md) — Coordinated vulnerability disclosure & SLAs for cryptographic and daemon code
- 🤝 [**Code of Conduct**](https://github.com/CoraxCoLAB/.github/blob/main/CODE_OF_CONDUCT.md) — Contributor Covenant v2.1
- 💬 [**Support & Consulting**](https://github.com/CoraxCoLAB/.github/blob/main/SUPPORT.md) — Community channels and commercial inquiries

---

## 👤 Creators & Leadership

- **Organization**: [Corax CoLAB](https://coraxcolab.com) — Gothenburg, Sweden ([Docs](https://coraxcolab.com/en/docs) · [Open Source](https://coraxcolab.com/en/open-source) · [`info@coraxcolab.com`](mailto:info@coraxcolab.com))
- **Founder & Lead Developer**: Pelle Nyberg ([GitHub: `@PelleNybe`](https://github.com/PelleNybe) · [LinkedIn](https://www.linkedin.com/in/pellenyberg))
- **Channels**: [LinkedIn](https://www.linkedin.com/company/corax-colab) · [X (`@Corax_CoLAB`)](https://x.com/Corax_CoLAB) · [YouTube (`@CoraxCoLAB`)](https://www.youtube.com/@CoraxCoLAB)
