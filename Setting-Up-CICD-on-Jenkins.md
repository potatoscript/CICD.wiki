# **Setting Up CI/CD on Jenkins 🚀**  

---

## 🧩 **Introduction: What is Jenkins? 🎯**  

**Jenkins** is an open-source **automation server** that automates the **CI/CD (Continuous Integration and Continuous Deployment)** process. It helps developers build, test, and deploy applications efficiently by integrating with version control systems like **GitHub, GitLab, and Bitbucket**.  

---

### 🎯 **Why Use Jenkins for CI/CD?**

✅ **Open-Source & Extensible:** Supports thousands of plugins for seamless integration.  
✅ **Scalable:** Can handle multiple pipelines and parallel builds.  
✅ **Customizable Pipelines:** Define build and deployment pipelines using **Jenkinsfile**.  
✅ **Multi-Platform Support:** Works across Windows, Linux, and macOS.  
✅ **Robust Community Support:** Continuous updates and strong community-driven support.  

---

## 📚 **Chapter 1: Understanding CI/CD with Jenkins** 🔥  

---

### 🎯 **1. What is CI (Continuous Integration) in Jenkins?**

**Continuous Integration (CI)** in Jenkins automates the process of building and testing code when developers push changes to the repository.  

✅ **Purpose:**  
- Detect errors early.  
- Automate unit, integration, and API testing.  

✅ **Key Features:**  
- Poll SCM for changes.  
- Run builds and generate artifacts.  
- Execute test cases automatically.  

---

### 🔥 **2. What is CD (Continuous Deployment/Delivery) in Jenkins?**

**Continuous Deployment (CD)** ensures that successfully built and tested applications are automatically deployed to different environments like **staging, production, or Kubernetes clusters**.  

✅ **Purpose:**  
- Reduce manual effort in deployment.  
- Ensure faster and error-free releases.  

✅ **Key Features:**  
- Define deployment pipelines using Jenkinsfile.  
- Auto-deploy with zero-downtime strategies.  
- Rollback on deployment failures.  

---

## 🎉 **Chapter 2: Installing and Configuring Jenkins** 🛠️  

---

### ✅ **Step 1: Install Jenkins**

---

### 🧩 **Option 1: Install on Ubuntu**

```bash
# Update package manager
sudo apt update

# Install Java (required for Jenkins)
sudo apt install openjdk-11-jdk -y

# Add Jenkins repository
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

### 🧩 **Option 2: Install on Windows**

1. Download Jenkins from the [official Jenkins website](https://www.jenkins.io/download/).  
2. Run the installer and follow the setup wizard.  
3. After installation, Jenkins will be accessible at:
```
http://localhost:8080
```

---

### 🔥 **Step 2: Unlock Jenkins and Install Plugins**

1. Open `http://localhost:8080` in your browser.  
2. Get the **Administrator Password:**
```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
3. Enter the password and click **Continue.**  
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

## 📝 **Chapter 3: Setting Up a Basic CI/CD Pipeline on Jenkins** 🏗️  

---

### 🎯 **Step 1: Create a New Jenkins Job**

1. Go to **Dashboard** and click **New Item.**  
2. Enter the job name (e.g., `my-api-ci-cd`).  
3. Select **Pipeline** and click **OK.**  

---

### 🔥 **Step 2: Configure Source Code Management (SCM)**

1. In the job configuration:  
   - Select **Git** under **Source Code Management.**  
   - Enter the **Repository URL** (e.g., `https://github.com/your-org/my-api.git`).  
   - Specify the branch to build (`main` or `master`).  

---

### 📄 **Step 3: Define Build Triggers**

1. Select **Poll SCM** to check for changes at regular intervals.  
2. Set a schedule in cron format (e.g., `H/5 * * * *` to check every 5 minutes).  

---

### ⚡ **Step 4: Define Pipeline Using Jenkinsfile**

Jenkins uses a file called `Jenkinsfile` written in Groovy to define the CI/CD pipeline.  

---

