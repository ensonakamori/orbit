# Development Workflow - Daily Practices and Git Flow

**⏱️ Time:** 30-45 minutes
**🎯 Goal:** Master the day-to-day development workflow
**📅 Updated:** November 19, 2025
**🧑‍💻 Audience:** All contributors

---

## Introduction

This guide covers the complete development workflow from starting work on a feature to getting it merged into main.

**What you'll learn:**
- Daily development practices
- Git workflow and branching strategy
- Pull request process
- Code review guidelines
- Testing and quality checks

---

## Table of Contents

1. [Daily Workflow](#daily-workflow)
2. [Git Workflow](#git-workflow)
3. [Branching Strategy](#branching-strategy)
4. [Commit Guidelines](#commit-guidelines)
5. [Pull Request Process](#pull-request-process)
6. [Code Review](#code-review)
7. [Testing Workflow](#testing-workflow)
8. [Common Commands](#common-commands)
9. [Troubleshooting](#troubleshooting)

---

## Daily Workflow

### Starting Your Day

**1. Update your local repository:**

```bash
# Switch to main branch
git checkout main

# Pull latest changes
git pull origin main

# Update dependencies
bun install

# Rebuild packages
bun run build
```

**2. Check for breaking changes:**

```bash
# Run tests to ensure everything works
bun run test

# Check for lint issues
bun run lint
```

**3. Review open issues/PRs:**

- Check GitHub for assigned issues
- Review any PR feedback
- Sync with team on priorities

### During Development

**1. Start the development server:**

```bash
# For mobile app
cd packages/app
bun start

# For backend (emulators)
cd packages/backend
bun run dev

# For UI components (Storybook)
cd packages/ui
bun run storybook
```

**2. Make changes incrementally:**

- Work on one feature/fix at a time
- Test frequently
- Commit often

**3. Run checks before committing:**

```bash
# Format code
bun run format

# Check types
bun run type-check

# Run affected tests
bun test path/to/your/test.ts

# Lint
bun run lint
```

### End of Day

**1. Commit your work:**

```bash
# Even if not done, commit WIP
git add .
git commit -m "WIP: feature description"
git push origin your-branch
```

**2. Update progress:**

- Comment on issue/PR with status
- Note any blockers
- Plan next steps

---

## Git Workflow

### Feature Development Flow

```
main
 │
 ├─ feature/add-dark-mode  (your branch)
 │  │
 │  ├─ commit: Add theme context
 │  ├─ commit: Implement dark colors
 │  └─ commit: Add theme selector
 │
 └─ (merge PR)
```

### Basic Git Commands

**1. Create a new branch:**

```bash
# From main
git checkout main
git pull origin main

# Create and switch to new branch
git checkout -b feature/short-description

# Or separate commands
git branch feature/short-description
git checkout feature/short-description
```

**2. Make changes and commit:**

```bash
# See what changed
git status

# Stage specific files
git add packages/app/src/theme/ThemeContext.tsx
git add packages/app/src/app/_layout.tsx

# Or stage all changes
git add .

# Commit with message
git commit -m "feat: add theme context for dark mode support"

# Push to remote
git push origin feature/short-description
```

**3. Keep branch up to date:**

```bash
# Fetch latest from main
git fetch origin main

# Rebase your branch on top of main
git rebase origin/main

# Or merge (if you prefer)
git merge origin/main

# Force push if you rebased
git push origin feature/short-description --force-with-lease
```

**4. View history:**

```bash
# See commit history
git log --oneline --graph

# See changes in a commit
git show <commit-hash>

# See changes not yet committed
git diff

# See staged changes
git diff --staged
```

---

## Branching Strategy

### Branch Naming Convention

**Format:** `type/short-description`

**Types:**
- `feature/` - New features
- `fix/` - Bug fixes
- `refactor/` - Code refactoring
- `docs/` - Documentation changes
- `test/` - Adding/fixing tests
- `chore/` - Build, tooling, dependencies

**Examples:**
```bash
feature/dark-mode
fix/review-session-crash
refactor/scheduler-algorithm
docs/add-architecture-guide
test/add-integration-tests
chore/upgrade-expo-sdk
```

### Main Branches

**`main`** - Production-ready code
- Always stable
- All tests pass
- Ready to deploy
- Protected (requires PR)

**`develop`** - Integration branch (if used)
- Latest development changes
- May have minor issues
- Staging environment

### Branch Lifecycle

```
1. Create branch from main
   ↓
2. Develop feature
   ↓
3. Push to remote
   ↓
4. Open pull request
   ↓
5. Code review & revisions
   ↓
6. Tests pass
   ↓
7. Merge to main
   ↓
8. Delete branch
```

**Delete merged branches:**

```bash
# Delete local branch
git branch -d feature/short-description

# Delete remote branch
git push origin --delete feature/short-description
```

---

## Commit Guidelines

### Commit Message Format

**Format:** `type(scope): description`

**Examples:**
```
feat(app): add dark mode theme context
fix(backend): resolve auth token expiration bug
refactor(core): simplify scheduler algorithm
docs(learning): add backend architecture guide
test(api): add integration tests for events endpoint
chore(deps): upgrade React Native to 0.74
```

### Commit Types

| Type | Description | Example |
|------|-------------|---------|
| `feat` | New feature | `feat(ui): add Button component` |
| `fix` | Bug fix | `fix(app): resolve crash on review` |
| `refactor` | Code change without feature/fix | `refactor(core): extract common logic` |
| `docs` | Documentation | `docs: update README` |
| `test` | Tests | `test(core): add scheduler tests` |
| `chore` | Build, tools, deps | `chore: upgrade dependencies` |
| `style` | Formatting, no code change | `style: run prettier` |
| `perf` | Performance improvement | `perf(app): optimize list rendering` |

### Commit Best Practices

**✅ Good commits:**
```bash
# Atomic (one logical change)
git commit -m "feat(app): add theme context"
git commit -m "feat(app): implement dark colors"
git commit -m "feat(app): add theme selector UI"

# Clear and descriptive
git commit -m "fix(backend): handle null user in auth middleware"

# Present tense
git commit -m "add dark mode" # ✅
git commit -m "added dark mode" # ❌
```

**❌ Bad commits:**
```bash
# Too vague
git commit -m "fix stuff"
git commit -m "WIP"
git commit -m "updates"

# Too large (multiple unrelated changes)
git commit -m "add dark mode, fix bug, update deps, refactor code"

# Not descriptive
git commit -m "fix"
git commit -m "change"
```

### When to Commit

**Commit when:**
- ✅ Feature is complete
- ✅ Bug is fixed
- ✅ Refactoring is done
- ✅ Tests pass
- ✅ Code compiles

**Don't commit:**
- ❌ Broken code
- ❌ Failing tests (unless intentional WIP)
- ❌ Commented-out code (delete it)
- ❌ Secrets or credentials
- ❌ Large binary files (unless necessary)

---

## Pull Request Process

### Creating a Pull Request

**1. Push your branch:**

```bash
git push origin feature/short-description
```

**2. Open PR on GitHub:**

Visit: https://github.com/your-org/orbit/pull/new/feature/short-description

**3. Fill out PR template:**

```markdown
## Description

Brief description of what this PR does.

## Type of Change

- [ ] Bug fix
- [x] New feature
- [ ] Breaking change
- [ ] Documentation update

## Changes Made

- Added theme context with light/dark/auto modes
- Implemented color schemes for both themes
- Created theme selector component
- Updated all screens to use theme colors

## Testing

- [x] Unit tests pass
- [x] Integration tests pass
- [x] Tested on iOS simulator
- [x] Tested on Android emulator
- [x] Tested dark mode on web

## Screenshots

(Add screenshots of visual changes)

## Checklist

- [x] Code follows project style guidelines
- [x] Self-review completed
- [x] Comments added for complex logic
- [x] Documentation updated (if needed)
- [x] No new warnings
- [x] Tests added/updated
- [x] All tests passing

## Related Issues

Closes #123
```

### PR Best Practices

**Size:**
- Keep PRs small (< 400 lines changed)
- One feature/fix per PR
- Split large features into multiple PRs

**Description:**
- Explain WHY, not just WHAT
- Include screenshots for UI changes
- Link related issues
- Note breaking changes

**Testing:**
- All tests must pass
- Add tests for new features
- Test edge cases
- Test on multiple platforms (if applicable)

### PR Lifecycle

```
1. Open PR
   ↓
2. Automated checks run (CI)
   ↓
3. Request review from teammates
   ↓
4. Address feedback (push new commits)
   ↓
5. All checks pass + approvals
   ↓
6. Merge to main
   ↓
7. Delete branch
```

### Updating a PR

**After receiving feedback:**

```bash
# Make requested changes
# ... edit files ...

# Commit changes
git add .
git commit -m "refactor: extract color constants"

# Push to same branch
git push origin feature/short-description

# PR updates automatically
```

### Merge Strategies

**Squash and merge (recommended for most cases):**
- Combines all commits into one
- Clean main branch history
- Good for feature branches

**Rebase and merge:**
- Keeps individual commits
- Linear history
- Good for well-crafted commits

**Merge commit:**
- Creates merge commit
- Preserves full history
- Good for long-running branches

---

## Code Review

### As a Reviewer

**What to look for:**

**1. Correctness:**
- Does the code do what it claims?
- Are there edge cases?
- Will it break existing functionality?

**2. Design:**
- Is the approach sound?
- Is it maintainable?
- Are there simpler alternatives?

**3. Complexity:**
- Is the code easy to understand?
- Are variable names clear?
- Is there adequate documentation?

**4. Tests:**
- Are there tests?
- Do tests cover edge cases?
- Are tests readable?

**5. Style:**
- Follows project conventions?
- Consistent formatting?
- No commented-out code?

### Providing Feedback

**✅ Good feedback:**
```
💬 "Consider extracting this into a separate function for readability."

💬 "Great use of memo here! This will prevent unnecessary re-renders."

💬 "This looks like it could throw an error if `user` is null.
     Should we add a null check?"

💬 "Minor: This variable name could be more descriptive.
     Maybe `reviewInterval` instead of `interval`?"
```

**❌ Bad feedback:**
```
❌ "This is wrong."
❌ "I don't like this."
❌ "Change this." (no explanation)
```

**Tone:**
- Be respectful and constructive
- Explain WHY, not just WHAT
- Suggest alternatives
- Praise good work
- Ask questions rather than demand changes

**Priority labels:**
- 🔴 **Blocking:** Must be fixed before merge
- 🟡 **Nice-to-have:** Suggestion, not required
- 🟢 **Praise:** Good work!
- 💬 **Question:** Seeking clarification

### As the Author

**Responding to feedback:**

**✅ Good responses:**
```
✅ "Good catch! Fixed in latest commit."
✅ "I chose this approach because X. Does that make sense?"
✅ "Great suggestion! I'll refactor that."
✅ "I don't think we need to change this because X, but happy to discuss."
```

**❌ Bad responses:**
```
❌ "Works on my machine."
❌ "I disagree." (no explanation)
❌ Ignoring feedback without comment
```

**Best practices:**
- Respond to all comments
- Be open to suggestions
- Explain your reasoning
- Don't take feedback personally
- Thank reviewers

---

## Testing Workflow

### Before Committing

```bash
# 1. Run type check
bun run type-check

# 2. Run affected tests
bun test path/to/changed/file

# 3. Run all tests (if time permits)
bun run test

# 4. Lint
bun run lint

# 5. Format
bun run format
```

### Before Opening PR

```bash
# Full check
bun run checkall

# This typically runs:
# - TypeScript compilation
# - All tests
# - Linting
# - Formatting
```

### During Code Review

**If tests fail:**

```bash
# See which tests failed
bun run test

# Fix the failing tests
# ... edit files ...

# Re-run tests
bun run test

# Commit and push
git add .
git commit -m "test: fix failing tests"
git push
```

### Testing Checklist

For each PR:

- [ ] Unit tests pass
- [ ] Integration tests pass (if applicable)
- [ ] Tested manually on development environment
- [ ] Tested on multiple platforms (iOS, Android, Web)
- [ ] No console errors or warnings
- [ ] Performance acceptable
- [ ] Accessibility considerations addressed

---

## Common Commands

### Quick Reference

**Setup:**
```bash
bun install              # Install dependencies
bun run build           # Build all packages
```

**Development:**
```bash
bun run watch           # Watch mode (rebuild on changes)
cd packages/app && bun start  # Start mobile app
cd packages/backend && bun run dev  # Start backend emulators
```

**Testing:**
```bash
bun run test            # All tests
bun test --watch        # Watch mode
bun run test:unit       # Unit tests only
bun test path/to/file   # Specific test
```

**Code Quality:**
```bash
bun run lint            # Check for lint issues
bun run lint:fix        # Auto-fix lint issues
bun run format          # Format code
bun run type-check      # TypeScript check
bun run checkall        # All checks
```

**Git:**
```bash
git status              # See changes
git diff                # See unstaged changes
git add .               # Stage all changes
git commit -m "msg"     # Commit
git push                # Push to remote
git pull                # Pull from remote
git log --oneline       # View history
```

**Package-specific:**
```bash
# Backend
cd packages/backend
bun run deploy          # Deploy functions
firebase functions:log  # View logs

# App
cd packages/app
bun start               # Start Expo dev server
bun run build:web       # Build for web
```

### Aliases (Optional)

Add to your `~/.bashrc` or `~/.zshrc`:

```bash
# Orbit shortcuts
alias ob='bun run build'
alias ot='bun run test'
alias ol='bun run lint'
alias oca='bun run checkall'

# Git shortcuts
alias gs='git status'
alias gd='git diff'
alias ga='git add'
alias gc='git commit'
alias gp='git push'
alias gpl='git pull'
alias gco='git checkout'
alias gb='git branch'
```

---

## Troubleshooting

### Common Issues

**Issue: "Cannot find module '@withorbit/core'"**

**Solution:**
```bash
# Rebuild packages
bun run build

# Or clean and rebuild
rm -rf node_modules
rm -rf packages/*/dist
bun install
bun run build
```

---

**Issue: "Tests failing after pulling from main"**

**Solution:**
```bash
# Update dependencies
bun install

# Rebuild
bun run build

# Run tests again
bun run test
```

---

**Issue: "Merge conflict"**

**Solution:**
```bash
# See conflicted files
git status

# Open conflicted file
# Look for markers:
<<<<<<< HEAD
your changes
=======
their changes
>>>>>>> branch-name

# Resolve conflicts manually, then:
git add resolved-file.ts
git commit -m "chore: resolve merge conflicts"
git push
```

---

**Issue: "Accidentally committed to wrong branch"**

**Solution:**
```bash
# 1. Create correct branch
git branch feature/correct-branch

# 2. Reset current branch
git reset HEAD~1  # Undo last commit (keep changes)

# 3. Switch to correct branch
git checkout feature/correct-branch

# 4. Commit changes
git add .
git commit -m "feat: your message"
```

---

**Issue: "Need to undo last commit"**

**Solution:**
```bash
# Undo commit, keep changes staged
git reset --soft HEAD~1

# Undo commit, keep changes unstaged
git reset HEAD~1

# Undo commit, discard changes (⚠️ dangerous!)
git reset --hard HEAD~1
```

---

**Issue: "Backend emulators won't start"**

**Solution:**
```bash
# Check if ports are in use
lsof -i :5001  # Functions
lsof -i :8080  # Firestore
lsof -i :9099  # Auth

# Kill process
kill -9 <PID>

# Or restart emulators
cd packages/backend
bun run dev
```

---

## Summary

**Daily Workflow:**
1. Pull latest changes
2. Create feature branch
3. Develop incrementally
4. Run checks frequently
5. Commit often
6. Push to remote

**PR Process:**
1. Open PR with clear description
2. Request reviews
3. Address feedback
4. Ensure all checks pass
5. Merge when approved
6. Delete branch

**Code Review:**
- Be respectful and constructive
- Focus on correctness, design, tests
- Explain reasoning
- Respond to all feedback

**Quality:**
- Write tests
- Run checks before committing
- Follow commit guidelines
- Keep PRs small

---

## Next Steps

**Learn more:**
- [HOW_TO_GUIDE.md](./HOW_TO_GUIDE.md) - Practical recipes
- [TESTING_AND_QUALITY.md](./TESTING_AND_QUALITY.md) - Testing best practices
- [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md) - First PR guide

**Practice:**
- Make a small PR
- Review a teammate's PR
- Set up Git aliases
- Configure your editor

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
**Audience:** All developers contributing to Orbit
