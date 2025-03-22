# **CI/CD with Bitbucket Pipelines: Basics** 🚀

---

## 🧩 **Introduction: What is Bitbucket Pipelines?** 🛠️

**Bitbucket Pipelines** is a powerful **CI/CD (Continuous Integration and Continuous Deployment)** tool built into Bitbucket, allowing you to automate your software delivery process. It runs your builds, tests, and deployments directly in the Bitbucket environment using a configuration file called `bitbucket-pipelines.yml`.

---

### 🎯 **Why Use Bitbucket Pipelines?**

✅ **Integrated with Bitbucket:** Seamlessly connects with your repositories.  
✅ **Automated Testing & Deployment:** Ensures your application is always production-ready.  
✅ **Customizable Workflow:** Define your own stages and steps to build, test, and deploy your application.  
✅ **Secure and Scalable:** Uses Docker containers and supports environment variables for secure credential management.  

---

## 📝 **Chapter 1: Understanding Key Concepts of Bitbucket Pipelines** 📚

### 💡 **1. What is CI/CD?**
- **Continuous Integration (CI):** Automatically integrates code changes into a shared repository and tests them to ensure code quality.
- **Continuous Deployment (CD):** Automatically deploys the application to production or other environments after successful tests.

---

### 🔥 **2. Main Components of Bitbucket Pipelines**

1. **Pipelines:**  
   A series of stages and steps to build, test, and deploy your application.  
   
2. **Steps:**  
   A set of commands to execute in a Docker container. Each step runs in its own container.  

3. **Stages:**  
   Group multiple steps in a logical sequence.  

4. **Docker Image:**  
   Bitbucket uses Docker containers to execute your pipeline. You can choose different Docker images for different stages.  

5. **`bitbucket-pipelines.yml` File:**  
   This file defines the CI/CD workflow and is located in the root of your Bitbucket repository.

---

## 🎉 **Chapter 2: Enabling Bitbucket Pipelines in Your Repository** ⚙️

### 🛠️ **Step 1: Create or Open a Repository**

