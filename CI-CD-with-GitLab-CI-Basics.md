# **CI/CD with GitLab CI: Basics** 🛠️

---

## 🧑‍💻 **Introduction: What is GitLab CI?** 🌍

GitLab CI (Continuous Integration) is a robust platform that automates the process of building, testing, and deploying software. GitLab provides an integrated Continuous Integration (CI) and Continuous Deployment (CD) system, making it easier to automate your development lifecycle. With GitLab CI, you can push code changes, and GitLab will automatically trigger builds, tests, and deployments without manual intervention.

In this section, we will cover the **basic concepts of GitLab CI**, walk you through setting up your first GitLab CI pipeline, and give you practical examples to help you get started.

---

## 🔑 **Chapter 1: Key Concepts of GitLab CI/CD** 🚀

### **What is CI/CD?**

- **Continuous Integration (CI)**: This involves automatically integrating code changes into a shared repository. Every time a developer pushes code to the GitLab repository, GitLab CI runs tests to ensure that everything works properly before integrating the changes into the main branch.
- **Continuous Deployment (CD)**: After the code passes tests, CD automatically deploys the updated application to production or staging environments.

### **Main Components in GitLab CI** 📦

1. **`.gitlab-ci.yml` File**: This is the configuration file that defines how the pipeline runs, what tasks need to be completed, and when. It defines the jobs, stages, and scripts for your CI/CD pipeline.
   
2. **Pipelines**: A pipeline is a collection of stages and jobs. It defines the full CI/CD process, from code check-in to deployment.

3. **Jobs**: A job is a single task within a pipeline, such as running tests, compiling code, or deploying an application.

4. **Stages**: Stages are used to organize jobs. GitLab executes jobs in a pipeline in sequential order across different stages (e.g., test, build, deploy).

---

## 🔨 **Chapter 2: Setting Up Your First GitLab CI Pipeline** 🚀

### **Step 1: Create a New Project on GitLab** 🌐

1. Go to [GitLab](https://gitlab.com) and log in or create an account.
2. Click on **New Project** to create a repository for your code.
3. Initialize the project with a **README** and push your local code (if you have one).

Now your project is ready, and we can proceed to set up GitLab CI.

---

### **Step 2: Create the `.gitlab-ci.yml` File** 📄

The `.gitlab-ci.yml` file is the core of the CI/CD pipeline configuration. This file needs to be placed in the root directory of your GitLab project.

Here’s an example of a basic `.gitlab-ci.yml` file:

```yaml
stages:
  - build
  - test
  - deploy

# Build job
build:
  stage: build
  script:
    - echo "Building the app..."
    - npm install
    - npm run build

# Test job
test:
  stage: test
  script:
    - echo "Running tests..."
    - npm test

# Deploy job
deploy:
  stage: deploy
  script:
    - echo "Deploying the app..."
    - ./deploy.sh
  only:
    - main
```

#### Explanation:
- **stages**: Defines the pipeline stages in the order they should be executed. In this case, we have three stages: **build**, **test**, and **deploy**.
- **jobs**: Each stage has a job that defines the specific actions to take. In the example:
  - **build** installs dependencies and builds the application.
  - **test** runs tests using `npm test`.
  - **deploy** deploys the app using a script (`deploy.sh`).

---

## 🔧 **Chapter 3: Understanding Jobs, Scripts, and Stages** 🛠️

### **Jobs**

A **job** is a task within a stage. You define the commands you want GitLab to run inside a job. Here’s a basic structure for a job:

```yaml
job_name:
  script:
    - command_1
    - command_2
```

Each job can run several commands. The **script** is the list of commands GitLab will execute.

### **Stages**

In GitLab CI, stages represent the logical phases in the pipeline. A job belongs to a stage, and jobs in the same stage are run in parallel by default.

For example, in the configuration above:
- **Build** installs dependencies and compiles the app.
- **Test** runs the tests.
- **Deploy** uploads the code to the production server.

You can define your own stages and reorder them according to the project needs.

---

## 🧪 **Chapter 4: Running Jobs Automatically** 🏃‍♂️

Once your `.gitlab-ci.yml` file is committed to your GitLab repository, GitLab automatically detects the file and triggers the pipeline.

### **Step 1: Push Code to GitLab**

After pushing the code to GitLab:
1. GitLab will run your pipeline.
2. It will start with the **build** stage, then move to the **test** stage, and finally to the **deploy** stage.

### **Step 2: Viewing Pipeline Results**

To see the status of your pipeline:
1. Go to your GitLab project.
2. Click on **CI / CD** in the left menu.
3. Under **Pipelines**, you will see a list of all pipelines that have been triggered.

Each pipeline will show whether the stages and jobs passed or failed. If any job fails, the pipeline will stop, and the failure will be reported.

---

## 🔐 **Chapter 5: Configuring Job Rules** 🛠️

You can customize your jobs further by defining when they should run. For example, if you only want the deploy job to run on the `main` branch, you can configure it like this:

```yaml
deploy:
  stage: deploy
  script:
    - ./deploy.sh
  only:
    - main
```

This means that the deploy job will only run when you push to the `main` branch. GitLab allows you to add more rules for specific branches, tags, and other conditions.

---

## 🌟 **Chapter 6: Adding Build and Test to Your GitLab CI Pipeline** 🛠️

Let’s take a look at how to enhance your pipeline by adding **build and test jobs**.

### **Example for Node.js Project**:

```yaml
stages:
  - build
  - test
  - deploy

# Build job
build:
  stage: build
  script:
    - npm install
    - npm run build

# Test job
test:
  stage: test
  script:
    - npm test

# Deploy job
deploy:
  stage: deploy
  script:
    - ./deploy.sh
  only:
    - main
```

In this setup:
- **Build job** installs the dependencies and builds the app.
- **Test job** runs tests to ensure your code is working properly.
- **Deploy job** only runs when you push changes to the `main` branch.

---

## 📈 **Chapter 7: Debugging and Logs** 📝

GitLab CI provides logs for every job run. These logs can help you debug issues when a job fails.

1. If a job fails, click on the job in the **CI / CD** section.
2. Check the **job logs** to see the error message.
3. Use this information to correct your code or pipeline configuration.

Logs provide detailed output from each command in the job, making it easier to understand why the job failed.

---

## 🚀 **Chapter 8: Conclusion and Next Steps** 🎉

You have now learned how to:
1. Set up a basic CI/CD pipeline with GitLab CI.
2. Define jobs, stages, and use a `.gitlab-ci.yml` configuration file.
3. Trigger builds, tests, and deployments automatically when pushing code changes to your GitLab repository.
