# DevSecOps — Day 1 Notes

**Topic:** Environment Setup & AWS CLI Configuration  
**Date:** Day 1

---

## ✅ What We Accomplished Today

- Installed Git
- Installed Docker Desktop (Windows)
- Installed VS Code
- Created AWS Free Tier Account
- Created IAM User (best practice — never use root)
- Installed & Configured AWS CLI
- Verified CLI connection with `aws sts get-caller-identity`

---

## 1. Tools Installed

| Tool | Purpose |
|------|---------|
| Git | Version control — track code changes, branching, CI/CD triggers |
| Docker Desktop | Containerize apps — run anywhere consistently |
| VS Code | Code editor with terminal, extensions |
| AWS CLI | Talk to AWS from terminal — used in CI/CD pipelines |

---

## 2. AWS Account Setup

### Root Account vs IAM User

| | Root Account | IAM User |
|---|---|---|
| What it is | Master account (email + password) | A sub-user you create |
| Use for | Billing, closing account only | Everything else — daily work, CLI |
| Risk | If leaked, entire account is gone | Can limit permissions |

> ⚠️ **Golden Rule:** Never use root for day-to-day work. Always use an IAM user.

---

## 3. Creating an IAM User (Step by Step)

1. Log into AWS Console → search **IAM** → click it
2. Left sidebar → **Users** → **Create user**
3. Username: `devops-admin`
4. Check ✅ **"Provide user access to AWS Management Console"**
5. Permissions → **Attach policies directly** → select **AdministratorAccess**
6. Click **Next** → **Create user**

> 📝 **Note:** `AdministratorAccess` is fine for learning. In real projects we create users with minimum required permissions only — this is called the **Least Privilege Principle**.

---

## 4. Creating Access Keys (for CLI)

Access keys are how the AWS CLI authenticates with your account.

1. Click on your IAM user → **Security credentials** tab
2. Scroll to **Access keys** → **Create access key**
3. Use case → select **CLI** → Next → Create
4. **Copy both keys immediately** — you cannot see the Secret Key again after closing!

### Two Keys You Get

```
Access Key ID:     AKIAI*******MPLE       ← like a username
Secret Access Key: wJ***********DENG...  ← like a password (keep secret!)
```

> ⚠️ **Never share your Secret Access Key. Never commit it to Git. Never paste it in chat.**

---

## 5. Installing AWS CLI on Windows

1. Download installer: `https://awscli.amazonaws.com/AWSCLIV2.msi`
2. Run the `.msi` file → Next → Next → Install
3. Open a **new** terminal and verify:

```bash
aws --version
# Expected output: aws-cli/2.x.x Python/3.x.x Windows/...
```

---

## 6. Configuring AWS CLI

Run this command and fill in the 4 prompts:

```bash
aws configure
```

```
AWS Access Key ID:     → your Access Key ID
AWS Secret Access Key: → your Secret Access Key
Default region name:   → ap-south-1       (Mumbai — closest to India)
Default output format: → json
```

### AWS Regions Quick Reference

| Location | Region Code |
|----------|-------------|
| India (Mumbai) | `ap-south-1` ✅ Recommended |
| US East (Virginia) | `us-east-1` |
| US West (Oregon) | `us-west-2` |
| Europe (Frankfurt) | `eu-west-1` |
| Singapore | `ap-southeast-1` |

> 📝 **Tip:** Choose the region closest to you for lowest latency. All your EC2, RDS, ECS resources should live in the same region.

---

## 7. Verifying Your Setup

```bash
aws sts get-caller-identity
```

**Expected output:**

```json
{
    "UserId": "AIDAIOSFODNN7EXAMPLE",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/devops-admin"
}
```

If you see your Account ID and username → **CLI is working correctly** ✅

---

## 8. Overriding Default Region (When Needed)

Your default region is set to `ap-south-1`. To temporarily query a different region:

```bash
aws ec2 describe-instances --region us-east-1
```

---

## 9. Key Concepts Learned Today

### IAM (Identity and Access Management)

- AWS service that controls **who** can do **what** in your account
- Users, Groups, Roles, Policies are its building blocks
- Every developer, app, and CI/CD pipeline gets its own IAM identity

### Least Privilege Principle

- Give only the permissions that are absolutely needed
- A Lambda function that only reads S3 should NOT have EC2 access
- We'll practice this throughout the course

### AWS CLI

- Command-line tool to interact with AWS
- Essential for scripting, automation, and CI/CD pipelines
- GitHub Actions uses AWS CLI under the hood to deploy your apps

---

## 📋 Day 1 Checklist

- [x] Git installed
- [x] Docker Desktop installed
- [x] VS Code installed
- [x] AWS account created (free tier)
- [x] IAM user `devops-admin` created
- [x] AdministratorAccess policy attached
- [x] Access keys created
- [x] AWS CLI installed
- [x] `aws configure` completed (region: `ap-south-1`)
- [x] `aws sts get-caller-identity` returns correct output

---

## 💡 Things to Read Before Day 2

- **What is EC2?** — A virtual server running in AWS cloud
- **What is SSH?** — Secure Shell — how we connect to remote Linux servers from our terminal

---

*DevSecOps Mentorship — Notes by Student | Phase 1: Foundations*
