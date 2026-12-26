# Cheat Sheets

A centralized collection of quick-reference guides, walkthroughs, and notes for day-to-day development work.

---

## Table of Contents

- [System Administration](#system-administration)
- [Docker](#docker)
- [Kubernetes](#kubernetes)
- [Azure](#azure)
- [Databases](#databases)
- [ASP.NET Core](#aspnet-core)
- [Programming Languages](#programming-languages)
- [AI and Productivity Tools](#ai-and-productivity-tools)
- [Linux](#linux)
- [Tools](#tools)

---

## System Administration

| Guide | Description |
|-------|-------------|
| [Windows 10 Install Sequence](dot-net-developer-installation-sequence.md) | Step-by-step post-format installation guide covering drivers, dev tools (Git, Docker, .NET SDKs, Visual Studio), Azure CLI, Kubernetes tooling, SQL Server, and communication apps |

## Docker

| Guide | Description |
|-------|-------------|
| [Docker Commands](docker/docker-commands.md) | Core Docker CLI commands - run, images, containers, exec, logs, tagging, and cleanup |
| [Docker Compose](docker/docker-compose.md) | Sample docker-compose configurations with EventStore, Postgres, RabbitMQ, Unleash, and API services |
| [Docker Health Checks](docker/health_checks.md) | Health check configurations for Postgres, RabbitMQ, Unleash, and .NET API containers |
| [Docker Concepts](docker/docker-other-keywords.md) | Docker Registry, Docker Hub vs Azure Container Registry |

## Kubernetes

| Guide | Description |
|-------|-------------|
| [kubectl Commands](Kubernetes/kubectl.md) | Port forwarding, config/context management, pod discovery, filtering, and Windows batch scripts for auto-discovery |
| [HelloWorldApp AKS Configuration: Line by Line](Kubernetes/aks-hello-world-line-by-line.md) | Verbose walkthrough of all 322 lines in the GitHub Actions workflow and Kubernetes Deployment, Service, ConfigMap, HPA, and PDB manifests |

## Azure

| Guide | Description |
|-------|-------------|
| [GitHub Actions OIDC → Azure](azure/github-actions-oidc-federated-credentials.md) | Workload identity federation with immutable subject claims - fixing `AADSTS700213`, portal and CLI setup, verification, and AKS deployment checks |
| [Azure CLI Quick Commands](azure/az_quick_commands.md) | Common `az` CLI commands for account context and Azure DevOps operations |

## Databases

| Guide | Description |
|-------|-------------|
| [MS SQL - sqlcmd](RDBMS/MS-SQL/sql-cmd-help.md) | Database existence checks and common sqlcmd operations |

## ASP.NET Core

| Guide | Description |
|-------|-------------|
| [Resilience Patterns](asp.net.core/resillence.md) | Building robust .NET 8 Web APIs with timeout and retry features |

## Programming Languages

| Guide | Description |
|-------|-------------|
| [C# vs Go](language/cSharpVsGo.md) | Language comparison - compile times, Roslyn compiler, when to use Go over C# |

## AI and Productivity Tools

| Guide | Description |
|-------|-------------|
| [Aider Setup Guide](AI/Aider/install.md) | Windows 10 setup guide for Aider AI coding assistant with Ollama integration |
| [Claude CLI Skills Implementation Guide](AI/Claude/claude_cli_skills_implementation_guide.md) | Building reusable API-to-PDF-to-Email skills for Claude Code CLI in Python and C# |
| [Clean Uninstall of Claude Code](AI/Claude/uninstall_claude_clean.md) | Complete removal of Claude Code on Windows including cached data, logs, and credentials |
| [10 GitHub Repos to Level Up Claude Code](AI/Claude/claude-code-repos.md) | Curated list of community repos for agents, skills, hooks, subagents, templates, and best practices |
| [Claude Code: Beginner to Ninja](AI/Claude/step_by_step_guide.md) | Step-by-step learning path from installation to multi-agent orchestration and custom harnesses |
| [Prompting Techniques](AI/CoPilot/prompting.md) | Zero-shot, few-shot, chain-of-thought, prompt chaining, reverse prompting, output verification, and video prompting tools |
| [GitHub Copilot Shortcuts](AI/CoPilot/shortcut_keys.md) | VS Code keyboard shortcuts for Copilot inline suggestions |

## Linux

| Guide | Description |
|-------|-------------|
| [Linux Commands Cheat Sheet](Linux/linux-commands-cheat-sheet.md) | Terminal/Bash fundamentals, reading a command line, paths, and commands 001-012 (`pwd` through `command -v`) with syntax, examples and gotchas |
| [Linux Mint Migration Guide](Linux/Guides/Linux-Mint-Migration-Guide.md) | Comprehensive guide for Windows developers migrating to Linux Mint - distro comparison, .NET development setup, IDE options, learning resources |

## Tools

| Guide | Description |
|-------|-------------|
| [GitHub CLI (`gh`) Cheat Sheet](tools/gh-cli.md) | Common `gh` commands for repos, PRs, issues, releases, and API calls |
| [Hosting Helpers](tools/hosting-helpers/list.md) | Collection of hosting and deployment helper tools |
| [ON24 Recording Download Guide](tools/streaming/e24-help/ON24_Download_Guide.md) | Download recorded live event streams from ON24 platform (e.g., O'Reilly Media) using yt-dlp and ffmpeg |
