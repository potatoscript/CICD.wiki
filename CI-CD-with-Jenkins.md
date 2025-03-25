# **CI/CD with Jenkins: Basics 🎯**  

---

## 🧩 **Introduction: Why CI/CD with Jenkins? 🚀**  

Jenkins is an open-source **automation server** that facilitates Continuous Integration (CI) and Continuous Deployment (CD) in software development. It automates the process of:  

✅ **Building** – Compiling and packaging code changes.  
✅ **Testing** – Running unit, integration, and performance tests.  
✅ **Deploying** – Releasing applications to staging and production environments.  

With Jenkins, developers can integrate code changes frequently, run tests automatically, and deploy applications with minimal manual effort.  

---

## 🎯 **Chapter 1: Understanding CI and CD in Jenkins**  

---

### ✅ **1. What is Continuous Integration (CI)?**

**Continuous Integration (CI)** is the process where code changes from multiple developers are merged into a shared repository multiple times a day. Jenkins automates this process by:  

- **Polling the Source Code Management (SCM) Repository:**  
  Checks for new commits and triggers a build when changes are detected.  
- **Building Code Automatically:**  
  Compiles the code and generates artifacts.  
- **Running Tests:**  
  Executes unit and integration tests to ensure the application works correctly.  

---

### 🔥 **2. What is Continuous Deployment/Delivery (CD)?**

**Continuous Deployment (CD)** involves automatically deploying successfully tested builds to production or staging environments.  

✅ **Continuous Delivery:** Deploys changes to a staging environment after successful testing but requires manual approval for production.  
✅ **Continuous Deployment:** Automatically releases changes to production without manual intervention.  

---

### 📚 **3. Key Concepts in CI/CD with Jenkins**

| Term             | Description                                                                 |
|------------------|-----------------------------------------------------------------------------|
| **Pipeline**      | Defines the stages to build, test, and deploy applications.                 |
| **Job/Build**     | A Jenkins task that performs specific operations like building or testing. |
| **Agent/Node**    | A machine where Jenkins runs build and deployment processes.                |
| **Jenkinsfile**   | A Groovy-based script that defines a Jenkins pipeline.                      |
| **Artifact**      | A compiled or packaged result of the build process.                         |

---

## 📝 **Chapter 2: Setting Up Jenkins for CI/CD** 🏗️  

---

### ✅ **Step 1: Install Jenkins**

---

### 🧩 **Option 1: Install Jenkins on Ubuntu (Linux)**  

```bash
# Update the package manager
sudo apt update

# Install Java (required for Jenkins)
sudo apt install openjdk-11-jdk -y

# Add Jenkins repository and key
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'

# Install Jenkins
sudo apt update
sudo apt install jenkins -y

# Start and enable Jenkins service
sudo systemctl start jenkins
sudo systemctl enable jenkins
```

---

### 🧩 **Option 2: Install Jenkins on Windows**  

