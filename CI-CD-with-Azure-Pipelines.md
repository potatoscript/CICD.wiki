# **CI/CD with Azure Pipelines: Basics 🚀**  

---

## 🧩 **Introduction: What is CI/CD with Azure Pipelines?** 🎯  

**Azure Pipelines** is part of **Azure DevOps** that helps developers automate the **build, test, and deployment** process using a continuous integration and continuous deployment (**CI/CD**) model. It connects with version control systems like **GitHub, Bitbucket, and Azure Repos** to automate the application delivery process.

---

### 🎯 **Why Use Azure Pipelines for CI/CD?**

✅ **Scalability:** Build and test applications across multiple environments and platforms.  
✅ **Multi-language Support:** Supports Python, Java, .NET, Node.js, and more.  
✅ **Seamless Deployment:** Easily deploy applications to Azure, AWS, GCP, and Kubernetes.  
✅ **Parallel Builds:** Run multiple jobs concurrently to reduce build time.  
✅ **Integration with GitHub, Bitbucket, and Azure Repos:** Enables seamless version control management.  

---

## 📚 **Chapter 1: Understanding the CI/CD Basics in Azure Pipelines** 🛠️  

---

### 📚 **1. What is CI (Continuous Integration)?**

**Continuous Integration (CI)** is the practice of automatically building and testing code whenever developers push changes to the repository. This ensures that new code doesn’t break the existing application.  

✅ **Purpose:**  
- Detect integration errors early.  
- Reduce the complexity of merging code.  

✅ **Key Features:**  
- Automatic build triggers on push and pull requests.  
- Unit and integration tests to validate code changes.  
- Builds artifacts (executable files) ready for deployment.  

---

### 🔥 **2. What is CD (Continuous Deployment/Delivery)?**

**Continuous Deployment (CD)** automates the process of deploying the application to different environments like **staging, production, or test servers** after successful builds and tests.  

✅ **Purpose:**  
- Ensure seamless delivery of new features.  
- Reduce manual intervention during releases.  

✅ **Key Features:**  
- Automated deployment to multiple environments.  
- Configuration management for consistent releases.  
- Rollback capabilities in case of errors.  

---

### 🚀 **3. How CI/CD Works in Azure Pipelines?**

✅ **Step 1:** Developers commit and push changes to the repository.  
✅ **Step 2:** Azure Pipelines automatically triggers the build.  
✅ **Step 3:** Tests are run to ensure the code is error-free.  
✅ **Step 4:** Artifacts are generated and stored for deployment.  
✅ **Step 5:** Successful builds are deployed to staging and production.  

---

## 🎉 **Chapter 2: Getting Started with Azure Pipelines** 🛠️  

---

### 🎯 **Step 1: Create an Azure DevOps Account**

