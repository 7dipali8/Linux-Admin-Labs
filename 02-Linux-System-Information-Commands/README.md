# Linux System Information & Hardware Inspection Commands

A practical command-line reference for inspecting a Linux system using **Red Hat Enterprise Linux (RHEL) 10**. This guide covers operating-system identification, kernel details, hostname configuration, network addresses, hardware inventory, CPU and memory information, uptime, and block storage.

> **Audience:** Linux beginners and learners building system-administration skills.  
> **Environment:** Red Hat Enterprise Linux 10 (most commands are also available on other Linux distributions).  
> **Format:** Hands-on command reference with explanations, examples, verification steps, and a quick-reference table.

---

## Table of Contents

1. [Learning Objectives](#learning-objectives)
2. [Prerequisites](#prerequisites)
3. [Operating System and Kernel Information](#1-operating-system-and-kernel-information)
4. [Hostname and Network Information](#2-hostname-and-network-information)
5. [Hardware Inspection](#3-hardware-inspection)
6. [CPU and Memory Information](#4-cpu-and-memory-information)
7. [System Uptime and Storage](#5-system-uptime-and-storage)
8. [Quick Reference](#quick-reference)
9. [Useful Notes and Troubleshooting](#useful-notes-and-troubleshooting)
10. [Practice Tasks](#practice-tasks)
11. [Conclusion](#conclusion)

## Learning Objectives

After practicing the commands in this guide, you should be able to:

- Identify the Linux distribution, release, and running kernel version.
- Display and configure the system hostname.
- View IP addresses assigned to network interfaces.
- Inspect CPU, memory, BIOS, and connected hardware information.
- Check system uptime and load averages.
- List disks, partitions, and block devices.

## Prerequisites

- Access to a Linux terminal on RHEL 10 or a compatible distribution.
- A user account with `sudo` privileges for administrative commands.
- Basic familiarity with entering commands and reading terminal output.

**Important:** Command output varies depending on the Linux distribution, kernel, physical or virtual hardware, permissions, and installed utilities.

---

## 1. Operating System and Kernel Information

### 1.1 `uname -r` — Display the running kernel release

```bash
uname -r
```

Displays the release version of the Linux kernel currently running. This is useful when checking which kernel is active after a system update or reboot.

### 1.2 `uname -a` — Display system and kernel details

```bash
uname -a
```

Displays available system information in one line, including the kernel name, hostname, kernel release, kernel version, machine architecture, and operating-system information where supported.

### 1.3 `cat /etc/redhat-release` — Check the Red Hat release

```bash
cat /etc/redhat-release
```

Displays the distribution release information on Red Hat Enterprise Linux and compatible distributions that provide this file. It is a quick way to identify the installed RHEL release.

### 1.4 `cat /etc/os-release` — View operating-system identification

```bash
cat /etc/os-release
```

Displays standard operating-system identification fields, such as the distribution name, version, ID, and related metadata. This file is commonly available across modern Linux distributions.

---

## 2. Hostname and Network Information

### 2.1 `hostname` — Display the current hostname

```bash
hostname
```

Prints the system's current hostname. A hostname is the name used to identify a system on a network.

### 2.2 `hostname -I` — Display assigned IP addresses

```bash
hostname -I
```

Displays IP addresses assigned to the host's network interfaces. More than one address may appear if the system has multiple interfaces or addresses. This option does not show detailed interface configuration.

### 2.3 `hostnamectl set-hostname` — Configure the system hostname

**Syntax:**

```bash
sudo hostnamectl set-hostname <new-hostname>
```

**Example:**

```bash
sudo hostnamectl set-hostname linux-server
```

Sets the system's static hostname to the value provided. Replace `<new-hostname>` with the hostname you want to use. The change is persistent across reboots on systems using `systemd`.

**Verify the change:**

```bash
hostname
hostnamectl
```

`hostnamectl` displays hostname-related information, including the static hostname. A new terminal session may be needed for the updated hostname to appear in an existing shell prompt.

---

## 3. Hardware Inspection

### 3.1 `lscpu` — Display CPU architecture information

```bash
lscpu
```

Displays CPU architecture details, such as architecture, CPU model, available CPUs, threads per core, cores per socket, and other processor information.

### 3.2 `lspci` — List PCI devices

```bash
lspci
```

Lists devices connected through the PCI or PCI Express buses. Examples can include network controllers, storage controllers, graphics devices, and other expansion hardware.

For more detailed output:

```bash
lspci -v
```

### 3.3 `lsusb` — List USB devices

```bash
lsusb
```

Displays USB buses and devices detected by the system, such as keyboards, mice, USB storage devices, and other connected peripherals.

### 3.4 `dmidecode` — Read BIOS and hardware information

```bash
sudo dmidecode
```

Reads information from the system's DMI/SMBIOS tables. Depending on the hardware and firmware, this may include BIOS details, system manufacturer and model, baseboard information, and memory-device information.

To display selected information types:

```bash
sudo dmidecode -t system
sudo dmidecode -t bios
sudo dmidecode -t memory
```

**Note:** `dmidecode` generally requires elevated privileges and may expose system serial numbers or other identifiers. Review and redact sensitive output before sharing screenshots or logs publicly. In virtual machines and cloud instances, some fields may be generic or unavailable.

---

## 4. CPU and Memory Information

### 4.1 `cat /proc/meminfo` — Inspect memory statistics

```bash
cat /proc/meminfo
```

Displays detailed memory statistics provided by the Linux kernel, including total memory, free memory, available memory, buffers, cache, and swap information.

To show a smaller selection of useful fields:

```bash
grep -E 'MemTotal|MemFree|MemAvailable|SwapTotal|SwapFree' /proc/meminfo
```

### 4.2 `cat /proc/cpuinfo` — View processor details

```bash
cat /proc/cpuinfo
```

Displays information about the logical processors recognized by the kernel. Depending on the CPU architecture, fields may include processor identifiers, vendor, model, clock information, and supported CPU features.

**Tip:** On systems with multiple logical CPUs, the file contains a section for each logical processor, so the output can be lengthy.

---

## 5. System Uptime and Storage

### 5.1 `uptime` — Check uptime and load averages

```bash
uptime
```

Displays the current time, how long the system has been running, the number of logged-in users, and the system load averages.

Load averages represent the average system load over 1, 5, and 15 minutes. They are not CPU-utilization percentages; interpret them in the context of the system's CPU capacity and workload.

### 5.2 `lsblk` — List block devices

```bash
lsblk
```

Displays block devices in a tree-like format, including disks and their partitions. It is useful for getting an overview of storage devices recognized by the operating system.

To include filesystem and mount-point details:

```bash
lsblk -f
```

This can show filesystem type, label, UUID, and mount point when available. Be careful not to publish sensitive identifiers from system output.

---

## Quick Reference

| No. | Command | Purpose |
|---:|---|---|
| 1 | `uname -r` | Displays the running kernel release. |
| 2 | `uname -a` | Displays kernel and system information. |
| 3 | `cat /etc/redhat-release` | Displays RHEL release information. |
| 4 | `cat /etc/os-release` | Displays OS identification details. |
| 5 | `hostname` | Displays the current hostname. |
| 6 | `hostname -I` | Displays IP addresses assigned to the host. |
| 7 | `hostnamectl set-hostname <new-hostname>` | Sets the system's static hostname. |
| 8 | `lscpu` | Displays CPU architecture information. |
| 9 | `lspci` | Lists PCI devices. |
| 10 | `lsusb` | Lists USB devices. |
| 11 | `sudo dmidecode` | Reads DMI/SMBIOS hardware information. |
| 12 | `cat /proc/meminfo` | Displays memory statistics. |
| 13 | `cat /proc/cpuinfo` | Displays logical processor details. |
| 14 | `uptime` | Displays uptime and load averages. |
| 15 | `lsblk` | Lists block devices and partitions. |

---

## Useful Notes and Troubleshooting

- **Permission denied:** Try the command with `sudo` only when administrative privileges are required, such as with `dmidecode` or changing the hostname.
- **Command not found:** Check whether the relevant utility is installed. Some minimal Linux installations do not include every hardware-inspection tool by default.
- **Missing release file:** `/etc/redhat-release` is specific to RHEL-family systems; use `/etc/os-release` for broader distribution identification.
- **Multiple IP addresses:** `hostname -I` may return multiple addresses. Identify the correct interface and address for your environment before using them.
- **Virtual machines and cloud servers:** Hardware details may describe virtualized devices rather than the physical host.
- **Sensitive output:** Do not publish public IP addresses, private network details, MAC addresses, serial numbers, UUIDs, or other identifying information without checking whether it is safe to share.

## Practice Tasks

Try these tasks in your own Linux lab:

1. Display the kernel release and identify the installed Linux distribution.
2. Check the current hostname and change it to `linux-lab` using `hostnamectl`.
3. Verify the hostname change with both `hostname` and `hostnamectl`.
4. Display CPU details using `lscpu` and compare them with `/proc/cpuinfo`.
5. Find total and available memory in `/proc/meminfo`.
6. List PCI and USB devices using `lspci` and `lsusb`.
7. Check system uptime and interpret the three load-average values.
8. Display disks, partitions, filesystems, and mount points using `lsblk -f`.

## Conclusion

These 15 commands provide a useful starting point for understanding a Linux system from the command line. Regular practice helps build confidence in system identification, hostname configuration, hardware inspection, resource analysis, and storage awareness—foundational skills for Linux system administration, cloud computing, and DevOps.

**Keep learning. Keep practicing. Keep exploring Linux!**

---
Author

Dipali Dehankar

- LinkedIn: https://www.linkedin.com/in/dipali-dehankar-91511a3a7
- GitHub: https://github.com/7dipali8
