# Performing an automated major upgrade on a Scylla cluster
## Introduction
Each Scylla release contains a set of enhancements including new features, performance improvement and security checks. It's highly recommended to keep your cluster upgraded to the latest version available.

Feel free to check our [Upgrade procedures](https://docs.scylladb.com/upgrade/).

## Prerequisites
* [Ansible Utilities Collection](https://galaxy.ansible.com/ansible/utils)
* [ansible-scylla-node](https://github.com/scylladb/scylla-ansible-roles/tree/master/ansible-scylla-node) role

## How to proceed
1. Download the playbook [here](https://github.com/scylladb/scylla-ansible-roles/blob/4947134038469ec357be107abb74c6bb05e51566/example-playbooks/rolling_ops/rolling_major_upgrade.yml).
2. Uncomment `#    - scylla_edition:` and set the right value based on your current installation (`enterprise` or `oss`)
3. Uncomment `#    - scylla_version: latest`
4. If you haven't define the remote Ansible user, please uncomment `#  remote_user: scylla` and set the right user
4. Execute `ansible-playbook -i inventory.ini rolling_major_upgrade.yml`

Bear in mind, by design, the upgrade will be done one node per time. Once the node is upgraded, the whole cluster status will be checked before proceeding to the next one.