1. Go to [Bitbucket](https://bitbucket.org/) and log in.
2. Create a new repository or select an existing one.

---

### 🚀 **Step 2: Enable Pipelines**

1. Open your repository.
2. Click on **Repository Settings**.
3. Select **Pipelines** from the left sidebar.
4. Click **Enable Pipelines**.

Once enabled, Bitbucket will look for a `bitbucket-pipelines.yml` file in the root directory of your repository.

---

## 📄 **Chapter 3: Creating Your First Pipeline** 📝

### ⚡ **Step 1: Add `bitbucket-pipelines.yml` File**

1. Create a new file in the root of your repository called:
```
bitbucket-pipelines.yml
```
2. Add the following basic configuration:

```yaml
image: node:14

pipelines:
  default:
    - step:
        name: Build and Test
        script:
          - echo "Installing dependencies..."
          - npm install
          - echo "Running tests..."
          - npm test
```

---

### 🔎 **Explanation of the Configuration**

- **`image: node:14`** → Specifies the Docker image for the pipeline. Here, `node:14` is used.  
- **`pipelines`** → The root section that contains your pipeline definitions.  
- **`default`** → This section defines the steps to run when any branch is pushed.  
- **`step`** → A single task that runs in a Docker container.  
- **`name`** → Assigns a name to the step for easier identification.  
- **`script`** → Defines the list of commands that will be executed.  

---

## 🔧 **Chapter 4: Understanding Pipeline Structure and Workflow** 🎯

### 🎯 **Pipeline Workflow Overview**

A typical pipeline consists of the following steps:

1. **Build**  
   Compile the application and install dependencies.

2. **Test**  
   Run unit tests, integration tests, and other validation processes.

3. **Deploy**  
   Deploy the application to a staging or production environment.

---

### 🏗️ **Pipeline Stages and Steps**

A pipeline can have multiple **stages** and **steps**, executed in a defined sequence.

```yaml
pipelines:
  default:
    - step:
        name: Build
        script:
          - echo "Building the app..."
          - npm run build

    - step:
        name: Test
        script:
          - echo "Running tests..."
          - npm test

    - step:
        name: Deploy
        script:
          - echo "Deploying to production..."
          - ./deploy.sh
```

---

## 📚 **Chapter 5: Setting Up Basic CI/CD Workflow** 🚀

### ✅ **Step 1: Define Stages and Jobs**

```yaml
image: node:14

pipelines:
  default:
    - step:
        name: Build
        caches:
          - node
        script:
          - echo "Installing dependencies..."
          - npm install
          - echo "Building the app..."
          - npm run build

    - step:
        name: Test
        script:
          - echo "Running tests..."
          - npm test

    - step:
        name: Deploy
        script:
          - echo "Deploying to Production..."
          - ./deploy.sh
```

---

### 📌 **Explanation**

1. **`caches`** → Caches dependencies to speed up future pipeline runs.  
2. **`script`** → Commands that will be executed.  
3. **`npm install`** → Installs the necessary project dependencies.  
4. **`npm test`** → Runs tests.  
5. **`npm run build`** → Builds the application.  

---

### 🛠️ **Step 2: Push Code to Trigger the Pipeline**

When you push code to your Bitbucket repository, Bitbucket Pipelines automatically detects changes and runs the pipeline.

```bash
git add .
git commit -m "Added pipeline"
git push origin main
```

---

## 📈 **Chapter 6: Adding Deployment to Your Pipeline** 🚀

### ⚡ **Step 1: Add Deployment Scripts**

Create a shell script to handle deployment:

- **`deploy.sh`**
```bash
#!/bin/bash
echo "Deploying application..."
scp -r ./dist/* user@server:/var/www/html/
```

### 🚀 **Step 2: Add Deployment Step in Your Pipeline**

```yaml
pipelines:
  default:
    - step:
        name: Build
        script:
          - npm install
          - npm run build

    - step:
        name: Test
        script:
          - npm test

    - step:
        name: Deploy
        deployment: production
        script:
          - ./deploy.sh
```

---

## 🔐 **Chapter 7: Managing Environment Variables and Secrets** 🔑

### 🛡️ **Step 1: Define Environment Variables in Bitbucket**

1. Open your Bitbucket repository.
2. Go to **Repository Settings**.
3. Select **Pipelines** and click on **Repository Variables**.
4. Add variables such as:
   - `PROD_API_KEY`
   - `STAGING_API_KEY`

### 🔥 **Step 2: Use Variables in Your Pipeline**

Modify your `deploy.sh` script to use these variables:

```bash
#!/bin/bash
echo "Deploying with API key: $PROD_API_KEY"
```

Update `bitbucket-pipelines.yml`:

```yaml
script:
  - ./deploy.sh --api-key $PROD_API_KEY
```

---

## 🌳 **Chapter 8: Branch-Based Pipelines** 🌱

You can customize pipelines to run on specific branches.

```yaml
pipelines:
  branches:
    main:
      - step:
          name: Build and Test
          script:
            - npm install
            - npm test
            - npm run build
      - step:
          name: Deploy to Production
          deployment: production
          script:
            - ./deploy.sh
    develop:
      - step:
          name: Build and Test
          script:
            - npm install
            - npm test
            - npm run build
      - step:
          name: Deploy to Staging
          deployment: staging
          script:
            - ./deploy-staging.sh
```

---

## ⏩ **Chapter 9: Running Pipelines Manually** 🔥

### 🔥 **How to Manually Trigger a Pipeline**

1. Go to your repository.
2. Click on **Pipelines** from the left-hand menu.
3. Click on **Run Pipeline**.
4. Select the branch and choose the pipeline to run.

---

## 🧪 **Chapter 10: Debugging and Logs in Bitbucket Pipelines** 🔎

### 📝 **Viewing Logs**

1. Open the Bitbucket repository.
2. Click on **Pipelines** in the left menu.
3. Select the pipeline run.
4. Click on the step that failed to view detailed logs.

