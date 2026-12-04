# Personal Portfolio Website | AWS Cloud Deployment & CI/CD Automation

<p align="center">
  <strong>Designing, Hosting and Automating a Personal Portfolio with AWS and GitHub Actions</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-HTML5-orange?style=for-the-badge&logo=html5" />
  <img src="https://img.shields.io/badge/Cloud-AWS_EC2-orange?style=for-the-badge&logo=amazonaws" />
  <img src="https://img.shields.io/badge/CI%2FCD-GitHub_Actions-blue?style=for-the-badge&logo=githubactions" />
  <img src="https://img.shields.io/badge/Server-Nginx-green?style=for-the-badge&logo=nginx" />
</p>

## Overview

A professionally designed personal portfolio website developed using HTML and CSS, deployed on Amazon EC2 and integrated with a GitHub Actions CI/CD pipeline for automated deployment.

This project demonstrates practical implementation of cloud hosting, Linux server configuration, web server management, SSH authentication, version control and deployment automation.

## Project Highlights

- Developed a responsive personal portfolio website.
- Provisioned and configured an AWS EC2 Ubuntu instance.
- Installed and configured Nginx as the web server.
- Established secure SSH key-based server authentication.
- Implemented automated deployment using GitHub Actions.
- Configured GitHub Secrets for deployment credentials.
- Automated website updates through GitHub push events.

## Technology Stack

| Domain | Technologies |
|---|---|
| Frontend | HTML5, CSS3 |
| Cloud Infrastructure | AWS EC2 |
| Operating System | Ubuntu Linux |
| Web Server | Nginx |
| Version Control | Git, GitHub |
| CI/CD Automation | GitHub Actions |
| Authentication | SSH |
| File Transfer | SCP |

## Deployment Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions
    |
    v
SSH Authentication
    |
    v
AWS EC2 (Ubuntu)
    |
    v
Nginx Web Server
    |
    v
Portfolio Website
```

## CI/CD Workflow

1. Develop or update the portfolio website.
2. Push code changes to the GitHub `main` branch.
3. GitHub Actions automatically triggers the deployment workflow.
4. SSH authenticates the deployment connection to EC2.
5. SCP transfers the updated HTML file to the server.
6. Nginx serves the updated website.

## Repository Structure

```text
Personal-Portfolio/
│
├── index.html
│
└── .github/
    └── workflows/
        └── deploy.yml
```

## Security Practices

- Dedicated Linux deployment user.
- SSH key-based authentication.
- GitHub repository secrets for private credentials.
- No private SSH keys committed to the repository.

## Key Learning Outcomes

- AWS EC2 provisioning and cloud hosting.
- Linux server administration.
- Nginx web server configuration.
- Git and GitHub version control.
- CI/CD pipeline implementation.
- Automated deployment using SSH and SCP.
- Cloud deployment security fundamentals.

## Future Enhancements

- Custom domain integration.
- HTTPS configuration using SSL/TLS.
- Docker-based deployment.
- Infrastructure automation.
- Application monitoring and logging.

## Developer

**Sahana Bennur**  
AI & Data Science Engineering Student  

[GitHub Profile](https://github.com/sahana-cloud28)

---

<p align="center">
  <strong>BUILD. AUTOMATE. DEPLOY.</strong>
  <br/>
  <sub>Exploring Cloud Computing and DevOps through hands-on implementation.</sub>
</p>
