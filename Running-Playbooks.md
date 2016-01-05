How to Run Playbooks
# Installation Preparation

## Setup Repository
```bash
$ ansible-playbook -i hosts configure_repository.yml
```

## Download Splunk
```bash
$ ansible-playbook -i hosts download_splunk.yml
```

# Install Splunk
## Install on all Hosts
```bash
$ ansible-playbook -i hosts install_splunk.yml 
```

## Install on one Host
```bash
$ ansible-playbook -i hosts --limit <hostname> install_splunk.yml 
```
_Note: Installation of Splunk requires remote root rights. It maybe necessary to specify e.g. --become-method_

# Deploy Configuration

## Configure License Master
```bash
$ ansible-playbook -i hosts configure_licensemaster.yml
```

## Configure Search Peer
```bash
$ ansible-playbook -i hosts configure_searchpeer.yml
```

## Configure Search Head
```bash
$ ansible-playbook -i hosts configure_searchHead.yml
```

## Configure Peer Node
```bash
$ ansible-playbook -i hosts configure_peernode.yml
```

## Configure Master Node
```bash
$ ansible-playbook -i hosts configure_masternode.yml
```

## Configure Deployer
```bash
$ ansible-playbook -i hosts configure_deployer.yml
```

## Initial Configuration Search Head Cluster Member
```bash
$ ansible-playbook -i hosts install_shcmember.yml
```

## Configure Search Head Cluster Member
```bash
$ ansible-playbook -i hosts configure_shcmember.yml
```

## Configure Deployment Server
```bash
$ ansible-playbook -i hosts configure_deploymentserver.yml
```

## Configure Distributed Management Console
```bash
$ ansible-playbook -i hosts configure_dmc.yml
```

## Configure Heavy Forwarder
```bash
$ ansible-playbook -i hosts configure_heavyforwarder.yml
```

# Deploy Apps
## Deploy all apps without refresh
```bash
$ ansible-playbook -i hosts deploy_apps.yml
```

