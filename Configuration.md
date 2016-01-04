Ansible Playbook for Splunk configuration consists of different parts:

* Inventory (Hosts)
* Splunk Roles
* Splunk Applications

# Inventory

Before configurations can be deployed, an inventory has to be set up. The inventory file can be located anywhere, but it is suggested to either place it within the playbook itself or the ansible installation root directory (e.g. `/etc/ansible/hosts`).

## Group Naming




