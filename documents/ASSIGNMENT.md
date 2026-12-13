# Overview

Your goal is to build a Git repository from scratch that implements a secure,
automated CI/CD pipeline for an internal banking service.

## ​In our environment, legacy network boundaries and strict compliance policies create operational constraints:

- ​No Outbound Internet: CI/CD runners operate in an isolated network without direct access to public internet repositories or external vulnerability feeds during execution.

- ​Domain Isolation: The CI/CD runner cluster sits in a separate network zone and domain from the target deployment servers. Direct inbound network connections (such as SSH or WinRM) from the runner to the production target are blocked by firewall policies.

- Deliverable: A link to a Git repository (GitHub, GitLab, or Bitbucket) containing your application stub, IaC templates, pipeline configuration, and a DECISIONS.md file.

## ​Part 1: Application & Software Composition Analysis (SCA)

- ​Application Stub: Create a lightweight web service (Python, Go, or Node.js—keep it under 50 lines) that connects to an internal backend database and exposes a simple health-check endpoint. Include a dependency manifest (requirements.txt, go.mod, or package.json) that intentionally contains at least one known High or Critical CVE

- ​Offline SCA Integration: Configure an SCA scanner of your choice (e.g., Trivy, Grype, OWASP Dependency-Check) inside your pipeline (GitHub Actions, GitLab CI, Jenkinsfile, etc.)

  - Configure the scanner to operate in an offline/air-gapped mode (assuming vulnerability databases are cached/mounted locally rather than fetched from the internet at runtime)

- ​Policy Gate & Exception Handling: Configure the pipeline to fail if a Critical vulnerability is detected, while supporting a clean, auditable mechanism to bypass a specific CVE when an emergency risk-acceptance exception is approved

## Part 2: Infrastructure as Code (IaC) & Security Scanning

- ​Infrastructure Definition: Write IaC templates (Terraform or Kubernetes/OpenShift manifests) to provision the runtime environment for this service, including workload definitions, network access rules, and runtime configuration
​- Hardening: Apply enterprise security best practices to your infrastructure definitions to minimize the blast radius if the container or host is compromised
- ​IaC Static Analysis: Integrate an IaC security scanner (e.g., Checkov, tfsec, KICS) into the pipeline to validate your templates before any deployment stage runs
​

## Part 3: Cross-Domain Deployment Strategy
​
Because the CI runner cannot push directly into the target deployment domain:

- ​Implement a pull-based, GitOps, or DMZ artifact-staging pattern in your pipeline stages (you can mock the internal registry/target agent commands, as we are evaluating your pipeline structure and artifact promotion flow).
​- Ensure artifact integrity is verifiable between the build zone and the isolated deployment zone.
​

## Part 4: Architecture & Operational Trade-offs (DECISIONS.md)
​
Include a DECISIONS.md file in the root of your repository answering the following three questions briefly (3–5 sentences each):

- ​Stale Feeds & Resilience: If the internal mirror hosting our offline vulnerability database goes down or becomes 48 hours stale, should your pipeline fail-open or fail-closed? Explain your reasoning for a banking environment.
​- Legacy Target Authentication: In a real-world scenario where the target server is a legacy Windows or Linux VM inside a strict Active Directory domain (where ephemeral pods cannot run), how would you adapt your deployment stage to authenticate and execute deployments securely?
​- Zero-Day / Unpatched Transitive Dependencies: A developer needs to push an urgent production fix, but your SCA gate blocks the build due to a Critical CVE in a transitive dependency that has no upstream patch available. Walk through how your repository handles this safely without disabling the scanner globally.
