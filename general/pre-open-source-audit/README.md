# pre-open-source-audit

An adversarial AI-agent skill for auditing Web3 / JS / TS repositories before open-sourcing or public deployment. It goes beyond static code review to inspect `node_modules`, full Git history, build artifacts, lockfiles, third-party licenses, CI workflows, and live headless browser runtime behavior.

## Overview

This skill runs a structured, read-only 6-phase audit and produces a prioritized blocker report before any code changes are made:

1. **Wallet, Signing & Crypto Safety** — Verify connect/sign/transfer flows, inspect installed adapter defaults in `node_modules`, enforce testnet allowlists, and catch leaked signed transactions or pairing URIs.
2. **Dev/Debug Exposure & Network Boundaries** — Catch production debug tools (`vConsole`, sourcemaps), `0.0.0.0` dev server bindings, leaked mock configs in `dist/`, and unpinned/unverified CDN scripts.
3. **Secrets & Full Git History Privacy** — Scan both the working tree and all reachable Git commits/blobs for keys, tokens, `.env` files, personal emails, and internal URLs while filtering false positives.
4. **Third-Party Code, Licenses & Assets** — Audit vendored bundles, inspect `node_modules` `LICENSE*` files (including Reown/WalletConnect Community License and copyleft terms), and verify logo/trademark rights.
5. **Supply Chain, Lockfile & Dependency Audit** — Verify `--frozen-lockfile` installs, run prod and full dependency vulnerability audits, and identify broken tests or leftover imports.
6. **Build Artifacts, CI & Live Browser Verification** — Inspect `dist/` / `.next/`, review CI and governance docs (`SECURITY.md`, `CONTRIBUTING.md`, `THIRD_PARTY_NOTICES.md`), and verify every page/tab in headless Chrome.

## Target Projects

| | |
|---|---|
| **Scope** | General Web3 dApps, demo apps, wallet integrations, and JS/TS SDK repositories |
| **Package Managers** | pnpm, npm, or yarn |
| **Mode** | Read-only audit (report first; no files modified without approval) |

## Prerequisites

- Git CLI
- Node.js and project package manager (`pnpm` / `npm` / `yarn`)
- Headless browser tooling (e.g., Chrome / Playwright) for Phase 6 runtime verification

## Usage

### With an AI Coding Agent

Copy this skill folder into your project's skills directory:

```bash
cp -r /path/to/skills/general/pre-open-source-audit .claude/skills/
```

Then invoke the agent with a request such as:

```text
Run a pre-open-source and pre-deployment audit on this repository.
```

### Manual Use

Open [SKILL.md](./SKILL.md) and work through Phases 1–6 sequentially, compiling all verified findings into the 4-section report template.

## Report Output

Every audit produces a structured report containing:

1. **Blockers Before Open-Sourcing** (security, secrets/history privacy, licensing, broken install/tests)
2. **Blockers Before Public Deployment** (mainnet/UX safety, prod artifacts, CDN/SRI, CI/docs)
3. **Dependency Audit Table** (package, severity, prod/dev scope, advisory ID, fixed version availability)
4. **Verification Scope & Blind Spots** (exact commands run, runtime browser results, untestable areas)

## License

[MIT](../../LICENSE)
