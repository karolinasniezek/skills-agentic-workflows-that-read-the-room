# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog
- github.com/github/awesome-copilot

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.

## Recent developer updates

- **December 26, 2026 — Broader secret scanning coverage.** GitHub can now detect Anthropic OAuth credentials, Baseten API keys, LogicMonitor SCIM tokens, and Stone Pagamentos transaction API keys. When push protection is enabled, Anthropic OAuth credentials are blocked by default. [Read the GitHub Changelog update](https://blog.github.com/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/).
- **December 21, 2026 — Faster Git transfers for large repositories.** Git 2.98 adds opt-in incremental connectivity checks that can reduce the work required for pushes and fetches, and improves access to repositories that share object storage. It also previews upcoming Git 3.0 defaults for SHA-256, reftable, and Rust-based builds. [Read the GitHub Blog post](https://blog.github.com/open-source/git/highlights-from-git-2-98/).
- **December 18, 2026 — Project-specific CodeQL checks.** Teams that need more than the default security queries can use advanced Code Scanning setup, a custom configuration file, and repository-specific CodeQL queries to find vulnerability patterns unique to their codebase. [Read the GitHub Blog guide](https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/).

## Workflow examples to learn from

- The [Daily Issues Report workflow](https://github.com/github/awesome-copilot/blob/main/workflows/daily-issues-report.md) shows how to schedule a weekday summary of new, resolved, and stale issues.
- The [Relevance Check workflow](https://github.com/github/awesome-copilot/blob/main/workflows/relevance-check.md) shows how a maintainer-only slash command can assess whether an issue or pull request is still actionable before a human decides what to do next.
- Browse the full [GitHub workflow catalog](https://awesome-copilot.github.com/workflows/) for additional examples to adapt to a repository's needs.
