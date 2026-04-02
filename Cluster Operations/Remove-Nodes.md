Decommission and remove nodes from a ScyllaDB cluster.

## Prerequisites

- Cluster created following the [Create Cluster](Create-Cluster) guide
- [Saved configuration](Create-Cluster#saving-your-configuration) from cluster creation

## Inventory

This simulation uses the same cluster from the [Create Cluster](Create-Cluster) example. Nodes to be removed are marked with `# remove`.

```ini
[scylla:children]
scylla-dc1
scylla-dc2

[scylla-dc1]
node1 ansible_host=10.0.0.1 rack=a
node2 ansible_host=10.0.0.2 rack=b
node3 ansible_host=10.0.0.3 rack=c  # remove

[scylla-dc2]
node4 ansible_host=10.0.0.4 rack=a
node5 ansible_host=10.0.0.5 rack=b
node6 ansible_host=10.0.0.6 rack=c  # remove

[scylla-manager]
manager-node ansible_host=10.0.0.10

[scylla-monitor]
monitor-node ansible_host=10.0.0.11
```

## Suspend Scylla Manager

Suspend Scylla Manager tasks before decommissioning:

```bash
sctool --cluster mycluster suspend
```

## Decommission

Run the decommission playbook. Specify nodes to decommission via `--limit`:

```bash
ANSIBLE_ROLES_PATH=$PATH_TO_YOUR_CLONED_REPO ANSIBLE_ACTION_PLUGINS=$PATH_TO_YOUR_CLONED_REPO/example-playbooks/async_extra/action_plugins ansible-playbook -b -i inventory.ini $PATH_TO_YOUR_CLONED_REPO/example-playbooks/run_decommission/run_decommission.yml --limit node3,node6 -M $PATH_TO_YOUR_CLONED_REPO/example-playbooks/async_extra/library
```

## Remove Nodes from Inventory

Remove the decommissioned nodes from your inventory file in order to:

- Keep the cluster state consistent after decommission
- Allow the [Update Monitoring section](https://github.com/igorribeiroduarte/scylla-ansible-roles/wiki/Remove-Nodes#update-monitoring) to correctly stop tracking the removed nodes

```ini
[scylla:children]
scylla-dc1
scylla-dc2

[scylla-dc1]
node1 ansible_host=10.0.0.1 rack=a
node2 ansible_host=10.0.0.2 rack=b

[scylla-dc2]
node4 ansible_host=10.0.0.4 rack=a
node5 ansible_host=10.0.0.5 rack=b

[scylla-manager]
manager-node ansible_host=10.0.0.10

[scylla-monitor]
monitor-node ansible_host=10.0.0.11
```

## Update Monitoring

Update monitoring configuration after nodes are removed:

```bash
ANSIBLE_ROLES_PATH=$PATH_TO_YOUR_CLONED_REPO ansible-playbook -i inventory.ini $PATH_TO_YOUR_CLONED_REPO/example-playbooks/scylla_deploy/monitoring.yml
```

## Resume Scylla Manager

Resume Scylla Manager tasks after decommission:

```bash
sctool --cluster mycluster resume
```
