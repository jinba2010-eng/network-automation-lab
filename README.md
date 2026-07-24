# Network Automation Lab — Automated Config Backup & Drift Detection

An APNIC Fellowship 2026 project: a small virtual network lab with an
Ansible-based automation workflow that backs up router configurations
and tracks changes over time using Git.

## What this project demonstrates

- Standing up a reproducible virtual network using Containerlab
- Agentless automation with Ansible (SSH-based config retrieval)
- Real config drift detection via Git version history
- End-to-end network automation, built from zero prior background in
  either networking automation tools or these specific technologies

## Architecture

Three FRRouting virtual routers (r1, r2, r3) connected in a triangle
topology, running inside Docker containers via Containerlab. Ansible
connects to each router over SSH, retrieves its running configuration,
and saves it locally. Git tracks every backup, so any configuration
change becomes a visible diff.
r1 ---- r2
\ /
\ /
r3
## Prerequisites

- Windows with WSL2 (Ubuntu), or a native Linux host
- Docker (Docker Desktop with WSL integration, or Docker Engine
  installed natively inside WSL — see notes below on why native is
  more reliable)
- [Containerlab](https://containerlab.dev/install/)
- Ansible (`sudo apt install ansible`)
- Git

## Setup

### 1. Deploy the virtual network
```bash
sudo containerlab deploy -t topology.clab.yml
```
This creates three FRR routers and prints their management IP addresses.

### 2. Confirm current IPs
Container IPs are **not guaranteed stable** across restarts — always
re-check before trusting the inventory file:
```bash
sudo containerlab inspect -t topology.clab.yml
```

### 3. Enable SSH on each router
The base FRR image (Alpine Linux) does not include an SSH server by
default. Install and start it on each router:
```bash
docker exec clab-netauto-lab-r1 apk update
docker exec clab-netauto-lab-r1 apk add openssh
docker exec clab-netauto-lab-r1 sh -c "echo 'root:clabpass' | chpasswd"
docker exec clab-netauto-lab-r1 sed -i 's/#PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
docker exec clab-netauto-lab-r1 ssh-keygen -A
docker exec -d clab-netauto-lab-r1 /usr/sbin/sshd
```
Repeat for r2 and r3.

**Note:** sshd does not persist automatically if the container
restarts — it needs to be relaunched with the same `docker exec -d`
command after any Containerlab redeploy.

### 4. Update inventory.yml with current IPs
```yaml
all:
  children:
    routers:
      hosts:
        r1:
          ansible_host: <r1's current IP>
        r2:
          ansible_host: <r2's current IP>
        r3:
          ansible_host: <r3's current IP>
      vars:
        ansible_user: root
        ansible_ssh_pass: clabpass
        ansible_connection: ssh
        ansible_ssh_common_args: '-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null'
```
`UserKnownHostsFile=/dev/null` avoids host-key mismatch errors, since
SSH host keys regenerate every time a container restarts.

### 5. Test connectivity
```bash
ansible -i inventory.yml routers -m ping
```
Expect a `pong` response from all three routers.

### 6. Run the backup
```bash
ansible-playbook -i inventory.yml backup_configs.yml
```
This saves each router's running config into `backups/r1.conf`,
`r2.conf`, `r3.conf`.

### 7. Track changes with Git
```bash
cd backups
git init
git add .
git commit -m "Initial config backup"
```
Make a change on a router (e.g. add a static route), re-run the
playbook, and `git diff` will show exactly what changed.

## Lessons learned (real issues hit while building this)

- **Docker Desktop's WSL2 integration is incompatible with
  Containerlab's networking** — it caused a `Failed to lookup link`
  bridge error. Fixed by installing Docker Engine natively inside WSL
  instead of relying on Docker Desktop's backend.
- **FRR's base image is Alpine, not Debian** — `apt-get` doesn't exist;
  `apk` is the correct package manager.
- **FRR's `hostname` command is cosmetic and vtysh-only** — it does not
  persist to disk the way `ip route` and other daemon-level config
  does. Static routes are a more reliable way to demonstrate real
  persistent config change.
- **SSH host keys regenerate on every container restart** — this
  triggers "REMOTE HOST IDENTIFICATION HAS CHANGED" warnings and
  blocks Ansible. Fixed by disabling host key checking entirely for
  this local, disposable lab (`UserKnownHostsFile=/dev/null`).
- **Container IPs are not stable across restarts** — always verify
  with `containerlab inspect` before trusting an inventory file, since
  role assignment can silently swap (r1 and r2 swapped IPs during
  testing, causing mismatched backup files until caught via a Git
  diff that flagged the wrong hostname in the wrong file).

## Project structure
network-automation-lab/
├── topology.clab.yml # Containerlab network topology
├── inventory.yml # Ansible inventory (device IPs & credentials)
├── backup_configs.yml # Ansible playbook: pulls and saves configs
├── backups/ # Git-tracked config backup history
└── README.md
## Possible next steps

- Schedule the backup playbook via cron for daily automated backups
- Add config validation (e.g. pyATS/Genie) to check BGP/interface
  state after any config push, not just retrieve it
- Extend from backup-only to push-based automation (e.g. standardizing
  VLANs or hostnames across devices)
- Pin container IP addresses in the Containerlab topology to avoid the
  IP-reassignment issue encountered during testing

## Author

Built as part of the APNIC Fellowship 2026 program, project theme:
network automation. Built from zero prior background in Ansible,
Containerlab, or network automation tooling.
