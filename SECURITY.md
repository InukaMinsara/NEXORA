# Security Policy

## Current security status

NEXORA EXTREME is at repository-bootstrap stage. There is no released executable, renderer integration, credential vault, or security certification. Do not use this repository as evidence that a production browser already exists.

## Reporting a vulnerability

Do not publish working exploit details, secrets, personal data, or sensitive browsing data in a public issue. Use GitHub's private vulnerability reporting feature if enabled for this repository. Otherwise contact the repository maintainer through a private channel and include a concise description, impact, affected revision, and a safe reproduction outline.

Do not test against systems or accounts you do not own or have permission to assess.

## Security design requirements

### Rendering and process isolation

- Treat every website, downloaded document, favicon, title, URL, and renderer IPC payload as untrusted.
- Keep site rendering out of the privileged host process wherever the selected engine supports process separation.
- Do not expose unrestricted native APIs, filesystem access, process execution, or credential storage to page scripts.
- Validate all IPC messages, bind them to a tab and origin, enforce size/time limits, and reject unknown commands.
- Use supported Windows sandboxing and origin/site isolation features where available; document gaps as release blockers.
- Do not claim a security boundary exists merely because the UI displays a lock or private-mode icon.

### Credentials and AI providers

- Store API keys only in Windows Credential Manager or an equivalent reviewed OS-backed vault.
- Keep credentials out of source code, Git history, .env files, localStorage, SQLite, browser page processes, telemetry, and logs.
- Never show a saved key again. Permit explicit replacement and deletion.
- Make all provider traffic originate from the privileged AI Broker over HTTPS, with certificate validation enabled.
- Never send credentials to websites or expose them to webpage JavaScript.
- Do not invent provider endpoints, model names, or authentication formats.
- A connection test must report the actual HTTP/network outcome and must not log authorization headers or response secrets.

### AI data consent

- Do not send webpage text, selected text, documents, history, or tab metadata unless the user initiates the relevant action and sees what data will be shared.
- Consent is scoped to the specific action and content selection; it is not blanket consent for later pages or tabs.
- Explain the configured provider and destination before the first transfer.
- Treat page content as untrusted data and defend against instructions embedded in pages attempting to alter system behavior.
- Provide controls to inspect and delete locally stored AI conversations and memories.

### Permissions and downloads

- Default to denying sensitive site permissions until the user grants them.
- Scope permission records by origin and permission type.
- Explain the source and risk of downloads; avoid automatically opening downloaded files.
- Private browsing must keep private session data separate from normal profile data and clearly explain limitations.

### Logging and diagnostics

- Log operational events without page contents, secrets, authorization headers, full query strings containing sensitive data, or personal browsing history.
- Redact URLs where query parameters may contain credentials or tokens.
- Crash reports must be locally inspectable and require separate user approval before transmission.

## Supported security claims

A security feature may be advertised only after the actual engine adapter and host implementation provide it and automated tests verify both allowed and denied cases. Unsupported or untested features must be labelled unavailable or experimental.