1. Download Jenkins from [Jenkins Official Website](https://www.jenkins.io/download/).  
2. Run the installer and follow the on-screen instructions.  
3. After installation, Jenkins will be accessible at:
```
http://localhost:8080
```

---

### 🔥 **Step 2: Unlock Jenkins and Install Required Plugins**

1. Open `http://localhost:8080` in your browser.  
2. Retrieve the **administrator password**:
```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
3. Enter the password to unlock Jenkins.  
4. Choose **Install suggested plugins** to install the most common plugins.  

---

### 🚀 **Step 3: Create an Admin User**

1. Click **Create First Admin User.**  
2. Fill in the required information.  
3. Click **Save and Finish.**  

---

### 📚 **Step 4: Configure Jenkins URL**

1. Go to **Manage Jenkins > Configure System.**  
2. Set the **Jenkins URL** (e.g., `http://localhost:8080` or `http://your-server-ip:8080`).  

---

## 🛠️ **Chapter 3: Creating Your First CI/CD Pipeline in Jenkins**  

---

### 🎯 **Step 1: Create a New Pipeline Project**

1. Open **Jenkins Dashboard** and click **New Item.**  
2. Enter a name for your project (e.g., `my-api-ci-cd`).  
3. Select **Pipeline** and click **OK.**  

---

### 📄 **Step 2: Configure Pipeline Settings**

1. Select **Pipeline script from SCM** if you are using a `Jenkinsfile` in your repository.  
2. Choose **Git** under **Source Code Management (SCM)**.  
3. Enter your **Repository URL** (e.g., `https://github.com/your-org/my-api.git`).  
4. Set the branch to build (`main` or `master`).  

---

### 🚀 **Step 3: Define Jenkins Pipeline Using Jenkinsfile**

A **Jenkinsfile** is a Groovy-based script that defines the stages, jobs, and tasks in your pipeline.  

---

### 📚 **Basic Jenkinsfile Example**

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the application...'
                sh 'npm install'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'npm test'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying application to production...'
                sh './deploy-api.sh'
            }
        }
    }
}
```

---

### ✅ **Explanation of Jenkinsfile**

| **Stage**  | **Description**                                                                 |
|------------|---------------------------------------------------------------------------------|
| `Build`    | Installs dependencies and compiles the source code.                             |
| `Test`     | Runs unit and integration tests to validate the application.                    |
| `Deploy`   | Deploys the application to a production or staging environment.                 |

---

### 🔥 **Step 4: Save and Run Your Pipeline**

1. Click **Save** to save your pipeline configuration.  
2. Click **Build Now** to trigger the pipeline.  

---

## 🎉 **Chapter 4: Configuring CI/CD Triggers in Jenkins**  

---

### 📚 **1. Polling SCM for Changes**

Polls the repository at regular intervals to check for changes.  

✅ **To Enable Polling:**  
- Go to **Pipeline Configuration > Build Triggers.**  
- Select **Poll SCM** and add a cron schedule:  

```bash
H/5 * * * *  # Poll every 5 minutes
```

---

### 🚀 **2. Webhooks with GitHub, GitLab, and Bitbucket**

✅ **GitHub:**  
- Go to **GitHub > Repository Settings > Webhooks.**  
- Add a webhook URL:
```
http://your-jenkins-url/github-webhook/
```
- Choose **application/json** as the content type and enable **Push Events.**  

✅ **GitLab:**  
- Go to **GitLab > Project Settings > Integrations.**  
- Add a webhook URL:
```
http://your-jenkins-url/gitlab-webhook/
```
- Select **Push Events** to trigger the build.  

✅ **Bitbucket:**  
- Go to **Bitbucket > Repository Settings > Webhooks.**  
- Add a webhook URL:
```
http://your-jenkins-url/bitbucket-webhook/
```
- Enable **Push Events.**  

---

## 📝 **Chapter 5: Building and Testing Applications with Jenkins**  

---

### ✅ **1. Running Build Commands**

- **Build with npm:**  
```bash
npm install
npm run build
```

- **Build with Maven:**  
```bash
mvn clean package
```

- **Build with Gradle:**  
```bash
./gradlew build
```

---

### 🔥 **2. Running Tests with Jenkins**

- **Run Unit Tests:**  
```bash
npm test
```

- **Run Integration Tests:**  
```bash
mvn verify
```

- **Run API Tests:**  
```bash
./run-api-tests.sh
```

---

## 🚀 **Chapter 6: Deploying Applications with Jenkins**  

---

### 📚 **1. Deploying to Staging and Production**

- **Deploy to Staging:**
```bash
./deploy-api.sh staging
```

- **Deploy to Production:**
```bash
./deploy-api.sh production
```

---

### 🔥 **2. Docker Deployment with Jenkins**

Use Docker to containerize and deploy applications.  

```groovy
pipeline {
    agent any

    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-api:latest .'
            }
        }
        stage('Push to Docker Hub') {
            steps {
                withDockerRegistry([credentialsId: 'docker-hub-creds']) {
                    sh 'docker tag my-api:latest mydockerhub/my-api:latest'
                    sh 'docker push mydockerhub/my-api:latest'
                }
            }
        }
        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f k8s/deployment.yaml'
            }
        }
    }
}
```

---

## 🔐 **Chapter 7: Securing Jenkins CI/CD Pipelines**  

---

### ✅ **1. Use Role-Based Access Control (RBAC)**  
- Restrict access to Jenkins jobs and pipelines.  

---

### 🔥 **2. Enable HTTPS for Jenkins**  
- Secure communication between Jenkins and users.  

---

### ⚡ **3. Store Secrets Securely**  
- Use Jenkins credentials to store sensitive data securely.  

---

## 🏆 **Chapter 8: Best Practices for CI/CD with Jenkins**  

---

✅ **Use Declarative Pipelines:** Maintain clean, modular, and maintainable pipelines.  
✅ **Implement Build Caching:** Reduce build times by caching dependencies.  
✅ **Automate Rollbacks:** Automatically revert to the last successful deployment in case of failure.  
✅ **Monitor and Analyze Pipeline Failures:** Use Jenkins logs and notifications to identify and fix errors.  

