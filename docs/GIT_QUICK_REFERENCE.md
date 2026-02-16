# Git Quick Reference

**Copy & paste ready commands**

---

## SETUP (one-time)

```bash
# 1. Fork on GitHub
# 2. Clone your fork
git clone https://github.com/YOUR-USERNAME/emergent_communication.git
cd emergent_communication

# 3. Add upstream
git remote add upstream https://github.com/your-org/emergent_communication.git
```

---

## START NEW TASK

```bash
# Sync main
git fetch upstream && git checkout main && git rebase upstream/main

# Create branch
git checkout -b week1/your-task
```

---

## WORK & COMMIT

```bash
# Check changes
git status

# Stage & commit
git add .
git commit -m "feat(scope): description (Member X)"

# View commits
git log --oneline
```

---

## KEEP UPDATED WHILE DEVELOPING

```bash
git fetch upstream
git rebase upstream/main
git push origin week1/your-task --force-with-lease
```

---

## PUSH & CREATE PR

```bash
# Final push
git push origin week1/your-task

# Go to GitHub → Create Pull Request
# Title: [Week 1] Feature (Member X)
```

---

## AFTER MERGE

```bash
git checkout main
git fetch upstream && git rebase upstream/main
git branch -d week1/your-task
git push origin --delete week1/your-task
```

---

## COMMIT MESSAGE FORMAT

```
feat(scope): description (Member X)

Examples:
✅ feat(environment): Add grid world (Member 1)
✅ fix(metrics): Fix entropy bug (Member 4)
✅ docs(readme): Update guide (Member 6)

Types: feat, fix, docs, refactor, test
Scopes: environment, agent, communication, metrics
```

---

## BRANCH NAMING

```
week<N>/<task-name>

Examples:
week1/grid-world
week2/communication
week3/bandwidth
```

---

## QUICK FIXES

**Merge conflicts:**

```bash
# Fix files, then:
git add . && git rebase --continue
```

**Undo last commit:**

```bash
git reset --soft HEAD~1  # keep changes
git reset --hard HEAD~1  # discard
```

**Sync fork:**

```bash
git fetch upstream && git checkout main && git rebase upstream/main && git push origin main
```

**Forgot branch?**

```bash
git checkout -b week1/task; git checkout main; git reset --hard upstream/main
```

---

## KEY COMMANDS

| Command                    | Purpose        |
| -------------------------- | -------------- |
| `git status`               | See changes    |
| `git add .`                | Stage changes  |
| `git commit -m "msg"`      | Commit         |
| `git push origin branch`   | Push           |
| `git fetch upstream`       | Get updates    |
| `git rebase upstream/main` | Sync with main |
| `git log --oneline`        | See history    |

---

## RULES

❌ Never push to main  
❌ No vague messages ("fix", "update")  
✅ Always use feature branch  
✅ Include Member ID in commit

---

## TEAM BRANCHES

| Member | Pattern                 |
| ------ | ----------------------- |
| 1      | `week<N>/environment`   |
| 2      | `week<N>/agents`        |
| 3      | `week<N>/communication` |
| 4      | `week<N>/metrics`       |
| 5      | `week<N>/experiments`   |
| 6      | `week<N>/docs`          |

---

**Need more help? See [CONTRIBUTING.md](../CONTRIBUTING.md)**

**Last Updated:** February 2026
