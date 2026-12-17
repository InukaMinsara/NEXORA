# NEXORA EXTREME

**Beyond Browsing. Beyond Intelligence.**

NEXORA EXTREME is an independent Windows desktop browser project. Its non-negotiable requirement is a non-Chromium rendering engine.

## Project status

The repository was empty when the project bootstrap began. The current repository contains the project record and architecture/security documentation. It is **not** a working browser release.

A production browser runtime has not yet been selected. The upstream WebKit Windows port is documented as a development/testing port, while Ladybird's current alpha does not yet ship a Windows browser. Chromium-based options (including Qt WebEngine and WebView2) are explicitly out of scope.

No feature should be described as implemented until it has an implementation and passing tests. See [ARCHITECTURE.md](ARCHITECTURE.md), [SECURITY.md](SECURITY.md), [implementation status](docs/STATUS.md), and the [rendering-engine decision record](docs/adr/0001-rendering-engine.md).

## Requirements

- Windows 11 x64
- A supported, independently maintained, non-Chromium browser engine
- Native application process separated from untrusted web content
- AI credentials stored in Windows credential storage, never in web content or localStorage
- AI page access only after explicit, per-action user consent

## Development

Read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing changes. The engine acceptance criteria in the architecture decision record are a release gate, not optional suggestions.

The .env.example file contains non-secret metadata only. API keys must be stored in Windows Credential Manager by the desktop host once that component is implemented.

## License

No license has been selected yet. Until one is added, all rights are reserved by the copyright holder.
