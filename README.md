# Azure DevOps – Pipeline Fundamentals

## 1. Module Overview

| Pipeline Fundamentals | CI/CD Architecture |
|---|---|
| YAML Pipelines | Pipeline as Code |
| Stages, Jobs, Steps | Pipeline Execution Hierarchy |
| Triggers (CI/PR) | Automated Pipeline Execution |
| Agents | Build and Deployment Infrastructure |
| Variables & Parameters | Dynamic Configuration |
| Templates | Reusable Pipeline Components |
| Pipeline Security | Authentication, Authorization and Secrets |

---

# 2. CI/CD Architecture

**CI – Continuous Integration**

- Automatically build application code.
- Execute automated tests.
- Perform code quality checks.
- Generate build artifacts.

**CD – Continuous Delivery/Deployment**

- Download build artifacts.
- Deploy applications to environments.
- Configure approval gates.
- Automate production releases.

```mermaid
flowchart TD
    A[Developer] --> B[Azure Repos / GitHub]
    B --> C[Pipeline Trigger]
    C --> D[Build Agent]
    D --> E[Build Application]
    E --> F[Automated Testing]
    F --> G[Publish Artifacts]
    G --> H[Development]
    H --> I[Testing / UAT]
    I --> J{Manual Approval}
    J -->|Approved| K[Production]
    J -->|Rejected| L[Stop Deployment]
```

## Prerequisites

- Azure DevOps Organization
- Azure DevOps Project
- Azure Repos or GitHub Repository
- Azure Subscription for deployment
- Available pipeline agent
- Git installed locally

**Azure DevOps URL:** https://dev.azure.com/

---

# 3. YAML Pipelines

YAML stands for **YAML Ain't Markup Language**.

Azure Pipelines uses YAML files to define build, test and deployment workflows.

## Step 1 – Create Azure DevOps Project

1. Login to Azure DevOps.
2. Click **New Project**.
3. Enter project name `azure-pipeline-project`.
4. Select **Private**.
5. Click **Create**.

## Step 2 – Create Repository Files

```text
azure-pipeline-project/
├── azure-pipelines.yml
├── app/
│   └── index.html
├── templates/
│   └── build.yml
└── README.md
```

## Step 3 – Create your first pipeline

**File – `azure-pipelines.yml`**

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - script: echo "Hello World"
    displayName: Hello World

  - script: echo "Welcome to Azure DevOps"
    displayName: Welcome Message

  - script: |
      whoami
      pwd
      ls -la
      hostname
      date
    displayName: System Information
```

## Step 4 – Create and run pipeline

1. Navigate to **Pipelines → Pipelines**.
2. Click **New Pipeline** or **Create Pipeline**.
3. Select **Azure Repos Git**.
4. Select your repository.
5. Select **Existing Azure Pipelines YAML file**.
6. Select branch `main`.
7. Select `/azure-pipelines.yml`.
8. Click **Continue → Run**.
9. Open the job to view execution logs.

## YAML Keywords

| Keyword | Description |
|---|---|
| `trigger` | Automatically starts pipeline |
| `pool` | Selects agent pool |
| `vmImage` | Selects Microsoft-hosted agent image |
| `steps` | Defines execution steps |
| `script` | Executes shell commands |
| `displayName` | Human-readable name |
| `task` | Executes a predefined Azure Pipelines task |
| `checkout` | Downloads repository code |

---

# 4. Stages, Jobs and Steps

## Pipeline Hierarchy

```mermaid
flowchart TD
    A[Pipeline] --> B[Build Stage]
    A --> C[Test Stage]
    A --> D[Deploy Stage]
    B --> E[Build Job]
    E --> F[Checkout Code]
    E --> G[Build Application]
    C --> H[Test Job]
    H --> I[Run Tests]
    D --> J[Deployment Job]
    J --> K[Deploy Application]
