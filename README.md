# NEXORA EXTREME

**Beyond Browsing. Beyond Intelligence.**

NEXORA EXTREME is an independent Windows desktop browser project. Its non-negotiable requirement is a non-Chromium rendering engine.

## Project status

The repository was empty when the project bootstrap began. This initial commit establishes the project record; it is **not** a working browser release.

A production browser runtime has not yet been selected. The upstream WebKit Windows port is documented as a development/testing port, while Ladybird's current alpha does not yet ship a Windows browser. Chromium-based options (including Qt WebEngine and WebView2) are explicitly out of scope.

No feature should be described as implemented until it has an implementation and passing tests. See [ARCHITECTURE.md](ARCHITECTURE.md) and the engine decision record when available.

## Requirements

- Windows 11 x64
- A supported, independently maintained, non-Chromium browser engine
- Native application process separated from untrusted web content
- AI credentials stored in Windows credential storage, never in web content or localStorage
- AI page access only after explicit, per-action user consent

## Repository

See the project documentation for architecture, security expectations, development workflow, and current limitations.

## License

No license has been selected yet. Until one is added, all rights are reserved by the copyright holder.
