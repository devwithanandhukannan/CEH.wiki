# CLOUD COMPUTING HACKING - ULTIMATE MIND MAP CHEATSHEET

---

## 🌳 THE BIG PICTURE

```
CLOUD COMPUTING HACKING
│
├── WHAT IS CLOUD COMPUTING?
│   ├── Delivering computing services over the Internet
│   ├── Storage, servers, databases, networking, software
│   ├── Pay-as-you-go model
│   └── Access from anywhere
│
├── THREE SERVICE MODELS:
│   ├── IaaS (Infrastructure as a Service)
│   │   └── Virtual machines, storage, networks
│   ├── PaaS (Platform as a Service)
│   │   └── Development platforms, databases
│   └── SaaS (Software as a Service)
│       └── Email, CRM, office apps
│
├── MAJOR CLOUD PROVIDERS:
│   ├── Amazon Web Services (AWS)
│   ├── Microsoft Azure
│   ├── Google Cloud Platform (GCP)
│   └── Others (IBM, Oracle, etc.)
│
├── WHY CLOUD IS A TARGET:
│   ├── Stores massive amounts of data
│   ├── Misconfigured services are common
│   ├── Default credentials left unchanged
│   ├── Shared resources between customers
│   ├── Single point of failure for DoS
│   └── Complex permissions lead to mistakes
│
├── COMMON CLOUD VULNERABILITIES:
│   ├── Misconfigured S3 buckets (public access)
│   ├── Weak IAM policies
│   ├── Exposed credentials
│   ├── Insecure APIs
│   ├── Container vulnerabilities (Docker)
│   └── Lack of encryption
│
└── CLOUD HACKING PHASES:
    ├── 1. Reconnaissance (gather info)
    ├── 2. Enumeration (find resources)
    ├── 3. Exploitation (exploit misconfigs)
    ├── 4. Privilege Escalation (get higher access)
    └── 5. Maintain Access (persistence)
```

---

## 🖥️ LAB ENVIRONMENT MAP

```
MACHINES USED:
│
├── 🟩 Windows 11 (10.10.1.11)
│   ├── Login: Admin / Pa$$w0rd
│   ├── Role: Azure reconnaissance
│   ├── Tools: PowerShell, AADInternals
│   └── Used in: Lab 1
│
├── 🟥 Parrot Security (10.10.1.13)
│   ├── Login: attacker / toor
│   ├── Role: AWS exploitation, Docker scanning
│   ├── Tools: AWS CLI, Trivy, Docker
│   └── Used in: Lab 2, Lab 3, Lab 4
│
└── CLOUD SERVICES:
    ├── AWS (Amazon Web Services)
    │   ├── S3 Buckets
    │   ├── IAM (Identity and Access Management)
    │   └── AWS CLI
    ├── Azure (Microsoft)
    │   ├── Azure Active Directory (AAD)
    │   └── AADInternals tool
    └── Docker
        ├── Container images
        └── Trivy scanner
```

---

## 📘 LAB 1: RECONNAISSANCE ON AZURE

### 🔴 TASK 1: AZURE RECON WITH AADInternals

#### WHAT IS AZURE AD
```
AZURE ACTIVE DIRECTORY (AAD):
│
├── WHAT? → Microsoft's cloud identity service
├── PURPOSE → Manages users, authentication, access
├── USED BY → Organizations for employee accounts
│
├── WHAT IT STORES:
│   ├── User accounts and emails
│   ├── Groups and roles
│   ├── Application registrations
│   ├── Tenant information
│   └── Domain configurations
│
└── WHY ATTACKERS TARGET IT:
    ├── Contains ALL user accounts
    ├── Controls access to resources
    ├── Misconfigured = easy enumeration
    └── User existence can be verified externally
```

#### WHAT IS AADInternals
```
AADInternals:
│
├── WHAT? → PowerShell tool for Azure AD auditing/attacking
├── PURPOSE → Reconnaissance and enumeration of Azure AD
│
├── FEATURES:
│   ├── User enumeration (check if users exist)
│   ├── Tenant information gathering
│   ├── Domain enumeration
│   ├── Login information gathering
│   ├── Credential extraction
│   ├── Token manipulation
│   └── Privilege escalation
│
└── KEY CONCEPT - OUTSIDER RECON:
    ├── No authentication needed
    ├── Gather publicly available info
    ├── Check if specific users exist
    └── Map organization's Azure presence
```

