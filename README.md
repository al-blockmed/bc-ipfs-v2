# bc-ipfs-v2

A security-patched version of [bc-ipfs](https://github.com/Wireless-Medical/bc-ipfs) — a generic IPFS client for blockchain integration (Ethereum, etc.) designed for medical data applications.

> **This is version 2.0** — a security-hardened fork of v1 that addresses all Critical and High vulnerabilities identified in the May 2026 security audit. See [SECURITY-PATCHES.md](./SECURITY-PATCHES.md) for the full changelog.

## What's New in v2

| Category | v1 | v2 |
|---|---|---|
| Node.js | 8.14 (EOL) | 20 LTS |
| Go | 1.10/1.11 (EOL) | 1.22 |
| IPFS | go-ipfs v0.4.x (EOL) | kubo v0.28.0 |
| Ethereum client | forked matr1xc0in/go-ethereum @ release/1.8 | official ethereum/go-ethereum @ v1.13.14 |
| Base Docker images | unofficial alblockmed/*:latest | official golang:1.22-alpine3.20, node:20-alpine3.20 |
| IPFS CORS | wildcard * + credentials (critical) | explicit allowlist via env var |
| web3.js | 1.0.0-beta.36 (2018 pre-release) | 4.9.0 (stable) |
| crypto-js | 3.1.9-1 (weak PRNG) | 4.2.0 |
| react-hotjar | included (HIPAA risk) | removed |
| dat P2P tool | included in prod image | removed |
| Dependabot | not configured | weekly npm + Docker scans |
| CI security | none | npm audit + Trivy + CodeQL |

## Requirements

- Docker Engine 20.10+
- Node.js 20+ and npm 10+ (for local development)

## Quick Start

### Build

```bash
BUILD_BRANCH=main ./build.sh
```

### Run (production)

```bash
./run-prod.sh
```

### Run (development)

```bash
./build-dev.sh
./run-dev.sh
# Then inside the container:
cd bc-ipfs
npm install
npm test
```

## Security

- To report a vulnerability, see [SECURITY.md](./SECURITY.md)
- For the full list of v1 vulnerabilities patched in v2, see [SECURITY-PATCHES.md](./SECURITY-PATCHES.md)

**Warning on Ethereum RPC:** Ports 8545 and 8546 are always bound to 127.0.0.1. Never expose publicly.

## License

Apache-2.0 — same as v1.
