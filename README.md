# 📘 Introduction to GitOps and ArgoCD Using AWS

## 📍 Project Overview
This project introduces learners to **GitOps using ArgoCD**, specifically within a **Kubernetes environment hosted on AWS (Amazon Web Services)**.  
You will learn the principles of GitOps, install ArgoCD on an AWS-managed EKS cluster, and explore ArgoCD’s architecture and components.

---

## 🚀 Introduction
Welcome to your journey into the world of GitOps using **ArgoCD** on **Amazon EKS**!

This project equips you with essential skills to implement modern DevOps practices.  
By understanding GitOps principles and leveraging ArgoCD, you will learn how to build a more **reliable, automated, and scalable** cloud-native delivery workflow.

The course is structured to guide you through:

- GitOps concepts  
- ArgoCD’s role in Kubernetes  
- Deploying ArgoCD on AWS EKS  
- Understanding ArgoCD’s architecture  
- Deploying and managing applications

---

## 📌 Pre-Requisites

### 1. Basic Understanding of Kubernetes
- Concepts: Pods, Deployments, Services  
- Resource: *Kubernetes Basics*

### 2. AWS Account
- Required to create and manage the EKS cluster  
- Sign up if needed.

### 3. Amazon EKS Cluster
- A functional EKS cluster  
- Create via AWS Console or AWS CLI.

### 4. Kubectl  
- Kubernetes command-line tool  
- Install and configure it.

### 5. AWS CLI  
- Required for EKS, IAM, and cluster authentication  
- Install AWS CLI v2.

### 6. Git  
- Used for version control and managing your manifests  
- You should understand: clone, commit, push, merge.

### 7. ArgoCD Concepts  
- Familiarity with ArgoCD’s role in GitOps  
- Reference: *ArgoCD – GitOps for Kubernetes*

### 8. Text Editor / IDE  
Options include:
- VS Code  
- Sublime Text  
- Atom  

### 9. Docker (Optional but Recommended)  
For building containerized apps.

### 10. Helm & Kustomize  
Kubernetes package management tools.

### 11. Internet Connection  
Needed for AWS, GitHub, documentation, etc.

### 12. Hardware Requirements  
At least **8GB RAM** recommended.

---

# 📘 Lesson 1.1 — GitOps Principles and Role of ArgoCD

### 🎯 Objective  
Understand GitOps principles and how ArgoCD implements them in Kubernetes.

---

## 1️⃣ GitOps Principles

### 🔑 Key Concepts
- **Infrastructure as Code (IaC):**  
  Infrastructure is managed through code, not manual processes.

- **Automated Deployment:**  
  Deployments become predictable, repeatable, and consistent.

- **Merge Requests for Change Management:**  
  All changes flow through Git PRs, ensuring traceability.

### ⭐ Benefits of GitOps
- Improved developer productivity  
- Enhanced stability (everything is version-controlled)  
- Easier recovery (rollback to previous state anytime)

### 📚 Recommended Reading  
Weaveworks GitOps Principles — a deeper dive into the foundations of GitOps.

---

## 2️⃣ Role of ArgoCD in GitOps

### 🔧 What ArgoCD Does
- Automates Kubernetes deployments by monitoring Git repositories  
- Continuously compares **desired state (Git)** vs **live state (cluster)**  
- Ensures cluster consistency

### 🏆 Features of ArgoCD
- Declarative setup  
- Self-healing (fixes drift automatically)  
- Multi-cluster support  
- Works with Helm, Kustomize, raw manifests  
- Easy rollbacks, visual UI

### 🔍 Use Cases
- Multi-environment deployments  
- Git-based rollbacks  
- Progressive delivery

---

# 📘 Lesson 1.2 — Installing & Configuring ArgoCD on AWS EKS

### 🎯 Objective  
Install and access ArgoCD in an AWS EKS cluster.

---

## 1️⃣ Set Up an EKS Cluster
Create a cluster using:
- **AWS Console**, or  
- **AWS CLI**

Follow AWS EKS setup documentation.

---

## 2️⃣ Install ArgoCD on EKS

### Run:
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```
Explanation:
Creates the argocd namespace and installs the full ArgoCD stack.

3️⃣ Access ArgoCD UI
Port-forward approach:
kubectl port-forward svc/argocd-server -n argocd 8080:443


Visit:
📌 http://localhost:8080

📘 Lesson 1.3 — ArgoCD Architecture & Core Components
🎯 Objective

Understand how ArgoCD functions internally and deploy a sample application.

1️⃣ ArgoCD Components

API Server — UI, CLI, RBAC

Repository Server — Fetches manifests from Git

Application Controller — Monitors live vs desired state

2️⃣ Explore ArgoCD UI

Learn to:

View applications

Manage repositories

Inspect deployment health

Trigger syncs & rollbacks

3️⃣ Deploy a Sample Application

Use a public Git repo containing Kubernetes manifests.

Reference: ArgoCD Deploying Applications Guide

4️⃣ Monitor Syncing

ArgoCD will:

Detect changes

Apply the new desired state

Display health and sync status

📚 Additional Resources

AWS EKS Documentation

ArgoCD User Guide

Weaveworks GitOps Guide

Hands-on GitOps Tutorials

---


# ✅ **STEP-BY-STEP EXECUTION**

Below is the practical, command-based execution workflow.

1. Project DIR

![DIR](image.png)

2. Configuration Verification

![config verification](image-1.png)

3. eksctl Version and cluster creation

![eksctl](image-2.png)

4. eksctl cluster Ready

![cluster ready](image-3.png)

5. ArgoCD namespace and installation

![installation](image-4.png)

6. Kubectl get pods

![pods](image-5.png)

7. port-forwarding to 8080:443 failed because there was an app using 8080

![Error](image-6.png)

8. Due to failure in port-forwarding 8080:443 i port-forwarded to 8081:443

![port-forward](image-7.png)

9. ArgoCD UI

![ArgoCD UI](image-8.png)


10. ArgoCD Dasdboard

![ArgoCD Dasdboard](image-9.png)

11. ArgoCD Settings for connecting to repsitory and storeing cridentials

![settings](image-10.png)

12. deployment.yaml file


![deplyoment.yaml file](image-11.png)


13. Deployment.yaml DIR

![DIR](image-12.png)

14. Service.yaml file

![service.yaml file](image-13.png)

15. Kustomization.yaml file

![kustomization.yaml](image-14.png)

16. Yaml DIR

![dir](image-15.png)

17. Connect to github repository

![connect](image-16.png)

18. Repository Deployment Key

![deploy key](image-17.png)

19. Key Generation 

![keygen](image-18.png)

20. Deployment Key generated Public and private key the public key is stored in git repo and private key stored in ArgoCD.

![key gen](image-19.png)

21. Deployment Public key added

![public key](image-20.png)

22. Private key added in ArgoCD

![private key](image-21.png)

23. Nginx-App Running but status says missing sync
so kustomization.yaml was updated.

![nginx-app](image-22.png)

24. kustomization.yaml updated

![updated yaml](image-23.png)

25. Nginx-App now sync and running and Healthy

![healthy](image-24.png)

26. nginx-app detail structure

![details](image-25.png)





---

## **1️⃣ Install Prerequisites**

### Install AWS CLI
```bash
sudo apt install unzip -y
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version