#### HOW - Step by Step
```
Machine: Windows 11 (10.10.1.11)
│
├── STEP 1: Copy AADInternals
│   ├── Navigate to: E:\CEH-Tools\CEHv13 Module 19
│   │   Cloud Computing\GitHub Tools\
│   ├── Copy AADInternals folder
│   └── Paste to Desktop
│
├── STEP 2: Open PowerShell as Administrator
│   ├── Search "powershell"
│   ├── Click "Run as Administrator"
│   └── Click Yes on UAC
│
├── STEP 3: Navigate to tool
│   └── cd C:\Users\Admin\Desktop\AADInternals
│
├── STEP 4: Install AADInternals module
│   ├── Install-Module AADInternals
│   ├── NuGet provider? → Y
│   └── Install from PSGallery? → A
│
├── STEP 5: Import module
│   └── Import-Module AADInternals
│
├── STEP 6: Gather tenant information
│   └── Invoke-AADIntReconAsOutsider -DomainName
│       eccouncil.org | Format-table
│   
│   RESULTS:
│   ├── DNS information
│   ├── MX records
│   ├── SPF records
│   ├── DMARC settings
│   ├── DKIM settings
│   └── Tenant details
│
├── STEP 7: User enumeration
│   └── Invoke-AADIntUserEnumerationAsOutsider
│       -UserName user@eccouncil.org
│   
│   RESULT:
│   ├── Exists: True → User EXISTS
│   └── Exists: False → User doesn't exist
│
├── STEP 8: Bulk user enumeration (from file)
│   └── Get-Content .\users.txt |
│       Invoke-AADIntUserEnumerationAsOutsider
│       -Method Normal
│
├── STEP 9: Get login information for domain
│   └── Get-AADIntLoginInformation -Domain eccouncil.org
│
├── STEP 10: Get login information for user
│   └── Get-AADIntLoginInformation -Domain user@eccouncil.org
│
├── STEP 11: Get tenant ID
│   └── Get-AADIntTenantID -Domain eccouncil.org
│
└── STEP 12: Get all registered domains
    └── Get-AADIntTenantDomains -Domain eccouncil.org
    
    RESULT: Lists ALL domains associated with tenant
```

#### AADInternals COMMANDS REFERENCE
```powershell
# Install and import
Install-Module AADInternals
Import-Module AADInternals

# Outsider reconnaissance
Invoke-AADIntReconAsOutsider -DomainName [domain] | Format-table

# Check if user exists
Invoke-AADIntUserEnumerationAsOutsider -UserName [email]

# Bulk user enumeration
Get-Content .\users.txt | Invoke-AADIntUserEnumerationAsOutsider -Method Normal

# Get login info
Get-AADIntLoginInformation -Domain [domain]

# Get tenant ID
Get-AADIntTenantID -Domain [domain]

# Get all tenant domains
Get-AADIntTenantDomains -Domain [domain]
```

---

## 📘 LAB 2: EXPLOIT S3 BUCKETS

### WHAT ARE S3 BUCKETS
```
S3 (Simple Storage Service) BUCKETS:
│
├── WHAT? → AWS cloud storage containers
├── PURPOSE → Store files (docs, images, videos, backups)
├── ACCESS → Via web URL, AWS CLI, or API
│
├── HOW THEY WORK:
│   ├── Create bucket with UNIQUE name
│   ├── Upload files to bucket
│   ├── Set permissions (public/private)
│   └── Access via: bucketname.s3.amazonaws.com
│
├── VULNERABILITY:
│   ├── Misconfigured permissions = PUBLIC access
│   ├── Anyone can LIST files
│   ├── Anyone can UPLOAD files
│   ├── Anyone can DELETE files
│   └── Sensitive data exposed to Internet
│
└── REAL WORLD BREACHES:
    ├── Capital One (100 million records)
    ├── Verizon (6 million customer records)
    ├── Pentagon (classified documents)
    └── Many more...
```

### 🔴 TASK 1: EXPLOIT OPEN S3 BUCKETS USING AWS CLI

#### WHAT IS AWS CLI
```
AWS CLI (Command Line Interface):
│
├── WHAT? → Tool to manage AWS services from terminal
├── PURPOSE → Control AWS resources via commands
├── NEEDS → AWS Access Key + Secret Key
│
└── WHY ATTACKERS USE IT:
    ├── List bucket contents
    ├── Upload malicious files
    ├── Download sensitive data
    ├── Delete files
    └── Full bucket manipulation
```

