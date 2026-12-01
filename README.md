# # Jenkins_0to100: Containerized CI/CD with Dynamic Docker Agents

An end-to-end CI/CD pipeline project demonstrating how to run a containerized **Jenkins Controller** on AWS EC2 and dynamically provision ephemeral **Docker Build Agents** for isolated, reproducible pipeline execution.

---

## High-Level Architecture

```text
+-------------------------------------------------------------------+

|                     AWS EC2 Instance (Ubuntu)                     |
|                                                                   |
|  +-----------------------------+       +-----------------------+  |
|  |   Jenkins Controller        |       |   Host Docker Engine  |  |
|  |   (Docker Container)        |       |   (/var/run/docker.   |  |
|  |   - Port 8080 (Web UI)      |======>|    sock mounted)      |  |
|  |   - Port 50000 (Agent JNLP) |       +-----------+-----------+  |
|  +--------------+--------------+                   |              |
|                 |                                  | Spins up     |
|                 | Executes Pipeline Steps          v              |
|                 |                      +-----------------------+  |
|                 +<---------------------| Ephemeral Build Agent |  |
|                                        | (node:16-alpine)      |  |
|                                        | - Runs CI Pipeline    |  |
|                                        | - Auto-destroyed post |  |
|                                        +-----------------------+  |
+-------------------------------------------------------------------+
```

---

## Project Thesis & Problem Statement
Traditional CI/CD setups rely on static build servers that waste compute resources while idle and suffer from dependency conflicts across different projects. By decoupling the Jenkins controller from build execution—and spinning up disposable Docker containers per build—this architecture guarantees:
1. **Zero Environment Drift:** Every build runs in a clean, version-pinned container (`node:16-alpine`).
2. **Resource Efficiency:** Ephemeral agents terminate immediately after build completion, freeing RAM and CPU on lightweight cloud instances (AWS EC2 `t2.micro`/`t3.micro`).
3. **Infrastructure-as-Code:** Both the Jenkins controller (`docker-compose.yml`) and the build steps (`Jenkinsfile`) are version-controlled in Git.

---

## Repository Structure

```text
Jenkins_0to100/
├── README.md              # Architecture, setup guide, and project documentation
├── docker-compose.yml     # Containerized Jenkins controller with Docker socket access
└── Jenkinsfile            # Declarative CI pipeline utilizing dynamic Docker agents
```

---

## Setup & Reproduction Steps

### 1. Launch Jenkins Controller on Ubuntu EC2
```bash
docker run -d --name jenkins --restart unless-stopped \
  -p 8080:8080 -p 50000:50000 \
  -e JAVA_OPTS="-Xmx1024m -Xms512m" \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:lts
```

### 2. Install Plugins & Docker CLI Inside Controller
```bash
docker exec -u 0 jenkins jenkins-plugin-cli --plugins docker-workflow docker-plugin git
docker exec -u 0 jenkins apt-get update && docker exec -u 0 jenkins apt-get install -y docker.io
docker exec -u 0 jenkins chmod 666 /var/run/docker.sock
docker restart jenkins
```

### 3. Configure Jenkins Pipeline Job
1. Open `http://<EC2-PUBLIC-IP>:8080` and create a **Pipeline** job.
2. Under **Pipeline -> Definition**, choose **Pipeline script from SCM**.
3. Set **SCM** to **Git** and enter: `https://github.com`
4. Set **Branch Specifier** to `*/main` and **Script Path** to `Jenkinsfile`.
5. Click **Save** and **Build Now**.

---

## Troubleshooting Lessons Learned
* **Executor Allocation:** Configured the Jenkins Built-In Node with `2` executors to schedule pipeline orchestration tasks.
* **EBS Volume Sizing & Memory Management:** Added swap memory and expanded the EC2 root EBS volume to accommodate Docker image pulls (`node:16-alpine`) without triggering Jenkins disk-space node lockouts.
