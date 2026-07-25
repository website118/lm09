# {{PROJECT_NAME}}

{{PROJECT_DESCRIPTION}}

---

## How this repo is organised

```
.specify/
├── memory/
│   └── constitution.md        # Project principles — read by speckit.* commands
├── templates/                 # Spec Kit prompt templates
│   └── deploy/{{DEPLOY_PLATFORM}}/  # Platform-specific scaffold
└── scripts/bash/              # run-constitution.sh, run-specify.sh, run-plan.sh, …
DEPLOY.md                      # Deployment instructions for {{DEPLOY_PLATFORM}}
README.md                      # This file
```

Specification, planning, and requirement task content live in **Ideva Kit** (see the link below) — not in this repo. The developer's local `speckit.*` commands create and push per-feature `specs/` folders.

---

## Local development with Spec Kit

For setup instructions and the full developer workflow, see the official documentation:

👉 [github.com/github/spec-kit](https://github.com/github/spec-kit)

---

## Deployment

See [DEPLOY.md](./DEPLOY.md) for platform-specific setup instructions.

This project is configured for **{{DEPLOY_PLATFORM}}**.

---

## Project planning lives in Ideva Kit

Requirements, specification, plan, and requirement tasks are managed in Ideva Kit:

👉 [Open project in Ideva Kit]({{IDEVA_KIT_PROJECT_URL}})

The Kanban shows both stakeholder-facing requirement tasks (from the Business team review) and developer coding tasks (synced from this repo via webhook).
