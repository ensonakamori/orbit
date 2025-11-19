# Your First Contribution to Orbit

**⏱️ Time needed:** 4-8 hours (including learning)
**🎯 Goal:** Make your first meaningful contribution
**📅 Updated:** November 19, 2025

---

## Before You Start

### Have you completed?

- [ ] [GETTING_STARTED.md](./GETTING_STARTED.md) - Setup environment
- [ ] [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) - Understand layout
- [ ] [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md) - Grasp system design
- [ ] At least one [CODE_TOUR](./CODE_TOURS.md) - Follow real code flow

**If not,** start there first! Understanding the codebase makes contributing much easier.

### Important Context

⚠️ **Orbit is research-focused, not a typical open-source project.**

From the [main README](../../Readme.md#contributing):

> "Orbit does not aspire to be a typical open-source project, soliciting open-ended contributions from a large community. Orbit is primarily a vehicle for research; its direction is determined by Andy Matuschak and direct collaborators."

**What this means:**
- ✅ Bug fixes welcome
- ✅ Issues marked "help wanted" encouraged
- ✅ Substantial contributions after discussion
- ❌ Random feature PRs may be declined
- ❌ Architectural changes need alignment

**Best approach:** Start small, build trust, collaborate on substantial work.

---

## Finding Your First Issue

### Step 1: Browse "Help Wanted" Issues

🔗 **[Help Wanted Issues](https://github.com/andymatuschak/orbit/issues?q=is%3Aopen+is%3Aissue+label%3A%22🚩+Help+wanted%22)**

These are explicitly marked as good for contributors.

### Step 2: Assess Difficulty

**Good first issues:**
- 🟢 **Typos/docs** - Fix documentation errors
- 🟢 **Small bugs** - Clear reproduction steps
- 🟢 **Missing tests** - Add test coverage
- 🟢 **Type improvements** - Better TypeScript types
- 🟡 **UI tweaks** - Small component changes
- 🟡 **Minor features** - Well-defined, small scope

**Avoid for first contribution:**
- 🔴 **Architectural changes** - Event sourcing, storage, etc.
- 🔴 **Large features** - Multi-package changes
- 🔴 **Performance work** - Requires deep knowledge
- 🔴 **Breaking changes** - Needs careful coordination

### Step 3: Understand the Issue

Before starting:
1. **Read the issue completely**
2. **Check comments** - Has someone already started?
3. **Reproduce locally** (if it's a bug)
4. **Ask questions** - Comment if unclear

💡 **Tip:** Comment "I'd like to work on this" to avoid duplicate work.

---

## Contribution Workflow

### 1. Fork and Clone

If you haven't already:

```bash
# Fork on GitHub (click Fork button)

# Clone your fork
git clone https://github.com/YOUR_USERNAME/orbit.git
cd orbit

# Add upstream remote
git remote add upstream https://github.com/andymatuschak/orbit.git
```

### 2. Create a Branch

```bash
# Update main branch
git checkout main
git pull upstream main

# Create feature branch
git checkout -b fix/issue-123-description

# Or for features:
git checkout -b feature/add-thing
```

**Branch naming:**
- `fix/issue-123-description` - Bug fixes
- `feature/short-description` - New features
- `docs/what-changed` - Documentation
- `refactor/what-improved` - Code improvements
- `test/what-tested` - Test additions

### 3. Make Your Changes

**Best practices:**

✅ **DO:**
- Keep changes focused and small
- Follow existing code style (ESLint/Prettier)
- Add/update tests
- Update docs if needed
- Write clear commit messages

❌ **DON'T:**
- Mix unrelated changes
- Reformat entire files
- Add dependencies without discussion
- Change tooling/build config

**Run checks frequently:**
```bash
bun run lint        # Check code style
bun run build       # Ensure it compiles
bun run test        # Run tests
```

### 4. Write Good Commit Messages

**Format:**
```
type: brief description (50 chars max)

Longer explanation if needed. Wrap at 72 characters.
Explain WHAT and WHY, not HOW (code shows how).

Fixes #123
```

**Examples:**

Good ✅:
```
fix: correct spaced repetition interval calculation

The scheduler was using ceil() instead of round() for intervals,
causing reviews to cluster at interval boundaries.

Fixes #234
```

```
docs: add React Native bridge examples

Help React developers understand View vs div, Text vs span.
Addresses feedback in #456.
```

Bad ❌:
```
fixed bug
```

```
made changes to files
```

### 5. Write/Update Tests

**Every code change should include tests.**

**For bug fixes:**
```typescript
// packages/core/src/__tests__/scheduler.test.ts

test("correctly rounds intervals instead of ceiling", () => {
  const task = createMockTask();
  const interval = scheduler.calculateInterval(task);

  // Before fix, this would be Math.ceil(2.3) = 3
  // After fix, should be Math.round(2.3) = 2
  expect(interval).toBe(2);
});
```

**For new features:**
```typescript
test("new feature works as expected", () => {
  // Setup
  const input = ...;

  // Execute
  const result = newFunction(input);

  // Assert
  expect(result).toEqual(expectedOutput);
});
```

**Run your tests:**
```bash
# Specific test file
bun test scheduler.test.ts

# Watch mode (re-runs on changes)
bun test --watch

# All tests
bun run test
```

### 6. Update Documentation

**If your change affects:**

**User-facing behavior:**
- Update relevant docs in `docs/learning/`
- Add examples if helpful

**API changes:**
- Update JSDoc comments
- Update TypeScript types
- Update API_DOCUMENTATION.md (if exists)

**New files/packages:**
- Add to PROJECT_STRUCTURE.md
- Explain purpose and usage

**Example:**
```typescript
/**
 * Calculates the next review interval using spaced repetition.
 *
 * @param task - The task being reviewed
 * @param outcome - Whether user remembered or forgot
 * @returns Next interval in milliseconds
 *
 * @example
 * const interval = calculateInterval(task, "remembered");
 * // interval = 86400000 (1 day in ms)
 */
export function calculateInterval(
  task: Task,
  outcome: ReviewOutcome
): number {
  // ...
}
```

### 7. Push and Create PR

```bash
# Push to your fork
git push origin fix/issue-123-description

# GitHub will show a link to create PR
# Or go to: https://github.com/andymatuschak/orbit/compare
```

**PR Title:**
Use same format as commit messages:
```
fix: correct spaced repetition interval calculation
```

**PR Description:**

```markdown
## Problem
Briefly describe the issue this fixes.

## Solution
Explain your approach and key changes.

## Testing
How did you test this? What should reviewers check?

## Screenshots (if UI changes)
Before/After screenshots help!

Fixes #123
```

**Example PR description:**

```markdown
## Problem
The spaced repetition scheduler was using `Math.ceil()` for interval calculations, causing intervals to cluster at boundaries (e.g., 1.1 days → 2 days instead of 1 day).

## Solution
Changed to `Math.round()` for more even distribution of review times.

## Testing
- Added unit test for rounding behavior
- Manually tested review scheduling with 20 tasks
- All existing tests still pass

Fixes #234
```

### 8. Sign CLA

On your first PR, a bot will prompt you to sign the [Contributor License Agreement](https://gist.github.com/andymatuschak/f8039975eabb52098745d2bfa8288ba2).

**What it is:**
- Joint copyright assignment
- You retain all rights, but share them with the project
- Standard for many open-source projects

**Why it's needed:**
- Allows project to release under current license
- Protects all contributors

Just follow the bot's instructions - it's quick!

---

## Code Review Process

### What to Expect

1. **Automated checks run** - Linting, tests, build
2. **Maintainers review** - May take a few days (research project, not full-time)
3. **Feedback provided** - Requested changes or questions
4. **You iterate** - Make changes, push updates
5. **Approval** - Once changes look good
6. **Merge** - Maintainer merges your PR

### Responding to Feedback

**Good responses:**

✅ **"Good point! I'll fix that."**
✅ **"I'm not sure how to approach that. Could you give an example?"**
✅ **"I tried approach X but ran into Y. Suggestions?"**

**Less helpful:**

❌ **"That's not important."** (Maintainers have context you might not)
❌ **"I don't have time for changes."** (Then withdraw the PR)
❌ **No response** (Communicate even if delayed)

### Making Changes

```bash
# Make requested changes
# ... edit files ...

# Commit with descriptive message
git commit -am "refactor: extract calculation logic per review feedback"

# Push (updates the PR automatically)
git push origin fix/issue-123-description
```

💡 **Tip:** Keep PR branch up to date with main:
```bash
git fetch upstream
git rebase upstream/main
git push --force-with-lease origin fix/issue-123-description
```

---

## Good First Contribution Ideas

### 1. Documentation Improvements

**Examples:**
- Fix typos or unclear explanations
- Add missing code examples
- Improve analogies for React developers
- Add diagrams or visual aids
- Update outdated information

**Where to look:**
- `docs/learning/` - These learning docs
- `packages/*/README.md` - Package documentation
- JSDoc comments in code
- Main `Readme.md`

**Difficulty:** 🟢 Easy

### 2. Test Coverage

**Examples:**
- Add tests for untested functions
- Add edge case tests
- Add integration tests
- Improve test descriptions

**Where to look:**
```bash
# Find files without tests
find packages -name "*.ts" -not -name "*.test.ts" -not -path "*/dist/*"
```

**Difficulty:** 🟢 Easy to 🟡 Medium

### 3. Type Safety Improvements

**Examples:**
- Replace `any` with proper types
- Add generic type parameters
- Improve type inference
- Add stricter type checks

**Difficulty:** 🟡 Medium

### 4. Small Bug Fixes

**Look for:**
- Issues labeled "good first issue"
- Issues with clear reproduction steps
- Issues affecting single functions

**Difficulty:** 🟡 Medium

### 5. Component Improvements

**Examples:**
- Accessibility improvements (ARIA labels, keyboard navigation)
- Minor UI tweaks (spacing, colors)
- Loading states
- Error handling

**Difficulty:** 🟡 Medium to 🔴 Hard

---

## Example: Complete First Contribution

Let's walk through a realistic example.

### Found Issue #297

**Title:** "Typo in scheduler comment: 'calcualte' should be 'calculate'"

**Steps:**

1. **Verify the issue:**
```bash
# Search for typo
grep -r "calcualte" packages/core/src/schedulers/
# Found in spacedRepetitionScheduler.ts:45
```

2. **Create branch:**
```bash
git checkout main
git pull upstream main
git checkout -b fix/typo-in-scheduler-comment
```

3. **Make the fix:**
```typescript
// Before (line 45):
// Calcualte the next interval based on...

// After:
// Calculate the next interval based on...
```

4. **Verify the fix:**
```bash
# Check it compiles
bun run build

# Run related tests
cd packages/core
bun test scheduler
```

5. **Commit:**
```bash
git add packages/core/src/schedulers/spacedRepetitionScheduler.ts
git commit -m "docs: fix typo in scheduler comment

Changed 'calcualte' to 'calculate' in spacedRepetitionScheduler.ts
comment explaining interval calculation.

Fixes #297"
```

6. **Push and create PR:**
```bash
git push origin fix/typo-in-scheduler-comment
# Follow GitHub link to create PR
```

7. **PR gets reviewed and merged!** 🎉

**Time:** ~15 minutes
**Impact:** Small but helpful (and you learned the workflow!)

---

## After Your First Contribution

### Celebrate! 🎉

You've contributed to open source! Every contribution, no matter how small, helps.

### What's Next?

**Option 1: Try something bigger**
- Look for "help wanted" issues
- Propose improvements (discuss first!)
- Work on related issues

**Option 2: Become a domain expert**
- Deep dive into one area (e.g., schedulers, storage, UI)
- Fix bugs in that area
- Help review related PRs

**Option 3: Help others**
- Answer questions in issues
- Review PRs (even without merge rights, feedback helps!)
- Improve documentation

---

## Contribution Checklist

Before submitting your PR:

- [ ] Code follows existing style (ESLint/Prettier passes)
- [ ] `bun run build` succeeds with no errors
- [ ] `bun run test` passes all tests
- [ ] Added tests for new functionality
- [ ] Updated documentation if needed
- [ ] Commit messages are clear and descriptive
- [ ] PR description explains the change
- [ ] Branch is up to date with main
- [ ] No unrelated changes included
- [ ] Ready to sign CLA (if first PR)

---

## Getting Help

**Stuck on something?**

1. **Re-read the issue** - Make sure you understand the request
2. **Check the docs** - Especially [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md)
3. **Ask in the PR/issue** - Maintainers are helpful!
4. **Consult [FAQ.md](./FAQ.md)** - Common questions answered

**Still stuck?**

It's okay to withdraw! Comment:
> "I'm having trouble with X and don't think I can complete this. Unassigning myself so someone else can take it."

This is better than silence!

---

## Tips for Success

**Start small**
- First PR: Docs or simple bugs
- Second PR: Small features
- Later: Bigger contributions

**Communicate**
- Ask questions early
- Provide status updates
- Respond to feedback promptly

**Learn the codebase**
- Follow [CODE_TOURS.md](./CODE_TOURS.md)
- Read existing code
- Understand patterns

**Be patient**
- Code review takes time
- Research projects move slower
- Your contribution is appreciated even if it takes time to merge!

**Stay engaged**
- Monitor your PR
- Update if conflicts arise
- Follow up if no response after a week

---

## Anti-Patterns to Avoid

❌ **Don't:**
- Submit PRs without discussing first (for big changes)
- Ignore code review feedback
- Add features not in the issue
- Reformat unrelated code
- Add dependencies without asking
- Push broken code ("I'll fix it later")
- Argue instead of discuss

✅ **Do:**
- Start small and build trust
- Follow existing patterns
- Ask questions
- Be responsive to feedback
- Keep PRs focused
- Test thoroughly
- Communicate clearly

---

## Resources

**Documentation:**
- [GETTING_STARTED.md](./GETTING_STARTED.md) - Setup
- [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) - Code organization
- [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md) - System design
- [PATTERNS_AND_CONVENTIONS.md](./PATTERNS_AND_CONVENTIONS.md) - Code patterns
- [FAQ.md](./FAQ.md) - Common questions

**External:**
- [GitHub PR best practices](https://github.com/blog/2019-02-14-introducing-draft-pull-requests)
- [How to write a Git commit message](https://chris.beams.io/posts/git-commit/)
- [First Contributions guide](https://github.com/firstcontributions/first-contributions)

---

## Good Luck! 🚀

Your contributions make Orbit better. Thank you for taking the time to learn the project and contribute thoughtfully!

**Questions?** See [FAQ.md](./FAQ.md) or ask in GitHub issues.

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
**Maintained by:** Orbit docs team
