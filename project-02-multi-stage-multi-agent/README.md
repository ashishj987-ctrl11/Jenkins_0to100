# Project 02: Multi-Stage, Multi-Agent CI Pipeline (Maven + Node.js)

## High-Level Architecture

```text
+-----------------------------------------------------------------------+

|                     Jenkins Controller (agent none)                   |
|   * Does NOT run any build tools directly on the master server        |
+-----------------------------------------------------------------------+
                   │                                  │
       Stage 1: Back-end (Java)           Stage 2: Front-end (JS)
                   ▼                                  ▼
+-----------------------------------+  +--------------------------------+

|   Docker Agent 1: Maven Container |  |  Docker Agent 2: Node Container|
|  - Image: maven:3.9-eclipse-temurin  |  - Image: node:20-alpine       |
|  - Runs: `mvn clean package`      |  |  - Runs: `npm ci && build`     |
|  - Compiles Java -> .jar/.war     |  |  - Bundles React/Angular UI    |
|  - Auto-destroyed after stage     |  |  - Auto-destroyed after stage  |
+-----------------------------------+  +--------------------------------+
```

## Architectural Thesis: Why `agent none` + Per-Stage Docker Agents?
* **Polyglot Microservice Support:** Modern full-stack applications combine different languages (Java Spring Boot back-end + React/Node.js front-end). Using `agent none` at the top level lets each stage pull only the exact runtime container it needs.
* **Zero Controller Bloat:** Neither Java/Maven nor Node.js/npm is installed on the Jenkins Master VM, preventing version conflicts and keeping the controller lightweight.
* **Isolated Clean Environments:** Each container starts fresh and is automatically destroyed right after its stage completes, preventing dependency clashes between builds.

## Key Tools & Commands Explained

| Tool / Command | Purpose & Why It Is Used |
| :--- | :--- |
| `agent none` | Disables a global pipeline workspace so each stage provisions its own ephemeral Docker container. |
| `mvn --version` / `mvn clean package` | Verifies Apache Maven inside the Java container; in real projects, compiles Java code, runs unit tests, and packages the `.jar` artifact. |
| `node --version` / `npm --version` | Verifies Node.js and Node Package Manager inside the Alpine container. |
| `npm ci` / `npm install` | Installs front-end dependencies into `node_modules/` before running `npm test` or `npm run build`. |

