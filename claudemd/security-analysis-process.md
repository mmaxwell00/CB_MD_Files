# CloudBees Security Analysis Process Reference

## Investigation Workflow

### 1. Initial Setup
```bash
# Find organization
organizations_search --query "<org-name>"

# Find component
components_search --query "<component-name>"

# List recent runs
runs_list --componentId <component-id> --subOrganizationId <sub-org-id> --limit 20
```

### 2. Failure Analysis
```bash
# Get job details for failed runs
automation_jobs_list --automationId <automation-id> --componentId <component-id> --runId <run-id> --subOrganizationId <sub-org-id>

# Get logs for specific failed steps
logs_list --jobName "<job-name>" --stepId "<step-id>" --componentId <component-id> --runId <run-id> --runAttempt 1
```

### 3. Security Assessment
```bash
# Get branch information
branches_list --componentId <component-id>

# Get security issues
security_issues_open_get --branchId <branch-id> --componentId <component-id> --subOrganizationId <sub-org-id> --endpointId <endpoint-id>
```

## Common Security Gate Failure Patterns

### Vulnerability Thresholds
- **Typical Gates:** VERY HIGH < 4 OR HIGH < 6
- **Check:** Compare actual counts vs. thresholds
- **Status:** Both conditions must be met OR one condition passes

### Security Scan Tools
- **Grype/Trivy:** Container vulnerability scanning
- **Checkov IAC:** Infrastructure as Code analysis
- **Gitleaks:** Secret detection
- **Snyk:** SAST/SCA scanning

## Vulnerability Categories & Remediation

| Severity | Common Issues | Action Required |
|----------|---------------|-----------------|
| **VERY HIGH** | Code execution, prototype pollution, memory corruption | **IMMEDIATE:** Update dependencies, patch systems |
| **HIGH** | Exposed secrets, missing security controls, privilege escalation | **URGENT:** Remove secrets, harden infrastructure |
| **MEDIUM** | Library vulnerabilities, SSRF, ReDoS | **PLANNED:** Regular updates, dependency management |
| **LOW** | Minor issues, informational findings | **MAINTENANCE:** Include in regular update cycles |

## Standard Remediation Strategy

### Phase 1: Critical Security (0-24 hours)
1. **Remove exposed secrets** from code/config files
2. **Update vulnerable dependencies** with known exploits
3. **Patch critical system vulnerabilities**

### Phase 2: Infrastructure Hardening (1-7 days)
1. **Container Security:**
   - Add health checks
   - Use non-root users
   - Implement read-only filesystems
2. **Kubernetes Security:**
   - Set resource limits
   - Configure security contexts
   - Add network policies
   - Use specific image digests

### Phase 3: Process Improvements (Ongoing)
1. **Implement automated security scanning** in CI/CD
2. **Establish regular update schedules**
3. **Create security review processes**

## Analysis Checklist

### Pre-Analysis
- [ ] Identify failed component and organization
- [ ] Locate most recent failed run
- [ ] Determine failure type (security gate vs. other)

### During Analysis
- [ ] Review job execution flow
- [ ] Identify specific failed steps
- [ ] Collect security scan results
- [ ] Categorize vulnerabilities by severity

### Post-Analysis
- [ ] Create vulnerability summary table
- [ ] Prioritize remediation actions
- [ ] Document findings and recommendations
- [ ] Track security gate thresholds

## Key Investigation Points

### Security Gate Failures
1. **What triggered the gate?** (vulnerability counts, scan failures)
2. **Which tools reported issues?** (identify scan coverage gaps)
3. **Are thresholds appropriate?** (business risk vs. security posture)

### Vulnerability Assessment
1. **Exploitability:** Can vulnerabilities be exploited in current environment?
2. **Impact:** What data/systems could be compromised?
3. **Remediation effort:** How complex are the required fixes?

### Process Gaps
1. **Prevention:** How did vulnerabilities reach this stage?
2. **Detection:** Are security scans comprehensive enough?
3. **Response:** Is remediation process efficient?

## Documentation Template

```markdown
# Security Analysis - [Component Name]

## Summary
- **Component:** [name]
- **Organization:** [org]
- **Analysis Date:** [date]
- **Security Gate Status:** [PASSED/FAILED]

## Findings
| Severity | Count | Key Issues |
|----------|-------|------------|
| VERY HIGH | X | [brief description] |
| HIGH | X | [brief description] |
| MEDIUM | X | [brief description] |
| LOW | X | [brief description] |

## Recommendations
1. **Immediate:** [critical actions]
2. **Short-term:** [infrastructure fixes]
3. **Long-term:** [process improvements]

## Next Steps
- [ ] [action item 1]
- [ ] [action item 2]
- [ ] [action item 3]
```

---
*Generic process reference for CloudBees security analysis*