```

| Component | Description | Example |
|---|---|---|
| Pipeline | Complete automation workflow | CI/CD |
| Stage | Logical phase | Build, Test, Deploy |
| Job | Collection of steps | BuildJob |
| Step | Individual operation | Execute command |
| Task | Predefined operation | AzureCLI@2 |
| Agent | Machine executing an agent job | Ubuntu VM |

## Lab – Multi-stage Pipeline

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

stages:

  - stage: Build
    displayName: Build Application
    jobs:
      - job: BuildJob
        steps:
          - checkout: self

          - script: |
              echo "Building Application"
              ls -la
            displayName: Build Code

  - stage: Test
    displayName: Test Application
    dependsOn: Build
    jobs:
      - job: TestJob
        steps:
          - script: |
              echo "Running Tests"
              echo "Tests Completed"
            displayName: Run Tests

  - stage: Deploy
    displayName: Deploy Application
    dependsOn: Test
    condition: succeeded()
    jobs:
      - job: DeployJob
        steps:
          - script: |
              echo "Deploying Application"
              echo "Deployment Completed"
            displayName: Simulate Deployment
```

This introductory example simulates application testing and deployment. The final project performs an actual Azure deployment.

## Execution Flow

```mermaid
flowchart LR
    A[Build] --> B[Test]
    B --> C[Deploy]
```

## Parallel Jobs

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

jobs:
  - job: Frontend
    steps:
      - script: echo "Building Frontend"

  - job: Backend
    steps:
      - script: echo "Building Backend"

  - job: Integration
    dependsOn:
      - Frontend
      - Backend
    steps:
      - script: echo "Integration Testing"
```

```mermaid
flowchart TD
    A[Pipeline] --> B[Frontend]
    A --> C[Backend]
    B --> D[Integration Testing]
    C --> D
```

**Points to remember**

- Stages execute sequentially by default.
- Independent jobs can execute in parallel, subject to available agents and parallel job capacity.
- Steps within a job execute sequentially.
- `dependsOn` defines execution dependencies.
- Separate jobs may execute on different machines.

---

# 5. Pipeline Triggers

Triggers determine when a pipeline starts.

| Trigger | Purpose |
|---|---|
| CI Trigger | Code push |
| PR Trigger | Pull request validation |
| Scheduled Trigger | Time-based execution |
| Manual Trigger | User-initiated execution |
| Pipeline Trigger | Another pipeline completes |

## 5.1 CI Trigger

Run the pipeline whenever code is pushed to `main`.

```yaml
trigger:
  - main