#### HOW - Step by Step
```
Machine: Parrot Security (10.10.1.13)
│
├── PHASE 1: INSTALL AND CONFIGURE AWS CLI
│   │
│   ├── STEP 1: Become root
│   │   ├── sudo su
│   │   └── Password: toor
│   │   └── cd
│   │
│   ├── STEP 2: Install AWS CLI
│   │   └── pip3 install awscli
│   │
│   ├── STEP 3: Configure AWS CLI
│   │   └── aws configure
│   │       ├── AWS Access Key ID: [from AWS console]
│   │       ├── AWS Secret Access Key: [from AWS console]
│   │       ├── Default region: eu-west-1
│   │       └── Default output format: [press Enter]
│   │
│   └── HOW TO GET ACCESS KEYS:
│       ├── Login to AWS Console
│       ├── Click account dropdown → Security credentials
│       ├── Scroll to Access Keys section
│       ├── Click "Create Access Key"
│       ├── Check checkbox → Create
│       └── Copy Access Key and Secret Key
│
│
├── PHASE 2: ENUMERATE S3 BUCKET
│   │
│   ├── STEP 1: List bucket contents
│   │   └── aws s3 ls s3://certifiedhacker02
│   │       → Shows all directories and files
│   │
│   └── STEP 2: View in browser
│       └── certifiedhacker02.s3.amazonaws.com
│           → Shows complete file listing
│
│
├── PHASE 3: EXPLOIT THE BUCKET
│   │
│   ├── STEP 1: Create malicious file
│   │   └── echo "You have been hacked" >> Hack.txt
│   │
│   ├── STEP 2: Upload file to bucket
│   │   └── aws s3 mv Hack.txt s3://certifiedhacker02
│   │       → File successfully moved to bucket!
│   │
│   ├── STEP 3: Verify in browser
│   │   └── Reload certifiedhacker02.s3.amazonaws.com
│   │       → Hack.txt is now in the bucket!
│   │
│   └── STEP 4: Delete file from bucket
│       └── aws s3 rm s3://certifiedhacker02/Hack.txt
│           → File successfully deleted!
│
│
└── RESULT: Full READ/WRITE/DELETE access to bucket!
```

#### AWS S3 COMMANDS REFERENCE
```bash
# List bucket contents
aws s3 ls s3://[bucket-name]

# Upload/move file to bucket
aws s3 mv [local-file] s3://[bucket-name]

# Copy file to bucket
aws s3 cp [local-file] s3://[bucket-name]

# Delete file from bucket
aws s3 rm s3://[bucket-name]/[filename]

# Download file from bucket
aws s3 cp s3://[bucket-name]/[filename] [local-path]

# Sync entire bucket
aws s3 sync s3://[bucket-name] [local-directory]
```

#### S3 EXPLOITATION FLOW
```
ATTACKER (Parrot)              S3 BUCKET (certifiedhacker02)
│                                │
├── aws s3 ls → list files ─────→│ See all contents
│                                │
├── Create Hack.txt              │
├── aws s3 mv Hack.txt ────────→│ File UPLOADED!
│                                │ Anyone visiting sees it
│                                │
├── aws s3 rm Hack.txt ────────→│ File DELETED!
│                                │
└── Full control without         │
    bucket owner knowing!        │
```

---

## 📘 LAB 3: PRIVILEGE ESCALATION

### 🔴 TASK 1: ESCALATE IAM USER PRIVILEGES

#### WHAT IS IAM
```
IAM (Identity and Access Management):
│
├── WHAT? → AWS service that controls WHO can do WHAT
├── PURPOSE → Manage users, permissions, roles
│
├── KEY CONCEPTS:
│   ├── User → Individual account
│   ├── Group → Collection of users
│   ├── Role → Set of permissions
│   ├── Policy → Document defining permissions
│   └── ARN → Amazon Resource Name (unique identifier)
│
├── POLICY EXAMPLE:
│   ├── "Allow user to read S3 buckets"
│   ├── "Allow user to create EC2 instances"
│   └── "Deny user from deleting databases"
│
└── VULNERABILITY:
    ├── Misconfigured policies
    ├── Overly permissive policies
    ├── Users can ATTACH policies to themselves
    └── = PRIVILEGE ESCALATION!
```

