# ansible-tailscale

Manages a Tailscale tailnet via the Tailscale REST API (`api.tailscale.com/api/v2`). Unlike most Ansible roles, this role does not SSH to managed hosts. All operations run against `localhost` with `connection: local` and communicate exclusively with the Tailscale API.

Supported operations: approving advertised subnet routes, disabling key expiry on designated devices, enforcing MagicDNS nameservers, pushing ACL policies, and generating new auth keys.

## Requirements

- Ansible 2.15 or later
- A valid Tailscale API token with admin privileges ([generate one here](https://login.tailscale.com/admin/settings/keys))
- No packages are installed on managed hosts

## Role Variables

All variables are defined in `defaults/main.yml`.

### Core settings

| Variable | Default | Description |
|---|---|---|
| `tailscale_api_token` | `""` | API token with admin privileges. Required. Use Ansible Vault. |
| `tailscale_api_base_url` | `"https://api.tailscale.com/api/v2"` | Tailscale API base URL |
| `tailscale_tailnet` | `"-"` | Tailnet identifier; `-` resolves to the default tailnet for the API token |

### Route management (`tailscale_manage_routes`)

| Variable | Default | Description |
|---|---|---|
| `tailscale_router_hostname` | `""` | Hostname of the device advertising subnet routes |
| `tailscale_advertised_routes` | `[]` | Subnet routes to auto-approve (e.g. `["10.0.0.0/24"]`) |

### Device management (`tailscale_manage_devices`)

| Variable | Default | Description |
|---|---|---|
| `tailscale_no_expiry_nodes` | `[]` | Hostnames to disable key expiry on (always-on nodes) |

### DNS management (`tailscale_manage_dns`)

| Variable | Default | Description |
|---|---|---|
| `tailscale_dns_nameservers` | `[]` | DNS nameservers to enforce for the tailnet |
| `tailscale_dns_magic_dns` | `true` | Whether MagicDNS is enabled |

### Auth key generation (`tailscale_generate_key`)

| Variable | Default | Description |
|---|---|---|
| `tailscale_auth_key_reusable` | `false` | Whether the generated key is reusable |
| `tailscale_auth_key_ephemeral` | `false` | Whether the generated key is ephemeral |
| `tailscale_auth_key_preauthorized` | `true` | Whether devices skip approval when using the key |
| `tailscale_auth_key_expiry_seconds` | `86400` | Key expiry in seconds (default: 24 hours) |
| `tailscale_auth_key_tags` | `[]` | Tags to apply to devices using the key (must be defined in the tailnet policy) |

### Feature toggles

All features default to `false`. Enable only what you need.

| Toggle | Default | What it does |
|---|---|---|
| `tailscale_manage_routes` | `false` | Approve advertised subnet routes on `tailscale_router_hostname` |
| `tailscale_manage_devices` | `false` | Report devices and disable key expiry for nodes in `tailscale_no_expiry_nodes` |
| `tailscale_manage_dns` | `false` | Enforce MagicDNS nameservers and MagicDNS state |
| `tailscale_manage_acl` | `false` | Push `files/policy.json` to the tailnet ACL |
| `tailscale_generate_key` | `false` | Generate and print a new auth key (opt-in, one-shot) |

## Dependencies

None.

## Usage

This role runs against `localhost` — it calls the Tailscale API and does not SSH to any host.

### Playbook example

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: false
  roles:
    - role: ansible-tailscale
      vars:
        tailscale_api_token: "{{ vault_tailscale_api_token }}"
        tailscale_manage_routes: true
        tailscale_router_hostname: "my-subnet-router"
        tailscale_advertised_routes:
          - "10.0.0.0/24"
        tailscale_manage_devices: true
        tailscale_no_expiry_nodes:
          - "my-subnet-router"
```

### Approve routes only

```bash
ansible-playbook site.yml -e tailscale_manage_routes=true
```

### Generate a new auth key

```bash
ansible-playbook site.yml -e tailscale_generate_key=true
```

### Push an ACL policy

Export the current policy from the Tailscale admin console (Access Controls tab) and save it as `files/policy.json`. The `policy.json.example` in this role shows the expected structure.

```bash
ansible-playbook site.yml -e tailscale_manage_acl=true
```

## Security

Set `tailscale_api_token` via Ansible Vault. Never commit the raw token to version control.

```yaml
# inventories/group_vars/all/secrets.yml (vault-encrypted)
vault_tailscale_api_token: "tskey-api-..."
```

```yaml
# defaults/main.yml or playbook vars
tailscale_api_token: "{{ vault_tailscale_api_token }}"
```

## License

MIT

## Author

Larry Smith Jr. ([@mrlesmithjr](https://github.com/mrlesmithjr))
