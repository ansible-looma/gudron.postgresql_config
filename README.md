# gudron.postgresql_config

Ansible role that **generates PostgreSQL configuration files** from a single
set of variables:

- `postgresql.conf` — main server configuration;
- `pg_hba.conf` — client authentication rules;
- an optional env file with `POSTGRES_*` variables for the container-based
  installation method.

The role contains **no PostgreSQL installation logic** — it only renders
files. It is normally invoked from the wrapper role `gudron.postgresql`
before the chosen installation-method role (`gudron.postgresql_app` or
`gudron.postgresql_docker`). The method roles consume the ready-made files
from the output directory (`postgresql_config_dest`) — e.g. by mounting it
into the container or copying/symlinking the files into the cluster data
directory.

Supported PostgreSQL major versions: **16, 17, 18, 19**. Other versions are
rejected by validation.

## Requirements

- Ansible >= 2.14.

## Role variables

### Core

| Variable | Default | Description |
|---|---|---|
| `postgresql_config_version` | `"{{ postgresql_version \| default(17) }}"` | PostgreSQL major version the configuration is generated for. Integer, one of `16`, `17`, `18`, `19`. Anything else fails validation. Falls back to the legacy shared `postgresql_version` when set. |
| `postgresql_config_dest` | `/opt/postgresql/config` | Output directory for all generated files. Created by the role if missing. Installation-method roles read the generated files from here. |

### Destination directory ownership

| Variable | Default | Description |
|---|---|---|
| `postgresql_config_dest_owner` | `root` | Owner of `postgresql_config_dest`. |
| `postgresql_config_dest_group` | `root` | Group of `postgresql_config_dest`. |
| `postgresql_config_dest_mode` | `'0755'` | Mode of `postgresql_config_dest`. |

### Generated file ownership

| Variable | Default | Description |
|---|---|---|
| `postgresql_config_file_owner` | `root` | Owner of `postgresql.conf`, `pg_hba.conf` and the env file. |
| `postgresql_config_file_group` | `root` | Group of the generated files. |
| `postgresql_config_file_mode` | `'0640'` | Mode of `postgresql.conf` and `pg_hba.conf`. |

### postgresql.conf parameters

The final `postgresql.conf` is built by merging, in order (later wins):

1. built-in base defaults (`vars/main.yml`),
2. version-specific additions/removals for `postgresql_config_version`,
3. `postgresql_config_preset_parameters`,
4. `postgresql_config_parameters`,
5. `postgresql_config_extra_parameters`.

Keys are rendered sorted alphabetically, so output is stable across runs.
Values are rendered as: booleans → `on`/`off`, numbers → bare, lists →
comma-joined and quoted, everything else → single-quoted (embedded quotes
are doubled).

| Variable | Default | Description |
|---|---|---|
| `postgresql_config_parameters` | `{}` | Map of `postgresql.conf` settings overriding the built-in version-aware defaults (e.g. `shared_buffers`, `max_connections`, `listen_addresses`, `port`). |
| `postgresql_config_preset_parameters` | `{}` | Map of preset `postgresql.conf` settings merged into the effective parameters **before** `postgresql_config_parameters`, so user-supplied parameters win on conflicts. Used by the wrapper role to inject the Debian cluster settings for the app installation method. |
| `postgresql_config_extra_parameters` | `{}` | Map of arbitrary additional `postgresql.conf` settings the role does not model explicitly. Rendered verbatim. |

### pg_hba.conf rules

| Variable | Default | Description |
|---|---|---|
| `postgresql_config_hba_default_rules_enabled` | `true` | When `true`, the built-in default rules are prepended: `local all all peer`, `host all all 127.0.0.1/32 scram-sha-256`, `host all all ::1/128 scram-sha-256`. Set to `false` to define the whole file yourself. |
| `postgresql_config_hba_rules` | `[]` | List of additional rules. Each rule is a map with keys: `type` (`local`, `host`, `hostssl`, `hostnossl`, `hostgssenc`, `hostnogssenc`), `database`, `user`, `method`; `address` (CIDR, required for non-`local` rules); optional `options` (map rendered as sorted `key=value` pairs, or a raw string). Rules are validated. |

### Env file for the container installation method

| Variable | Default | Description |
|---|---|---|
| `postgresql_config_env_file_enabled` | `false` | Whether to generate the env file. |
| `postgresql_config_env_file_required` | `false` | Forces env file generation regardless of `postgresql_config_env_file_enabled`. Used by the wrapper role for the docker installation method, where the container receives its superuser credentials through the env file. |
| `postgresql_config_env_file_name` | `postgresql.env` | File name inside `postgresql_config_dest`. |
| `postgresql_config_env_file_mode` | `'0600'` | Mode of the env file (contains secrets). |
| `postgresql_config_env_extra` | `{}` | Extra `KEY=value` entries merged into the env file (e.g. `POSTGRES_INITDB_ARGS`). |
| `postgresql_admin_user` | `postgres` | Written as `POSTGRES_USER`. |
| `postgresql_admin_password` | `''` | Written as `POSTGRES_PASSWORD`. **Required when the env file is enabled** — the role fails validation otherwise. |
| `postgresql_database` | `''` | Written as `POSTGRES_DB`. When empty, `POSTGRES_DB` is omitted (the container image falls back to `POSTGRES_USER`). |

Entries are rendered sorted by key, so output is stable.

## Secrets

Secrets (currently only `postgresql_admin_password`) enter generated files
**only via variables intended to be filled from ansible-vault**. Never put
real secret values into `defaults/`, playbooks or inventory in plain text.
Store them vaulted in `group_vars` (e.g. a `vault_`-prefixed variable
referenced from a plain variable) and run playbooks with
`--ask-vault-pass` or `--vault-password-file`.

The env file is rendered with `no_log: true` and mode `0600` so the
password does not leak into logs or diffs.

## Example playbook

```yaml
---
- name: Configure PostgreSQL
  hosts: postgresql_servers
  become: true
  vars:
    postgresql_config_version: 17
    postgresql_config_dest: /opt/postgresql/config
    postgresql_config_parameters:
      listen_addresses: '*'
      max_connections: 200
      shared_buffers: 512MB
    postgresql_config_extra_parameters:
      jit: 'off'
    postgresql_config_hba_rules:
      - type: host
        database: appdb
        user: app
        address: 10.0.0.0/8
        method: scram-sha-256
    # Container method only:
    postgresql_config_env_file_enabled: true
    postgresql_admin_user: postgres
    postgresql_admin_password: "{{ vault_postgresql_admin_password }}"
    postgresql_database: appdb
  roles:
    - role: gudron.postgresql_config
```

In the full ecosystem you normally do **not** call this role directly —
the wrapper role `gudron.postgresql` calls it first, then delegates to the
chosen installation-method role (`gudron.postgresql_app` or
`gudron.postgresql_docker`), which consumes the files from
`postgresql_config_dest`:

- `postgresql.conf` / `pg_hba.conf` — copied into the cluster data
  directory or bind-mounted into the container;
- `postgresql.env` — passed to the container runtime as `--env-file`.

## Testing

The role ships with a `molecule/default` scenario (Docker driver):

```bash
molecule converge      # apply the role to a test container
molecule idempotence   # verify a second run reports no changes
molecule verify        # assert file presence, modes and content
molecule destroy
```

## License

MIT
