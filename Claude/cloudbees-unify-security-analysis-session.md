# CloudBees Unify Security Analysis Session
**Date:** February 17, 2026
**Organization:** Unify Golden Demos
**Focus:** Security vulnerability analysis and DevSecOps skill development

---

## Session Overview

This session covered three main topics:
1. Identifying components with very high vulnerabilities across the Unify Golden Demos organization
2. Discussion of DevSecOps skills to develop
3. Detailed vulnerability analysis of the mmaxwell sub-organization

---

## Part 1: Components with Very High Vulnerabilities

### Organization Analyzed
- **Name:** unify-golden-demos
- **ID:** 817512df-9fed-417c-9e84-f829d0c33bae

### Components with VERY_HIGH Severity Vulnerabilities

The following components have very high severity vulnerabilities (number in parentheses indicates count):

1. **hackers-organized-oct30** (11)
2. **full-test-hackersorg** (11)
3. **gam-hackers-org-nov** (10)
4. **naisan-demo1** (11)
5. **ldtest-hackersorg** (11)
6. **ld-hackers-dec-1** (11)
7. **hacker-golden5** (11)
8. **ldtest3-hackersorg** (11)
9. **lddemo-unify** (11)
10. **ldtest-mcp** (11)
11. **ldtest2-hackersorg** (11)
12. **hackers-klee-sedemo3** (11)
13. **ld-feb-hackers-web** (9)
14. **ld-hackers-ecr2-web** (9)
15. **ld-hackers-web-aws** (2)
16. **sd-hackers-api** (1)

### Key Findings
- Most components with very high vulnerabilities contain 11 issues
- Primary scanners detecting these issues: Grype and Trivy
- Many components also have additional HIGH, MEDIUM, and LOW severity findings

---

## Part 2: DevSecOps Skills to Develop

### Core Technical Skills

#### Security Skills
- Vulnerability management and remediation
- Security scanning tools (SAST, DAST, SCA, container scanning)
- Threat modeling and risk assessment
- Secrets management (Vault, AWS Secrets Manager)
- Security compliance frameworks (SOC 2, ISO 27001, GDPR)
- Penetration testing basics
- CVE analysis and prioritization

#### Development Skills
- Programming/scripting (Python, Go, Bash, JavaScript)
- Git and version control workflows
- Code review practices with security focus
- Secure coding principles (OWASP Top 10)
- API security

#### Operations/Infrastructure
- CI/CD pipeline design and implementation
- Container security (Docker, Kubernetes)
- Infrastructure as Code (Terraform, CloudFormation)
- Cloud platforms (AWS, Azure, GCP)
- Monitoring and observability (Prometheus, Grafana, ELK)
- Incident response and forensics

### Security Tools Expertise

**SAST:** SonarQube, Checkmarx, Semgrep
**DAST:** OWASP ZAP, Burp Suite
**SCA:** Snyk, Dependabot, Grype, Trivy
**Container Scanning:** Trivy, Anchore, Clair
**IaC Security:** Checkov, tfsec, Terrascan
**Secrets Detection:** Gitleaks, TruffleHog

### Automation Skills

**CI/CD Security Integration:**
- Security gates in pipelines
- Automated vulnerability scanning
- Policy-as-code enforcement
- Automated compliance checks
- Security test automation

**Custom Tooling:**
- Build security automation scripts
- Create security dashboards
- Develop security metrics collection
- Automate remediation workflows

### Soft Skills
- Cross-team collaboration (Dev, Ops, Security)
- Risk communication to non-technical stakeholders
- Security advocacy and training
- Incident management and communication
- Documentation and knowledge sharing

### Emerging Areas
- Supply chain security (SBOM, provenance)
- Zero trust architecture
- Runtime security monitoring
- Cloud-native security patterns
- AI/ML security considerations

