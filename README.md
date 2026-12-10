# ansible-playbook

An Ansible playbook that bootstraps a fleet of Debian/Ubuntu nodes from a fresh OS image to a fully configured, role-specific state — system updates, hardening, users, networking, shell setup — plus optional **K3S control-plane** and **Docker** setup, driven by inventory group membership.

> 📋 Literal, in-order list of every operation → [FLOW.md](FLOW.md)
> ⚙️ Semaphore UI setup for this repo → [SETTINGS.md](SETTINGS.md)

---

## Features

- 🔄 **Updates** – `apt update` + dist-upgrade, wrapped in `apt --fix-broken`
- 📦 **Packages** – curated list in `group_vars/all/vars.yml`
- 💾 **Swap disabled** – required for K3S, applied to every node
- ☸️ **K3S** – `[k3s_master]` installs the control plane; `[k3s_nodes]` installs agents that join it using a secret token and `/mnt/K3S/` data directory
- ☸️ **K3S control-plane** – `--disable traefik/servicelb/metrics-server`, taints the node, installs FluxCD + Helm
- 🐳 **Docker** – official apt repo (auto-selects `ubuntu`/`debian`), Compose plugin, admin user added to the `docker` group
- 💽 **NVMe storage** – conservative `nvme_present` role creates an ext4 partition on a blank `/dev/nvme0n1` and mounts it at `/mnt/K3S`; preserves existing filesystems
- 🕐 **Timezone / NTP** – Chrony or systemd-timesyncd, auto-detected or forced
- 🌐 **DNS** – `systemd-resolved` with custom servers, stub listener disabled for local-resolver compatibility
- 🔌 **udev rules** – GSM modem (Qualcomm) + UPS (OMRON, APC)
- 🔇 **Disabled services** – `sysstat` (+ its logs) and `nvmf-autoconnect`
- 👤 **User management** – deletes stray non-admin users, creates the admin user; root's password is managed manually and left untouched
- 🤖 **Local AI access** – `[ai_access]` provisions a dedicated `ai` account with its own SSH public key and full passwordless sudo
- 🔑 **Lorenzo SSH access** – choose exactly one inventory group, `[lorenzo_access]` or `[lorenzo_password_access]`, to install the corresponding static public key for the `lorenzo` admin account
- 🔒 **SSH lockdown** – key-only, no root login, `AllowUsers`, and the companion hardening that closes what those two settings alone leave open. See "Security" below
- 🔐 **Console login** – password-authenticated (no autologin)
- 🖥️ **Oh My Zsh** – Powerlevel10k + a full plugin set, for every user in `zsh_users`
- 🌐 **Static IP** – per-host Netplan config

---

## Quick Start

### Prerequisites

| Requirement | Notes |
|---|---|
| Ansible + collections | `pip install ansible && ansible-galaxy collection install -r requirements.yml` |
| Managed hosts | Debian 11+ or Ubuntu 20.04+, Python 3 at `/usr/bin/python3` |
| First SSH access | Pre-created `lorenzo` account + its SSH key; current root password supplied as Become password |

### Clone & run

```bash
git clone https://github.com/masterlog80/ansible-playbook.git
cd ansible-playbook
```

Add the host to `inventory/hosts.ini` under `[nodes]`, exactly one Lorenzo SSH access group (`[lorenzo_access]` or `[lorenzo_password_access]`), plus whichever role group(s) it should run, and add a `host_vars/<name>.yml` (see `host_vars/node1.yml`) for its static IP/hostname:

```ini
[nodes]
node4  ansible_host=192.168.10.13  ansible_user=lorenzo

[lorenzo_access]
node4

[docker_nodes]
node4
```

```bash
ansible-playbook site.yml --check --diff     # dry run
ansible-playbook site.yml                    # apply baseline + roles for every host
ansible-playbook site.yml --limit node4      # just one host
ansible-playbook site.yml --tags docker      # just one role, all hosts in it
ansible-playbook site.yml --tags ai_access  # provision AI access on opted-in hosts
```

---

## Configuration

`group_vars/all/vars.yml` (shared) — key variables:

