# solana-auditor-skill
cat << 'EOF' > README.md
# Solana Security Auditor Skill

A production-grade capability extension for the Solana AI Kit (Claude Code / Codex configurations). This skill empowers the AI agent to operate as an automated security auditor specializing in Rust and Anchor program analysis.

## Features
- **Token-Efficient Architecture**: Progressively loads context using a modular routing table.
- **Deep Exploit Checklists**: Structured detection loops for Missing Signer Checks, Owner Validation, and Integer Overflows.
- **Automated Report Engine**: Compiles compliant, audit-ready markdown summaries with clear remediation steps.

## Installation & Structure

Ensure your directory matches the standard kit footprint:
```text
solana-auditor-skill/
├── README.md
└── skill/
    ├── SKILL.md
    ├── vulnerability-checklist.md
    └── report-generator.md
