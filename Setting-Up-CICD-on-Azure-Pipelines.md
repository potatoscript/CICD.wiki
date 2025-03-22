# **Setting Up CI/CD on Azure Pipelines 🚀**  

---

## 🧩 **Introduction: What is Azure Pipelines?** 🎯  

**Azure Pipelines** is a **CI/CD (Continuous Integration and Continuous Deployment)** service offered by Microsoft Azure that automates the process of building, testing, and deploying applications. It supports various platforms, languages, and deployment targets, making it a powerful tool for automating application delivery.  

---

### 🎯 **Why Use Azure Pipelines?**

✅ **Multi-platform Support:** Works with Windows, Linux, and macOS.  
✅ **Flexible Deployment:** Deploy to Azure, AWS, GCP, Kubernetes, and more.  
✅ **Integration with GitHub, Bitbucket, and Azure Repos:** Supports seamless code integration.  
✅ **Built-in Security:** Supports environment variables, secrets management, and compliance policies.  
✅ **Parallel and Distributed Builds:** Run multiple pipelines concurrently for faster results.  

---

## 📚 **Chapter 1: Understanding Key Concepts of Azure Pipelines** 🔥  

### 💡 **1. What is CI/CD in Azure Pipelines?**

- **Continuous Integration (CI):** Automatically builds and tests your code every time a change is pushed to the repository.  
- **Continuous Deployment (CD):** Deploys the application to various environments (staging, production) after successful builds and tests.  

---

### 🏗️ **2. Key Components of Azure Pipelines**  

1. **Pipeline:**  
   A series of steps and tasks to build, test, and deploy your application.  

2. **Agent:**  
   A virtual machine or container that runs the pipeline steps.  

3. **Stage:**  
   A logical boundary in the pipeline to separate build, test, and deployment tasks.  

4. **Job:**  
   A collection of steps executed by an agent.  

5. **Step:**  
   A task that executes a specific command or action.  

6. **Task:**  
   Predefined or custom scripts to perform actions such as compiling code or running tests.  

---

## 🎉 **Chapter 2: Setting Up Azure Pipelines from Scratch** 🛠️  

---

### ⚡ **Step 1: Create an Azure DevOps Account**

