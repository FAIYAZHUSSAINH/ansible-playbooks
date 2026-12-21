# Ansible Playbooks

Playbooks for executing reusable Ansible roles.

- nginx.yml - Nginx setup
- disk_partitioning.yml - LVM storage setup
- mongodb.yml - MongoDB setup
- site.yml - Master playbook

Requires the ansible-roles repository.

## Execution

Clone both repositories into the same parent directory.

From the ansible-playbooks directory, run:

export ANSIBLE_CONFIG="$(realpath ../ansible-roles/ansible.cfg)"

ansible-playbook site.yml