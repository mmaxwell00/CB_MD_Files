# CI Architecture Diagrams

This document provides visual representations of TIAA's Federated-CI pipeline architecture based on the current jenkins-shared-library implementation.

## 1. Overall CI Pipeline Architecture

```mermaid
flowchart TD
    A[Git Commit] --> B[Jenkins Multibranch Pipeline]
    B --> C[K8s Build Agent Selection]
    C --> D[Build Configuration Loading]
    D --> E[Environment Setup]
    E --> F[Workflow Selection]
    
    F --> G[Gradle Workflow]
    F --> H[NodeJS Workflow]
    F --> I[Python Workflow]
    F --> J[Maven Workflow]
    F --> K[Container Workflow]
    F --> L[Helm Workflow]
    
    G --> M[Security & Compliance]
    H --> M
    I --> M
    J --> M
    K --> M
    L --> M
    
    M --> N[Artifact Publishing]
    N --> O[Audit & Telemetry]
    O --> P[Deployment Triggers]
    
    subgraph "Security Gates"
        M --> Q[SAST Scan - Snyk]
        M --> R[SBOM Generation]
        M --> S[Container Security - Prisma Cloud]
        M --> T[Code Quality - SonarQube]
        M --> U[Base Image Validation]
        M --> V[End-of-Life Checks]
    end
    
    subgraph "Artifact Repositories"
        N --> W[Artifactory - Binaries]
        N --> X[Artifactory - Containers]
        N --> Y[Artifactory - Helm Charts]
        N --> Z[Artifactory - NPM Packages]
    end
```

## 2. Module Pattern Classification

```mermaid
flowchart TD
    subgraph "Tool Modules"
        A1[artifactoryTool]
        A2[gitTool]
        A3[gradleTool]
        A4[helmTool]
        A5[jfrogTool]
        A6[mavenTool]
        A7[npmTool]
        A8[podmanTool]
        A9[pythonTool]
        A10[sonarTool]
        A11[spectralTool]
        A12[gitlabTool]
        A13[cloudBeesFlowTool]
    end
    
    subgraph "Workflow Modules"
        B1[gradleWorkflow]
        B2[nodeJsWorkflow]
        B3[pythonWorkflow]
        B4[mavenWorkflow]
        B5[containerWorkflow]
        B6[helmWorkflow]
        B7[helmGenericWorkflow]
        B8[gitWorkflow]
        B9[sbomWorkflow]
        B10[snykWorkflow]
        B11[broadcastEventsWorkflow]
        B12[subscribeToEventsWorkflow]
        B13[cloudBeesFlowWorkflow]
    end
    
    subgraph "Core Modules"
        C1[utils]
        C2[envVars]
        C3[buildConfiguration]
        C4[runtimeContext]
        C5[validation]
        C6[templates]
        C7[textUtils]
        C8[mathUtils]
        C9[observerUtils]
        C10[consoleOutputUtils]
        C11[jenkinsModel]
        C12[jenkinsProperties]
        C13[jobTriggers]
    end
    
    subgraph "Security & Compliance"
        D1[securityAsCode]
        D2[securityAsCodeConfig]
        D3[policyAsCodeConfig]
        D4[endOfLifeAsCode]
        D5[endOfLifeConfig]
        D6[containerSecurityScanner]
        D7[baseImage]
        D8[complianceValidator]
        D9[fedCiValidations]
        D10[rktValidations]
        D11[spectral]
    end
    
    subgraph "Integration & Data"
        E1[auditableArtifact]
        E2[auditRecord]
        E3[cmdbData]
        E4[cmdbGradleValidation]
        E5[cmdbOpenshift4YmlValidation]
        E6[ethosSupport]
        E7[metricsIntegration]
        E8[ciConfigAsCode]
        E9[crossTeamCollaboration]
        E10[systemTeamUtils]
        E11[externalEnvironments]
    end
    
    subgraph "Configuration & Automation"
        F1[sonarConfig]
        F2[sonarScanner]
        F3[artifactoryUtils]
        F4[buildagent]
        F5[babysitters]
        F6[fedCiAutomations]
        F7[selfModifyingCode]
        F8[email]
    end
```

