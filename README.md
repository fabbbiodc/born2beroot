# Born2beRoot

[![Language](https://img.shields.io/badge/language-System%20Administration-informational?style=flat)](https://github.com/topics/linux)

## Description

Born2beRoot is a System Administration project that introduces the fundamentals of virtualization and server setup. The project involves setting up a virtual machine with a minimal Debian (or Rocky Linux) operating system, configuring it as a secure server with specific hardening measures, and understanding the core concepts of system administration.

Unlike traditional coding projects, Born2beRoot focuses on configuring an operating system — installing services, setting up firewalls, managing users, and implementing security policies. The goal is to create a functional server environment while following strict security and operational guidelines.

This project teaches the essential skills needed for DevOps and infrastructure roles: understanding how servers are configured, secured, and maintained in production environments.

## Technologies & Concepts

- Virtualization (VirtualBox, UTM)
- Debian/Rocky Linux system administration
- LVM (Logical Volume Manager) with encrypted partitions
- SSH (Secure Shell) server configuration
- UFW/Firewalld firewall management
- SELinux/AppArmor security modules
- User and group management
- Sudo configuration and权限 delegation
- Password policy enforcement
- Package management (apt, aptitude)
- Service management (systemd)
- System hardening and security best practices

## Installation

This project requires setting up a virtual machine. Follow these steps:

### Prerequisites

- [VirtualBox](https://www.virtualbox.org/) (or UTM on macOS)
- Debian Stable ISO or Rocky Linux ISO

### Virtual Machine Setup

1. **Create a new virtual machine**
   - Name: `born2beroot`
   - Type: Linux
   - Version: Debian (64-bit) or Rocky (64-bit)
   - Memory: 1024 MB minimum
   - Disk: 12 GB minimum

2. **Attach the ISO**
   - Mount the Debian/Rocky ISO to the virtual DVD drive

3. **Boot and Install**
   - Follow the installation prompts
   - Use LVM with encryption
   - Set up at least 2 encrypted partitions
   - Configure hostname as `<login>42` (e.g., `fdi-cecc42`)

### Post-Installation Configuration

```bash
# Update system
sudo apt update && sudo apt upgrade

# Install sudo if not present
su -
apt install sudo -y

# Add user to sudo group
usermod -aG sudo username
```

## Usage

After setup, the server runs headless with SSH access:

### Connecting via SSH

```bash
ssh username@localhost -p 4242
# Or from host machine:
ssh username@<VM_IP> -p 4242
```

### Service Management

```bash
# Check SSH status
sudo systemctl status sshd

# Start/stop services
sudo systemctl start sshd
sudo systemctl stop sshd

# Enable service at boot
sudo systemctl enable sshd
```

### Firewall Commands (Debian)

```bash
# Check UFW status
sudo ufw status

# Allow SSH port
sudo ufw allow 4242/tcp

# Enable firewall
sudo ufw enable

# Disable firewall
sudo ufw disable
```

## Configuration Details

### Required Services

| Service | Port | Configuration |
|---------|------|---------------|
| SSH | 4242 | Root login disabled |
| Firewall | - | Only port 4242 open |

### Partitioning Scheme

At least 2 encrypted partitions using LVM:

```
/boot     - 500 MB
/         - 10 GB
swap      - 1 GB (or 2x RAM)
```

### Security Features

- **UFW Firewall** — Only port 4242 open
- **SSH** — Root login prohibited, port 4242
- **SELinux** — Running and configured (Rocky)
- **AppArmor** — Running at startup (Debian)
- **Password Policy:**
  - Minimum 10 characters
  - Must include uppercase, lowercase, numbers, special chars
  - Max days: 30
  - Warning days: 7

### User Management

```bash
# Create new user
sudo adduser username

# Set password with policy
sudo passwd username

# Add to sudo group
sudo usermod -aG sudo username

# Lock user account
sudo usermod -L username
```

## How It Works

1. **Virtual Machine Creation** — Set up VirtualBox/UTM with Debian/Rocky ISO
2. **Base Installation** — Install minimal system without graphical interface
3. **LVM Setup** — Configure encrypted logical volumes for data partitioning
4. **Network Configuration** — Set static IP or DHCP for network connectivity
5. **SSH Setup** — Install and configure OpenSSH server on port 4242
6. **Firewall Configuration** — Install UFW/firewalld, allow only SSH port
7. **Security Hardening** — Configure SELinux/AppArmor, disable root login
8. **Password Policy** — Implement strong password requirements
9. **User Setup** — Create non-root users with sudo privileges

## Key Concepts

### LVM (Logical Volume Manager)

LVM allows dynamic partition resizing:
- **Physical Volumes (PV):** Physical disks/partitions
- **Volume Groups (VG):** Pool of storage
- **Logical Volumes (LV):** Virtual partitions

```bash
# View LVM setup
sudo pvs
sudo vgs
sudo lvs
```

### UFW (Uncomplicated Firewall)

Simple firewall management for Linux:
- `sudo ufw allow <port>` — Open port
- `sudo ufw deny <port>` — Block port
- `sudo ufw status` — Show rules
- `sudo ufw enable` — Activate firewall

### SELinux vs AppArmor

Both provide Mandatory Access Control (MAC):
- **SELinux:** Used by Red Hat systems (Rocky, CentOS)
- **AppArmor:** Used by Debian/Ubuntu
- Both confine programs to limited resources

### Apt vs Aptitude

| Command | Description |
|---------|-------------|
| `apt update` | Update package lists |
| `apt upgrade` | Upgrade packages |
| `apt install` | Install package |
| `apt remove` | Remove package |
| `apt search` | Search packages |
| `aptitude` | Interactive TUI package manager |

## Project Structure

```
born2beroot/
├── README.md                 # This file
├── setup_notes.md            # Personal setup documentation
├── scripts/                  # Post-install scripts (if any)
└── documentation/           # Configuration explanations
    ├── lvm_explanation.md
    ├── firewall_explanation.md
    ├── selinux_explanation.md
    └── ssh_explanation.md
```

## Visuals

<!-- Add your screenshots and GIFs below -->

### Virtual Machine Setup

![VirtualBox Setup](assets/virtualbox_placeholder.png)

### SSH Connection

![SSH Connection](assets/ssh_placeholder.png)

### UFW Status

![UFW Firewall](assets/ufw_placeholder.png)

### Partition Layout

![LVM Partitions](assets/lvm_placeholder.png)

## Tech Stack

- **Operating System:** Debian Stable or Rocky Linux
- **Virtualization:** VirtualBox or UTM
- **Package Manager:** APT (Debian) or DNF (Rocky)
- **Firewall:** UFW (Debian) or Firewalld (Rocky)
- **Security:** SELinux (Rocky), AppArmor (Debian)
- **Remote Access:** OpenSSH

## Resources

- [Debian Installation Guide](https://www.debian.org/distrib/) — Official Debian docs
- [VirtualBox Documentation](https://www.virtualbox.org/wiki/Documentation) — VM setup
- [UFW Firewall Guide](https://ubuntu.com/tutorials/ufw-enable#overview) — UFW tutorial
- [LVM Tutorial](https://www.digitalocean.com/community/tutorials/an-introduction-to-lvm-concepts-terminology-and-operations) — LVM concepts
- [SELinux Guide](https://wiki.centos.org/HowTos/SELinux) — SELinux configuration
- [SSH Key Authentication](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-debian-10) — SSH hardening
