# Infra_Plus

A hands-on space for learning and documenting infrastructure, DevOps, and deployment practices.

## Goals

- Understand how applications are packaged and deployed.
- Practice infrastructure configuration and automation.
- Document repeatable setup, deployment, and troubleshooting steps.
- Improve reliability, security, and maintainability through small iterations.

## Topics

This repository can grow to include practical notes and examples for:

- Linux and shell fundamentals
- Git and GitHub workflows
- Docker and container images
- Kubernetes basics and application deployment
- CI/CD pipelines
- Networking, monitoring, and troubleshooting
- Infrastructure as Code

## Repository structure

Organize material by topic as the project grows. A possible layout is:

```text
Infra_Plus/
├── README.md
├── linux/
├── docker/
├── kubernetes/
├── ci-cd/
└── notes/
```

Only add directories when they contain useful examples or documentation.

## Safe practice

- Never commit passwords, API keys, access tokens, private certificates, or real production connection strings.
- Keep local environment files out of version control; provide sanitized `.env.example` files when needed.
- Review `git diff` and `git status` before every commit.
- Use test credentials and non-production environments for experiments.

## Git workflow

```bash
git switch -c docs-or-feature-name
git status
git add .
git commit -m "docs: describe the change"
git push -u origin docs-or-feature-name
```

Open a pull request when a change is ready for review.

## Status

This repository is being built incrementally. Examples and implementation details will be added as they are created and tested.
