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

## Prerequisites

- Windows with WSL2 (Ubuntu), or a native Linux host
- Docker (Docker Desktop with WSL integration, or Docker Engine
  installed natively inside WSL)
- [Containerlab](https://containerlab.dev/install/)
- Ansible (`sudo apt install ansible sshpass`)
- Git

## Setup

### 1. Deploy the virtual network
```bash
sudo containerlab deploy -t topology.clab.yml
```
This creates three FRR routers and prints their management IP
addresses. Container names follow the pattern
`clab-<lab-name>-<node-name>` — the lab name comes from the `name:`
field in `topology.clab.yml` (currently `Network-Automation-lab`), so
containers are named `clab-Network-Automation-lab-r1`, `-r2`, `-r3`.

### 2. Confirm current IPs
Container IPs are **not guaranteed stable** across restarts — always
re-check before trusting the inventory file:
```bash
sudo containerlab inspect -t topology.clab.yml
```

### 3. Enable SSH on each router
The base FRR image (Alpine Linux) does not include an SSH server by
default. Install and start it on each router (repeat for r1, r2, r3):
```bash
docker exec clab-Network-Automation-lab-r1 apk update
docker exec clab-Network-Automation-lab-r1 apk add openssh
docker exec clab-Network-Automation-lab-r1 sh -c "echo 'root:YOURPASSWORD' | chpasswd"
docker exec clab-Network-Automation-lab-r1 sed -i 's/#PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
docker exec clab-Network-Automation-lab-r1 ssh-keygen -A
docker exec -d clab-Network-Automation-lab-r1 /usr/sbin/sshd
```

**Note:** sshd does not persist automatically if the container
restarts — it needs to be relaunched with the same `docker exec -d`
command after any Containerlab redeploy.

### 4. Create inventory.yml with current IPs

Use a heredoc rather than an interactive editor (`vi`/`nano`) to avoid
indentation mistakes — YAML is whitespace-sensitive, and manual
editing has repeatedly caused parse failures during this project:

```bash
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
        ansible_ssh_pass: YOURPASSWORD
        ansible_connection: ssh
        ansible_ssh_common_args: '-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null'
<<<<<<< HEAD
```
=======
>>>>>>> 8594156451dbca477fed1d90d4ad27dd08400559

`UserKnownHostsFile=/dev/null` avoids host-key mismatch errors, since
SSH host keys regenerate every time a container restarts. Always
`cat inventory.yml` afterward to visually confirm indentation before
running Ansible against it.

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

Initialize Git **at the project root**, not inside `backups/` — this
keeps topology, inventory, playbook, and backup history in one
unified repository from the start:
```bash
git init
git add .
git commit -m "Initial commit"
```

Make a change on a router (e.g. add a static route), re-run the
playbook, and `git diff` will show exactly what changed.

### 8. Exclude Containerlab's runtime state from Git

Containerlab writes its own working directory
(`clab-<lab-name>/`) containing TLS certs and auto-generated inventory
files — this is regenerated on every deploy and shouldn't be
version-controlled:
```bash
cat > .gitignore << 'GITEOF'
clab-*/
*.pyc
__pycache__/
GITEOF
```

## Lessons learned (real issues hit while building this)

- **FRR's base image is Alpine, not Debian** — `apt-get` doesn't
  exist; `apk` is the correct package manager.
- **FRR's `hostname` command is cosmetic and vtysh-only** — it does
  not persist to disk the way `ip route` and other daemon-level
  config does. Static routes are a more reliable way to demonstrate
  real persistent config change.
- **SSH host keys regenerate on every container restart** — this
  triggers "REMOTE HOST IDENTIFICATION HAS CHANGED" warnings and
  blocks Ansible. Fixed by disabling host key checking entirely for
  this local, disposable lab (`UserKnownHostsFile=/dev/null`).
- **Container IPs are not stable across restarts** — always verify
  with `containerlab inspect` before trusting an inventory file, since
  role assignment can silently swap.
- **Manual editing in `vi`/`nano` is a common source of YAML parse
  failures** — mismatched indentation (even a single space) breaks
  YAML entirely. Using a heredoc (`cat > file << 'EOF' ... EOF`) to
  write config files in one shot avoids this class of error
  completely.
- **Filename typos cause confusing, silent failures** — a file named
  `inventpry.yml` instead of `inventory.yml` doesn't error immediately;
  Ansible just can't find/parse `inventory.yml` and reports a generic
  parse warning. Always `ls -la *.yml` to confirm exact filenames when
  something "should" work but doesn't.
- **Reconnecting a rebuilt local project to an existing GitHub repo
  requires a merge of unrelated histories**, since Git treats a fresh
  `git init` as having no shared ancestry with the remote:
```bash
  git remote add origin <repo-url>
  git branch -M main
  git config pull.rebase false
  git pull origin main --allow-unrelated-histories
```
  Conflicts on files that exist in both histories are expected and
  can be resolved by keeping the local (rebuilt) version:
```bash
  git show :2:<file> > <file>   # :2 is "ours" in a merge conflict
  git add .
  git commit
```

## Project structure

network-automation-lab/


├── topology.clab.yml

├── inventory.yml

├── backup_configs.yml

├── backups/

├── .gitignore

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


