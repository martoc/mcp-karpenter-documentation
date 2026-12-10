# GitHub Actions Workflows

This directory contains CI/CD workflows for the MCP Karpenter Documentation Server.

## Workflows

### CI (`ci.yml`)

Runs on every push and pull request to `main`:

- **Test Job**:
  - Sets up Python 3.12 and uv
  - Installs dependencies
  - Runs linter (Ruff)
  - Runs type checker (mypy)
  - Runs tests with coverage
  - Uploads coverage reports to Codecov

- **Docker Job**:
  - Builds the Docker image
  - Tests the Docker image

### Build and Publish (`main.yml`)

Publishes the container image to the GitHub Container Registry through the
reusable `martoc/workflow-container-image` workflow (`github.yml`):

- **Triggers**:
  - Push to `main` branch → a new semantic version tag, a GitHub release and the `latest` tag

- **Multi-platform builds**:
  - `linux/amd64`
  - `linux/arm64`

- **Image tags**:
  - `ghcr.io/martoc/mcp-karpenter-documentation:latest`
  - `ghcr.io/martoc/mcp-karpenter-documentation:<version>`

## Required Secrets

None. The workflow logs in to `ghcr.io` with the workflow's `GITHUB_TOKEN`, so the
job only needs the `packages: write` permission.

## Manual Publishing

To manually build and publish:

```bash
# Log in to the GitHub Container Registry
echo "${GITHUB_TOKEN}" | docker login ghcr.io --username <github-user> --password-stdin

# Build
make docker-build

# Tag
make docker-tag

# Push
make docker-push
```

## Image Registry

Images are published to the GitHub Container Registry:
- Package: https://github.com/martoc/mcp-karpenter-documentation/pkgs/container/mcp-karpenter-documentation

## Badge

Add this badge to your README to show the latest build status:

```markdown
[![Build and Publish](https://github.com/martoc/mcp-karpenter-documentation/actions/workflows/main.yml/badge.svg)](https://github.com/martoc/mcp-karpenter-documentation/actions/workflows/main.yml)
```
