# Installation Considerations

## Multiple Splunk environments

Ansible allows the use of separate hosts files for different deployment stages (dev/test/prod etc.), the Ansible Playbook for Splunk does not support this. The reason for this is due to the complexity of group_vars used for Splunk environments.

Nevertheless, sharing of the Software Repository is supported