```

### Multiple Branches

```yaml
trigger:
  branches:
    include:
      - main
      - develop
      - feature/*
    exclude:
      - experimental/*
```

### Path-Based Trigger

```yaml
trigger:
  branches:
    include:
      - main

  paths:
    include:
      - app/*
    exclude:
      - docs/*
```

## 5.2 Pull Request Trigger

### GitHub Repository

```yaml
pr:
  branches:
    include:
      - main
      - develop
```

### Azure Repos Git

Azure Repos uses **Build Validation branch policies** for PR validation. YAML `pr` triggers are supported for GitHub and Bitbucket Cloud. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/pipelines/repos/azure-repos-git?utm_source=chatgpt.com)

### Configuration Steps

1. Navigate to **Repos → Branches**.
2. Select `main`.
3. Click **⋯ → Branch policies**.
4. Locate **Build Validation**.
5. Click **+**.
6. Select your pipeline.
7. Configure the following settings.

| Setting | Value |
|---|---|
| Trigger | Automatic |
| Policy requirement | Required |
| Build expiration | Immediately when main is updated |
| Display name | PR Validation |

8. Click **Save**.

## 5.3 Manual Trigger

```yaml
trigger: none
pr: none

pool:
  vmImage: ubuntu-latest

steps:
  - script: echo "Manual Pipeline Execution"
```

## 5.4 Scheduled Trigger

Run every day at **9:00 AM IST**.

```yaml
trigger: none

schedules:
  - cron: "30 3 * * *"
    displayName: Daily Build
    branches:
      include:
        - main
    always: true

pool:
  vmImage: ubuntu-latest

steps:
  - script: date
    displayName: Check Date
```

Azure Pipelines YAML cron schedules use UTC.

## 5.5 Pipeline Completion Trigger

```yaml
trigger: none

resources:
  pipelines:
    - pipeline: buildPipeline
      source: Build-Pipeline
      trigger: true

pool:
  vmImage: ubuntu-latest

steps:
  - script: echo "Build pipeline completed"
```

Replace `Build-Pipeline` with the actual source pipeline name.

---

# 6. Azure Pipeline Agents

An agent is a machine that executes pipeline jobs.

```mermaid
flowchart TD
    A[Azure DevOps] --> B[Agent Pool]
    B --> C[Microsoft-hosted Agent]
    B --> D[Self-hosted Agent]
    C --> E[Ubuntu]
    C --> F[Windows]
    C --> G[macOS]
    D --> H[Azure VM]
    D --> I[AWS EC2]
    D --> J[On-premises Server]
```

## Types of Agents

| Feature | Microsoft-hosted | Self-hosted |
|---|---|---|
| Management | Microsoft | Customer |
| Maintenance | Microsoft | Customer |
| Software | Preinstalled tools | Customizable |
| Workspace | Fresh VM per job | Can persist |
| Private network access | Requires connectivity configuration | Can run inside private network |
| Infrastructure | Microsoft-managed | Customer-managed |

## 6.1 Microsoft-hosted Agent

### Ubuntu

```yaml
pool:
  vmImage: ubuntu-latest
```

### Windows

```yaml
pool:
  vmImage: windows-latest
```

### macOS

```yaml
pool:
  vmImage: macOS-latest
```

## Lab – Check Installed Software

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - script: |
      uname -a
      cat /etc/os-release
      git --version
      python3 --version
      java -version
      mvn -version
      docker --version
      az version
    displayName: Check Agent Software
```

## 6.2 Self-hosted Agent – Ubuntu VM

### Step 1 – Create Agent Pool

Navigate to **Organization Settings → Agent pools → Add pool**.

| Setting | Value |
|---|---|
| Pool type | Self-hosted |
| Name | LinuxPool |

### Step 2 – Install Dependencies

```bash
sudo apt update
sudo apt install -y curl git unzip tar
```

### Step 3 – Download Agent

1. Open **Agent pools → LinuxPool**.
2. Select **Agents → New agent**.
3. Select **Linux → x64**.
4. Copy the current download URL.

```bash
mkdir -p ~/myagent
cd ~/myagent

curl -fL "<AGENT_DOWNLOAD_URL>" -o agent.tar.gz

tar -xzf agent.tar.gz
```

### Step 4 – Configure Agent

Create a short-lived PAT with **Agent Pools – Read & manage** permissions using an account authorized to register agents.

```bash
./config.sh
```

| Configuration | Value |
|---|---|
| Server URL | `https://dev.azure.com/YourOrganization` |
| Authentication | PAT |
| Token | Enter securely when prompted |
| Agent Pool | `LinuxPool` |
| Agent Name | `ubuntu-agent-01` |
| Work Folder | `_work` |

### Step 5 – Start Agent

```bash
./run.sh
```

Alternatively, install it as a background service after stopping the interactive session.

```bash
sudo ./svc.sh install

sudo ./svc.sh start

sudo ./svc.sh status
```

### Step 6 – Use Self-hosted Agent

```yaml
trigger:
  - main

pool:
  name: LinuxPool

steps:
  - script: |
      echo "Running on Self-hosted Agent"
      hostname
      whoami
      pwd
    displayName: Agent Information
```

---

# 7. Variables and Parameters

## 7.1 Variables

Variables store configuration values that can be reused throughout the pipeline.

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

variables:
  appName: cloudnautic
  environmentName: dev
  version: '1.0.0'

steps:
  - script: |
      echo "Application: $(appName)"
      echo "Environment: $(environmentName)"
      echo "Version: $(version)"
    displayName: Display Variables
```

### Predefined Variables

| Variable | Description |
|---|---|
| `$(Build.BuildId)` | Unique build ID |
| `$(Build.BuildNumber)` | Build number |
| `$(Build.SourceBranch)` | Full Git branch reference |
| `$(Build.SourceBranchName)` | Branch name |
| `$(Build.Repository.Name)` | Repository name |
| `$(Build.SourcesDirectory)` | Source code directory |
| `$(Build.ArtifactStagingDirectory)` | Artifact staging directory |
| `$(Pipeline.Workspace)` | Pipeline workspace |
| `$(Agent.Name)` | Agent name |
| `$(Agent.OS)` | Agent operating system |
| `$(System.TeamProject)` | Project name |

### Lab – Display Predefined Variables

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - script: |
      echo "Build ID: $(Build.BuildId)"
      echo "Build Number: $(Build.BuildNumber)"
      echo "Branch: $(Build.SourceBranchName)"
      echo "Repository: $(Build.Repository.Name)"
      echo "Agent: $(Agent.Name)"
      echo "OS: $(Agent.OS)"
      echo "Project: $(System.TeamProject)"
    displayName: Pipeline Information
```

## 7.2 Runtime Parameters

Parameters allow users to select values while starting a pipeline.

```yaml
trigger: none

parameters:
  - name: environment
    displayName: Select Environment
    type: string
    default: dev
    values:
      - dev
      - test
      - prod

  - name: runTests
    displayName: Execute Tests
    type: boolean
    default: true

pool:
  vmImage: ubuntu-latest

steps:
  - script: |
      echo "Environment: ${{ parameters.environment }}"
    displayName: Selected Environment

  - ${{ if eq(parameters.runTests, true) }}:
    - script: echo "Running Tests"
      displayName: Test Application
```

### Execution Steps

1. Open the pipeline.
2. Click **Run pipeline**.
3. Select environment.
4. Enable or disable **Execute Tests**.
5. Click **Run**.

## Variables vs Parameters

| Feature | Variables | Parameters |
|---|---|---|
| Syntax | `$(variable)` | `${{ parameters.name }}` |
| Evaluation | Runtime for macro syntax | Template parsing |
| Data type | String | String, Boolean, Number, Object, etc. |
| Mutable | Can be updated | Immutable after queueing |
| Secret support | Yes | No |
| Dropdown selection | Limited | Yes, using `values` |
| Use case | Configuration and secrets | Pipeline customization |

## 7.3 Variable Groups

### Steps

1. Navigate to **Pipelines → Library**.
2. Click **+ Variable group**.
3. Enter name `dev-variables`.
4. Add variables.

| Variable | Value |
|---|---|
| `appName` | cloudnautic |
| `environmentName` | development |
| `location` | centralindia |

5. Click **Save**.
6. Open **Pipeline permissions**.
7. Authorize the required pipeline.

### YAML Code

```yaml
trigger:
  - main

variables:
  - group: dev-variables

pool:
  vmImage: ubuntu-latest

steps:
  - script: |
      echo "$(appName)"
      echo "$(environmentName)"
      echo "$(location)"
    displayName: Variable Group Demo
```

---

# 8. Pipeline Templates

Templates help reuse common pipeline code across multiple pipelines.

```mermaid
flowchart TD
    A[azure-pipelines.yml] --> B[build.yml]
    A --> C[test.yml]
    A --> D[deploy.yml]
    B --> E[Build Commands]
    C --> F[Test Commands]
    D --> G[Deployment Commands]
```

## Repository Structure

```text
azure-pipeline-project/
├── azure-pipelines.yml
└── templates/
    ├── build.yml
    ├── test.yml
    └── deploy.yml
```

## Step 1 – Build Template

**File – `templates/build.yml`**

```yaml
parameters:
  - name: appName
    type: string

steps:
  - script: |
      echo "Building $APP_NAME"
      echo "Build Completed"
    env:
      APP_NAME: ${{ parameters.appName }}
    displayName: Build Application
```

## Step 2 – Test Template

**File – `templates/test.yml`**

```yaml
steps:
  - script: |
      echo "Executing Tests"
      echo "Testing Completed"
    displayName: Test Application
```

## Step 3 – Deployment Template

**File – `templates/deploy.yml`**

```yaml
parameters:
  - name: environment
    type: string
    default: dev

steps:
  - script: |
      echo "Deploying to $TARGET_ENV"
      echo "Deployment Completed"
    env:
      TARGET_ENV: ${{ parameters.environment }}
    displayName: Simulate Deployment
```

## Step 4 – Main Pipeline

**File – `azure-pipelines.yml`**

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

stages:
  - stage: Build
    jobs:
      - job: BuildJob
        steps:
          - template: templates/build.yml
            parameters:
              appName: cloudnautic

  - stage: Test
    dependsOn: Build
    jobs:
      - job: TestJob
        steps:
          - template: templates/test.yml

  - stage: Deploy
    dependsOn: Test
    jobs:
      - job: DeployJob
        steps:
          - template: templates/deploy.yml
            parameters:
              environment: dev
```

## Types of Templates

| Template | Purpose |
|---|---|
| Step Template | Reuse individual steps |
| Job Template | Reuse complete jobs |
| Stage Template | Reuse complete stages |
| Variable Template | Reuse configuration |
| Extends Template | Enforce pipeline structure and governance |

---

# 9. Pipeline Security

## Security Architecture

```mermaid
flowchart TD
    A[Azure DevOps Pipeline] --> B[Service Connection]
    B --> C[Workload Identity Federation]
    C --> D[Microsoft Entra ID]
    D --> E[Azure RBAC]
    E --> F[Azure Resources]
    A --> G[Azure Key Vault]
    A --> H[Environment Approvals]
```

## 9.1 Secret Variables

### Steps

1. Open **Pipelines → Select Pipeline → Edit**.
2. Click **Variables**.
3. Click **New variable**.
4. Enter variable name `DB_PASSWORD`.
5. Enter the secret value.
6. Enable **Keep this value secret**.
7. Save.

### YAML Code

```yaml
trigger: none

pool:
  vmImage: ubuntu-latest

steps:
  - bash: |
      if [ -z "$DB_PASSWORD" ]; then
        echo "Password missing"
        exit 1
      fi

      echo "Secret configured successfully"
    env:
      DB_PASSWORD: $(DB_PASSWORD)
    displayName: Validate Secret
```

**Never print passwords, tokens or access keys in pipeline logs.**

## 9.2 Azure Service Connection

A service connection allows Azure DevOps to authenticate with Azure resources.

### Steps

1. Open **Project Settings**.
2. Select **Service connections**.
3. Click **New service connection**.
4. Select **Azure Resource Manager**.
5. Choose **Workload identity federation**.
6. Select the appropriate identity creation option.
7. Select subscription and resource group.
8. Enter name `azure-service-connection`.
9. Save.
10. Authorize only the required pipelines.

### Test Service Connection

```yaml
trigger: none

pool:
  vmImage: ubuntu-latest

steps:
  - task: AzureCLI@2
    displayName: Verify Azure Connection
    inputs:
      azureSubscription: azure-service-connection
      scriptType: bash
      scriptLocation: inlineScript
      inlineScript: |
        az account show --output table
        az group list --output table
```

## 9.3 Azure Key Vault Integration

Grant the service connection identity permission to retrieve the required secrets, such as **Key Vault Secrets User** for an RBAC-enabled vault.

```yaml
trigger: none

pool:
  vmImage: ubuntu-latest

steps:
  - task: AzureKeyVault@2
    inputs:
      azureSubscription: azure-service-connection
      KeyVaultName: your-key-vault-name
      SecretsFilter: 'DBPassword'
      RunAsPreJob: false

  - bash: |
      test -n "$DB_PASSWORD"
      echo "Secret retrieved successfully"
    env:
      DB_PASSWORD: $(DBPassword)
    displayName: Validate Key Vault Secret
```

## 9.4 Environment Approvals

1. Navigate to **Pipelines → Environments**.
2. Click **New environment**.
3. Enter `production`.
4. Select **None** under resources.
5. Click **Create**.
6. Select **⋯ → Approvals and checks**.
7. Add **Approvals**.
8. Select approvers.
9. Disable self-approval where appropriate.
10. Save.

Approval checks are configured on the protected environment outside the YAML file. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/approvals?tabs=check-pass\&view=azure-devops\&utm_source=chatgpt.com)

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

stages:
  - stage: Production
    jobs:
      - deployment: DeployProduction
        environment: production
        strategy:
          runOnce:
            deploy:
              steps:
                - script: echo "Production deployment approved"
```

## Security Best Practices

| Practice | Recommendation |
|---|---|
| Passwords | Azure Key Vault |
| Authentication | Workload identity federation |
| Authorization | Least privilege RBAC |
| Repository | Branch policies |
| Production | Manual approvals |
| Tokens | Short-lived and narrowly scoped |
| Agents | Isolate sensitive workloads |
| Service connections | Restrict pipeline permissions |
| Code scanning | SonarQube or equivalent |
| Container scanning | Trivy or equivalent |

---

# 10. End-to-End CI/CD Mini Project

## Deploy a Static Website to Azure Blob Storage

### Architecture

```mermaid
flowchart TD
    A[Developer] --> B[Azure Repos]
    B --> C[CI Trigger]
    C --> D[Build Stage]
    D --> E[HTML Validation]
    E --> F[Publish Pipeline Artifact]
    F --> G[Production Approval]
    G --> H[Azure CLI Deployment]
    H --> I[Azure Storage $web Container]
    I --> J[Public Website]
    K[Service Connection] --> H
```

## Step 1 – Create Azure Resources

```bash
az login
```

```bash
az account show --output table
```

```bash
RG="rg-pipeline-lab"
LOCATION="centralindia"
STORAGE="atulweb$(date +%s)"
```

```bash
az group create \
  --name "$RG" \
  --location "$LOCATION"
```

```bash
az storage account create \
  --name "$STORAGE" \
  --resource-group "$RG" \
  --location "$LOCATION" \
  --sku Standard_LRS \
  --kind StorageV2
```

## Step 2 – Enable Static Website

```bash
az storage blob service-properties update \
  --account-name "$STORAGE" \
  --static-website \
  --index-document index.html \
  --404-document error.html \
  --auth-mode login
```

The signed-in identity needs permission to configure Blob service properties.

```bash
echo "$STORAGE"
```

Save the generated storage account name for the pipeline.

Azure Storage creates a `$web` container for static website content. [Microsoft Learn](https://learn.microsoft.com/azure/storage/blobs/storage-blob-static-website?utm_source=chatgpt.com)

## Step 3 – Configure Permissions

Create the service connection described in Section 9.

Navigate to **Storage Account → Access Control (IAM) → Add role assignment**.

| Setting | Value |
|---|---|
| Role | Storage Blob Data Contributor |
| Member | Service connection identity |
| Scope | Storage account or `$web` container |

## Step 4 – Create Application

```text
azure-pipeline-project/
├── app/
│   ├── index.html
│   └── error.html
└── azure-pipelines.yml
```

**File – `app/index.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Cloudnautic</title>
    <style>
        body {
            background: #0f172a;
            color: white;
            text-align: center;
            font-family: Arial;
            padding-top: 150px;
        }

        h1 {
            color: #38bdf8;
        }
    </style>
</head>
<body>
    <h1>Welcome to Cloudnautic</h1>
    <h2>Azure DevOps CI/CD Pipeline</h2>
    <p>Deployment Successful</p>
    <p>Instructor: Atul Kamble</p>
</body>
</html>
```

**File – `app/error.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>404 Error</title>
</head>
<body>
    <h1>404 - Page Not Found</h1>
    <a href="/">Go Home</a>
</body>
</html>
```

## Step 5 – Complete CI/CD Pipeline

**File – `azure-pipelines.yml`**

Replace `yourstorageaccount` with the generated storage account name.

```yaml
trigger:
  branches:
    include:
      - main

pool:
  vmImage: ubuntu-latest

variables:
  storageAccount: yourstorageaccount
  artifactName: website

stages:

  # Stage 1 - Build

  - stage: Build
    displayName: Build Website

    jobs:
      - job: BuildJob
        displayName: Build Application

        steps:
          - checkout: self

          - bash: |
              set -e

              echo "Building Website"

              mkdir -p "$(Build.ArtifactStagingDirectory)/site"

              cp -R app/. "$(Build.ArtifactStagingDirectory)/site/"

              ls -la "$(Build.ArtifactStagingDirectory)/site"
            displayName: Prepare Website Files

          - publish: $(Build.ArtifactStagingDirectory)/site
            artifact: $(artifactName)
            displayName: Publish Website Artifact

  # Stage 2 - Test

  - stage: Test
    displayName: Test Website
    dependsOn: Build

    jobs:
      - job: TestJob

        steps:
          - checkout: none

          - download: current
            artifact: $(artifactName)

          - bash: |
              set -euo pipefail

              cd "$(Pipeline.Workspace)/$(artifactName)"

              test -s index.html
              test -s error.html

              grep -qi "<html" index.html
              grep -qi "Cloudnautic" index.html

              echo "All Website Tests Passed"
            displayName: Validate HTML Files

  # Stage 3 - Deploy

  - stage: Deploy
    displayName: Deploy to Azure
    dependsOn: Test

    condition: |
      and(
        succeeded(),
        eq(variables['Build.SourceBranch'], 'refs/heads/main')
      )

    jobs:
      - deployment: DeployWebsite
        displayName: Deploy Static Website

        environment: production

        strategy:
          runOnce:
            deploy:
              steps:
                - download: current
                  artifact: $(artifactName)

                - task: AzureCLI@2
                  displayName: Upload Website to Azure Storage

                  inputs:
                    azureSubscription: azure-service-connection
                    scriptType: bash
                    scriptLocation: inlineScript

                    inlineScript: |
                      set -euo pipefail

                      az storage blob upload-batch \
                        --account-name "$(storageAccount)" \
                        --destination '$web' \
                        --source "$(Pipeline.Workspace)/$(artifactName)" \
                        --auth-mode login \
                        --overwrite true

                      echo "Website Deployment Successful"
```

## Step 6 – Push Code

```bash
git init

git branch -M main

git add .

git commit -m "Initial Azure DevOps CI/CD pipeline"
```

```bash
git remote add origin \
  https://dev.azure.com/YourOrganization/azure-pipeline-project/_git/azure-pipeline-project
```

```bash
git push -u origin main
```

Use an empty remote repository for these initialization commands.

## Step 7 – Run Pipeline

1. Create the pipeline using the existing YAML file.
2. Authorize the service connection.
3. Create the `production` environment.
4. Configure production approvals.
5. Run the pipeline.
6. Verify Build and Test stages.
7. Approve the deployment.
8. Verify the Deploy stage.

### Expected Output

| Stage | Job | Expected Status |
|---|---|---|
| Build | BuildJob | ✅ Successful |
| Test | TestJob | ✅ Successful |
| Deploy | Production Approval | ⏳ Waiting |
| Deploy | DeployWebsite | ✅ Successful after approval |

## Step 8 – Access Website

```bash
az storage account show \
  --name "$STORAGE" \
  --resource-group "$RG" \
  --query primaryEndpoints.web \
  --output tsv
```

Open the returned URL in your browser.

## Step 9 – Test Continuous Integration

Modify `app/index.html`.

```bash
git add .

git commit -m "Updated website version 2"

git push origin main
```

The pipeline should automatically start a new execution.

## Step 10 – Resource Cleanup

After completing the lab, delete the dedicated lab resource group if it contains no required resources.

```bash
az group delete \
  --name rg-pipeline-lab \
  --yes \
  --no-wait
```

---

# 11. Important Pipeline Conditions

| Condition | Description |
|---|---|
| `succeeded()` | Run after successful dependencies |
| `failed()` | Run after failure |
| `always()` | Run regardless of previous result, including cancellation where possible |
| `succeededOrFailed()` | Run after success or failure |
| `eq()` | Equal comparison |
| `ne()` | Not equal comparison |
| `and()` | All conditions must be true |
| `or()` | At least one condition must be true |

### Example

```yaml
steps:
  - script: echo "Building Application"
    displayName: Build

  - script: echo "Build Successful"
    condition: succeeded()

  - script: echo "Build Failed"
    condition: failed()

  - script: echo "Cleanup Completed"
    condition: always()
```

---

# 12. Important Azure Pipeline Tasks

| Task | Purpose |
|---|---|
| `AzureCLI@2` | Execute Azure CLI commands |
| `AzureKeyVault@2` | Retrieve secrets |
| `Docker@2` | Build and push Docker images |
| `Maven@4` | Build Java Maven applications |
| `UsePythonVersion@0` | Configure Python |
| `NodeTool@0` | Configure Node.js |
| `Bash@3` | Execute Bash scripts |
| `PowerShell@2` | Execute PowerShell scripts |
| `CopyFiles@2` | Copy files |
| `ArchiveFiles@2` | Create archive files |
| `PublishPipelineArtifact@1` | Publish artifacts |
| `DownloadPipelineArtifact@2` | Download artifacts |
| `KubernetesManifest@1` | Deploy Kubernetes manifests |
| `AzureWebApp@1` | Deploy Azure App Service |
| `ManualValidation@1` | Manual validation in an agentless job |

---

# 13. Practice Assignments

| Lab | Assignment | Difficulty |
|---|---|---|
| 1 | Create Hello World pipeline | Beginner |
| 2 | Execute Linux commands | Beginner |
| 3 | Create Build, Test and Deploy stages | Beginner |
| 4 | Configure CI and PR triggers | Beginner |
| 5 | Configure self-hosted Ubuntu agent | Intermediate |
| 6 | Configure variables and parameters | Intermediate |
| 7 | Create reusable YAML templates | Intermediate |
| 8 | Publish and download artifacts | Intermediate |
| 9 | Integrate Azure Key Vault | Intermediate |
| 10 | Deploy static website to Azure Storage | Intermediate |
| 11 | Build Java application using Maven | Intermediate |
| 12 | Build Docker image and push to ACR | Advanced |
| 13 | Deploy application to AKS | Advanced |
| 14 | Provision Azure infrastructure using Terraform | Advanced |
| 15 | Configure production approvals and multi-environment deployment | Advanced |

---

# 14. Points to Remember

- Default pipeline filename is `azure-pipelines.yml`.
- YAML is indentation-sensitive.
- Use spaces instead of tabs.
- Pipeline hierarchy is **Pipeline → Stage → Job → Step**.
- `trigger: none` disables YAML CI triggers.
- `checkout: self` downloads the current repository.
- `$(variable)` accesses macro variables.
- `${{ parameters.name }}` accesses parameters.
- `$[expression]` evaluates runtime expressions.
- Artifacts transfer files between jobs and stages.
- Templates reduce duplicate pipeline code.
- Service connections authenticate pipelines with external services.
- Azure Key Vault securely stores secrets.
- Environment approvals protect production deployments.
- Build once and deploy the same tested artifact across environments.

**Lab verification:** The examples target Azure DevOps Services. The final deployment requires your Azure resources, permissions and service connection. It has not been executed against your Azure subscription.
