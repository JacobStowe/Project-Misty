# Project-Misty
Linux Based VM isolation for Claude Code hosted via Home Server using Proxmox
# Project Misty

Isolating a Linux VM on Proxmox.

Notes on cutting a Proxmox VM off from the home LAN while keeping internet access, for use in security testing.

Network details are placeholders:

| Placeholder | Meaning |
| --- | --- |
| `<LAN>` | Local subnet in CIDR form, such as `192.0.2.0/24` |
| `<GATEWAY>` | Router, which is also the DNS server |
| `<VM_IP>` | Address of the isolated VM |
| `<VMID>` | Proxmox ID of the VM |

## Starting point

The KVM guest sat directly on the LAN through `vmbr0`. From inside it, the router, the Proxmox host and other devices were all reachable.

## Firewall

The Datacenter firewall must be enabled (`enable: 1` in `/etc/pve/firewall/cluster.fw`). This affects the whole host, so keep console access available in case of lockout.

The VM’s network device needs `firewall=1`:

```bash
grep ^net /etc/pve/qemu-server/<VMID>.conf
```

`/etc/pve/firewall/<VMID>.fw`:

```
[OPTIONS]

enable: 1
dhcp: 1
policy_in: DROP
policy_out: ACCEPT

[RULES]

IN ACCEPT -source <LAN> -p tcp -dport 22 -log nolog
OUT ACCEPT -dest <GATEWAY> -p udp -dport 53 -log nolog
OUT ACCEPT -dest <GATEWAY> -p tcp -dport 53 -log nolog
OUT DROP -dest <LAN> -log nolog
OUT DROP -dest fe80::/10 -log nolog
```

This allows DNS to the router and SSH into the VM from the LAN, blocks other connections from the VM to the LAN, and leaves internet access open.

## Mistakes to avoid

- A leading `|` on a rule means it is disabled.
- The VM needs its own `[OPTIONS]` section with `enable: 1`.
- Rules blocking the VM’s own connections are `OUT`, not `IN`.
- DNS rules match the destination port (`-dport 53`), not the source port.
- An IPv4 rule does not cover IPv6. A LAN device stayed reachable over its link-local address until the `fe80::/10` rule was added.
- After editing, print the file to confirm it saved.

## Test results

Run from inside the VM after applying the rules.

| Test | Result |
| --- | --- |
| Ping to LAN devices | No replies |
| TCP to LAN device ports, router admin page and Proxmox host | Blocked or closed |
| IPv6 link-local to a LAN device | Blocked |
| DNS port on `<GATEWAY>` | Open, as intended |
| Internet ping and HTTPS | Working |

## Not yet verified

- SSH into the VM from another device on the LAN.
- VPN kill switch: with the VPN disconnected, the VM should have no outside access.

## Limits

- Outbound internet access is unrestricted by these firewall rules.
- Take a Proxmox snapshot before any risky test.

## Other changes on the VM

- Magnet links open with qBittorrent, set in `~/.config/mimeapps.list`: `x-scheme-handler/magnet=org.qbittorrent.qBittorrent.desktop`
- Claude Code: the Gmail, Calendar, Drive and Chrome tools are blocked through `permissions.deny` in `~/.claude/settings.json`.
- Claude Code: standing rules in `~/.claude/CLAUDE.md` cover no NAS access, asking before unrequested actions, keeping the isolation intact and keeping conversations private.
