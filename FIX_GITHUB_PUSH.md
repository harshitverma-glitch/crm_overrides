# Fix GitHub Push Error

## Problem
GitHub is blocking the push because the Personal Access Token doesn't have `workflow` scope for `.github/workflows/ci.yml`.

## Solution 1: Remove .github Directory (Recommended if you don't need CI/CD)

```bash
cd apps/crm_overrides

# Remove .github directory if it exists
rm -rf .github

# Update git
git add .
git commit -m "Remove .github workflows"
git push -u origin main
```

## Solution 2: Add .github to .gitignore

```bash
cd apps/crm_overrides

# Add .github to .gitignore
echo ".github/" >> .gitignore

# Remove from git tracking
git rm -r --cached .github 2>/dev/null || true

# Update git
git add .
git commit -m "Ignore .github workflows"
git push -u origin main
```

## Solution 3: Update Personal Access Token (If you need CI/CD)

1. Go to GitHub Settings → Developer settings → Personal access tokens
2. Create a new token with `workflow` scope
3. Use it when pushing:

```bash
git push -u origin main
# Use the new token with workflow scope
```

## Solution 4: Use SSH Instead

```bash
cd apps/crm_overrides

# Change remote to SSH
git remote set-url origin git@github.com:harshitverma-glitch/crm_overrides.git

# Push
git push -u origin main
```

## Quick Fix (Recommended)

Just remove the .github directory and push:

```bash
cd apps/crm_overrides
rm -rf .github
git add .
git commit -m "Remove .github workflows"
git push -u origin main
```

