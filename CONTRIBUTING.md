# Contributing

Thanks for helping build NEXORA EXTREME.

## Project status

The repository began empty and currently contains project documentation only. There is no approved production rendering engine or application build yet. Contributions must preserve the non-Chromium requirement.

## Before opening a pull request

1. Read README.md, ARCHITECTURE.md, SECURITY.md, and the engine decision record.
2. Keep changes focused and explain the user-visible impact.
3. Add automated tests for behavior and regression fixes.
4. Update documentation and CHANGELOG.md when behavior or project status changes.
5. Do not add secrets, private API keys, personal credentials, machine-specific paths, or user browsing data.
6. Do not introduce Electron, Chromium, Blink, WebView2, Qt WebEngine, or a hidden Chrome dependency.
7. Do not describe a prototype or untested integration as production-ready.

## Engine integration contributions

An engine proposal must include:

- Upstream project and exact version/commit.
- Evidence of supported Windows x64 integration and redistribution terms.
- Process model and available sandbox/origin isolation controls.
- Update/security maintenance plan.
- Supported navigation, permission, download, find, zoom, and content-extraction APIs.
- Automated smoke, compatibility, crash-isolation, and security tests.
- Known limitations and a rollback strategy.

A standalone browser process, automation attachment, test runner, or MiniBrowser launch is not by itself an embedded engine integration.

## Secrets

Provider keys must never be committed. Use fake test fixtures and mock HTTP servers for tests. Local developer credentials belong in the operating-system credential vault, not in repository files.

## Commits and branches

Use focused commits with messages such as:

- feat: add permission broker
- fix: reject invalid engine IPC messages
- docs: record engine evaluation
- test: cover provider timeout handling

Do not force-push shared branches or rewrite repository history. Pull requests should include test results and any unverified behavior.
