# Ansible Server Automation

## Overview

A hands-on DevOps project demonstrating automated Linux
server configuration, application deployment, user
management, and monitoring across two Ubuntu servers
using Ansible and SSH.

## Technologies

- Ansible
- Ubuntu Linux
- Python & Flask
- Nginx
- Systemd
- Prometheus Node Exporter

## Project Structure

```text
ansible-server-automation/
├── README.md
├── inventory
├── nginx-setup.yml
├── flask-deployment.yml
├── user-management.yml
├── prometheus-node.yml
└── flask-app/
    ├── app.py
    └── requirements.txt
```

## Features

- Automated Nginx installation and configuration.
- Flask deployment with a virtual environment
  and systemd service.
- Automated Linux user creation and removal.
- Node Exporter installation and metrics verification.
- Idempotent package and configuration management.

## Usage

Update the inventory with your server addresses
and SSH username. Ensure SSH and sudo access.

```bash
ansible all -i inventory -m ping -k

ansible-playbook -i inventory nginx-setup.yml -k -K
ansible-playbook -i inventory flask-deployment.yml -k -K
ansible-playbook -i inventory user-management.yml -k -K
ansible-playbook -i inventory prometheus-node.yml -k -K
```

Review the usernames before running the user management
playbook, as it removes a user and its home directory.

## Troubleshooting

- SSH authentication failures.
- Nginx and Apache port conflicts.
- Outdated APT package metadata.
- Flask service failures using journalctl.
- Firewall restrictions on application access.

## Results

- Successful Flask deployment on both servers.
- Verified user creation and removal.
- HTTP 200 responses from both monitoring endpoints.
- Verified idempotent installation tasks.

## Author

Matan Attias

