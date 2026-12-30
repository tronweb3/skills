# Web3 Skills

A curated collection of reusable AI-agent skills distilled from real-world Web3 development. Each skill encodes a proven, end-to-end workflow — complete with templates, checklists, and reference code — so common engineering tasks can be executed consistently and efficiently.

## What is a Skill?

A **skill** is a structured set of instructions and templates that an AI coding agent (e.g. GitHub Copilot, Claude) can follow to perform a multi-step engineering task autonomously. Think of it as a runbook that has been refined through actual development iterations.

Each skill folder contains:

| File          | Purpose                                                                   |
| ------------- | ------------------------------------------------------------------------- |
| `SKILL.md`    | Main workflow definition — phases, variable substitution table, checklist |
| `references/` | Code templates, doc templates, and integration guides                     |

## Available Skills

| Skill                                                                    | Target Project                                                       | Description                                                                                                                                                            |
| ------------------------------------------------------------------------ | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [evm-add-wallet-adapter](./tronwallet-adapter/evm-add-wallet-adapter/)   | [tronwallet-adapter](https://github.com/tronweb3/tronwallet-adapter) | Add a new EVM-compatible wallet adapter end-to-end: requirements → plan → implementation → tests → registration → docs → demo integration                              |
| [tron-add-wallet-adapter](./tronwallet-adapter/tron-add-wallet-adapter/) | [tronwallet-adapter](https://github.com/tronweb3/tronwallet-adapter) | Add a new native TRON wallet adapter end-to-end: provider research → requirements → plan → implementation → tests → registration → docs → demo integration             |
| [wallet-e2e-testing](./tronwallet-adapter/wallet-e2e-testing/)           | [tronwallet-adapter](https://github.com/tronweb3/tronwallet-adapter) | Automated E2E wallet testing with Playwright + mock provider injection: connect, sign, switch chain, events — 41 tests across EVM & TRON adapters                      |
| [audit-logic-bugs](./tronwallet-adapter/audit-logic-bugs/)               | [tronwallet-adapter](https://github.com/tronweb3/tronwallet-adapter) | Audit a package or directory for semantic defects — lifecycle, async cleanup, state-machine and cancellation bugs — reporting only findings reproduced by running code |
| [pre-open-source-audit](./general/pre-open-source-audit/)                | General (Web3 / JS / TS repos)                                       | Adversarial pre-open-source and pre-deployment audit covering wallet/crypto safety, full Git history privacy, licenses, lockfiles, build outputs, CI, and live headless browser checks |

## How to Use

### With VS Code + GitHub Copilot

1. Copy the desired skill folder into your project's `.claude/skills/` (or `.github/copilot/skills/`) directory.
2. The AI agent will automatically detect and invoke the skill when your request matches the skill's trigger patterns.
3. Alternatively, reference the skill explicitly in your prompt.

### With Other AI Agents

The skill files are plain Markdown with clearly defined phases, templates, and placeholder variables. Any AI coding assistant can follow them — just point it at the `SKILL.md` file.

### Manual Use

Each `SKILL.md` is also a perfectly good human-readable runbook. Follow the phases sequentially, substituting the placeholder variables (e.g. `{{WALLET_NAME}}`, `{{WALLET_URL}}`) with your actual values.

## Project Structure

```
skills/
├── README.md                          # This file
├── general/                           # Cross-project Web3 / JS / TS skills
│   └── pre-open-source-audit/         # Pre-open-source & pre-deployment security/compliance audit
│       ├── README.md                  # Usage & audit scope overview
│       └── SKILL.md                   # Skill definition for AI agents
└── tronwallet-adapter/                # Skills for the tronwallet-adapter project
    ├── evm-add-wallet-adapter/        # Add a new EVM wallet adapter
    │   ├── SKILL.md                   # Workflow definition
    │   └── references/                # Templates and guides
    │       ├── code-adapter.md
    │       ├── code-metadata.md
    │       ├── code-mock-provider.md
    │       ├── code-package-json.md
    │       ├── code-tests.md
    │       ├── code-tsconfig.md
    │       ├── code-utils.md
    │       ├── code-vitest.md
    │       ├── demo-integration.md
    │       ├── docs-readme.md
    │       ├── plan-template.md
    │       └── require-template.md
    ├── tron-add-wallet-adapter/       # Add a new native TRON wallet adapter
    │   ├── README.md                  # Detailed usage & design notes
    │   ├── SKILL.md                   # Workflow definition
    │   └── references/                # Templates and guides
    │       ├── detection-patterns.md
    │       ├── code-adapter.md
    │       ├── code-utils.md
    │       ├── code-package-json.md
    │       ├── code-tests.md
    │       ├── code-tsconfig.md
    │       ├── code-vitest.md
    │       ├── demo-integration.md
    │       ├── docs-readme.md
    │       ├── plan-template.md
    │       └── require-template.md
    ├── wallet-e2e-testing/            # Automated E2E wallet testing
    │   ├── README.md                  # Detailed usage & architecture docs
    │   ├── SKILL.md                   # Skill definition for AI agents
    │   ├── references/                # Mock provider specs & templates
    │   │   ├── evm-mock-provider.md
    │   │   ├── tron-mock-provider.md
    │   │   └── add-new-wallet.md
    │   └── scripts/
    │       └── run-tests.sh           # One-command test runner
    └── audit-logic-bugs/              # Audit code for lifecycle/state-machine logic bugs
        └── SKILL.md                   # Skill definition for AI agents
```

## Contributing

Contributions are welcome! To add a new skill:

1. Create a folder under the appropriate project directory (e.g. `tronwallet-adapter/<skill-name>/`).
2. Write a `SKILL.md` with clear phases, a variable substitution table, and a completion checklist.
3. Place all code/doc templates in a `references/` subfolder.
4. Add a `README.md` to the skill folder explaining usage and prerequisites.
5. Update this root README to list the new skill.

### Quality Guidelines

- All content must be in **English**.
- Do **not** include sensitive information (API keys, personal paths, credentials).
- Templates should use `{{PLACEHOLDER}}` syntax for project-specific values.
- Each skill should be self-contained and reproducible.

## License

[MIT](./LICENSE)
