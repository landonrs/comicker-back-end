# Deployment Guide

This guide covers deploying the Comicker Back End to AWS using AWS SAM (Serverless Application Model) and CloudFormation.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Deployment Overview](#deployment-overview)
- [First-Time Deployment](#first-time-deployment)
- [Subsequent Deployments](#subsequent-deployments)
- [Environment Configuration](#environment-configuration)
- [IAM Requirements](#iam-requirements)
- [Database Setup](#database-setup)
- [Post-Deployment](#post-deployment)
- [Rollback](#rollback)
- [Troubleshooting](#troubleshooting)

## Prerequisites

Before deploying, ensure you have:

1. **AWS CLI installed and configured:**
   ```bash
   aws --version
   aws configure
   ```

   Configure with:
   - AWS Access Key ID
   - AWS Secret Access Key
   - Default region (e.g., `us-east-1`)
   - Default output format (e.g., `json`)

2. **AWS SAM CLI installed:**
   ```bash
   sam --version
   ```

   Install from: https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install.html

3. **Appropriate AWS permissions:**
   - Create/manage Lambda functions
   - Create/manage API Gateway
   - Create/manage CloudFormation stacks
   - Manage IAM roles (or use existing roles)
   - Access to S3 for deployment artifacts
   - Access to Systems Manager Parameter Store

4. **S3 bucket for deployment artifacts:**
   ```bash
   # Create a deployment bucket (if not exists)
   aws s3 mb s3://comicker-deployment-artifacts --region us-east-1
   ```

## Deployment Overview

The deployment process involves:

1. **Build** - Package Lambda functions and dependencies
2. **Package** - Upload artifacts to S3 and generate deployment template
3. **Deploy** - Create/update CloudFormation stack with Lambda functions and API Gateway

The `template.yaml` file defines:
- **4 Lambda Functions** - GetAllComics, GetComic, CreateComic, VoteOnComic
- **1 Lambda Layer** - ComickerCommon (shared code)
- **API Gateway HTTP API** - Routes to Lambda functions
- **Environment Variables** - System configuration
- **IAM Roles** - Execution permissions

## First-Time Deployment

### Step 1: Build the Application

Build all Lambda functions and layers:

```bash
sam build
```

This creates artifacts in `.aws-sam/build/` including:
- Packaged Lambda function code
- Installed dependencies from requirements.txt files
- Lambda layer with common code

Expected output:
```
Building function 'GetAllComicsFunction'
Building function 'GetComicFunction'
Building function 'CreateComicFunction'
Building function 'voteOnComicFunction'
Building layer 'ComickerCommon'

Build Succeeded
```

### Step 2: Deploy with Guided Setup

For first-time deployment, use guided mode:

```bash
sam deploy --guided
```

You'll be prompted for:

| Prompt | Example Value | Description |
|--------|--------------|-------------|
| **Stack Name** | `comicker-backend-prod` | CloudFormation stack name |
| **AWS Region** | `us-east-1` | Deployment region |
| **Parameter System** | `prod` | Environment identifier (prod/staging/dev) |
| **Confirm changes before deploy** | `Y` | Review changeset before deploying |
| **Allow SAM CLI IAM role creation** | `N` | We use existing IAM role |
| **Disable rollback** | `N` | Enable automatic rollback on failure |
| **Save arguments to samconfig.toml** | `Y` | Save for future deployments |

Example guided deployment:

```
Configuring SAM deploy
======================

        Looking for config file [samconfig.toml] :  Not found

        Setting default arguments for 'sam deploy'
        =========================================
        Stack Name [sam-app]: comicker-backend-prod
        AWS Region [us-east-1]: us-east-1
        Parameter System [prod]: prod
        #Shows you resources changes to be deployed and require a 'Y' to initiate deploy
        Confirm changes before deploy [y/N]: y
        #SAM needs permission to be able to create roles to connect to the resources in your template
        Allow SAM CLI IAM role creation [Y/n]: n
        #Preserves the state of previously provisioned resources when an operation fails
        Disable rollback [y/N]: n
        Save arguments to configuration file [Y/n]: y
        SAM configuration file [samconfig.toml]: samconfig.toml
        SAM configuration environment [default]: default
```

### Step 3: Review and Confirm

SAM will display a changeset showing resources to be created/updated:

```
Previewing CloudFormation changeset before deployment
======================================================

+  AWS::ApiGatewayV2::Api ServerlessHttpApi
+  AWS::ApiGatewayV2::Stage ServerlessHttpApiApiGatewayDefaultStage
+  AWS::Lambda::Function GetAllComicsFunction
+  AWS::Lambda::Function GetComicFunction
+  AWS::Lambda::Function CreateComicFunction
+  AWS::Lambda::Function voteOnComicFunction
+  AWS::Lambda::LayerVersion ComickerCommon

Deploy this changeset? [y/N]: y
```

Type `y` to proceed with deployment.

### Step 4: Monitor Deployment

SAM will:
1. Upload packaged code to S3
2. Create/update CloudFormation stack
3. Provision Lambda functions
4. Create API Gateway
5. Configure event mappings

Progress is shown in the terminal:

```
2025-01-20 10:30:00 - Deployment started
2025-01-20 10:30:15 - CREATE_IN_PROGRESS AWS::CloudFormation::Stack comicker-backend-prod
2025-01-20 10:30:30 - CREATE_IN_PROGRESS AWS::Lambda::LayerVersion ComickerCommon
2025-01-20 10:31:00 - CREATE_COMPLETE AWS::Lambda::LayerVersion ComickerCommon
...
```

### Step 5: Capture Outputs

After successful deployment, SAM displays stack outputs:

```
CloudFormation outputs from deployed stack
-------------------------------------------
Key                 ServerlessHttpApiUrl
Description         API Gateway endpoint URL
Value               https://abc123xyz.execute-api.us-east-1.amazonaws.com
```

**Save this API URL** - you'll need it to access your API.

## Subsequent Deployments

After the first deployment, use the simplified deploy command:

```bash
# Build and deploy in one step
sam build && sam deploy
```

Or deploy without rebuilding (if no code changes):

```bash
sam deploy
```

SAM uses settings saved in `samconfig.toml` from the guided deployment.

### Deploying Specific Changes

If you only changed specific functions, SAM intelligently updates only those resources:

```bash
# Make changes to code
vim lambdas/get_comic/get_comic.py

# Build and deploy
sam build
sam deploy
```

CloudFormation will show:

```
~ AWS::Lambda::Function GetComicFunction (update requires no interruption)
```

## Environment Configuration

### Deploying to Different Environments

Deploy to staging or development environments:

```bash
# Build once
sam build

# Deploy to staging
sam deploy \
  --stack-name comicker-backend-staging \
  --parameter-overrides "System=staging" \
  --config-env staging

# Deploy to development
sam deploy \
  --stack-name comicker-backend-dev \
  --parameter-overrides "System=dev" \
  --config-env dev
```

### Managing Multiple Environments

Create separate config sections in `samconfig.toml`:

```toml
[default.deploy.parameters]
stack_name = "comicker-backend-prod"
region = "us-east-1"
parameter_overrides = "System=prod"

[staging.deploy.parameters]
stack_name = "comicker-backend-staging"
region = "us-east-1"
parameter_overrides = "System=staging"

[dev.deploy.parameters]
stack_name = "comicker-backend-dev"
region = "us-east-1"
parameter_overrides = "System=dev"
```

Deploy with:

```bash
sam deploy --config-env staging
sam deploy --config-env dev
```

## IAM Requirements

### Existing IAM Role

The template uses a pre-existing IAM role:

```
arn:aws:iam::171911271663:role/comicker-backend-lambda-role
```

This role must have the following permissions:

**Trust Policy** (allows Lambda to assume the role):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**Required Permissions:**
- `logs:CreateLogGroup`
- `logs:CreateLogStream`
- `logs:PutLogEvents`
- `ssm:GetParameter` (for database credentials)
- `ec2:CreateNetworkInterface` (if using VPC)
- `ec2:DescribeNetworkInterfaces` (if using VPC)
- `ec2:DeleteNetworkInterface` (if using VPC)

Example policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameter"
      ],
      "Resource": "arn:aws:ssm:us-east-1:171911271663:parameter/comicker-db-creds"
    }
  ]
}
```

### Creating a New IAM Role (Alternative)

If you need to create a new role, remove the `Role:` line from `template.yaml` and let SAM create one:

```yaml
# Remove this line:
Role: arn:aws:iam::171911271663:role/comicker-backend-lambda-role

# SAM will create a role automatically with basic permissions
# Then add SSM permission manually
```

## Database Setup

### Production RDS Instance

Before deploying, ensure you have:

1. **RDS PostgreSQL instance** running in us-east-1
2. **Database and user created:**
   ```sql
   CREATE DATABASE comicker;
   CREATE USER comicker_user WITH PASSWORD 'secure-password';
   GRANT ALL PRIVILEGES ON DATABASE comicker TO comicker_user;
   ```

3. **Schema applied:**
   ```bash
   psql -h your-rds-endpoint.rds.amazonaws.com -U comicker_user -d comicker -f postgres-local/schema.sql
   ```

### Database Credentials in SSM

Store database credentials in AWS Systems Manager Parameter Store:

```bash
aws ssm put-parameter \
  --name "/comicker-db-creds" \
  --type "String" \
  --value '{"user":"comicker_user","password":"your-secure-password"}' \
  --description "Comicker database credentials" \
  --region us-east-1
```

**Important:**
- Use type `SecureString` for better security:
  ```bash
  aws ssm put-parameter \
    --name "/comicker-db-creds" \
    --type "SecureString" \
    --value '{"user":"comicker_user","password":"your-secure-password"}' \
    --description "Comicker database credentials" \
    --region us-east-1
  ```

- Update `common/comic_table.py` if using SecureString:
  ```python
  db_creds = json.loads(ssm_client.get_parameter(Name=DB_PARAMETER, WithDecryption=True)["Parameter"]["Value"])
  ```

Verify the parameter:

```bash
aws ssm get-parameter --name "/comicker-db-creds" --region us-east-1
```

### RDS Endpoint Configuration

Update `common/comic_table.py` with your RDS endpoint:

```python
PROD_ENDPOINT = "your-rds-instance.us-east-1.rds.amazonaws.com"
```

### VPC Configuration (If Needed)

If your RDS is in a VPC, add VPC configuration to `template.yaml`:

```yaml
Globals:
  Function:
    Timeout: 10
    VpcConfig:
      SecurityGroupIds:
        - sg-xxxxxxxxxx  # Security group with RDS access
      SubnetIds:
        - subnet-xxxxxxxx
        - subnet-yyyyyyyy
```

**Note:** VPC Lambdas require NAT Gateway or VPC endpoints for internet access.

## Post-Deployment

### Verify Deployment

1. **Check CloudFormation Stack:**
   ```bash
   aws cloudformation describe-stacks \
     --stack-name comicker-backend-prod \
     --region us-east-1
   ```

2. **Get API URL:**
   ```bash
   aws cloudformation describe-stacks \
     --stack-name comicker-backend-prod \
     --query 'Stacks[0].Outputs[?OutputKey==`ServerlessHttpApiUrl`].OutputValue' \
     --output text
   ```

3. **Test endpoints:**
   ```bash
   API_URL=$(aws cloudformation describe-stacks \
     --stack-name comicker-backend-prod \
     --query 'Stacks[0].Outputs[?OutputKey==`ServerlessHttpApiUrl`].OutputValue' \
     --output text)

   # Test list comics
   curl $API_URL/comics/0

   # Test create comic
   curl -X POST $API_URL/comics/comic/create \
     -H "Content-Type: application/json" \
     -d '{"comicId":"deploy-test-001","title":"Deployment Test","panels":[]}'
   ```

### Monitor Logs

View Lambda function logs in CloudWatch:

```bash
# Get log group name
aws logs describe-log-groups \
  --log-group-name-prefix /aws/lambda/comicker-backend-prod

# Tail logs for a function
sam logs -n GetComicFunction --stack-name comicker-backend-prod --tail
```

Or in AWS Console:
1. Navigate to CloudWatch > Log Groups
2. Find `/aws/lambda/comicker-backend-prod-GetComicFunction-xxxxx`
3. View log streams

### Set Up Monitoring

Create CloudWatch alarms for:

1. **Lambda Errors:**
   ```bash
   aws cloudwatch put-metric-alarm \
     --alarm-name comicker-lambda-errors \
     --comparison-operator GreaterThanThreshold \
     --evaluation-periods 1 \
     --metric-name Errors \
     --namespace AWS/Lambda \
     --period 300 \
     --statistic Sum \
     --threshold 10 \
     --dimensions Name=FunctionName,Value=comicker-backend-prod-GetComicFunction
   ```

2. **API Gateway 5xx errors**
3. **Lambda duration (for timeout warnings)**
4. **Database connection failures**

## Rollback

### Automatic Rollback

If deployment fails, CloudFormation automatically rolls back by default. View rollback status:

```bash
aws cloudformation describe-stack-events \
  --stack-name comicker-backend-prod \
  --max-items 20
```

### Manual Rollback to Previous Version

1. **List stack versions:**
   ```bash
   aws cloudformation list-stacks \
     --stack-status-filter UPDATE_COMPLETE \
     --query "StackSummaries[?StackName=='comicker-backend-prod']"
   ```

2. **Redeploy previous version:**
   ```bash
   # Checkout previous git commit
   git log --oneline
   git checkout <previous-commit-hash>

   # Rebuild and deploy
   sam build && sam deploy
   ```

### Delete Stack (Complete Removal)

To completely remove the deployment:

```bash
sam delete --stack-name comicker-backend-prod
```

**Warning:** This deletes all Lambda functions and API Gateway, but **does not delete** the RDS database or S3 artifacts.

## Troubleshooting

### Deployment Fails: Permission Denied

**Problem:** `User: arn:aws:iam::xxx:user/xxx is not authorized to perform: cloudformation:CreateStack`

**Solution:** Ensure your AWS credentials have CloudFormation, Lambda, and API Gateway permissions.

### Lambda Function Can't Connect to Database

**Problem:** Lambda logs show `unable to connect to the database`

**Solutions:**
1. Verify RDS security group allows Lambda access
2. Check VPC configuration if RDS is in VPC
3. Verify SSM parameter exists:
   ```bash
   aws ssm get-parameter --name "/comicker-db-creds"
   ```
4. Check Lambda IAM role has `ssm:GetParameter` permission

### API Gateway 502 Bad Gateway

**Problem:** API returns 502 errors

**Solutions:**
1. Check Lambda function logs in CloudWatch
2. Verify Lambda function is not timing out (increase timeout in template.yaml)
3. Test Lambda function directly:
   ```bash
   sam local invoke GetComicFunction -e test-event.json
   ```

### Changes Not Reflected After Deploy

**Problem:** Code changes don't appear in deployed Lambda

**Solutions:**
1. Ensure you ran `sam build` before `sam deploy`
2. Clear build cache:
   ```bash
   rm -rf .aws-sam
   sam build
   sam deploy
   ```
3. Verify correct stack name in deployment

### Lambda Layer Not Found

**Problem:** Lambda can't import from layer: `No module named 'comic_table'`

**Solutions:**
1. Verify layer is built:
   ```bash
   sam build ComickerCommon
   ```
2. Check layer is referenced in function definition (template.yaml)
3. Verify common/requirements.txt exists

### Deployment Stack Stuck

**Problem:** CloudFormation stack shows `UPDATE_IN_PROGRESS` for extended time

**Solutions:**
1. Check stack events:
   ```bash
   aws cloudformation describe-stack-events \
     --stack-name comicker-backend-prod
   ```
2. Wait for automatic timeout and rollback
3. If stuck for >1 hour, contact AWS support

## CI/CD Integration

### GitHub Actions Example

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to AWS

on:
  push:
    branches: [ master ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2

      - uses: actions/setup-python@v2
        with:
          python-version: '3.8'

      - uses: aws-actions/setup-sam@v2

      - uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Build and Deploy
        run: |
          sam build
          sam deploy --no-confirm-changeset --no-fail-on-empty-changeset
```

## Best Practices

1. **Use separate stacks for different environments** (prod, staging, dev)
2. **Tag resources** for cost tracking:
   ```yaml
   Tags:
     Environment: prod
     Project: comicker
   ```
3. **Enable X-Ray tracing** for debugging:
   ```yaml
   Globals:
     Function:
       Tracing: Active
   ```
4. **Use CloudFormation change sets** to review changes before deployment
5. **Implement blue/green deployments** using Lambda aliases and versions
6. **Monitor costs** using AWS Cost Explorer
7. **Back up RDS database** before major deployments
8. **Test in staging** before deploying to production

## Next Steps

- Set up CloudWatch dashboards for monitoring
- Implement automated testing in CI/CD pipeline
- Configure custom domain name for API Gateway
- Enable API Gateway access logging
- Implement request throttling and API keys for security
- Set up AWS Backup for RDS snapshots