### Recommended Certifications
- CISSP (Certified Information Systems Security Professional)
- CEH (Certified Ethical Hacker)
- OSCP (Offensive Security Certified Professional)
- AWS/Azure/GCP Security certifications
- CKS (Certified Kubernetes Security Specialist)
- GIAC Security Essentials (GSEC)

---

## Part 3: Claude Code Skills for DevSecOps

### Recommended Skill Files to Create

#### Vulnerability Management Skills

**`/vuln-triage`**
- Analyze vulnerability scan results and prioritize by severity, exploitability, and business impact
- Cross-reference with active exploits and CISA KEV
- Generate remediation recommendations
- Create tickets with context and fix suggestions

**`/vuln-remediate`**
- Automatically fix common vulnerabilities (outdated deps, insecure configs)
- Update dependency versions with compatibility checks
- Apply security patches across repositories
- Run tests after fixes to ensure nothing breaks

**`/sbom-analyze`**
- Generate and analyze Software Bill of Materials
- Identify supply chain risks
- Check for known malicious packages
- Track dependency licenses and compliance

#### Security Scanning Skills

**`/security-scan`**
- Run comprehensive security scans (SAST, SCA, secrets, IaC)
- Aggregate results from multiple tools
- Filter false positives based on learned patterns
- Generate executive summary with risk scores

**`/secrets-audit`**
- Scan codebase for leaked secrets and credentials
- Check for hardcoded passwords, API keys, tokens
- Validate secrets rotation policies
- Suggest secrets management solutions

**`/container-security`**
- Scan container images for vulnerabilities
- Check base image security and best practices
- Analyze Dockerfile for security issues
- Recommend hardened alternatives

#### Compliance & Policy Skills

**`/compliance-check`**
- Verify infrastructure against compliance frameworks
- Generate compliance reports
- Identify non-compliant resources
- Suggest remediation steps

**`/policy-validate`**
- Check IaC against security policies
- Validate Kubernetes manifests for security misconfigurations
- Enforce least privilege principles
- Check network policies and firewall rules

**`/security-baseline`**
- Audit systems against CIS benchmarks
- Check cloud resource configurations
- Validate IAM policies and permissions
- Generate baseline compliance report

#### Incident Response Skills

**`/incident-investigate`**
- Analyze logs for security incidents
- Identify indicators of compromise (IOCs)
- Trace attack patterns
- Generate incident timeline

**`/incident-report`**
- Generate structured incident reports
- Document findings, impact, and remediation
- Create post-mortem analysis
- Track action items

**`/threat-hunt`**
- Search for threats across logs and systems
- Query SIEM/security tools
- Correlate events across multiple sources
- Generate threat intelligence reports

#### Pipeline & Automation Skills

**`/secure-pipeline`**
- Analyze CI/CD pipelines for security gaps
- Add security gates and checks
- Implement policy enforcement
- Configure security tool integrations

**`/deploy-secure`**
- Validate deployments meet security requirements
- Check for security regressions
- Verify secrets are properly managed
- Ensure secure deployment practices

**`/security-gates`**
- Implement automated security approval gates
- Check vulnerability thresholds
- Validate security test coverage
- Enforce security policies before deployment

#### Configuration & Hardening Skills

**`/harden-config`**
- Apply security hardening to systems and services
- Configure security settings for cloud resources
- Implement least privilege access
- Set up monitoring and alerting

**`/secure-iac`**
- Review and secure Terraform/CloudFormation
- Add security controls to infrastructure code
- Implement security best practices
- Add compliance tagging

**`/k8s-secure`**
- Audit Kubernetes clusters for misconfigurations
- Apply pod security policies/standards
- Configure RBAC properly
- Set up network policies

#### Reporting & Metrics Skills

**`/security-metrics`**
- Calculate security KPIs (MTTR, vulnerability trends)
- Generate security dashboards
- Track remediation progress
- Create executive summaries

**`/risk-report`**
- Assess overall security posture
- Prioritize risks by business impact
- Generate risk register
- Track risk treatment progress

