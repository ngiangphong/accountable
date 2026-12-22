The application has not been started yet.

## Development container

With Docker running and the Dev Containers extension installed in VS Code, open
the repository and run **Dev Containers: Reopen in Container**. The first build
installs Git, Node.js 26 with npm and npx, uv, Python 3.12 and Codex CLI.
Sign in when you first run `codex` inside the container.

The image includes Google Chrome on amd64 and Chromium on ARM64 (including
Apple Silicon). Both use the path Playwright expects for its Chrome channel.
Ports 5173 and 8000 are forwarded for Vite and FastAPI.

The container uses `ghcr.io/astral-sh/uv:python3.12-bookworm-slim` as its
base and copies Node.js and npm from the official Node image. It installs
`libatomic1` so Node can load `libatomic.so.1` on ARM64.

Playwright MCP is installed in the image and configured as a required server
for Codex inside the container. Codex launches it headlessly on startup.
Run `/mcp` in Codex to check the connection. Host settings are unchanged.

## Brand guidelines

The `brand` project skill in `.agents/skills/brand/SKILL.md` covers all UI work.
