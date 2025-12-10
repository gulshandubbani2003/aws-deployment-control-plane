# Multi-Repo Deployment Automation

This script automates deployment across multiple GitHub repositories using the JSON config approach with `workflow_dispatch`.

## Features

✅ **Single Branch Approach** - Uses only `dev` branch, no branch creation needed  
✅ **JSON Config Based** - Environment configs stored in `.deploy/envs.json`  
✅ **One-Click Deployment** - Deploy to all repos with a single command  
✅ **Multi-Environment Support** - Deploy to SMC, TRADESMART, TRADEBULLS  
✅ **No Secret Duplication** - Uses environment-based secret suffixes  

## Prerequisites

1. **GitHub Personal Access Token** with `repo` and `workflow` permissions
2. **GitHub CLI** (optional, but recommended for better performance)
3. **Bash** (Linux/Mac/Git Bash on Windows or WSL)

### Windows Users

If you're on Windows, use one of these options:
- **Git Bash** (comes with Git for Windows)
- **WSL** (Windows Subsystem for Linux)
- **PowerShell** (with Git Bash or WSL integration)

## Setup

### 1. Set GitHub Token

**Option A: Environment Variable (Recommended)**
```bash
export GITHUB_TOKEN="your_github_token_here"
```

**Option B: The script will prompt you if token is not set**

### 2. Make Script Executable
```bash
chmod +x deploy-all.sh
```

### 3. Ensure Workflows Support workflow_dispatch

Each repo's workflow should have:
```yaml
on:
  workflow_dispatch:
    inputs:
      env:
        type: choice
        description: "Select Deployment Environment"
        options:
          - smc
          - tradesmart
          - tradebulls
```

## Usage

```bash
./deploy-all.sh <environment>
```

### Examples

```bash
# Deploy to SMC
./deploy-all.sh smc

# Deploy to TRADESMART
./deploy-all.sh tradesmart

# Deploy to TRADEBULLS
./deploy-all.sh tradebulls
```

## Repositories

The script deploys to these 7 repositories:

1. `Tusta-Indicator-System-New`
2. `tusta-postgres-listeners`
3. `Tusta-Backend-Node`
4. `Tusta-Backend-Fastapi`
5. `Tusta-Order-Manager`
6. `Tusta-LTP-Websocket`
7. `Tusta-Position-Manager-Microservices`

## How It Works

1. **Validates** the environment name
2. **Authenticates** with GitHub (token or prompt)
3. **Triggers** `workflow_dispatch` for each repo with the selected environment
4. **Monitors** and reports success/failure for each repository

## Workflow Requirements

Each repository should have a workflow file (e.g., `.github/workflows/deploy.yml`) that:

1. Accepts `workflow_dispatch` with `env` input
2. Loads environment config from `.deploy/envs.json` or uses secret suffixes
3. Uses secrets with environment suffix pattern:
   - `AWS_ACCOUNT_ID_SMC`
   - `AWS_ACCOUNT_ID_TRADESMART`
   - `REDIS_HOST_SMC`
   - `REDIS_PASSWORD_SMC`
   - etc.

## Troubleshooting

### "Failed to trigger workflow"
- Check if the workflow file exists and supports `workflow_dispatch`
- Verify the workflow file name matches (usually `deploy.yml`)
- Ensure GitHub token has `workflow` permission

### "Invalid environment"
- Use lowercase: `smc`, `tradesmart`, `tradebulls`
- Check the valid environments list in the script

### Rate Limiting
- The script includes a 1-second delay between requests
- If you hit rate limits, wait a few minutes and retry

## Notes

- The script triggers workflows but doesn't wait for completion
- Check GitHub Actions UI to monitor deployment progress
- All workflows run on the `dev` branch
- No branches are created or modified

