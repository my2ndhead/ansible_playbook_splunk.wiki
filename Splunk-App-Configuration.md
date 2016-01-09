# Introduction

Ansible Playbook for Splunk helps deploying and managing apps.

Four types of apps can be deployed:

* Apps under etc/apps
* Apps under etc/deployment-apps
* Apps under etc/master-apps
* Apps under etc/shcluster/apps

Each app can be installed on any number of app directories and can also have it's own local customizations (local directory and metadata/local.meta)

To install apps, a variable file has to be created, a role per app has to be created, if the app is not already included. Also the role has to be inside the `deploy_apps.yml` playbook

# App Configuration (Spec):

```yaml
############################################
#
# Possible values for apps
# 
############################################

<appname>
* Application Name (Path name)

  [apps|deployment_apps|master_apps|shcluster/apps]:
  * Installation destination
  * Note: Underscore instead of dash needed due to YAML Syntax

    install: <bool>
    * Should the app be installed.
    * Used to uninstall app

    clean_install: <bool>
    * Should the app directory be purged before (re-)installation

    bundle: <filename>
    * The file that contains the app (tar.gz/spl)
    * File must reside unter splunk_repository.repository_root/<appname>/<filename>

<appname>
...
```

# Roles

App Roles are stored under `roles/apps/`. Also an app template is included (`app.template`).

To add a role, the template can be cloned. The clone must be named according to the App installation path name. Inside the clone, the file `vars/main.yml` must be edited. The variable `app_name` must be adjusted.

```yaml
---
app_name: app.template
```

After creating the role, the role has to be added to the `deploy_apps` playbook.

```yaml
deploy_apps.yml 
- name: Deploy Apps
  hosts: deploymentserver:deployer:masternode:heavyforwarder
  user: splunk

  roles:
    - apps/splunk_app_db_connect
    - apps/Splunk_TA_windows
    - apps/Splunk_TA_nix
    - apps/<appname>
``` 

# Customization (local + metadata/local.meta)

Local configuration files (*.conf) and local permissions (metadata/local.meta) can be placed inside the role directories under files. Following directories exist under the template app:

```bash
files/master-apps
files/master-apps/local
files/master-apps/metadata
files/apps
files/apps/local
files/apps/metadata
files/shcluster
files/shcluster/apps
files/shcluster/apps/local
files/shcluster/apps/metadata
files/deployment-apps
files/deployment-apps/local
files/deployment-apps/metadata
```