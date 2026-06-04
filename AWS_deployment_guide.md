# AWS Deployment Guide — CDW (Course Design Workbench)

This guide walks you through deploying the CDW Flask application on AWS with
**continuous deployment from GitHub**. Every push to the `main` branch
automatically runs tests and deploys the latest code to AWS — no manual SSH
or laptop-based deployment required.

```
┌────────────┐      ┌─────────────────────┐      ┌────────────────────┐
│  Developer  │─────▶│  GitHub (main)       │─────▶│  AWS (production)   │
│  git push   │      │  Actions CI/CD       │      │  EC2 / Gunicorn     │
└────────────┘      └─────────────────────┘      └────────────────────┘
```

The guide covers:

- **Part I — One-Time AWS Infrastructure Setup** — VPC, RDS PostgreSQL, S3 data files, EC2 server, and IAM roles.
- **Part II — Continuous Deployment Pipeline** — GitHub Actions workflow that tests, builds, and deploys on every push to `main`.
- **Part III — Common Concerns** — HTTPS with TLS certificates, monitoring and log management, database backup/restore, security hardening, cost estimates, and troubleshooting.

> **⚠️ Key Principle: No Deployment from Localhost**
>
> All deployments flow through **GitHub → GitHub Actions → AWS**. You should
> **never** SSH into the server to manually `git pull`, install packages, or
> restart services. The CI/CD pipeline handles all of this automatically.
>
> The only time you SSH into the server is for:
> - **One-time initial setup** (Part I) — installing base packages, configuring Nginx and systemd.
> - **Troubleshooting** — checking logs, diagnosing connectivity issues.

---

## Table of Contents

### Part I — One-Time AWS Infrastructure Setup

