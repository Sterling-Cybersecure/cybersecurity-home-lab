# Project 1: Virtual Cybersecurity Home Lab

## Project Overview

The objective of this project is to design and configure a virtual cybersecurity home lab using Oracle VirtualBox.

This environment provides hands-on experience with operating systems, virtualization, system administration, networking, and security monitoring.

The lab is designed to develop practical skills relevant to entry-level IT Support, Help Desk, and Security Operations Center (SOC) Analyst positions.

## Hardware

| Component | Specification |
|---|---|
| Host Operating System | Windows 11 |
| Installed RAM | 32 GB |
| Available Storage at Project Start | 700 GB |
| Processor | Intel Core i7-10700 |
| CPU Cores / Threads | 8 Cores / 16 Threads |
| Base Clock Speed | 2.9 GHz |
| Hardware Virtualization | Enabled |

## Software and Tools

| Technology | Purpose | Status |
|---|---|---|
| Oracle VirtualBox | Virtualization platform | Installed |
| Ubuntu 26.04.1 LTS | Linux administration | Installed |
| Windows VM | Windows security monitoring | Planned |
| Splunk | SIEM and log analysis | Planned |

## Project Objectives

- Install and configure Oracle VirtualBox.
- Create and configure virtual machines.
- Install and administer Ubuntu Linux.
- Practice Linux command-line administration.
- Perform network connectivity testing and troubleshooting.
- Explore Windows security events.
- Install and configure Splunk SIEM.
- Investigate security events and suspicious activity.

## Phase 1: VirtualBox Installation

Installed Oracle VirtualBox on the Windows 11 host to provide a virtualized environment for cybersecurity training and system administration.

Verified that hardware virtualization was enabled before creating the first virtual machine.

![VirtualBox Manager](screenshots/OrcleVBmngr.png)

## Phase 2: Ubuntu Virtual Machine Configuration

Created a virtual machine named SOC-Ubuntu and allocated hardware resources based on the available host system resources.

| Configuration | Setting |
|---|---|
| Virtual Machine Name | SOC-Ubuntu |
| Operating System | Ubuntu Linux (64-bit) |
| Allocated RAM | 4096 MB |
| Virtual CPUs | 2 |
| Virtual Hard Disk | 40.5 GB |
| Network Mode | NAT |
| EFI | Disabled |
| Installation Method | Manual / Interactive |

NAT networking was selected to provide outbound network connectivity without directly exposing the virtual machine to the physical network by default.

![Virtual Machine Configuration](screenshots/ubuntu-vm-configuration-summary.png)

## Phase 3: Ubuntu Installation

Successfully installed Ubuntu 26.04.1 LTS using the downloaded AMD64 ISO image.

The installation included:

- Interactive operating system installation
- Default application selection
- Virtual disk partitioning
- Ext4 file system configuration
- Local user account creation
- Password-required authentication
- Time zone configuration

### Security Configuration Decisions

- Required password authentication for login.
- Disabled unnecessary location services.
- Excluded unnecessary proprietary software.
- Used NAT networking for the initial lab environment.
- Left disk encryption disabled for this initial training environment.

Disk encryption remains an important security control for protecting data at rest and may be explored in a future exercise.

![Ubuntu Installation Complete](screenshots/ubuntu-installation-complete.png)

## Phase 4: First Boot

Successfully restarted the virtual machine and accessed the installed Ubuntu desktop.

![Ubuntu Desktop](screenshots/ubuntu-desktop-first-boot.png)

## Phase 5: Linux System Verification

Used Linux command-line tools to verify the operating system, user identity, hostname, kernel version, memory, storage, and network configuration.

### Commands Executed

| Command | Purpose |
|---|---|
| `whoami` | Identify the effective user account |
| `hostname` | Identify the system hostname |
| `lsb_release -a` | Display Linux distribution and release information |
| `uname -r` | Display the running Linux kernel version |
| `free -h` | Display memory and swap utilization |
| `lsblk` | Identify storage devices and partitions |
| `ip a` | Display network interfaces and IP addresses |

### Verification Results

| Component | Result |
|---|---|
| Username | shadmin |
| Hostname | sh-ubuntu |
| Operating System | Ubuntu 26.04.1 LTS |
| Kernel Version | 7.0.0-48-generic |
| Usable RAM | 3.3 GiB |
| Available RAM at Time of Testing | 2.2 GiB |
| Virtual Disk | 40.5 GiB |
| Root Partition | sda2 |
| Network Interface | enp0s3 |
| Interface Status | UP |
| IPv4 Address | 10.0.2.15/24 |
| IP Address Assignment | Dynamic |

The results confirmed that Ubuntu was operational, system resources were recognized, and the virtual network interface had received a private IPv4 address consistent with VirtualBox NAT networking.

Further connectivity and DNS testing will be performed in the next phase.

![Linux System Verification](screenshots/ubuntu-system-verification1.png)

![Linux Storage and Network Verification](screenshots/ubuntu-system-verification2.png)

## Skills Demonstrated

- Virtualization and virtual machine deployment
- Virtual hardware resource allocation
- Linux operating system installation
- Linux command-line administration
- Local user account configuration
- System resource verification
- Storage device and partition identification
- Virtual network configuration
- IP address and network interface identification
- Technical documentation
- GitHub repository management
- Security and privacy awareness

## Lessons Learned

- Virtualization allows multiple operating systems to run on a single physical computer.
- Virtual machines require appropriate allocation of CPU, memory, and storage resources.
- NAT allows outbound network communication while limiting unsolicited inbound connections by default.
- Linux distribution versions and kernel versions are separate system characteristics.
- Available memory is a useful indicator when evaluating Linux memory utilization.
- Linux block devices and partitions can be identified using the lsblk command.
- Network interfaces and IP address assignments can be verified using the ip command.
- Technical screenshots should be reviewed for sensitive information before publication.

## Project Progress

**Current Status: In Progress — Ubuntu Deployment and Initial System Verification Completed**

- [x] Verify host hardware virtualization
- [x] Install Oracle VirtualBox
- [x] Download Ubuntu ISO
- [x] Create and configure Ubuntu virtual machine
- [x] Install Ubuntu Linux
- [x] Configure local user authentication
- [x] Successfully boot Ubuntu
- [x] Perform Linux system verification
- [x] Verify network interface and IP configuration
- [ ] Perform network connectivity and DNS troubleshooting
- [ ] Install system updates and security patches
- [ ] Create baseline virtual machine snapshot
- [ ] Deploy Windows virtual machine
- [ ] Configure security monitoring
- [ ] Install and configure Splunk SIEM
- [ ] Perform security log analysis
- [ ] Conduct simulated incident investigations

## Next Steps

The next phase will focus on Linux network connectivity and troubleshooting, including default gateway verification, internet connectivity testing, and DNS resolution.

## Additional Documentation

All project screenshots are available in the [screenshots directory](screenshots/).

This project will continue to be updated as additional practical exercises are completed.
