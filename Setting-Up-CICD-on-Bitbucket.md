# **Setting Up CI/CD on Bitbucket** 🚀

---

## 🧩 **Introduction: Why Use Bitbucket for CI/CD?** 🌍

Bitbucket is a powerful Git-based platform that not only helps you manage your source code but also offers a built-in **CI/CD system** called **Bitbucket Pipelines**. With Bitbucket Pipelines, you can automate your workflows, including:

✅ **Running tests** to validate your code.  
✅ **Building** your application.  
✅ **Deploying** it automatically to staging or production environments.  

In this section, we’ll cover how to set up **Bitbucket Pipelines** for your projects and automate the entire CI/CD process from start to finish.

---

## 🔑 **Chapter 1: Key Concepts of Bitbucket Pipelines** 🛠️

### 💡 **What are Bitbucket Pipelines?**

Bitbucket Pipelines is a **continuous integration and delivery (CI/CD)** service that automates building, testing, and deploying your code. It allows you to create a CI/CD pipeline by defining workflows in a configuration file called `bitbucket-pipelines.yml`.

### 📦 **Main Components of Bitbucket Pipelines**

1. **Pipeline**: A pipeline is a collection of **steps** that define how your code is built, tested, and deployed.

2. **Steps**: Each step is a set of commands executed in a Docker container. Steps can be run sequentially or in parallel.

3. **Stages**: Stages group multiple steps together to create a logical workflow.

4. **Bitbucket Runner**: Bitbucket can execute pipelines using its cloud runners or self-hosted runners.

---

## 🔥 **Chapter 2: Enabling Bitbucket Pipelines** 🚀

### **Step 1: Create a New Project or Repository**

