# Introduction

Splunk configuration is typically done on an inventory group basis.

For each inventory group there is a group_vars directory that accepts variable files. The variables files have a 1:1 relation to Splunk configuration files (.conf).

Let's say, a inputs.conf configuration has to be deployed to all search peers, a file named `group_vars/searchpeer/indexer.conf` needs to be created.

_Note: It is possible to overwrite configurations on a single host basis by using host_vars. Precedence of namespaced variable differs in Ansible by default. For further information, see [Ansible](http://docs.ansible.com/ansible/playbooks_variables.html#variable-examples) Documentation._

