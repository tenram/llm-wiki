# Github Skills

> Sources: Paldom, Unknown date
> Raw: [Paldom/github-skills](../../raw/claude-code-ecosystem/2026-12-23-paldom-github-skills.md)

## Overview

Paldom's `github-skills` is a collection of Agent Skills for professionalizing GitHub repositories. It combines README and documentation authoring, docs-site setup, discoverability, community health, issue and pull-request intake, repository protections, and repository auditing in installable, validated skill packages.

## Installation and Distribution

The repository supports the `skills` CLI, GitHub's `gh skill install`, Claude Code plugin installation, and copying one skill directory into a project. It targets Claude Code and other Agent Skills-compatible tools, with each skill stored under `skills/` as a single-purpose `SKILL.md` package with optional evaluation, script, and reference material.

## Skill Catalog

The eight listed skills cover:

- `readme-author`: concise, conversion-oriented README structure and project-type templates.
- `docs-author`: Diátaxis-shaped documentation with runnable examples and drift prevention.
- `docs-site`: GitHub Pages generator, deployment workflow, path, domain, and CI concerns.
- `repo-discoverability`: repository description, topics, social preview, naming, and search visibility.
- `community-health`: contributor, conduct, security, support, governance, funding, ownership, and license files.
- `issue-pr-templates`: YAML issue forms, routing, pull-request templates, and starter labels.
- `repo-protections`: rulesets, secret scanning, Dependabot, vulnerability reporting, and Actions hardening.
- `repo-audit`: scored professional-OSS checklist with findings routed to the responsible skill.

## Operating Model

The repository is agent-native. `AGENTS.md` is canonical, `CLAUDE.md` imports it, hooks validate every `SKILL.md` write, `make check` runs the validator, and CI repeats the gate for pull requests. A setup prompt can coordinate an audit, four parallel fix agents, repository protections, and a re-audit; the README says these changes remain uncommitted for review.

## Relation to Open-Source Project Init

Unlike Taylor Arndt's project-init skill, which records one person's staged open-source setup choices, `github-skills` distributes a broader set of reusable repository-maintenance skills. The collections overlap on READMEs, community files, issue intake, security, and validation, but the sources do not establish that they share a universal installation or governance standard.

## See Also

- [Anthropic Agent Skills](anthropics-skills.md)
- [Agent Skill Collections](agent-skill-collections.md)
- [Open-Source Project Init Skill](opensource-project-init.md)
- [Agent Skills Platform](../ai-agent-harnesses/agent-skills-platform.md)
