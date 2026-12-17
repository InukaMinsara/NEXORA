# Implementation Status

Last reviewed: 2026-12-17

This status is intentionally conservative. A checked box means the work exists in the repository and has been verified; a planned design is not an implementation.

## Repository and documentation

- [x] Create repository README.
- [x] Record architecture boundaries.
- [x] Record security requirements.
- [x] Record contribution workflow.
- [x] Record initial changelog.
- [x] Record engine-readiness gate.
- [ ] Select a production-supported non-Chromium Windows engine.

## Application

- [ ] Native desktop executable.
- [ ] First-launch API configuration screen.
- [ ] OS credential vault integration.
- [ ] Browser process and renderer process.
- [ ] Working navigation and tabs.
- [ ] History, bookmarks, sessions, downloads.
- [ ] Permissions, private browsing, clear-data workflows.
- [ ] Find-in-page, zoom, fullscreen, context menus, shortcuts.
- [ ] Extension host.

## AI

- [ ] OpenAI-compatible provider client.
- [ ] Manual AbhiBots-compatible provider configuration (no assumed endpoint or model).
- [ ] Connection test and provider switching.
- [ ] Consent broker for webpage/document data.
- [ ] THINK, RESEARCH, MEMORY, READER, SEARCH, ORGANIZER, GUARD, WORKSPACE modules.
- [ ] Source references and multilingual behavior.

## Verification and release

- [ ] Unit and integration tests.
- [ ] Renderer isolation and permission tests.
- [ ] Windows x64 CI.
- [ ] Reproducible packaged build.
- [ ] Windows installer.
- [ ] Release documentation and signed artifacts.

## Current blocker

The production rendering-engine integration is unresolved. The official WebKit documentation characterizes the Windows port as a development/testing port. Ladybird's current alpha release is for macOS and Linux and its project FAQ says Windows browser support is still forthcoming. A Chromium-based substitute is prohibited by project requirements. See docs/adr/0001-rendering-engine.md.

The GitHub integration can edit repository content but cannot inspect the developer's D:/Nexora directory, local Git status, installed dependencies, GPU/CPU/RAM, or run a Windows build on that machine. Those checks remain unperformed.
