<div align="center">

<!-- TIPS: Ladda upp en banner (t.ex. 1280x320 px) i mappen .github/assets/ eller länka direkt till en bild på coraxcolab.com -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CoraxCoLAB/.github/main/assets/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/CoraxCoLAB/.github/main/assets/banner-light.png">
  <img alt="Corax CoLAB Banner" src="https://raw.githubusercontent.com/CoraxCoLAB/.github/main/assets/banner-dark.png" width="100%">
</picture>

# Corax CoLAB

**Intelligent Automation, Edge AI, Autonomous Robotics & Post-Quantum Security — From Silicon to Soil**

[![Website](https://img.shields.io/badge/Website-coraxcolab.com-0A66C2?style=for-the-badge&logo=google-chrome&logoColor=white)](https://coraxcolab.com)
[![Docs](https://img.shields.io/badge/Docs-coraxcolab.com%2Fen%2Fdocs-1E293B?style=for-the-badge&logo=readthedocs&logoColor=white)](https://coraxcolab.com/en/docs)
[![Open Source](https://img.shields.io/badge/Open_Source-Apache_2.0_%7C_MIT-16A34A?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](https://coraxcolab.com/en/open-source)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Corax_CoLAB-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/corax-colab)
[![YouTube](https://img.shields.io/badge/YouTube-%40CoraxCoLAB-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@CoraxCoLAB)

<br>

[🛡️ Post-Quantum Suite](#-corax-post-quantum-security-suite) •
[🤖 GAP & Autonomous Swarm](#-gap--autonomous-edge-robotics) •
[🚀 Featured Founder Repos](#-featured-projects-from-pellenybe) •
[🧰 Tech Stack](#-technology-stack--standards) •
[🧭 Governance](#-organization--community-standards)

</div>

---

**Corax CoLAB** is a deep-tech engineering lab based in Gothenburg, Sweden, building sovereign, local-first open-source infrastructure at the intersection of **post-quantum cryptography**, **sub-15ms edge AI**, and **industrial & agricultural robotics**.

> [!NOTE]
> **Looking for our full R&D portfolio?** Core organizational infrastructure lives here under **`@CoraxCoLAB`**, while foundational robotics, GAP ecosystem showcases, and experimental AI/MCP tools are actively maintained by founder Pelle Nyberg under [**`@PelleNybe`**](https://github.com/PelleNybe).

---

## 🛡️ Corax Post-Quantum Security Suite

Quantum-resilient security requires defense in depth across every layer of the compute stack—from kernel entropy generation and source-code auditing to edge telemetry and cloud quantum workloads.

```mermaid
flowchart LR
    subgraph Kernel["1. Kernel & Hardware Entropy"]
        QE["qentropyd\n(QRNG XOR-Mix + NIST 800-22/90B)"]
    end

    subgraph SupplyChain["2. Source & CI/CD Supply Chain"]
        CB["cbom-guard\n(Tree-sitter AST + CycloneDX 1.6 + SARIF)"]
    end

    subgraph Edge["3. Edge & Robotics Telemetry"]
        PQ["pq-edge-bridge\n(ML-KEM-768 + ML-DSA-65 + MQTT/ROS 2)"]
    end

    subgraph QuantumCloud["4. Cloud Quantum Workloads"]
        QC["qcloak-proxy\n(Qiskit Obfuscation + Circuit Cutting)"]
    end

    QE -->|"Hardened /dev/urandom"| PQ
    CB -->|"Audits Crypto Posture"| PQ
    CB -->|"Audits Crypto Posture"| QC
    PQ -->|"PQC-Authenticated Telemetry"| QuantumCloud
```

### Suite Overview

| Repository | Purpose | Key Capabilities & Standards | License |
| :--- | :--- | :--- | :---: |
| [**`pq-edge-bridge`**](https://github.com/CoraxCoLAB/pq-edge-bridge) | Post-Quantum Telemetry Bridge for Edge & IoT | `ML-KEM-768`, `ML-DSA-65`, `AES-256-GCM`, MQTT, ROS 2/DDS, offline SQLite WAL store-and-forward | `Apache-2.0` |
| [**`cbom-guard`**](https://github.com/CoraxCoLAB/cbom-guard) | Automated PQC Codebase Scanner & GitHub Action | Tree-sitter AST, CycloneDX 1.6 CBOM, SARIF 2.1.0, PR remediation bot, Python / C++ / Go / JS / X.509 | `MIT` |
| [**`qcloak-proxy`**](https://github.com/CoraxCoLAB/qcloak-proxy) | Privacy Proxy for Cloud Quantum Computers | CSPRNG qubit permutation, dummy-gate obfuscation, circuit cutting, FastAPI, Qiskit `BackendV2` | `Apache-2.0` |
| [**`qentropyd`**](https://github.com/CoraxCoLAB/qentropyd) | Self-Verifying Quantum Entropy Daemon for Linux | Multi-source QRNG/Qiskit/`/dev/hwrng` XOR-mixing, NIST SP 800-22 / 90B gate, fail-closed `ioctl`, Prometheus | `MIT` |

---

## 🤖 GAP & Autonomous Edge Robotics

**GAP (Green Automated Platform)** is a 100% on-premises cyber-physical orchestration platform engineered for unstructured environments—forestry, precision agriculture, and industrial inspection—with **zero cloud dependency**.

```mermaid
flowchart TB
    subgraph Mesh["B.A.T.M.A.N.-adv Layer-2 Mesh (bat0) + PQC Telemetry"]
        direction LR
        Bot["🕷️ GAPbot\n18-DOF Hexapod\nGPR/EMI & VRA"]
        Crawler["🚜 GAPcrawler\n18.5 kg Tracked\n30 kg Crane & NDT"]
        Drone["🚁 GAPdrone\n14.2 kg UAV\nWinch, FLIR & SLAM"]
    end

    subgraph Base["☀️ GAPpod — Off-Grid Base Station"]
        Power["2.4 kW Solar + <45s Pneumatic Battery Swap"]
        Core["GAP Orchestrator\nCBBA Swarm Auctioning | AAS v3.0 / RAMI 4.0"]
    end

    subgraph EdgeAI["⚡ Sub-15ms Edge AI & Sim2Real"]
        NPU["Raspberry Pi 5 + Hailo-15/8L (26 TOPS)"]
        Sim["ROS 2 Jazzy + Gazebo Harmonic"]
    end

    Bot <--> Mesh
    Crawler <--> Mesh
    Drone <--> Mesh
    Mesh <--> Core
    NPU --> Bot
    NPU --> Drone
    Sim -.->|"Sim2Real Transfer"| Core
```

### The 4-Unit Autonomous Swarm

| Unit | Platform Class | Key Payload & Capabilities |
| :--- | :--- | :--- |
| **🕷️ GAPbot** | 18-DOF Bionic Hexapod | Unstructured terrain navigation, STANAG 4680 SFCW GPR/EMI demining & Variable Rate Application (VRA) |
| **🚜 GAPcrawler** | 18.5 kg Tracked Manipulator | Heavy-duty field intervention with 30 kg crane capacity & Ultrasonic Non-Destructive Testing (NDT) |
| **🚁 GAPdrone** | 14.2 kg MTOW Autonomous UAV | 5.5 kg magnetic airlift winch, FLIR thermal imaging & FAST-LIO2 LiDAR SLAM |
| **☀️ GAPpod** | Autonomous Off-Grid Base Station | 2.4 kW solar microgrid, local compute hub & `<45s` pneumatic battery swap |

<p align="center">
  <img src="https://github.com/CoraxCoLAB/.github/blob/59daaafddc4d41213ffb5122e977ec357b127f09/assets/GAPbot_in_forest.jpeg" width="24%" alt="GAPbot" />
  <img src="https://github.com/CoraxCoLAB/.github/blob/b5149e08402b98f55ee20e9a78cd5a73b8718cd3/assets/GAPcrawler_in_vent_duct.jpeg" width="24%" alt="GAPcrawler" />
  <img src="https://github.com/CoraxCoLAB/.github/blob/b5149e08402b98f55ee20e9a78cd5a73b8718cd3/assets/coraxcolab_web_hero_forestry_poster.webp" width="24%" alt="GAPdrone" />
  <img src="https://github.com/CoraxCoLAB/.github/blob/b5149e08402b98f55ee20e9a78cd5a73b8718cd3/assets/coraxcolab_web_gappod_hotswap.png" width="24%" alt="GAPpod" />
</p>

---

## 🚀 Featured Projects from `@PelleNybe`

In addition to the repositories hosted directly in this organization, core GAP showcases, Edge AI architectures, and MCP tooling are developed and published under founder [**`@PelleNybe`**](https://github.com/PelleNybe):

<div align="center">
<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/PelleNybe/CoraxCoLABs-GAP-GreenAutomatedPlatform---GAPbot">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=PelleNybe&repo=CoraxCoLABs-GAP-GreenAutomatedPlatform---GAPbot&theme=tokyonight&hide_border=true&bg_color=0D1117" alt="GAP & GAPbot Showcase" />
      </a>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/PelleNybe/Crypto-MCP-Server---by-Corax-CoLAB">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=PelleNybe&repo=Crypto-MCP-Server---by-Corax-CoLAB&theme=tokyonight&hide_border=true&bg_color=0D1117" alt="Crypto MCP Server" />
      </a>
    </td>
  </tr>
  <!-- TIPS: Duplicera en <tr>...</tr>-rad här om du vill lägga till fler repon från github.com/PelleNybe -->
</table>
</div>

| Project (`@PelleNybe`) | Domain | Highlights |
| :--- | :--- | :--- |
| [**`CoraxCoLABs-GAP-GreenAutomatedPlatform---GAPbot`**](https://github.com/PelleNybe/CoraxCoLABs-GAP-GreenAutomatedPlatform---GAPbot) | Edge AI & Robotics | Public showcase of the GAP orchestration platform, hexapod robotics & Sim2Real architecture |
| [**`qaegis`**](https://github.com/PelleNybe/qaegis) | Quantum-Secured Edge AI | Unifies NIST PQC (`ML-KEM`/`ML-DSA`/`SLH-DSA`), adaptive AI firewalls & QRNG Merkle audit logs |
| [**`Crypto-MCP-Server---by-Corax-CoLAB`**](https://github.com/PelleNybe/Crypto-MCP-Server---by-Corax-CoLAB) | AI Agents & Web3 | Model Context Protocol (MCP) orchestrator for multi-agent market intelligence & Web3 workflows |

---

## 🧰 Technology Stack & Standards

<div align="center">

**Robotics, Edge AI & Hardware**  
![ROS 2](https://img.shields.io/badge/ROS_2-Humble_%7C_Jazzy-22314E?style=flat-square&logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-Harmonic-F58113?style=flat-square&logo=gazebo&logoColor=white)
![Raspberry Pi 5](https://img.shields.io/badge/Raspberry_Pi_5-ARM64-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![Hailo NPU](https://img.shields.io/badge/Hailo--8L_%2F_15-26_TOPS_Edge_AI-0F766E?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-Ubuntu_%7C_Kernel-E95420?style=flat-square&logo=linux&logoColor=white)

**Cryptography, Protocols & Standards**  
![NIST PQC](https://img.shields.io/badge/NIST-FIPS_203_%7C_204-6B21A8?style=flat-square)
![CycloneDX](https://img.shields.io/badge/CycloneDX-1.6_CBOM-0A66C2?style=flat-square)
![MQTT](https://img.shields.io/badge/MQTT-Telemetry-660066?style=flat-square&logo=eclipse-mosquitto&logoColor=white)
![Qiskit](https://img.shields.io/badge/Qiskit-Quantum_Proxy-6929C4?style=flat-square&logo=qiskit&logoColor=white)
![AAS](https://img.shields.io/badge/AAS_v3.0-RAMI_4.0-334155?style=flat-square)

**Languages & Quality Gates**  
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-Systems-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Services-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Store--and--Forward-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Ruff & Mypy](https://img.shields.io/badge/Quality-ruff_%7C_mypy_%7C_pytest-16A34A?style=flat-square)

</div>

<details>
<summary><strong>🔬 Our Engineering Philosophy (Click to expand)</strong></summary>

- **Zero-Mock Production Code**: We ship real implementations, real cryptographic primitives, and deterministic hardware/protocol integrations—never stubbed pipelines or simulated security guarantees in production paths.
- **ARM64 & Edge-First Optimization**: Every daemon, bridge, and inference pipeline is designed to run reliably on constrained edge targets (such as Raspberry Pi 5 and industrial ARM64 nodes) with predictable memory, CPU, and disk footprints.
- **Open Standards & Compliance as Code**: We build directly against peer-reviewed and regulatory specifications, including **NIST FIPS 203** (ML-KEM), **NIST FIPS 204** (ML-DSA), **NIST SP 800-22 / 800-90B**, **CycloneDX 1.6**, **SARIF 2.1.0**, **AAS v3.0 / RAMI 4.0**, **ROS 2 Jazzy**, **ISO 13849-1 PL d**, **EU Cyber Resilience Act (CRA)**, **EU AI Act**, and **EUDR (EU 2023/1115)**.
- **Strict Quality Gates**: All Python repositories enforce Python 3.11+, `ruff` linting/formatting, strict `mypy` type checking, and `pytest` verification.

</details>

<details>
<summary><strong>🌍 Operational Verticals, GAP ForestFlow & Regulatory Compliance (Click to expand)</strong></summary>

Corax CoLAB deploys sovereign cyber-physical systems across four core verticals (**Industry**, **Infrastructure**, **Agritech & Forestry**, and **Emergency Response / Dual-Use Defense**):

- **GAP ForestFlow & EUDR Compliance**: Precision forestry automation aligning field telemetry with **EUDR (EU 2023/1115)**, **StanForD 2010**, **EU CSRD**, and **Web3 / JSON-LD** digital passports ([Forestry Vertical](https://coraxcolab.com/en/enterprise/forestry)).
- **Industry 4.0 & Infrastructure**: **AAS v3.0 / RAMI 4.0** digital twins, **SAP S/4HANA** predictive maintenance integration, and Ultrasonic NDT / 10 Hz Hazmat inspection ([Solutions & Use Cases](https://coraxcolab.com/en/gap/use-cases)).
- **Emergency Response & Humanitarian Demining**: Off-grid swarm coordination with 36.8°C LWIR thermal Search & Rescue and **NATO STANAG 4680** SFCW GPR/EMI demining ([Platform Overview](https://coraxcolab.com/en/gap) · [Benchmarks](https://coraxcolab.com/en/gap/benchmarks) · [Customer Cases](https://coraxcolab.com/en/gap/cases)).

</details>
---

## 🧭 Organization & Community Standards

All repositories under **Corax CoLAB** inherit organization-wide governance, security, and contribution standards:

| Document | Scope |
| :--- | :--- |
| 📜 [**Contributing Guidelines**](https://github.com/CoraxCoLAB/.github/blob/main/CONTRIBUTING.md) | Python 3.11+, `uv`/`pip`, `ruff`, `mypy`, `pytest`, and Conventional Commits |
| 🔐 [**Security Policy**](https://github.com/CoraxCoLAB/.github/blob/main/SECURITY.md) | Coordinated vulnerability disclosure & SLAs for cryptographic and daemon code |
| 🤝 [**Code of Conduct**](https://github.com/CoraxCoLAB/.github/blob/main/CODE_OF_CONDUCT.md) | Contributor Covenant v2.1 |
| 💬 [**Support & Consulting**](https://github.com/CoraxCoLAB/.github/blob/main/SUPPORT.md) | Community channels, industrial R&D collaborations & commercial inquiries |

---

## 👤 Creators & Contact

<div align="center">

**Corax CoLAB** — Gothenburg, Sweden  
Founded & led by **Pelle Nyberg** ([`@PelleNybe`](https://github.com/PelleNybe) · [LinkedIn](https://www.linkedin.com/in/pellenyberg))

[![Email](https://img.shields.io/badge/Contact-info%40coraxcolab.com-0A66C2?style=flat-square&logo=gmail&logoColor=white)](mailto:info@coraxcolab.com)
[![Website](https://img.shields.io/badge/Web-coraxcolab.com-1E293B?style=flat-square&logo=google-chrome&logoColor=white)](https://coraxcolab.com)
[![Articles](https://img.shields.io/badge/Insights-Articles-0F766E?style=flat-square&logo=bookstack&logoColor=white)](https://coraxcolab.com/en/aktuellt/artiklar)
[![Podcast](https://img.shields.io/badge/Media-Podcast-6B21A8?style=flat-square&logo=spotify&logoColor=white)](https://coraxcolab.com/en/aktuellt/podcast)
[![X](https://img.shields.io/badge/X-%40Corax__CoLAB-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/Corax_CoLAB)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Corax_CoLAB-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/corax-colab)
[![YouTube](https://img.shields.io/badge/YouTube-%40CoraxCoLAB-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@CoraxCoLAB)

</div>
