Ansible Playbook for Splunk configuration consists of different parts:

* [Inventory](https://github.com/my2ndhead/ansible_playbook_splunk/wiki/Configuration#inventory) (Hosts)
* [Splunk Installation Configuration](https://github.com/my2ndhead/ansible_playbook_splunk/wiki/Basic-Configuration#splunk-installation-configuration)
* Splunk Instance Configuration (See Chapter [Splunk Configuration](https://github.com/my2ndhead/ansible_playbook_splunk/wiki/Splunk-Configuration))
* Splunk Application Configuration (See Chapter [Splunk Application Configuration](https://github.com/my2ndhead/ansible_playbook_splunk/wiki/Splunk-App-Configuration))

# Inventory

Before configurations can be deployed, an inventory has to be set up. The inventory file can be located anywhere, but it is suggested to either place it within the playbook itself or the ansible installation root directory (e.g. `/etc/ansible/hosts`).

## Group Naming
Splunk systems are grouped by functionality. Group Naming follows [Splexicon](https://docs.splunk.com/Splexicon) definitons with some extensions.

### repository
The node containing the playbook repository
###  shcmember
Search Head Cluster Members (Mandatory when shclustering is used)
###  searchhead
Standalone-Searchhead
###  searchpeer
Non-clustered search peers
###  peernode
Clustered search peers
###  licensemaster
License Master
###  deployer
Search Head Cluster Deployer (Mandatory when shclustering is used)
###  masternode
Indexer Cluster Masternode (Mandatory when clustering is used)
###  deploymentserver
Deployment Server
###  dmc
Distributed Management Console
###  site0
Hosts in site0 (Mandatory when clustering/shclustering is used)
###  site1
Hosts in site1 (Mandatory when clustering/shclustering is used)
###  site2
Hosts in site2 (Mandatory when clustering/shclustering is used)
###  shcluster
All members of a Search Head Cluster (Mandatory when shclustering is used)
###  cluster
All members of an Indexer Cluster (Mandatory when clustering is used)
###  heavyforwarder
Heavyforwarder

_Note: Currently only one instance of a Search Head Clusters and Indexer Clusters is supported. Therefore groups should not be renamed_

A sample inventory file has been provided (hosts_production.template):
```ini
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
```

# Splunk Installation Configuration
Splunk Installation Configuration consists of different parts:

* Splunk Packages: Locations for Splunk Packages
* Splunk Installation: Splunk Installation Information
* Splunk Configuration: Splunk Configuration Information

## Splunk Packages
The Splunk Packages configuration is stored under `group_vars/all/splunk_packages` and has the following format (example):

```yaml
---
#####################################################################################################################
# Splunk Package Variables
#####################################################################################################################

splunk_packages:
  linux_64_rpm:
    package:
      version: 6.3.1
      url: "http://download.splunk.com/products/splunk/releases/6.3.1/splunk/linux/splunk-6.3.1-f3e41e4b37b2-linux-2.6-x86_64.rpm"
    package:
      version: 6.3.2
      url: "http://download.splunk.com/products/splunk/releases/6.3.2/splunk/linux/splunk-6.3.2-aaff59bb082c-linux-2.6-x86_64.rpm"

  linux_64_tgz:
    package:
      version: "6.3.1"
      url: "http://download.splunk.com/products/splunk/releases/6.3.1/splunk/linux/splunk-6.3.1-f3e41e4b37b2-Linux-x86_64.tgz"
    package:
      version: "6.3.2"
      url: "http://download.splunk.com/products/splunk/releases/6.3.1/splunk/linux/splunk-6.3.2-aaff59bb082c-Linux-x86_64.tgz"

```

## Splunk Installation
The Splunk Installation configuration is stored under `group_vars/all/splunk_installation` and has the following format (example):

```yaml
---
#####################################################################################################################
# Installation Variables
#####################################################################################################################
splunk_installation:
  splunk_home_path: /opt/splunk
  version: 6.3.1
  ssh_public_key: "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCnC6DzjkQjCXTMRqEWELAeehSldjqAemn3NflE6NKQ/wp7ekO6krRxALTBp3sD4wllCw7IRFkVPDpII29PszGxc/JL53yV2RgYRhzSxdDG5FuTKhS5FKRuQuoPPj3Y8qm1ZBxk+9W3Z/BWP593lkgLQ1v4ykO68p53+QCLy4Up1+Noyw3sRwpgx12OzDcIvjzZ2s8DjmApwXg23YB/TVS7OWG1A4AVVUa4cKq7CXnbY/uVluUnI7jUeOW1bsLnrgCuSbInxEyGmG/tcEm/2PAp22arTjpOEBvUNjdIwy6/Dhx4679pKh+KATjHpkM+iNWmy/zkl28Iv798pt8k+Zf7 root@linuxmint"

  package_format: rpm
# package_format: [rpm|tgz]

  package_file: splunk-6.3.1-f3e41e4b37b2-linux-2.6-x86_64.rpm
# package_file: splunk-6.3.1-f3e41e4b37b2-Linux-x86_64.tgz
  remote_package_temp_path: /tmp
  delete_package_after_install: false
  remote_app_temp_path: /tmp

  admin_password: verysecret

  splunk_secret: 9uaY9Z02G69pWDMd6lUQGRISmgoRllMloZTsUf3EN/aV4Tp2F5EZynoNYEyEakTrrFhnUrti/f23DdziWTGU6WGJkPnJ07uxYDByH0dLKMjWjpPGxeOZ5WHt3D3dF5qyryO27KBWJ3ZWBMfUow85cX/0RHRIQv3C28q8R7m17YUVhsv6b8CVfG/kWIVqTdpcR.jElzKYv75X2GdRgvLyBDWLC7KplnOgmaiZ0bfpaNlEV.Yp4acowkHqH4USRb
  
  firewalld_open_port:
    port: "8000/tcp"
    port: "8089/tcp"
    port: "9997/tcp"
    port: "9888/tcp"
```

Following settings are mandatory:
### splunk_home_path
The path where to install Splunk. Ignored when using rpm format
### ssh_public_key
The public key to be distributed to the Splunk Hosts. Used by ansible to connect to Splunk user.
### package_format
The Splunk package format. Either rpm or tgz.
### package_file
The name of the Splunk package
### remote_package_temp_path
The remote temporary path of the package
### delete_package_after_install
Delete the remote package after installation. Either true or false.
### remote_app_temp_path
The remote temporary path for apps
### admin_password
The admin password to deploy (cleartext).
_Note: You may want to use Ansible Vault to encrypt this variable file_

### splunk_secret
The Splunk Secret. Recommended to copy/paste from a temporary Splunk instance.
_Note: You may want to use Ansible Vault to encrypt this variable file_

Following settings are optional:
###  firewalld_open_port
If Firewalld is used (eg. CentOS/RedHat), the Ports to open.

# Splunk Configuration
The Splunk Configuration definition file is stored under `group_vars/all/splunk_configuration` and has the following format (example):

```yaml
---

#####################################################################################################################
# General Conf Variables
#####################################################################################################################
splunk_conf_path: /opt/splunk/etc/system/local
```

### splunk_conf_path
The default path used for Splunk instance configuration