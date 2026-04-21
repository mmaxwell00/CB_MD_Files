# CI Component Interaction Diagrams

## Repository Flow and Component Interactions

### Git Repository Flow Table

| Repository                   | Triggered By                            | Calls/Uses                                                              | Purpose                                                          | Key Components                     |
|------------------------------|-----------------------------------------|-------------------------------------------------------------------------|------------------------------------------------------------------|------------------------------------|
| **jenkins-shared-library**   | jenkinsfile-library                     | * All \*-as-code repositories<br/>* jenkins-singleton-config            | Core pipeline logic and reusable modules                         | vars/*.groovy, src/test/*          |
| **jenkinsfile-library**      | GitLab webhook on code push, entrypoint | * jenkins-shared-library@version<br/>* jenkins-singleton-config@version | Pipeline entry points and templates                              | templates/`<workflow>`/Jenkinsfile |
| **jenkins-singleton-config** | All Jenkinsfiles                        | -                                                                       | Globally share values and configuration by determining them once | Configuration settings             |
| **k8s-build-agents**         | All Jenkinsfiles through build agents   | -                                                                       | Container images for build execution                             | Docker images with tools           |
| **security-as-code**         | jenkins-shared-library                  | -                                                                       | Security scanning and validation rules                           | Security policies                  |
| **end-of-life-as-code**      | jenkins-shared-library                  | -                                                                       | End Of Life component detection                                  | EOL policies                       |
| **policy-as-code**           | jenkins-shared-library                  | -                                                                       | Policy enforcement                                               | Compliance rules                   |
| **configuration-as-code**    | jenkins-shared-library                  | -                                                                       | Configuration management to enforce standards                    | Config templates                   |

### Pipeline Flow for Most Common Workflows

```mermaid
sequenceDiagram
    participant GL as GitLab Repository
    participant JC as Jenkins Controller
    participant JSC as jenkins-singleton-config
    participant JSL as jenkins-shared-library
    participant K8S as K8s Build Agent
    participant EXT as External Tools

    GL->>JC: 1. Webhook on code push
    JC->>JSC: 2. Load Library jenkins-singleton-config
    JC->>JSL: 3. Load jenkins-shared-library version
    JC->>K8S: 4. Create pod with containers
    
    Note over K8S: Pod contains: gradle, oci, sbom, helm, jfrog, spectral containers
    
    K8S->>JSL: 5. gitWorkflow.start(gitlab_repo)
    K8S->>JSL: 6. runtimeContext.init()
    K8S->>JSL: 7. auditRecord.init()
    K8S->>JSL: 8. gitlabTool.updateGitlabStatus('running')
    K8S->>JSL: 9. complianceValidator.validate()
    K8S->>JSL: 10. spectral.validate()
    K8S->>JSL: 11. gradleWorkflow.start()
    K8S->>JSL: 12. containerWorkflow.start()
    K8S->>JSL: 13. jobTriggers.trigger()
    K8S->>JSL: 14. gitlabTool.updateGitlabStatus('success')
    K8S->>EXT: 15. Publish artifacts, send notifications
```

### Component Interaction Matrix (workflows component usage)

| Component              | gitWorkflow | gradleWorkflow | containerWorkflow | complianceValidator | spectral | auditRecord |
|------------------------|-------------|----------------|-------------------|---------------------|----------|-------------|
| **gitTool**            | ✓           | ✓              | ✓                 | -                   | -        | ✓           |
| **buildagent**         | ✓           | ✓              | ✓                 | -                   | -        | -           |
| **envVars**            | ✓           | ✓              | ✓                 | ✓                   | ✓        | ✓           |
| **utils**              | ✓           | ✓              | ✓                 | ✓                   | ✓        | ✓           |
| **runtimeContext**     | ✓           | ✓              | ✓                 | ✓                   | -        | ✓           |
| **jenkinsProperties**  | ✓           | ✓              | -                 | -                   | -        | -           |
| **auditableArtifact**  | ✓           | ✓              | ✓                 | -                   | -        | ✓           |
| **email**              | ✓           | ✓              | ✓                 | -                   | -        | -           |
| **metricsIntegration** | ✓           | ✓              | ✓                 | -                   | -        | ✓           |

### Workflow-Specific Flows

#### Gradle Workflow

```mermaid
graph TD
    A[gradleWorkflow.start] --> B[gradle build]
    B --> C[gradle test]
    C --> D[gradle publish]
    D --> E[sonarqube scan]
    E --> F[dependency check]
    F --> G[artifact upload]
```

#### Container Workflow (uses Podman)

```mermaid
graph TD
    A[containerWorkflow.start] --> B[container build]
    B --> C[security scan]
    C --> D[vulnerability check]
    D --> E[image push]
    E --> F[SBOM generation]
    F --> G[helm package]
```

#### NodeJS Workflow (supports npm, yarn 1+, yarn 4+, pnpm)

```mermaid
graph TD
    A[nodejsWorkflow.start] --> B[npm install]
    B --> C[npm test]
    C --> D[npm build]
    D --> E[security audit]
    E --> F[package publish]
```

#### Python Workflow (uses pip)

```mermaid
graph TD
    A[pythonWorkflow.start] --> B[pip install]
    B --> C[pytest]
    C --> D[build wheel]
    D --> E[security scan]
    E --> F[package upload]
```

#### Maven Workflow

```mermaid
graph TD
    A[mavenWorkflow.start] --> B[mvn compile]
    B --> C[mvn test]
    C --> D[mvn package]
    D --> E[dependency check]
    E --> F[artifact deploy]
```

### Key Module Categories

#### Tools (Direct tool invocation)

- `gitTool.groovy` - Git operations
- `gradleTool.groovy` - Gradle commands
- `podmanTool.groovy` - Podman operations
- `helmTool.groovy` - Helm operations
- `gitlabTool.groovy` - GitLab API interactions

#### Workflows (Orchestrate multiple modules)

- `gradleWorkflow.groovy` - Complete Gradle build process
- `containerWorkflow.groovy` - Container build and publish
- `nodejsWorkflow.groovy` - Node.js build process
- `pythonWorkflow.groovy` - Python build process
- `mavenWorkflow.groovy` - Maven build process

#### Modules (Specific functionality)

- `scantron.groovy` - Security scanning
- `sonarqube.groovy` - Code quality analysis
- `spectral.groovy` - API specification validation
- `complianceValidator.groovy` - Compliance checking
- `auditableArtifact.groovy` - Audit trail management

#### Shared Utilities

- `envVars.groovy` - Environment variable management with defaults
- `utils.groovy` - Common utility functions
- `runtimeContext.groovy` - Pipeline context management
- `buildagent.groovy` - Build agent configuration

### Pipeline Type Variations (jenkinsfile-library)

| Pipeline Type       | Entry Point                | Primary Workflow                   | Container Images         |
|---------------------|----------------------------|------------------------------------|--------------------------|
| gradle              | gradle/Jenkinsfile         | gradleWorkflow                     | gradle, oci, helm, jfrog |
| gradle-publish-only | gradle-publish/Jenkinsfile | gradleWorkflow (publish only)      | gradle, jfrog            |
| gradle-container    | gradle-docker/Jenkinsfile  | gradleWorkflow + containerWorkflow | gradle, oci, helm        |
| nodejs-container    | npm/Jenkinsfile            | nodejsWorkflow                     | nodejs, oci, helm        |
| python-container    | python-docker/Jenkinsfile  | pythonWorkflow + containerWorkflow | python, oci, helm        |
| maven               | maven/Jenkinsfile          | mavenWorkflow                      | maven, oci, helm         |
| container           | container/Jenkinsfile      | containerWorkflow                  | oci, helm                |
| helm-generic        | helm-generic/Jenkinsfile   | helmWorkflow                       | helm, jfrog              |

### External System Integration Points

```mermaid
graph TB
    subgraph "FedCI Core"
        JSL[jenkins-shared-library]
        JFL[jenkinsfile-library]
        K8S[k8s-build-agents]
    end
    
    subgraph "Security & Compliance"
        SAC[security-as-code]
        EOL[end-of-life-as-code]
        PAC[policy-as-code]
    end
    
    subgraph "External Systems"
        GL[GitLab]
        AF[Artifactory]
        SQ[SonarQube]
        EF[ElectricFlow]
        AWS[AWS Services]
        SPEC[Spectral]
    end
    
    JSL -->|API calls| GL
    JSL -->|Artifact upload| AF
    JSL -->|Code analysis| SQ
    JSL -->|Deployment| EF
    JSL -->|Cloud resources| AWS
    JSL -->|API validation| SPEC
    JSL -->|Security policies| SAC
    JSL -->|EOL checking| EOL
    JSL -->|Compliance rules| PAC
```

This document provides a comprehensive view of how all the CI components interact and the flow between different git
repositories in the FedCI ecosystem.