### 📚 **Basic Jenkinsfile Example**

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building API...'
                sh 'npm install'
            }
        }
        stage('Test') {
            steps {
                echo 'Running Tests...'
                sh 'npm test'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying API to Production...'
                sh './deploy-api.sh'
            }
        }
    }
}
```

---

### 🚀 **Step 5: Save and Build the Pipeline**

1. Click **Save** after configuring the pipeline.  
2. Click **Build Now** to run the pipeline.  

---

## 🔥 **Chapter 4: Configuring Jenkins Pipeline with GitHub** 🧩  

---

### ✅ **Step 1: Generate GitHub Access Token**

1. Go to **GitHub > Settings > Developer Settings > Personal Access Tokens.**  
2. Click **Generate New Token.**  
3. Select **repo** and **admin:repo_hook** scopes.  
4. Copy and save the token securely.  

---

### 📚 **Step 2: Configure GitHub Webhook**

1. Go to your **GitHub Repository > Settings > Webhooks.**  
2. Click **Add Webhook.**  
3. Enter the Jenkins URL:
```
http://your-jenkins-url/github-webhook/
```
4. Select **application/json** as content type.  
5. Choose **Just the push event.**  

---

### 🚀 **Step 3: Connect Jenkins to GitHub**

1. Go to **Manage Jenkins > Configure System.**  
2. Find the **GitHub** section.  
3. Add your **GitHub access token**.  
4. Click **Test Connection** to verify the connection.  

---

## 📄 **Chapter 5: Configuring Jenkins Pipeline with GitLab** 🧪  

---

### ✅ **Step 1: Enable GitLab Integration**

1. Go to **Manage Jenkins > Configure System.**  
2. Find the **GitLab** section.  
3. Add your **GitLab access token** under **API Token.**  

---

### 📚 **Step 2: Configure GitLab Webhook**

1. Go to your **GitLab Project > Settings > Integrations.**  
2. Add the Jenkins URL:
```
http://your-jenkins-url/gitlab-webhook/
```
3. Select **Push Events** to trigger the pipeline.  

---

### 🚀 **Step 3: Update Jenkinsfile for GitLab**

Add the `gitlab` SCM configuration to your `Jenkinsfile`:

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout([$class: 'GitSCM', 
                          branches: [[name: '*/main']],
                          userRemoteConfigs: [[url: 'https://gitlab.com/your-repo.git']]
                ])
            }
        }
        stage('Build') {
            steps {
                sh 'npm install'
            }
        }
        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
        stage('Deploy') {
            steps {
                sh './deploy-api.sh'
            }
        }
    }
}
```

---

## 🎉 **Chapter 6: Configuring Jenkins Pipeline with Bitbucket** 🎯  

---

### ✅ **Step 1: Enable Bitbucket Integration**

1. Go to **Manage Jenkins > Configure System.**  
2. Find the **Bitbucket** section.  
3. Add your **Bitbucket credentials.**  

---

### 📚 **Step 2: Configure Bitbucket Webhook**

1. Go to your **Bitbucket Repository > Repository Settings > Webhooks.**  
2. Add the Jenkins URL:
```
http://your-jenkins-url/bitbucket-webhook/
```
3. Select **Push Events** to trigger the pipeline.  

---

### 🚀 **Step 3: Update Jenkinsfile for Bitbucket**

Add the `bitbucket` SCM configuration to your `Jenkinsfile`:

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout([$class: 'GitSCM', 
                          branches: [[name: '*/main']],
                          userRemoteConfigs: [[url: 'https://bitbucket.org/your-repo.git']]
                ])
            }
        }
        stage('Build') {
            steps {
                sh 'npm install'
            }
        }
        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
        stage('Deploy') {
            steps {
                sh './deploy-api.sh'
            }
        }
    }
}
```

---

## 🚀 **Chapter 7: Setting Up Jenkins Pipeline for Dockerized Applications** 🐳  

---

### 📚 **Basic Docker Jenkinsfile**

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'docker build -t my-api:latest .'
            }
        }
        stage('Test') {
            steps {
                sh 'docker run --rm my-api:latest npm test'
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

## 🔐 **Chapter 8: Securing Jenkins CI/CD Pipeline** 🔑  

---

### ✅ **1. Use Role-Based Access Control (RBAC)**  
- Assign different permissions to developers, testers, and admins.  

---

### 🔥 **2. Enable HTTPS for Jenkins**  
- Protect communication between Jenkins and users by enabling SSL/TLS.  

---

### ⚡ **3. Store Secrets Securely**  
- Use Jenkins credentials to store sensitive data securely.  

---

## 📄 **Chapter 9: Best Practices for CI/CD with Jenkins** 🏆  

---

✅ **Use Declarative Pipelines:** Define clean, modular pipelines using `Jenkinsfile`.  
✅ **Set Up Notifications:** Send build status updates via Slack, Teams, or Email.  
✅ **Implement Build Caching:** Reduce build times by caching dependencies.  
✅ **Automate Rollbacks:** Use automated rollback strategies on failed deployments.  
✅ **Scan for Security Vulnerabilities:** Run security scans for Docker images and code.  

