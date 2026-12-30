---
name: pre-open-source-audit
description: Perform an adversarial pre-open-source and pre-deployment audit of a Web3/JS/TS repository — inspecting source code, node_modules, full Git history, build outputs, lockfiles, licenses, CI, and live headless browser runtime — and produce a structured blocker report without modifying files. Use before open-sourcing a repo, publishing a demo/dApp, or deploying to production.
---

# Pre-Open-Source & Pre-Deployment Audit

Perform an adversarial pre-open-source and pre-deployment audit of the target repository. Do not stop at surface-level code review — inspect `node_modules`, full Git history, build outputs (`dist/` / `.next/`), lockfiles, CI workflows, third-party licenses, and live runtime behavior.

## Operating Rules

1. **Read-only by default**: Do **not** modify repository files during the audit. Produce the full report first so the maintainer can review and approve fixes.
2. **Evidence or drop**: Report only verified findings backed by exact `file:line` references and real command outputs. Never report unverified guesses.
3. **Distinguish true positives from noise**: Separate genuine secrets, license blockers, and runtime breaks from benign artifacts (e.g., public testnet addresses, WalletConnect explorer wallet IDs, bitmaps).
4. **Record blind spots explicitly**: Document anything you could not verify (e.g., physical hardware wallet signing, external dashboard/domain allowlist settings).

---

## Audit Phases

### Phase 1: Wallet, Signing & Crypto Safety

- Trace every `connect`, `signMessage`, `signTypedData`, `signTransaction`, transfer, contract deploy/call, and `switchChain` flow.
- Inspect installed wallet adapter packages inside `node_modules` (e.g., default `chainId`, network resolution, fallback RPCs) to confirm implicit defaults cannot silently target Mainnet.
- Verify demos and sample apps enforce explicit testnet allowlists by default, confirm the connected wallet chain matches the target RPC/node network before broadcasting, and clearly display chain, amount, recipient, and gas/fee warnings to users.
- Flag any console logs, error handlers, or UI outputs that expose:
  - Broadcastable raw signed transactions
  - WalletConnect / Reown pairing URIs (which carry symmetric encryption keys)
  - Private keys, mnemonics, or session/auth tokens

### Phase 2: Dev/Debug Exposure & Network Boundaries

- Check for debug tooling left active in production builds (e.g., `vConsole`, query-parameter debug toggles, exposed sourcemaps, verbose logging).
- Inspect dev server host bindings (flag `0.0.0.0` or `--host` defaults that expose local dev servers to the LAN).
- Verify whether local or gitignored mock configs, test fixtures, or QA-only files get copied into production `dist/` or `.next/` outputs.
- Audit all external `<script>`, CDN, and `importmap` URLs for:
  - Pinned immutable versions (no `@latest` or unpinned major/minor tags)
  - Valid MIME types
  - Subresource Integrity (`integrity="..."` / SRI) hashes or self-hosting

### Phase 3: Secrets & Full Git History Privacy

- Scan **both** the working tree **and** all reachable Git commits/blobs (`git log --all`, author/committer names and emails, deleted historical files) for:
  - Personal emails or internal employee identifiers
  - API keys, RPC provider keys, registry tokens, OAuth/session secrets
  - `.env` files, mnemonics, private keys, keystores
  - Internal hostnames, staging URLs, or private endpoints
- Clearly separate real leaks from false positives (e.g., WalletConnect explorer wallet IDs, icon bitmaps/base64 assets, well-known public testnet addresses or zero addresses).

### Phase 4: Third-Party Code, Licenses & Assets

- Detect any hand-copied or vendored third-party bundles (e.g., `public/*.umd.js`, minified JS/CSS) and verify upstream origin, exact version, and intact copyright/license headers.
- Inspect `LICENSE*` files inside `node_modules` for non-permissive, copyleft, or custom commercial/attribution clauses — including:
  - Reown / WalletConnect Community License (e.g., Section 2(a) notice and branding clauses)
  - `AGPL`, `SSPL`, `BSL`, `GPL`, or custom source-available licenses