1. Go to [Azure DevOps](https://dev.azure.com/).  
2. Sign in with your **Microsoft account**.  
3. Click **Start Free** to create a new organization.  
4. Choose a unique name for your organization.  

---

### 🚀 **Step 2: Create a New Project**

1. Click **New Project** in the Azure DevOps dashboard.  
2. Enter a **Project Name** and description.  
3. Select **Git** as the version control system.  
4. Choose the visibility:
   - **Public:** Accessible by everyone.  
   - **Private:** Accessible only to authorized users.  

---

### 📚 **Step 3: Create a Repository and Add Code**

1. Go to **Repos > Files**.  
2. Click **New Repository** and name it.  
3. Clone the repository to your local system:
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

# Push changes to Azure Repos
git push origin main
```

---

## ⚡ **Chapter 3: Setting Up Your First Azure Pipeline** 📝  

---

### ✅ **Step 1: Open Azure Pipelines**

1. Click on **Pipelines** from the left sidebar.  
2. Select **New Pipeline**.  
3. Choose the source of your code:
   - **Azure Repos Git**  
   - **GitHub**  
   - **Bitbucket**  

---

### 🔥 **Step 2: Choose a Pipeline Configuration**

1. **Starter Pipeline:** Basic YAML configuration.  
2. **Existing Azure Pipelines YAML File:** Use an existing `azure-pipelines.yml` file in the repository.  
3. **Configure Manually:** Create a new pipeline with full custom settings.  

---

### 📄 **Step 3: Define Your First Azure Pipeline Using `azure-pipelines.yml`**

Create a file named `azure-pipelines.yml` in the root of your repository:

```yaml
# azure-pipelines.yml

trigger:
  - main  # Trigger the pipeline on pushes to the main branch

pool:
  vmImage: 'ubuntu-latest'  # Specify the environment to run the pipeline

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
            displayName: 'Build Application'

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
              echo "Deploying to Production..."
            displayName: 'Deploy Application'
```

---

## 📚 **Chapter 4: Exploring Azure Pipeline YAML Structure** 📝  

---

### 🎯 **1. Trigger Section**

Specifies when the pipeline should run.  

```yaml
trigger:
  branches:
    include:
      - main
```

---

### 🛠️ **2. Pool Section**

Defines the type of virtual machine to run the pipeline.

```yaml
pool:
  vmImage: 'ubuntu-latest'
```

---

### 📚 **3. Stages, Jobs, and Steps**

1. **Stages:** Logical division of the pipeline.  
2. **Jobs:** Collection of steps executed by an agent.  
3. **Steps:** Individual tasks in a pipeline.  

```yaml
stages:
  - stage: Build
    jobs:
      - job: Build
        steps:
          - script: echo "Building Application"
```

---

## 🚀 **Chapter 5: Basic CI/CD Pipeline Workflow with Azure Pipelines** 🧪  

---

### ✅ **1. Build Stage: Compile and Package Code**

```yaml
- stage: Build
  jobs:
    - job: Build
      steps:
        - script: |
            echo "Installing dependencies"
            npm install
        - script: |
            echo "Building the application"
            npm run build
```

---

### 🧪 **2. Test Stage: Run Unit and Integration Tests**

```yaml
- stage: Test
  jobs:
    - job: Test
      steps:
        - script: |
            echo "Running tests"
            npm test
```

---

### 🚀 **3. Deploy Stage: Deploy to Staging/Production**

```yaml
- stage: Deploy
  jobs:
    - job: Deploy
      steps:
        - script: |
            echo "Deploying to Production"
            ./deploy.sh
```

---

## 🔐 **Chapter 6: Managing Secrets and Environment Variables** 🔑  

---

### 🎯 **1. Define Pipeline Variables**

1. Go to **Pipelines > Library**.  
2. Click **+ Variable Group**.  
3. Name your variable group and add key-value pairs.  

---

### 🔥 **2. Using Variables in Azure Pipeline**

```yaml
variables:
  NODE_ENV: production
  API_KEY: $(API_KEY)
```

---

## 📄 **Chapter 7: Running and Monitoring Your Pipeline** 👀  

---

### 🎯 **Step 1: Trigger Your Pipeline**

1. Push code to the `main` branch.  
2. Azure Pipelines automatically triggers the pipeline.  

---

### 🔥 **Step 2: View Build Logs and Pipeline Status**

1. Go to **Pipelines** in Azure DevOps.  
2. Select your pipeline and click on the latest run.  
3. Check the **Logs** tab to review build output and troubleshoot issues.  

---

## 🎉 **Chapter 8: Best Practices for CI/CD with Azure Pipelines** 🏆  

---

✅ **Use Pipeline Templates:** Break down large pipelines into smaller reusable templates.  
✅ **Run Parallel Jobs:** Speed up builds by running tasks concurrently.  
✅ **Use Secrets Securely:** Store sensitive data as environment variables.  
✅ **Cache Dependencies:** Use caching to reduce build time.  
✅ **Enable Branch Policies:** Protect branches by requiring PR builds before merging.  

---

## 🚀 **Chapter 9: Troubleshooting Common Issues** 🔍  

---

### 🚨 **1. Build Failures**

✅ **Error:** `npm: command not found`  
🔥 **Solution:** Add `NodeTool` task to install Node.js before running npm commands.  

---

### 🔐 **2. Authentication Issues**

✅ **Error:** `Authentication failed for GitHub repository`  
🔥 **Solution:** Configure a service connection with correct permissions.  

---

### 🔥 **3. Deployment Errors**

✅ **Error:** `Deployment failed due to missing permissions`  
🔥 **Solution:** Ensure that the deployment user has appropriate roles assigned in Azure.  

---

