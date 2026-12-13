# GitHub

## Setup Runners

[Source:](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/add-runners)

## Install Tools

- checkov
- grype
- kics
- aparte
- gitleaks
- tfsec
- trivy

## Setup Script

in your project repository, click on 'Settings' under 'Actions' -> 'Runners' add 'new self-hosted runner'
follow the instructions and install a runner with script

### Setup Host Firewall

allow dns/shh

```bash
sudo ufw allow out 53 OR sudo sudo ufw allow out to 1.1.1.1 port 53 proto udp
sudo ufw allow 22/tcp
sudo ufw enable
```

deny incoming/outgoing

```bash
sudo ufw default deny outgoing
sudo ufw default deny incoming
sudo ufw enable
```

allow outgoing

```bash
sudo ufw default allow outgoing
sudo ufw enable
```
