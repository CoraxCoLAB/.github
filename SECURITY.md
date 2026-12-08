# Security Policy

**Corax CoLAB** builds post-quantum cryptographic tooling, Linux system daemons, and edge/quantum infrastructure. We take security vulnerabilities seriously and appreciate responsible, coordinated disclosure from the security community.

## Scope

This policy applies to all repositories maintained under [`https://github.com/CoraxCoLAB`](https://github.com/CoraxCoLAB), including:

- **`pq-edge-bridge`** — Post-quantum key encapsulation (`ML-KEM-768`), digital signatures (`ML-DSA-65`), `AES-256-GCM` payload encryption, MQTT/ROS 2 transport security, and offline SQLite WAL store-and-forward persistence.
- **`cbom-guard`** — AST/X.509 cryptographic scanning, CycloneDX 1.6 CBOM generation, SARIF 2.1.0 reporting, and GitHub Action execution safety.
- **`qcloak-proxy`** — Quantum circuit obfuscation, CSPRNG qubit permutation, circuit cutting, FastAPI proxy endpoints, and `BackendV2` integration boundaries.
- **`qentropyd`** — Linux QRNG/Qiskit/`/dev/hwrng` entropy mixing, NIST SP 800-22 / 800-90B health-test gating, fail-closed `/dev/urandom` `ioctl` interactions, privilege separation, and Prometheus metrics exposure.

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Please report vulnerabilities privately using **GitHub Private Vulnerability Reporting** on the affected repository:

1. Navigate to the affected repository under `https://github.com/CoraxCoLAB/<repo>`.
2. Select the **Security** tab.
3. Click **Advisories** -> **Report a vulnerability**.

If Private Vulnerability Reporting is unavailable on a specific repository, email **[`info@coraxcolab.com`](mailto:info@coraxcolab.com)** or contact **Corax CoLAB** via [https://coraxcolab.com](https://coraxcolab.com) / Lead Developer **Pelle Nyberg** ([`@PelleNybe`](https://github.com/PelleNybe)) to establish an encrypted channel.

### What to Include

To help us triage and remediate issues quickly, please include:

- Affected repository, version/commit SHA, and platform (`x86_64` / `ARM64` / kernel version).
- A clear description of the vulnerability and its potential impact (e.g., key leakage, signature bypass, entropy degradation, privilege escalation, or denial of service).
- Minimal reproduction steps or a proof-of-concept script.
- Any suggested mitigations or patches, if available.

## Response SLAs

Corax CoLAB commits to the following response targets for valid security reports:

| Milestone | Target SLA |
| :--- | :--- |
| **Initial Acknowledgment** | Within **48 hours** |
| **Triage & Severity Assessment** | Within **7 days** |
| **Remediation Plan / Patching** | Prioritized by CVSS severity; critical cryptographic or daemon flaws addressed immediately |
| **Coordinated Public Disclosure** | Up to **90 days** from initial report, or earlier upon mutual agreement once a fix is released |

## Disclosure & Credit

We practice coordinated vulnerability disclosure. Once a fix is verified and released, we will publish a GitHub Security Advisory detailing the issue, affected versions, and upgrade instructions, and credit the reporter (unless anonymity is requested).
