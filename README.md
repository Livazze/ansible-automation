# Ansible Server Provisioning & Deployment Automation

A practical **Ansible** repository created to automate server configuration, container deployment, and PostgreSQL database restoration workflows.

## Repository Structure
```text
├── roles/               # Reusable Ansible roles
├── playbook.yml         # Main playbook for Docker, Compose, and PostgreSQL restore
├── role_playbook.yml    # Role-based playbook structure
├── cleanup.yml          # Cleanup and teardown tasks
├── inventory.ini        # Target server inventory definition
├── docker-compose.yml   # Containerized application stack configuration
└── nginx.conf           # Nginx reverse proxy configuration

Automated Workflow
 * System Preparation: Updates apt package cache, installs docker.io and docker-compose, and enables the Docker systemd service.
 * Configuration Deployment: Creates /var/www/api on the target host and deploys docker-compose.yml and nginx.conf.
 * Container Orchestration: Launches services in detached mode using docker-compose up -d.
 * Database Restore: Copies the PostgreSQL SQL backup into the running database container and restores it via psql.
Usage
 * Update inventory:
   Configure your target host IP, SSH user, and key path inside inventory.ini.
 * Run the main playbook:
   ansible-playbook -i inventory.ini playbook.yml

 * Run the role-based playbook:
   ansible-playbook -i inventory.ini role_playbook.yml

 * Clean up resources (optional):
   ansible-playbook -i inventory.ini cleanup.yml
