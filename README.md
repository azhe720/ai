# IT Solution Architecture Workspace

A remote code repository for **IT Infrastructure & Solution Architects**, designed to support AI-assisted architecture work in Cursor. This project provides shared rules, security guardrails, and quality checks so architecture deliverables stay consistent, safe, and production-aware.

## Purpose

This workspace is the canonical home for:

- **HLD / LLD** architecture designs (Mermaid, PlantUML, OpenAPI specs)
- **Infrastructure as Code** (Terraform, Ansible, Kubernetes manifests)
- **Presales & consulting** artifacts (RFP analysis, solution outlines, risk assessments)
- **Operations knowledge** (SOPs, incident postmortems, runbooks)
- **AI collaboration rules** that keep Cursor aligned with senior architect practices

Security and production availability are treated as first-class concerns — not afterthoughts.

## Repository Structure

| File | Description |
|------|-------------|
| `.cursorrules` | Project-level AI assistant rules for senior IT infrastructure architecture work |
| `.gitignore` | Excludes secrets, IaC state files, OS/editor noise, and build caches |
| `.pre-commit-config.yaml` | Automated checks before every commit |

## Security & Quality Guardrails

### Git ignore policy

- **Tracked**: `.cursorrules`, `.cursor/` (team-shared AI rules)
- **Blocked**: `.env`, `*.pem`, `*.key`, Terraform state, local editor settings

### Pre-commit hooks

| Layer | Tools | Checks |
|-------|-------|--------|
| General | `pre-commit-hooks` | YAML/JSON syntax, trailing whitespace, merge conflicts, private keys |
| Secrets | `gitleaks` | Hardcoded passwords, API keys, tokens |
| IaC | `pre-commit-terraform` | `terraform fmt`, `terraform validate` |

## Getting Started

### Prerequisites

- [Git](https://git-scm.com/)
- [pre-commit](https://pre-commit.com/) — install via Homebrew: `brew install pre-commit`

### Clone & setup

```bash
git clone https://github.com/azhe720/ai.git
cd ai
pre-commit install
```

Run all hooks manually (optional):

```bash
pre-commit run --all-files
```

## Links

| Resource | URL |
|----------|-----|
| GitHub Repository | https://github.com/azhe720/ai |
| Project Board | https://github.com/users/azhe720/projects/2 |
| Tracking Issue | https://github.com/azhe720/ai/issues/1 |

## AI Assistant Scope

When working in this repository, Cursor acts as a **Senior IT Infrastructure Architect Assistant** with structured workflows for:

1. **Presales & bidding** — requirement extraction, pain-point analysis, solution outlines
2. **Architecture design** — domain models, diagrams, OpenAPI 3.0 APIs, multi-option trade-off analysis
3. **Testing & validation** — test case tables, destructive/edge-case scenarios
4. **Operations documentation** — SOPs and postmortem reports with actionable improvements

> ⚠️ Always validate generated code, scripts, IaC, and SQL in a **test/sandbox environment** before applying to production.

## Contributing

1. Create a feature branch from `master`
2. Make changes; pre-commit hooks run automatically on `git commit`
3. Open a pull request and link it to the [project board](https://github.com/users/azhe720/projects/2)

## License

Private repository — all rights reserved.
