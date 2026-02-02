CI/CD Pipeline Project
📌 Project Overview
This project showcases a robust CI/CD pipeline implemented using Jenkins and SonarQube for a Java-based application.
The pipeline automates build, test, code quality checks, security scanning, and artifact generation, following modern DevOps best practices.

🛠 Tools & Technologies
Jenkins – CI/CD orchestration
SonarQube – Static code analysis & quality gates
Maven – Build and dependency management
Java (17) – Application runtime
JUnit – Unit testing framework
JaCoCo – Code coverage reporting
Docker (Optional) – Containerization support

🔄 CI/CD Pipeline Stages
Source Code Checkout – Pull code from SCM
Compile – Build the application using Maven
Unit Testing – Execute JUnit test cases
Code Quality Analysis – Analyze code with SonarQube
Security Scanning – Identify vulnerabilities and dependencies issues
Build Artifact Generation – Package the application
Deployment Preparation – Prepare artifacts for deployment

🚀 Setup Instructions
✅ Prerequisites
AWS EC2 instance (Ubuntu 22.04 recommended)
Java 17
Maven
Jenkins
SonarQube
Docker (optional, for containerized builds)

🔧 Jenkins Installation (Ubuntu)
# Update system packages
sudo apt update && sudo apt upgrade -y
# Install Java 17
sudo apt install openjdk-17-jdk -y
# Verify Java installation
java -version
# Add Jenkins repository and key
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
# Install Jenkins
sudo apt update
sudo apt install jenkins -y
# Start and enable Jenkins service
sudo systemctl start jenkins
sudo systemctl enable jenkins
# Check Jenkins status
sudo systemctl status jenkins

🔍 SonarQube Installation
Install PostgreSQL (Required for SonarQube)
# Add PostgreSQL repository
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
# Add PostgreSQL signing key
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
# Install PostgreSQL
sudo apt update
sudo apt install postgresql postgresql-contrib -y

# Install SonarQube
# Download SonarQube
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-9.9.0.65466.zip
# Unzip and move to /opt
unzip sonarqube-9.9.0.65466.zip
sudo mv sonarqube-9.9.0.65466 /opt/sonarqube

📈 Future Enhancements
Dockerize Jenkins and SonarQube
Integrate OWASP Dependency-Check
Add deployment stage (EC2 / Kubernetes)
Enable notifications (Email / Slack)
Implement Jenkins Shared Libraries