1. [Prerequisites](#1-prerequisites)
2. [Architecture Overview](#2-architecture-overview)
3. [Networking — VPC and Subnets](#3-networking--vpc-and-subnets)
4. [Security Groups](#4-security-groups)
5. [Database — RDS PostgreSQL](#5-database--rds-postgresql)
6. [Data File Storage — S3](#6-data-file-storage--s3)
7. [IAM Roles and Policies](#7-iam-roles-and-policies)
8. [Launch and Configure the EC2 Instance](#8-launch-and-configure-the-ec2-instance)
9. [Initialise the Database and Admin User](#9-initialise-the-database-and-admin-user)

### Part II — Continuous Deployment Pipeline

10. [Pipeline Overview](#10-pipeline-overview)
11. [GitHub ↔ AWS Authentication (OIDC)](#11-github--aws-authentication-oidc)
12. [GitHub Repository Secrets](#12-github-repository-secrets)
    - [12.1 Branch Protection Rules](#121-github-branch-protection-rules)
    - [12.2 GitHub Environments and Deployment Protection](#122-github-environments-and-deployment-protection)
13. [The GitHub Actions Workflow](#13-the-github-actions-workflow)
    - [13.1 Deployment Notifications](#131-deployment-notifications-optional)
    - [13.2 README Status Badge](#132-readme-status-badge)
14. [Deployment Script on the EC2 Instance](#14-deployment-script-on-the-ec2-instance)
15. [First Deployment via the Pipeline](#15-first-deployment-via-the-pipeline)
16. [How Continuous Deployment Works](#16-how-continuous-deployment-works)
17. [Rollback Procedure](#17-rollback-procedure)

### Part III — Common Concerns

18. [HTTPS and Domain Setup](#18-https-and-domain-setup)
    - [18.6 Flask Application Security](#186-flask-application-security-built-in)
    - [18.7 Nginx Rate Limiting and Abuse Prevention](#187-nginx-rate-limiting-and-abuse-prevention)
19. [Environment Variables Reference](#19-environment-variables-reference)
20. [Data Files Setup](#20-data-files-setup)
21. [Post-Deployment Verification](#21-post-deployment-verification)
22. [Security Hardening — Step-by-Step](#22-security-hardening--step-by-step)
    - [22.1 Generate a Production SECRET_KEY](#221-generate-a-production-secret_key)
    - [22.2 SSH Hardening](#222-ssh-hardening)
    - [22.3 AWS WAF — Web Application Firewall](#223-aws-waf--web-application-firewall-optional)
    - [22.4 VPC Flow Logs](#224-vpc-flow-logs)
    - [22.5 Secrets Rotation Procedure](#225-secrets-rotation-procedure)
    - [22.6 IAM Least-Privilege Review](#226-iam-least-privilege-review)
    - [22.7 Security Hardening Summary Checklist](#227-security-hardening-summary-checklist)
23. [Monitoring and Log Management](#23-monitoring-and-log-management)
24. [Database Backup and Restore](#24-database-backup-and-restore)
25. [Cost Estimates](#25-cost-estimates)
26. [Troubleshooting](#26-troubleshooting)

---

# Part I — One-Time AWS Infrastructure Setup

These steps are performed **once** to create the AWS infrastructure. After this
initial setup, all subsequent deployments happen automatically through the CI/CD
pipeline (Part II).

## 1. Prerequisites

Before you begin, ensure you have:

- [ ] An **AWS account** with billing enabled.
- [ ] The **AWS CLI** installed and configured on your workstation (`aws configure`) — needed only for the one-time infrastructure setup.
- [ ] The CDW application repository hosted on **GitHub** (public or private).
- [ ] The **four required Excel data files** (see [Section 20](#20-data-files-setup)).
- [ ] A domain name (optional, but recommended for HTTPS).

### Required AWS Permissions (for initial setup)

Your IAM user/role needs these permissions **for the one-time infrastructure setup only**:

| Service | Permissions | Purpose |
|---|---|---|
| EC2 | `ec2:*` | Launch instance, create VPC/subnets/security groups |
| RDS | `rds:*` | Create PostgreSQL database |
| S3 | `s3:*` | Create bucket for data files |
| IAM | `iam:CreateRole`, `iam:PutRolePolicy`, `iam:CreateInstanceProfile`, `iam:AddRoleToInstanceProfile`, `iam:CreateOpenIDConnectProvider` | IAM roles for EC2 and GitHub Actions OIDC |
| SSM | `ssm:PutParameter`, `ssm:GetParameter` | Store secrets in Parameter Store |
| ACM | `acm:*` | (Optional) TLS certificate for HTTPS |

---

## 2. Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  GitHub                                                                     │
│  ┌───────────────────────────────────────────────────────┐                  │
│  │  Push to main ──▶ GitHub Actions Workflow              │                  │
│  │                   1. Run smoke tests                   │                  │
│  │                   2. Authenticate via OIDC              │                  │
│  │                   3. Trigger deploy on EC2 via SSM      │                  │
│  └───────────────────────────────────────────────────────┘                  │
│                              │                                              │
│                              ▼                                              │
│  AWS  ┌─────────────────────────────────────────────────────────────────┐   │
│       │                    VPC (10.0.0.0/16)                            │   │
│       │                                                                 │   │
│       │  ┌──────────────────┐       ┌──────────────────────────┐        │   │
│       │  │  Public Subnet    │       │  Private Subnet(s)       │        │   │
│       │  │                  │       │                          │        │   │
│       │  │  ┌────────────┐  │       │  ┌────────────────────┐  │        │   │
│       │  │  │  EC2        │  │       │  │  RDS PostgreSQL     │  │        │   │
│       │  │  │  Flask +    │──┼───────┼─▶│  (db.t3.micro+)     │  │        │   │
│       │  │  │  Gunicorn + │  │       │  │  Auto backups       │  │        │   │
│       │  │  │  Nginx      │  │       │  │  Encrypted          │  │        │   │
│       │  │  └──────┬──────┘  │       │  └────────────────────┘  │        │   │
│       │  │         │        │       │                          │        │   │
│       │  └─────────┼────────┘       └──────────────────────────┘        │   │
│       │            │                                                    │   │
│       └────────────┼────────────────────────────────────────────────────┘   │
│                    │                                                        │
│                    ▼                                                        │
│           ┌────────────────┐                                                │
│           │  Amazon S3      │                                                │
│           │  (data files)   │                                                │
│           └────────────────┘                                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

| Component | Role | Benefit |
|---|---|---|
| **GitHub Actions** | CI/CD pipeline | Automated testing and deployment on every push — no manual SSH needed. |
| **OIDC Federation** | Keyless AWS auth | GitHub Actions authenticates to AWS without storing long-lived access keys. |
| **EC2 + Gunicorn + Nginx** | Application compute | Familiar, SSH-accessible for debugging. |
| **RDS PostgreSQL** | Relational database | Concurrent access, automated backups, encryption at rest. |
| **S3** | Data file storage | Durable, versioned, decoupled from compute. |
| **SSM Parameter Store** | Secrets management | Securely stores database passwords, API keys. |

> **Why not SQLite?** SQLite uses file-level locking (one writer at a time), lives
> on a single disk (no backups, no scaling), and cannot be shared between instances.
> RDS PostgreSQL resolves all of these issues. The CDW application already supports
> PostgreSQL — just set the `DATABASE_URL` environment variable.

---

## 3. Networking — VPC and Subnets

If you already have a VPC with public and private subnets, skip to [Section 4](#4-security-groups).

```bash
# Create a VPC
VPC_ID=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
    --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=cdw-vpc}]' \
    --query 'Vpc.VpcId' --output text)

# Enable DNS hostnames (required for RDS endpoints)
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames

# Create public subnets (for EC2) — two AZs recommended (required if using ALB)
PUB_SUBNET=$(aws ec2 create-subnet --vpc-id $VPC_ID \
    --cidr-block 10.0.1.0/24 --availability-zone ap-southeast-1a \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=cdw-public-1a}]' \
    --query 'Subnet.SubnetId' --output text)

PUB_SUBNET_2=$(aws ec2 create-subnet --vpc-id $VPC_ID \
    --cidr-block 10.0.2.0/24 --availability-zone ap-southeast-1b \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=cdw-public-1b}]' \
    --query 'Subnet.SubnetId' --output text)

# Create private subnets (for RDS — two AZs required for DB subnet group)
PRIV_SUBNET=$(aws ec2 create-subnet --vpc-id $VPC_ID \
    --cidr-block 10.0.10.0/24 --availability-zone ap-southeast-1a \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=cdw-private-1a}]' \
    --query 'Subnet.SubnetId' --output text)

PRIV_SUBNET_2=$(aws ec2 create-subnet --vpc-id $VPC_ID \
    --cidr-block 10.0.11.0/24 --availability-zone ap-southeast-1b \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=cdw-private-1b}]' \
    --query 'Subnet.SubnetId' --output text)

# Create an Internet Gateway and attach it
IGW_ID=$(aws ec2 create-internet-gateway \
    --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=cdw-igw}]' \
    --query 'InternetGateway.InternetGatewayId' --output text)
aws ec2 attach-internet-gateway --vpc-id $VPC_ID --internet-gateway-id $IGW_ID

# Create a public route table and associate it
RTB_ID=$(aws ec2 create-route-table --vpc-id $VPC_ID \
    --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=cdw-public-rt}]' \
    --query 'RouteTable.RouteTableId' --output text)
aws ec2 create-route --route-table-id $RTB_ID \
    --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
aws ec2 associate-route-table --route-table-id $RTB_ID --subnet-id $PUB_SUBNET
aws ec2 associate-route-table --route-table-id $RTB_ID --subnet-id $PUB_SUBNET_2
```

---

## 4. Security Groups

```bash
# Application server security group
APP_SG=$(aws ec2 create-security-group --group-name cdw-app-sg \
    --description "CDW application server" --vpc-id $VPC_ID \
    --query 'GroupId' --output text)

# Only open what is needed:
MY_IP=$(curl -s https://checkip.amazonaws.com)

aws ec2 authorize-security-group-ingress --group-id $APP_SG \
    --protocol tcp --port 22 --cidr ${MY_IP}/32             # SSH — your IP only
aws ec2 authorize-security-group-ingress --group-id $APP_SG \
    --protocol tcp --port 80 --cidr 0.0.0.0/0               # HTTP
aws ec2 authorize-security-group-ingress --group-id $APP_SG \
    --protocol tcp --port 443 --cidr 0.0.0.0/0              # HTTPS

# Database security group — only allow the app server
DB_SG=$(aws ec2 create-security-group --group-name cdw-db-sg \
    --description "CDW RDS PostgreSQL" --vpc-id $VPC_ID \
    --query 'GroupId' --output text)

aws ec2 authorize-security-group-ingress --group-id $DB_SG \
    --protocol tcp --port 5432 --source-group $APP_SG       # PostgreSQL from app only
```

---

## 5. Database — RDS PostgreSQL

```bash
# Create a DB subnet group (RDS requires subnets in ≥ 2 AZs)
aws rds create-db-subnet-group \
    --db-subnet-group-name cdw-db-subnets \
    --db-subnet-group-description "CDW private subnets for RDS" \
    --subnet-ids $PRIV_SUBNET $PRIV_SUBNET_2

# Store the database password in SSM Parameter Store (never hard-code it)
aws ssm put-parameter \
    --name "/cdw/db-password" \
    --type SecureString \
    --value "CHOOSE-A-STRONG-DB-PASSWORD"

# Create the RDS instance
aws rds create-db-instance \
    --db-instance-identifier cdw-db \
    --db-instance-class db.t3.micro \
    --engine postgres \
    --engine-version 16 \
    --master-username cdw_admin \
    --master-user-password "$(aws ssm get-parameter --name /cdw/db-password \
        --with-decryption --query 'Parameter.Value' --output text)" \
    --allocated-storage 20 \
    --storage-type gp3 \
    --db-name cdw_db \
    --vpc-security-group-ids $DB_SG \
    --db-subnet-group-name cdw-db-subnets \
    --backup-retention-period 7 \
    --storage-encrypted \
    --no-publicly-accessible \
    --tags Key=Project,Value=CDW

echo "Waiting for RDS instance to become available (5–10 minutes)..."
aws rds wait db-instance-available --db-instance-identifier cdw-db

# Get the RDS endpoint
RDS_ENDPOINT=$(aws rds describe-db-instances \
    --db-instance-identifier cdw-db \
    --query 'DBInstances[0].Endpoint.Address' --output text)
echo "RDS endpoint: $RDS_ENDPOINT"
```

> **Key settings:**
> - `--no-publicly-accessible` — the database is only reachable from within the VPC.
> - `--backup-retention-period 7` — automated daily snapshots kept for 7 days with point-in-time recovery.
> - `--storage-encrypted` — data at rest encrypted with the default AWS KMS key.

---

## 6. Data File Storage — S3

```bash
# Create a private S3 bucket (replace <ACCOUNT_ID> with your AWS account ID)
aws s3api create-bucket \
    --bucket cdw-data-<ACCOUNT_ID> \
    --region ap-southeast-1 \
    --create-bucket-configuration LocationConstraint=ap-southeast-1

# Enable versioning (protects against accidental overwrites)
aws s3api put-bucket-versioning \
    --bucket cdw-data-<ACCOUNT_ID> \
    --versioning-configuration Status=Enabled

# Block all public access
aws s3api put-public-access-block \
    --bucket cdw-data-<ACCOUNT_ID> \
    --public-access-block-configuration \
        BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

# Upload the four required data files from your local machine
aws s3 cp data/ s3://cdw-data-<ACCOUNT_ID>/data/ --recursive
```

---

## 7. IAM Roles and Policies

### 7.1 EC2 Instance Role

The EC2 instance needs permissions to read S3 data files and SSM parameters:

```bash
# Create the trust policy
cat > /tmp/ec2-trust-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

# Create the role
aws iam create-role \
    --role-name cdw-ec2-role \
    --assume-role-policy-document file:///tmp/ec2-trust-policy.json

# Attach permissions policy
cat > /tmp/cdw-ec2-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "S3ReadDataFiles",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::cdw-data-<ACCOUNT_ID>",
        "arn:aws:s3:::cdw-data-<ACCOUNT_ID>/*"
      ]
    },
    {
      "Sid": "SSMReadSecrets",
      "Effect": "Allow",
      "Action": ["ssm:GetParameter"],
      "Resource": "arn:aws:ssm:ap-southeast-1:<ACCOUNT_ID>:parameter/cdw/*"
    }
  ]
}
EOF

aws iam put-role-policy \
    --role-name cdw-ec2-role \
    --policy-name cdw-ec2-policy \
    --policy-document file:///tmp/cdw-ec2-policy.json

# Create an instance profile and attach the role
aws iam create-instance-profile --instance-profile-name cdw-ec2-profile
aws iam add-role-to-instance-profile \
    --instance-profile-name cdw-ec2-profile \
    --role-name cdw-ec2-role
```

### 7.2 GitHub Actions OIDC Role

This role allows GitHub Actions to authenticate to AWS **without storing
long-lived access keys** as GitHub Secrets. Instead, GitHub's OIDC provider
issues a short-lived token that AWS trusts.

```bash
# Step 1: Create the OIDC identity provider (one-time per AWS account)
# Get GitHub's OIDC thumbprint (stable value)
THUMBPRINT="6938fd4d98bab03faadb97b34396831e3780aea1"

aws iam create-open-id-connect-provider \
    --url "https://token.actions.githubusercontent.com" \
    --client-id-list "sts.amazonaws.com" \
    --thumbprint-list "$THUMBPRINT"

# Step 2: Create the IAM role that GitHub Actions will assume
# Replace <YOUR_GITHUB_ORG> and <YOUR_REPO> with your values (e.g. evanlow/cdw)
cat > /tmp/github-actions-trust-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:<YOUR_GITHUB_ORG>/<YOUR_REPO>:ref:refs/heads/main"
        }
      }
    }
  ]
}
EOF

aws iam create-role \
    --role-name cdw-github-actions-role \
    --assume-role-policy-document file:///tmp/github-actions-trust-policy.json

# Step 3: Grant the role permission to send commands via SSM
cat > /tmp/github-actions-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SSMSendCommand",
      "Effect": "Allow",
      "Action": [
        "ssm:SendCommand",
        "ssm:GetCommandInvocation"
      ],
      "Resource": [
        "arn:aws:ssm:ap-southeast-1::document/AWS-RunShellScript",
        "arn:aws:ec2:ap-southeast-1:<ACCOUNT_ID>:instance/*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/Project": "CDW"
        }
      }
    },
    {
      "Sid": "SSMDescribeInstances",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances"
      ],
      "Resource": "*"
    }
  ]
}
EOF

aws iam put-role-policy \
    --role-name cdw-github-actions-role \
    --policy-name cdw-github-actions-deploy-policy \
    --policy-document file:///tmp/github-actions-policy.json

echo "GitHub Actions role ARN:"
echo "arn:aws:iam::<ACCOUNT_ID>:role/cdw-github-actions-role"
echo "(Save this — you will need it for GitHub Secrets in Section 12)"
```

> **Why OIDC instead of access keys?**
> - No long-lived credentials to rotate or leak.
> - Tokens are scoped to a specific repo and branch (`main` only).
> - AWS CloudTrail logs every authentication for auditing.
> - This is the [AWS-recommended approach](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services) for GitHub Actions.

---

## 8. Launch and Configure the EC2 Instance

### 8.1 Launch the Instance

```bash
# Look up the latest Amazon Linux 2023 AMI
AL2023_AMI=$(aws ec2 describe-images \
    --owners amazon \
    --filters "Name=name,Values=al2023-ami-2023.*-x86_64" "Name=state,Values=available" \
    --query 'sort_by(Images, &CreationDate)[-1].ImageId' --output text)

INSTANCE_ID=$(aws ec2 run-instances \
    --image-id $AL2023_AMI \
    --instance-type t3.small \
    --key-name <YOUR_KEY_PAIR> \
    --security-group-ids $APP_SG \
    --subnet-id $PUB_SUBNET \
    --iam-instance-profile Name=cdw-ec2-profile \
    --associate-public-ip-address \
    --block-device-mappings '[{"DeviceName":"/dev/xvda","Ebs":{"VolumeSize":20,"VolumeType":"gp3"}}]' \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=cdw-app},{Key=Project,Value=CDW}]' \
    --query 'Instances[0].InstanceId' --output text)

aws ec2 wait instance-running --instance-ids $INSTANCE_ID

PUBLIC_IP=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID \
    --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "EC2 Instance ID: $INSTANCE_ID"
echo "EC2 Public IP: $PUBLIC_IP"
echo "(Save the Instance ID — you will need it for GitHub Secrets in Section 12)"
```

> **Important:** The `Project=CDW` tag is required — the GitHub Actions IAM
> policy in [Section 7.2](#72-github-actions-oidc-role) uses a `Condition` block
> that restricts SSM commands to instances with this exact tag key and value.
> If you change the tag here, you must also update the IAM policy.

### 8.1.1 Allocate an Elastic IP (Recommended)

By default, your EC2 instance receives a **dynamic** public IP that **changes**
every time the instance is stopped and restarted. An **Elastic IP** gives you a
**static** public IP that persists across instance stop/start cycles.

This is **required** if you plan to:
- Point a domain name (DNS) at your instance.
- Use Certbot for HTTPS certificates (Certbot needs a stable IP/domain).
- SSH into the server reliably.

```bash
# Allocate an Elastic IP
ALLOC_ID=$(aws ec2 allocate-address --domain vpc \
    --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=cdw-eip},{Key=Project,Value=CDW}]' \
    --query 'AllocationId' --output text)

# Associate it with your EC2 instance
aws ec2 associate-address --allocation-id $ALLOC_ID --instance-id $INSTANCE_ID

# Get the new static IP
ELASTIC_IP=$(aws ec2 describe-addresses --allocation-ids $ALLOC_ID \
    --query 'Addresses[0].PublicIp' --output text)
echo "Elastic IP: $ELASTIC_IP"
echo "(Use this IP for DNS records and SSH going forward)"
```

> **Cost:** Elastic IPs are free as long as they are associated with a running
> instance. AWS charges ~$3.65/month for an Elastic IP that is **not** associated
> with any instance, so release it if you shut down the server permanently:
> `aws ec2 release-address --allocation-id $ALLOC_ID`

### 8.2 Install System Dependencies (One-Time SSH)

This is one of the few times you SSH into the server directly:

```bash
ssh -i your-key.pem ec2-user@$PUBLIC_IP

# ── On the EC2 instance: ──

# Update system packages
sudo dnf update -y

# Install Python, Git, Nginx, and the SSM Agent (for CI/CD commands)
sudo dnf install -y python3.11 python3.11-pip git nginx amazon-ssm-agent

# Ensure SSM Agent is running (required for GitHub Actions to trigger deploys)
sudo systemctl enable amazon-ssm-agent
sudo systemctl start amazon-ssm-agent

# Clone the repository (initial clone — CI/CD will git pull going forward)
cd /home/ec2-user
git clone https://github.com/<YOUR_GITHUB_ORG>/<YOUR_REPO>.git cdw
cd cdw

# Create a virtual environment
python3.11 -m venv venv
source venv/bin/activate

# Install Python dependencies
pip install -r requirements.txt
pip install gunicorn psycopg2-binary

# Sync data files from S3
aws s3 sync s3://cdw-data-<ACCOUNT_ID>/data/ /home/ec2-user/cdw/data/

# Create required directories
mkdir -p instance outputs
```

> **Note:** `psycopg2-binary` is the PostgreSQL driver that SQLAlchemy needs to
> connect to RDS. It is not in the base `requirements.txt` because local development
> uses SQLite.

### 8.3 Configure Environment Variables

```bash
# Retrieve the RDS endpoint
RDS_ENDPOINT=$(aws rds describe-db-instances \
    --db-instance-identifier cdw-db \
    --query 'DBInstances[0].Endpoint.Address' --output text)

# Retrieve the DB password from SSM
DB_PASSWORD=$(aws ssm get-parameter --name /cdw/db-password \
    --with-decryption --query 'Parameter.Value' --output text)

# Create the environment file
cat > /home/ec2-user/cdw/.env << EOF
APP_ENV=production
FLASK_PORT=5000
SECRET_KEY=$(python3.11 -c "import secrets; print(secrets.token_hex(32))")
DATABASE_URL=postgresql://cdw_admin:${DB_PASSWORD}@${RDS_ENDPOINT}:5432/cdw_db

# Optional: Enable AI-powered generation
# OPENAI_API_KEY=sk-your-openai-api-key

# S3 bucket for data file sync
CDW_DATA_BUCKET=cdw-data-<ACCOUNT_ID>
EOF

# Protect the secrets file
chmod 600 /home/ec2-user/cdw/.env
```

### 8.4 Set Up Gunicorn (systemd) and Nginx

```bash
# Create the log directory
sudo mkdir -p /var/log/cdw
sudo chown ec2-user:ec2-user /var/log/cdw

# Create the Gunicorn systemd service
sudo tee /etc/systemd/system/cdw.service << 'EOF'
[Unit]
Description=CDW Flask Application (Production)
After=network.target

[Service]
User=ec2-user
Group=ec2-user
WorkingDirectory=/home/ec2-user/cdw
EnvironmentFile=/home/ec2-user/cdw/.env
ExecStart=/home/ec2-user/cdw/venv/bin/gunicorn \
    "app:create_app('production')" \
    --bind 127.0.0.1:8000 \
    --workers 3 \
    --timeout 180 \
    --access-logfile /var/log/cdw/access.log \
    --error-logfile /var/log/cdw/error.log
Restart=always

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable cdw

# Configure Nginx as a reverse proxy
sudo tee /etc/nginx/conf.d/cdw.conf << 'EOF'
server {
    listen 80;
    server_name _;

    client_max_body_size 20M;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 180s;
    }

    location /static/ {
        alias /home/ec2-user/cdw/app/static/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
EOF

sudo nginx -t
sudo systemctl enable nginx
sudo systemctl restart nginx

# Start the application
sudo systemctl start cdw
sudo systemctl status cdw
```

### 8.5 Create the Deployment Script

This script is what the CI/CD pipeline calls to deploy new code. Create it on
the EC2 instance:

```bash
cat > /home/ec2-user/cdw/scripts/deploy.sh << 'SCRIPT'
#!/bin/bash
# ── CDW Deployment Script ──
# Called by GitHub Actions via SSM Run Command.
# Pulls latest code, installs dependencies, syncs data files, and restarts.
set -euo pipefail

APP_DIR="/home/ec2-user/cdw"
VENV="$APP_DIR/venv"
LOG="/var/log/cdw/deploy.log"

echo "========================================" | tee -a "$LOG"
echo "Deploy started at $(date -u +%Y-%m-%dT%H:%M:%SZ)" | tee -a "$LOG"
echo "========================================" | tee -a "$LOG"

cd "$APP_DIR"

# Step 1: Pull latest code from GitHub
echo "[1/5] Pulling latest code..." | tee -a "$LOG"
git fetch origin main 2>&1 | tee -a "$LOG"
git reset --hard origin/main 2>&1 | tee -a "$LOG"
echo "  Commit: $(git rev-parse --short HEAD)" | tee -a "$LOG"

# Step 2: Install/update Python dependencies
echo "[2/5] Installing dependencies..." | tee -a "$LOG"
source "$VENV/bin/activate"
pip install -q -r requirements.txt 2>&1 | tee -a "$LOG"
pip install -q gunicorn psycopg2-binary 2>&1 | tee -a "$LOG"

# Step 3: Sync data files from S3 (if bucket is configured)
if [ -n "${CDW_DATA_BUCKET:-}" ]; then
    echo "[3/5] Syncing data files from S3..." | tee -a "$LOG"
    aws s3 sync "s3://$CDW_DATA_BUCKET/data/" "$APP_DIR/data/" 2>&1 | tee -a "$LOG"
else
    echo "[3/5] Skipping S3 sync (CDW_DATA_BUCKET not set)" | tee -a "$LOG"
fi

# Step 4: Run database migrations (create_all is idempotent)
echo "[4/5] Running database migrations..." | tee -a "$LOG"
source "$APP_DIR/.env"
python -c "
from app import create_app, db
app = create_app('production')
with app.app_context():
    db.create_all()
    print('Database schema up to date.')
" 2>&1 | tee -a "$LOG"

# Step 5: Restart the application
echo "[5/5] Restarting CDW service..." | tee -a "$LOG"
sudo systemctl restart cdw 2>&1 | tee -a "$LOG"

# Wait for the service to stabilise then health-check
sleep 3
if curl -sf http://127.0.0.1:8000/ > /dev/null 2>&1; then
    echo "✅ Deploy successful — app is healthy" | tee -a "$LOG"
else
    echo "❌ Deploy warning — health check failed (check logs)" | tee -a "$LOG"
    sudo systemctl status cdw --no-pager 2>&1 | tee -a "$LOG"
    exit 1
fi

echo "Deploy completed at $(date -u +%Y-%m-%dT%H:%M:%SZ)" | tee -a "$LOG"
SCRIPT

mkdir -p /home/ec2-user/cdw/scripts
chmod +x /home/ec2-user/cdw/scripts/deploy.sh
```

> **Tip:** Put `scripts/deploy.sh` inside the repository itself (it's included in
> `.github/workflows/deploy.yml` in Part II). That way, deploy script changes are
> version-controlled and deployed through the same pipeline.

### 8.6 Allow ec2-user to Restart CDW Without a Password

The deploy script needs `sudo systemctl restart cdw` without a password prompt:

```bash
sudo tee /etc/sudoers.d/cdw-deploy << 'EOF'
ec2-user ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart cdw, /usr/bin/systemctl status cdw
EOF
sudo chmod 440 /etc/sudoers.d/cdw-deploy
```

Now **exit the SSH session** — you should not need to SSH in again for routine
operations. Everything from here is automated.

---

## 9. Initialise the Database and Admin User

Run this once (still via SSH during initial setup):

```bash
cd /home/ec2-user/cdw
source venv/bin/activate
source .env

python -c "
from app import create_app, db
from app.models import User

app = create_app('production')
with app.app_context():
    db.create_all()
    u = User(username='admin', email='admin@example.com')
    u.set_password('CHOOSE-A-STRONG-PASSWORD')
    db.session.add(u)
    db.session.commit()
    print('Database tables created and admin user added.')
"
```

Verify the deployment works by opening `http://<PUBLIC_IP>` in your browser.

---

# Part II — Continuous Deployment Pipeline

## 10. Pipeline Overview

Once the infrastructure (Part I) is in place, the deployment flow is fully
automated:

```
Developer pushes to main
         │
         ▼
┌─────────────────────────────────┐
│  GitHub Actions Workflow         │
│                                 │
│  1. Checkout code               │
│  2. Install Python + deps       │
│  3. Run smoke tests             │
│  4. Authenticate to AWS (OIDC)  │
│  5. Send deploy command via SSM │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│  EC2 Instance (via SSM)         │
│                                 │
│  scripts/deploy.sh:             │
│  1. git pull (latest code)      │
│  2. pip install (deps)          │
│  3. S3 sync (data files)        │
│  4. DB migrations               │
│  5. systemctl restart cdw       │
│  6. Health check ✅              │
└─────────────────────────────────┘
```

**Key design decisions:**

| Decision | Rationale |
|---|---|
| **OIDC auth (no access keys)** | Short-lived tokens scoped to `main` branch only. No secrets to rotate. |
| **SSM Run Command (not SSH)** | No SSH keys to manage in GitHub. Audit trail in CloudTrail. Works through firewalls. |
| **Tests before deploy** | Smoke tests catch regressions before code reaches production. Deploy is skipped if tests fail. |
| **Health check after deploy** | The deploy script curls the app after restart to confirm it is up. The workflow fails if the health check fails. |
| **`main` branch only** | Only pushes to `main` trigger deployment. Feature branches run tests only. |

---

## 11. GitHub ↔ AWS Authentication (OIDC)

The OIDC provider and IAM role were already created in [Section 7.2](#72-github-actions-oidc-role).
The only thing left is to confirm the setup:

```bash
# Verify the OIDC provider exists
aws iam list-open-id-connect-providers

# Verify the role exists and has the correct trust policy
aws iam get-role --role-name cdw-github-actions-role \
    --query 'Role.AssumeRolePolicyDocument'
```

The trust policy should restrict access to your specific repository and branch:
- `token.actions.githubusercontent.com:sub` = `repo:<YOUR_GITHUB_ORG>/<YOUR_REPO>:ref:refs/heads/main`

---

## 12. GitHub Repository Secrets

Go to your GitHub repository → **Settings** → **Secrets and variables** → **Actions**
and add the following secrets:

| Secret Name | Value | Example |
|---|---|---|
| `AWS_ROLE_ARN` | The ARN of the GitHub Actions IAM role from Section 7.2 | `arn:aws:iam::123456789012:role/cdw-github-actions-role` |
| `AWS_REGION` | Your AWS region | `ap-southeast-1` |
| `EC2_INSTANCE_ID` | The Instance ID from Section 8.1 | `i-0abc123def456789` |

> **Note:** No AWS access keys are stored as secrets. The OIDC federation in
> Section 7.2 handles authentication using short-lived tokens.

### 12.1 GitHub Branch Protection Rules

Branch protection rules prevent direct pushes to `main` and require all changes
to go through the CI/CD pipeline. This ensures every deployment is tested.

**Step-by-step setup in the GitHub UI:**

1. Go to your repository on GitHub.
2. Click **Settings** → **Branches** (left sidebar, under "Code and automation").
3. Click **Add branch protection rule** (or **Add classic branch protection rule**).
4. Set **Branch name pattern** to `main`.
5. Enable these settings:

| Setting | Value | Why |
|---|---|---|
| **Require a pull request before merging** | ✅ Enabled | Forces code review before deploying |
| **Require approvals** | 1 (or more) | At least one team member must review |
| **Dismiss stale pull request approvals when new commits are pushed** | ✅ Enabled | Re-review after changes |
| **Require status checks to pass before merging** | ✅ Enabled | Tests must pass |
| **Status checks that are required** | `Run Tests` | The test job name from `deploy.yml` |
| **Require branches to be up to date before merging** | ✅ Enabled | Prevents merging stale branches |
| **Require conversation resolution before merging** | ✅ Enabled (optional) | All review comments addressed |
| **Do not allow bypassing the above settings** | ✅ Enabled | Even admins must follow the rules |

6. Click **Create** (or **Save changes**).

**Verify the protection is working:**

```bash
# Try to push directly to main — should be rejected
git checkout main
echo "test" >> README.md
git add . && git commit -m "test direct push"
git push origin main
# Expected: remote: error: GH006: Protected branch update failed
```

> **Tip for solo developers:** If you are the only developer, you can lower the
> required approvals to 0 but still keep "Require status checks to pass" enabled.
> This ensures tests always run before deployment.

**Setting up via the GitHub CLI (alternative):**

```bash
# Using the gh CLI (install: https://cli.github.com/)
gh api repos/<OWNER>/<REPO>/branches/main/protection -X PUT \
  --input - << 'EOF'
{
  "required_status_checks": {
    "strict": true,
    "contexts": ["Run Tests"]
  },
  "enforce_admins": true,
  "required_pull_request_reviews": {
    "required_approving_review_count": 1,
    "dismiss_stale_reviews": true
  },
  "restrictions": null
}
EOF
```

### 12.2 GitHub Environments and Deployment Protection

GitHub Environments add a visual deployment dashboard and optional protection
rules (e.g., manual approval before deploying to production).

**Step-by-step setup:**

1. Go to your repository → **Settings** → **Environments**.
2. Click **New environment**.
3. Name it `production` and click **Configure environment**.
4. Configure these settings:

| Setting | Value | Why |
|---|---|---|
| **Required reviewers** | Add 1+ team members (optional) | Manual approval gate before deploy |
| **Wait timer** | 0 minutes (or set a delay) | Optional cool-down period |
| **Deployment branches** | Selected branches → `main` | Only `main` can deploy to production |

5. Click **Save protection rules**.

**Link the environment to the workflow** — update the `deploy` job in
`.github/workflows/deploy.yml` to reference the environment:

```yaml
deploy:
  name: Deploy to AWS
  needs: test
  if: github.ref == 'refs/heads/main' && (github.event_name == 'push' || github.event_name == 'workflow_dispatch')
  runs-on: ubuntu-latest
  environment: production    # ← Add this line
  steps:
    # ... (rest of the deploy steps remain the same)
```

This enables:
- A **deployment history** visible at `https://github.com/<OWNER>/<REPO>/deployments`.
- **Environment-specific secrets** — you can move `AWS_ROLE_ARN`, `AWS_REGION`, and `EC2_INSTANCE_ID` to the `production` environment (Settings → Environments → production → Environment secrets). This is more secure because the secrets are only available to jobs targeting the `production` environment.
- **Manual approval gates** — if required reviewers are configured, the deploy job pauses and waits for approval before proceeding.

---

## 13. The GitHub Actions Workflow

Create the file `.github/workflows/deploy.yml` in your repository. This file is
included in the repo (see the actual file for the complete workflow).

The workflow does the following:

### On every push to any branch — **Test Job:**

1. Checks out the code.
2. Sets up Python 3.11.
3. Installs dependencies from `requirements.txt`.
4. Runs the full smoke test suite (`python tests/run_all_smoke.py`).

### On push to `main` only (and tests pass) — **Deploy Job:**

1. Authenticates to AWS using OIDC (the role from Section 7.2).
2. Sends an SSM Run Command to the EC2 instance that executes `scripts/deploy.sh`.
3. Waits for the command to complete and checks the exit code.
4. Reports success or failure.

### Manual Deployment Trigger (workflow_dispatch)

The workflow also supports **manual triggering** from the GitHub UI. This is
useful for:
- Re-deploying without a code change (e.g., after updating data files in S3).
- Re-running a failed deployment.
- Deploying after an environment variable change.

**To trigger a manual deployment:**

1. Go to your repository → **Actions** tab.
2. Select the **CI/CD — Test and Deploy to AWS** workflow in the left sidebar.
3. Click **Run workflow** (dropdown button, top right).
4. Select the `main` branch and click **Run workflow**.

The workflow will run the test suite first, then deploy to AWS — the same flow
as an automated push.

**The complete workflow file (`deploy.yml`) is provided in the repository at
`.github/workflows/deploy.yml`.** Key excerpts:

```yaml
name: CI/CD — Test and Deploy to AWS

on:
  push:
    branches: [main, 'feature/**']
  pull_request:
    branches: [main]
  workflow_dispatch:        # ← Manual trigger from the GitHub Actions UI

permissions:
  id-token: write   # Required for OIDC
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install -r requirements.txt
      - run: python tests/run_all_smoke.py

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main' && (github.event_name == 'push' || github.event_name == 'workflow_dispatch')
    runs-on: ubuntu-latest
    environment: production   # ← Links to the GitHub Environment (Section 12.2)
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ${{ secrets.AWS_REGION }}
      - name: Deploy via SSM
        run: |
          COMMAND_ID=$(aws ssm send-command \
            --instance-ids "${{ secrets.EC2_INSTANCE_ID }}" \
            --document-name "AWS-RunShellScript" \
            --parameters 'commands=["sudo -u ec2-user bash /home/ec2-user/cdw/scripts/deploy.sh"]' \
            --timeout-seconds 300 \
            --query 'Command.CommandId' --output text)

          echo "SSM Command ID: $COMMAND_ID"

          # Poll until complete
          for i in $(seq 1 30); do
            STATUS=$(aws ssm get-command-invocation \
              --command-id "$COMMAND_ID" \
              --instance-id "${{ secrets.EC2_INSTANCE_ID }}" \
              --query 'Status' --output text 2>/dev/null || echo "Pending")
            echo "  Attempt $i: $STATUS"
            if [ "$STATUS" = "Success" ]; then
              echo "✅ Deployment succeeded"
              exit 0
            elif [ "$STATUS" = "Failed" ] || [ "$STATUS" = "Cancelled" ]; then
              echo "❌ Deployment failed"
              aws ssm get-command-invocation \
                --command-id "$COMMAND_ID" \
                --instance-id "${{ secrets.EC2_INSTANCE_ID }}" \
                --query 'StandardErrorContent' --output text
              exit 1
            fi
            sleep 10
          done
          echo "❌ Deployment timed out"
          exit 1
```

### 13.1 Deployment Notifications (Optional)

Get notified when a deployment succeeds or fails. Add a notification step at
the end of the `deploy` job in `.github/workflows/deploy.yml`.

#### Option A: Slack Notification

```yaml
# Add this step at the end of the deploy job's steps list

      - name: Notify Slack
        if: always()   # Run on success AND failure
        uses: slackapi/slack-github-action@v2
        with:
          webhook: ${{ secrets.SLACK_WEBHOOK_URL }}
          webhook-type: incoming-webhook
          payload: |
            {
              "text": "${{ job.status == 'success' && '✅' || '❌' }} CDW deployment ${{ job.status }}\nCommit: ${{ github.sha }}\nBy: ${{ github.actor }}\nRun: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
            }
```

**Setup:** Create a Slack Incoming Webhook at
[api.slack.com/messaging/webhooks](https://api.slack.com/messaging/webhooks),
then add the URL as a GitHub secret named `SLACK_WEBHOOK_URL`.

#### Option B: Email Notification via GitHub

GitHub can notify you of workflow failures by default. Verify this is enabled:

1. Go to **GitHub.com** → click your profile picture → **Settings**.
2. Click **Notifications** (left sidebar).
3. Under **Actions**, ensure **Send notifications for failed workflows only** is checked.

This sends an email whenever any workflow fails — no additional configuration
required.

#### Option C: Custom Webhook (Microsoft Teams, Discord, etc.)

```yaml
      - name: Notify via webhook
        if: always()
        run: |
          STATUS="${{ job.status == 'success' && '✅ Succeeded' || '❌ Failed' }}"
          curl -X POST "${{ secrets.NOTIFICATION_WEBHOOK_URL }}" \
            -H "Content-Type: application/json" \
            -d "{\"text\": \"CDW Deployment $STATUS — ${{ github.sha }} by ${{ github.actor }}\"}"
```

### 13.2 README Status Badge

Add a CI/CD status badge to your `README.md` so the current build status is
always visible.

**Add this to the top of your `README.md`:**

```markdown
![CI/CD](https://github.com/<OWNER>/<REPO>/actions/workflows/deploy.yml/badge.svg?branch=main)
```

Replace `<OWNER>` and `<REPO>` with your GitHub organisation/username and
repository name. For example:

```markdown
![CI/CD](https://github.com/yourcompany/cdw/actions/workflows/deploy.yml/badge.svg?branch=main)
```

The badge shows:
- 🟢 **passing** — tests pass and the latest deployment succeeded.
- 🔴 **failing** — the latest workflow run failed.

---

## 14. Deployment Script on the EC2 Instance

The deployment script (`scripts/deploy.sh`) was created in [Section 8.5](#85-create-the-deployment-script).
It is also version-controlled in the repository, so future changes to the deploy
script itself are deployed automatically.

### What the Script Does

| Step | Action | Details |
|---|---|---|
| 1 | `git fetch && git reset --hard origin/main` | Pulls latest code. Uses `reset --hard` to ensure a clean working tree. |
| 2 | `pip install -r requirements.txt` | Installs/updates Python dependencies. |
| 3 | `aws s3 sync` | Syncs data files from S3 (if `CDW_DATA_BUCKET` is set). |
| 4 | `python -c "db.create_all()"` | Runs idempotent database migrations. |
| 5 | `systemctl restart cdw` | Restarts Gunicorn workers with the new code. |
| 6 | `curl http://127.0.0.1:8000/` | Health check — fails the deploy if the app does not respond. |

---

## 15. First Deployment via the Pipeline

Once Parts I and II are configured, trigger the first CI/CD deployment:

```bash
# On your local machine — make any small change and push to main
echo "# CI/CD enabled" >> README.md
git add .
git commit -m "ci: enable GitHub Actions CI/CD pipeline"
git push origin main
```

Then:

1. Go to your GitHub repository → **Actions** tab.
2. You should see the workflow running.
3. The **test** job runs the smoke test suite.
4. If tests pass, the **deploy** job authenticates to AWS and triggers the deploy.
5. The EC2 instance pulls the latest code and restarts.

### Verifying the Deployment

- [ ] The GitHub Actions workflow shows ✅ green for both `test` and `deploy` jobs.
- [ ] Open `http://<PUBLIC_IP>` (or your domain) — the login page loads.
- [ ] Log in and verify the application works as expected.
- [ ] Check the deploy log on EC2: `cat /var/log/cdw/deploy.log` (via SSM or SSH if needed).

---

## 16. How Continuous Deployment Works

After the initial setup, the day-to-day workflow is:

### For Code Changes

1. **Develop** on a feature branch locally.
2. **Push** the feature branch to GitHub → smoke tests run automatically.
3. **Open a Pull Request** to `main` → tests run on the PR.
4. **Merge** the PR to `main` → tests run + deploy to AWS automatically.
5. **Verify** in production (the app is live within ~2 minutes of merge).

### For Data File Updates

Data files (Excel files in `data/`) are stored in S3, not in the Git repository.
To update them:

1. Upload the new file to S3:
   ```bash
   aws s3 cp new-file.xlsx s3://cdw-data-<ACCOUNT_ID>/data/new-file.xlsx
   ```
2. Trigger a redeployment (push any commit to `main`), or manually run the
   workflow from the GitHub Actions tab ("Run workflow" button).

The deploy script automatically syncs data files from S3.

### For Environment Variable Changes

If you need to update `SECRET_KEY`, `OPENAI_API_KEY`, `APP_ENV`, or other environment variables:

1. SSH into the EC2 instance (this is a rare exception to the no-SSH rule).
2. Edit `/home/ec2-user/cdw/.env`.
3. Restart the service:
   ```bash
   sudo systemctl restart cdw
   ```

> **Tip:** For a fully automated approach, store environment variables in SSM
> Parameter Store and modify the deploy script to fetch them at deploy time.

---

## 17. Rollback Procedure

If a deployment introduces a bug, you can roll back quickly:

### Option A: Revert the Commit (Recommended)

```bash
# On your local machine
git revert HEAD
git push origin main
```

This triggers a new deployment that undoes the bad change. The full test suite
runs before deploying the revert.

### Option B: Manual Rollback via SSM

If the pipeline itself is broken, you can send a manual SSM command:

```bash
# Roll back to a specific commit
aws ssm send-command \
    --instance-ids "<EC2_INSTANCE_ID>" \
    --document-name "AWS-RunShellScript" \
    --parameters 'commands=[
      "cd /home/ec2-user/cdw",
      "git fetch origin main",
      "git reset --hard <KNOWN_GOOD_COMMIT_SHA>",
      "source venv/bin/activate",
      "pip install -r requirements.txt",
      "sudo systemctl restart cdw"
    ]'
```

### Option C: Emergency SSH Rollback

As a last resort, SSH into the instance:

```bash
ssh -i your-key.pem ec2-user@<PUBLIC_IP>
cd /home/ec2-user/cdw
git log --oneline -10              # Find the last known-good commit
git reset --hard <COMMIT_SHA>
source venv/bin/activate
pip install -r requirements.txt
sudo systemctl restart cdw
```

---

# Part III — Common Concerns

## 18. HTTPS and Domain Setup

Running the application over plain HTTP means all traffic — including login
credentials, session cookies, and application data — is transmitted in clear
text. **HTTPS is required for production.** This section provides two complete
approaches: **Option A** (Certbot on EC2, simpler) and **Option B** (Application
Load Balancer with ACM, more scalable).

### 18.1 Prerequisites for HTTPS

Before setting up HTTPS, you need:

- [ ] A **registered domain name** (e.g., `cdw.yourcompany.com`). You can register one through [Amazon Route 53](https://console.aws.amazon.com/route53/) or any domain registrar (Namecheap, GoDaddy, Cloudflare, etc.).
- [ ] An **Elastic IP** associated with your EC2 instance (see [Section 8.1.1](#811-allocate-an-elastic-ip-recommended)). Without a static IP, your DNS records break every time the instance restarts.
- [ ] A **DNS A record** pointing your domain to the Elastic IP (or a CNAME to the ALB if using Option B).

### 18.2 DNS Setup

#### Using Amazon Route 53 (Recommended)

```bash
# Create a hosted zone (if you registered the domain elsewhere)
HOSTED_ZONE_ID=$(aws route53 create-hosted-zone \
    --name yourcompany.com \
    --caller-reference "cdw-$(date +%s)" \
    --query 'HostedZone.Id' --output text)

# Create an A record pointing to your Elastic IP
aws route53 change-resource-record-sets --hosted-zone-id $HOSTED_ZONE_ID \
    --change-batch '{
      "Changes": [{
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "cdw.yourcompany.com",
          "Type": "A",
          "TTL": 300,
          "ResourceRecords": [{"Value": "'$ELASTIC_IP'"}]
        }
      }]
    }'
```

If you registered your domain outside Route 53, update the NS records at your
registrar to point to the Route 53 name servers shown in the hosted zone.

#### Using Another DNS Provider

Create an **A record** at your DNS provider:

| Record Type | Name | Value | TTL |
|---|---|---|---|
| A | `cdw.yourcompany.com` | `<YOUR_ELASTIC_IP>` | 300 |

#### Verify DNS Propagation

```bash
# Wait for DNS to propagate (can take 5–60 minutes)
dig cdw.yourcompany.com +short
# Should return your Elastic IP
```

### 18.3 Option A — Certbot on EC2 (Simpler, No Extra AWS Cost)

This approach installs a free [Let's Encrypt](https://letsencrypt.org/)
TLS certificate directly on the EC2 instance using Certbot. Nginx handles HTTPS
termination. **Best for single-server deployments.**

#### Step 1: Install Certbot

SSH into the EC2 instance:

```bash
ssh -i your-key.pem ec2-user@$ELASTIC_IP

# Install Certbot and the Nginx plugin
sudo dnf install -y certbot python3-certbot-nginx
```

#### Step 2: Update Nginx Configuration for Your Domain

Before running Certbot, update the Nginx config to use your actual domain name
(Certbot needs this to configure the correct server block):

```bash
# Replace the catch-all server_name with your domain
sudo tee /etc/nginx/conf.d/cdw.conf << 'EOF'
server {
    listen 80;
    server_name cdw.yourcompany.com;

    client_max_body_size 20M;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 180s;
    }

    location /static/ {
        alias /home/ec2-user/cdw/app/static/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
EOF

sudo nginx -t && sudo systemctl reload nginx
```

#### Step 3: Obtain the TLS Certificate

```bash
# Run Certbot — it will:
#   1. Verify you own the domain (HTTP-01 challenge via Nginx).
#   2. Obtain a free TLS certificate from Let's Encrypt.
#   3. Automatically modify your Nginx config to serve HTTPS.
#   4. Add an HTTP → HTTPS redirect.
sudo certbot --nginx -d cdw.yourcompany.com --non-interactive --agree-tos -m admin@yourcompany.com
```

Certbot will modify `/etc/nginx/conf.d/cdw.conf` to add:
- A `listen 443 ssl` directive with the certificate and key paths.
- An automatic HTTP → HTTPS redirect on port 80.

#### Step 4: Verify HTTPS Works

```bash
# Test from the server itself
curl -I https://cdw.yourcompany.com

# Expected output:
# HTTP/2 200
# server: nginx
# ...
```

Open `https://cdw.yourcompany.com` in your browser — you should see the padlock
icon and the login page.

#### Step 5: Verify Auto-Renewal

Let's Encrypt certificates expire every 90 days. Certbot installs a **systemd
timer** that automatically renews the certificate before it expires.

```bash
# Verify the renewal timer is active
sudo systemctl list-timers | grep certbot

# Test renewal (dry run — does not actually renew)
sudo certbot renew --dry-run
```

If the dry-run succeeds, auto-renewal is working. Certbot will renew the
certificate when it has fewer than 30 days remaining and reload Nginx
automatically.

> **Troubleshooting renewal failures:**
> - Ensure port 80 is open in your security group (Let's Encrypt uses HTTP-01 challenges).
> - Ensure `server_name` in the Nginx config matches the certificate domain exactly.
> - Check renewal logs: `sudo cat /var/log/letsencrypt/letsencrypt.log`.

#### Step 6: Harden Nginx TLS Settings (Optional)

For stronger security, add these directives to your Nginx HTTPS server block:

```bash
sudo tee /etc/nginx/conf.d/ssl-hardening.conf << 'EOF'
# Strong TLS settings
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
ssl_prefer_server_ciphers off;

# HSTS — tells browsers to always use HTTPS (enable after confirming HTTPS works)
add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;

# Prevent MIME type sniffing
add_header X-Content-Type-Options nosniff always;

# Prevent clickjacking
add_header X-Frame-Options DENY always;
EOF

sudo nginx -t && sudo systemctl reload nginx
```

### 18.4 Option B — Application Load Balancer with ACM (More Scalable)

This approach uses an **AWS Application Load Balancer (ALB)** for HTTPS
termination with a free **AWS Certificate Manager (ACM)** certificate. The ALB
sits in front of your EC2 instance. **Best for production deployments that may
need multiple instances or high availability in the future.**

> **Additional cost:** ~$22/month for the ALB (see [Section 25](#25-cost-estimates)).

#### Step 1: Request a TLS Certificate from ACM

```bash
# Request a certificate (DNS validation is recommended)
CERT_ARN=$(aws acm request-certificate \
    --domain-name cdw.yourcompany.com \
    --validation-method DNS \
    --tags Key=Project,Value=CDW \
    --query 'CertificateArn' --output text)

echo "Certificate ARN: $CERT_ARN"
echo "(Waiting for DNS validation — see next step)"
```

#### Step 2: Validate the Certificate with DNS

```bash
# Get the DNS validation record details
aws acm describe-certificate --certificate-arn $CERT_ARN \
    --query 'Certificate.DomainValidationOptions[0].ResourceRecord'
```

This returns a CNAME record you must create in your DNS provider. If using
Route 53:

```bash
# Get the validation record details
VALIDATION_NAME=$(aws acm describe-certificate --certificate-arn $CERT_ARN \
    --query 'Certificate.DomainValidationOptions[0].ResourceRecord.Name' --output text)
VALIDATION_VALUE=$(aws acm describe-certificate --certificate-arn $CERT_ARN \
    --query 'Certificate.DomainValidationOptions[0].ResourceRecord.Value' --output text)

# Create the validation record in Route 53
aws route53 change-resource-record-sets --hosted-zone-id $HOSTED_ZONE_ID \
    --change-batch '{
      "Changes": [{
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "'$VALIDATION_NAME'",
          "Type": "CNAME",
          "TTL": 300,
          "ResourceRecords": [{"Value": "'$VALIDATION_VALUE'"}]
        }
      }]
    }'

# Wait for certificate validation (can take 5–30 minutes)
aws acm wait certificate-validated --certificate-arn $CERT_ARN
echo "Certificate validated ✅"
```

#### Step 3: Create a Target Group

```bash
# Create a target group pointing to your EC2 instance
TG_ARN=$(aws elbv2 create-target-group \
    --name cdw-tg \
    --protocol HTTP \
    --port 8000 \
    --vpc-id $VPC_ID \
    --target-type instance \
    --health-check-path / \
    --health-check-interval-seconds 30 \
    --health-check-timeout-seconds 10 \
    --healthy-threshold-count 2 \
    --unhealthy-threshold-count 3 \
    --query 'TargetGroups[0].TargetGroupArn' --output text)

# Register the EC2 instance with the target group
aws elbv2 register-targets --target-group-arn $TG_ARN \
    --targets Id=$INSTANCE_ID,Port=8000
```

#### Step 4: Create the Application Load Balancer

```bash
# Create the ALB in the public subnets
ALB_ARN=$(aws elbv2 create-load-balancer \
    --name cdw-alb \
    --subnets $PUB_SUBNET $PUB_SUBNET_2 \
    --security-groups $APP_SG \
    --scheme internet-facing \
    --type application \
    --tags Key=Project,Value=CDW \
    --query 'LoadBalancers[0].LoadBalancerArn' --output text)

ALB_DNS=$(aws elbv2 describe-load-balancers --load-balancer-arns $ALB_ARN \
    --query 'LoadBalancers[0].DNSName' --output text)
echo "ALB DNS: $ALB_DNS"
```

#### Step 5: Create HTTPS (443) and HTTP (80) Listeners

```bash
# HTTPS listener (port 443) — serves traffic with the ACM certificate
aws elbv2 create-listener \
    --load-balancer-arn $ALB_ARN \
    --protocol HTTPS \
    --port 443 \
    --certificates CertificateArn=$CERT_ARN \
    --default-actions Type=forward,TargetGroupArn=$TG_ARN \
    --ssl-policy ELBSecurityPolicy-TLS13-1-2-2021-06

# HTTP listener (port 80) — redirects all HTTP traffic to HTTPS
aws elbv2 create-listener \
    --load-balancer-arn $ALB_ARN \
    --protocol HTTP \
    --port 80 \
    --default-actions '[{
      "Type": "redirect",
      "RedirectConfig": {
        "Protocol": "HTTPS",
        "Port": "443",
        "StatusCode": "HTTP_301"
      }
    }]'
```

#### Step 6: Point Your Domain to the ALB

```bash
# Create an ALIAS record pointing to the ALB (Route 53)
ALB_HOSTED_ZONE=$(aws elbv2 describe-load-balancers --load-balancer-arns $ALB_ARN \
    --query 'LoadBalancers[0].CanonicalHostedZoneId' --output text)

aws route53 change-resource-record-sets --hosted-zone-id $HOSTED_ZONE_ID \
    --change-batch '{
      "Changes": [{
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "cdw.yourcompany.com",
          "Type": "A",
          "AliasTarget": {
            "HostedZoneId": "'$ALB_HOSTED_ZONE'",
            "DNSName": "'$ALB_DNS'",
            "EvaluateTargetHealth": true
          }
        }
      }]
    }'
```

> If using a non-Route 53 DNS provider, create a **CNAME** record pointing
> `cdw.yourcompany.com` to the ALB DNS name (e.g., `cdw-alb-123456.ap-southeast-1.elb.amazonaws.com`).

#### Step 7: Update Nginx to Trust the ALB

When using an ALB, Nginx should accept traffic from the ALB on port 80
(the ALB handles TLS termination). Update the Nginx config to trust the
`X-Forwarded-Proto` header from the ALB:

```bash
sudo tee /etc/nginx/conf.d/cdw.conf << 'EOF'
server {
    listen 80;
    server_name cdw.yourcompany.com;

    client_max_body_size 20M;

    # The ALB sets X-Forwarded-Proto to "https" for TLS connections.
    # Flask uses this to generate correct URLs (e.g., redirect after login).
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
        proxy_read_timeout 180s;
    }

    location /static/ {
        alias /home/ec2-user/cdw/app/static/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
EOF

sudo nginx -t && sudo systemctl reload nginx
```

#### Step 8: Update the Security Group for ALB

When using an ALB, you can restrict the EC2 instance to only accept traffic
from the ALB (instead of the public internet):

```bash
# Remove the public HTTP/HTTPS rules from the app security group
# and add a rule that only allows traffic from the ALB security group
aws ec2 revoke-security-group-ingress --group-id $APP_SG \
    --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 revoke-security-group-ingress --group-id $APP_SG \
    --protocol tcp --port 443 --cidr 0.0.0.0/0

aws ec2 authorize-security-group-ingress --group-id $APP_SG \
    --protocol tcp --port 80 --source-group $APP_SG   # ALB → EC2
```

> **Note:** The ALB and EC2 instance share the same security group in this guide
> for simplicity. In a more hardened setup, create a separate security group for
> the ALB.

#### Verify HTTPS with ALB

```bash
curl -I https://cdw.yourcompany.com
# Expected: HTTP/2 200

# Verify HTTP redirects to HTTPS
curl -I http://cdw.yourcompany.com
# Expected: HTTP/1.1 301 Moved Permanently, Location: https://cdw.yourcompany.com/
```

### 18.5 Which Option Should I Choose?

| | **Option A — Certbot** | **Option B — ALB + ACM** |
|---|---|---|
| **Cost** | Free | ~$22/month |
| **Setup complexity** | Simple (2 commands) | Moderate (8 steps) |
| **Certificate renewal** | Automatic (systemd timer) | Automatic (ACM manages it) |
| **Scales to multiple instances** | No | Yes |
| **Health checks / failover** | No | Yes |
| **Best for** | Single server, low budget | Production, future scaling |

### 18.6 Flask Application Security (Built In)

The CDW Flask application already includes several security layers implemented
in code. This subsection documents them so you can verify they are active in
your deployment and tune them for production.

#### Content-Security-Policy (CSP) with Nonce

Every response includes a strict `Content-Security-Policy` header. Inline
`<script>` blocks are allowed only when they carry a per-request cryptographic
nonce, preventing cross-site scripting (XSS) injection.

Verify CSP is active:

```bash
# From your workstation (replace with your domain or IP)
curl -sI https://cdw.yourcompany.com/ | grep -i content-security-policy
# Expected: Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.jsdelivr.net 'nonce-...'; ...
```

> **Note:** If you add new external JavaScript or CSS resources, update the CSP
> in `app/__init__.py` → `_set_security_headers()` to whitelist the new origin.

#### CSRF Protection

All POST / PUT / DELETE requests are protected by Flask-WTF's `CSRFProtect`.
Every form includes a hidden `csrf_token` field. Requests without a valid token
receive a `400 Bad Request`.

No additional configuration is needed — CSRF protection is enabled by default
in production. It is only disabled in the `TestingConfig` to allow automated
test clients to submit forms without tokens.

#### Rate Limiting

The application uses Flask-Limiter (backed by an in-memory store) to throttle
abusive clients. The default configuration applies no global limit, but
individual routes (e.g., login) apply per-IP rate limits.

For production, you can set a global fallback limit by adding to `.env`:

```bash
# Optional: global rate limit (e.g., 200 requests per minute per IP)
# Add to /home/ec2-user/cdw/.env
RATELIMIT_DEFAULT=200/minute
```

Then update `create_app()` or pass the value via `app.config` if you customise
the Limiter initialisation.

#### Additional Security Headers

Every response includes:

| Header | Value | Purpose |
|---|---|---|
| `X-Frame-Options` | `DENY` | Prevents clickjacking by disallowing iframes |
| `X-Content-Type-Options` | `nosniff` | Prevents MIME-type sniffing |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Limits referrer leakage |

These are set in `app/__init__.py` → `_set_security_headers()`.

#### Production Session Security

Flask sessions should be configured for security in production. Add or verify
these settings in the `.env` file or `config.py`:

```bash
# On the EC2 instance — edit .env to set production session options
cat >> /home/ec2-user/cdw/.env << 'EOF'

# Session cookie security (requires HTTPS to be enabled first)
SESSION_COOKIE_SECURE=true
SESSION_COOKIE_HTTPONLY=true
SESSION_COOKIE_SAMESITE=Lax
PREFERRED_URL_SCHEME=https
EOF

sudo systemctl restart cdw
```

Then update `config.py` `ProductionConfig` to read these:

```python
class ProductionConfig(Config):
    DEBUG = False
    SESSION_COOKIE_SECURE = os.environ.get("SESSION_COOKIE_SECURE", "true").lower() == "true"
    SESSION_COOKIE_HTTPONLY = os.environ.get("SESSION_COOKIE_HTTPONLY", "true").lower() == "true"
    SESSION_COOKIE_SAMESITE = os.environ.get("SESSION_COOKIE_SAMESITE", "Lax")
    PREFERRED_URL_SCHEME = os.environ.get("PREFERRED_URL_SCHEME", "https")
```

> **Important:** `SESSION_COOKIE_SECURE=true` means the browser will **only**
> send session cookies over HTTPS. Enable this **after** HTTPS is working
> (Section 18.3 or 18.4) — otherwise you will be locked out.

### 18.7 Nginx Rate Limiting and Abuse Prevention

In addition to Flask-Limiter (application level), configure Nginx (infrastructure
level) to absorb brute-force and DDoS traffic before it reaches the Python
process.

#### Step 1: Define Rate Limit Zones

Add the following to `/etc/nginx/nginx.conf` inside the `http {}` block
(before the `include /etc/nginx/conf.d/*.conf;` line):

```bash
sudo tee /etc/nginx/conf.d/rate-limit.conf << 'EOF'
# ── Rate-limit zones (shared memory) ──

# General zone — 10 requests/second per client IP
limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;

# Login zone — 5 requests/second per client IP (stricter for auth endpoints)
limit_req_zone $binary_remote_addr zone=login:10m rate=5r/s;

# Connection limit — max 20 simultaneous connections per client IP
limit_conn_zone $binary_remote_addr zone=addr:10m;
EOF
```

#### Step 2: Apply Rate Limits in the Server Block

Update `/etc/nginx/conf.d/cdw.conf` to apply the zones:

```bash
sudo tee /etc/nginx/conf.d/cdw.conf << 'NGINX'
server {
    listen 80;
    server_name cdw.yourcompany.com;

    client_max_body_size 20M;

    # Connection limit per IP
    limit_conn addr 20;

    # General rate limit — allow short bursts of 20
    limit_req zone=general burst=20 nodelay;

    # Stricter rate limit on login endpoint
    location /auth/login {
        limit_req zone=login burst=5 nodelay;
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 180s;
    }

    location /static/ {
        alias /home/ec2-user/cdw/app/static/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
NGINX

sudo nginx -t && sudo systemctl reload nginx
```

> **Note:** If you previously ran Certbot (Section 18.3), Certbot will have
> modified this file to add HTTPS directives. In that case, only add the
> `limit_req` and `limit_conn` directives to the existing server blocks rather
> than replacing the whole file. Run `sudo certbot --nginx` again after changes
> to re-apply the TLS configuration.

#### Step 3: Block Common Attack Patterns (Optional)

Add scanner-blocking rules **inside the `server {}` block** in `cdw.conf`.
These `location` directives must be inside a `server` block — placing them in a
standalone `conf.d/*.conf` file would break Nginx because `conf.d/` is included
from the `http {}` context.

Add the following blocks to `/etc/nginx/conf.d/cdw.conf`, inside the
`server { ... }` block (before the closing `}`):

```nginx
    # ── Block common vulnerability scanning paths ──

    # PHP/ASP/JSP probes
    location ~* \.(php|asp|aspx|jsp|cgi)$ {
        return 444;
    }

    # WordPress scanners
    location ~* ^/(wp-admin|wp-login|wp-content|wp-includes) {
        return 444;
    }

    # Block .env and .git access
    location ~ /\.(env|git) {
        deny all;
        return 404;
    }
```

Then reload Nginx:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

#### Step 4: Verify Rate Limiting

```bash
# Install a benchmarking tool (on your workstation or the EC2 instance)
# Send 50 rapid requests — some should be rejected with 503
for i in $(seq 1 50); do
    STATUS=$(curl -s -o /dev/null -w "%{http_code}" https://cdw.yourcompany.com/)
    echo "Request $i: HTTP $STATUS"
done
# First ~20 should return 200, remaining should return 503
```

---

## 19. Environment Variables Reference

| Variable | Required | Default | Description |
|---|---|---|---|
| `SECRET_KEY` | **Yes** (production) | `dev-secret-key-change-before-production` | Flask session signing key. Generate with `python -c "import secrets; print(secrets.token_hex(32))"` |
| `DATABASE_URL` | **Yes** (production) | `sqlite:///instance/cdw.db` | SQLAlchemy connection string. **Production:** `postgresql://user:pass@rds-endpoint:5432/cdw_db` |
| `APP_ENV` | Recommended | `development` | Set to `production` on AWS. Affects the `run.py` Flask development server behaviour (host binding, debug mode, and auto-reloader). In AWS production, Gunicorn behaviour is controlled by the config passed to `create_app()` and Gunicorn flags such as `--bind`. |
| `FLASK_PORT` | No | `5000` | Port number for the Flask development server used by `run.py`. Does not control the Gunicorn listener in AWS production. |
| `OPENAI_API_KEY` | No | _(none)_ | OpenAI API key for AI-powered content generation. If absent, the app falls back to rule-based generation. |
| `CDW_DATA_BUCKET` | No | _(none)_ | S3 bucket name for data file sync during deployment. |

**Sample `/etc/cdw.env` (or `/home/ec2-user/cdw/.env`) for AWS production:**

> **Note:** The systemd unit created in Section 8.4 uses `EnvironmentFile=/home/ec2-user/cdw/.env`.
> If you store production variables in `/etc/cdw.env` instead, update the systemd unit's
> `EnvironmentFile=` path to `/etc/cdw.env` and run `sudo systemctl daemon-reload`.

```env
APP_ENV=production
FLASK_PORT=5000
SECRET_KEY=<generate-with-python-c-import-secrets-print-secrets-token-hex-32>
DATABASE_URL=postgresql://cdw_admin:<password>@<rds-endpoint>:5432/cdw_db
# OPENAI_API_KEY=sk-your-openai-api-key
# CDW_DATA_BUCKET=cdw-data-<ACCOUNT_ID>
```

**Restart the service after changing environment variables:**

```bash
sudo systemctl restart cdw
```

> If you also changed the systemd unit file (`/etc/systemd/system/cdw.service`), run
> `sudo systemctl daemon-reload` before restarting.

---

## 20. Data Files Setup

The application requires **four Excel data files** in the `data/` directory. These files
are `.gitignore`d and must be provisioned separately.

| File | Purpose |
|---|---|
| `jobsandskills-skillsfuture-skills-framework-dataset.xlsx` | TSC/CCS master catalogue (loaded at startup) |
| `jobsandskills-skillsfuture-unique-skills-list.xlsx` | Unique Skills catalogue |
| `jobsandskills-skillsfuture-tsc-to-unique-skills-mapping.xlsx` | TSC → Unique Skills mapping |
| `course_proposal_form_22dec2025.xlsx` | SSG Course Proposal Excel template (used during export) |

### Where to Get These Files

- The **SkillsFuture Skills Framework dataset** files can be downloaded from
  [data.gov.sg](https://data.gov.sg) (search for "SkillsFuture Skills Framework").
- The **Course Proposal Form** is the official SSG template from the Training Partners
  Gateway (TPGateway).

### How Data Files Are Managed in the CI/CD Pipeline

1. **Upload** data files to the S3 bucket once (Section 6).
2. **Every deployment** automatically syncs files from S3 to the EC2 instance.
3. **To update** a data file, upload the new version to S3 and trigger a redeploy.

> **Note:** The app starts gracefully even if data files are missing — TSC browsing
> will return empty results, and export will show a user-friendly error. However,
> the application is not functional without these files.

---

## 21. Post-Deployment Verification

Run through this checklist after the first deployment:

- [ ] **GitHub Actions workflow** — Both `test` and `deploy` jobs show ✅ green.
- [ ] **Login page loads** — Navigate to the application URL; the login form should render.
- [ ] **Admin login works** — Log in with the admin credentials created in Section 9.
- [ ] **TSC catalogue loads** — Navigate to the TSC browsing page; entries appear (confirms S3 data files synced).
- [ ] **Project creation works** — Create a project, select TSCs, and generate content.
- [ ] **Export works** — Export a project to Excel and verify the file downloads correctly.
- [ ] **HTTPS is active** — (If configured) Verify the padlock icon appears and HTTP redirects to HTTPS.
- [ ] **Deploy log is clean** — Run `cat /var/log/cdw/deploy.log` on EC2 to confirm no errors.

---

## 22. Security Hardening — Step-by-Step

This section expands each hardening item into actionable steps. Work through
them **after** the initial deployment is running.

### 22.1 Generate a Production SECRET_KEY

The default `SECRET_KEY` in `config.py` is public (it is in the source code).
Anyone who knows it can forge session cookies. **Change it before going live.**

```bash
# On EC2 (via SSH or SSM Session Manager)

# Generate a 64-character random hex key
NEW_KEY=$(python3 -c "import secrets; print(secrets.token_hex(32))")

# Store it in SSM Parameter Store for safe keeping
aws ssm put-parameter \
    --name "/cdw/secret-key" \
    --type SecureString \
    --value "$NEW_KEY" \
    --overwrite

# Add it to the .env file on the instance
sed -i '/^SECRET_KEY=/d' /home/ec2-user/cdw/.env
echo "SECRET_KEY=$NEW_KEY" >> /home/ec2-user/cdw/.env
chmod 600 /home/ec2-user/cdw/.env

# Restart so Flask picks up the new key
sudo systemctl restart cdw
```

> **Note:** Changing the secret key invalidates all existing user sessions.
> Users will need to log in again.

### 22.2 SSH Hardening

#### Option A: Replace SSH with SSM Session Manager (Recommended)

AWS Systems Manager Session Manager provides shell access without opening
port 22. This eliminates SSH key management entirely.

```bash
# Step 1 — Verify the SSM Agent is running on EC2
sudo systemctl status amazon-ssm-agent

# Step 2 — Start a session from your workstation (requires AWS CLI + Session Manager plugin)
aws ssm start-session --target <EC2_INSTANCE_ID>
```

Install the Session Manager plugin on your workstation:

```bash
# macOS
brew install --cask session-manager-plugin

# Linux (Debian/Ubuntu)
curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb" -o "session-manager-plugin.deb"
sudo dpkg -i session-manager-plugin.deb

# Verify
session-manager-plugin --version
```

Once SSM Session Manager works, you can **remove SSH access entirely**:

```bash
# Remove the SSH inbound rule from the security group
aws ec2 revoke-security-group-ingress --group-id $APP_SG \
    --protocol tcp --port 22 --cidr 0.0.0.0/0

# Optionally disable the SSH daemon on the instance
sudo systemctl disable sshd
sudo systemctl stop sshd
```

#### Option B: Harden SSH (If You Must Keep It)

If you need to keep SSH enabled (e.g., for tooling that does not support SSM):

```bash
# Step 1 — Restrict to your IP only (already done in Section 4, verify it)
MY_IP=$(curl -s https://checkip.amazonaws.com)
echo "Your IP: $MY_IP"

# Verify the security group only allows your IP on port 22
aws ec2 describe-security-groups --group-ids $APP_SG \
    --query 'SecurityGroups[0].IpPermissions[?FromPort==`22`].IpRanges[].CidrIp'
# Should show your IP/32 — NOT 0.0.0.0/0

# Step 2 — Disable password authentication (key-only login)
sudo sed -i 's/^#*PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo sed -i 's/^#*PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sudo systemctl restart sshd

# Step 3 — Install fail2ban to block brute-force attempts
sudo dnf install -y fail2ban

sudo tee /etc/fail2ban/jail.local << 'EOF'
[sshd]
enabled = true
port = ssh
filter = sshd
maxretry = 5
bantime = 3600
findtime = 600
EOF

sudo systemctl enable fail2ban
sudo systemctl start fail2ban

# Verify fail2ban is monitoring SSH
sudo fail2ban-client status sshd
```

### 22.3 AWS WAF — Web Application Firewall (Optional)

AWS WAF sits in front of your Application Load Balancer (Option B in Section
18.4) and blocks malicious requests before they reach your application. If you
are using Certbot directly on EC2 (Option A), skip this section — use the Nginx
rate limiting in Section 18.7 instead.

> **Additional cost:** ~$5/month for AWS WAF with managed rules.

#### Step 1: Create a WAF Web ACL

```bash
# Create a Web ACL with AWS Managed Rules
WAF_ACL_ARN=$(aws wafv2 create-web-acl \
    --name cdw-waf \
    --scope REGIONAL \
    --default-action Allow={} \
    --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=cdw-waf \
    --rules '[
      {
        "Name": "AWS-AWSManagedRulesCommonRuleSet",
        "Priority": 1,
        "Statement": {
          "ManagedRuleGroupStatement": {
            "VendorName": "AWS",
            "Name": "AWSManagedRulesCommonRuleSet"
          }
        },
        "OverrideAction": { "None": {} },
        "VisibilityConfig": {
          "SampledRequestsEnabled": true,
          "CloudWatchMetricsEnabled": true,
          "MetricName": "CommonRuleSet"
        }
      },
      {
        "Name": "AWS-AWSManagedRulesKnownBadInputsRuleSet",
        "Priority": 2,
        "Statement": {
          "ManagedRuleGroupStatement": {
            "VendorName": "AWS",
            "Name": "AWSManagedRulesKnownBadInputsRuleSet"
          }
        },
        "OverrideAction": { "None": {} },
        "VisibilityConfig": {
          "SampledRequestsEnabled": true,
          "CloudWatchMetricsEnabled": true,
          "MetricName": "KnownBadInputs"
        }
      },
      {
        "Name": "AWS-AWSManagedRulesSQLiRuleSet",
        "Priority": 3,
        "Statement": {
          "ManagedRuleGroupStatement": {
            "VendorName": "AWS",
            "Name": "AWSManagedRulesSQLiRuleSet"
          }
        },
        "OverrideAction": { "None": {} },
        "VisibilityConfig": {
          "SampledRequestsEnabled": true,
          "CloudWatchMetricsEnabled": true,
          "MetricName": "SQLiRuleSet"
        }
      },
      {
        "Name": "RateLimit",
        "Priority": 4,
        "Statement": {
          "RateBasedStatement": {
            "Limit": 2000,
            "AggregateKeyType": "IP"
          }
        },
        "Action": { "Block": {} },
        "VisibilityConfig": {
          "SampledRequestsEnabled": true,
          "CloudWatchMetricsEnabled": true,
          "MetricName": "RateLimit"
        }
      }
    ]' \
    --query 'Summary.ARN' --output text)

echo "WAF Web ACL ARN: $WAF_ACL_ARN"
```

The managed rule groups provide:

| Rule Group | Protection |
|---|---|
| `AWSManagedRulesCommonRuleSet` | OWASP Top 10 — XSS, path traversal, protocol violations |
| `AWSManagedRulesKnownBadInputsRuleSet` | Log4j, Java deserialization, host header attacks |
| `AWSManagedRulesSQLiRuleSet` | SQL injection patterns |
| Rate Limit (2000 req / 5 min per IP) | DDoS / brute-force protection |

#### Step 2: Associate the WAF with the ALB

```bash
aws wafv2 associate-web-acl \
    --web-acl-arn $WAF_ACL_ARN \
    --resource-arn $ALB_ARN
```

#### Step 3: Verify WAF is Active

```bash
# Check the association
aws wafv2 get-web-acl-for-resource --resource-arn $ALB_ARN \
    --query 'WebACL.Name'

# View sampled requests (after some traffic flows)
aws wafv2 get-sampled-requests \
    --web-acl-arn $WAF_ACL_ARN \
    --rule-metric-name CommonRuleSet \
    --scope REGIONAL \
    --time-window StartTime=$(date -u -d '1 hour ago' +%s),EndTime=$(date -u +%s) \
    --max-items 5
```

### 22.4 VPC Flow Logs

VPC Flow Logs capture metadata about network traffic flowing through your VPC.
They are invaluable for diagnosing connectivity issues and detecting suspicious
traffic patterns.

```bash
# Step 1 — Create a CloudWatch Log Group for flow logs
aws logs create-log-group --log-group-name /cdw/vpc-flow-logs
aws logs put-retention-policy --log-group-name /cdw/vpc-flow-logs --retention-in-days 30

# Step 2 — Create an IAM role for VPC Flow Logs → CloudWatch
cat > /tmp/flow-logs-trust.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "vpc-flow-logs.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
EOF

aws iam create-role \
    --role-name cdw-vpc-flow-logs-role \
    --assume-role-policy-document file:///tmp/flow-logs-trust.json

cat > /tmp/flow-logs-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "logs:CreateLogGroup",
      "logs:CreateLogStream",
      "logs:PutLogEvents",
      "logs:DescribeLogGroups",
      "logs:DescribeLogStreams"
    ],
    "Resource": "*"
  }]
}
EOF

aws iam put-role-policy \
    --role-name cdw-vpc-flow-logs-role \
    --policy-name cdw-flow-logs-policy \
    --policy-document file:///tmp/flow-logs-policy.json

# Step 3 — Enable flow logs on the VPC
FLOW_LOG_ROLE_ARN=$(aws iam get-role --role-name cdw-vpc-flow-logs-role \
    --query 'Role.Arn' --output text)

aws ec2 create-flow-logs \
    --resource-type VPC \
    --resource-ids $VPC_ID \
    --traffic-type ALL \
    --log-destination-type cloud-watch-logs \
    --log-group-name /cdw/vpc-flow-logs \
    --deliver-logs-permission-arn $FLOW_LOG_ROLE_ARN

echo "VPC Flow Logs enabled ✅"
```

#### Querying Flow Logs

```bash
# Search for rejected traffic (potential intrusion attempts)
aws logs filter-log-events \
    --log-group-name /cdw/vpc-flow-logs \
    --filter-pattern "REJECT" \
    --start-time $(date -u -d '1 hour ago' +%s000) \
    --limit 20
```

### 22.5 Secrets Rotation Procedure

Rotate all credentials periodically (recommended: every 90 days) and
immediately after any suspected compromise.

#### Rotate the Flask SECRET_KEY

```bash
# Generate and apply a new key (same as Section 22.1)
NEW_KEY=$(python3 -c "import secrets; print(secrets.token_hex(32))")
aws ssm put-parameter --name "/cdw/secret-key" --type SecureString --value "$NEW_KEY" --overwrite

sed -i '/^SECRET_KEY=/d' /home/ec2-user/cdw/.env
echo "SECRET_KEY=$NEW_KEY" >> /home/ec2-user/cdw/.env
sudo systemctl restart cdw
# All active sessions are invalidated — users must log in again.
```

#### Rotate the RDS Database Password

```bash
# Step 1 — Generate a new password
NEW_DB_PASS=$(python3 -c "import secrets; print(secrets.token_urlsafe(32))")

# Step 2 — Update the password in RDS
aws rds modify-db-instance \
    --db-instance-identifier cdw-db \
    --master-user-password "$NEW_DB_PASS" \
    --apply-immediately

# Step 3 — Store it in SSM Parameter Store
aws ssm put-parameter --name "/cdw/db-password" --type SecureString \
    --value "$NEW_DB_PASS" --overwrite

# Step 4 — Wait for the modification to complete (1–3 minutes)
aws rds wait db-instance-available --db-instance-identifier cdw-db

# Step 5 — Update DATABASE_URL on the EC2 instance
RDS_ENDPOINT=$(aws rds describe-db-instances --db-instance-identifier cdw-db \
    --query 'DBInstances[0].Endpoint.Address' --output text)

sed -i '/^DATABASE_URL=/d' /home/ec2-user/cdw/.env
echo "DATABASE_URL=postgresql://cdw_admin:${NEW_DB_PASS}@${RDS_ENDPOINT}:5432/cdw_db" >> /home/ec2-user/cdw/.env

# Step 6 — Restart the application
sudo systemctl restart cdw

# Step 7 — Verify connectivity
curl -sf http://127.0.0.1:8000/ > /dev/null && echo "✅ App is healthy after password rotation" || echo "❌ Health check failed"
```

#### Rotate the OpenAI API Key

```bash
# Step 1 — Generate a new key in the OpenAI dashboard: https://platform.openai.com/api-keys
# Step 2 — Revoke the old key in the OpenAI dashboard
# Step 3 — Update .env on EC2
sed -i '/^OPENAI_API_KEY=/d' /home/ec2-user/cdw/.env
echo "OPENAI_API_KEY=sk-..." >> /home/ec2-user/cdw/.env
sudo systemctl restart cdw
```

### 22.6 IAM Least-Privilege Review

Periodically audit IAM roles to ensure they have only the minimum required
permissions.

```bash
# List all policies attached to the EC2 role
aws iam list-role-policies --role-name cdw-ec2-role
aws iam list-attached-role-policies --role-name cdw-ec2-role

# List all policies attached to the GitHub Actions role
aws iam list-role-policies --role-name cdw-github-actions-role
aws iam list-attached-role-policies --role-name cdw-github-actions-role
```

Verify these constraints:

| Role | Should have | Should NOT have |
|---|---|---|
| `cdw-ec2-role` | S3 read (data bucket only), SSM (for agent), CloudWatch Logs (if enabled) | S3 write, IAM, EC2, RDS admin |
| `cdw-github-actions-role` | SSM `SendCommand` on the specific instance | S3, RDS, EC2 launch, IAM |

```bash
# Check the GitHub Actions role trust policy — should be restricted to main branch
aws iam get-role --role-name cdw-github-actions-role \
    --query 'Role.AssumeRolePolicyDocument.Statement[0].Condition'
# Expected: StringEquals sub = "repo:<ORG>/<REPO>:ref:refs/heads/main"
```

### 22.7 Security Hardening Summary Checklist

Use this checklist to track progress through all hardening steps:

- [ ] **SECRET_KEY rotated** (Section 22.1)
- [ ] **HTTPS enabled** (Section 18.3 or 18.4)
- [ ] **Session cookies secured** — `SESSION_COOKIE_SECURE=true` (Section 18.6)
- [ ] **SSH hardened or replaced with SSM** (Section 22.2)
- [ ] **Nginx rate limiting configured** (Section 18.7)
- [ ] **Debug mode off** — `DEBUG = False` in production config
- [ ] **Strong admin password** — at least 16 characters
- [ ] **OIDC for CI/CD** — no long-lived AWS access keys in GitHub (Section 7.2)
- [ ] **OIDC restricted to `main`** — trust policy scoped to main branch only
- [ ] **CloudWatch logging enabled** (Section 23.3)
- [ ] **RDS automated backups** — 7-day retention (Section 5)
- [ ] **Secrets rotation scheduled** — every 90 days (Section 22.5)
- [ ] **S3 bucket private** — no public access (Section 6)
- [ ] **Security Groups reviewed** — minimum ports, DB only from app SG (Section 4)
- [ ] **RDS encrypted and in private subnets** (Section 5)
- [ ] **WAF enabled** (Section 22.3, if using ALB)
- [ ] **VPC Flow Logs enabled** (Section 22.4)
- [ ] **Branch protection rules configured** (Section 12.1)

---

## 23. Monitoring and Log Management

### 23.1 Application Logs

The CDW application produces several log files on the EC2 instance:

| Log File | Content | Source |
|---|---|---|
| `/var/log/cdw/access.log` | HTTP request log (IPs, URLs, status codes) | Gunicorn |
| `/var/log/cdw/error.log` | Application errors and tracebacks | Gunicorn |
| `/var/log/cdw/deploy.log` | Deployment history and output | `scripts/deploy.sh` |
| `/var/log/nginx/access.log` | Raw Nginx access log | Nginx |
| `/var/log/nginx/error.log` | Nginx errors (e.g., 502, upstream failures) | Nginx |

#### Viewing Logs

```bash
# View recent application errors (via SSH or SSM Session Manager)
tail -100 /var/log/cdw/error.log

# Follow live access logs
tail -f /var/log/cdw/access.log

# View the systemd journal for the CDW service
sudo journalctl -u cdw --since "1 hour ago"

# View last deployment output
tail -50 /var/log/cdw/deploy.log
```

### 23.2 Log Rotation

Without log rotation, log files will grow indefinitely and eventually fill up
the disk. Configure `logrotate` to automatically compress and rotate log files:

```bash
sudo tee /etc/logrotate.d/cdw << 'EOF'
/var/log/cdw/*.log {
    daily
    missingok
    rotate 14
    compress
    delaycompress
    notifempty
    create 0644 ec2-user ec2-user
    sharedscripts
    postrotate
        # Tell Gunicorn to reopen log files after rotation
        systemctl reload cdw 2>/dev/null || true
    endscript
}
EOF
```

This configuration:
- **Rotates daily** and keeps 14 days of logs.
- **Compresses** old logs with gzip to save disk space.
- **Signals Gunicorn** to reopen its log files after rotation (prevents writing to deleted files).

Verify the configuration:

```bash
# Dry run — shows what logrotate would do without actually rotating
sudo logrotate -d /etc/logrotate.d/cdw
```

### 23.3 CloudWatch Logs (Optional — Centralised Logging)

Sending logs to **Amazon CloudWatch** lets you search, monitor, and set up
alarms without SSH-ing into the server.

#### Step 1: Install and Configure the CloudWatch Agent

```bash
# Install the CloudWatch Agent
sudo dnf install -y amazon-cloudwatch-agent

# Create the agent configuration
sudo tee /opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json << 'EOF'
{
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/log/cdw/access.log",
            "log_group_name": "/cdw/gunicorn-access",
            "log_stream_name": "{instance_id}",
            "retention_in_days": 30
          },
          {
            "file_path": "/var/log/cdw/error.log",
            "log_group_name": "/cdw/gunicorn-error",
            "log_stream_name": "{instance_id}",
            "retention_in_days": 30
          },
          {
            "file_path": "/var/log/cdw/deploy.log",
            "log_group_name": "/cdw/deploy",
            "log_stream_name": "{instance_id}",
            "retention_in_days": 90
          },
          {
            "file_path": "/var/log/nginx/error.log",
            "log_group_name": "/cdw/nginx-error",
            "log_stream_name": "{instance_id}",
            "retention_in_days": 30
          }
        ]
      }
    }
  }
}
EOF

# Start the agent
sudo systemctl enable amazon-cloudwatch-agent
sudo systemctl start amazon-cloudwatch-agent
```

#### Step 2: Add CloudWatch Permissions to the EC2 IAM Role

The EC2 instance role needs permission to write to CloudWatch Logs:

```bash
cat > /tmp/cdw-cloudwatch-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CloudWatchLogs",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents",
        "logs:DescribeLogGroups",
        "logs:DescribeLogStreams"
      ],
      "Resource": "arn:aws:logs:ap-southeast-1:<ACCOUNT_ID>:log-group:/cdw/*"
    }
  ]
}
EOF

aws iam put-role-policy \
    --role-name cdw-ec2-role \
    --policy-name cdw-cloudwatch-policy \
    --policy-document file:///tmp/cdw-cloudwatch-policy.json
```

#### Step 3: Set Up CloudWatch Alarms (Optional)

Create alarms to be notified when something goes wrong:

```bash
# Create an SNS topic for alerts
TOPIC_ARN=$(aws sns create-topic --name cdw-alerts \
    --query 'TopicArn' --output text)

# Subscribe your email
aws sns subscribe --topic-arn $TOPIC_ARN \
    --protocol email --notification-endpoint admin@yourcompany.com
# Check your email and confirm the subscription

# Alarm: High error rate (more than 10 errors in 5 minutes)
aws cloudwatch put-metric-alarm \
    --alarm-name "cdw-high-error-rate" \
    --metric-name "ErrorCount" \
    --namespace "CDW/Application" \
    --statistic Sum \
    --period 300 \
    --threshold 10 \
    --comparison-operator GreaterThanThreshold \
    --evaluation-periods 1 \
    --alarm-actions $TOPIC_ARN \
    --treat-missing-data notBreaching

# Alarm: EC2 instance CPU > 80% for 10 minutes
aws cloudwatch put-metric-alarm \
    --alarm-name "cdw-high-cpu" \
    --namespace "AWS/EC2" \
    --metric-name CPUUtilization \
    --dimensions Name=InstanceId,Value=$INSTANCE_ID \
    --statistic Average \
    --period 300 \
    --threshold 80 \
    --comparison-operator GreaterThanThreshold \
    --evaluation-periods 2 \
    --alarm-actions $TOPIC_ARN

# Alarm: RDS free storage < 2 GB
aws cloudwatch put-metric-alarm \
    --alarm-name "cdw-rds-low-storage" \
    --namespace "AWS/RDS" \
    --metric-name FreeStorageSpace \
    --dimensions Name=DBInstanceIdentifier,Value=cdw-db \
    --statistic Average \
    --period 300 \
    --threshold 2147483648 \
    --comparison-operator LessThanThreshold \
    --evaluation-periods 1 \
    --alarm-actions $TOPIC_ARN
```

---

## 24. Database Backup and Restore

### 24.1 Automated Backups (Already Configured)

RDS automated backups are configured in [Section 5](#5-database--rds-postgresql) with:
- **7-day retention** — AWS takes daily snapshots and keeps transaction logs for point-in-time recovery.
- **Backup window** — AWS chooses an optimal window automatically (you can specify one if needed).
- **Encryption at rest** — Backups inherit the encryption setting from the instance.

Verify backup status:

```bash
aws rds describe-db-instances --db-instance-identifier cdw-db \
    --query 'DBInstances[0].{
      BackupRetention: BackupRetentionPeriod,
      LatestRestore: LatestRestorableTime,
      BackupWindow: PreferredBackupWindow
    }'
```

### 24.2 Manual Snapshots

Create a manual snapshot before risky operations (e.g., schema migrations, data
imports):

```bash
# Create a manual snapshot
aws rds create-db-snapshot \
    --db-instance-identifier cdw-db \
    --db-snapshot-identifier cdw-pre-migration-$(date +%Y%m%d)

# Wait for the snapshot to complete
aws rds wait db-snapshot-available \
    --db-snapshot-identifier cdw-pre-migration-$(date +%Y%m%d)
echo "Snapshot created ✅"
```

Manual snapshots are kept **indefinitely** (unlike automated backups which
expire after the retention period).

### 24.3 Point-in-Time Restore

If something goes wrong and you need to restore the database to a specific
point in time:

```bash
# Restore to a new instance (RDS does not overwrite the existing one)
aws rds restore-db-instance-to-point-in-time \
    --source-db-instance-identifier cdw-db \
    --target-db-instance-identifier cdw-db-restored \
    --restore-time "2025-01-15T10:30:00Z" \
    --db-instance-class db.t3.micro \
    --vpc-security-group-ids $DB_SG \
    --db-subnet-group-name cdw-db-subnets \
    --no-publicly-accessible

# Wait for the restored instance to become available
aws rds wait db-instance-available --db-instance-identifier cdw-db-restored

# Get the new endpoint
RESTORED_ENDPOINT=$(aws rds describe-db-instances \
    --db-instance-identifier cdw-db-restored \
    --query 'DBInstances[0].Endpoint.Address' --output text)
echo "Restored DB endpoint: $RESTORED_ENDPOINT"
```

To switch the application to the restored database:

1. Update `DATABASE_URL` in `/home/ec2-user/cdw/.env` to use the new endpoint.
2. Restart the application: `sudo systemctl restart cdw`.
3. Verify the application works with the restored data.
4. Once confirmed, delete the old instance or rename instances as appropriate.

### 24.4 Restore from Manual Snapshot

```bash
aws rds restore-db-instance-from-db-snapshot \
    --db-instance-identifier cdw-db-from-snapshot \
    --db-snapshot-identifier cdw-pre-migration-20250115 \
    --db-instance-class db.t3.micro \
    --vpc-security-group-ids $DB_SG \
    --db-subnet-group-name cdw-db-subnets \
    --no-publicly-accessible

aws rds wait db-instance-available --db-instance-identifier cdw-db-from-snapshot
```

---

## 25. Cost Estimates

Approximate monthly costs (ap-southeast-1 region). Verify current
pricing at [aws.amazon.com/pricing](https://aws.amazon.com/pricing/):

| Component | Cost | Notes |
|---|---|---|
| EC2 (t3.small) | ~$15/mo | Application server |
| RDS PostgreSQL (db.t3.micro) | ~$15/mo | Single-AZ; ~$30/mo for Multi-AZ |
| S3 (data files) | < $1/mo | Four Excel files, minimal storage |
| Elastic IP | **Free** | Free while associated with a running instance |
| ALB (if used) | ~$22/mo | HTTPS termination, health checks |
| CloudWatch Logs (if used) | ~$1–3/mo | Log ingestion and storage for 4 log streams |
| Certbot / Let's Encrypt | **Free** | Free TLS certificates |
| ACM certificates (if used) | **Free** | Free when used with ALB |
| GitHub Actions | **Free** | 2,000 minutes/month on the free plan (public repos unlimited) |
| SSM Run Command | **Free** | No additional charge for SSM commands |
| **Total (minimal)** | **~$31/mo** | EC2 + RDS + S3 + Certbot (no ALB) |
| **Total (with ALB)** | **~$53/mo** | Add ALB for HTTPS termination + health checks |
| **Total (full monitoring)** | **~$56/mo** | Add ALB + CloudWatch |

> **GitHub Actions pricing:** Public repositories get unlimited free minutes.
> Private repositories get 2,000 free minutes/month on the Free plan, 3,000 on
> Team. CDW deployments typically use < 5 minutes per run.

---

## 26. Troubleshooting

### GitHub Actions workflow fails on the `test` job

- Click the failed job in the Actions tab to see the test output.
- Fix the failing tests locally, push to a feature branch, and merge when green.
- The deploy job will **not** run if tests fail (this is by design).

### GitHub Actions workflow fails on the `deploy` job

**"AccessDenied" or "Not authorized to perform sts:AssumeRoleWithWebIdentity":**
- Verify the OIDC provider exists: `aws iam list-open-id-connect-providers`.
- Check the trust policy on `cdw-github-actions-role` — the `sub` condition must match your repo and branch.
- Ensure the `AWS_ROLE_ARN` secret in GitHub is correct.

**"InvalidInstanceId" or "TargetNotConnected":**
- Verify the SSM Agent is running on EC2: `sudo systemctl status amazon-ssm-agent`.
- Check the EC2 instance has the `cdw-ec2-profile` IAM instance profile attached.
- Ensure the instance ID in the `EC2_INSTANCE_ID` GitHub secret is correct.

### Application won't start after deployment

```bash
# Check Gunicorn logs (via SSH or SSM Session Manager)
sudo journalctl -u cdw -f
cat /var/log/cdw/error.log
cat /var/log/cdw/deploy.log
```

### TSC catalogue is empty

- Verify that all four Excel files exist in the `data/` directory on EC2.
- Check that the S3 sync completed in the deploy log: `grep "Syncing data" /var/log/cdw/deploy.log`.
- Ensure the files are readable by `ec2-user`.

### 502 Bad Gateway from Nginx

- Confirm Gunicorn is running: `sudo systemctl status cdw`.
- Check that Gunicorn is bound to `127.0.0.1:8000` and Nginx proxies to the same address.
- Review Nginx error logs: `sudo tail -f /var/log/nginx/error.log`.

### RDS: "could not connect to server" or "timeout"

- Verify the RDS instance is in the **same VPC** as the EC2 instance.
- Check the DB security group allows inbound TCP 5432 **from the app security group**.
- Confirm the RDS instance is **Available**: `aws rds describe-db-instances --db-instance-identifier cdw-db --query 'DBInstances[0].DBInstanceStatus'`.
- Test connectivity from EC2: `python -c "import psycopg2; psycopg2.connect('$DATABASE_URL')"`.

### RDS: "FATAL: password authentication failed"

- Re-check the password in SSM: `aws ssm get-parameter --name /cdw/db-password --with-decryption`.
- Ensure `DATABASE_URL` in `.env` uses the correct username (`cdw_admin`) and database name (`cdw_db`).

### S3: "NoSuchBucket" or "AccessDenied" during data sync

- Verify the bucket name: `aws s3 ls s3://cdw-data-<ACCOUNT_ID>/data/`.
- Confirm the EC2 instance's IAM role has `s3:GetObject` and `s3:ListBucket` permissions.
- Check instance profile is attached: `curl http://169.254.169.254/latest/meta-data/iam/security-credentials/`.

### Permission errors during deployment

```bash
# Fix ownership on EC2
sudo chown -R ec2-user:ec2-user /home/ec2-user/cdw
chmod -R 755 /home/ec2-user/cdw
chmod 600 /home/ec2-user/cdw/.env
```

### Deploy script changes are not taking effect

The deploy script (`scripts/deploy.sh`) is itself part of the repository. When
the script is updated in a commit, the `git reset --hard origin/main` step in
the current deploy will pull the new script — but the **current** deployment run
will still be using the old version. The **next** deployment will use the updated
script. For immediate effect, manually run the deploy via SSM.

---

## Quick-Start Summary

### One-Time Infrastructure Setup (~60 minutes)

1. Create a **VPC** with public and private subnets (or use existing).
2. Create **security groups** — app (SSH, HTTP, HTTPS) and DB (PostgreSQL from app SG only).
3. Create an **RDS PostgreSQL** instance in the private subnets.
4. Create an **S3 bucket** and upload the four data files.
5. Create **IAM roles** — EC2 instance role + GitHub Actions OIDC role.
6. Launch a **t3.small EC2** instance with the IAM role and SSM Agent.
7. Allocate an **Elastic IP** and associate it with the instance.
8. SSH in (one time) to install Python, Nginx, clone repo, set up systemd + Gunicorn.
9. Create the `.env` file with `DATABASE_URL=postgresql://...`.
10. Initialise the database and create the admin user.
11. Create the deploy script (`scripts/deploy.sh`).

### HTTPS Setup (~20 minutes)

12. Point your **domain name** at the Elastic IP (DNS A record).
13. Set up **HTTPS** using either Certbot (free) or ALB + ACM (Section 18).
14. Configure **Flask session security** — `SESSION_COOKIE_SECURE=true` (Section 18.6).
15. Configure **Nginx rate limiting** (Section 18.7).
16. Configure **log rotation** (Section 23.2).

### Security Hardening (~30 minutes)

17. Rotate the **SECRET_KEY** (Section 22.1).
18. **Harden SSH** or replace with SSM Session Manager (Section 22.2).
19. (Optional) Enable **AWS WAF** if using ALB (Section 22.3).
20. (Optional) Enable **VPC Flow Logs** (Section 22.4).

### CI/CD Pipeline Setup (~15 minutes)

21. Set up the **OIDC provider** and **IAM role** for GitHub Actions (Section 7.2).
22. Add **GitHub Secrets** — `AWS_ROLE_ARN`, `AWS_REGION`, `EC2_INSTANCE_ID`.
23. Configure **branch protection rules** on `main` (Section 12.1).
24. (Optional) Set up **GitHub Environments** with deployment protection (Section 12.2).
25. Commit the **GitHub Actions workflow** (`.github/workflows/deploy.yml`).
26. Push to `main` — the pipeline runs tests and deploys automatically.
27. (Optional) Add a **status badge** to README.md (Section 13.2).
28. (Optional) Configure **deployment notifications** (Section 13.1).

### Day-to-Day Workflow

1. **Develop** on feature branches.
2. **Open a PR** to `main` → tests run automatically.
3. **Merge** to `main` → automatic deployment to AWS.
4. **Done.** No SSH, no manual commands, no deploying from localhost.