**`/security-dashboard`**
- Aggregate data from multiple security tools
- Visualize security trends
- Track SLA compliance
- Generate stakeholder reports

#### Code Security Skills

**`/code-review-security`**
- Perform security-focused code reviews
- Identify common vulnerability patterns
- Check for OWASP Top 10 issues
- Suggest secure alternatives

**`/dependency-audit`**
- Audit dependencies for vulnerabilities
- Check for outdated packages
- Identify license compliance issues
- Suggest safe upgrade paths

**`/api-security`**
- Analyze APIs for security issues
- Check authentication/authorization
- Validate input validation
- Test for common API vulnerabilities

---

## Part 4: Detailed Analysis - mmaxwell Sub-Organization

### Organization Details
- **Sub-Org Name:** mmaxwell
- **Sub-Org ID:** d1ecd934-9e0a-4081-aefd-049e8bc08cd7
- **Parent Org:** unify-golden-demos
- **Components:** 2

### Components Overview

1. **golden-demo-mmaxwell**
   - **ID:** 6c7a8c41-bbf3-4911-a7f3-016eb52e8ee7
   - **Repository:** https://github.com/cb-golden-demo-org/golden-demo-mmaxwell.git
   - **Branch:** main
   - **Total HIGH Vulnerabilities:** 24
   - **SLA Status:** BREACHED

2. **hacker-golden8**
   - **ID:** 374db563-b54f-49f6-9553-e6ba3f299afc
   - **Repository:** https://github.com/cb-golden-demo-org/hacker-golden8.git
   - **Branch:** main
   - **Total HIGH Vulnerabilities:** 24
   - **SLA Status:** BREACHED

### Vulnerability Summary

Both components have **identical vulnerability patterns** with:
- **0 VERY_HIGH** severity issues
- **24 HIGH** severity issues
- All issues have **BREACHED SLA** (due dates: Dec 25-26, 2025)

### Detailed Vulnerability Breakdown

#### 1. Secrets Exposure (2 issues)
**Scanner:** Gitleaks Scanner
**Test Code:** GLS_0129

- **Generic API Key in `/.env.test#L2`**
  - Severity: HIGH
  - First Identified: Nov 20-21, 2025
  - Triage Status: UNREVIEWED

- **Generic API Key in `/.env.local#L2`**
  - Severity: HIGH
  - First Identified: Nov 20-21, 2025
  - Triage Status: UNREVIEWED (golden-demo-mmaxwell) / FIX_REQUIRED (hacker-golden8)

**Impact:** Exposed API keys in environment files could lead to unauthorized access

---

#### 2. Kubernetes Security Issues (19 issues)
**Scanner:** Checkov IAC
**Affected File:** `/k8s/base/deployment.yaml#L1-L28`

##### Resource Management (4 issues)

**CKV_K8S_11 - CPU limits should be set**
- Severity: HIGH
- Impact: Without CPU limits, containers can consume unlimited CPU resources, affecting cluster stability

**CKV_K8S_10 - CPU requests should be set**
- Severity: HIGH
- Impact: Kubernetes scheduler cannot properly allocate pods without CPU requests

**CKV_K8S_13 - Memory limits should be set**
- Severity: HIGH
- Impact: Containers without memory limits can cause OOM issues on nodes

**CKV_K8S_12 - Memory requests should be set**
- Severity: HIGH
- Impact: Improper pod scheduling and resource allocation

##### Security Context (4 issues)

**CKV_K8S_29 - Apply security context to your pods and containers**
- Severity: HIGH
- Impact: Missing pod-level security context allows unnecessary privileges

**CKV_K8S_30 - Apply security context to your containers**
- Severity: HIGH
- Impact: Missing container-level security context increases attack surface

**CKV_K8S_20 - Containers should not run with allowPrivilegeEscalation**
- Severity: HIGH
- Impact: Allows processes to gain more privileges than parent process

