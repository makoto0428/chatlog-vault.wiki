# Development Guidelines

## Branch Strategy

- main: production-ready code
- develop: active development

All changes must go through Pull Requests.

---

## Branch Naming

Branches should follow this convention:

- feature/xxx
- fix/xxx
- refactor/xxx
- docs/xxx
- chore/xxx

Example:

feature/chat-import-api
fix/image-parsing

---

## Pull Request Rules

- PR is required for all changes
- At least 1 approval is required
- Conversations must be resolved before merging
- Approvals are dismissed if new commits are pushed

---

## Commit Message

Follow a simple convention:

- feat: new feature
- fix: bug fix
- refactor: code improvement
- docs: documentation
- chore: maintenance

Example:

feat: add chat import API
fix: resolve image parsing issue

---

## Philosophy

ChatLogVault is designed as a **knowledge reconstruction tool**, not just a log viewer.

- JSON is the source of truth
- UI state is managed separately
- Users can restructure chat content into knowledge