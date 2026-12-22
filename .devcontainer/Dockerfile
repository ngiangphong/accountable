FROM node:26-bookworm-slim AS node
FROM ghcr.io/astral-sh/uv:python3.12-bookworm-slim AS base

COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY --from=node /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/npm
RUN ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
    && ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx \
    && useradd --create-home --shell /bin/bash node

RUN apt-get update \
    && apt-get install -y --no-install-recommends git curl ca-certificates libstdc++6 libatomic1 \
    && rm -rf /var/lib/apt/lists/*

RUN npm install -g @openai/codex && npm cache clean --force

RUN apt-get update \
    && apt-get install -y --no-install-recommends bubblewrap \
    && rm -rf /var/lib/apt/lists/*

USER node
ENV HOME=/home/node

FROM base AS browser
USER root
# Playwright's chrome channel looks for /opt/google/chrome/chrome on Linux.
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends fonts-liberation; \
    if [ "$(dpkg --print-architecture)" = amd64 ]; then \
        curl -fsSL https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb -o /tmp/chrome.deb; \
        apt-get install -y --no-install-recommends /tmp/chrome.deb; \
        rm /tmp/chrome.deb; \
    else \
        apt-get install -y --no-install-recommends chromium; \
        mkdir -p /opt/google/chrome; \
        ln -s /usr/bin/chromium /opt/google/chrome/chrome; \
        ln -s /usr/bin/chromium /usr/local/bin/google-chrome; \
    fi; \
    rm -rf /var/lib/apt/lists/*

RUN HOME=/root npm install -g @playwright/mcp \
    && playwright-mcp --version \
    && HOME=/root npm cache clean --force

USER node

RUN mkdir -p ~/.codex \
    && printf '%s\n' '[mcp_servers.playwright]' 'command = "playwright-mcp"' \
       'args = ["--headless", "--executable-path", "/opt/google/chrome/chrome"]' \
       'required = true' > ~/.codex/config.toml \
    && codex mcp get playwright

FROM base AS slim
