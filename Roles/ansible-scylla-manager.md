Deploy and manage Scylla Manager. This role:

- Installs Scylla Manager server
- Deploys a local Scylla instance for the Manager datastore
- Connects Scylla clusters to the Manager

## Requirements

- Ansible 6.7.0+
- SSH access to Manager host(s)
- A deployed Scylla cluster with agents configured (use `ansible-scylla-node`)

## Inventory

The inventory must define both `[scylla-manager]` and `[scylla]` groups.

```ini
[scylla-manager]
manager1 ansible_host=10.0.0.10

[scylla]
node1 ansible_host=10.0.0.1 dc=dc1 rack=rack1
node2 ansible_host=10.0.0.2 dc=dc1 rack=rack1
node3 ansible_host=10.0.0.3 dc=dc2 rack=rack2
```

## Role Variables

For a complete list of variables and their descriptions, see the [defaults/main.yml](https://github.com/scylladb/scylla-ansible-roles/blob/master/ansible-scylla-manager/defaults/main.yml).

### Required: Cluster Connection

Define clusters to connect to Manager using `scylla_clusters`:

```yaml
scylla_clusters:
  - cluster_name: "mycluster"
    host: "{{ groups['scylla'][0] }}"
    auth_token_file: scyllamgr_auth_token.txt
    without_repair: false
```

| Parameter | Required | Description |
|-----------|----------|-------------|
| `cluster_name` | Yes | Name for the cluster in Manager |
| `host` | Yes | IP of any Scylla node in the cluster |
| `auth_token_file` | No* | Path to file containing auth token |
| `without_token` | No | Skip token authentication |
| `without_repair` | No | Skip automatic repair scheduling |
| `username` | No | CQL username for health checks |
| `password` | No | CQL password |

*Required unless `without_token: true`.

### Manager Repository

| Variable | Default | Description |
|----------|---------|-------------|
| `scylla_manager_deb_repo_url` | Auto (3.5) | Debian/Ubuntu repo URL |
| `scylla_manager_rpm_repo_url` | Auto (3.5) | RHEL/CentOS repo URL |
| `scylla_manager_repo_keys` | See defaults | GPG keys for repo |
| `scylla_repo_keyserver` | `hkp://keyserver.ubuntu.com:80` | GPG keyserver |
| `scylla_repo_keyring_dir` | `/etc/apt/keyrings/` | APT keyring directory |
| `scylla_repo_keyringfile` | Auto | Path to signed-by keyring |

### Internal ScyllaDB Datastore

Manager uses a local Scylla instance for its datastore. Configure via `scylla_manager_db_vars`:

| Variable | Default | Description |
|----------|---------|-------------|
| `scylla_version` | `latest` | Scylla version for Manager's DB |
| `scylla_manager_db_vars.scylla_deb_repos` | Auto | Debian repo URLs |
| `scylla_manager_db_vars.scylla_rpm_repos` | Auto | RHEL repo URLs |
| `scylla_manager_db_vars.scylla_repo_keys` | See defaults | GPG keys |
| `scylla_manager_db_vars.scylla_dependencies` | `[curl, wget]` | Required packages |

### Upgrading

| Variable | Default | Description |
|----------|---------|-------------|
| `enable_upgrade` | `false` | Upgrade Manager if already installed |
