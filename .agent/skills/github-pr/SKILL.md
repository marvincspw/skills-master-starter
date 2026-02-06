---
name: github-pr
description: Creates well-structured Pull Requests following conventional commits and best practices. Use when creating PRs, writing commit messages, or preparing code for review.
trigger: When creating pull requests, writing commit messages, preparing code for merge, or when user mentions PR, pull request, or commits.
scope: root
metadata:
  author: skills-master
  version: 1.0.0
  category: workflow
auto_invoke:
  - pull-request
  - commit-message
  - code-review
  - merge-request
tools:
  - read
  - write
  - bash
---

# GitHub Pull Requests

## When to use this skill
- When creating a new Pull Request
- When writing commit messages
- When preparing code for review
- When squashing or organizing commits

## Workflow
- [ ] **Analyze Changes**: Review all modified files and their purpose
- [ ] **Categorize**: Determine the type of change (feat, fix, docs, etc.)
- [ ] **Write Title**: Create a concise, descriptive PR title
- [ ] **Write Description**: Document what, why, and how
- [ ] **Add Checklist**: Include review checklist if needed
- [ ] **Create PR**: Execute the git commands

## Instructions

### 1. Conventional Commits Format

All commits MUST follow this format:

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

#### Types (Required)

| Type | Description | Example |
|------|-------------|---------|
| `feat` | New feature | `feat(auth): add OAuth2 login` |
| `fix` | Bug fix | `fix(api): resolve null pointer in getUserById` |
| `docs` | Documentation only | `docs: update README installation steps` |
| `style` | Formatting, no code change | `style: fix indentation in utils.ts` |
| `refactor` | Code change, no feature/fix | `refactor(db): simplify query builder` |
| `perf` | Performance improvement | `perf(images): optimize lazy loading` |
| `test` | Adding/updating tests | `test(auth): add unit tests for login` |
| `build` | Build system changes | `build: update webpack config` |
| `ci` | CI/CD changes | `ci: add GitHub Actions workflow` |
| `chore` | Maintenance tasks | `chore: update dependencies` |
| `revert` | Revert previous commit | `revert: revert feat(auth) OAuth2 login` |

#### Scope (Optional but Recommended)
The scope provides context: `auth`, `api`, `ui`, `db`, `config`, etc.

### 2. PR Title Format

```
<type>(<scope>): <short description>
```

**Examples:**
- `feat(dashboard): add real-time notifications`
- `fix(checkout): resolve payment processing error`
- `docs(api): add endpoint documentation`

### 3. PR Description Template

```markdown
## What
Brief description of what this PR does.

## Why
Explain the motivation or problem being solved.

## How
Technical approach or implementation details.

## Testing
- [ ] Unit tests added/updated
- [ ] Manual testing performed
- [ ] Edge cases considered

## Screenshots (if UI changes)
[Add screenshots here]

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] Documentation updated (if needed)
- [ ] No console.log or debug code
```

### 4. Git Commands

#### Create a feature branch
```bash
git checkout -b feat/<feature-name>
# or
git checkout -b fix/<bug-name>
```

#### Stage and commit
```bash
git add .
git commit -m "feat(scope): description"
```

#### Push and create PR
```bash
git push -u origin <branch-name>
# Then create PR via GitHub CLI or web
gh pr create --title "feat(scope): description" --body "PR description"
```

#### Squash commits before PR
```bash
git rebase -i HEAD~<number-of-commits>
# Mark commits as 'squash' or 's' to combine
```

### 5. Breaking Changes

For breaking changes, add `!` after type or add footer:

```
feat(api)!: change authentication endpoint structure

BREAKING CHANGE: The /auth/login endpoint now requires email instead of username.
```

### 6. Best Practices

1. **One PR = One Purpose**: Keep PRs focused on a single feature or fix
2. **Small PRs**: Aim for < 400 lines changed when possible
3. **Descriptive Titles**: Someone should understand the change from the title
4. **Link Issues**: Reference related issues with `Fixes #123` or `Closes #123`
5. **Draft PRs**: Use draft status for work-in-progress
6. **Request Reviews**: Tag relevant reviewers

## Resources
- [Conventional Commits Spec](https://www.conventionalcommits.org/)
- [GitHub CLI Documentation](https://cli.github.com/manual/gh_pr_create)
