# ☁️ Sahana's Portfolio | Cloud Deployment with AWS & CI/CD

<p align="center">
  <strong>From Code to Cloud — Automating Portfolio Deployment with DevOps</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-Portfolio-orange?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-EC2-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/CI%2FCD-GitHub_Actions-blue?style=for-the-badge&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/Web_Server-Nginx-green?style=for-the-badge&logo=nginx&logoColor=white" />
</p>

---

## ✨ Project Overview

This project showcases the development and cloud deployment of my personal portfolio website using **AWS EC2 and GitHub Actions**.

The main objective was not just to build a portfolio, but to understand how a web application moves from local development to a cloud-hosted environment through an automated CI/CD pipeline.

The website was hosted on an Ubuntu-based Amazon EC2 instance using Nginx, while GitHub Actions automated the deployment process whenever changes were pushed to the main branch.

## 🎯 Project Objectives

- Build a professional personal portfolio using HTML and CSS.
- Understand cloud infrastructure through Amazon EC2.
- Configure and manage an Ubuntu Linux server.
- Host a static website using Nginx.
- Implement automated deployment using GitHub Actions.
- Establish secure server authentication using SSH keys.

## 🏗️ System Architecture

The project follows a simple automated deployment architecture:

```text
       Developer
           |
           | Push Code
           v
     GitHub Repository
           |
           | Trigger Workflow
           v
      GitHub Actions
           |
           | SSH Authentication
           | SCP File Transfer
           v
       AWS EC2 Instance
        (Ubuntu Linux)
           |
           v
          Nginx
           |
           v
    Portfolio Website
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3 |
| Cloud Platform | AWS |
| Cloud Service | Amazon EC2 |
| Operating System | Ubuntu Linux |
| Web Server | Nginx |
| Version Control | Git, GitHub |
| CI/CD | GitHub Actions |
| Remote Access | SSH |
| File Transfer | SCP |

## ⚙️ Key Features

**01 — Personal Portfolio**

- Professional dark-themed interface.
- About Me and Education sections.
- Technical skills and project showcase.
- Career interests and contact information.

**02 — Cloud Infrastructure**

- Provisioned an AWS EC2 virtual machine.
- Configured Ubuntu Linux.
- Installed and configured Nginx.
- Hosted the portfolio on a public endpoint.

**03 — Automated CI/CD Pipeline**

- Integrated GitHub Actions with the repository.
- Configured automatic workflow execution on pushes to `main`.
- Established SSH-based authentication.
- Automated HTML file transfer using SCP.
- Updated the deployed website without manually copying files.

**04 — Security Configuration**

- Created a separate Linux deployment user.
- Configured SSH key-based authentication.
- Stored private deployment credentials in GitHub Repository Secrets.
- Avoided exposing private keys in source code.

## 🔄 CI/CD Implementation

The deployment process follows these stages:

| Stage | Description |
|---|---|
| 1. Development | Modify the portfolio HTML file |
| 2. Version Control | Push changes to GitHub |
| 3. Trigger | GitHub Actions starts automatically |
| 4. Authentication | Establish SSH connection to EC2 |
| 5. Deployment | Transfer `index.html` using SCP |
| 6. Hosting | Nginx serves the updated website |

## 📂 Repository Structure

```text
Sahana-Portfolio/
│
├── index.html
│
└── .github/
    └── workflows/
        └── deploy.yml
```

## 🧠 Skills & Concepts Gained

Through this hands-on project, I gained practical exposure to:

- Cloud infrastructure provisioning.
- Linux server administration.
- SSH authentication and remote server access.
- Web server configuration using Nginx.
- Git and GitHub version control.
- CI/CD pipeline implementation.
- Automated deployment using GitHub Actions.
- Cloud security fundamentals.
- Troubleshooting deployment issues.

## 🚀 Future Enhancements

- Configure HTTPS using SSL/TLS.
- Add a custom domain name.
- Implement infrastructure automation.
- Introduce Docker-based deployment.
- Integrate monitoring and logging.
- Explore advanced CI/CD practices.

## 👩‍💻 About the Developer

**Sahana Bennur**

AI & Data Science Engineering Student  
Sambhram Institute of Technology

Interested in Software Development, Artificial Intelligence, Cloud Computing and DevOps Engineering.

- GitHub: [@sahana-cloud28](https://github.com/sahana-cloud28)

---

<p align="center">
  <strong>BUILD • AUTOMATE • DEPLOY • LEARN</strong>
  <br/>
  <sub>A hands-on journey into Cloud Computing and DevOps.</sub>
</p>