**CKV_K8S_23 - Minimize the admission of root containers**
- Severity: HIGH
- Impact: Running as root increases risk if container is compromised

**CKV_K8S_40 - Containers should run as a high UID to avoid host conflict**
- Severity: HIGH
- Impact: Low UIDs can conflict with host system users

##### Network & Access Control (4 issues)

**CKV2_K8S_6 - Minimize the admission of pods which lack an associated NetworkPolicy**
- Severity: HIGH
- Impact: No network segmentation, all pods can communicate freely

**CKV_K8S_38 - Ensure that Service Account Tokens are only mounted where necessary**
- Severity: HIGH
- Impact: Unnecessary access to Kubernetes API via service account tokens

**CKV_K8S_28 - Minimize the admission of containers with the NET_RAW capability**
- Severity: HIGH
- Impact: NET_RAW capability allows packet sniffing and spoofing

**CKV_K8S_37 - Minimize the admission of containers with capabilities assigned**
- Severity: HIGH
- Impact: Excessive Linux capabilities increase privilege

##### Image Security (2 issues)

**CKV_K8S_14 - Image Tag should be fixed - not latest or blank**
- Severity: HIGH
- Impact: Using "latest" tag leads to unpredictable deployments

**CKV_K8S_43 - Image should use digest**
- Severity: HIGH
- Impact: Without digest, image content can change even with same tag

##### Hardening & Health (4 issues)

**CKV_K8S_31 - Ensure that the seccomp profile is set to docker/default or runtime/default**
- Severity: HIGH
- Impact: Missing seccomp profile allows all system calls

**CKV_K8S_22 - Use read-only filesystem for containers where possible**
- Severity: HIGH
- Impact: Writable filesystem increases attack surface

**CKV_K8S_8 - Liveness Probe Should be Configured**
- Severity: HIGH
- Impact: Kubernetes cannot detect and restart unhealthy containers

**CKV_K8S_9 - Readiness Probe Should be Configured**
- Severity: HIGH
- Impact: Traffic may be routed to containers not ready to serve

---

#### 3. Docker Security Issues (3 issues)
**Scanner:** Checkov IAC
**Affected File:** `/Dockerfile`

**CKV_DOCKER_2 - Ensure that HEALTHCHECK instructions have been added to container images**
- Location: `/Dockerfile#L1-L16`
- Severity: HIGH
- Impact: Container orchestrators cannot determine container health

**CKV_DOCKER_3 - Ensure that a user for the container has been created**
- Location: `/Dockerfile#L1-L16`
- Severity: HIGH
- Impact: Container runs as root by default

**CKV_DOCKER_9 - Ensure that APT isn't used**
- Location: `/Dockerfile#L3`
- Severity: HIGH
- Impact: APT package manager can leave residual files and increase image size

---

## Remediation Priorities

### Critical (Immediate Action Required)

1. **Remove exposed secrets from repository**
   - Rotate all API keys found in `.env.test` and `.env.local`
   - Add these files to `.gitignore`
   - Use secrets management solution (e.g., Kubernetes Secrets, Vault)
   - Scan git history and remove leaked secrets

2. **Configure Kubernetes security contexts**
   - Set `runAsNonRoot: true`
   - Set `runAsUser` to high UID (>10000)
   - Set `allowPrivilegeEscalation: false`
   - Drop all capabilities and add back only required ones

3. **Implement container hardening**
   - Create non-root user in Dockerfile
   - Set read-only root filesystem
   - Add HEALTHCHECK instruction

### High Priority (Within 7 Days)

4. **Configure resource limits and requests**
   - Set appropriate CPU/memory requests and limits
   - Use vertical pod autoscaling for recommendations

5. **Implement network policies**
   - Create NetworkPolicy resources for pod segmentation
   - Follow principle of least privilege for network access