1. Go to [Azure DevOps](https://dev.azure.com/).  
2. Sign in with your Microsoft account or create one if needed.  
3. Click **Start Free** and create a new organization.  

---

### 🔥 **Step 2: Create a New Project**

1. Click on **New Project** in Azure DevOps.  
2. Provide a name and description for your project.  
3. Choose the version control system:
   - **Git** (default) or **TFVC** (Team Foundation Version Control).  
4. Select the visibility of the project: **Private** or **Public**.  
5. Click **Create** to finish.  

---

### 🚀 **Step 3: Create a New Repository**

1. Go to **Repos** from the left sidebar.  
2. Click **New Repository**.  
3. Name the repository (e.g., `my-app`).  
4. Choose **Git** as the version control system.  
5. Click **Create**.  

---

### 📄 **Step 4: Clone the Repository and Push Code**

```bash
# Clone your repository
git clone https://dev.azure.com/your-org-name/my-app/_git/my-app

# Navigate into the directory
cd my-app

# Add project files
echo "console.log('Hello, Azure Pipelines!');" > app.js

# Add and commit changes
git add .
git commit -m "Initial commit"

# Push code to the remote repository
git push origin main
```

---

## 📚 **Chapter 3: Creating Your First Azure Pipeline** 🎉  

---

### ✅ **Step 1: Create a New Pipeline**

1. Go to **Pipelines** in Azure DevOps.  
2. Click on **New Pipeline**.  
3. Choose where your code is stored:
   - **Azure Repos Git**  
   - **GitHub**  
   - **Bitbucket Cloud**  
4. Select the appropriate repository and continue.  

---

### ⚡ **Step 2: Select Pipeline Configuration**

- **Starter Pipeline:** A basic template to get started quickly.  
- **Existing Azure Pipelines YAML File:** Use an existing `azure-pipelines.yml` file.  
- **Configure Manually:** Manually define the pipeline.  

---

### 📝 **Step 3: Define the Azure Pipeline with `azure-pipelines.yml`**

```yaml
# azure-pipelines.yml

trigger:
  - main  # Triggers the pipeline on changes to the 'main' branch

pool:
  vmImage: 'ubuntu-latest'  # Defines the virtual machine to run the pipeline

stages:
  - stage: Build
    jobs:
      - job: Build
        steps:
          - task: NodeTool@0
            inputs:
              versionSpec: '14.x'
          - script: |
              npm install
              npm run build
            displayName: 'Build the Application'

  - stage: Test
    jobs:
      - job: Test
        steps:
          - script: |
              npm test
            displayName: 'Run Tests'

  - stage: Deploy
    jobs:
      - job: Deploy
        steps:
          - script: |
              echo "Deploying application..."
            displayName: 'Deploy to Production'
```

---

## 🎯 **Chapter 4: Understanding Azure Pipeline Structure** 📚  

---

### 📚 **1. Trigger Configuration** 🎯
Defines when the pipeline should run.

```yaml
trigger:
  branches:
    include:
      - main
      - develop
```

---

### 🏗️ **2. Pool Configuration** ⚡
Defines the type of virtual machine (VM) to run the pipeline.

```yaml
pool:
  vmImage: 'ubuntu-latest'
```

---

### 📚 **3. Stages, Jobs, and Steps** 🎉

1. **Stages:** Logical grouping of jobs.  
2. **Jobs:** Set of tasks executed sequentially or in parallel.  
3. **Steps:** Individual commands or scripts.  

```yaml
stages:
  - stage: Build
    jobs:
      - job: Build
        steps:
          - script: echo "Building the application"

  - stage: Test
    jobs:
      - job: Test
        steps:
          - script: echo "Running tests"

  - stage: Deploy
    jobs:
      - job: Deploy
        steps:
          - script: echo "Deploying to production"
```

---

## 🚀 **Chapter 5: Building, Testing, and Deploying with Azure Pipelines** 🛠️  

---

### 📝 **1. Build Stage** 🏗️

```yaml
- stage: Build
  jobs:
    - job: Build
      steps:
        - script: |
            npm install
            npm run build
          displayName: 'Build the application'
```

---

### 🧪 **2. Test Stage** 🔥

```yaml
- stage: Test
  jobs:
    - job: Test
      steps:
        - script: |
            npm test
          displayName: 'Run Tests'
```

---

### 🚀 **3. Deploy Stage** 🌐

```yaml
- stage: Deploy
  jobs:
    - job: Deploy
      steps:
        - script: |
            echo "Deploying application..."
            ./deploy.sh
          displayName: 'Deploy to Production'
```

---

## 🔐 **Chapter 6: Managing Secrets and Environment Variables** 🔑  

---

### 🔥 **Step 1: Define Pipeline Variables**

1. Go to **Pipelines > Library**.  
2. Click **+ Variable Group**.  
3. Name your variable group and add key-value pairs.  
4. Use these variables in your `azure-pipelines.yml` file.  

```yaml
variables:
  PROD_API_KEY: $(PROD_API_KEY)
```

---

### 🔐 **Step 2: Add Secrets Securely**

1. Go to **Pipelines > Library**.  
2. Select **+ Variable Group**.  
3. Check **Keep this value secret** for sensitive values.  

---

## 🌐 **Chapter 7: Deploying to Azure Web Apps** 🚀  

---

### ✅ **Step 1: Add Azure Subscription to Azure DevOps**

1. Go to **Project Settings > Service Connections**.  
2. Click **New service connection**.  
3. Select **Azure Resource Manager** and authenticate.  

---

### 📄 **Step 2: Modify Pipeline for Azure Web Apps**

```yaml
- stage: Deploy
  jobs:
    - job: Deploy
      steps:
        - task: AzureWebApp@1
          inputs:
            azureSubscription: '<Your-Service-Connection>'
            appName: '<Your-App-Name>'
            package: '$(System.DefaultWorkingDirectory)/**/*.zip'
```

---

## 📚 **Chapter 8: Branch-based CI/CD Pipelines** 🌳  

---

### 🔥 **Run Different Pipelines for Different Branches**

```yaml
trigger:
  branches:
    include:
      - main
      - develop

stages:
  - stage: Build
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - job: Build
        steps:
          - script: echo "Building for Production"
```

---

## 🎉 **Chapter 9: Best Practices for Azure Pipelines** 🏆  

---

✅ **Use Cache for Faster Builds**  
✅ **Run Tests Before Deployment**  
✅ **Use Separate Environments for Staging and Production**  
✅ **Add Security Controls for Sensitive Information**  
✅ **Monitor Pipeline Performance**  

---

## 🚀 **Chapter 10: Debugging and Troubleshooting Pipelines** 🔍  

---

### 📄 **1. Viewing Build Logs**

1. Go to **Pipelines** in Azure DevOps.  
2. Select the pipeline run that failed.  
3. Click on the failed step to view the logs.  

---

### 🚨 **2. Common Errors and Fixes**

| **Error**                 | **Solution**                                                                 |
|----------------------------|----------------------------------------------------------------------------|
| Incorrect build commands    | Check `azure-pipelines.yml` syntax.                                      |
| Authentication failure      | Verify Azure service connection credentials.                            |
| Missing dependencies         | Ensure package versions match project requirements.                     |
| Deployment failures          | Validate Azure Web App settings and environment variables.               |

