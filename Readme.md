# 🌐 Portfolio Deployment via Jenkins CI/CD

## 📖 Introduction
Deploying a portfolio website manually after every change can be time-consuming and error-prone. To overcome this, we automate the deployment process using **Jenkins CI/CD pipelines**.  

In this project, Jenkins is integrated with a GitHub repository so that whenever new code is pushed, Jenkins automatically pulls the latest changes, builds, and deploys them to the **Apache2 web server**.  

This ensures that the portfolio is:
- Always up to date  
- Deployed consistently  
- Delivered faster with minimal manual intervention  

---

## 🛠️ Prerequisites
Before starting, ensure you have:  
- An AWS EC2 instance for hosting the portfolio  
- Jenkins server installed and running  
- Apache2 web server installed on the portfolio server  
- SSH key-pair for secure communication between Jenkins and the server  
- GitHub repository containing your portfolio code  

---

## 🚀 Step 1: Create Portfolio Server
Launch an AWS EC2 instance:  
- **Name and Tags**: `Portfolio-Server`  
- **OS Image**: Ubuntu  
- **Instance Type**: `t2.micro`  
- **Security Group**: Allow ports `80 (HTTP)` and `22 (SSH)`  
- For Jenkins server: allow port `8080`  

![project screenshot](/screenshots/server.png)

![project screenshot](/screenshots/SG.png)


---

## ⚙️ Step 2: Set Up Portfolio Server
SSH into the instance:
```bash
ssh -i <private-key> ubuntu@<public-ip>
```

Example:
```bash
ssh -i Jenkins-Key-Pair.pem ubuntu@54.80.153.1
```

Install and start Apache2 web server:
```bash
sudo apt update -y
sudo apt install apache2 -y
sudo systemctl start apache2
sudo systemctl enable apache2
```

Change ownership of the Apache2 default directory to `ubuntu`:
```bash
sudo chown ubuntu:ubuntu /var/www/html/
```

Now, the `ubuntu` user has full permissions to manage `/var/www/html`.

![project screenshot](/screenshots/cmd.png)

---

## 🔑 Step 3: Copy `.pem` File to Jenkins Server
From your local machine, copy the `.pem` key file to the Jenkins server:
```bash
scp -i <key-file-name> <key-file-name> ubuntu@<jenkins-server-public-ip>:/home/ubuntu
```

Example:
```bash
scp -i jenkins-file.pem jenkins-file.pem ubuntu@54.81.24.101:/home/ubuntu
```

> ✅ If already done, skip this step.

---

## 📦 Step 4: Install Required Plugins in Jenkins
Log in to Jenkins → Manage Jenkins → Plugins → Available Plugins  
Install the following:
- **SSH Agent**  
- **Pipeline**  
- **SSH Build Agent**  
- **GitHub**  

Restart Jenkins after installation.  
> If already installed, skip this step.

---

## ⚡ Step 5: Create Jenkins Job for Portfolio Deployment
1. Click on **New Item**  
2. Name: `Portfolio-Deployment`  
3. Type: **Pipeline**  
4. Click **OK**

![project screenshot](/screenshots/job.png)

Use the sample portfolio code repo:  
🔗 [Portfolio Deployment CICD](https://github.com/pratikdaspppd3/-Portfolio-Deployment-via-Jenkins-CI-CD.git)  

You can clone this repo, upload to your own GitHub, and link it to Jenkins.

---

## 🔐 Step 6: Create Credentials in Jenkins
1. Go to: **Manage Jenkins → Security → Credentials → Global**  
2. Add new credential:  
   - **Kind**: SSH Username with private key  
   - **Scope**: Global  
   - **ID**: `ssh-key-credential`  
   - **Description**: `ssh-key-credential`  
   - **Username**: `ubuntu`  
   - **Private Key**: Enter directly (paste contents of `.pem`)  

Click **Save**.  
![project screenshot](/screenshots/credential.png)

---

## 📝 Step 7: Configure Jenkins Job
1. Open created job **Portfolio-Deployment** → **Configure**  
2. Under **Build Triggers**, enable:  
   - `GitHub hook trigger for GITScm polling`  
3. Under **Pipeline**:  
   - **Definition**: Pipeline script from SCM  
   - **SCM**: Git  
   - **Repository URL**: Your GitHub repo (where Jenkinsfile is stored)  
   - **Branch**: `main` or `master`  
   - **Script Path**: Change `Jenkinsfile` → `jenkinfile`  

Click **Save** → **Build Now**.  

![project screenshot](/screenshots/configure.png)

If successful, your portfolio is deployed 🎉

---

## 🔄 Step 8: Automate Deployment with GitHub Webhook
1. Go to your GitHub repository → **Settings** → **Webhooks**  
2. Click **Add Webhook**  
3. Enter Payload URL:
```
http://<jenkins-server-public-ip>:8080/github-webhook/
```

Example:
```
http://54.81.24.101:8080/github-webhook/
```

4. Select **Just the push event** → Click **Add Webhook**  

Now, whenever you push code to GitHub, Jenkins automatically redeploys your portfolio.

![project screenshot](/screenshots/output.png)

---

## 🎉 Congratulations
You have successfully deployed your **Portfolio Website** using Jenkins CI/CD pipeline.  
From now on, every code change pushed to GitHub will automatically update your portfolio on the live server.  

---

## 📄 Summary
This project demonstrates **automated deployment of a portfolio website** using Jenkins CI/CD. The pipeline is linked with GitHub, so code updates automatically trigger builds and deployments to the Apache2 web server.  

✅ Eliminates manual deployments  
✅ Keeps portfolio always up-to-date  
✅ Ensures reliable, consistent, and fast delivery  
