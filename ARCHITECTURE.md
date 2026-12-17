# NEXORA EXTREME — Architecture

**Status:** Proposed architecture, not yet implemented.  
**Target:** Windows 11 x64.  
**Invariant:** No Chromium, Blink, Electron, WebView2, or hidden Chrome dependency.

## 1. Architecture principles

1. The browser shell and rendering engine are separate modules with a versioned boundary.
2. Untrusted website content never receives native-process privileges or AI credentials.
3. Web content is handled by a renderer process isolated from the privileged host wherever the selected engine supports it.
4. Security and privacy controls are enforced below the UI layer; UI toggles are not security boundaries.
5. Every AI transfer of webpage content requires a user-initiated, visible consent action.
6. An engine capability is advertised only when the selected adapter implements and tests it.
7. The engine is an upstream project dependency, not a NEXORA-authored engine. NEXORA must not claim ownership of it.

## 2. Proposed logical components

| Component | Responsibility | Trust level |
|---|---|---|
| NEXORA Host | Window lifecycle, profile selection, menus, app updates | Privileged |
| Browser Coordinator | Tabs, sessions, navigation orchestration, engine lifecycle | Privileged |
| Engine Adapter | Maps NEXORA commands and events to one engine integration | Privileged boundary |
| Renderer Process | Parses and executes site content | Untrusted |
| Permission Broker | Per-origin permission prompts and persisted decisions | Privileged |
| Download Manager | Download destination, confirmation, file metadata, safe opening | Privileged |
| Data Store | History, bookmarks, settings, sessions, metadata | Privileged |
| Credential Vault | OS-protected provider secrets | Privileged |
| AI Broker | Provider requests, consent checks, redaction, source metadata | Privileged |
| AI Modules | THINK, RESEARCH, MEMORY, READER, SEARCH, ORGANIZER, GUARD, WORKSPACE | No direct OS or secret access |

The UI technology is intentionally not locked until the rendering/runtime integration is proven. A TypeScript UI is acceptable only if it can be hosted without introducing a Chromium-based runtime. A native UI is the fallback.

## 3. Rendering adapter contract

The application core must depend on a small interface rather than on WebKit, Gecko, or another engine's internal types. The eventual contract should cover:

- Engine identity, version, license, and declared capabilities.
- Profile and renderer lifecycle.
- Tab creation, navigation, back, forward, reload, and stop.
- Title, URL, loading, favicon, and security-state events.
- Find-in-page and zoom, when supported.
- Fullscreen requests and permission requests.
- Download requests and completion events.
- Explicit, bounded page-text extraction following a consent token.
- Crash reporting and renderer termination.

The adapter must return an explicit unsupported result for capabilities it cannot implement. It must not emulate security features in the UI.

### Engine readiness gate

No engine adapter may be called production-ready until it passes the criteria in docs/adr/0001-rendering-engine.md. An adapter that only launches a standalone browser process or test MiniBrowser does not count as an embedded browser integration.

## 4. Process and data boundaries

- The privileged host owns settings, credentials, permission decisions, browser database access, and AI requests.
- Site renderers receive only the minimum IPC required for their tab.
- IPC messages use typed schemas, validate origin and tab identity, enforce size limits, and reject unknown message kinds.
- Renderer-originated requests never supply arbitrary filesystem paths or credential identifiers.
- The renderer cannot call AI providers directly.
- The renderer cannot read the host's SQLite database or Windows Credential Manager.
- Renderer crashes must not terminate the host or corrupt session state.

The precise process model and sandbox policy depend on the selected engine's supported Windows integration. Any unsupported isolation primitive must be documented as a release blocker, not described as enabled.

## 5. Persistent storage

Use a versioned local database for browser metadata, with profile-scoped records for:

- Bookmarks and bookmark folders.
- History (disabled in private sessions).
- Tabs and restorable sessions.
- Downloads metadata.
- Site permissions.
- Search engine definitions and browser preferences.
- AI conversation metadata and user-approved memory.

Provider secrets do not belong in SQLite, JSON settings, environment files, logs, crash dumps, or UI state. Store secrets in Windows Credential Manager (or a reviewed OS-backed equivalent); store only a non-secret credential reference and provider metadata in normal settings.

Private browsing must use an isolated, ephemeral profile store and avoid writing private-session history, cookies, or cache to the persistent profile. Operating-system artifacts such as files the user explicitly downloads are outside that guarantee and must be explained in the UI.

## 6. AI architecture

The AI Broker is the only module allowed to perform provider network requests. It accepts a typed task and a consent record, then obtains a credential from the OS vault.

### Provider configuration

Store these non-secret fields as ordinary application settings:

- User-visible provider label.
- API base URL.
- Model identifier.
- Compatibility mode.
- Active-provider selection.

Store the API key in Windows Credential Manager, keyed by a generated opaque identifier. The key is write-only in the UI after saving: display only a masked status, never the original value.

OpenAI-compatible requests use the configured base URL, model name, and documented compatibility mode. The application must not invent AbhiBots URLs, model IDs, or non-standard authentication headers. The AbhiBots entry is a manual setup profile where the user enters the actual values supplied by that provider.

### AI modules

Each module has its own input/output schema and unit tests:

- **THINK:** conversational assistance using only user-provided context.
- **RESEARCH:** gathers material from pages the user explicitly selects; outputs source references.
- **MEMORY:** saves, lists, exports, and deletes user-approved memories.
- **READER:** summarizes or explains the current page after consent.
- **SEARCH:** helps formulate or interpret searches; search transport is separate.
- **ORGANIZER:** proposes tab groups; applying changes requires user approval.
- **GUARD:** explains permissions and privacy indicators; it does not promise perfect phishing detection.
- **WORKSPACE:** manages research notes, selected sources, and reports.

Page text is untrusted input, never executable instruction. AI features must identify the source pages used and must not silently upload all tabs, history, or selected documents.

## 7. Functional milestones

1. **Bootstrap:** repository policy and architecture decisions.
2. **Engine proof of concept:** validate a supported, non-Chromium Windows embedding path and isolation.
3. **Native shell:** app lifecycle, onboarding, settings, and diagnostics.
4. **Browser core:** tabs, navigation, history, bookmarks, sessions.
5. **Privacy/security:** permissions, safe downloads, private profiles, clear-data workflows.
6. **AI foundation:** provider configuration, OS credential storage, consent broker.
7. **AI modules:** ship independently tested capabilities in small increments.
8. **Release engineering:** reproducible Windows x64 builds, installer, signing strategy, update strategy.

## 8. Quality gates

A feature is complete only when it has implementation, tests, error handling, documentation, and an honest capability declaration. Security-sensitive features additionally require threat-model review and tests for denied/invalid requests. A green CI run does not prove a browser engine is secure or standards-compliant.
