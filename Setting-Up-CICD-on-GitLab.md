# **Setting Up CI/CD on GitLab** 🚀

---

## 🧩 **Introduction: Why GitLab for CI/CD?** 🌍

GitLab is a popular tool for version control and collaborative software development. It also provides a powerful **CI/CD system** built right into its platform, making it easy to automate testing, building, and deploying your projects. Setting up CI/CD in GitLab helps teams maintain high-quality code, automate repetitive tasks, and improve deployment speed.

In this section, we will guide you through setting up a **CI/CD pipeline on GitLab** from scratch. Whether you are deploying web apps, APIs, or other types of software, GitLab CI/CD makes it easy to handle the full automation lifecycle.

---

## 🛠️ **Chapter 1: Getting Started with GitLab CI/CD** 💻

### **Step 1: Create a GitLab Repository**

If you don’t have a project on GitLab yet, start by creating one:

1. Go to [GitLab](https://gitlab.com/).
2. Click on the **New Project** button.
3. Name your project and set it to **Public** or **Private** depending on your needs.
4. Initialize your repository with a **README** file, and push your local code to GitLab if needed.

Once your project is on GitLab, you are ready to set up your CI/CD pipeline.

---

### **Step 2: Create the `.gitlab-ci.yml` File** 📄

The heart of GitLab CI/CD lies in the `.gitlab-ci.yml` file, which contains the configuration for the CI/CD pipeline. This file is where you define jobs (tasks like testing, building, and deploying), stages, and other workflow configurations.

Let’s create the `.gitlab-ci.yml` file in the root of your project repository.

```yaml
stages:
  - test
  - build
  - deploy

# Test Job
test:
  stage: test
  script:
    - echo "Running tests..."
    - npm install
    - npm test
  only:
    - main

# Build Job
build:
  stage: build
  script:
    - echo "Building the app..."
    - npm run build
  only:
    - main

# Deploy Job
deploy:
  stage: deploy
  script:
    - echo "Deploying the app..."
    - ./deploy.sh
  only:
    - main
```

#### Key Sections of `.gitlab-ci.yml`:

- **stages**: Defines the pipeline stages. In this case, **test**, **build**, and **deploy**.
- **test job**: Runs tests using `npm test`. It’s executed when changes are pushed to the `main` branch.
- **build job**: Builds the application using `npm run build`. It also runs only when changes are pushed to the `main` branch.
- **deploy job**: Deploys the app using a custom `deploy.sh` script.

---

## 🔨 **Chapter 2: Configuring CI/CD Jobs** 🔧

### **Step 1: Understanding Jobs and Scripts**

In GitLab CI/CD, **jobs** are the individual tasks that run during the pipeline process. You define jobs with a **script** (the commands to be executed), and **stages** (the order of execution).

Let’s break down a **job**:

```yaml
job_name:
  stage: stage_name
  script:
    - command_1
    - command_2
```

In the previous example:
- **`test`** is a job that runs tests.
- **`build`** is a job that compiles or packages the app.
- **`deploy`** is a job that deploys the app to your environment.

You can add more jobs based on your needs, such as **linting**, **security checks**, **database migrations**, or more.

### **Step 2: Defining Stages**

GitLab CI/CD runs jobs in stages, and each stage contains a set of jobs that will run concurrently. The jobs in each stage will run in the order they are defined. For example:

```yaml
stages:
  - test
  - build
  - deploy
```

- **`test`** runs first, checking the code for errors.
- **`build`** runs next, building the app.
- **`deploy`** runs last, deploying the app.

If any job in a stage fails, subsequent stages will not be executed.

---

## 🏗️ **Chapter 3: Setting Up Automated Testing** 🧪

### **Step 1: Add Unit Tests to Your Project**

In a typical project, you would run unit tests before building or deploying your application. For example, in a Node.js project, you could use **Jest**, **Mocha**, or another testing framework.

1. Install a testing framework (e.g., Jest):

```bash
npm install --save-dev jest
```

2. Write test cases in a folder like `/tests`.

```javascript
// test/sample.test.js
test('adds 1 + 2 to equal 3', () => {
  expect(1 + 2).toBe(3);
});
```

3. Run the tests:

```bash
npm test
```

### **Step 2: Integrate Tests in the `.gitlab-ci.yml` File**

We add a `test` job to the GitLab CI configuration to run tests on each push to the `main` branch:

```yaml
test:
  stage: test
  script:
    - npm install
    - npm test
  only:
    - main
```

### **Step 3: Run Tests Automatically in GitLab**

Once you commit your `.gitlab-ci.yml` file and push it to GitLab, the CI pipeline will automatically run and execute your test job whenever you push to the `main` branch.

---

## 🏗️ **Chapter 4: Configuring the Build Process** 🛠️

### **Step 1: Build Your Application**

After the tests pass, we need to build the application. Let’s add a **build job** in `.gitlab-ci.yml`:

```yaml
build:
  stage: build
  script:
    - npm run build
  only:
    - main
```

This job will run `npm run build` to package or bundle your application, preparing it for deployment.

---

## 🌍 **Chapter 5: Deploying the Application** 🚀

### **Step 1: Deployment Scripts**

Once the build is completed successfully, the next step is to deploy the app. For this, you can create a custom script such as `deploy.sh` that handles the deployment process.

Example `deploy.sh` script:

```bash
#!/bin/bash
echo "Deploying to the server..."
# Use rsync, scp, or a cloud API to deploy
scp -r ./dist/* user@your-server:/path/to/production
```

### **Step 2: Add the Deploy Job to `.gitlab-ci.yml`**

Now we’ll add a **deploy job** to the pipeline:

```yaml
deploy:
  stage: deploy
  script:
    - ./deploy.sh
  only:
    - main
```

The `deploy` job will run the `deploy.sh` script, transferring the built application to your **production server**.

---

## 🔐 **Chapter 6: Securing Your Deployment with Secrets** 🔑

### **Step 1: Add Secrets to GitLab CI/CD**

To securely manage sensitive data (such as API keys, tokens, and credentials), GitLab CI/CD allows you to use **CI/CD secrets**.

1. Go to **GitLab Settings** → **CI / CD**.
2. Expand the **Variables** section and add new **CI/CD secrets** (e.g., `SERVER_PASSWORD`, `API_KEY`).

You can reference these secrets in your `.gitlab-ci.yml` file as follows:

```yaml
deploy:
  stage: deploy
  script:
    - echo "Deploying using secret credentials"
    - ./deploy.sh --password $CI_SERVER_PASSWORD
```

By using **GitLab Secrets**, you can keep your credentials secure while using them in the deployment process.

---

## 🎉 **Chapter 7: Full CI/CD Pipeline Example**

```yaml
stages:
  - test
  - build
  - deploy

test:
  stage: test
  script:
    - npm install
    - npm test
  only:
    - main

build:
  stage: build
  script:
    - npm install
    - npm run build
  only:
    - main

deploy:
  stage: deploy
  script:
    - ./deploy.sh
  only:
    - main
```

---

## 🏁 **Conclusion: Your GitLab CI/CD Pipeline Is Ready!** 🎉

Congratulations! You have now successfully set up a complete CI/CD pipeline on GitLab. This pipeline:
- **Tests** your code with unit tests.
- **Builds** your application.
- **Deploys** it automatically to production.