#### WHAT IS PRIVILEGE ESCALATION IN CLOUD
```
CLOUD PRIVILEGE ESCALATION:
│
├── WHAT? → Getting higher permissions than authorized
│
├── HOW IT WORKS HERE:
│   ├── Target user has iam:AttachUserPolicy permission
│   ├── This means they can attach ANY policy to themselves
│   ├── Attacker creates AdministratorAccess policy
│   ├── Attacker attaches it to target user
│   └── Target user now has FULL ADMIN ACCESS!
│
├── DANGEROUS PERMISSIONS:
│   ├── iam:AttachUserPolicy → attach policies
│   ├── iam:ListUserPolicies → see policies
│   ├── sts:AssumeRole → assume other roles
│   └── iam:ListRoles → see available roles
│
└── SIMPLE ANALOGY:
    ├── Employee has permission to give themselves a promotion
    ├── They promote themselves to CEO
    └── Now they have access to everything
```

#### HOW - Step by Step
```
Machine: Parrot Security (10.10.1.13)
(AWS CLI must already be configured from Lab 2)
│
├── STEP 1: Create admin policy file
│   ├── vim user-policy.json
│   ├── Press I (insert mode)
│   ├── Type:
│   │   {
│   │     "Version":"2012-10-17",
│   │     "Statement": [
│   │       {
│   │         "Effect":"Allow",
│   │         "Action":"*",
│   │         "Resource":"*"
│   │       }
│   │     ]
│   │   }
│   ├── Press Esc
│   └── Type :wq! → Enter (save and quit)
│
│   WHAT THIS POLICY MEANS:
│   ├── Effect: Allow
│   ├── Action: * (ALL actions)
│   ├── Resource: * (ALL resources)
│   └── = FULL ADMINISTRATOR ACCESS
│
├── STEP 2: Create the policy in AWS
│   └── aws iam create-policy
│       --policy-name user-policy
│       --policy-document file://user-policy.json
│   
│   RESULT: Policy created with ARN displayed
│
├── STEP 3: Attach policy to target user
│   └── aws iam attach-user-policy
│       --user-name test
│       --policy-arn arn:aws:iam::[AccountID]:policy/user-policy
│
├── STEP 4: Verify attached policies
│   └── aws iam list-attached-user-policies
│       --user-name test
│   
│   RESULT: Shows "user-policy" attached
│
├── STEP 5: Test escalated privileges
│   └── aws iam list-users
│   
│   RESULT: Can now list ALL IAM users!
│   (Previously didn't have this permission)
│
└── STEP 6: Explore further
    ├── aws s3api list-buckets --query "Buckets[].Name"
    ├── aws iam list-user-policies
    ├── aws iam list-role-policies
    ├── aws iam list-group-policies
    └── aws iam create-user (create new accounts!)
```

#### PRIVILEGE ESCALATION FLOW
```
BEFORE:                         AFTER:
│                                │
├── User: test                   ├── User: test
├── Permissions:                 ├── Permissions:
│   ├── iam:AttachUserPolicy     │   ├── Everything from before
│   ├── iam:ListUserPolicies     │   └── + AdministratorAccess
│   ├── sts:AssumeRole           │       ├── Action: *
│   └── iam:ListRoles            │       └── Resource: *
│                                │
├── Can't list users             ├── Can list ALL users ✅
├── Can't access S3              ├── Can access ALL S3 ✅
├── Can't create users           ├── Can create users ✅
├── Limited access               ├── FULL ADMIN ACCESS ✅
│                                │
└── RESTRICTED                   └── UNRESTRICTED
```

#### IAM COMMANDS REFERENCE
```bash
# Create a policy
aws iam create-policy --policy-name [name] --policy-document file://[file.json]

# Attach policy to user
aws iam attach-user-policy --user-name [user] --policy-arn [arn]

# List attached user policies
aws iam list-attached-user-policies --user-name [user]

# List all users
aws iam list-users

# List user policies
aws iam list-user-policies

# List role policies
aws iam list-role-policies

# List group policies
aws iam list-group-policies

# Create new user
aws iam create-user

# List S3 buckets
aws s3api list-buckets --query "Buckets[].Name"
```

---

## 📘 LAB 4: VULNERABILITY ASSESSMENT ON DOCKER

### WHAT IS DOCKER
```
DOCKER:
│
├── WHAT? → Platform for running applications in containers
├── CONTAINER → Lightweight, isolated environment for apps
├── IMAGE → Template/blueprint for creating containers
│
├── SIMPLE ANALOGY:
│   ├── Image = Recipe
│   ├── Container = Dish made from the recipe
│   ├── Same recipe → same dish every time
│   └── Runs the same everywhere
│
├── WHY ATTACKERS CARE:
│   ├── Images may contain vulnerabilities
│   ├── Outdated packages inside images
│   ├── Misconfigurations
│   └── Known CVEs in base images
│
└── EXAMPLES:
    ├── ubuntu → Ubuntu base image
    └── nginx:1.19.6 → Specific version of web server
```

