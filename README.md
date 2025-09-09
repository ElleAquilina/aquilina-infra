# aquilina-infra

Infrastructure as code for proxmox homelab cluster.

## Structure
- `terraform/`: Terraform configs (Proxmox, networking, etc.)
- `ansible/`: Ansible inventories, playbooks, roles

## Usage

### Terraform
```bash
cd terraform/proxmox
terraform init
terraform plan
terraform apply```

### Ansible
```bash
cd ansible
ansible-playbook -i inventories.hosts.yml playbooks.site.yml```

