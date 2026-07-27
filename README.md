# Ansible Lab

Проект для практики работы с Ansible.

В проекте демонстрируется работа с:

- Inventory
- Roles
- Playbooks
- Variables
- Vault
- Tags
- Handlers
- Docker-контейнерами Ubuntu и Rocky Linux


## Technologies

- Ansible 2.17
- Docker
- Docker Compose
- Ubuntu 24.04
- Rocky Linux 9
- OpenSSH


## Project structure

```text
ansible-lab/
├── inventory/
│   ├── hosts.ini
│   ├── group_vars/
│   └── host_vars/
├── playbooks/
├── roles/
├── vault/
├── keys/
├── docker-compose.yml
├── ansible.cfg
└── README.md
```


## Requirements

- Docker
- Docker Compose
- Ansible 2.17+


## Initial setup

Clone repository

```bash
git clone https://github.com/ScriptArchivist/ansible-lab.git
cd ansible-lab
```


### Configure SSH key

Copy example file

```bash
cp keys/authorized_keys.example keys/authorized_keys
```

Replace the placeholder with your own SSH public key.


### Configure Vault

```bash
cp vault/all.yml.example vault/all.yml
```

Fill in your own values.

Encrypt the file:

```bash
ansible-vault encrypt vault/all.yml
```


## Start lab

```bash
docker compose up -d --build
```


## Useful commands

Check syntax

```bash
ansible-playbook playbooks/first-project.yml --syntax-check --ask-vault-pass
```

Dry Run

```bash
ansible-playbook playbooks/first-project.yml --check --ask-vault-pass
```

Run only nginx

```bash
ansible-playbook playbooks/first-project.yml --tags nginx --ask-vault-pass
```

Run only Ubuntu

```bash
ansible-playbook playbooks/first-project.yml --limit ubuntu --ask-vault-pass
```

Run all playbook

```bash
ansible-playbook playbooks/first-project.yml --ask-vault-pass
```