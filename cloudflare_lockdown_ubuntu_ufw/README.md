# cloudflare_lockdown_ubuntu_ufw

Locks down ports 80/443 so only Cloudflare IP ranges (IPv4+IPv6) can reach them.

## Variables

- ufw_allow_ssh (default: true)
- ufw_ssh_port (default: 22)
- ufw_cloudflare_ports (default: [80, 443])
- ufw_cloudflare_ipv4 / ufw_cloudflare_ipv6

## Example

```yaml
- hosts: web
  become: true
  roles:
    - role: ufw_cloudflare_only
      vars:
        ufw_allow_ssh: true
        ufw_ssh_port: 22