| Variable | Default | Description |
|---|---|---|
| `packages` | see file | apt packages on every node |
| `timezone` | `Asia/Tokyo` | |
| `dns_servers` / `dns_search_domain` | — | `systemd-resolved` config |
| `admin_user` | `lorenzo` | Admin account; its SSH key is selected by inventory group |
| `lorenzo_ssh_public_key` | `group_vars/lorenzo_access.yml` or `group_vars/lorenzo_password_access.yml` | Static public key selected by the host's SSH access group |
| `ai_access_user` / `ai_access_ssh_public_key` | `ai` / `group_vars/ai_access.yml` | Dedicated AI account and SSH public key, loaded only for `[ai_access]` hosts |
| `zsh_users` | `lorenzo` + `root` | Who gets Oh My Zsh |
| `subnet_prefix` / `gateway` | `24` / `192.168.10.1` | Static IP defaults |

SSH access files: `group_vars/lorenzo_access.yml` and `group_vars/lorenzo_password_access.yml` each define `lorenzo_ssh_public_key`; assign every managed host to exactly one corresponding inventory group. These files contain public keys only. `group_vars/ai_access.yml` defines the AI username and public SSH key. Per-role files also include `group_vars/k3s_master.yml` (K3S version/control-plane flags, taint effect, `fluxcd_version`, `helm_version`), `docker_nodes.yml` (`docker_channel`, `docker_packages`), and `nvme_present` role defaults (`nvme_device`, `nvme_partition`, `nvme_mount_path`). `group_vars/k3s_nodes.yml` configures the agent endpoint/version/data directory; supply `k3s_agent_token` only through encrypted Ansible Vault or Semaphore's secret Variable Group. `host_vars/<node>.yml` overrides `static_ip` per host.

---

## Design

One playbook (`site.yml`), one play per role. A host's role(s) come from its inventory group — no forking the playbook per device.

| Play | Group | Does |
|---|---|---|
| Baseline | `all` | Updates, packages, swap, timezone, NTP, DNS, udev rules, disabled services, users, SSH hardening, zsh, console login, static IP, hostname |
| Local AI access | `ai_access` | Creates the `ai` account, installs its public key, and grants passwordless full sudo |
| K3S Agent | `k3s_nodes` | Installs K3S Agent and joins the configured control plane; requires `/mnt/K3S` mounted and secret `k3s_agent_token` |
| Docker | `docker_nodes` | Installs Docker Engine + Compose |
| NVMe storage | `nvme_present` | Safely prepares a blank NVMe disk as ext4 and mounts it at `/mnt/K3S` |
| K3S control-plane | `k3s_master` | Installs K3S with control-plane flags, taint, FluxCD and Helm |
| `role_1` / `role_2` / `role_3` | matching group | Placeholders — replace with real work when needed |

K3S server installation runs only for hosts in `[k3s_master]`. Hosts in `[k3s_nodes]` install the K3S Agent and join the configured control plane; the play requires `/mnt/K3S` to be mounted and a secret `k3s_agent_token` when the agent is not already installed. A host can be in any combination of the other role groups (baseline-only is fine too). See "Adding a role" below to add another.

---

## Security

**Pre-provisioned access:** before the first playbook run, manually configure the node's IP address, create `lorenzo`, set the root password, and install the selected SSH public key. Semaphore connects as `lorenzo` with that key and supplies the current root password as its Become password. The baseline enforces the admin account configuration, installs/ensures the key, and disables root SSH login. It never changes root's password.

`lorenzo`'s sudo is `ALL=(ALL) ALL` + `Defaults:lorenzo rootpw` — sudo asks for the **root** password, not passwordless. Ansible/Semaphore must hold the SSH key and the current root password (as its Become password); the playbook does not manage or reset the root password.

| sshd setting | Value |
|---|---|
| `PermitRootLogin` | `no` (after bootstrap) |
| `PasswordAuthentication`, `KbdInteractiveAuthentication`, `ChallengeResponseAuthentication`, `PermitEmptyPasswords` | `no` |
| `PubkeyAuthentication` | `yes` |
| `AllowUsers` | `lorenzo` plus `ai` on `[ai_access]` hosts |

**Secrets — never committed in plaintext:**

| Variable | Lives in | Used for |
|---|---|---|
| `admin_user_password_hash` | encrypted `group_vars/all/vault.yml` | Admin user's local/console password (crypt hash) |
| `ansible_become_password` | `--ask-become-pass`, Semaphore's Become-password field, or the vault | sudo, every run after bootstrap |

```bash
openssl passwd -6 'the-admin-password'         # generate the admin user's password hash
cp group_vars/all/vault.yml.example group_vars/all/vault.yml
$EDITOR group_vars/all/vault.yml               # set the admin hash and K3S token as needed
ansible-vault encrypt group_vars/all/vault.yml
ansible-playbook site.yml --ask-vault-pass --ask-become-pass
```

