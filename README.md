# Claude Interview Skills

[![Discord](https://img.shields.io/badge/Discord-Join%20Server-7289da?style=flat&logo=discord&logoColor=white)](https://discord.gg/7xsxU4ZG6A)

Structured interview and brainstorming skills for [Claude Code](https://claude.ai/code).

## Installation

```bash
# Add the marketplace
/plugin marketplace add neonwatty/claude-interview-skills

# Install to your project
/plugin install claude-interview-skills@claude-interview-skills --scope project
```

## Skills

| Skill | Trigger | Description |
|-------|---------|-------------|
| **feature-interview** | "new feature", "plan a feature", "interview me about [feature]" | Deep Q&A about requirements, UI/UX, edge cases, and tradeoffs — produces an implementation plan |
| **bug-interview** | "found a bug", "let's work on this bug", "interview me about [bug]" | Systematic bug diagnosis through probing questions — produces an investigation/fix plan |
| **think-through** | "think through [idea]", "help me think about [project]" | Socratic exploration of technical ideas, products, and tools — continues until well-explored, then summarizes |

## How It Works

These skills use a structured interview approach: instead of jumping to implementation, they ask probing questions to deeply understand what you're trying to do. This produces better plans with fewer missed requirements.

### Feature Interview

Say "I want to create a new feature" or "interview me about [feature]" and the skill will:

1. Ask about the problem being solved and target users
2. Probe technical implementation details and edge cases
3. Explore UI/UX decisions and tradeoffs
4. Continue until the feature is fully understood
5. Write a detailed implementation plan

### Bug Interview

Say "found a bug" or "interview me about [bug]" and the skill will:

1. Ask about reproduction steps and environment
2. Probe patterns — when does it happen vs. not?
3. Explore impact and related functionality
4. Continue until the bug is well-characterized
5. Write a detailed investigation and fix plan

### Think Through

Say "think through [idea]" and the skill will:

1. Ask about the problem, target users, and market
2. Explore technical approach and architecture
3. Discuss tradeoffs, risks, and viability
4. Continue the Socratic dialogue until the idea is well-explored
5. Produce a written summary with proposed directions

## Related Plugins

- [claude-qa-skills](https://github.com/neonwatty/claude-qa-skills) — QA testing pipeline (workflow generation, execution, Playwright CI)
- [claude-dev-skills](https://github.com/neonwatty/claude-dev-skills) — Developer workflow automation (validation, PR creation)
