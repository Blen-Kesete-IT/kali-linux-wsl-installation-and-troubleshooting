# Kali Linux WSL Installation and Troubleshooting

**Author:** Blen Kesete  
**Date:** December 17, 2026  
**Environment:** Windows 11 Pro, Windows Subsystem for Linux (WSL), Kali Linux (Rolling)

## Project Overview

I installed Kali Linux through WSL on my Windows computer to create an additional Linux learning environment alongside my existing VirtualBox lab. During deployment, I encountered a corrupted WSL installation and a distribution registration error. I documented the symptoms, investigated the system prerequisites, and verified successful recovery.

This project demonstrates the systematic troubleshooting and evidence-based documentation skills relevant to SOC analysts, IT support specialists, and system administrators.

## Troubleshooting Timeline

### 1. Identify the initial WSL failure

When I launched Kali Linux, its terminal closed without completing initialization. I ran `wsl --status` in Command Prompt to investigate.

Windows reported that the WSL installation appeared corrupted, with the following error:

`Wsl/CallMsi/Install/REGDB_E_CLASSNOTREG`

The repair process began updating WSL to version 3.0.5 but appeared to stall.

![WSL corruption error and repair progress](01-wsl-corruption-error.webp)

### 2. Validate administrative privileges and the WSL update

I confirmed that my Windows account still had administrator privileges in Windows Settings. I opened an elevated PowerShell session and checked for updates using the alternate web download method.

```powershell
wsl --update --web-download
```

The command returned successfully and reported that the latest WSL version was already installed.

![Elevated PowerShell verifies the WSL update](02-wsl-update-verification.webp)

### 3. Check installed Linux distributions

I checked the currently registered distributions:

```powershell
wsl --list --verbose
```

The result showed that no Linux distributions were registered. This distinguished a working WSL installation from the unsuccessful Kali Linux first-time setup.

![WSL reports no installed Linux distributions](03-no-linux-distributions.webp)

### 4. Identify the Kali Linux registration error

I launched Kali Linux again and recorded the specific error:

`WslRegisterDistribution failed with error: 0x80370114`

Windows indicated that a required feature was not installed or available. This provided a more specific direction for investigating virtualization prerequisites.

![Kali Linux distribution registration error](04-distribution-registration-error.webp)

### 5. Verify Windows virtualization features

I inspected the Windows Features dialog. Both Virtual Machine Platform and Windows Subsystem for Linux were already enabled, so I did not need to change those settings.

![Required Windows features already enabled](05-windows-feature-verification.webp)

### 6. Verify processor virtualization

I opened Task Manager, selected Performance, and reviewed the CPU details. Hardware virtualization was confirmed as enabled.

![Task Manager confirms hardware virtualization is enabled](06-hardware-virtualization-enabled.webp)

A Windows restart was pending. I restarted the computer before attempting to launch Kali again. This resolved the observed registration problem without removing my Windows installation or existing VirtualBox lab.

The evidence supports that the repair and restart were followed by a successful launch; it does not establish the exact underlying cause of the registration error.

### 7. Complete the Kali Linux first-time setup

After restarting, I launched Kali Linux and received the UNIX account creation prompt. I configured my user account and password. The terminal confirmed:

- Password updated successfully.
- Installation successful.
- systemd running.
- Interactive Kali Linux shell available.

![Successful Kali Linux installation and operational shell](07-kali-installation-success.webp)

The installed environment was a minimal Kali Linux distribution. The successful shell confirms that Kali was operational through WSL; the distribution's WSL version was not separately captured after installation.

### 8. Verify the Linux network interfaces

After completing the installation, I ran `ifconfig` to inspect the local network interface configuration.

The output showed:

- An active Ethernet interface (`eth0`) with an assigned private IPv4 address and an IPv6 link-local address.
- A subnet mask of 255.255.240.0 (/20).
- A loopback interface (`lo`) for local communication.
- Zero reported RX and TX errors at the time of the observation.

This confirms that the Kali Linux environment has an initialized network interface. It does not by itself establish internet connectivity or reachability of other devices.

![Kali network interface verification with private identifiers redacted](08-network-interface-verification.webp)

## Findings and Resolution

| Observation | Action | Outcome |
| --- | --- | --- |
| WSL reported a corrupted installation | Initiated the offered repair and checked for updates | WSL commands responded successfully |
| No Linux distributions registered | Retried Kali Linux initialization | Specific registration error captured |
| Required feature reported unavailable | Verified Windows features and CPU virtualization | Both prerequisites were enabled |
| Restart pending | Restarted Windows and reopened Kali | Installation completed and shell became available |
| Post-installation interface check | Inspected local interface configuration | Active Ethernet and loopback interfaces observed |

## SOC and IT Operations Relevance

This experience reinforced a practical troubleshooting methodology:

- Collect and preserve the original error messages.
- Verify the environment before making assumptions.
- Distinguish an observed symptom from a confirmed root cause.
- Validate permissions and system prerequisites.
- Apply a controlled corrective action.
- Confirm successful recovery using observable evidence.
- Document findings and protect personal identifiers in public evidence.

These practices support reliable incident documentation, technical triage, and effective escalation in professional security operations.

## Project Outcome

I successfully deployed a working Kali Linux environment through WSL on Windows 11 and gained practical experience investigating installation failures, validating prerequisites, and confirming recovery.

**Evidence note:** Screenshots are original lab captures with cropping and limited privacy redactions; no results were fabricated.

## References

- [Microsoft — WSL troubleshooting](https://learn.microsoft.com/en-us/windows/wsl/troubleshooting)
- [Microsoft — Basic WSL commands](https://learn.microsoft.com/en-us/windows/wsl/basic-commands)
- [Kali Linux — WSL preparations](https://www.kali.org/docs/wsl/wsl-preparations/)