## 3. Git Workflow Pattern

```mermaid
flowchart TD
    A[Git Repository] --> B[Branch Detection]
    B --> C{Branch Type?}
    
    C -->|main/master| D[Production Flow]
    C -->|release/*| E[Release Flow]
    C -->|feature/*| F[Feature Flow]
    C -->|hotfix/*| G[Hotfix Flow]
    
    D --> H[Full Security Scans]
    E --> H
    F --> I[Standard Security Scans]
    G --> H
    
    H --> J[Version Strategy - Semantic]
    I --> K[Version Strategy - Branch-based]
    
    J --> L[Artifact Publishing]
    K --> M[Artifact Staging]
    
    L --> N[Production Deployment]
    M --> O[Development Deployment]
    
    subgraph "Git Operations"
        P[gitTool.checkout]
        Q[gitTool.tag]
        R[gitTool.commit]
        S[gitWorkflow.start]
    end
    
    subgraph "Version Management"
        T[utils.setBuildEnv]
        U[utils.isMainBranch]
        V[utils.isPublish]
    end
```

## 4. Build Configuration Hierarchy

```mermaid
flowchart TD
    A[build_config.yaml] --> B[buildConfiguration.load]
    B --> C[Configuration Validation]
    C --> D[Runtime Context Setup]
    
    D --> E{Build Tool Detection}
    E -->|gradle| F[Gradle Configuration]
    E -->|nodejs| G[NodeJS Configuration]
    E -->|python| H[Python Configuration]
    E -->|maven| I[Maven Configuration]
    E -->|container| J[Container Configuration]
    
    F --> K[Version Formats]
    G --> K
    H --> K
    I --> K
    J --> K
    
    K --> L[Environment Variables]
    L --> M[Security Configuration]
    M --> N[Artifact Configuration]
    
    subgraph "Configuration Sources"
        O[Global Environment]
        P[Folder Environment]
        Q[Project Environment]
        R[Runtime Overrides]
    end
    
    O --> L
    P --> L
    Q --> L
    R --> L
    
    subgraph "Security as Code"
        S[securityAsCodeConfig]
        T[policyAsCodeConfig]
        U[endOfLifeConfig]
    end
    
    S --> M
    T --> M
    U --> M
```

## 5. Security & Compliance Pipeline

```mermaid
flowchart TD
    A[Source Code] --> B[SAST Scanning]
    B --> C[Dependency Scanning]
    C --> D[Container Security]
    D --> E[Code Quality]
    E --> F[Compliance Validation]
    
    subgraph "SAST Tools"
        G[Snyk - snykWorkflow]
        H[Spectral - spectral]
    end
    
    subgraph "Container Security"
        I[Base Image Validation - baseImage]
        J[TIAA Ratings API]
    end
    
    subgraph "Code Quality"
        L[SonarQube - sonarScanner]
        M[Quality Gates]
        N[Coverage Reports]
    end
    
    subgraph "Compliance Checks"
        O[End-of-Life - endOfLifeAsCode]
        P[CMDB Validation - cmdbData]
        Q[Policy Validation - policyAsCodeConfig]
        R[Federal Compliance - complianceValidator]
    end
    
    B --> G
    B --> H
    D --> I
    D --> J
    D --> K
    E --> L
    E --> M
    E --> N
    F --> O
    F --> P
    F --> Q
    F --> R
    
    subgraph "Security Configuration"
        S[securityAsCode.skipScans]
        T[securityAsCode.skipBuildBreaker]
        U[Security Exception Lists]
    end
    
    G --> V{Build Breaker?}
    I --> V
    L --> V
    O --> V
    
    V -->|Pass| W[Continue Pipeline]
    V -->|Fail| X[Pipeline Failure]
    V -->|Bypass| Y[Unstable Build]
```

## 6. Branch-Based Deployment Strategy

