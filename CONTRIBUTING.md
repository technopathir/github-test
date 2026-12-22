# Project Work Management

This repository uses GitHub Issues and Pull Requests to keep work clear and traceable.

## 1. Create an issue
Create an issue before starting a piece of work. Choose the matching template:
- **Bug report** for something that is not working.
- **Feature request** for a proposed improvement.
- **Task** for planned implementation or maintenance work.

Write one issue for one clearly defined outcome. Include enough context for another contributor to understand the work.

## 2. Use labels consistently
Recommended labels:
- `bug`: a confirmed problem.
- `enhancement`: a proposed improvement or feature.
- `task`: planned work that is not a bug or feature request.
- `documentation`: documentation-only work.
- `priority: high`, `priority: medium`, `priority: low`: urgency.
- `status: todo`, `status: in progress`, `status: review`, `status: blocked`: current state.

Labels are a suggested convention; create them in the repository's Labels settings before relying on them.

## 3. Work through a branch
Create a separate branch for each issue. Use a short, descriptive name, for example:
- `fix/login-validation`
- `feat/profile-export`
- `docs/contribution-guide`

Avoid committing unrelated changes together.

## 4. Open a Pull Request
When the work is ready, open a Pull Request against the default branch. Use the Pull Request template:
- Explain what changed.
- Link the related issue (for example, `Closes #12`).
- Record the checks or tests performed.
- Ask for review before merging.

## 5. Close the work
After the Pull Request is reviewed and merged, confirm the linked issue is closed. If work cannot continue, mark it as blocked and explain the reason.

## Basic workflow
**Issue created → Label and assign → Branch created → Work completed → Pull Request opened → Review → Merge → Issue closed**
