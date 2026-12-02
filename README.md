# codespace

Minimal Debian-based development container for web app development (Node/TS, browser extensions, Playwright e2e), optimized for rootless Podman and Docker.

## Included

- zsh + oh-my-zsh (robbyrussell theme)
- Node.js 24 + npm, pnpm (via corepack), bun
- Playwright Chromium (installed on postCreate when the project uses it)
- gh CLI
- act (GitHub Actions local runner)
- Docker CLI (for act runtime)
- Build essentials: gcc, g++, make, cmake (for native npm modules)
- prek (pre-commit)

## Design & Optimization

- **Base Distribution**: Debian Bookworm (`debian:bookworm-slim`).
- **Node-first**: Node.js 24 via NodeSource, pnpm pinned via corepack, bun via npm global.
- **Lifecycle hooks**: `codespace-post-create` / `codespace-post-start` live on `PATH` (`/usr/local/bin`) so any devcontainer can call them; they install JS deps (bun → pnpm → npm, by lockfile), Playwright Chromium when `playwright` is a dependency, and prek hooks.
- **Runtime user**: `vscode` (uid 1000, passwordless sudo, zsh + oh-my-zsh).

## Configuration & Overrides

- `act` is configured from repository `.actrc` via `.devcontainer/postCreate.sh`.
- Add local overrides by copying `.actrc.override.example` to `.actrc.override`.

## Usage

1. Open this repository in VS Code / Codespaces (rebuilding the container under Podman or Docker).
2. The post-create hook runs automatically to validate all installed tool versions.

## Verification Checks

Run these in the container terminal to verify all toolchains:

```bash
zsh --version
node --version
pnpm --version
bun --version
act --version
gh --version
```