- Audit images, wallet logos, brand marks, and framework starter icons for license/trademark ownership, and verify whether the repository's root `LICENSE` scope is accurately stated (and whether a `THIRD_PARTY_NOTICES.md` is needed).

### Phase 5: Supply Chain, Lockfile & Dependency Audit

- Verify a clean install using `--frozen-lockfile` (detect config/override mismatches between `package.json`, workspace config, and lockfile).
- Run `pnpm audit` (or `npm audit` / `yarn audit`) for **both** all dependencies and production-only dependencies (`--prod`); record package name, severity, prod vs. dev scope, advisory ID, and whether a patched version exists on npm.
- Check for stale or failing tests, dead scripts, broken workspace references, or monorepo leftover imports.

### Phase 6: Build Artifacts, CI & Live Browser Verification

- Run all lint and build scripts; inspect the generated output directories (`dist/`, `.next/`, etc.) directly for leaked files, broken asset paths, or unexpected bundles.
- Review CI workflows (`.github/workflows/*`) for working directories, Node/pnpm version pinning, minimal `permissions`, and frozen lockfile installs.
- Check governance and repository health files (`SECURITY.md`, `CONTRIBUTING.md`, `THIRD_PARTY_NOTICES.md`, `LICENSE`).
- Start each app (dev server and/or production preview) and load **every page and tab** in headless Chrome / Playwright; report:
  - Uncaught exceptions and console errors
  - Failed network requests (4xx/5xx/CORS)
  - Blocked scripts (CORS, SRI mismatch, wrong MIME type)
  - Runtime availability of required globals/polyfills (such as `window.Buffer`)

---

## Required Output Format

Deliver the final audit report using the following 4 sections:

### 1. Blockers Before Open-Sourcing
Confirmed issues that must be resolved before making the repository public:
- Security vulnerabilities and wallet/signing flaws
- Secrets, internal URLs, or personal data in working tree or Git history
- Licensing, attribution, or vendored third-party code/asset issues
- Broken frozen installs or failing test suites

Each finding must include: **Location (`file:line` or commit hash)**, **Evidence (command/runtime output)**, **Impact**, and **Recommended Fix**.

### 2. Blockers Before Public Deployment
Confirmed issues that must be resolved before deploying publicly:
- Mainnet safety / UX confirmation gaps
- Production artifact leaks or debug exposure
- CDN / SRI / MIME / CORS issues
- Domain allowlists, CI hardening, and missing governance docs

### 3. Dependency Audit Table

| Package | Severity | Scope (prod / dev) | Advisory ID | Fixed Version Available on npm |
| ------- | -------- | ------------------ | ----------- | ------------------------------ |
| `...`   | `...`    | `prod` / `dev`     | `GHSA-...`  | Yes (`x.y.z`) / No             |

### 4. Verification Scope & Blind Spots
- Exact commands executed (install, lint, test, build, audit, history scans)
- Headless browser pages/tabs tested and observed console/network results
- Explicit list of blind spots that could **not** be verified (e.g., physical hardware wallet signing, live WalletConnect/Reown dashboard domain allowlists, external deployment secrets)

---

## Completion Checklist

- [ ] Wallet, signing, and `node_modules` adapter defaults inspected
- [ ] Dev/debug flags, host bindings, and external CDN/SRI URLs checked
- [ ] Working tree and full reachable Git history scanned; false positives filtered
- [ ] Vendored bundles, `node_modules` licenses, and static assets audited
- [ ] Clean `--frozen-lockfile` install and prod/all dependency audits executed
- [ ] Lint, build outputs, CI workflows, and governance docs reviewed
- [ ] Every app page/tab verified in headless browser at runtime
- [ ] Report delivered in the 4-section format with no repository files modified
