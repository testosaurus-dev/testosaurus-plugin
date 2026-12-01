# Changelog

All notable changes to this plugin are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [0.1.2] - 2026-10-23

### Changed

- The key prompt, the README and `/testosaurus:setup` point to the dashboard's current places: settings → agent access → Access keys for the key, and settings → install & domains for app tokens, the snippet and allowed addresses.
- The plugin says "access key" and "allowed addresses", as the dashboard does. The `management_key` setting keeps its name, so an installed key keeps working.
- `/testosaurus:triage` says "not analyzed yet".
- The key kinds are named as in the dashboard: triage key and full-access key.

## [0.1.1] - 2026-10-16

### Fixed

- Fixed: the key setup text now points to Workspace settings > Management keys (Access: Triage).

### Changed

- The repository moved to testosaurus-dev/testosaurus-plugin. The old address redirects.

## [0.1.0] - 2026-10-11

### Added

- Plugin manifest, with a sensitive `management_key` setting and an optional `default_project` setting.
- Single-plugin marketplace (`.claude-plugin/marketplace.json`) so the repository installs with `/plugin marketplace add testosaurus-dev/testosaurus-plugin`.
- Remote HTTP MCP server entry for `https://testosaurus.dev/mcp`, with the key sent as a Bearer header built from the plugin setting.
- `/testosaurus:setup`: add the widget to Next.js (App Router, Pages Router), Vite or plain HTML apps, with a CSP check that applies changes only after a yes.
- `/testosaurus:triage`: top 10 new issues by impact, with a recommendation for each and no change without an explicit OK.
- `/testosaurus:fix`: fix the top issue on a `testosaurus/<short-issue-id>` branch, run the repository's tests, show the diff, optionally open a draft PR, and record the proposed fix.
- `/testosaurus:shipped`: record a deployed fix, optionally resolve the issue, and draft a note for the testers.
- Per-skill tool restrictions, an untrusted-content safety block in every skill that reads reports, README and THREAT-MODEL.md.
