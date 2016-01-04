# Installation Considerations

## Multiple Splunk environments

Ansible allows the use of separate hosts files for different deployment stages (dev/test/prod etc.), the Ansible Playbook for Splunk does not support this. The reason for this is due to the complexity of group_vars used for Splunk environments.

Nevertheless, sharing of the Software Repository is supported

## Ansible Tower

The Playbook fully supports Ansible Tower. Some steps slightly differ from the CLI version of Ansible.

# Installation

* Install Ansible or Ansible Tower
* Download current [release](https://github.com/my2ndhead/ansible_playbook_splunk/releases)
* Install Playbook e.g. under 
`/etc/ansible/playbooks/ansible_playbook_splunk` or `/etc/ansible/playbooks/ansible_playbook_splunk_prod`