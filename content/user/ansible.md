---
title: Install agents with Ansible
description: "The croustypatch.fleet collection: install, enrol, check and remove agents from a playbook."
order: 19
group: Guides
---
The `croustypatch.fleet` Ansible collection installs and enrols agents from a playbook, checks them against your server, and removes them again.

> Available from CroustyPatch **0.11.0**, which is not released yet. Both the server and the agents need that version.

| Module | Purpose |
|---|---|
| `croustypatch.fleet.agent` | Agent installed, enrolled with your server and seen running, or removed with `state: absent` |
| `croustypatch.fleet.host_info` | Read host records from the server |

## Before you start

- **Controller:** ansible-core 2.15 or newer.
- **Managed hosts:** root (`become`), Python, `curl` or `wget`, and a network route to the server.

## 1. Install the collection

It is not published on Galaxy. Install it from the [repository]({{repoUrl}}), replacing `<ref>` with a tag or branch that contains it:

```sh
ansible-galaxy collection install "git+{{repoUrl}}.git#/ansible/ansible_collections/croustypatch/fleet/,<ref>"
```

## 2. Create an account and an API token

1. In the web interface, create a role with these permissions, and an account with that role:

| Permission | Needed for |
|---|---|
| `enrollment:create`, `enrollment:delete` | Always: one enrolment token per host, revoked after use |
| `hosts:read` | Always: checking the host on the server |
| `groups:read` | The `group` option |
| `hosts:delete` | The `delete_host` option |

2. Give the role access to **all machine groups**.
3. Sign in as that account and create an API token (account menu, then **API tokens**). It starts with `cpat_`.

> Do not limit this role to some machine groups. A task without `group` would be refused (403), and a host in a group the account cannot see looks deleted to the playbook, which would enrol it again and create a duplicate record.

## 3. Tell the controller where the server is

Set these in the shell that runs `ansible-playbook`, and keep the token in Ansible Vault or a secret manager:

```sh
export CROUSTYPATCH_URL=https://patch.example.com
export CROUSTYPATCH_API_TOKEN=cpat_xxxxxxxx
export CROUSTYPATCH_CA_FILE=/etc/ssl/my-ca.pem   # only for a private CA
```

Or set them in the playbook with `module_defaults`:

```yaml
- hosts: all
  become: true
  module_defaults:
    croustypatch.fleet.agent:
      api_url: https://patch.example.com
      api_token: "{{ vault_croustypatch_token }}"
  tasks:
    - croustypatch.fleet.agent:
        group: web
```

> A play's `environment:` keyword does **not** work for these settings: it applies to the managed host, while the API calls run on the controller.

## 4. Run a playbook

```yaml
- hosts: all
  become: true
  tasks:
    - croustypatch.fleet.agent:
        group: web
        host_environment: production
```

```sh
ansible-playbook -i inventory.ini agents.yml
```

A second run changes nothing. Add `--check` to see what would be done without doing it.

### Options of the agent module

| Option | Effect |
|---|---|
| `state` | `present` (default) or `absent` |
| `group` | Name of the machine group for a newly enrolled host |
| `host_environment` | `production`, `staging` or `dev` |
| `mode` | `pull` or `push` |
| `server_url` | Address the **hosts** use, when it differs from the controller's `api_url` |
| `ca_file` | CA certificate already on the host that the agent must pin (copy it there first) |
| `api_ca_file` | CA certificate on the controller, for a private CA |
| `modules` | Optional modules, as in the Add agent wizard, for example `{docker: true}` |
| `portal_gui` | `true` or `false` for the desktop app center; omitted, the installer decides |
| `dry_run` | Install an agent that only logs what it would do |
| `wait` | Seconds to wait for the server to see a new agent running (default 90, `0` to skip) |
| `delete_host` | With `state: absent`, also delete the host record and its history |

## What happens on each run

1. The host reports its state with `croustypatch-agent status`.
2. The controller asks the server whether it knows that agent.
3. Only if something is missing, the controller creates a single-use token for that host name (valid one hour), the host runs the installer, and the token is revoked. A host deleted on the server, or enrolled with another server, is enrolled again.
4. After a new enrolment, the play waits until the server sees the agent running.

The API token stays on the controller and never reaches a managed host.

An agent older than 0.11.0 is upgraded in place first and keeps its enrolment.

## Remove an agent

```yaml
- hosts: retired
  become: true
  tasks:
    - croustypatch.fleet.agent:
        state: absent
        delete_host: true
```

This uninstalls the agent and its identity from the host. Without `delete_host: true`, the host record stays on the server.

## Limits

- The playbook only upgrades agents older than 0.11.0. For later upgrades, use **Update agent** on the host page.
- The collection is not on Ansible Galaxy.
