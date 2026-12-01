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
|  - Runs: `mvn clean package`      |  |  - Runs: `npm install && build`|
|  - Compiles Java -> .jar/.war     |  |  - Bundles React/Angular UI    |
|  - Auto-destroyed after stage     |  |  - Auto-destroyed after stage  |
+-----------------------------------+  +--------------------------------+
