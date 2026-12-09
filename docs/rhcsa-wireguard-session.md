# Earlier Linux RHCSA WireGuard session

This file records the earlier RHCSA session details available in the project context. It contains the commands visible in the available excerpt. The full earlier conversation and its original Markdown write-up were unavailable when this file was assembled.

## Objective

Use WireGuard to reach the Rocky Linux VM over SSH and keep a record of RHCSA command results. The shell account shown in the earlier session was `sina`.

## Commands and observed output

```bash
sudo dnf install wireguard-tools -y
wg --version
```

The package manager reported that `wireguard-tools-1.0.20250521-2.el10.x86_64` was already installed and there was nothing to do. The version check returned:

```text
wireguard-tools v1.0.20250521 - https://git.zx2c4.com/wireguard-tools/
```

The earlier session recorded that WireGuard setup was complete. The current lab later verified PuTTY to `10.10.10.2` over that tunnel. See the [base setup and addressing](../README.md#1-bring-up-wireguard-and-verify-ssh) for the configuration reconstructed from the current session, and the [command history](./bash-commands.md) for the routed-subnet follow-up.
