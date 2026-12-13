# ​Include a DECISIONS.md file in the root of your repository answering the following three questions briefly (3–5 sentences each)

## More Information about the Project in [README.md](./README.md)

​- Stale Feeds & Resilience: If the internal mirror hosting our offline vulnerability database goes down or becomes 48 hours stale,
    should your pipeline fail-open or fail-closed? Explain your reasoning for a banking environment.

- ​Legacy Target Authentication: In a real-world scenario where the target server is a legacy Windows
    or Linux VM inside a strict Active Directory domain (where ephemeral pods cannot run),
    how would you adapt your deployment stage to authenticate and execute deployments securely?

​- Zero-Day / Unpatched Transitive Dependencies: A developer needs to push an urgent production fix,
    but your SCA gate blocks the build due to a Critical CVE in a transitive dependency that has no upstream patch available.
    Walk through how your repository handles this safely without disabling the scanner globally.

## Answers

- when a mirror hosting goes offline the workflow will continue to work as before, i use docker repository on nexus service
  the nexus service setup to work as a proxy and save docker images we use day to day
  for data that is hosted only online, i have different overlapping tools for maximum uptime
  using schedule workflow checking database availability, and policies to fail pipeline when database stale
  the workflow will fail-closed as the workflow incorporated Ai to check classify failures and send a summary report with recommendations, regardless to the tool exit code with the option to change it to 'fail-open' in the last step
  for 'banking environment' i need multiple option for different scenarios (disaster recovery)
  - multiple overlapping tools
  - multiple executions (github actions, docker exec, cli, hosted runner, self hosted runner)
  - multiple databases for redundancy (when possible build local database downstream from source)

- for legacy windows/linux vm (where ephemeral pods cannot run), find a way to separate service that can be upgraded with real legacy service
  use a self-hosted runner in a trusted network and use security policies, SSH/winrm/vault/certificates/fail2ban, firewall rules, boundary access, credential rotation and others security standards
  sometimes there are old unused services that can be deprecate, close the workflow and reduce the risk (with Approval and documentation)

- i will handle this by fixed the issue with the development team not disabling the SCA scanner as that is the propose of the scan there is always a workaround
  confirm the CVE severity and risk acceptance, check if the code is reachable for hacking (publicly open or service in the cluster without ingress)
  if possible, upgrade to a safe version to replace the code/library/image
  any non standard situation, require security team approval before allowing production release, tracking and keep schedule task for CVE updates to replace the infected code
