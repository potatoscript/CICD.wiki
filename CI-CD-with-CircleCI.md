# **CI/CD with CircleCI: Basics 🚀**  

---

## 🎯 **Introduction: What is CircleCI?**  

**CircleCI** is a popular Continuous Integration and Continuous Deployment (**CI/CD**) platform that automates the software development lifecycle. It allows developers to build, test, and deploy applications automatically when changes are pushed to a version control system like **GitHub**, **GitLab**, or **Bitbucket**.  

✅ **Why Choose CircleCI?**  
- ⚡ **Fast and Scalable:** Automatically builds and tests code on powerful cloud servers.  
- 🔥 **Flexible Configuration:** Supports Docker, machine, and executor-based pipelines.  
- 📚 **Easy to Set Up:** Integrates seamlessly with GitHub, GitLab, and Bitbucket.  
- 🛡️ **Secure Pipelines:** Supports environment variables and encrypted secrets.  

---

## 📚 **Chapter 1: Understanding CI/CD in CircleCI**  

---

### ✅ **1. What is Continuous Integration (CI) with CircleCI?**

**Continuous Integration (CI)** is the practice of frequently merging code changes into a shared repository and automatically building and testing the application.  

🔹 **How CircleCI Handles CI:**  
- **Monitors Repositories:** Detects changes in code pushed to GitHub, GitLab, or Bitbucket.  
- **Triggers Pipelines:** Automatically starts a build and test pipeline after each commit.  
- **Runs Tests:** Validates application functionality using unit, integration, and functional tests.  

---

### 🔥 **2. What is Continuous Deployment/Delivery (CD) with CircleCI?**

**Continuous Deployment (CD)** ensures that successfully built and tested applications are automatically deployed to production or staging environments.  

🔹 **How CircleCI Handles CD:**  
- **Deployment Automation:** Automatically deploys code after successful tests.  
- **Multi-Environment Support:** Deploys to different environments like staging, production, and Kubernetes.  
- **Rollback and Version Control:** Easily revert to the previous version in case of deployment failures.  

---

## 🛠️ **Chapter 2: Getting Started with CircleCI Basics**  

---

### 🎯 **Step 1: Create a CircleCI Account**  

