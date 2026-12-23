# Open-Source Project Init Skill

> Sources: Taylor Arndt, Unknown date
> Raw: [opensource-project-init](../../raw/claude-code-ecosystem/2026-12-23-opensource-project-init.md)

## Overview

Taylor Arndt's `opensource-project-init` skill turns a working folder into a GitHub open-source project through an explicit, staged checklist. It combines repository safety checks, accessible documentation, community files, licensing, CI, visibility, topics, and releases, while requiring the requested scope and leaving decisions such as public visibility and licensing with Taylor.

## Workflow

The skill starts with inspection: read the project, check GitHub name availability, scan for secrets, and add a language-appropriate `.gitignore`. It creates the repository privately under `taylorarndt`, commits each setup piece, and reports what remains rather than silently applying the entire checklist.

README guidance prioritizes an origin story, honest tested-versus-untested platform status, contributing information, accessible contributor imagery, and a license link. Accessibility is a design constraint throughout: avoid decorative characters, provide real image alt text, use labelled YAML issue forms instead of Markdown templates, and write output that works when read aloud.

## Repository Surfaces

The recommended GitHub surface includes:

- YAML forms for bugs and feature requests, with a platform-test form only for untested platforms.
- A configuration that disables blank issues and routes security reports privately.
- A pull-request template asking what changed, why, and how it was tested.
- Project-specific `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `SUPPORT.md`.
- An MIT license only when requested, with copyright assigned to Taylor for personal projects.

## Verification and Publication

CI earns its place when the README claims support for platforms or versions not tested by hand. The skill favors an end-to-end smoke test, a throwaway state directory, read-only `contents` permissions, and no unnecessary workflows or secrets. A first run should be watched and investigated before the README claims support or displays a CI badge.

Publication is a separate decision. Only after Taylor asks should the repository become public, receive roughly ten to twelve descriptive topics, or enable private vulnerability reporting. Before a release, the tag must match the version reported by the code. Release notes should state what the project is, what changed, tested platform status, and installation instructions without emoji.

## Governing Principle

The skill separates mechanical setup from irreversible choices. It can complete the requested piece, but must list missing pieces and surface decisions such as public visibility, license selection, billing locks, and machine-local commit identity.

## See Also

- [Anthropic Agent Skills](anthropics-skills.md)
- [Agent Skill Collections](agent-skill-collections.md)
- [Github Skills](github-skills.md)
