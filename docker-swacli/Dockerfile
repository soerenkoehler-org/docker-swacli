FROM node:26-bookworm-slim

RUN <<EOT
    apt-get update
    apt-get install -y --no-install-recommends \
        ca-certificates \
        libicu72 \
        libssl3
    rm -rf /var/lib/apt/lists/*

    npm install -g @azure/static-web-apps-cli

    mkdir /tmp/empty-context
    swa deploy /tmp/empty-context --dry-run 2>/dev/null
    rm -rf /tmp/empty-context
EOT

WORKDIR /workspace

ENTRYPOINT ["swa"]
