# forge

Forge runs an AI coding agent on your tasks inside a Docker sandbox and opens pull requests with the result.

## Download

Get the latest version from [Releases](https://github.com/Joshua-bop/forge-releases/releases/latest).

| Platform | File |
|---|---|
| Windows 10/11 (64-bit) | `Forge-<version>-setup.exe` |
| macOS (Apple Silicon) | `Forge-<version>-arm64.dmg` |

## Before you start

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running.
- A Claude Code token: run `claude setup-token` (Pro, Max, Team or Enterprise plan), or use an Anthropic API key.
- A GitHub fine-grained token with Contents and Pull requests set to read and write on the repositories Forge should work on. Forge's Settings has a button that opens GitHub with these permissions filled in.