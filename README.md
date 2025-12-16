d Architecture (Practical + Repeatable)
Phase 1 — Single Physical Server (Now)

1 physical Ubuntu server

Local storage attached (HDDs/SSDs you buy)

k3s single-node cluster

All workloads running locally

Storage mounted directly into pods

This gives you:

Minimal hardware cost

Real Kubernetes (not fake)

Clean upgrade path

You can still treat this as if it were production.

Phase 2 — Logical Kubernetes Separation (Optional, Still 1 Box)

If you want the cluster feel without extra hardware:

Run 3 k3s nodes as VMs on the same physical host:

1 control-plane

2 workers

This is not required, but useful for:

Testing node failure

Pod rescheduling

Affinity/taints

Upgrades

Downside:

Storage is still shared

Adds complexity

No real HA

For home labs, this is more about learning than reliability.

Phase 3 — True Multi-Node (Later)

Add 2 more physical nodes later:

Move k3s workers to new hosts

Keep storage local to the file server

Or migrate to network storage (NFS/Longhorn)

No re-architecture required if you plan it correctly now.

Storage Strategy (Buy Once, Scale Later)

Since you’re starting with a few TB:

Best Option (Given Your Goals)

ZFS pool on the physical host

Start with:

2× HDDs (mirror) or

3× HDDs (RAIDZ1)

You can:

Add vdevs later

Expand capacity incrementally

Snapshot configs and data

Kubernetes consumes storage via:

local-path provisioner

Or ZFS-backed PersistentVolumes

Kubernetes Storage (Simple + Correct)

Start with:

/mnt/tank/k8s/
├── homeassistant
├── frigate
└── monitoring


Use hostPath or local-path PVs intentionally:

This is fine for home labs

Matches how edge clusters work

Config Management & Repeatability (Your Sweet Spot)

You do not need 3 VMs to achieve repeatability.

Use:

Git repo as source of truth

Ansible or Chef to:

Install Docker

Install k3s

Configure ZFS

Configure SMB/NFS

Install system packages

Example layout:

homelab/
├── ansible/
│   ├── roles/
│   │   ├── base
│   │   ├── zfs
│   │   ├── docker
│   │   ├── k3s
│   │   └── fileserver
│   └── site.yml
├── kubernetes/
│   ├── homeassistant/
│   ├── frigate/
│   └── monitoring/
└── terraform/

homelab-ansible/
├── inventory.ini
├── ansible.cfg
├── playbooks/
│   ├── docker.yml
│   ├── k3s.yml
│   └── helm.yml
└── roles/
    ├── docker/
    │   └── tasks/main.yml
    ├── k3s/
    │   └── tasks/main.yml
    └── helm/
        └── tasks/main.yml



This gives you:

Rebuild-from-zero capability

Versioned infra

Resume-grade IaC story

When Do You Actually Need 3 VMs?

You only need 3 VMs if you want to:

Practice etcd quorum behavior

Practice node upgrades/cordon/drain

Test pod rescheduling on node loss

You do not need them for:

Storage

File serving

Home Assistant

Security footage

My Strong Recommendation (Based on Your Experience)

Single physical server

k3s single-node

ZFS for storage

Ansible/Chef for config

Helm or manifests for apps

Design manifests as if nodes were ephemeral

This mirrors:

Edge clusters

On-prem Kubernetes

Real production constraints

Yes — this is exactly how an Ansible project should be structured 👍
You can (and should) have multiple playbooks, each responsible for one concern (Docker, Kubernetes, Helm, storage, etc.).

Below is a clean, production-style layout and the actual files to get you started.

1️⃣ Ansible Project Structure
homelab-ansible/
├── inventory.ini
├── ansible.cfg
├── playbooks/
│   ├── docker.yml
│   ├── k3s.yml
│   └── helm.yml
└── roles/
    ├── docker/
    │   └── tasks/main.yml
    ├── k3s/
    │   └── tasks/main.yml
    └── helm/
        └── tasks/main.yml


This lets you:

Run playbooks independently

Chain them later

Grow without refactoring

2️⃣ inventory.ini

Start simple — single-node cluster for now:

[homelab]
labserver ansible_host=192.168.1.50 ansible_user=ubuntu

[k8s_master]
labserver

