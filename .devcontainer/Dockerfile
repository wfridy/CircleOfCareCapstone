# Use the same image you wanted
FROM mcr.microsoft.com/devcontainers/python:3.12-bookworm

# 1. Switch to root to install system tools
USER root

# 2. Install Google Cloud SDK (System-wide install) - secure key handling
RUN apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        gnupg \
    && curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg | gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg \
    && echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" > /etc/apt/sources.list.d/google-cloud-sdk.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends google-cloud-sdk \
    && rm -rf /var/lib/apt/lists/*

# 3. Switch back to the 'vscode' user
USER vscode

# Install Python packages at image build time so the container arrives ready-to-use
# Use python -m pip to ensure the correct interpreter is used
RUN python3 -m pip install --upgrade pip \
    && python3 -m pip install google-adk google-adk[eval] ipython jupyter || true