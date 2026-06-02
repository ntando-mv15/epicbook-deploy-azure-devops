# epicbook-deploy-azure-devops

Stage 2 of the EpicBook dual-pipeline deployment. This repository configures the provisioned VM and deploys the EpicBook application using Ansible, consuming runtime outputs from Stage 1.

- **Stage 1 ([infra-epicbook](https://github.com/ntando-mv15/infra-epicbooks-azure-devops)):** provisions Azure resources and publishes `vmPublicIp` and `db_host` as a pipeline artifact.
- **Stage 2 (this repo):** downloads those outputs, generates the Ansible inventory at runtime, and deploys the application.

For the complete end-to-end walkthrough, see the infra repo's [`docs/deployment-guide.md`](https://github.com/ntando-mv15/infra-epicbooks-azure-devops/blob/main/docs/deployment-guide.md).

---

## What This Stage Does

Ansible in this repository configures the provisioned VM and deploys EpicBook:

- Base OS and runtime preparation (`common` role)
- Nginx reverse proxy setup (`nginx` role)
- EpicBook app deployment, database schema initialisation, and PM2 process management (`epicbook` role)

---

## Repository Structure

```
epicbook-deploy-azure-devops/
├── azure-pipelines.yml        # Stage 2 deployment pipeline
├── site.yml                   # Root Ansible playbook
├── ansible.cfg                # Ansible configuration
├── inventory.ini              # Placeholder, overwritten dynamically at runtime
├── group_vars/
│   └── web/
│       └── main.yml           # Static non-secret defaults (app path, db name, port)
└── roles/
    ├── common/                # Base OS and runtime setup
    │   ├── handlers/
    │   └── tasks/
    ├── nginx/                 # Reverse proxy configuration
    └── epicbook/              # App deploy, DB seed, PM2 process management
```

---

## Configuration

### `site.yml`

Root playbook targeting the `web` host group. Applies roles in order: `common` → `nginx` → `epicbook`.

### `ansible.cfg`

Ansible configuration file. Sets default inventory path, SSH settings, and interpreter discovery options.

### `inventory.ini`

A placeholder file committed to the repository. The pipeline overwrites it at runtime with the VM public IP injected from the Stage 1 artifact - no real IP is ever stored in source control.

### `group_vars/web/main.yml`

Stores stable, non-secret defaults shared across the `web` host group:

- App installation path
- Database name and user
- Application port

No credentials or environment-specific values are stored here.

### Roles

`common` - updates the OS, installs runtime dependencies, and hardens SSH configuration (password authentication disabled).

`nginx` - installs and configures Nginx as a reverse proxy in front of the Node.js application.

`epicbook` - clones or copies the application, runs database schema and seed scripts, and manages the Node.js process with PM2.

---

## Pipeline Overview

The `azure-pipelines.yml` pipeline is triggered by completion of the Stage 1 infra pipeline and runs the following steps:

1. Checkout this repository.
2. Download the `infra-outputs` artifact from the Stage 1 pipeline.
3. Source `infra-outputs.env` and load `vmPublicIp` and `db_host` as pipeline variables.
4. Download the SSH private key from Azure DevOps Secure Files.
5. Install Ansible.
6. Prepare the SSH private key under `~/.ssh`.
7. Generate `inventory.ini` with the injected VM public IP.
8. Validate SSH and Ansible connectivity (`ansible all -m ping`).
9. Run `ansible-playbook site.yml` with `db_host` and `db_password` injected as extra vars.
10. Verify the deployment by curling the application URL.

---

## Stage 1 → Stage 2 Handoff

This pipeline expects the Stage 1 infra pipeline to have published an artifact named `infra-outputs` containing:

```
vmPublicIp=<public VM IP>
db_host=<mysql fqdn>
```

These values are loaded into pipeline variables at runtime and used to build the Ansible inventory and configure the application. No manual copy-paste is required between pipelines.

---

## Security Design

Runtime secrets and environment-specific values are intentionally absent from all source files.

- `vmPublicIp` - created by Terraform and differs per environment; injected from the infra artifact at runtime.
- `db_host` - environment-specific database endpoint from Terraform outputs; injected at runtime.
- `db_password` - pulled from the `epicbook-secrets` variable group and passed to the playbook via `-e db_password=$(db_password)` only at runtime.
- SSH access - uses key-based authentication only. The private key lives in Azure DevOps Secure Files (`id_rsa`) and is never committed to source control. Password authentication is also disabled on the VM by the `common` role.

This ensures no credentials, IPs, or environment-specific values ever appear in Git history or source files.

---

## Local Testing

To run Ansible manually for debugging, inject secrets via the command line - never hardcode them in files:

```bash
ansible-playbook site.yml -i inventory.ini \
  -e "db_host=<injected-db-host>" \
  -e "db_password=<injected-secret>"
```

---

## Common Pitfalls

- An output naming mismatch between stages (`public_ip` vs `vmPublicIp`) will break the inventory generation step - keep output names stable in the infra repo.
- A missing or misnamed `db_password` in `epicbook-secrets` will cause app configuration and DB seeding failures.
- A missing or incorrect `id_rsa` secure file will cause all SSH connectivity steps to fail.

---

## Prerequisites

Before running the pipeline, ensure the following are in place in your Azure DevOps project:

- **Variable group** named `epicbook-secrets` containing secret `db_password`
- **Secure Files**: `id_rsa` (SSH private key)
- Stage 1 infra pipeline has run successfully and published the `infra-outputs` artifact
- A self-hosted agent pool named `SelfHostedPool` with an active agent