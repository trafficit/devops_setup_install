# devops_setup_install
Instalation and prepaer for k3s
DevOps Workstation Setup — Ansible Playbook
This repository contains an Ansible playbook designed to fully provision a DevOps-ready workstation on Ubuntu-based systems.
It installs and configures essential tools such as Docker, Kubernetes utilities, Terraform, Node.js, Python, VS Code, Zsh, and more.

The goal is to automate the setup process so you can start working immediately without manual configuration.

Features
This playbook installs and configures:

System & Essentials
System update & upgrade

Useful CLI tools: htop, tmux, jq, unzip, wget, curl, net-tools

Version Control
Git

Docker & Container Tools
Docker Engine

Docker Compose plugin

Buildx plugin

Rootless Docker mode

Adds current user to the docker group

Kubernetes Tools
kubectl (via Snap)

Minikube

Helm

Infrastructure as Code
Terraform (via HashiCorp official repo)

Ansible

Programming Languages
Python 3 + pip + venv

Node.js (NodeSource repository, version configurable)

Shell & Productivity
Zsh

Oh My Zsh (unattended install)

Plugins: git, docker, kubectl, terraform, ansible

IDE
Visual Studio Code

DevOps-related VS Code extensions:

Docker

Kubernetes

Terraform

Ansible

YAML

GitLens

Prettier

ErrorLens

Bash IDE

🛠️ Requirements
Ubuntu-based system (tested on Ubuntu 20.04+)

Ansible installed on the control machine

Sudo privileges

Usage
1. Clone the repository
bash
git clone [https://github.com/your/repo.git](https://github.com/trafficit/devops_setup_install/blob/main/devops_setup.yml)
cd repo
2. Run the playbook
bash
ansible-playbook -i hosts setup.yml
Where hosts contains:

localhost ansible_connection=local
3. Reboot recommended
Some changes (Docker group, Zsh shell) require logout or reboot:

bash
sudo reboot