The run fails fast if the admin password hash is missing or isn't a real crypt hash. Root's password is set manually on each host and is never changed by this playbook. For every normal run, Semaphore's `lorenzo-key` credential must provide the current root password as its **Become password** (`ansible_become_password`), because `Defaults:lorenzo rootpw` makes sudo authenticate against root's password. Every managed host must belong to exactly one of `[lorenzo_access]` or `[lorenzo_password_access]`. The corresponding literal public key is stored in `group_vars/lorenzo_access.yml` or `group_vars/lorenzo_password_access.yml` and installed from the `lorenzo_ssh_public_key` variable; no GitHub API request is made during a playbook run. The no-passphrase public key corresponds to GitHub key ID `169939137` (fingerprint `SHA256:pFjLUq/ouWkusEq4J6QcO7rpsltk4bN8QVNvAt7nEo4`); the passphrase-protected public key corresponds to ID `169942370` (fingerprint `SHA256:TbPErsVS6wRdaz3s8P9oSwf+wr/JGC8fKnexIp/DoDM`). The passphrase protects the private key on the client; the server stores only its public key. The selected key is added without deleting other existing authorized keys. Ansible also enforces `/home/lorenzo/.ssh` ownership as `lorenzo:lorenzo` with mode `0700`, and `authorized_keys` ownership as `lorenzo:lorenzo` with mode `0600`, so the account can read its keys and other users cannot access them. The `ssh-import-id` package remains available for manual use.

**Local AI account:** add a host to `[ai_access]` in `inventory/hosts.ini` to provision the `ai` account. Its RSA 4096-bit public key lives in `group_vars/ai_access.yml`; the matching encrypted private key and strong passphrase must stay on the AI machine and must never be committed. Keep the private key encrypted and load it into a dedicated `ssh-agent` when needed. The account is a full administrator (`sudo` group plus `NOPASSWD: ALL`), so possession or use of its key grants root-equivalent access. Its authorized key disables agent forwarding, TCP forwarding, X11 forwarding and user RC execution, while retaining normal shell/PTY access.

---

## Tags

| Tag | Scope | Covers |
|---|---|---|
| `baseline` | all | everything in the common play |
| `packages`, `swap`, `timezone`, `ntp`, `dns`, `udev`, `sysstat`, `nvmf`, `users`, `ssh`, `zsh`, `console`, `network`, `hostname` | all | that one baseline section |
| `k3s_master` | `k3s_master` | K3S control-plane install |
| `k3s_agent` | `k3s_nodes` | K3S Agent install/join |
| `docker` | `docker_nodes` | Docker install |
| `nvme_present` | `nvme_present` | NVMe partition, filesystem and mount |
| `fluxcd`, `helm` | `k3s_master` | just Flux / just Helm |
| `ai_access` | `ai_access` | provision the full-sudo AI account and SSH key |
| `role_1` / `role_2` / `role_3` | matching group | placeholder task |

```bash
ansible-playbook site.yml --tags network,hostname
```

---

## Adding a role

1. Add a group to `inventory/hosts.ini`.
2. Add `group_vars/<group>.yml` or role defaults for its variables.
3. Add a role under `roles/<role_name>/` and a play to `site.yml`, `hosts: <group>`, tagged with the role name.
4. Document it (Features, Configuration, Tags above).

For NVMe storage, add hosts with a dedicated `/dev/nvme0n1` disk to `[nvme_present]`. The role checks that the device exists and is a block device, creates a GPT table and partition only on a blank disk, preserves existing filesystems, and stops on an unexpected partition layout or if the partition is mounted elsewhere. `node3` and `node4` are assigned to this group.

A host can belong to several groups at once — every matching play runs, in the order plays appear in `site.yml`. Check what a host will run with:

```bash
ansible-inventory -i inventory/hosts.ini --host node5
ansible-playbook site.yml --limit node5 --list-tags
```

---

## Project Structure

```
.
├── ansible.cfg
├── requirements.yml
├── site.yml
├── inventory/hosts.ini
├── group_vars/
│   ├── all/{vars.yml, vault.yml.example}
│   ├── k3s_nodes.yml / docker_nodes.yml / k3s_master.yml
│   └── role_1.yml / role_2.yml / role_3.yml
├── host_vars/node1.yml ...
└── templates/{netplan,resolved,zshrc}.j2
```

---

## Linting

```bash
pip install ansible ansible-lint
ansible-playbook site.yml --syntax-check
ansible-lint   # clean at the 'production' profile
```

---

## License

MIT