1. Visit [CircleCI](https://circleci.com/) and click **Sign Up.**  
2. Select a version control platform:  
   - 🐙 **GitHub**  
   - 🧩 **GitLab**  
   - 🔵 **Bitbucket**  
3. Authorize CircleCI to access your repositories.  
4. Choose your organization or create a new one.  

---

### 🔥 **Step 2: Connect Your Repository**

1. Go to the **CircleCI Dashboard.**  
2. Click **Set Up Project.**  
3. Select your repository from the list.  
4. Click **Set Up Manually** to configure the pipeline manually.  

---

### ⚡ **Step 3: Create `.circleci/config.yml` File**

1. Open your project directory.  
2. Create a `.circleci` directory:  

```bash
mkdir .circleci
```

3. Create a `config.yml` file inside `.circleci`:  

```bash
touch .circleci/config.yml
```

---

### 📚 **Step 4: Define a Basic Pipeline in `.circleci/config.yml`**

Add the following configuration to define a basic CI/CD pipeline:  

```yaml
version: 2.1  # CircleCI configuration version

jobs:
  build:
    docker:
      - image: circleci/node:14  # Use a Node.js Docker image
    steps:
      - checkout  # Clone the repository
      - run:
          name: Install Dependencies
          command: npm install
      - run:
          name: Run Tests
          command: npm test

workflows:
  version: 2
  build_and_test:
    jobs:
      - build
```

---

### ✅ **Explanation of Basic CircleCI Configuration**

| **Section**   | **Description**                                                                 |
|---------------|---------------------------------------------------------------------------------|
| `version`     | Defines the CircleCI configuration version.                                     |
| `jobs`        | Contains individual tasks to run, such as build, test, or deploy.               |
| `docker`      | Specifies the Docker image used for running the job.                            |
| `steps`       | Contains a series of steps, such as `checkout` and `run` commands.               |
| `workflows`   | Defines the order of jobs and how they are connected.                            |
| `build_and_test` | Workflow name that triggers the `build` job.                                |

---

## 📄 **Chapter 3: Basic CI Pipeline with CircleCI**

---

### ✅ **1. Building Applications with CircleCI**

Add a `build` job to install dependencies and compile the application.  

```yaml
jobs:
  build:
    docker:
      - image: circleci/node:14
    steps:
      - checkout
      - run:
          name: Install Dependencies
          command: npm install
      - run:
          name: Build Application
          command: npm run build
```

---

### 🔥 **2. Running Tests with CircleCI**

Add a `test` job to run unit and integration tests.  

```yaml
jobs:
  test:
    docker:
      - image: circleci/node:14
    steps:
      - checkout
      - run:
          name: Run Unit Tests
          command: npm test
```

---

### 🚀 **3. Combining Build and Test in One Workflow**

Connect `build` and `test` jobs using workflows.  

```yaml
workflows:
  version: 2
  build_and_test:
    jobs:
      - build
      - test:
          requires:
            - build
```

---

## 🛠️ **Chapter 4: CI/CD Workflow Basics in CircleCI**

---

### ✅ **1. Basic Workflow Definition**

A **workflow** is used to connect different jobs and define the order in which they run.  

```yaml
workflows:
  version: 2
  build_and_test:
    jobs:
      - build
      - test:
          requires:
            - build
```

---

### 🔥 **2. Parallel Jobs in CircleCI**

Run jobs in parallel to speed up your pipeline.  

```yaml
workflows:
  version: 2
  build_and_test:
    jobs:
      - build
      - lint:
          requires:
            - build
      - test:
          requires:
            - build
```

---

### 📚 **3. Deploying Applications in CircleCI**

Define a `deploy` job to release the application to a staging or production environment.  

```yaml
jobs:
  deploy:
    docker:
      - image: circleci/node:14
    steps:
      - checkout
      - run:
          name: Deploy to Staging
          command: ./deploy-api.sh
```

Add the `deploy` job to your workflow:  

```yaml
workflows:
  version: 2
  build_test_deploy:
    jobs:
      - build
      - test:
          requires:
            - build
      - deploy:
          requires:
            - test
```

---

## 🔥 **Chapter 5: Understanding Executors in CircleCI**

---

### ✅ **1. Types of Executors in CircleCI**

CircleCI supports multiple executors that define the environment where jobs run:  

| **Executor**    | **Description**                                                                 |
|-----------------|---------------------------------------------------------------------------------|
| `docker`        | Runs jobs in Docker containers.                                                 |
| `machine`       | Runs jobs in a full VM with complete OS capabilities.                          |
| `macos`         | Runs jobs in a macOS environment.                                               |
| `windows`       | Runs jobs in a Windows environment.                                             |

---

### 📚 **2. Using Docker Executor**

```yaml
jobs:
  build:
    docker:
      - image: circleci/python:3.9
    steps:
      - checkout
      - run:
          name: Install Dependencies
          command: pip install -r requirements.txt
```

---

### 🔥 **3. Using Machine Executor**

```yaml
jobs:
  build:
    machine:
      image: ubuntu-2004:202111-01
    steps:
      - checkout
      - run:
          name: Build Application
          command: ./build-app.sh
```

---

## 📄 **Chapter 6: Adding Caching and Artifacts in CircleCI**

---

### ✅ **1. Using Cache to Speed Up Builds**

Cache dependencies to avoid re-installing them on each build.  

```yaml
steps:
  - restore_cache:
      keys:
        - v1-dependencies-{{ checksum "package.json" }}
  - run:
      name: Install Dependencies
      command: npm install
  - save_cache:
      key: v1-dependencies-{{ checksum "package.json" }}
      paths:
        - node_modules
```

---

### 🔥 **2. Storing Build Artifacts**

Preserve build files for later use or debugging.  

```yaml
steps:
  - run:
      name: Build Application
      command: npm run build
  - store_artifacts:
      path: dist
      destination: my-app
```

---

## 🚀 **Chapter 7: Securing Pipelines in CircleCI**

---

### ✅ **1. Using Environment Variables**

Store secrets securely in CircleCI.  

1. Go to **Project Settings.**  
2. Select **Environment Variables.**  
3. Add sensitive values such as API keys or credentials.  

---

### 🔥 **2. Enabling Contexts for Security**

Use **contexts** to group and manage sensitive variables securely.  

1. Go to **Organization Settings > Contexts.**  
2. Create a new context and assign variables to it.  
3. Add the context to your workflows.  

```yaml
workflows:
  version: 2
  build_and_deploy:
    jobs:
      - build
      - deploy:
          context: my-secure-context
          requires:
            - build
```

---

## 🏆 **Chapter 8: Best Practices for CI/CD with CircleCI**

---

✅ **Use Parallelism to Speed Up Pipelines:** Run tests and builds concurrently.  
✅ **Optimize Docker Layers:** Minimize Docker image size to reduce build times.  
✅ **Automate Rollbacks for Safety:** Revert to the previous version in case of failure.  
✅ **Monitor Pipeline Performance:** Analyze build times and optimize workflows.  