```mermaid
flowchart TD
    A[Git Branch] --> B{Branch Pattern Matching}
    
    B -->|main/master| C[Production Deployment]
    B -->|release/*| D[Staging Deployment]
    B -->|feature/*| E[Development Deployment]
    B -->|hotfix/*| F[Emergency Deployment]
    
    C --> G[Full Security Suite]
    D --> H[Standard Security Suite]
    E --> I[Basic Security Suite]
    F --> G
    
    G --> J[Artifact Publishing]
    H --> K[Artifact Staging]
    I --> L[Artifact Development]
    F --> M[Hotfix Publishing]
    
    J --> N[ElectricFlow Production]
    K --> O[ElectricFlow Staging]
    L --> P[ElectricFlow Development]
    M --> Q[ElectricFlow Emergency]
    
    subgraph "Publishing Rules"
        R[utils.isPublish]
        S[publishForBranches regex]
        T[Branch Name Validation]
    end
    
    subgraph "Deployment Triggers"
        U[cloudBeesFlowWorkflow]
        V[broadcastEventsWorkflow]
        W[jobTriggers]
    end
    
    J --> U
    K --> U
    L --> U
    M --> U
    
    U --> V
    V --> W
```

## 7. Container Workflow Pattern

```mermaid
flowchart TD
    A[Dockerfile] --> B[Base Image Validation]
    B --> C[Container Build]
    C --> D[Security Scanning]
    D --> E[SBOM Generation]
    E --> F[Container Publishing]
    
    subgraph "Build Process"
        G[podmanTool.buildImage]
        H[Build Arguments]
        I[OCI Labels]
        J[Multi-stage Builds]
    end
    
    subgraph "Security Scanning"
        K[Prisma Cloud Scan]
        L[TIAA Ratings Validation]
        M[Vulnerability Assessment]
        N[Grace Period Logic]
    end
    
    subgraph "Artifact Management"
        O[Container Registry Push]
        P[Extra Tag Processing]
        Q[Latest/Next Tag Handling]
        R[Export to TAR]
    end
    
    C --> G
    C --> H
    C --> I
    C --> J
    
    D --> K
    D --> L
    D --> M
    D --> N
    
    F --> O
    F --> P
    F --> Q
    F --> R
    
    subgraph "Configuration"
        S[containerWorkflow.start]
        T[Container Build Config]
        U[Artifactory Repositories]
        V[Image Naming Strategy]
    end
    
    A --> S
    S --> T
    T --> U
    U --> V
```

## 8. Multi-Language Support Matrix

```mermaid
flowchart TD
    A[Source Code Detection] --> B{Language Detection}
    
    B -->|Java/Gradle| C[Gradle Workflow]
    B -->|JavaScript/Node| D[NodeJS Workflow]
    B -->|Python| E[Python Workflow]
    B -->|Java/Maven| F[Maven Workflow]
    B -->|Container| G[Container Workflow]
    B -->|Helm| H[Helm Workflow]
    
    subgraph "Gradle Pipeline"
        C1[gradleTool.execute]
        C2[JUnit Reports]
        C3[Cucumber Reports]
        C4[Gradle Node Plugin]
        C5[Test Containers Support]
    end
    
    subgraph "NodeJS Pipeline"
        D1[Package Manager Detection]
        D2[npmTool.execute]
        D3[Lerna Publishing]
        D4[MFE Publishing]
        D5[NPM Registry Auth]
    end
    
    subgraph "Python Pipeline"
        E1[pythonTool.pipExecute]
        E2[Requirements Management]
        E3[Pytest Execution]
        E4[Twine Publishing]
        E5[Virtual Environment]
    end
    
    subgraph "Maven Pipeline"
        F1[mavenTool.execute]
        F2[Surefire Reports]
        F3[Integration Tests]
        F4[User Settings Support]
    end
    
    C --> C1
    C --> C2
    C --> C3
    C --> C4
    C --> C5
    
    D --> D1
    D --> D2
    D --> D3
    D --> D4
    D --> D5
    
    E --> E1
    E --> E2
    E --> E3
    E --> E4
    E --> E5
    
    F --> F1
    F --> F2
    F --> F3
    F --> F4
    
    subgraph "Common Components"
        I[SBOM Generation]
        J[Security Scanning]
        K[Sonar Analysis]
        L[Artifact Publishing]
    end
    
    C --> I
    D --> I
    E --> I
    F --> I
    
    C --> J
    D --> J
    E --> J
    F --> J
```