[k8s_nodes]
labserver


Later, you can add real nodes or VMs without changing playbooks.

3️⃣ ansible.cfg (Recommended)
[defaults]
inventory = inventory.ini
remote_user = ubuntu
host_key_checking = False
retry_files_enabled = False
roles_path = roles

4️⃣ Docker Playbook
playbooks/docker.yml
---
- name: Install Docker
  hosts: homelab
  become: true
  roles:
    - docker

roles/docker/tasks/main.yml

This matches your exact manual steps, but idempotent.

---
- name: Install required packages
  apt:
    name:
      - apt-transport-https
      - ca-certificates
      - curl
      - software-properties-common
    state: present
    update_cache: true

- name: Add Docker GPG key
  get_url:
    url: https://download.docker.com/linux/ubuntu/gpg
    dest: /usr/share/keyrings/docker-archive-keyring.gpg
    mode: '0644'

- name: Add Docker repository
  apt_repository:
    repo: "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu {{ ansible_distribution_release }} stable"
    state: present

- name: Install Docker packages
  apt:
    name:
      - docker-ce
      - docker-ce-cli
      - containerd.io
    state: present
    update_cache: true

- name: Enable Docker service
  systemd:
    name: docker
    enabled: true
    state: started

- name: Verify Docker installation
  command: docker --version
  register: docker_version
  changed_when: false

- debug:
    msg: "{{ docker_version.stdout }}"


✅ This:

Installs Docker

Enables it on boot

Verifies install

Is safe to re-run

5️⃣ Kubernetes (k3s) Playbook
playbooks/k3s.yml
---
- name: Install k3s Kubernetes
  hosts: k8s_master
  become: true
  roles:
    - k3s

roles/k3s/tasks/main.yml
---
- name: Install k3s
  shell: |
    curl -sfL https://get.k3s.io | sh -
  args:
    creates: /usr/local/bin/k3s

- name: Enable k3s service
  systemd:
    name: k3s
    enabled: true
    state: started

- name: Copy kubeconfig to user home
  copy:
    src: /etc/rancher/k3s/k3s.yaml
    dest: /home/{{ ansible_user }}/.kube/config
    remote_src: true
    owner: "{{ ansible_user }}"
    mode: '0600'

6️⃣ Helm Playbook (When to Add It?)

👉 After Kubernetes is installed and kubeconfig exists

playbooks/helm.yml
---
- name: Install Helm
  hosts: k8s_master
  become: true
  roles:
    - helm

roles/helm/tasks/main.yml
---
- name: Download Helm install script
  get_url:
    url: https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
    dest: /tmp/get_helm.sh
    mode: '0700'

- name: Install Helm
  command: /tmp/get_helm.sh
  args:
    creates: /usr/local/bin/helm

- name: Verify Helm installation
  command: helm version
  register: helm_version
  changed_when: false

- debug:
    msg: "{{ helm_version.stdout }}"

7️⃣ How You Run This (In Order)
ansible-playbook playbooks/docker.yml
ansible-playbook playbooks/k3s.yml
ansible-playbook playbooks/helm.yml


Later, you can add:

ansible-playbook playbooks/storage.yml
ansible-playbook playbooks/monitoring.yml

8️⃣ When Helm Gets Used

Helm is used after:

Kubernetes is running

kubeconfig is present

You’ll use Helm for:

Home Assistant

Frigate

Prometheus/Grafana

Ingress controllers

Ansible installs Helm; Helm installs apps.

9️⃣ Why This Is the Right Design

This gives you:

🔁 Rebuildable infra

📦 Clear separation of concerns

☸️ Real Kubernetes

📄 Resume-ready IaC

🚀 Easy scale to multi-node later

Next logical steps (your choice):

Add ZFS storage playbook

Add k3s worker join logic

Deploy Home Assistant via Helm

Add Ingress + TLS

Tell me which one you want next and we’ll build it cleanly.

# Ansible Homelab Setup (Ubuntu + Docker + Kubernetes)

This repository documents the initial setup required to manage a home lab using **Ansible** from a **WSL Ubuntu control node**, targeting an **Ubuntu server** that will run Docker, Kubernetes, and related workloads.

---

## Architecture Overview

