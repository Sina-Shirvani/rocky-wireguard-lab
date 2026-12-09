# Bash command reference

This is the Rocky console and PuTTY command history for the routed WireGuard lab. Repeated commands are listed once. Commands used to diagnose a failure are grouped with that failure in the [troubleshooting notes](./troubleshooting.md). The [earlier RHCSA session](./rhcsa-wireguard-session.md) has its own record.

Shell blocks that omit `sudo` assume a root shell. Use the VMware console for boot recovery or firewall reloads if the SSH session depends on runtime-only access.

## 1. Check the VM, WireGuard, and SSH

```bash
cat /etc/rocky-release
ip -br addr
ip -4 -br addr
ip route
sudo wg show
systemctl is-active sshd
```

The following probe was suggested before using the existing tunnel. It creates a throwaway namespace and tests whether the running kernel can create a WireGuard interface there.

```bash
probe="vpn-probe-$$"
sudo ip netns add "$probe" &&
  sudo ip -n "$probe" link add wg-test type wireguard
sudo ip netns del "$probe"
```

WireGuard was already installed. The earlier session records the package and tool version. The SSH service and regular account commands below were offered as conditional recovery steps. Use the account reset only if you actually need it.

```bash
systemctl enable --now sshd
passwd sina
```

## 2. Recover a local login from the VMware console

In GRUB, append `rd.break` to the end of the existing `linux` line and boot it with Ctrl+X. This is a GRUB edit. Then run the Bash commands from the recovery prompt:

```bash
mount -o remount,rw /sysroot
chroot /sysroot
awk -F: '$6 ~ /^\/home\// {print $1, $6}' /etc/passwd
passwd root
touch /.autorelabel
exit
exit
```

Use `passwd YOUR_USERNAME` in place of `passwd root` if recovering the regular account. The screenshot showed the following diagnostic printing `outside chroot`, so the reset needed to run after entering `chroot /sysroot`.

```bash
test -f /sysroot/etc/rocky-release && echo "outside chroot" || echo "inside chroot"
```

The two printed labels are diagnostic output. The [troubleshooting notes](./troubleshooting.md) document the earlier boot panic and the successful console recovery.

## 3. Build the namespace and enable routing

Run these once on a fresh boot or after the old namespace and veth have been removed.

```bash
sudo ip netns add lab-lan
sudo ip link add lab-host type veth peer name lab-peer
sudo ip link set lab-peer netns lab-lan

sudo ip addr add 10.77.0.1/24 dev lab-host
sudo ip link set lab-host up

sudo ip -n lab-lan addr add 10.77.0.2/24 dev lab-peer
sudo ip -n lab-lan link set lab-peer up
sudo ip -n lab-lan link set lo up
sudo ip -n lab-lan route add 10.10.10.1/32 via 10.77.0.1

ping -c 3 10.77.0.2
sudo sysctl -w net.ipv4.ip_forward=1
```

These are the route and interface checks used during troubleshooting:

```bash
ip -br addr show dev lab-host
ip route get 10.77.0.2
ping -c 2 10.77.0.2
sysctl net.ipv4.ip_forward
sudo ip -n lab-lan -br addr
sudo ip -n lab-lan route get 10.10.10.1
ip route get 10.77.0.2 from 10.10.10.1 iif wg0
ip route get 10.10.10.1 from 10.77.0.2 iif lab-host
```

## 4. Configure firewalld

### Working policy

For a fresh setup, run the following. The captured WireGuard traffic was classified in the `public` zone. The rich rule allows only an IPv4 echo request from `10.10.10.1` to `10.77.0.2`.

```bash
firewall-cmd --state
sudo firewall-cmd --get-active-zones

firewall-cmd --permanent --new-zone=wg-lab
firewall-cmd --permanent --zone=wg-lab --change-interface=lab-host
firewall-cmd --permanent --new-policy=wg-lab-ping
firewall-cmd --permanent --policy=wg-lab-ping --add-ingress-zone=public
firewall-cmd --permanent --policy=wg-lab-ping --add-egress-zone=wg-lab
firewall-cmd --permanent --policy=wg-lab-ping \
  --add-rich-rule='rule family="ipv4" source address="10.10.10.1/32" destination address="10.77.0.2/32" icmp-type name="echo-request" accept'
firewall-cmd --reload
```

### Earlier policy and how it was corrected

The initial attempt used these two commands in place of the explicit zone assignments. The policy appeared active, but the forwarding trace skipped it.

```bash
firewall-cmd --permanent --policy=wg-lab-ping --add-ingress-zone=ANY
firewall-cmd --permanent --policy=wg-lab-ping --add-egress-zone=ANY
```

To migrate that existing policy, first remove the earlier assignments. Then create and bind the `wg-lab` zone if needed, apply the two explicit assignments from the working configuration, and reload. Reuse the existing policy and rich rule.

```bash
firewall-cmd --permanent --policy=wg-lab-ping --remove-ingress-zone=ANY
firewall-cmd --permanent --policy=wg-lab-ping --remove-egress-zone=ANY
```

Check the runtime policy, permanent policy, and compiled rules:

```bash
firewall-cmd --get-zone-of-interface=lab-host
firewall-cmd --get-active-policies
firewall-cmd --info-policy=wg-lab-ping
firewall-cmd --permanent --info-policy=wg-lab-ping
nft -a list ruleset | grep -E 'hook forward|wg-lab-ping|10\.77\.0\.2|reject'
```

## 5. Capture and trace one ping

On Rocky, `tcpdump` was initially missing. The commands below install it and show the two capture filters discussed in the session. Use one capture at a time and stop it with Ctrl+C when you have the evidence.

```bash
dnf install -y tcpdump
tcpdump -nni any 'icmp and host 10.10.10.1'
```

The bounded alternative was:

```bash
tcpdump -nni any -c 12 'icmp and (host 10.10.10.1 or host 10.77.0.2)'
```

The following temporary nftables table traced the one specific echo-request flow. Start the monitor, send one ping from Windows, then stop the monitor with Ctrl+C before running the cleanup command.

```bash
nft add table inet wg_lab_trace
nft 'add chain inet wg_lab_trace pre { type filter hook prerouting priority -301; policy accept; }'
nft 'add rule inet wg_lab_trace pre iifname "wg0" ip saddr 10.10.10.1 ip daddr 10.77.0.2 icmp type echo-request meta nftrace set 1'
nft monitor trace
```

```bash
nft delete table inet wg_lab_trace
```

## 6. Windows verification commands

Run these in PowerShell. PuTTY is an alternative to the `ssh` command. The Windows WireGuard peer's `AllowedIPs` should contain `10.10.10.2/32, 10.77.0.0/24`.

```powershell
ssh sina@10.10.10.2
Find-NetRoute -RemoteIPAddress 10.77.0.2
ping -n 3 10.77.0.1
ping -n 4 10.77.0.2
ping -n 3 10.77.0.2
ping -n 1 10.77.0.2
```

A reply from `10.77.0.2` confirms the complete route through Rocky and back.
