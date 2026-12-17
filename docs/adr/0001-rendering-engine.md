# ADR 0001: Non-Chromium Rendering Engine for Windows

- **Status:** Open — no production engine selected
- **Date:** 2026-12-17
- **Decision owner:** NEXORA maintainers

## Context

NEXORA targets Windows 11 x64 and explicitly forbids Chromium, Blink, Electron, Chrome, WebView2, and Chromium-based embedded browsers. The browser must have a real rendering engine, site execution, navigational APIs, permissions, downloads, and an isolation model. A window that merely launches another browser or displays mock content does not meet this requirement.

## Findings from upstream documentation

### WebKit

The upstream WebKit ports overview states that the Windows port facilitates WebKit development and testing. The Windows build guide describes building WebKit and running its MiniBrowser, but these documents do not establish a supported, stable, production embedding SDK or a product-grade security/update contract for a third-party Windows browser.

Sources:
- https://docs.webkit.org/Ports/Introduction.html
- https://docs.webkit.org/Ports/WindowsPort.html

WebKit remains a candidate for a technical proof of concept, not an approved production dependency. Before selecting it, validate the actual embedding API, process architecture, security support, distribution terms, and ongoing update path.

### Ladybird

Ladybird is an independent engine, but its current alpha announcement offers downloads for macOS and Linux. Its project FAQ says full Windows browser support is still to come; Windows JavaScript-engine CI is not equivalent to a supported Windows browser runtime.

Sources:
- https://ladybird.org/posts/alpha/
- https://ladybird.org/

Ladybird is not a viable Windows production backend at this time. Re-evaluate when the upstream project publishes a Windows browser release with a supported integration path.

### Qt WebEngine

Qt's own documentation says Qt WebEngine integrates Chromium and uses Chromium code. It is explicitly disallowed.

Source:
- https://wiki.qt.io/QtWebEngine

### Gecko

Gecko is a non-Chromium engine, but this initial evaluation did not identify a current, supported general-purpose Windows desktop embedding SDK suitable for the required product. Android-only embedding APIs or old XULRunner-era examples are not sufficient evidence. Do not select Gecko without verifying current upstream support, licensing, security updates, and an integration contract.

## Decision

**Do not select or ship a rendering engine yet.**

Keep the engine interface modular and make the production build fail closed if no approved engine adapter is present. Do not substitute WebView2, Qt WebEngine, Electron, Chromium, Blink, an obsolete downstream WebKit fork, or a system Chrome installation.

## Acceptance criteria for a future selection

A candidate must demonstrate all of the following on Windows 11 x64:

1. Upstream-maintained engine with a current release and a documented security update process.
2. Supported product integration API, not only a standalone browser executable, test harness, automation protocol, or demo MiniBrowser.
3. A renderer/process model that isolates untrusted pages from the privileged host.
4. Supported sandboxing and origin/site isolation, or a documented safe alternative accepted by a security review.
5. Navigation, tabs/contexts, permission requests, downloads, history/session support, find-in-page, zoom, and fullscreen APIs—or explicit documented limitations.
6. HTTPS/certificate error reporting and a way to expose trustworthy security state to the UI.
7. Legal redistribution and update terms for all required binaries, codecs, and dependencies.
8. Repeatable Windows x64 CI, compatibility tests, crash-isolation tests, and a security regression suite.
9. An achievable process for shipping upstream security updates promptly.
10. Measured memory, startup, and navigation performance on representative Windows hardware.

## Consequences

- A browser shell, AI settings, and independent core services can be designed before an engine is selected, but page navigation cannot honestly be marked complete.
- The UI technology must not introduce a Chromium-based web runtime as a shortcut.
- No installer should be labelled as a working browser until the engine acceptance criteria pass.
- A custom NEXORA engine is a separate long-term research project and must not be claimed as implemented.
