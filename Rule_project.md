# Git Branching, Pulling Code, and Commit Conventions

## 1. Create a Separate Branch

Create a dedicated branch for each feature, task, or bug fix. Avoid making changes directly on the `main` branch.

```bash
git switch main
git pull origin main
git switch -c feature/short-description
```

Suggested branch naming conventions:

- `feature/<description>` — new functionality
- `fix/<description>` — bug fixes
- `docs/<description>` — documentation updates
- `refactor/<description>` — code restructuring
- `test/<description>` — tests
- `chore/<description>` — maintenance tasks

Use lowercase words separated by hyphens. Keep branch names concise and descriptive.

## 2. Pull Code Safely

Before starting work, update the local main branch:

```bash
git switch main
git pull --ff-only origin main
```

Then create or switch to the task branch:

```bash
git switch -c feature/short-description
```

If the task branch already exists:

```bash
git switch feature/short-description
git fetch origin
git rebase origin/main
```

Resolve any conflicts carefully, test the result, and avoid overwriting other contributors' work.

## 3. Commit Convention

Follow the Conventional Commits format:

```text
<type>(<scope>): <short description>
```

Common commit types:

- `feat` — add a feature
- `fix` — fix a bug
- `docs` — documentation changes
- `style` — formatting-only changes
- `refactor` — code changes without new features or bug fixes
- `test` — add or update tests
- `perf` — performance improvements
- `build` — build system or dependency changes
- `ci` — CI configuration changes
- `chore` — maintenance tasks

Examples:

```text
feat(auth): add user login
fix(api): handle missing product data
docs(readme): update setup instructions
refactor(cart): simplify total price calculation
test(user): add registration validation tests
chore(deps): update project dependencies
```

Commit messages should:
- Use the imperative mood in the description, such as `add`, `fix`, or `update`.
- Be concise and specific.
- Describe the actual change, not just the file edited.
- Avoid vague messages such as `update code`, `fix stuff`, or `final commit`.
- Keep each commit focused on one logical change.

## 4. Vibe Coding Workflow

Use AI-assisted development as an iterative process, while keeping the developer responsible for the code.

1. **Understand the task** — define the expected behavior and constraints.
2. **Inspect the existing project** — review its structure, conventions, dependencies, and related code before making changes.
3. **Plan the change** — ask AI for a proposed approach; review the plan before implementation.
4. **Implement incrementally** — make small, focused changes instead of generating or replacing large parts of the project blindly.
5. **Review the diff** — inspect every changed file and remove unnecessary changes.
6. **Validate** — run relevant tests, linters, type checks, or manual scenarios.
7. **Commit logically** — create clear commits that represent completed units of work.
8. **Push the branch** — publish the task branch for review or integration.

## 5. Review and Validation Checklist

Before committing or pushing, verify:

- [ ] The changes satisfy the task requirements.
- [ ] Existing project conventions are followed.
- [ ] No unrelated files or changes are included.
- [ ] No secrets, credentials, or local environment files are committed.
- [ ] AI-generated code has been reviewed and understood.
- [ ] Tests or relevant checks have been executed.
- [ ] Errors, warnings, and known limitations are documented.
- [ ] Commit messages follow the agreed convention.

Useful commands:

```bash
git status
git diff
git diff --check
git add <files>
git commit -m "feat(scope): describe the change"
git push -u origin feature/short-description
```

## 6. Pull Request Workflow

After pushing the branch:

1. Open a Pull Request (PR) targeting `main`.
2. Summarize the problem and the implemented solution.
3. List tests and validation performed.
4. Mention any limitations or follow-up work.
5. Review feedback and make requested changes.
6. Merge only after the required review and checks are complete.

## 7. Example End-to-End Workflow

```bash
git switch main
git pull --ff-only origin main
git switch -c feature/product-search

# Implement and validate the feature

git status
git diff
git diff --check
git add src/
git commit -m "feat(search): add product search"
git push -u origin feature/product-search
```

**Core principle:** Use AI to accelerate development, not to replace engineering judgment. Keep changes isolated, commits meaningful, code reviewed, and results validated before integration.