### 🔴 TASK 1: SCAN DOCKER IMAGES WITH TRIVY

#### WHAT IS TRIVY
```
TRIVY:
│
├── WHAT? → Comprehensive security scanner
├── PURPOSE → Find vulnerabilities in container images
│
├── WHAT IT SCANS:
│   ├── Container images
│   ├── File systems
│   ├── Git repositories
│   ├── VM images
│   ├── Kubernetes
│   └── AWS resources
│
├── WHAT IT FINDS:
│   ├── OS package vulnerabilities
│   ├── Known CVEs
│   ├── Misconfigurations
│   ├── Sensitive information
│   └── Infrastructure-as-code issues
│
└── SEVERITY LEVELS:
    ├── CRITICAL
    ├── HIGH
    ├── MEDIUM
    └── LOW
```

#### HOW - Step by Step
```
Machine: Parrot Security (10.10.1.13)
│
├── STEP 1: Become root
│   ├── sudo su
│   └── Password: toor
│
├── SCAN 1: SECURE IMAGE (Ubuntu)
│   │
│   ├── STEP 2: Pull image
│   │   └── docker pull ubuntu
│   │
│   ├── STEP 3: Scan with Trivy
│   │   └── trivy image ubuntu
│   │
│   └── RESULT: 0 vulnerabilities!
│       └── Clean, secure image ✅
│
│
└── SCAN 2: VULNERABLE IMAGE (nginx:1.19.6)
    │
    ├── STEP 4: Pull image
    │   └── docker pull nginx:1.19.6
    │
    ├── STEP 5: Scan with Trivy
    │   └── trivy image nginx:1.19.6
    │
    └── RESULT: 401 vulnerabilities! ❌
        ├── CRITICAL: [number]
        ├── HIGH: [number]
        ├── MEDIUM: [number]
        ├── LOW: [number]
        └── Each with CVE numbers listed
```

#### TRIVY SCAN COMPARISON
```
SECURE IMAGE (ubuntu):          VULNERABLE IMAGE (nginx:1.19.6):
│                                │
├── Total: 0 vulnerabilities     ├── Total: 401 vulnerabilities
├── CRITICAL: 0                  ├── CRITICAL: many
├── HIGH: 0                      ├── HIGH: many
├── MEDIUM: 0                    ├── MEDIUM: many
├── LOW: 0                       ├── LOW: many
│                                │
└── SAFE TO USE ✅               └── DANGEROUS! ❌
                                     Update immediately!
```

#### DOCKER/TRIVY COMMANDS
```bash
# Pull Docker image
docker pull [image-name]
docker pull ubuntu
docker pull nginx:1.19.6

# Scan image with Trivy
trivy image [image-name]
trivy image ubuntu
trivy image nginx:1.19.6

# List Docker images
docker images

# List running containers
docker ps
```

---

## ❓ ANSWERS TO ALL QUESTIONS

```
Q 19.1.1.1 → What does Exists field display if user exists in Azure AD?
ANSWER: True

Q 19.2.1.1 → Command to list contents of certifiedhacker02 bucket?
ANSWER: aws s3 ls s3://certifiedhacker02

Q 19.3.1.1 → AWS command to list all user policies?
ANSWER: aws iam list-user-policies

Q 19.4.1.1 → Severity of bsdutils vulnerability in nginx:1.19.6?
ANSWER: HIGH
```

---

## 📋 ALL COMMANDS IN ONE PLACE

### Azure Reconnaissance (PowerShell)
```powershell
# Install and import
Install-Module AADInternals
Import-Module AADInternals

# Outsider recon
Invoke-AADIntReconAsOutsider -DomainName [domain] | Format-table

# User enumeration
Invoke-AADIntUserEnumerationAsOutsider -UserName [email]

# Bulk enumeration
Get-Content .\users.txt | Invoke-AADIntUserEnumerationAsOutsider -Method Normal

# Login info
Get-AADIntLoginInformation -Domain [domain]

# Tenant ID
Get-AADIntTenantID -Domain [domain]

# Tenant domains
Get-AADIntTenantDomains -Domain [domain]
```

