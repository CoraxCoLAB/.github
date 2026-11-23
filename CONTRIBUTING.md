# Contributing to Corax CoLAB

Thank you for your interest in contributing to **Corax CoLAB** open-source projects! These guidelines apply across all repositories in the [`CoraxCoLAB`](https://github.com/CoraxCoLAB) GitHub organization.

## Engineering Standards

Every contribution is expected to uphold the following baseline standards:

1. **Zero-Mock Production Code**: Production modules must never rely on mocked, stubbed, or faked cryptographic operations, hardware interfaces, or telemetry pipelines. Keep mocks strictly isolated to unit tests where external hardware or network services cannot be invoked directly.
2. **Python 3.11+**: All Python projects target **Python 3.11 or newer** with full type annotations.
3. **ARM64 & Edge-First Mindset**: Many Corax CoLAB tools run on Linux `x86_64` and `ARM64` edge nodes (such as Raspberry Pi 5). Avoid unnecessary heavy dependencies, unbounded memory allocations, or x86-only assumptions.
4. **Open Standards**: Cryptographic, telemetry, and SBOM/CBOM features should align with ratified specifications (e.g., NIST FIPS 203/204, NIST SP 800-22/90B, CycloneDX 1.6, SARIF 2.1.0, ROS 2).

## Development Workflow

### 1. Fork & Clone

Fork the target repository under `https://github.com/CoraxCoLAB/<repo>` and clone your fork locally:

```bash
git clone https://github.com/<your-username>/<repo>.git
cd <repo>
```

### 2. Environment Setup

We recommend [`uv`](https://docs.astral.sh/uv/) for fast, reproducible virtual environments, though standard `pip` is also supported:

```bash
# Using uv (recommended)
uv venv --python 3.11
source .venv/bin/activate
uv pip install -e ".[dev]"

# Or using standard pip
python3.11 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

### 3. Code Quality & Verification

Before opening a pull request, run the full quality suite locally and ensure every check passes with zero warnings or errors:

```bash
# Lint and check formatting
ruff check .
ruff format --check .

# Static type checking
mypy .

# Run the test suite
pytest
```

If you need to auto-format your changes:

```bash
ruff format .
```

### 4. Commit Conventions

We follow [Conventional Commits](https://www.conventionalcommits.org/) to keep changelogs and release automation clean:

- `feat:` — A new feature or capability
- `fix:` — A bug fix
- `security:` — A security hardening change or vulnerability fix
- `docs:` — Documentation updates
- `refactor:` — Code restructuring without behavior change
- `test:` — Adding or updating tests
- `chore:` — Build, CI, or dependency maintenance

Example:

```text
feat(bridge): enforce ML-DSA-65 signature verification on inbound MQTT frames
```

## Pull Request Process

1. Ensure your branch is up to date with `main`.
2. Add or update unit/integration tests covering your changes.
3. Update relevant documentation (`README.md`, docstrings, CLI help text) when behavior or configuration changes.
4. Complete every item in the [Pull Request Template](.github/PULL_REQUEST_TEMPLATE.md).
5. Address review feedback from maintainers cleanly.

## Licensing

Corax CoLAB repositories are licensed under **Apache License 2.0** (e.g., `pq-edge-bridge`, `qcloak-proxy`) or **MIT License** (e.g., `cbom-guard`, `qentropyd`). Check the `LICENSE` file in the specific repository you are contributing to. By submitting a pull request, you agree that your contributions will be licensed under that repository's license.
