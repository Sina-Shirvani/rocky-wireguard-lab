# Rocky Linux 10 WireGuard Lab

This lab uses a Windows client and one Rocky Linux 10.2 VM in VMware Workstation. It starts with PuTTY access to Rocky over WireGuard, then turns Rocky into a router for a private subnet inside the same VM. The completed setup was verified from Windows with an SSH login and a successful ping to the private endpoint.

## Lab notes

- [Bash command reference](./docs/bash-commands.md)
- [Earlier RHCSA WireGuard session](./docs/rhcsa-wireguard-session.md)
- [Troubleshooting and packet evidence](./docs/troubleshooting.md)

## Topology

```mermaid
flowchart LR
    A["Windows client 10.10.10.1"] ---|"WireGuard over UDP 51820"| B["Rocky wg0 10.10.10.2"]
    B ---|"IPv4 forwarding and firewalld"| C["Rocky lab-host 10.77.0.1"]
    C ---|"veth pair"| D["lab-lan namespace 10.77.0.2"]
```

| Component | Interface or address | Role |
| --- | --- | --- |
| Windows | `10.10.10.1/24` | WireGuard client and PuTTY host |
| Rocky VMware network | `ens160`, `192.168.3.129:51820/UDP` during the lab | Reachable WireGuard endpoint. Use the VM's current address if it differs. |
| Rocky tunnel | `wg0`, `10.10.10.2` | SSH endpoint and gateway to the lab subnet |
| Rocky side of veth | `lab-host`, `10.77.0.1/24` | Gateway for the private link, in the `wg-lab` firewalld zone |
| Namespace side of veth | `lab-peer`, `10.77.0.2/24` | Private endpoint in the `lab-lan` namespace |
| Windows peer routes | `10.10.10.2/32` and `10.77.0.0/24` | Split tunnel for Rocky and the lab subnet |
| Rocky peer route | `10.10.10.1/32` | Associates the Windows tunnel address with its WireGuard peer |

## 1. Bring up WireGuard and verify SSH

