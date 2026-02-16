# 🤝 Contributing Guide

**Looking for quick commands?** See [docs/GIT_QUICK_REFERENCE.md](docs/GIT_QUICK_REFERENCE.md)

---

## Quick Start (5 min)

```bash
# 1. Fork on GitHub → click Fork button
# 2. Clone your fork
git clone https://github.com/YOUR-USERNAME/emergent_communication.git
cd emergent_communication

# 3. Setup
git remote add upstream https://github.com/your-org/emergent_communication.git
pip install -r requirements.txt

# 4. Create feature branch & work
git checkout -b week1/your-task
# ... make changes ...
git add . && git commit -m "feat(scope): description (Member X)"
git push origin week1/your-task

# 5. Create PR on GitHub UI
```

---

## Fork & Clone (First Time Only)

### Step 1: Fork the Repository

irst-Time Setup

```bash
# 1. Fork on GitHub: github.com/your-org/emergent_communication/fork
# 2. Clone YOUR fork
git clone https://github.com/YOUR-USERNAME/emergent_communication.git
cd emergent_communication

# 3. Add upstream (stay synced with main repo)
git remote add upstream https://github.com/your-org/emergent_communication.git

# 4. Verify
git remote -v
# origin   → your fork
# upstream → original repo

## Branch Strategy

### Branch Naming Convention

Use descriptive names that indicate the type of work:

```

feature/<feature-name> # New feature (e.g., feature/week1-environment)
bugfix/<bug-name> # Bug fixes (e.g., bugfix/entropy-calculation)
docs/<doc-name> # Documentation (e.g., docs/setup-guide)
refactor/<refactor-name> # Code refactoring (e.g., refactor/agent-class)
experiment/<exp-name> # Experimental features (e.g., experiment/info-bottleneck)
week<N>/<task> # Weekly tasks (e.g., week1/grid-world, week2/communication)

````

### Example Branch Names

✅ **Good:**

- `feature/week1-environment`
- `feature/member1-grid-world`
- `week2/communication-channel`
- `bugfix/entropy-nan-error`
- `docs/contributing-guide`

❌ **Bad:**