### AWS CLI (Linux Terminal)
```bash
# Install
pip3 install awscli

# Configure
aws configure

# S3 Operations
aws s3 ls s3://[bucket]                    # List contents
aws s3 mv [file] s3://[bucket]            # Upload file
aws s3 rm s3://[bucket]/[file]            # Delete file
aws s3 cp s3://[bucket]/[file] [local]    # Download file

# IAM Operations
aws iam create-policy --policy-name [name] --policy-document file://[file]
aws iam attach-user-policy --user-name [user] --policy-arn [arn]
aws iam list-attached-user-policies --user-name [user]
aws iam list-users
aws iam list-user-policies
aws iam list-role-policies
aws iam list-group-policies
aws iam create-user
aws s3api list-buckets --query "Buckets[].Name"
```

### Docker & Trivy
```bash
docker pull [image]           # Download image
trivy image [image]           # Scan for vulnerabilities
docker images                 # List images
docker ps                     # List running containers
```

---

## 🧩 HOW ALL LABS CONNECT

```
COMPLETE CLOUD HACKING PROCESS:
│
├── LAB 1: RECONNAISSANCE (Azure)
│   ├── Gather tenant and domain information
│   ├── Enumerate users (check if they exist)
│   ├── Map organization's cloud presence
│   └── LESSON: Lots of info available without authentication
│
├── LAB 2: EXPLOITATION (AWS S3)
│   ├── Find misconfigured S3 buckets
│   ├── List, upload, and delete files
│   ├── Full read/write access to bucket
│   └── LESSON: Misconfigurations = complete data exposure
│
├── LAB 3: PRIVILEGE ESCALATION (AWS IAM)
│   ├── Create admin policy
│   ├── Attach to target user
│   ├── Gain full AWS admin access
│   └── LESSON: One permission mistake = total compromise
│
└── LAB 4: CONTAINER SECURITY (Docker)
    ├── Pull Docker images
    ├── Scan for vulnerabilities with Trivy
    ├── Compare secure vs vulnerable images
    └── LESSON: Old images contain hundreds of vulnerabilities

ATTACK CHAIN:
Recon → Find Misconfigs → Exploit → Escalate → Full Access
```

---

## 🛡️ DEFENSE CHEATSHEET

```
HOW TO PROTECT CLOUD ENVIRONMENTS:
│
├── AZURE:
│   ├── Enable MFA for all users
│   ├── Disable unnecessary user enumeration
│   ├── Use Conditional Access policies
│   ├── Regular access reviews
│   └── Monitor sign-in logs
│
├── AWS S3:
│   ├── NEVER make buckets public
│   ├── Enable bucket encryption
│   ├── Use bucket policies and ACLs
│   ├── Enable S3 access logging
│   ├── Use AWS CloudTrail
│   └── Regular bucket permission audits
│
├── AWS IAM:
│   ├── Follow principle of least privilege
│   ├── NEVER give iam:AttachUserPolicy to regular users
│   ├── Use IAM Access Analyzer
│   ├── Regular policy reviews
│   ├── Enable MFA for all users
│   └── Use IAM roles instead of long-term keys
│
├── DOCKER:
│   ├── Use latest image versions
│   ├── Scan images before deployment (Trivy)
│   ├── Use minimal base images
│   ├── Don't run containers as root
│   ├── Regular image updates
│   └── Use signed/verified images
│
└── GENERAL:
    ├── Enable logging and monitoring
    ├── Regular security audits
    ├── Encrypt data at rest and in transit
    ├── Implement zero trust architecture
    └── Security training for all team members
```

---

## 🔑 REMEMBER THESE FOREVER

```
1.  Cloud misconfigurations = #1 cloud vulnerability
2.  AADInternals = Azure AD reconnaissance tool
3.  User exists: True = account confirmed in Azure AD
4.  AWS CLI: aws configure → sets up access keys
5.  aws s3 ls s3://bucket → list bucket contents
6.  aws s3 mv file s3://bucket → upload file to bucket
7.  Public S3 buckets = anyone can read/write/delete
8.  IAM Policy: Action:"*" + Resource:"*" = ADMIN ACCESS
9.  aws iam list-user-policies → list all user policies
10. Trivy = scan Docker images for vulnerabilities
11. trivy image [name] → scan specific image
12. ubuntu image = 0 vulns, nginx:1.19.6 = 401 vulns
13. iam:AttachUserPolicy permission = privilege escalation risk
14. NEVER expose access keys publicly
15. Least privilege principle = give minimum permissions needed
```