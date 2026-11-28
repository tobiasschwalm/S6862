FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

# System-Werkzeuge
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl ca-certificates jq git && \
    rm -rf /var/lib/apt/lists/*

# Node.js 22: OpenSpec 2.0.0 braucht 22.12 oder neuer, die Übungen nutzen node --test
RUN curl -fsSL https://deb.nodesource.com/setup_22.x | bash - && \
    apt-get install -y --no-install-recommends nodejs && \
    rm -rf /var/lib/apt/lists/*

# OpenSpec in der Kursversion
ARG OPENSPEC_VERSION=2.0.0
RUN npm install -g @fission-ai/openspec@${OPENSPEC_VERSION}

# Keine Nutzungsdaten und keine Update-Abfrage von OpenSpec
ENV OPENSPEC_TELEMETRY=0 \
    OPENSPEC_NO_UPDATE_CHECK=1

# Claude Code als Agent im Terminal. Anmeldung beim ersten Start mit claude
ARG CLAUDE_CODE_VERSION=2.1.322
RUN npm install -g @anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}

# Ordner für Anmeldung und Einstellungen von Claude Code. Die devcontainer.json legt ein Volume darauf,
# damit die Anmeldung einen Neubau des Containers übersteht. Der Ordner gehört vscode, das Volume erbt das.
RUN mkdir -p /home/vscode/.claude && chown vscode:vscode /home/vscode/.claude

# Playwright mit Chromium-Headless-Shell für die Browser-Tests des Grafikprogramms (Entscheidung des Autors 2026-11-28).
# Die Version muss zur Vorlage config/01-grafikprogramm.yaml passen. Der Ordner gehört vscode, damit eine
# andere Version bei Netz nachgeladen werden kann.
ARG PLAYWRIGHT_VERSION=1.65.1
ENV PLAYWRIGHT_BROWSERS_PATH=/ms-playwright
RUN npx -y playwright@${PLAYWRIGHT_VERSION} install --with-deps --only-shell chromium && \
    chown -R vscode:vscode /ms-playwright