- `feature1` (too vague)
- `my-changes` (unclear purpose)
- `test` (what's being tested?)
- `feature-for-week-1` (redundant info)

### Never Push To:

- ❌ `main` - Always use feature branches
- ❌ `develop` - Reserved for integration
- ✅ `feature/your-branch` - ✓ Always
Workflow

### 1. Sync Before Starting

```bash
git fetch upstream
git checkout main
git rebase upstream/main
git push origin main
````

### 2. Create Feature Branch

```bash
git checkout -b week<N>/<task-name>
# Examples: week1/environment, week2/communication, week3/bandwidth
```

### 3. Make Changes & Commit

```bash
git add .
git commit -m "feat(scope): description (Member X)"
# Format: <type>(<scope>): <message> (Member X)
# Types: feat, fix, docs, refactor, test
```

### 4. Keep Branch Updated

```bash
git fetch upstream
git rebase upstream/main
git push origin week<N>/your-task --force-with-lease
```

### 5. Push & Create PR

````bash
git push origin week<N>/your-task
# Create PR on GitHub: Title: [Week X] Feature (Member Y)
```Branch Naming

````

Format: week<N>/<task-name>

✅ week1/grid-world
✅ week2/communication-channel
✅ week3/bandwidth-constraints
✅ week5/metrics-analysis

❌ feature1 (too vague)
❌ my-changes (unclear)

- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `refactor:` Code restructuring (no feature change)
- `test:` Adding tests
- `perf:` Performance improvements
- `style:` Code formatting (black, pylint)
- `ci:` CI/CD changes

### Scopes

- `environment` - Grid world environment changes
- `agent` - Agent implementation changes
- `communication` - Communication channel changes
- `metrics` - Metrics/analysis changes
- `notebooks` - Jupyter notebook changes
- `docs` - Documentation changes

### Examples

✅ **Good:**

```
feat(environment): Add 3-agent grid world (Member 1)

- Implements 5x5 grid with resource collection
- Agents observe local 3x3 window
- Cooperative reward structure
- Can handle arbitrary agent counts

See issue #12
```

```
fix(metrics): Correct entropy calculation NaN error (Member 4)

- Added check for empty message lists
- Prevent log(0) in entropy formula
- Added unit tests

Fixes #45
```

```
docs(contributing): Add Git workflow guide (Member 6)

Complete guide for fork-based contribution model
```

❌ **Bad:**

```
update code
fix bug
add stuff
done (Member 1)
```

---

## Pull Request Process

### PR Description Template

```markdown
## 📝 Description

Brief description of what this PR does.

## 🎯 Type

- [ ] New Feature (Week X)
- [ ] Bug Fix
- [ ] Documentation
- [ ] Refactoring
- [ ] Experiment

## 👥 Team Member

Member [Number] - [Name]

## ✅ Checklist

- [ ] Code tested locally
- [ ] Notebooks run without errors
- [ ] Comments/docstrings added
- [ ] No merge conflicts
- [ ] Changes match weekly milestone

## 🔗 Related Issues

Closes #123 (if applicable)

## 📊 Example Results (if applicable)

Include learning curves, metrics, visualizations
```

### PR Naming Convention

```
[Week X] Feature Name (Member N)
[FIX] Issue Description (Member N)
[DOCS] Document Explanation (Member N)
[REFACTOR] Code Improvement (Member N)
```

### Examples

- `[Week 1] Add GridWorld Environment (Member 1)`
- `[Week 2] Implement Discrete Communication Channel (Member 3)`
- `[FIX] Entropy calculation NaN bug (Member 4)`
- `[DOCS] Contributing guide (Member 6)`

---

## Code Review Checklist

### Reviewers Check:

- [ ] Does code follow project style? (Run `black` and `pylint`)
- [ ] Are functions documented? (Docstrings present)

```
Format: <type>(<scope>): <message> (Member X)

✅ feat(environment): Add 3-agent grid world (Member 1)
✅ feat(agent): Implement Q-learning (Member 2)
✅ fix(metrics): Fix entropy NaN error (Member 4)
✅ docs(readme): Update setup guide (Member 6)

Types: feat, fix, docs, refactor, test, perf, style, ci
Scopes: environment, agent, communication, metrics, notebooks, docs

❌ DON'T: "update code", "fix bug", "done"
# Sync with upstream before pushing
git fetch upstream
git rebase upstream/main

# Conflicts? Edit conflicted files:
# Look for:
# <<<<<<< HEAD
# your changes
# =======
# their changes
# >>>>>>> branch-name

# Fix manually, then:
git add <fixed-file>
git rebase --continue

# Or abort if too complex:
git rebase --abort
```

### Scenario 5: Undo Recent Commits

```bash
# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (discard changes)
git reset --hard HEAD~1

# View commit hash and reset to specific commit
git log --oneline
git reset --hard <commit-hash>
```

### Scenario 6: Recover Deleted Branch

```bash
# Oops, deleted a branch!
git reflog
# Find the commit hash from reflog

git checkout -b recovered-branch <commit-hash>
```

---

## Team-Specific Instructions

### Member 1: Project Lead & Environment Designer

**Branch naming:** `week<N>/environment` or `feature/environment-design`

**Typical workflow:**

```bash
# Week 1 start
git checkout -b week1/environment
# Build GridWors

```

Title Format: [Week X] Feature (Member Y)

Examples:
[Week 1] Add GridWorld Environment (Member 1)
[Week 2] Discrete Communication Channel (Member 3)
[FIX] Entropy NaN bug (Member 4)
[DOCS] Contributing guide (Member 6)

Description:

- What does this PR do?
- Why? (motivation)
- Related issues (optional): Closes #123

```

**Before creating PR:**
- [ ] Code runs without errors
- [ ] Notebooks execute cleanly
- [ ] Commit messages are clear
- [ ] Branch synced with upstream/main
- [ ] No merge conflicts
# Modify channel for token limits
```

---

### Member 4: Metrics & Analysis

**Branch naming:** `week<N>/metrics` or `feature/entropy-analysis`

**Typical workflow:**

```bash
# Week 2: Baseline metrics
git checkout -b week2/metrics
# Implement entropy, vocab size, redundancy
git commit -m "feat(metrics): Add information entropy calculator (Member 4)"

# Week 5: Comprehensive analysis
git fetch upstream && git checkout main && git rebase upstream/main
git checkout -b week5/analysis
# Create analysis visualizations
```

---Troubleshooting

**Merge conflicts?**

```bash
git fetch upstream && git rebase upstream/main
# Edit conflicted files (look for <<<<, ====, >>>>)
git add . && git rebase --continue
```

**Need to sync fork?**

```bash
git fetch upstream && git checkout main && git rebase upstream/main && git push origin main
```

**Undo last commit?**

```bash
git reset --soft HEAD~1  # keep changes
git reset --hard HEAD~1  # discard changes
```

## **Need detailed help?** See [docs/GIT_WORKFLOW_SUMMARY.md](docs/GIT_WORKFLOW_SUMMARY.md)

## Getting Help

**Questions?**

1. Check this guide first
2. Google the error message
3. Ask on team Slack/Discord
4. Open GitHub discussion

**Common errors:**

- `fatal: not a git repository` → Run `git init` or cd to repo
- `Permission denied (publickey)` → Add SSH key to GitHub
- `Your branch is ahead of upstream/main` → Pull/sync before pushing
- `merge conflict` → Edit files, then `git add` and `git commit`

---

## Code of Conduct

Be respectful in:

- Code reviews
- Commit messages
- PR discussions
- Issue comments

We're a team working on open-source research. 🤝

---

**Last Updated:** February 2026

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────┐
│   EMERGENT COMMUNICATION - GIT QUICK REFERENCE      │
├─────────────────────────────────────────────────────┤
│ Fork: https://github.com/original-org/.../fork      │
│                                                     │
│ Clone:        git clone https://github.com/[YOU]/...
│ Remote:       git remote add upstream [UPSTREAM]    │
│ Sync Fork:    git fetch upstream                    │
│               git rebase upstream/main              │
│               git push origin main                  │
│                                                     │
│ New Branch:   git checkout -b feature/my-feature    │
│ Make Changes: [edit files]                          │
│ Status:       git status                            │
│ Stage:        git add .                             │
│ Commit:       git commit -m "feat: description"     │
│ Push:         git push origin feature/my-feature    │
│                                                     │
│ PR:           Create on GitHub UI                   │
│ Review:       Respond to comments                   │
│ Merge:        Maintainer merges when approved       │
│                                                     │
│ Cleanup:      git branch -d feature/my-feature      │
│               git push origin --delete ...          │
└─────────────────────────────────────────────────────┘
```

Member Guidance

| Member | Task          | Branch                  |
| ------ | ------------- | ----------------------- |
| 1      | Environment   | `week<N>/environment`   |
| 2      | RL Agents     | `week<N>/agents`        |
| 3      | Communication | `week<N>/communication` |
| 4      | Metrics       | `week<N>/metrics`       |
| 5      | Experiments   | `week<N>/experiments`   |
| 6      | Documentation | `week<N>/docs`          |

See [docs/team_roles.md](docs/team_roles.md) for full details.

---

## Rules

❌ **DON'T:**

- Push directly to main
- Use vague messages ("update", "fix", "done")
- Commit large files (>100MB)
- Forget Member ID in commits

✅ **DO:**

- Use feature branches (week<N>/<task>)
- Write clear messages with Member ID
- Test before pushing
- Create PRs for review

---

## More Help

- **Quick commands:** [docs/GIT_QUICK_REFERENCE.md](docs/GIT_QUICK_REFERENCE.md)
- **Detailed workflow:** [docs/GIT_WORKFLOW_SUMMARY.md](docs/GIT_WORKFLOW_SUMMARY.md)
- **Setup issues:** [docs/SETUP.md](docs/SETUP.md)
- **Team roles:** [docs/team_roles.md](docs/team_roles.md)

