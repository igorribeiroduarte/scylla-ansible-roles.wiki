# Deploying a Scylla cluster from scratch

This guide will follow the steps required to deploy a Scylla cluster using the ansible-scylla-node role 

## Requirements
- An inventory file in a supported format (ini/yaml)
- Ansible 2.8 or higher
- SSH access to all the Scylla nodes configured

## Variables
The `defaults/main.yml` file of the role is highly commented. It can be found here:
https://github.com/scylladb/scylla-ansible-roles/blob/master/ansible-scylla-node/defaults/main.yml

To keep things easy, it is recommended to keep the defaults and set only the necessary variables. Open https://scylladb.com and move to the downloads page. There, select your preferred version and platform:



