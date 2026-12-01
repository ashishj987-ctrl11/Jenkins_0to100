# Project 01: Ephemeral Docker Agent CI/CD Pipeline

## 1. High-Level Architecture

```text
+-------------------+      SCM Checkout         +------------------------------------+

|   GitHub Repo     | ------------------------> |    Jenkins Controller (Docker)     |
| (Jenkins_0to100)  |                           |  - Reads Jenkinsfile from main     |
+-------------------+                           |  - Connects via /var/run/docker.sock
                                                +------------------------------------+
                                                                  |
                                                1. Spawns Isolated Container (`docker run`)
                                                                  v
                                                +------------------------------------+

                                                |   Ephemeral Docker Build Agent     |
                                                |  - Runs Build & Tests inside       |
                                                |    clean container environment     |
                                                |  - Archives Artifacts              |
                                                +------------------------------------+
                                                                  |
                                                2. Destroys Container (`docker rm -f`)
                                                                  v
                                                +------------------------------------+

                                                |    Clean Host & Stored Artifact    |
                                                +------------------------------------+
```

## 2. Architectural Thesis: Why Ephemeral Docker Build Agents?
* **Eliminating Dependency Conflicts:** Different microservices require incompatible runtime versions (e.g., Node 18 vs. Node 20, Python 3.9 vs. 3.12). Running builds inside short-lived Docker containers isolates every pipeline cleanly without polluting the Jenkins Master server.
* **Deterministic Reproducibility:** Every build starts from an immutable container image, guaranteeing identical behavior across local developer laptops, CI runners, and production.
* **Resource & Security Hygiene:** Automatic post-build teardown (`docker stop` + `docker rm -f --volumes`) frees compute resources immediately and ensures no leftover build artifacts or secrets persist on disk.

## 3. Enterprise Standards Applied
* **Declarative Pipeline-as-Code (`Jenkinsfile`):** Version-controlled pipeline stages stored alongside application source code.
* **Artifact Archiving & Fingerprinting:** Preserves verified build outputs (`archiveArtifacts`) with cryptographic fingerprints for auditability.
* **Memory-Bounded Controller:** Jenkins runs with explicit JVM heap limits (`-Xmx512m`) and swap backing to prevent OOMKills under concurrent loads.

## 4. Commands & Configuration Used

| Command / Setting | Purpose & Why It Is Used |
| :--- | :--- |
| `-v /var/run/docker.sock:/var/run/docker.sock` | Mounts the host Docker daemon socket into the Jenkins container so Jenkins can spawn sibling build agent containers. |
| `Lightweight checkout: unchecked` | Ensures Jenkins performs a full Git clone from `*/main` to reliably locate `Jenkinsfile`. |
| `archiveArtifacts` (Post Action) | Saves generated build files inside Jenkins build history for download or downstream deployment. |
| `docker stop` & `docker rm -f --volumes` | Automatically executed by Jenkins Docker Pipeline plugin to clean up ephemeral build containers after execution. |
