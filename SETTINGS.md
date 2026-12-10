# SETTINGS.md — Configuring Semaphore UI to run this repo

This document covers the Semaphore-side setup needed to run `ansible-playbook` (this
repo, private) against your nodes: deploying Semaphore on K3S, giving it access to the
private repo, the credentials for connecting as `lorenzo` and escalating with the root password, the secret variables,
and the task templates. For what the playbook itself does, see
[README.md](README.md) and [FLOW.md](FLOW.md).

---

## 1. Deploying Semaphore on K3S

Semaphore UI's own supported install methods are Docker, a VM image, Snap, or a
Debian/RPM package — there's no first-party Helm chart. If you want it running as a pod
on K3S rather than as a plain Docker container, use a community Helm chart such as
[`cloudhippie/ansible-semaphore`](https://artifacthub.io/packages/helm/cloudhippie/ansible-semaphore),
or write a small Deployment + PVC + Service yourself from the
[official Docker image](https://hub.docker.com/r/semaphoreui/semaphore) (`semaphoreui/semaphore`).
Either way you'll need:

- A **database**: SQLite (single file, on a PVC) is enough for one person's homelab;
  Postgres/MySQL if you want more than one replica or heavier concurrent use.
- A **PVC** for Semaphore's own config/database, so task history and credentials survive
  pod restarts.
- **Ingress or a NodePort/LoadBalancer Service** to reach the UI.

This part is genuinely up to your cluster's conventions — the rest of this document
assumes you already have a reachable Semaphore instance and covers only what's specific
to running *this* repo from it.

---

## 2. Create a Project

In Semaphore: **New Project**. Name it whatever you like (e.g. `homelab`). Everything
below (Key Store entries, Repository, Inventory, Variable Group, Environment, Task
Templates) is scoped to this one project.

---

## 3. Key Store — two entries

`ansible-playbook` is private. Since each node is prepared manually with its IP address,
`lorenzo` account and SSH key before Ansible runs, Semaphore needs the `lorenzo` SSH key
(with the current root password as its Become password) plus a separate git-access
credential. Create both entries under **Key Store**:

| Name | Type | Contents | Used for |
|------|------|----------|----------|
| `git-deploy-key` | SSH Key | A **read-only deploy key** for `masterlog80/ansible-playbook` (see 3a) | Cloning the repo itself |
| `lorenzo-key` | SSH Key | User `{{ admin_user }}` (`lorenzo`), the private key matching the public key published at `https://github.com/<admin_github_user>.keys`, **Become password** = the plaintext root password | Every run |

### 3a. Creating the git deploy key

```bash
ssh-keygen -t ed25519 -C "semaphore-ansible-playbook" -f semaphore_deploy_key -N ""
```

Add `semaphore_deploy_key.pub` as a **Deploy key** (read-only is enough) on
`masterlog80/ansible-playbook` under GitHub → repo → Settings → Deploy keys. Paste
`semaphore_deploy_key` (the private half) into the `git-deploy-key` Key Store entry.
A PAT with `repo` scope works too if you'd rather not manage a deploy key, but a
single-repo read-only deploy key is the narrower-scoped option.

### 3b. Node SSH and privilege escalation

Before running Ansible, manually configure the node's IP address, create the `lorenzo`
account, and install the selected public SSH key. Semaphore then connects directly as
`lorenzo` using `lorenzo-key`. Set the credential's **Become password** to the node's
current root password: `Defaults:lorenzo rootpw` makes sudo authenticate against root's
password. The playbook keeps root SSH login disabled and does not change the root
password.

---

## 4. Repository

**Repository → New Repository**:
- **URL:** `git@github.com:masterlog80/ansible-playbook.git`
- **Branch:** `main`
- **Access Key:** `git-deploy-key`

---

## 5. Inventory

**Inventory → New Inventory**:
- **Type:** File
- **Path:** `inventory/hosts.ini` (the repo's own inventory — edit it via a PR like any
  other change, per README's "Adding a host to a role")

---

## 6. Variable Group — the vault secrets

Rather than shipping an `ansible-vault`-encrypted `group_vars/all/vault.yml` and giving
Semaphore the vault password, define the same variables directly in a **Variable Group**.

**Variable Groups → New → `playbook-secrets`**. Under **Secrets**, add this value
with the secret type set to **Variable** (Ansible extra variable), NOT **Environment
variable**. This distinction matters: environment secrets are only exported to the
process environment and do not automatically become Ansible playbook variables.

| Variable | Value |
|----------|-------|
| `admin_user_password_hash` | **Variable** secret; output of `openssl passwd -6` |

(If you'd rather keep using the encrypted `vault.yml` from the repo instead, that also
works — see README's "Secrets" section — but the Variable Group avoids the extra vault
password entirely.)

---

## 7. Attach the Variable Group

Attach `playbook-secrets` to the Ansible task template under **Variable Groups**.
In older Semaphore UI/API terminology this association may be labelled **Environment**.
Confirm that the template is actually using this group; it supplies
`admin_user_password_hash`. The root password is supplied separately through the
`lorenzo-key` credential's **Become password** field.

---

## 8. Task Templates

Create one template per operation. All of them use **Repository:** `ansible-playbook`,
**Inventory:** the one from step 5, **Environment:** `default` (step 7), **Playbook:**
`site.yml` — the **SSH Key** and **tags** differ:

| Template | SSH Key | Extra options |
|----------|---------|----------------|
| **Full run (baseline + roles)** | `lorenzo-key` | none — applies baseline plus whichever role(s) each host belongs to |
| **K3S only** | `lorenzo-key` | `--tags k3s` |
| **Docker only** | `lorenzo-key` | `--tags docker` |
| **K3S control-plane only** | `lorenzo-key` | `--tags k3s_master` |

Add more templates the same way for any new role you add (see README's "Adding a new
role") — one row per tag, `lorenzo-key` credential, no other changes.

---

## 9. Onboarding a new node — the actual click-through

1. Manually configure the node's IP address, create the `lorenzo` account, and set its local password.
2. Add the selected `lorenzo` SSH public key (the same key configured in the inventory
   group) to `/home/lorenzo/.ssh/authorized_keys`.
3. Set the node's root password manually, then add the host to `inventory/hosts.ini`
   and create `host_vars/<name>.yml` (PR, per README).
4. Configure `lorenzo-key` in Semaphore with the matching private key and set its
   **Become password** to the current root password.
5. Run **Full run** (or a role-specific template). The playbook leaves root's password
   unchanged; if you later change it manually, update the Semaphore Become password too.
