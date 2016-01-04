# Introduction

Splunk configuration is typically done on an inventory group basis.

For each inventory group there is a group_vars directory that accepts variable files. The variables files have a 1:1 relation to Splunk configuration files (.conf).

Let's say, a inputs.conf configuration has to be deployed to all search peers, a file named `group_vars/searchpeer/indexer.conf` needs to be created.

_Note: It is possible to overwrite configurations on a single host basis by using host_vars. Precedence of namespaced variable differs in Ansible by default. For further information, see [Ansible](http://docs.ansible.com/ansible/playbooks_variables.html#variable-examples) Documentation._

Variable files reflect the configurations that will be written to the Splunk conf files. There is a different in syntax, as Splunk keeps configuration in INI-file format, while Ansible stores configurations in YAML format. Also, for advanced functionality, variables are often written in a different format.

_Note: Not all Splunk INI configuration items are implemented. If an important item is missing, please open an Issue_

# Configuration Files

## distsearch.conf

Sample distsearch.conf:

```yaml
---

#####################################################################################################################
# Configurations for Splunk distsearch.conf
####################################################################################################################

splunk_distsearch_conf:
  distributedSearch:
    servers: 
       - "{{ groups['searchpeer'] }}"
       - "{{ groups['peernode'] }}"
       - "{{ groups['licensemaster'] }}"
       - "{{ groups['masternode'] }}"
       - "{{ groups['deploymentserver'] }}"
       - "{{ groups['deployer'] }}"
       - "{{ groups['shcmember'] }}"
       - "{{ groups['heavyforwarder'] }}"
```


## inputs.conf

Sample inputs.conf:

```yaml
---

#####################################################################################################################
# Configurations for Splunk inputs.conf
#####################################################################################################################

splunk_inputs_conf:
  splunktcp_ssl: 
    port: 9997
  SSL:
    rootCA: $SPLUNK_HOME/etc/auth/cacert.pem
    serverCert: $SPLUNK_HOME/etc/auth/server.pem
    password: $1$2lO4zAA+GjIL
```


## outputs.conf

Sample outputs.conf:

```yaml
---

#####################################################################################################################
# Configurations for Splunk outputs.conf
#####################################################################################################################

splunk_outputs_conf:
  tcpout:
    defaultGroup: production
    target_group: 
      production:
        useACK: true
        indexerDiscovery: production
        sslPassword: password
        sslCertPath: $SPLUNK_HOME/etc/auth/server.pem
        sslRootCAPath: $SPLUNK_HOME/etc/auth/ca.pem
  indexer_discovery:
    production:
      pass4SymmKey: changeme
      master_uri: dynamic

```
Sample server.conf:

## server.conf
```yaml
---

#####################################################################################################################
# Configurations for Splunk server.conf
#####################################################################################################################

splunk_server_conf:
  diskUsage:
    minFreeSpace: 2000
  license:
    master_uri: dynamic
  shclustering:
    shcluster_label: production
```

## web.conf

Sample web.conf:

```yaml
---

#####################################################################################################################
# Configurations for Splunk web.conf
#####################################################################################################################

splunk_web_conf:
  settings:
    enableSplunkWebSSL: 1
    updateCheckerBaseURL: 0

```