6. **Fix image references**
   - Use specific version tags instead of "latest"
   - Use image digests for immutability
   - Implement image scanning in CI/CD

7. **Add health checks**
   - Configure liveness probes
   - Configure readiness probes
   - Configure startup probes if needed

### Medium Priority (Within 30 Days)

8. **Disable automatic service account token mounting**
   - Set `automountServiceAccountToken: false` unless needed
   - Use dedicated service accounts with minimal RBAC

9. **Implement seccomp profiles**
   - Use runtime/default seccomp profile
   - Consider custom profiles for sensitive workloads

10. **Drop NET_RAW capability**
    - Explicitly drop NET_RAW in security context
    - Review and minimize all Linux capabilities

---

## Example Remediation Code

### Kubernetes Deployment Security Hardening

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secure-app
spec:
  template:
    spec:
      # Disable automatic service account token mounting
      automountServiceAccountToken: false

      # Pod-level security context
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        fsGroup: 10001
        seccompProfile:
          type: RuntimeDefault

      containers:
      - name: app
        image: myapp:v1.2.3@sha256:abc123...  # Use digest

        # Resource limits and requests
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi

        # Container-level security context
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          runAsNonRoot: true
          runAsUser: 10001
          capabilities:
            drop:
            - ALL

        # Health checks
        livenessProbe:
          httpGet:
            path: /healthz
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10

        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5

        # Mount writable directories as needed
        volumeMounts:
        - name: tmp
          mountPath: /tmp
        - name: cache
          mountPath: /app/cache

      volumes:
      - name: tmp
        emptyDir: {}
      - name: cache
        emptyDir: {}
```

### Dockerfile Security Hardening

```dockerfile
# Use specific base image version
FROM node:18.19.0-alpine3.18

# Create non-root user
RUN addgroup -g 10001 appgroup && \
    adduser -D -u 10001 -G appgroup appuser

# Install dependencies as root
RUN apk add --no-cache ca-certificates && \
    rm -rf /var/cache/apk/*

# Set working directory
WORKDIR /app

# Copy application files
COPY --chown=appuser:appgroup package*.json ./
RUN npm ci --only=production && \
    npm cache clean --force

COPY --chown=appuser:appgroup . .

# Switch to non-root user
USER appuser

# Add healthcheck
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node healthcheck.js || exit 1

# Expose port
EXPOSE 8080

# Start application
CMD ["node", "server.js"]
```

### NetworkPolicy Example

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: app-network-policy
spec:
  podSelector:
    matchLabels:
      app: myapp
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: database
    ports:
    - protocol: TCP
      port: 5432
  - to:  # Allow DNS
    - namespaceSelector:
        matchLabels:
          name: kube-system
    ports:
    - protocol: UDP
      port: 53
```

---

## Next Steps

1. **Immediate Actions:**
   - Rotate all exposed API keys
   - Remove secrets from git history
   - Implement secrets management solution

2. **Short-term (This Sprint):**
   - Apply Kubernetes security context fixes
   - Update Dockerfiles with non-root users
   - Implement resource limits

3. **Medium-term (Next Sprint):**
   - Implement NetworkPolicies
   - Add health checks to all containers
   - Update image references to use digests

4. **Long-term (Next Quarter):**
   - Implement automated security scanning in CI/CD
   - Create Claude Code skills for automated remediation
   - Establish security baseline and policy enforcement
   - Train team on secure Kubernetes practices

---

## References

- **CloudBees Unify Security Center:** Check component security dashboards
- **CIS Kubernetes Benchmark:** https://www.cisecurity.org/benchmark/kubernetes
- **OWASP Kubernetes Security Cheat Sheet:** https://cheatsheetseries.owasp.org/cheatsheets/Kubernetes_Security_Cheat_Sheet.html
- **Pod Security Standards:** https://kubernetes.io/docs/concepts/security/pod-security-standards/

---

**Session End**
Document created: February 17, 2026
