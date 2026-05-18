---
description: >
  Deploys the current branch to the staging environment. Runs pre-deploy checks,
  builds the app, and reports the result. Use when the user says "deploy to staging"
  or "push to staging".
---

# Deploy to Staging

## Pre-Deploy Status

**Current branch:** !`git branch --show-current`
**Latest commit:** !`git log -1 --oneline`
**Uncommitted changes:** !`git status --short`

---

## Deploy Instructions

Follow these steps in order. Stop and report if any step fails.

### Step 1: Pre-flight Checks

1. Verify we are NOT on `main` (refuse to deploy main directly — use the release process)
2. Verify there are no uncommitted changes (`git status` should be clean)
3. Run tests: `pytest tests/unit/ -q`
4. If tests fail, report the failures and stop — do not proceed

### Step 2: Build

1. Pull latest from origin: `git fetch origin`
2. Check that the branch is up to date with `origin/{branch}`
3. Build the Docker image: `docker build -t myapp:staging-$(git rev-parse --short HEAD) .`
4. Verify the build succeeded

### Step 3: Deploy

1. Tag the image: `docker tag myapp:staging-$(git rev-parse --short HEAD) registry.example.com/myapp:staging`
2. Push to registry: `docker push registry.example.com/myapp:staging`
3. Trigger deployment: `kubectl rollout restart deployment/myapp-staging -n staging`
4. Wait for rollout: `kubectl rollout status deployment/myapp-staging -n staging --timeout=120s`

### Step 4: Smoke Test

1. Wait 10 seconds for the service to stabilize
2. Hit the health endpoint: `curl -sf https://staging.example.com/health`
3. Report the response

### Step 5: Report

Summarize the deployment:
- ✅ or ❌ for each step
- The image tag that was deployed
- The staging URL: https://staging.example.com
- Any warnings or issues to be aware of
