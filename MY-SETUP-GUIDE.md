# My Attendance Portal Demo - Setup Guide

This is a copy of the "Capture It!" attendance portal, prepared to deploy on
**AWS ECS Fargate** from **your own GitHub repository**.

## What was changed from the original zip
| File | Change | Why |
|---|---|---|
| `.github/workflows/app.yml` | Removed old AWS account ID; account now comes from GitHub variable `AWS_ACCOUNT_ID` | So it deploys to YOUR account |
| `.github/workflows/app.yml` | Role name fixed to `attendance-portal-GitHubActionsOIDCRole` | The old name did not match the role that `bootstrap-oidc.yaml` creates |
| `infrastructure/cloudformation/parameters.json` | VPC, subnet, ECR URI are now `REPLACE_...` placeholders | You fill in your own values |
| `mail.js` | Gmail user/password removed; read from `MAIL_USER` / `MAIL_APP_PASSWORD` env vars | Never keep passwords in code |
| `app.js` | Session secret read from `SESSION_SECRET` env var | Same reason |

## Values you will need (we fill them step by step)
- AWS Account ID (12 digits)
- Default VPC ID (`vpc-...`) in region ap-south-1 (Mumbai)
- One PUBLIC subnet ID (`subnet-...`)
- Your GitHub username and new repo name

## Steps
1. Install tools: Git, Node.js 22, Docker Desktop, AWS CLI
2. Create new GitHub repo and push this code
3. Deploy `bootstrap-oidc.yaml` once (lets GitHub log in to AWS without keys)
4. Fill `parameters.json` + add GitHub variable `AWS_ACCOUNT_ID`
5. Run the GitHub workflow -> open the printed App URL
6. Stop when done: set `DesiredCount` to 0 or delete the stack (avoids cost)
