> **This repository is archived and no longer maintained.** It was never released. Tailscale's own install script or its Terraform provider are better options. Existing Galaxy installs keep working, but there will be no further fixes.

# ansible-tailscale

Manages a Tailscale tailnet via the Tailscale REST API (`api.tailscale.com/api/v2`). This role does not install Tailscale on any host; all operations run against `localhost` with `connection: local` and communicate exclusively with the Tailscale API.

Supported operations: approving advertised subnet routes, disabling key expiry on designated devices, enforcing DNS nameservers and MagicDNS state, pushing ACL policies, and generating new auth keys.

## Requirements

- Ansible 2.15 or later
- A Tailscale API token with admin scope ([generate one here](https://login.tailscale.com/admin/settings/keys)); store it in Ansible Vault (see [Security](#security))
- No additional collections required; all tasks use `ansible.builtin` modules only
- No packages are installed on managed hosts

## Feature Toggles

All features default to `false`. Nothing runs without explicit opt-in.

| Toggle | Default | What it does |
|---|---|---|
| `tailscale_manage_routes` | `false` | Queries the device list, finds `tailscale_router_hostname`, and approves any unapproved routes from `tailscale_advertised_routes` |
| `tailscale_manage_devices` | `false` | Reports all tailnet devices and disables key expiry for any hostname listed in `tailscale_no_expiry_nodes` |
| `tailscale_manage_dns` | `false` | Enforces `tailscale_dns_nameservers` and the `tailscale_dns_magic_dns` MagicDNS setting on the tailnet |
| `tailscale_manage_acl` | `false` | Validates and pushes the ACL policy file to the tailnet (see [ACL Management](#acl-management)) |
| `tailscale_generate_key` | `false` | Generates a new pre-authorized auth key and prints it once to stdout (see [Security](#security)) |

## Role Variables

All variables are defined in `defaults/main.yml`.

### Core settings

| Variable | Default | Description |
|---|---|---|
| `tailscale_api_token` | `""` | API token with admin scope. Required. Use Ansible Vault. |
| `tailscale_api_base_url` | `"https://api.tailscale.com/api/v2"` | Tailscale API base URL |
| `tailscale_tailnet` | `"-"` | Tailnet identifier; `-` resolves to the default tailnet for the API token |

### Route management (`tailscale_manage_routes`)

| Variable | Default | Description |
|---|---|---|
| `tailscale_router_hostname` | `""` | Hostname of the device advertising subnet routes |
| `tailscale_advertised_routes` | `[]` | Subnet CIDRs to approve (e.g. `["10.0.0.0/24"]`); only routes already advertised by the device are approved |

### Device management (`tailscale_manage_devices`)

| Variable | Default | Description |
|---|---|---|
| `tailscale_no_expiry_nodes` | `[]` | Hostnames to disable key expiry on; skips nodes where expiry is already disabled |

### DNS management (`tailscale_manage_dns`)

| Variable | Default | Description |
|---|---|---|
| `tailscale_dns_nameservers` | `[]` | DNS nameserver IPs to enforce for the tailnet |
| `tailscale_dns_magic_dns` | `true` | Whether MagicDNS is enabled |

### ACL management (`tailscale_manage_acl`)

| Variable | Default | Description |
|---|---|---|
| `tailscale_acl_policy_path` | `""` | Path to the ACL policy JSON file; defaults to `files/policy.json` inside the role if unset |

### Auth key generation (`tailscale_generate_key`)

| Variable | Default | Description |
|---|---|---|
| `tailscale_auth_key_reusable` | `false` | Whether the generated key can be used more than once |
| `tailscale_auth_key_ephemeral` | `false` | Whether devices authenticated with the key are removed on disconnect |
| `tailscale_auth_key_preauthorized` | `true` | Whether devices skip admin approval when using the key |
| `tailscale_auth_key_expiry_seconds` | `86400` | Key validity period in seconds (default: 24 hours) |
| `tailscale_auth_key_tags` | `[]` | Tags to apply to devices using the key; tags must be defined in the tailnet policy before use |

## ACL Management

Before setting `tailscale_manage_acl: true`, populate `files/policy.json` inside the role directory. The role will fail at the file-existence check if the file is absent.

`files/policy.json.example` shows the expected schema:

```json
{
  "grants": [
    {
      "src": ["*"],
      "dst": ["*"],
      "ip": ["*"]
    }
  ],
  "ssh": [
    {
      "action": "check",
      "src": ["autogroup:member"],
      "dst": ["autogroup:self"],
      "users": ["autogroup:nonroot", "root"]
    }
  ]
}
```

To store your policy file outside the role directory, set `tailscale_acl_policy_path` to its absolute path. The role validates the policy against the Tailscale API before pushing it and will fail the play if validation returns errors.

Export your current policy from the Tailscale admin console (Access Controls tab) to use as a starting point.

## Security

**API token**: Set `tailscale_api_token` via Ansible Vault. Never commit the raw token to version control.

```yaml
# inventories/group_vars/all/secrets.yml (vault-encrypted)
vault_tailscale_api_token: "tskey-api-..."
```

```yaml
# playbook or role vars
tailscale_api_token: "{{ vault_tailscale_api_token }}"
```

**Auth key generation**: When `tailscale_generate_key: true`, the generated key is printed in plaintext via a `debug` task. Ansible's `no_log` does not suppress `debug` output. Do not run this play with `--log-path` or in any CI system that captures or stores stdout. Copy the key from the terminal output and store it immediately in Ansible Vault or a secrets manager.

## Example Playbook

This example enables route management only. Set `vault_tailscale_api_token` in an Ansible Vault file before running.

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
```

Run it:

```bash
ansible-playbook site.yml --ask-vault-pass
```

## Dependencies

None.

## License

MIT

## Author

Larry Smith Jr. ([@mrlesmithjr](https://github.com/mrlesmithjr))
