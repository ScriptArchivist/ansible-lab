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