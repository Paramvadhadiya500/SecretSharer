# Rebuilding SecretSharer on AWS

The AWS backend was torn down to save costs. This guide brings it back.

Region: `ap-south-1` (Mumbai)

## Notes from the teardown (Dec 2026)

- **AWS account:** the stack `deaddrop-v2-dev` was deployed in account **019593221826**
  (the one the local AWS CLI logs into).
- **Account mismatch:** `deaddrop-iac/.github/workflows/deploy.yml` assumes a role in a
  *different* account, **325725540872**. If you push to `main`, GitHub Actions deploys there,
  not to 019593221826. Before rebuilding, decide which account to use and update
  `role-to-assume` to match. Also check billing in 325725540872 in case anything is running there.
- **S3 bucket was already gone:** at teardown, `secretsharer-1-param` returned 404 (Not Found).
  It had already been deleted, or the code refers to an old name. You'll create it again in step 2.
- **Region typo fixed:** `~/.aws/config` had `ap-south-01`. The correct value is `ap-south-1`.
  If the AWS CLI says "Could not connect to the endpoint URL", check this first:
  `aws configure list`.
- **Serverless isn't installed globally.** Use `npx serverless@3 <command>` in place of
  `serverless <command>`, or install it with `npm install -g serverless@3`.

## What gets rebuilt how

| Resource | Created by |
|---|---|
| 4 Lambdas (`initiateUpload`, `completeUpload`, `readSecret`, `dashboardLog`) | `serverless deploy` |
| API Gateway (`/dev/v2/...`) | `serverless deploy` |
| DynamoDB table `SecretSharer-v2` | `serverless deploy` |
| WAF `DeadDrop-DDoS-Protection` | `serverless deploy` |
| SNS topic `DeadDrop-Audit-Alerts` + email subscription | `serverless deploy` |
| S3 bucket `secretsharer-1-param` | **Manual** (step 2) |
| IAM role `GitHubActions-ServerlessDeploy` + GitHub OIDC provider | **Manual**, but kept when tearing down (step 3) |

## Prerequisites

- Node.js 20
- AWS CLI, logged in: `aws sts get-caller-identity` should print your account
- Serverless Framework v3: run through `npx serverless@3` (or `npm install -g serverless@3`)

## Step 1: Install dependencies

```bash
cd deaddrop-iac
npm install
```

## Step 2: Create the S3 bucket

```bash
aws s3 mb s3://secretsharer-1-param --region ap-south-1
aws s3api put-bucket-cors --bucket secretsharer-1-param --cors-configuration file://cors.json
```

If the name is taken (S3 names are global), pick a new name and replace
`secretsharer-1-param` in:

- `deaddrop-iac/serverless.yml` (IAM statements)
- `deaddrop-iac/complete.js`
- `deaddrop-iac/initiate.js`
- `deaddrop-iac/read.js`
- `deaddrop-iac/save.js`

## Step 3: Check the GitHub Actions role (optional)

You need this only if you want pushes to `main` to deploy automatically
(`deaddrop-iac/.github/workflows/deploy.yml`).

```bash
aws iam get-role --role-name GitHubActions-ServerlessDeploy
```

If the role was deleted, recreate:

1. An IAM OIDC identity provider for `token.actions.githubusercontent.com`
   (audience `sts.amazonaws.com`).
2. A role `GitHubActions-ServerlessDeploy` that trusts that provider for the repo
   `Paramvadhadiya500/SecretSharer`. Give it permissions to deploy CloudFormation, Lambda,
   API Gateway, DynamoDB, WAF, SNS, IAM roles, S3 and CloudWatch Logs.

## Step 4: Deploy the backend

```bash
cd deaddrop-iac
npx serverless@3 deploy
```

The output lists the new endpoints, for example:

```
POST - https://<NEW_ID>.execute-api.ap-south-1.amazonaws.com/dev/v2/initiate
POST - https://<NEW_ID>.execute-api.ap-south-1.amazonaws.com/dev/v2/complete
POST - https://<NEW_ID>.execute-api.ap-south-1.amazonaws.com/dev/v2/read
POST - https://<NEW_ID>.execute-api.ap-south-1.amazonaws.com/dev/v2/dashboard
```

You can print them again any time with `npx serverless@3 info`.

## Step 5: Confirm the SNS email

AWS sends a "Subscription Confirmation" email to the address in `serverless.yml`.
Click the link in it, or you won't get audit alerts.

## Step 6: Update the API URLs

The old API ID was `t6g0et1whj`. Replace it with the new one in:

- `deaddrop-cli/deaddrop.js`: `API_URL`
- `index.html`: `saveUrl` and `readUrl`
- `dead-drop-vault/.env.local` (not in git; copy it from `.env.example` if it's missing):

```
NEXT_PUBLIC_API_SAVE_URL=https://<NEW_ID>.execute-api.ap-south-1.amazonaws.com/dev/v2/complete
NEXT_PUBLIC_API_READ_URL=https://<NEW_ID>.execute-api.ap-south-1.amazonaws.com/dev/v2/read
NEXT_PUBLIC_API_DASHBOARD_URL=https://<NEW_ID>.execute-api.ap-south-1.amazonaws.com/dev/v2/dashboard
```

> Check these against your backup of `.env.local` in case the routes were different.

## Step 7: Run the frontend

```bash
cd dead-drop-vault
npm install
npm run dev
```

Open http://localhost:3000 and send and read a test secret to check everything works.

---

## Tearing down again

```bash
cd deaddrop-iac
npx serverless@3 remove                               # Lambdas, API, DynamoDB, WAF, SNS, logs
aws s3 rb s3://secretsharer-1-param --force                # bucket + all objects
```

Keep the IAM role and OIDC provider (they're free). After a day or two, check the
AWS Billing console to make sure charges have stopped.

Note: tearing down deletes all stored secrets (DynamoDB items and S3 objects).