* **Control Node**: WSL Ubuntu (running on Windows)
* **Managed Node(s)**: Ubuntu Server (file server / future K8s nodes)
* **Automation User**: `ansible`
* **Auth Method**: SSH key-based authentication (passwordless)

---

## Prerequisites

### Control Node (WSL Ubuntu)

* Ubuntu installed via WSL
* Ansible installed
* SSH key pair present in `~/.ssh`

```bash
sudo apt update
sudo apt install -y ansible openssh-client
```

Verify Ansible:

```bash
ansible --version
```

---

## SSH Key Setup (Control Node)

Ensure correct permissions (SSH will ignore keys that are too open):

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
```

---

## Managed Node Setup (Ubuntu Server)

### 1. Create Ansible User

```bash
sudo useradd -m -s /bin/bash ansible
sudo passwd ansible
```

### 2. Grant Passwordless Sudo

```bash
sudo visudo
```

Add:

```text
ansible ALL=(ALL) NOPASSWD:ALL
```

---

## Install SSH Key on Managed Node

From the control node (**do not use sudo**):

```bash
ssh-copy-id ansible@whitney-ubuntu-server
```

If permissions fail, fix them **on the server**:

```bash
mkdir -p /home/ansible/.ssh
chown -R ansible:ansible /home/ansible/.ssh
chmod 700 /home/ansible/.ssh
touch /home/ansible/.ssh/authorized_keys
chmod 600 /home/ansible/.ssh/authorized_keys
```

---

## SSH Verification

```bash
ssh ansible@whitney-ubuntu-server
```

Expected result:

* ✅ No password prompt

---

## Ansible Inventory (`inventory.ini`)

Hostnames are acceptable as long as DNS or `/etc/hosts` resolution works.

```ini
[servers]
whitney-ubuntu-server ansible_user=ansible
```

---

## Test Ansible Connectivity

```bash
ansible all -i inventory.ini -m ping
```

Expected output:

```text
SUCCESS => {"ping": "pong"}
```

---

## Common Pitfalls

* ❌ Running `ssh-copy-id` with `sudo`
* ❌ Private key permissions not set to `600`
* ❌ `.ssh` directory permissions too open
* ❌ `authorized_keys` owned by root

---

## Next Steps

* Create Ansible roles/playbooks for:

  * Docker installation
  * Kubernetes prerequisites
  * Helm installation
* Disable SSH password authentication
* Expand inventory for multi-node Kubernetes cluster

---

## Status

✅ SSH key authentication working
✅ Ansible connectivity verified
🚀 Ready to automate Docker and Kubernetes installs



Quick Proof (Run These)
In PowerShell (works)
nslookup whitney-ubuntu-server

In WSL (fails)
getent hosts whitney-ubuntu-server


This confirms DNS split behavior.

Fix Option 1 (Best & Clean) — Tell WSL to Use Windows DNS
Step 1: Create /etc/wsl.conf in WSL
sudo nano /etc/wsl.conf


Add:

[network]
generateResolvConf = false

Step 2: Replace /etc/resolv.conf
sudo rm /etc/resolv.conf
sudo nano /etc/resolv.conf


Add your router’s IP or Windows DNS:

nameserver 192.168.1.1


(or use the DNS you see in PowerShell via ipconfig /all)

Step 3: Restart WSL (from PowerShell)
wsl --shutdown


Then reopen WSL and test:

getent hosts whitney-ubuntu-server
ssh ansible@whitney-ubuntu-server


✅ This fixes it permanently.

Fix Option 2 (Fast, Temporary) — Use /etc/hosts

In WSL only:

sudo nano /etc/hosts


Add:

192.168.1.50  whitney-ubuntu-server


This works immediately but:

Manual

Not scalable

Still LAN-only

Fix Option 3 (Future-Proof) — VPN / Tailscale

Once you add Tailscale:

DNS becomes consistent

PowerShell, WSL, laptop all agree

Hostnames “just work”

Why This Matters for Ansible

Ansible runs from WSL, not PowerShell.

So:

WSL must resolve hostnames

Otherwise inventories fail

This is exactly the right issue to catch early

Recommended Path (Given Your Goals)

Fix WSL DNS (Option 1)

Keep inventory hostnames clean

Add VPN later

Avoid hardcoding IPs long-term


