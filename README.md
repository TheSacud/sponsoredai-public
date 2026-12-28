# SponsoredAI (closed)

> **This project shut down in December 2026 and is no longer maintained. Please do not install it.**
>
> This repository is archived and kept for reference only. Older versions of the client still try to contact the project's former server, so remove them if you have them:
>
> 1. Run `npm uninstall -g @sponsoredai/cli`.
> 2. Uninstall the "SAI Credits by Sacud" extension from VS Code.
> 3. Remove any shell alias you made for `sai`, then restart your computer.
> 4. Delete the local data folder: `~/.sai` on macOS and Linux, `%APPDATA%\SAI` on Windows.

## What it was

SponsoredAI (SAI) was a client that showed one sponsor line while a coding agent, such as Claude Code or Codex, was working. Part of the sponsor revenue went to the developer whose machine showed it.

The hosted backend was a separate, private service. It is not part of this repository.

## What is in this repository

```text
src/sai/            CLI, terminal runner, local gateway, desktop overlay
vscode-extension/   VS Code extension
npm/                npm launcher and platform packages
site-v3/            former website pages
tests/              test suite, including tests for the data boundary
TRUST.md            what the client could and could not send
```

## Data boundary

The client was designed to measure how long an agent was waiting, not what the developer was working on. It sent a small set of allowed event fields and did not upload prompts, source code or terminal output. [TRUST.md](TRUST.md) describes the full boundary as it stood when the project was active.

## License

AGPL-3.0-or-later. See [LICENSE](LICENSE). Copyright © 2026 SAI.
