Deploy and manage ScyllaDB cluster nodes. This role handles:

- ScyllaDB installation (online/offline)
- RAID and IO configuration
- Cluster initialization with seed selection
- Scylla Manager agent setup
- SSL/TLS configuration
- Encryption at rest
- Rolling upgrades

## Requirements

- Ansible 6.7.0+
- SSH access to target nodes

## Inventory

The inventory must define a `[scylla]` group with your cluster nodes. Node-specific properties `dc` and `rack` are mandatory and can be defined either in the inventory file or in host variables.

**Minimal inventory:**

```ini
[scylla]
node1 ansible_host=10.0.0.1 dc=dc1 rack=rack1
node2 ansible_host=10.0.0.2 dc=dc1 rack=rack1
node3 ansible_host=10.0.0.3 dc=dc2 rack=rack2
```

## Role Variables

For a complete list of variables and their descriptions, see the [defaults/main.yml](https://github.com/scylladb/scylla-ansible-roles/blob/master/ansible-scylla-node/defaults/main.yml).

### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `scylla_version` | Scylla version to install (or `latest`) | `6.2`, `2024.2`, `latest` |
| `scylla_cluster_name` | Name of the Scylla cluster | `mycluster` |

### Scylla Installation

| Variable | Default | Description |
|----------|---------|-------------|
| `scylla_edition` | `enterprise` | Scylla edition: `oss` or `enterprise` |
| `scylla_install_type` | `online` | `online` or `offline` deployment |
| `install_only` | `false` | Install Scylla binaries without configuration |
| `scylla_debian_dependencies` | `[curl, wget, python3-yaml, nvme-cli, netcat]` | Debian/Ubuntu packages |
| `scylla_redhat_dependencies` | `[systemd-udev, policycoreutils, python3-pyyaml, nvme-cli, nmap-ncat]` | RHEL/CentOS packages |

### Repository Configuration

**Debian/Ubuntu:**

| Variable | Default | Description |
|----------|---------|-------------|
| `scylla_deb_repos` | Auto-detected | Repository URLs (`.list` files) |
| `scylla_repo_keyserver` | `hkp://keyserver.ubuntu.com:80` | GPG keyserver |
| `scylla_repo_keys` | See defaults | GPG key IDs |
| `scylla_repo_keyring_dir` | `/etc/apt/keyrings/` | Directory for signed-by keyring |

**RHEL/CentOS:**

| Variable | Default | Description |
|----------|---------|-------------|
| `scylla_rpm_repos` | Auto-detected | Repository URLs (`.repo` files) |

**ELRepo Kernel (CentOS/RHEL 7):**

| Variable | Default | Description |
|----------|---------|-------------|
| `elrepo_kernel` | `false` | Install newer kernel from ELRepo |
| `reboot_after_kernel_upgrade` | `false` | Reboot after kernel installation |

### Cluster Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `scylla_nic` | `{{ ansible_default_ipv4.interface }}` | Network interface |
| `scylla_snitch` | `GossipingPropertyFileSnitch` | Snitch to use |
| `scylla_seeds` | First host in `scylla` group | Seed node IPs |

**Address Configuration:**

| Variable | Default | Description |
|----------|---------|-------------|
| `scylla_listen_address` | Node's IP | Listen address |
| `scylla_rpc_address` | Node's IP | RPC address |
| `scylla_broadcast_address` | Node's IP | Broadcast address |
| `scylla_api_address` | `127.0.0.1` | API listen address |
| `scylla_api_port` | `10000` | API port |

**Rack/DC Configuration** (for GossipingPropertyFileSnitch):

| Variable | Default | Description |
|----------|---------|-------------|
| `gpfs_prefer_local` | `true` | GPFS prefer local setting |

### IO Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `scylla_io_probe` | `true` | Auto-detect IO settings |
| `scylla_io_probe_dc_aware` | `false` | Probe per-DC instead of per-cluster |
| `always_replace_io_conf` | `false` | Always overwrite `io.conf` |
| `always_replace_io_properties` | `false` | Always overwrite `io_properties.yaml` |

By default, the role auto-detects IO settings on one node and applies them to all nodes. To override with custom values:

```yaml
io_properties:
  disks:
    - mountpoint: /var/lib/scylla/data
      read_iops: 10962999
      read_bandwidth: 348093056
      write_iops: 9722999
      write_bandwidth: 352182944
```

### RAID Configuration

`scylla_raid_setup` takes precedence over `detect_nvmes`. If `scylla_raid_setup` is set, `detect_nvmes` is ignored.

| Variable | Default | Description |
|----------|---------|-------------|
| `scylla_raid_setup` | Unset | List of disks for RAID-0 |
| `scylla_raid_online_discard` | `false` | Enable online discard |
| `detect_nvmes` | `false` | Auto-detect unmounted NVMe disks |

### Scylla Manager Integration

| Variable | Default | Description |
|----------|---------|-------------|
| `scylla_manager_enabled` | `true` | Install Manager agent |
| `scylla_manager_deb_repo_url` | Auto | Debian repo URL |
| `scylla_manager_rpm_repo_url` | Auto | RPM repo URL |
| `scylla_manager_agent_upgrade` | `true` | Upgrade agent if newer available |
| `scylla_manager_agent_config` | Unset | Agent backup configuration |

Agent backup configuration:

```yaml
scylla_manager_agent_config: |
  s3:
    access_key_id: your_access_key
    secret_access_key: your_secret_key
    provider: AWS
    region: us-east-1
```

### SSL/TLS Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `ssl_internode_enabled` | `true` | Enable internode encryption |
| `ssl_internode_encryption` | `all` | Internode encryption mode |
| `ssl_client_enabled` | `true` | Enable client encryption |
| `ssl_regenerate_node_certs` | `false` | Force certificate regeneration |

### Encryption at Rest

| Variable | Default | Description |
|----------|---------|-------------|
| `handle_system_keys` | `false` | Manage system encryption keys |
| `handle_table_keys` | `false` | Manage table encryption keys |
| `system_info_encryption_local` | (disabled) | Local key provider |
| `system_info_encryption_kmip` | (disabled) | KMIP key provider |
| `system_info_encryption_kms` | (disabled) | AWS KMS provider |

### Authentication

| Variable | Default | Description |
|----------|---------|-------------|
| `scylla_authentication` | `true` | Enable auth (PasswordAuthenticator/CassandraAuthorizer) |
| `adjust_system_auth_replication` | `false` | Auto-adjust system_auth RF |
| `system_auth_rf` | `3` | System auth replication factor |

### Scylla YAML Parameters

```yaml
scylla_yaml_params:
  authorizer: CassandraAuthorizer
  authenticator: PasswordAuthenticator
  internode_compression: all
```

### Service Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `start_scylla_service` | `true` | Start Scylla after setup |
| `scylla_bootstrap_wait_time_sec` | `25200` | Bootstrap timeout |
| `full_inventory` | `true` | Inventory contains entire cluster |

### Skipping Setup Steps

| Variable | Default | Description |
|----------|---------|-------------|
| `skip_coredump` | `false` | Skip coredump configuration |
| `skip_cpuset` | `false` | Skip CPU set configuration |
| `skip_sysconfig` | `false` | Skip sysconfig setup |
| `skip_selinux` | `false` | Skip SELinux configuration |
| `skip_ntp` | `false` | Skip NTP configuration |
| `skip_swap` | `false` | Skip swap configuration |
| `devmode` | `false` | Enable developer mode |
| `swap_file_size_mb` | `0` | Swap file size (0 = auto) |

### Upgrading

| Variable | Default | Description |
|----------|---------|-------------|
| `upgrade_version` | `false` | Enable upgrade mode |
| `upgrade_major` | `false` | Major version upgrade |
| `upgrade_skip_validation` | `false` | Skip upgrade path validation |
| `upgrade_rollback_on_failure` | `true` | Rollback on failure |
| `upgrade_backup_path` | `/root/scylla-backup` | Backup directory |

## Outputs

After a successful run:

- `scyllamgr_auth_token.txt` - Manager agent auth token (in inventory directory)
- SSL certificates and keys - Generated locally in inventory directory by default:
  - CA: `{{ inventory_dir }}/ssl/ca/{{ cluster_name }}-ca.{crt,pem}`
  - Per-node certs: `{{ inventory_dir }}/ssl/{{ inventory_hostname }}/{{ inventory_hostname }}.{crt,pem}`
  - Paths are configurable via `ssl_localhost_ca_path`, `ssl_localhost_cert_path`, etc.
- `cqlshrc` - CQL shell configuration with SSL settings (in inventory directory)
