# 🚀 CI/CD Pipeline — Azure DevOps — Deploy ASP.NET App to Azure App Service

A complete **step-by-step beginner-friendly guide** to build a **CI + CD pipeline** using **Azure DevOps**, a **Self-Hosted Linux Agent**, and deploy an **ASP.NET (.NET 8) Web App** to **Azure App Service (Linux)**.

---

## 📌 Architecture Overview

- Azure DevOps (Repo + Pipeline)
- Self-Hosted Agent (Linux VM)
- ASP.NET Web App (.NET 8)
- Azure App Service (Linux)

---

# 🧩 PART 1 — Self-Hosted Agent Setup (Linux VM)

## 1️⃣ Create Linux VM in Azure
- Azure Portal → Virtual Machines → Create
- OS: **Ubuntu 20.04 / 22.04**
- Size: **Standard B2s**
- Authentication: Username + Password **or** SSH Key

📌 This VM will act as our **Self-Hosted Azure DevOps Agent**.

---

## 2️⃣ SSH into VM
```bash
ssh azureuser@<VM-PUBLIC-IP>
```

---

## 3️⃣ Install Required Tools
```bash
sudo apt update
sudo apt install -y curl unzip zip
```

### Install .NET 8 SDK
```bash
wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
sudo apt update
sudo apt install -y dotnet-sdk-8.0
dotnet --version
```

---

## 4️⃣ Install & Configure Azure DevOps Agent

Azure DevOps → Organization Settings → Agent Pools → New Agent (Linux)

### Example Commands:
```bash
mkdir myagent && cd myagent
wget https://vstsagentpackage.azureedge.net/agent/3.xxx.x/vsts-agent-linux-x64-3.xxx.x.tar.gz
tar zxvf vsts-agent-linux-x64-3.xxx.x.tar.gz
```

### Configure Agent:
```bash
./config.sh
```

Provide:
- Organization URL
- PAT Token
- Agent Pool Name (e.g. self-hosted-linux)
- Agent Name

### Run Agent:
```bash
./run.sh
```

✅ Agent status should be **Online**

---

# 🧩 PART 2 — ASP.NET App (Local Windows)

## 5️⃣ Create ASP.NET Web App
```bash
dotnet new webapp -n AspNetCiCdApp --framework net8.0
cd AspNetCiCdApp
dotnet run
```

---

## 6️⃣ Push Code to Azure DevOps Repo
```bash
git init
git add .
git commit -m "Initial ASP.NET app"
git branch -M main
git remote add origin https://dev.azure.com/ORG/PROJECT/_git/REPO
git push -u origin main
```

---

# 🧩 PART 3 — Azure App Service Setup

## 7️⃣ Create Azure App Service
- Azure Portal → App Services → Create
- Runtime: **.NET 8**
- OS: **Linux**
- Publish: **Code**
- Region: Same as VM (recommended)
- App Name: `aspnet-cicd-app`

---

## 8️⃣ Create Azure Service Connection
Azure DevOps → Project Settings → Service Connections

- Type: **Azure Resource Manager**
- Name: `azure-service-conn`
- Grant access permission ✅

---

# 🧩 PART 4 — CI + CD Pipeline (YAML)

## 🔥 Single Pipeline (CI + CD)

Create file: **azure-pipelines.yml**
```yaml
trigger:
- main

pool:
  name: vm   # self-hosted agent pool

variables:
  buildConfiguration: Release
  publishDir: '$(Build.ArtifactStagingDirectory)/publish'

steps:

- task: UseDotNet@2
  inputs:
    packageType: sdk
    version: 8.x
  displayName: Install .NET 8 SDK

- script: dotnet --info
  displayName: Verify .NET Installation

- script: dotnet restore AspNetCiCdApp.csproj
  displayName: Restore NuGet Packages

- script: dotnet build AspNetCiCdApp.csproj -c $(buildConfiguration) --no-restore
  displayName: Build Application

- script: |
    dotnet publish AspNetCiCdApp.csproj \
    -c $(buildConfiguration) \
    -o $(publishDir) \
    --no-build
  displayName: Publish Application

- task: ArchiveFiles@2
  inputs:
    rootFolderOrFile: '$(publishDir)'
    includeRootFolder: false
    archiveType: zip
    archiveFile: '$(Build.ArtifactStagingDirectory)/app.zip'
    replaceExistingArchive: true
  displayName: Create Deployment Package

- task: AzureWebApp@1
  inputs:
    azureSubscription: 'azure-service-conn'
    appType: webAppLinux
    appName: aspnet-cicd-app
    package: '$(Build.ArtifactStagingDirectory)/app.zip'
  displayName: Deploy to Azure App Service
```

---

# 🧩 PART 5 — Run Pipeline

## 9️⃣ Commit Pipeline
```bash
git add azure-pipelines.yml
git commit -m "CI/CD pipeline added"
git push
```

Pipeline will automatically trigger 🚀

---

# 🧩 PART 6 — Get App URL

Azure Portal → App Service → **Overview** → Default Domain

Example:
```
https://aspnet-cicd-app.azurewebsites.net
```

---

## ✅ Result
- Code pushed to Azure DevOps
- Pipeline builds on **Self-Hosted Agent**
- App deployed automatically to **Azure App Service**

---

## 👨‍💻 Author
Made with ❤️ by **The Techzeen**
