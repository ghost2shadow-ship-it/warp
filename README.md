# Oz Skills

A curated collection of reusable [Agent Skills](https://agentskills.io) for Warp AI agents and Oz.

## What Are Agent Skills?

Agent Skills are markdown files that teach AI agents about your conventions, best practices, and workflows. When you work with agents in Warp, they automatically discover and use these skills to provide context-aware help.

Think of skills as onboarding guides that help agents understand how you work.

## How Skills Work

- **Skills live in `.agents/skills/` directories** - either in your project (`.agents/skills/`) or globally (`~/.agents/skills/`)
- **Each skill is a folder** containing a `SKILL.md` file with YAML frontmatter and markdown content
- **Warp agents automatically discover** and load skills when relevant to your current task

## Available Skills

- **[ci-fix](.agents/skills/ci-fix)** — Diagnose and fix GitHub Actions CI failures. Inspects workflow runs and logs, identifies root causes, and pushes targeted fixes.
- **[create-pull-request](.agents/skills/create-pull-request)** — Create a GitHub pull request following project conventions. Handles commit analysis, branch management, and PR creation.
- **[docs-update](.agents/skills/docs-update)** — Update user-facing documentation when code changes. Works across documentation platforms and supports monorepo and multi-repo setups.
- **[github-bug-report-triage](.agents/skills/github-bug-report-triage)** — Triage GitHub bug reports for actionability. Identifies missing information and provides constructive feedback.
- **[github-issue-dedupe](.agents/skills/github-issue-dedupe)** — Detect duplicate GitHub issues using semantic search and keyword matching.
- **[mcp-builder](.agents/skills/mcp-builder)** — Build MCP (Model Context Protocol) servers that let LLMs interact with external services, in Python (FastMCP) or Node/TypeScript.
- **[scheduler](.agents/skills/scheduler)** — Schedule on-device reminders and local actions like notifications and local scripts.
- **[seo-aeo-audit](.agents/skills/seo-aeo-audit)** — Optimize for search engine visibility, ranking, and AI citations (SEO + AEO).
- **[slack-qa-investigate](.agents/skills/slack-qa-investigate)** — Investigate and answer repository questions in read-only mode with research-backed answers.
- **[terraform-style-check](.agents/skills/terraform-style-check)** — Generate and review Terraform HCL code following HashiCorp's official style conventions.
- **[web-accessibility-audit](.agents/skills/web-accessibility-audit)** — Audit web applications for WCAG 2.0/2.1/2.2 accessibility compliance.
- **[web-performance-audit](.agents/skills/web-performance-audit)** — Audit web performance using Chrome DevTools MCP, focusing on Core Web Vitals and network optimization.
- **[webapp-testing](.agents/skills/webapp-testing)** — Test local web applications with Playwright. Verify frontend functionality, debug UI behavior, and capture screenshots.

## Using These Skills

To use a skill from this repository:

1. Copy the skill folder (e.g., `docs-update`) from `.agents/skills/` 
2. Paste it into your project's `.agents/skills/` directory, or
3. Paste it into `~/.agents/skills/` to use it across all projects

Warp will automatically detect the new skill on your next interaction.

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding skills.

## Learn More

- [Agent Skills Specification](https://agentskills.io)
- [Oz Skills Documentation](https://docs.warp.dev/agent-platform/cloud-agents/skills-as-agents)