1. Go to [Bitbucket](https://bitbucket.org/).
2. Log in or create an account.
3. Click **Create repository** or select an existing repository where you want to set up CI/CD.
4. Name your repository and initialize it with a **README** if necessary.

---

### **Step 2: Enable Pipelines in Your Repository**

1. Open your repository.
2. Go to **Repository Settings**.
3. Click on **Pipelines** in the left-hand menu.
4. Click **Enable Pipelines** to activate the feature.

Once pipelines are enabled, you’re ready to create your first pipeline!

---

## 📄 **Chapter 3: Creating `bitbucket-pipelines.yml` File** 📑

The heart of Bitbucket Pipelines is the `bitbucket-pipelines.yml` file. This file defines all the steps, actions, and configurations for your CI/CD pipeline.

### 📚 **Basic `bitbucket-pipelines.yml` Example**

Here’s a basic example of a pipeline:

```yaml
image: node:14

pipelines:
  default:
    - step:
        name: Build and Test
        caches:
          - node
        script:
          - echo "Installing dependencies..."
          - npm install
          - echo "Running tests..."
          - npm test
    - step:
        name: Deploy to Staging
        deployment: staging
        script:
          - echo "Deploying to Staging..."
          - ./deploy-staging.sh
    - step:
        name: Deploy to Production
        deployment: production
        trigger: manual
        script:
          - echo "Deploying to Production..."
          - ./deploy-production.sh
```

### 🔎 **Explanation of the Sections**

- **`image`**: Defines the Docker image to use during the pipeline. Here, we’re using the `node:14` Docker image.
- **`pipelines`**: Contains different pipeline configurations.
- **`default`**: Specifies the steps to run when any branch is pushed.
- **`step`**: Defines the actions to perform (e.g., running tests, deploying to environments).
- **`deployment`**: Specifies the environment (`staging` or `production`).
- **`trigger: manual`**: This step will only run if triggered manually.

---

## 🔥 **Chapter 4: Setting Up Build and Test Jobs** 🧪

### **Step 1: Define Build and Test Jobs**

In a typical project, you’ll want to:
✅ **Install dependencies**  
✅ **Run tests**  
✅ **Build your application**  

Here’s how to define a build and test job in your pipeline:

```yaml
pipelines:
  default:
    - step:
        name: Build and Test
        caches:
          - node
        script:
          - echo "Installing dependencies..."
          - npm install
          - echo "Running tests..."
          - npm test
          - echo "Building the app..."
          - npm run build
```

### 📚 **Explanation:**

- **`step`**: Defines an individual task (e.g., build, test).
- **`caches`**: Caches dependencies between pipeline runs to improve speed.
- **`script`**: List of commands that will be executed inside the Docker container.

---

## 🏗️ **Chapter 5: Adding Deployment to Staging and Production** 🚀

### **Step 1: Create Deployment Scripts**

To deploy your app, create the following shell scripts in your project:

- **`deploy-staging.sh`**
```bash
#!/bin/bash
echo "Deploying to staging environment..."
# Add your deployment logic here
scp -r ./dist/* user@staging-server:/var/www/html/
```

- **`deploy-production.sh`**
```bash
#!/bin/bash
echo "Deploying to production environment..."
# Add your deployment logic here
scp -r ./dist/* user@production-server:/var/www/html/
```

### **Step 2: Define Deployment Steps in `bitbucket-pipelines.yml`**

Add deployment steps to your pipeline:

```yaml
pipelines:
  default:
    - step:
        name: Build and Test
        caches:
          - node
        script:
          - npm install
          - npm test
          - npm run build
    - step:
        name: Deploy to Staging
        deployment: staging
        script:
          - ./deploy-staging.sh
    - step:
        name: Deploy to Production
        deployment: production
        trigger: manual
        script:
          - ./deploy-production.sh
```

---

## 🔐 **Chapter 6: Managing Secrets and Environment Variables** 🔑

### **Step 1: Add Secrets in Bitbucket**

To securely manage API keys and other credentials:
1. Go to your **Bitbucket Repository**.
2. Click **Repository Settings**.
3. Select **Pipelines** from the left menu.
4. Click on **Repository Variables**.
5. Add variables such as:
   - `PROD_API_KEY`
   - `STAGING_API_KEY`

### **Step 2: Use Secrets in Your Pipeline**

Modify your deployment script to use these variables:

```bash
#!/bin/bash
echo "Deploying using API key: $PROD_API_KEY"
```

In the `bitbucket-pipelines.yml` file:

```yaml
script:
  - ./deploy-production.sh --api-key $PROD_API_KEY
```

---

## ⚡ **Chapter 7: Adding Branch-Based Workflows** 🌳

You can customize your pipelines based on branches to ensure that changes pushed to the `main` branch deploy to production while changes to other branches deploy to a test environment.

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
            - ./deploy-production.sh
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

## 📈 **Chapter 8: Advanced Bitbucket Pipelines Configuration** 🎯

### **Step 1: Parallel Steps for Faster Builds**

You can run steps **in parallel** to speed up your pipeline:

```yaml
pipelines:
  default:
    - parallel:
        - step:
            name: Lint
            script:
              - npm run lint
        - step:
            name: Run Unit Tests
            script:
              - npm test
```

### **Step 2: Conditional Steps**

Run specific jobs only under certain conditions using `condition`:

```yaml
- step:
    name: Deploy Production
    deployment: production
    trigger: manual
    condition:
      changesets:
        includePaths:
          - src/
```

---

## 🧩 **Chapter 9: Full Bitbucket Pipeline Configuration Example**

Here’s a full configuration example that includes building, testing, and deploying your application to both staging and production environments:

```yaml
image: node:14

pipelines:
  default:
    - step:
        name: Build and Test
        caches:
          - node
        script:
          - echo "Installing dependencies..."
          - npm install
          - echo "Running tests..."
          - npm test
          - echo "Building the app..."
          - npm run build
    - step:
        name: Deploy to Staging
        deployment: staging
        script:
          - echo "Deploying to Staging..."
          - ./deploy-staging.sh
    - step:
        name: Deploy to Production
        deployment: production
        trigger: manual
        script:
          - echo "Deploying to Production..."
          - ./deploy-production.sh
  branches:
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

