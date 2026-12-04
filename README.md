# Belkins Homebrew Tap

Official Homebrew tap for [`zerocbom`](https://github.com/Belkins/zerocbom) — zero-egress, zero-dependency local CBOM (CycloneDX 1.7 / SARIF 2.1.0) CLI and MCP server for the December 2, 2026 NSA/CISA Post-Quantum Cryptography advisory.

## Install

```bash
brew tap Belkins/tap
brew install zerocbom
```

Or in one command:

```bash
brew install Belkins/tap/zerocbom
```

## Verify

```bash
zerocbom version
zerocbom scan . --numbers-only --format json
```