If PuTTY already connects through the tunnel, start at [section 2](#2-create-the-private-subnet). The configuration below reconstructs the base setup using placeholders for the keys. On a fresh VM, install the tools and start SSH from the VMware console:

```bash
sudo dnf install wireguard-tools openssh-server iproute firewalld tcpdump nftables
sudo systemctl enable --now sshd firewalld
ip -4 -br addr
firewall-cmd --get-active-zones
```

If `wireguard-tools` is unavailable in the enabled repositories, see the Rocky WireGuard guide under [References](#references) for its EPEL setup steps. Use a separate key pair on each peer. Generate the Windows key with **Add empty tunnel** in WireGuard for Windows. For a new Rocky key pair, run the following in a root shell:

```bash
install -d -m 0700 /etc/wireguard
cd /etc/wireguard
umask 077
wg genkey > rocky.key
wg pubkey < rocky.key > rocky.pub
```

Put the following in `/etc/wireguard/wg0.conf` on Rocky, replacing the placeholders locally. Restrict the completed file with `chmod 600 /etc/wireguard/wg0.conf`. Exchange public keys between peers. Keep all private keys and filled-in configurations out of Git.

```ini
[Interface]
Address = 10.10.10.2/24
ListenPort = 51820
PrivateKey = <ROCKY_PRIVATE_KEY>

[Peer]
PublicKey = <WINDOWS_PUBLIC_KEY>
AllowedIPs = 10.10.10.1/32
```

For a new setup using `wg-quick`, start the tunnel with `sudo systemctl enable --now wg-quick@wg0`. Use one network manager for the interface. In this lab `public` handled the incoming WireGuard traffic and the VM's LAN adapter. On a fresh VM, permit `51820/udp` in the LAN-facing zone and allow the `ssh` service in the zone that handles `wg0`. For this lab's `public` zone:

```bash
sudo firewall-cmd --permanent --zone=public --add-port=51820/udp
sudo firewall-cmd --permanent --zone=public --add-service=ssh
sudo firewall-cmd --reload
```

The `ssh` service above permits SSH on interfaces in `public`. If the VM uses a separate VPN zone or requires SSH access only from the VPN, place the SSH allowance in the VPN zone and use that zone as the policy ingress in section 3. Apply firewall changes from the VMware console, especially if any existing access depends on runtime-only rules.

In WireGuard for Windows, use this tunnel configuration. Substitute the current VMware endpoint and use just `10.10.10.2/32` in `AllowedIPs` if you want to verify SSH before adding the private subnet.

```ini
[Interface]
PrivateKey = <WINDOWS_PRIVATE_KEY>
Address = 10.10.10.1/24

[Peer]
PublicKey = <ROCKY_PUBLIC_KEY>
AllowedIPs = 10.10.10.2/32, 10.77.0.0/24
Endpoint = 192.168.3.129:51820
```

Activate the tunnel and open a PuTTY session to **`10.10.10.2`**, SSH port `22`, with your regular Rocky account. The lab used `sina`. `10.10.10.1` is the Windows address. After attempting SSH, run `sudo wg show` on Rocky and look for a recent handshake and incoming data.

## 2. Create the private subnet

Run these commands once from a Rocky root shell. They assume `10.77.0.0/24` is available in your environment.

```bash
ip netns add lab-lan
ip link add lab-host type veth peer name lab-peer
ip link set lab-peer netns lab-lan

ip addr add 10.77.0.1/24 dev lab-host
ip link set lab-host up

ip -n lab-lan addr add 10.77.0.2/24 dev lab-peer
ip -n lab-lan link set lab-peer up
ip -n lab-lan link set lo up

ip -n lab-lan route add 10.10.10.1/32 via 10.77.0.1
sysctl -w net.ipv4.ip_forward=1
```

The namespace's static route sends replies to Windows via Rocky. Rocky forwards both directions using the original IP addresses. This lab needs no masquerading.

Verify the connected route and the local link:

```bash
ip route get 10.77.0.2
ip -n lab-lan route get 10.10.10.1
ping -c 3 10.77.0.2
```

Expect `dev lab-host src 10.77.0.1` for the first lookup and `via 10.77.0.1 dev lab-peer` for the namespace's route. The local ping confirms the veth path. A Windows ping to `10.77.0.1` confirms reachability to Rocky itself, while a Windows ping to `10.77.0.2` also exercises forwarding and the namespace's return route.

## 3. Apply the verified forwarding policy

In the observed setup, firewalld classified `wg0` ingress as `public`. The working policy used an explicit `public` ingress zone and a separate `wg-lab` egress zone for `lab-host`. Its default target is `CONTINUE`, and the rich rule grants only IPv4 echo requests from the Windows tunnel address to the namespace endpoint. Replies use firewalld's stateful connection tracking.

Run from the VMware console:

```bash
firewall-cmd --permanent --new-zone=wg-lab
firewall-cmd --permanent --zone=wg-lab --change-interface=lab-host

firewall-cmd --permanent --new-policy=wg-lab-ping
firewall-cmd --permanent --policy=wg-lab-ping --add-ingress-zone=public
firewall-cmd --permanent --policy=wg-lab-ping --add-egress-zone=wg-lab
firewall-cmd --permanent --policy=wg-lab-ping \
  --add-rich-rule='rule family="ipv4" source address="10.10.10.1/32" destination address="10.77.0.2/32" icmp-type name="echo-request" accept'

firewall-cmd --reload
firewall-cmd --get-zone-of-interface=lab-host
firewall-cmd --get-active-policies
firewall-cmd --info-policy=wg-lab-ping
```

If the earlier `ANY` ingress and egress version of `wg-lab-ping` already exists, reuse that policy. Skip `--new-policy`, run `firewall-cmd --permanent --policy=wg-lab-ping --remove-ingress-zone=ANY` and `firewall-cmd --permanent --policy=wg-lab-ping --remove-egress-zone=ANY` before adding the explicit zones, and keep its existing rich rule.

Confirm that the Windows peer's `AllowedIPs` includes `10.77.0.0/24`. After saving, reactivate the Windows tunnel if needed. Then test from Windows:

```powershell
ping -n 3 10.77.0.1
ping -n 3 10.77.0.2
```

| Test | Recorded outcome |
| --- | --- |
| PuTTY to `10.10.10.2:22` | Logged in over WireGuard |
| Rocky ping to `10.77.0.2` | Replies from the namespace |
| Windows ping to `10.77.0.1` | Replies from Rocky |
| Windows ping to `10.77.0.2` | Rejected by Rocky before the zone change. Successful after applying the explicit policy. |

## 4. Troubleshooting and packet evidence

| Symptom | Where to look |
| --- | --- |
| PuTTY tries `10.10.10.1` | Use Rocky's `10.10.10.2` address. |
| SSH times out and `wg show` has no handshake after a connection attempt | Check the VMware endpoint address, peer public keys, UDP listener and firewalld allowance. |
| SSH reports `Permission denied` | Check the chosen account and its credentials. A root password reset applies to `root`. |
| Only `10.77.0.1` replies | Check `net.ipv4.ip_forward`, the `FORWARD` policy and the namespace's return route. |
| Windows reports unreachable from `10.10.10.2` | Capture traffic on Rocky to distinguish a missing route from a firewall rejection. |
| The namespace disappears after a reboot | Recreate the veth pair and namespace, then check forwarding and the lab zone binding. |

In the failed case, `tcpdump -nni any 'icmp and host 10.10.10.1'` showed the echo request entering `wg0`, followed by an ICMP administrative rejection sent back through `wg0`. The packet never appeared on `lab-host`.

The scoped nftables trace gave the deciding evidence. Excerpt from the recorded trace, with the repetitive chain jumps omitted:

```text
inet firewalld filter_FORWARD packet: iif "wg0" oif "lab-host" ... ip saddr 10.10.10.1 ip daddr 10.77.0.2 ... icmp type echo-request
inet firewalld filter_FORWARD_POLICIES rule jump filter_FWD_public
inet firewalld filter_FORWARD_POLICIES rule reject with icmpx admin-prohibited (verdict drop)
```

The trace showed that routing selected the intended output interface. The earlier `ANY → ANY` policy appeared as active and had chains in prerouting, but the recorded `FORWARD` path skipped that policy. The explicit `public → wg-lab` zone policy resolved the failure.

To repeat the trace with a single ping, create a temporary rule that sets the trace flag only for this flow:

```bash
nft add table inet wg_lab_trace
nft 'add chain inet wg_lab_trace pre { type filter hook prerouting priority -301; policy accept; }'
nft 'add rule inet wg_lab_trace pre iifname "wg0" ip saddr 10.10.10.1 ip daddr 10.77.0.2 icmp type echo-request meta nftrace set 1'
nft monitor trace
```

Send `ping -n 1 10.77.0.2` from Windows. Stop the monitor with Ctrl+C and remove the temporary table with `nft delete table inet wg_lab_trace`.

## Reboot behavior and next exercise

The firewalld zone and policy were saved permanently. The namespace, veth pair, addresses and namespace route created with `ip` are tied to the running system. Recreate them after reboot. The `sysctl -w` change is also runtime-only unless a boot-time configuration already enables forwarding. Recheck `sysctl net.ipv4.ip_forward` and the `lab-host` zone association before repeating the test.

A follow-on exercise is to run an HTTP service on `10.77.0.2:8080`, then add a separate TCP allowance and verify it from Windows. This write-up records the completed SSH and routed ICMP tests. HTTP verification is pending.

## References

- [Rocky Linux WireGuard VPN guide](https://docs.rockylinux.org/guides/security/wireguard_vpn/)
- [Linux network namespaces manual](https://man7.org/linux/man-pages/man7/network_namespaces.7.html)
- [Firewalld policy concepts](https://firewalld.org/documentation/concepts.html)
- [nftables ruleset tracing](https://wiki.nftables.org/wiki-nftables/index.php/Ruleset_debug/tracing)
