Upgrade ScyllaDB version on cluster nodes. Supports both minor and major upgrades.

## Prerequisites

- Cluster created following the [Create Cluster](Create-Cluster) guide
- [Saved configuration](Create-Cluster#saving-your-configuration) from cluster creation
- Review [Scylla upgrade documentation](https://docs.scylladb.com/upgrade/) for supported upgrade paths

## Inventory

This simulation uses the same cluster from the [Create Cluster](Create-Cluster) example.

```ini
[scylla:children]
scylla-dc1
scylla-dc2

[scylla-dc1]
node1 ansible_host=10.0.0.1 rack=a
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

## Suspend Scylla Manager

Suspend Scylla Manager tasks before upgrading:

```bash
sctool --cluster mycluster suspend
```

## Upgrade

This playbook uses variables from [ansible-scylla-node](../Roles/ansible-scylla-node).

### Update Params File

Set the target version in your params file (`group_vars/scylla.yml`):

```yaml
scylla_version: 2026.1
```

### Role Variables

For a complete list of upgrade-related variables and their descriptions, see the [ansible-scylla-node/defaults/main.yml](https://github.com/scylladb/scylla-ansible-roles/blob/master/ansible-scylla-node/defaults/main.yml).

Key upgrade variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `upgrade_version` | `false` | Enable upgrade mode |
| `upgrade_major` | `false` | Major version upgrade |
| `upgrade_skip_validation` | `false` | Skip all validations |
| `upgrade_skip_upgrade_path_validation` | `false` | Skip upgrade path validation |
| `upgrade_generate_snapshots` | `false` | Generate snapshots before upgrade |
| `upgrade_rollback_on_failure` | `true` | Rollback on failure |
| `upgrade_backup_path` | `/root/scylla-backup` | Backup directory |

### Trigger Upgrade

Use `--limit` to upgrade specific nodes or entire DCs.

For minor upgrades (within the same release, e.g., 2025.2.0 -> 2025.2.1):

```bash
ANSIBLE_ROLES_PATH=$PATH_TO_YOUR_CLONED_REPO ansible-playbook -i inventory.ini $PATH_TO_YOUR_CLONED_REPO/example-playbooks/rolling_ops/rolling_minor_upgrade.yml --limit scylla-dc1
```

For major upgrades (to the next release, e.g., 2025.1 -> 2025.2 or 2025.x -> 2026.x):

```bash
ANSIBLE_ROLES_PATH=$PATH_TO_YOUR_CLONED_REPO ansible-playbook -i inventory.ini $PATH_TO_YOUR_CLONED_REPO/example-playbooks/rolling_ops/rolling_major_upgrade.yml
```

## Resume Scylla Manager

Resume Scylla Manager tasks after upgrade:

```bash
sctool --cluster mycluster resume
```
