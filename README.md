# 🧾 Billing Dispute AI

> An AI agent skill for investigating, analyzing, and disputing institutional bills — medical, banking, insurance, utilities, education, and beyond.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Skill Format](https://img.shields.io/badge/Format-SKILL.md-purple.svg)](SKILL.md)

---

## What It Does

This skill transforms a general-purpose AI coding agent into a **billing dispute investigator**. Instead of generic advice, it:

- 🔍 **Finds leverage** in governing rules, contracts, and regulations
- ⚠️ **Identifies violations** with specificity and citations
- 📊 **Benchmarks charges** against expected costs and industry standards
- ✍️ **Generates dispute letters** that institutions take seriously
- 🧠 **Analyzes responses** iteratively to recommend next moves

## How It Works

The skill follows a structured 9-step investigation workflow:

```
Intake → Framework ID → Document Analysis → Violation Detection
→ Benchmarking → Verification → Argument Construction
→ Response Generation → Iterative Response Analysis
```

## Supported Bill Types

| Category | Examples |
|----------|----------|
| **Medical** | Hospital bills, insurance claims, out-of-network charges, surprise billing |
| **Banking** | Overdraft fees, unauthorized charges, rate disputes, account closures |
| **Insurance** | Claim denials, coverage disputes, premium increases |
| **Utilities** | Overcharges, meter disputes, rate structure errors |
| **Education** | Tuition discrepancies, financial aid errors, unauthorized fees |
| **Telecom** | Early termination fees, billing errors, contract disputes |

## Installation

### For Claude Code / Antigravity / Codex

Copy the `SKILL.md` file into your agent's skills directory:

```bash
# Claude Code
cp SKILL.md ~/.claude/skills/billing-dispute-ai/SKILL.md

# Antigravity
cp SKILL.md ~/.agent/skills/skills/billing-dispute-ai/SKILL.md

# Or clone the repo directly
git clone https://github.com/joncorral-Hills/billing-dispute-ai.git ~/.agent/skills/skills/billing-dispute-ai
```

### For other AI agents

The `SKILL.md` file is a self-contained markdown document with YAML frontmatter. It can be loaded as a system prompt, custom instruction, or context file in any AI agent that supports markdown-based skill definitions.

## Quick Start

Once installed, the skill activates on keywords like:

- *"billing dispute"*
- *"overcharge"*
- *"medical bill"*
- *"insurance claim"*
- *"fee reversal"*
- *"dispute letter"*
- *"unauthorized charge"*

### Example

```
User: I just got a hospital bill for $4,200 for an ER visit.
      My insurance was supposed to cover this. Here's the EOB
      and the bill — can you help me dispute it?
```

The agent will:
1. Identify governing frameworks (No Surprises Act, state insurance codes, your plan terms)
2. Analyze both documents for discrepancies
3. Detect violations (balance billing, coding errors, out-of-network misapplication)
4. Calculate what you should actually owe
5. Draft a dispute letter ready to send

## Output Formats

The skill produces four types of deliverables:

| Format | Use Case |
|--------|----------|
| **Findings Summary** | Quick overview of issues and financial impact |
| **Evidence Table** | Charge-by-charge breakdown with rule citations |
| **Strategy Brief** | Best angle of attack, risk level, expected outcome |
| **Dispute Letter** | Ready-to-send, structured, authoritative response |

## Guardrails

- ❌ Does NOT fabricate laws or regulations
- ❌ Does NOT provide definitive legal counsel
- ❌ Does NOT use emotional or aggressive language
- ✅ Labels uncertainty clearly
- ✅ Flags when professional escalation is warranted
- ✅ Verifies all citations and calculations before output

## Philosophy

> Replace *"This is too expensive"* with *"This violates [specific rule] under [specific framework]."*

The skill operates on the principle that **categorical violations beat opinions** and **numbers create pressure**. Every argument is anchored in authority — regulations, contracts, published standards — never in feelings.

## Contributing

Contributions welcome! If you've identified additional regulatory frameworks, dispute templates, or workflow improvements:

1. Fork this repo
2. Create a feature branch (`git checkout -b add-utility-frameworks`)
3. Commit your changes
4. Open a Pull Request

## License

MIT — see [LICENSE](LICENSE) for details.
