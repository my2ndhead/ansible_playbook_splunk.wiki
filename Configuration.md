Ansible Playbook for Splunk configuration consists of different parts:

* Inventory (Hosts)
* Playbook Configuration
* Splunk Roles
* Splunk Applications

# Inventory

Before configurations can be deployed, an inventory has to be set up. The inventory file can be located anywhere, but it is suggested to either place it within the playbook itself or the ansible installation root directory (e.g. `/etc/ansible/hosts`).

## Group Naming
Splunk systems are grouped by functionality. Group Naming follows [Splexicon](https://docs.splunk.com/Splexicon) definitons with some extensions.

* repository: The node containing the playbook repository
* shcmember: Search Head Cluster Members (Mandatory when shclustering is used)
* searchhead: Standalone-Searchhead
* searchpeer: Non-clustered search peers
* peernode: Clustered search peers
* licensemaster: License Master
* deployer: Search Head Cluster Deployer (Mandatory when shclustering is used)
* masternode: Indexer Cluster Masternode (Mandatory when clustering is used)
* deploymentserver. Deployment Server
* dmc: Distributed Management Console
* site0: Hosts in site0 (Mandatory when clustering/shclustering is used)
* site1: Hosts in site1 (Mandatory when clustering/shclustering is used)
* site2: Hosts in site2 (Mandatory when clustering/shclustering is used)
* shcluster: All members of a Search Head Cluster (Mandatory when shclustering is used)
* cluster: All members of an Indexer Cluster (Mandatory when clustering is used)
* heavyforwarder: Heavyforwarder

_Note: Currently only one instance of a Search Head Clusters and Indexer Clusters is supported. Therefore groups should not be renamed_

A sample inventory file has been provided (hosts_production.template):

    [repository]
    localhost       ansible_connection=local

    [shcmember]
    searchhead1.private.domain
    searchhead2.private.domain
    searchhead3.private.domain

    [searchhead]
    searchhead.private.domain

    [searchpeer]

    [peernode]
    indexer1.private.domain
    indexer2.private.domain

    [licensemaster]
    licensemaster.private.domain

    [deployer]
    deployer.private.domain

    [masternode]
    masternode.private.domain

    [deploymentserver]
    deploymentserver.private.domain

    [dmc]
    dmc.private.domain

    [site0]
    masternode.private.domain
    dmc.private.domain

    [site1]
    searchhead1.private.domain
    searchhead2.private.domain
    indexer1.private.domain

    [site2]
    searchhead3.private.domain
    indexer2.private.domain

    [shcluster]
    deployer.private.domain
    searchhead1.private.domain
    searchhead2.private.domain
    searchhead3.private.domain

    [cluster]
    masternode.private.domain
    indexer1.private.domain
    indexer2.private.domain

    [heavyforwarder]
    heavyforwarder1.private.domain