## 9. Environment Variable Management

```mermaid
flowchart TD
    A[Environment Variables] --> B[envVars Module]
    B --> C{Variable Type}
    
    C -->|Flags| D[Feature Flags]
    C -->|Defaults| E[Default Values]
    C -->|URLs| F[Service URLs]
    C -->|Credentials| G[Credential IDs]
    
    subgraph "Feature Flags"
        D1[isDebugEnabled]
        D2[isGitTaggingDisabled]
        D3[isAuditPublishDisabled]
        D4[isArtifactoryFileUploadDisabled]
        D5[isFedCiAutomation]
        D6[isAutomatedBroadcastDisabled]
    end
    
    subgraph "Service Configuration"
        E1[Artifactory URLs]
        E2[SonarQube URLs]
        E3[Prisma Cloud URLs]
        E4[ElectricFlow URLs]
        E5[GitLab URLs]
        E6[Confluence URLs]
    end
    
    subgraph "Security Configuration"
        F1[Credential Mappings]
        F2[API Endpoints]
        F3[Authentication Tokens]
        F4[Certificate Paths]
    end
    
    D --> D1
    D --> D2
    D --> D3
    D --> D4
    D --> D5
    D --> D6
    
    E --> E1
    E --> E2
    E --> E3
    E --> E4
    E --> E5
    E --> E6
    
    G --> F1
    G --> F2
    G --> F3
    G --> F4
    
    subgraph "Hierarchy Resolution"
        H[Global Environment]
        I[Folder Environment]
        J[Project Environment]
        K[Runtime Overrides]
    end
    
    H --> B
    I --> B
    J --> B
    K --> B
```

## 10. Artifact Publishing Flow

```mermaid
flowchart TD
    A[Build Artifacts] --> B{Artifact Type}
    
    B -->|Binary| C[Artifactory Binary Repo]
    B -->|Container| D[Artifactory Container Registry]
    B -->|NPM Package| E[Artifactory NPM Registry]
    B -->|Helm Chart| F[Artifactory Helm Repo]
    B -->|Python Package| G[Artifactory PyPI Repo]
    B -->|SBOM| H[Artifactory SBOM Repo]
    
    subgraph "Publishing Logic"
        I[utils.isPublish]
        J[Branch Pattern Matching]
        K[Version Strategy]
        L[Overwrite Protection]
    end
    
    subgraph "Artifact Metadata"
        M[Build Information]
        N[Git Metadata]
        O[Security Scan Results]
        P[Compliance Status]
    end
    
    subgraph "Publishing Tools"
        Q[artifactoryTool.uploadSingleFile]
        R[jfrogTool.execute]
        S[npmTool.publish]
        T[pythonTool.twine]
        U[podmanTool.pushImage]
    end
    
    C --> Q
    D --> U
    E --> S
    F --> R
    G --> T
    H --> Q
    
    A --> I
    I --> J
    J --> K
    K --> L
    
    A --> M
    M --> N
    N --> O
    O --> P
    
    subgraph "Audit Trail"
        V[auditableArtifact.publish]
        W[auditRecord.addRecords]
        X[Kafka Message Publishing]
        Y[Telemetry Data]
    end
    
    C --> V
    D --> V
    E --> V
    F --> V
    G --> V
    H --> V
    
    V --> W
    W --> X
    X --> Y
```

## 11. Observability & Monitoring

