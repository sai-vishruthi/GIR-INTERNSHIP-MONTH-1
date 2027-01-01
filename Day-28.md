
# Day 28 – GitLeaks: Secret Detection

**Date:** 29 December 2026

**Name:** Gurram Sai Vishruthi  
**Student ID:** STU-00038  
**Course:** B.Tech – Computer Science and Engineering  
**Internship Domain:** DevSecOps  
**Organization:** GIR Technologies

## 1. Introduction

GitLeaks is an open-source secret detection tool used to identify sensitive information exposed in source code and Git repositories.

In this practical, I learned how to install GitLeaks and scan application repositories to identify possible exposed credentials, API keys, passwords, access tokens, and private keys.

The main objective was to understand how secret detection helps prevent sensitive information from being exposed in software development projects.

**Security Note:** Never expose real credentials in source code, GitHub repositories, screenshots, or terminal output.

## 2. Objectives

- Understand the importance of secret detection.
- Install and configure GitLeaks.
- Learn how GitLeaks scans Git repositories.
- Identify possible exposed credentials.
- Perform secret scanning on application repositories.
- Understand how to analyze scan results.
- Learn remediation techniques for exposed secrets.

## 3. What is Secret Detection?

Secret detection is a security practice used to identify sensitive information accidentally stored in source code, configuration files, or Git repositories.

Examples include:
- API keys
- Database passwords
- AWS access keys
- Authentication tokens
- Private keys
- Service credentials

Exposed secrets can allow unauthorized users to access applications, databases, and cloud resources.

## 4. What is GitLeaks?

GitLeaks is an open-source security tool that scans Git repositories and directories for possible exposed secrets.

It identifies suspicious patterns and provides information about the location of potential secrets.

### Features of GitLeaks

- Detects exposed passwords, tokens, and API keys.
- Scans Git repositories and directories.
- Identifies suspicious credential patterns.
- Provides file and line information.
- Supports redacted scan output.
- Can be integrated into CI/CD pipelines.

## 5. How GitLeaks Works

1. Select the repository or project directory.
2. Execute the GitLeaks scanning command.
3. Scan files and Git history for possible secrets.
4. Review the detected findings.
5. Identify genuine secrets and false positives.
6. Remove hardcoded credentials and secure application configuration.
7. Rotate exposed credentials.
8. Perform another scan to verify the changes.

## 6. Types of Secrets Detected

| Secret Type | Description |
|---|---|
| API Key | Used to access external services. |
| Access Key | Used for cloud authentication. |
| Secret Key | Used for secure authentication. |
| Database Password | Provides access to databases. |
| Private Key | Used for secure communication. |
| Authentication Token | Used to authenticate applications and users. |

## 7. Practical Environment

This practical involves the following application repositories:

```text
projects/
├── workshop_app/
└── hackathon_app/
```

The practical implementation is performed using an AWS EC2 Linux instance.

## 8. Implementation – Install GitLeaks

### Step 1: Connect to the EC2 Instance

Open the terminal and connect to the EC2 instance using SSH.

```bash
cd ~/Downloads
chmod 400 "your-key.pem"
ssh -i "your-key.pem" ubuntu@YOUR_EC2_PUBLIC_DNS
```

Replace the example key name and public DNS with your actual EC2 details.

<img width="1886" height="766" alt="image" src="https://github.com/user-attachments/assets/20f8d466-bcde-45ee-bf8d-863a85bdb683" />

<img width="1417" height="935" alt="image" src="https://github.com/user-attachments/assets/8a4bd465-0666-4c31-a2de-48b581b23013" />


### Step 2: Locate Both Project Directories

Check the current working directory and locate the application repositories.

```bash
pwd
ls -la
find . -maxdepth 3 -type d \( -name "workshop_app" -o -name "hackathon_app" \)
```

<img width="1477" height="551" alt="image" src="https://github.com/user-attachments/assets/ca549322-0310-4482-b1c3-6c1a5326710e" />


### Step 3: Download GitLeaks

Download GitLeaks using the official GitHub release.

```bash
VERSION="8.30.1"

curl -L -o gitleaks.tar.gz \
"https://github.com/gitleaks/gitleaks/releases/download/v${VERSION}/gitleaks_${VERSION}_linux_x64.tar.gz"
```

Official GitLeaks releases: https://github.com/gitleaks/gitleaks/releases

<img width="1366" height="182" alt="image" src="https://github.com/user-attachments/assets/2116d60f-8705-4511-bb28-b2678fc388c0" />


### Step 4: Extract, Install, and Verify GitLeaks

Extract the downloaded archive and install GitLeaks.

```bash
tar -xzf gitleaks.tar.gz gitleaks

sudo install -m 755 gitleaks /usr/local/bin/gitleaks

rm -f gitleaks gitleaks.tar.gz
```

Verify the installation.

```bash
gitleaks version
gitleaks --help
```

<img width="1282" height="388" alt="image" src="https://github.com/user-attachments/assets/d6876d09-8524-49a1-8f95-fd74656955ca" />

<img width="901" height="72" alt="image" src="https://github.com/user-attachments/assets/b1a68dcc-15b5-494c-893e-35a9a7c93d7e" />


## 9. Scan the workshop_app Repository

### Step 5: Navigate to workshop_app

Move into the workshop_app repository.

```bash
cd /path/to/workshop_app
pwd
git status
```

<img width="708" height="202" alt="image" src="https://github.com/user-attachments/assets/ace1704a-76d5-4d3d-b430-6bdd062fa102" />


### Step 6: Scan workshop_app

Execute the GitLeaks scanning command.

```bash
gitleaks git . --redact --verbose
```

This command scans the Git repository and displays possible secret findings while hiding sensitive values.

<img width="1667" height="1015" alt="image" src="https://github.com/user-attachments/assets/37d87d9d-b573-42e5-8f51-26aebbe80c31" />


### Step 7: Review workshop_app Findings

Review the scan results carefully.

Check the following details:

- Detection rule ID
- File path
- Line number
- Type of detected secret
- Whether the result is genuine or a false positive

Do not expose actual secret values in screenshots or reports.

<img width="1606" height="455" alt="image" src="https://github.com/user-attachments/assets/bbe511f9-26a2-4cce-a346-76ecac509b1b" />




## 12. Useful GitLeaks Commands

| Command | Purpose |
|---|---|
| `gitleaks version` | Displays the installed version. |
| `gitleaks --help` | Displays available commands. |
| `gitleaks git . --redact` | Scans a Git repository with redacted output. |
| `gitleaks dir . --redact` | Scans files in a directory. |
| `gitleaks git . --redact --verbose` | Performs a detailed Git repository scan. |

## 13. Important Security Practices

- Never commit passwords, API keys, or private keys.
- Use environment variables for sensitive configuration.
- Store credentials securely.
- Rotate credentials immediately if exposed.
- Keep sensitive files out of version control.
- Regularly scan repositories for exposed secrets.
- Review scan results carefully.
- Integrate secret detection into CI/CD pipelines.

## 14. Conclusion

In this practical, I learned how GitLeaks helps identify possible exposed secrets in source code and Git repositories.

I understood the installation process, repository scanning commands, analysis of scan results, and remediation techniques for exposed credentials.

I also learned the importance of protecting sensitive information using environment variables and secure configuration practices.

This practical improved my knowledge of secret detection and strengthened my understanding of security practices in the DevSecOps domain.

---

**Practical Evidence:** Screenshots of each implementation step are added separately to demonstrate the installation, scanning, analysis, and remediation process.
