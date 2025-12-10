# Quick Start Guide

## One-Time Setup

1. **Get GitHub Token**
   - Go to: https://github.com/settings/tokens
   - Generate new token with `repo` and `workflow` permissions
   - Copy the token

2. **Set Token (choose one method)**

   **Linux/Mac:**
   ```bash
   export GITHUB_TOKEN="your_token_here"
   # Add to ~/.bashrc or ~/.zshrc to make permanent
   ```

   **Windows (Git Bash):**
   ```bash
   export GITHUB_TOKEN="your_token_here"
   # Or add to ~/.bashrc
   ```

3. **Make Script Executable (Linux/Mac/Git Bash)**
   ```bash
   chmod +x deploy-all.sh
   ```

## Deploy to All Repos

```bash
# Deploy to SMC
./deploy-all.sh smc

# Deploy to TRADESMART
./deploy-all.sh tradesmart

# Deploy to TRADEBULLS
./deploy-all.sh tradebulls
```

That's it! The script will:
1. ✅ Trigger workflows for all 7 repos
2. ✅ Use the `dev` branch
3. ✅ Pass the environment parameter
4. ✅ Show success/failure for each repo

## What Happens Next?

- Workflows run on GitHub Actions
- Each workflow reads from `.deploy/envs.json` (if exists) or uses secret suffixes
- Docker images are built and pushed to ECR
- Containers are deployed to EC2 via SSM

## Check Progress

Visit: `https://github.com/YOUR_GITHUB_USERNAME/<repo-name>/actions`

## Troubleshooting

**"Failed to trigger workflow"**
- Check if workflow file exists (usually `deploy.yml`)
- Verify workflow supports `workflow_dispatch` with `env` input
- Check GitHub token permissions

**"Invalid environment"**
- Use lowercase: `smc`, `tradesmart`, `tradebulls`

**Token not working**
- Regenerate token with `repo` and `workflow` scopes
- Make sure token hasn't expired