```mermaid
flowchart TD
    A[Pipeline Execution] --> B[Audit Data Collection]
    B --> C[Telemetry Generation]
    C --> D[Metrics Publishing]
    
    subgraph "Data Collection"
        E[auditableArtifact.initAuditInfo]
        F[auditRecord.addRecords]
        G[Build Agent Information]
        H[Tool Version Tracking]
        I[Environment Data]
    end
    
    subgraph "Telemetry Systems"
        J[Kafka Topic Publishing]
        K[Auditable Artifact API]
        L[Ping Federate Authentication]
        M[Kong API Gateway]
    end
    
    subgraph "Monitoring Integration"
        N[metricsIntegration]
        O[observerUtils]
        P[consoleOutputUtils]
        Q[systemTeamUtils]
    end
    
    B --> E
    B --> F
    B --> G
    B --> H
    B --> I
    
    C --> J
    C --> K
    C --> L
    C --> M
    
    D --> N
    D --> O
    D --> P
    D --> Q
    
    subgraph "Cross-Team Collaboration"
        R[crossTeamCollaboration]
        S[ethosSupport]
        T[Email Notifications]
        U[Incident Management]
    end
    
    D --> R
    D --> S
    D --> T
    D --> U
```

## 12. Runtime Context Management

```mermaid
flowchart TD
    A[Pipeline Start] --> B[runtimeContext.init]
    B --> C[Context Data Collection]
    C --> D[Dynamic Configuration]
    
    subgraph "Context Components"
        E[Build Agent Information]
        F[Tool Versions]
        G[Security Configuration]
        H[Base Image List]
        I[Audit Information]
        J[Gradle Startup Data]
    end
    
    subgraph "Context Operations"
        K[runtimeContext.add]
        L[runtimeContext.get]
        M[runtimeContext.set]
        N[runtimeContext.getBuildAgentsUsed]
    end
    
    C --> E
    C --> F
    C --> G
    C --> H
    C --> I
    C --> J
    
    D --> K
    D --> L
    D --> M
    D --> N
    
    subgraph "Context Consumers"
        O[auditableArtifact]
        P[securityAsCode]
        Q[containerWorkflow]
        R[Tool Modules]
    end
    
    K --> O
    L --> P
    M --> Q
    N --> R
    
    subgraph "Lifecycle Management"
        S[Context Initialization]
        T[Context Updates]
        U[Context Persistence]
        V[Context Cleanup]
    end
    
    B --> S
    D --> T
    O --> U
    R --> V
```

---

## Architecture Notes

### Module Naming Conventions
- **Tool Modules**: `<technology>Tool.groovy` - Direct tool interactions
- **Workflow Modules**: `<technology>Workflow.groovy` - Complete build workflows
- **Core Modules**: Utility and foundational functionality
- **Security Modules**: Security, compliance, and validation logic
- **Integration Modules**: External system integrations and data management

### Key Architectural Principles
1. **Separation of Concerns**: Tools vs Workflows vs Core functionality
2. **Security by Default**: All workflows include mandatory security gates
3. **Configuration Driven**: Behavior controlled via build_config.yaml
4. **Audit Trail**: Complete traceability through auditableArtifact system
5. **Multi-Language Support**: Consistent patterns across technology stacks
6. **Container-First**: Modern containerized build agents and workflows
7. **Compliance Integration**: Built-in regulatory and policy compliance

### Security Architecture
- **Defense in Depth**: Multiple security scanning layers
- **Policy as Code**: Centralized security configuration management
- **Exception Management**: Controlled bypass mechanisms with expiration
- **Vulnerability Management**: Integration with TIAA internal rating systems
- **SBOM Generation**: Software Bill of Materials for all artifacts

### Event-Driven Architecture
- Broadcasting of build events
- Cross-team collaboration support
- Automated notifications
- Metrics integration
- Audit record generation

This architecture supports TIAA's Federated-CI pipeline requirements while maintaining flexibility, security, and observability across all supported technology stacks.

## How to Update This Document

To automatically regenerate this entire document based on the current codebase, use the following command in Amazon Q:

```
@prps/CI_DIAGRAM_UPDATE_PRP.md @vars

Please analyze the current jenkins-shared-library vars directory and generate a completely updated CI_Architecture_Diagrams.md file based on the current codebase.
```

This approach:
- Loads the PRP context for structured analysis
- Analyzes all current modules in the vars directory
- Updates diagrams to reflect actual code patterns and relationships
- Maintains consistency with current architectural patterns
- Ensures all new modules and workflows are properly documented
