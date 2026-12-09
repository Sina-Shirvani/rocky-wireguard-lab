# Troubleshooting the Rocky WireGuard lab

The lab reached two milestones: PuTTY to Rocky at `10.10.10.2` and Windows ping to the private namespace at `10.77.0.2`. These notes record the failures that came up and the evidence used to isolate them. The [Bash command reference](./bash-commands.md) contains the full command blocks for the current session.

## 1. Forgotten Rocky console login

Use the VMware console to restart the VM. If the GRUB boot menu is hidden, tap F8 during startup or retry while holding Shift. Edit the normal Rocky entry that reaches the login screen. In this run the working entry was `6.12.0-211.51.1.el10_2.x86_64` on Rocky Linux 10.2.

The long `linux` line wraps visually. Put a space and `rd.break` immediately after the last argument, `rd.lvm.lv=rlm/swap`, and preserve the separate `initrd` line. Use Ctrl+X to boot the edit.

One edited boot panicked with `VFS: Unable to mount root fs` and `unknown-block(0,0)`. A normal boot from the original entry reached the login prompt, which confirmed the VM could still boot. The panic screenshot did not establish the exact cause. A fresh edit then reached the dracut shell. From there, remount `/sysroot`, enter the chroot, reset the account, and schedule SELinux relabeling. The `outside chroot` diagnostic describes the shell state. Enter `chroot /sysroot` to change into the installed system.

## 2. PuTTY pointed to the Windows peer

The first SSH target used `10.10.10.1`. That belongs to Windows. PuTTY worked when it targeted **`10.10.10.2:22`** on Rocky.

| What you see | Check |
| --- | --- |
| Windows WireGuard says Active, but Rocky shows no handshake after an SSH attempt | Confirm Rocky's current VMware address, the endpoint port `51820/udp`, the peer keys, and the firewall allowance on Rocky. The observed LAN endpoint was `192.168.3.129:51820`. |
| Recent handshake, but PuTTY times out | Check whether `sshd` is active and whether SSH is allowed on the zone that handles `wg0`. |
| PuTTY prompts for credentials, then rejects them | Check the username. The console recovery reset `root`, while the normal lab account is `sina`. |

## 3. Windows can ping the Rocky gateway but fails to reach the namespace

These tests narrow down the path:

| Test | What a reply confirms |
| --- | --- |
| Rocky pings `10.77.0.2` | The veth pair and the namespace's local address work. |
| Windows pings `10.77.0.1` | The Windows route and the tunnel can reach a local Rocky address. |
| Windows pings `10.77.0.2` | Rocky forwarded the request and the namespace returned a reply through the VPN. |

Check Rocky's lookup for `10.77.0.2`. It should use `lab-host`. Confirm `net.ipv4.ip_forward = 1`. Inside `lab-lan`, the return route to `10.10.10.1` should go via `10.77.0.1 dev lab-peer`.

If Windows times out with no echo request entering `wg0`, check the Windows peer's `AllowedIPs` and use `Find-NetRoute -RemoteIPAddress 10.77.0.2` in PowerShell. In this lab, adding `10.77.0.0/24` to the Windows peer let Windows route requests to Rocky. Rocky then returned `Destination net unreachable`, which moved the diagnosis to the Rocky side.

## 4. Packet capture proved a firewall rejection

After installing `tcpdump`, the capture showed the request arriving on `wg0` and a response immediately returning on `wg0`. Excerpt with timestamps and packet IDs omitted:

```text
wg0 In  IP 10.10.10.1 > 10.77.0.2: ICMP echo request
wg0 Out IP 10.10.10.2 > 10.10.10.1: ICMP host 10.77.0.2 unreachable - admin prohibited filter
```

There was no echo request on `lab-host`. Rocky's own ping to `10.77.0.2` succeeded and IPv4 forwarding was enabled. That left the forwarding filter as the blocker.

## 5. An active firewalld policy was skipped

The initial `wg-lab-ping` policy showed as active, with priority `-1`, target `CONTINUE`, ingress `ANY`, egress `ANY` and an allow rule matching the ping. Activity alone did not show whether the policy was reached in the forwarding chain.

The nftables trace showed jumps to the policy during prerouting. In `filter_FORWARD`, it showed `iif "wg0" oif "lab-host"`. The packet went through the `public` forwarding chain and ended at `reject with icmpx admin-prohibited`. There was no jump to the lab policy in that recorded forwarding path.

The verified fix was to assign `lab-host` to a dedicated `wg-lab` zone, change the policy to ingress `public` and egress `wg-lab`, keep the scoped ICMP rule, and reload firewalld. **Windows then received replies from `10.77.0.2`.** See [the working configuration](../README.md#3-apply-the-verified-forwarding-policy).

## 6. If the failure returns after reboot

The namespace and veth link were created with runtime `ip` commands. Recreate them if `lab-host` is missing. Verify the forwarding sysctl, the `wg-lab` binding on `lab-host`, the Windows peer's route for `10.77.0.0/24`, and then the ping from Windows. The zone and policy were saved to the permanent firewalld configuration.

## References

- [GRUB password recovery for RHEL-family systems](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/managing-users-and-groups_configuring-basic-system-settings)
- [Firewalld policies](https://firewalld.org/documentation/concepts.html)
- [nftables packet tracing](https://wiki.nftables.org/wiki-nftables/index.php/Ruleset_debug/tracing)
