Replace a failed node with a new one, maintaining the same position in the token ring.

## Prerequisites

- Cluster created following the [Create Cluster](Create-Cluster) guide
- [Saved configuration](Create-Cluster#saving-your-configuration) from cluster creation
- Replacement node must be accessible via SSH

## Inventory

The first step is to modify your inventory file by replacing the old node with the new node. This simulation uses the same cluster from the [Create Cluster](Create-Cluster) example. The new node replaces node1.

```ini
[scylla:children]
scylla-dc1
scylla-dc2

[scylla-dc1]
new-node ansible_host=10.0.0.20 rack=a  # new node replacing node1
node2 ansible_host=10.0.0.2 rack=b
node3 ansible_host=10.0.0.3 rack=c

[scylla-dc2]
node4 ansible_host=10.0.0.4 rack=a
node5 ansible_host=10.0.0.5 rack=b
node6 ansible_host=10.0.0.6 rack=c

[scylla-manager]
manager-node ansible_host=10.0.0.10

[scylla-monitor]
monitor-node ansible_host=10.0.0.11
```

## Role Variables

This playbook uses variables from [ansible-scylla-node](../Roles/ansible-scylla-node), [ansible-scylla-manager](../Roles/ansible-scylla-manager), and [ansible-scylla-monitoring](../Roles/ansible-scylla-monitoring).

**Replace-specific variables:**

| Variable | Default | Description |
|----------|---------|-------------|
| `replaced_node` | (required) | Inventory name of the node to replace |
| `replaced_node_broadcast_address` | (required) | Broadcast IP of the node to replace |
| `new_node` | (required) | Inventory name of the replacement node |
| `start_scylla_service` | `false` | Must be `false` for replace to work |
| `alive_node_replace` | `false` | Set `true` to replace an alive node |
| `block_replaced_node` | `true` | Block replaced node via iptables |
| `disable_rbno` | `false` | Disable RBNO during replace |
| `skip_repair` | `false` | Skip repair after replace |
| `extra_repair_params` | `''` | Extra params for sctool repair |
| `new_node_repair_timeout_seconds` | `36000` | Repair timeout |
| `new_node_bootstrap_wait_time_sec` | `25200` | Bootstrap timeout |
| `dead_nodes_to_ignore` | `[]` | Dead nodes to ignore during replace |

For details about each variable, see [example-playbooks/replace_node/vars/main.yml](https://github.com/scylladb/scylla-ansible-roles/blob/master/example-playbooks/replace_node/vars/main.yml).

## Trigger Replace

From inside your cluster metadata directory:

```bash
ANSIBLE_ROLES_PATH=$PATH_TO_YOUR_CLONED_REPO ANSIBLE_ACTION_PLUGINS=$PATH_TO_YOUR_CLONED_REPO/example-playbooks/async_extra/action_plugins ansible-playbook -M $PATH_TO_YOUR_CLONED_REPO/example-playbooks/async_extra/library -i inventory.ini $PATH_TO_YOUR_CLONED_REPO/example-playbooks/replace_node/replace_node.yml \
  -e "replaced_node=10.0.0.1" \
  -e "replaced_node_broadcast_address=10.0.0.1" \
  -e "new_node=new-node1" \
  -e "start_scylla_service=false"
```
