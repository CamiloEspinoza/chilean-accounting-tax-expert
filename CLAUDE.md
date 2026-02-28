# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Claude Code skills workspace** that aggregates specialized skills for accounting and tax expertise. Skills are installed via `npx skills` and stored in `.agents/skills/`, with symlinks in `.claude/skills/`.

## Installed Skills

- **ifrs-accounting-standards-advisor** — IFRS standards analysis with scope-first discipline, recognition/measurement guidance, policy drafting, and audit-ready triage
- **skill-creator** — Create, evaluate, benchmark, and iteratively improve skills with quantitative metrics
- **find-skills** — Discover and install skills from the ecosystem (`npx skills find`)
- **using-superpowers** — Meta-skill enforcing skill-first workflow

## Skills CLI Commands

```bash
npx skills find [query]          # Search for skills
npx skills add <owner/repo>     # Install a skill
npx skills check                 # Check for updates
npx skills update                # Update all skills
```

## Skill Creator Commands (Python)

All scripts run from within the skill-creator skill directory (`.agents/skills/skill-creator/`):

```bash
# Run evaluations with baselines
python -m scripts.run_eval --eval-set evals.json --skill-path <path> --model claude-opus-4-6

# Aggregate benchmark results
python -m scripts.aggregate_benchmark <workspace>/iteration-N --skill-name <name>

# Optimize skill description triggering
python -m scripts.run_loop --eval-set trigger-eval.json --skill-path <path> --model claude-opus-4-6 --max-iterations 5

# Package skill for distribution
python -m scripts.package_skill <path/to/skill-folder>
```

## Architecture

### Skill Structure

Each skill follows progressive disclosure:
```
skill-name/
├── SKILL.md          # Frontmatter (name, description) + instructions
├── references/       # Loaded on demand (topic maps, schemas, templates)
├── scripts/          # Python tooling (evals, benchmarks)
├── agents/           # Subagent instructions (grader, comparator, analyzer)
└── assets/           # Templates, HTML viewers
```

### Key Patterns

- **Progressive disclosure**: Metadata always in context; SKILL.md body loads on trigger; references/scripts load on demand
- **Scope-first discipline** (IFRS advisor): Always test scope applicability before jumping to measurement or recognition
- **Explicit judgment separation**: Facts vs assumptions, evidence vs estimates, policies vs error corrections
- **Blind evaluation**: skill-creator uses separate grader/comparator/analyzer agents with with-skill vs without-skill baselines
- **Iterative improvement loop**: Draft → test → benchmark → review → improve → repeat, tracked in `history.json`

### Configuration

- **skills-lock.json** — Pins installed skills to specific git SHAs for reproducibility
- **.claude/settings.local.json** — Restricts Bash tool to symlink operations (`ln:*`)
