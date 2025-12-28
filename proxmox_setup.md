# Proxmox VE Post-Install QoL Command List

Essential setup commands for a fresh Proxmox VE installation on Dell PowerEdge R730XD with ZFS RAID1 mirrored boot drives.

---

## 1. System Update & Package Management

```bash
# Update package lists
apt update

# Upgrade all packages
apt upgrade -y

# Full system upgrade (use instead of apt upgrade on Proxmox)
pveupgrade

# Install essential utilities
apt install -y curl wget git vim nano htop tmux sudo openssh-client openssh-server
# apt install sudo -y

# Install build tools (optional, for compiling)
apt install -y build-essential linux-headers-$(uname -r)
```

---

## 2. Network & DNS Configuration

```bash
# View current network configuration
ip a

# View routing table
ip route show

# Check DNS servers
cat /etc/resolv.conf

# Set static DNS (add to /etc/network/interfaces if needed)
# Example: nameserver 8.8.8.8 and 1.1.1.1

# Test network connectivity
ping -c 4 8.8.8.8
```

---

## 3. Repository Management (Remove Enterprise Nag)

```bash
# Disable enterprise repository (if subscribed, this prevents nag)
rm /etc/apt/sources.list.d/pve-enterprise.list

# Enable no-subscription repository (if not already enabled)
bash -c "$(wget -qLO - https://github.com/community-scripts/ProxmoxVE/raw/main/misc/post-pve-install.sh)"

# Alternative: Manual repo setup
apt update
```

---

## 4. Community Post-Install Script (Recommended)

Automates repository fixes, subscription nag removal, HA/Corosync disable for single-node:

```bash
# Run official Proxmox post-install script
bash -c "$(wget -qLO - https://github.com/community-scripts/ProxmoxVE/raw/main/misc/post-pve-install.sh)"

# Follow the interactive prompts to:
# - Disable enterprise repos
# - Enable no-subscription repos
# - Remove subscription nag from UI
# - Disable HA/Corosync for single-node
# - Update all packages
```

---

## 5. ZFS Pool & Storage Verification

```bash
# Check ZFS pool status (mirrored boot)
zpool status rpool

# List ZFS datasets
zfs list

# Check ZFS pool usage
zpool list

# Enable ZFS compression on rpool (if not already enabled)
zfs set compression=lz4 rpool

# Enable ZFS deduplication (caution: uses extra RAM)
# zfs set dedup=on rpool  # NOT recommended unless you have 16GB+ RAM

# View ZFS properties
zfs get all rpool
```

---

## 6. Storage Pool Setup (if using separate data pool)

```bash
# Create a ZFS dataset for VM storage (example)
zfs create rpool/data

# Enable compression on data dataset
zfs set compression=lz4 rpool/data

# Set quota (example: 500GB)
zfs set quota=500G rpool/data
```

---

## 7. Proxmox Firewall & Security

```bash
# Check if firewall is enabled
pvefw-lock

# View firewall rules
iptables -L -n -v

# Check SSH status
systemctl status ssh

# Enable SSH password authentication if needed (edit /etc/ssh/sshd_config)
nano /etc/ssh/sshd_config
# Set: PasswordAuthentication yes
# Then restart: systemctl restart ssh

# Disable SSH root login (security best practice)
# In /etc/ssh/sshd_config: PermitRootLogin no
# Then restart SSH
```

---

## 8. Monitoring & System Information

```bash
# Real-time system monitoring
htop

# Check CPU info
lscpu

# Check memory/RAM
free -h

# Check disk space
df -h

# Check disk usage by mount point
du -sh /

# Monitor ZFS ARC cache size
grep "c\|c_max" /proc/spl/kstat/zfs/arcstats
```

---

## 9. Kernel & Boot Optimization

```bash
# Check current kernel version
uname -r

# List installed kernels
dpkg -l | grep proxmox-kernel

# Update GRUB bootloader
update-grub

# Reboot after updates
reboot

# Check boot time
systemd-analyze
```

---

## 10. Package Cleanup (Optional)

```bash
# Remove unnecessary packages
apt autoremove -y

# Clean package cache
apt autoclean -y

# Remove unneeded kernel images (keep latest 2-3)
# Caution: only remove old kernels, never current one
```

---

## 11. Useful Proxmox-Specific Commands

```bash
# Restart Proxmox VE services
systemctl restart pveproxy
systemctl restart pvedaemon
systemctl restart pvestatd

# Check Proxmox status
systemctl status proxmox-ve

# View Proxmox logs
journalctl -u pveproxy -f
journalctl -u pvedaemon -f

# Access Proxmox web UI
# https://<your-ip>:8006/
```

---

## 12. Git & Development Setup (Optional)

```bash
# Install Git
apt install -y git

# Configure Git user
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Clone a repository (example)
git clone https://github.com/community-scripts/ProxmoxVE.git

# Update local repo
cd ProxmoxVE
git pull
```

---

## 13. Backup Configuration

```bash
# Create backup directory
mkdir -p /mnt/backups/proxmox

# Verify ZFS snapshot capability
zfs snapshot rpool@backup-$(date +%Y%m%d-%H%M%S)

# List snapshots
zfs list -t snapshot

# Delete old snapshots (example: older than 30 days)
# Manual cleanup recommended; set up automated snapshots via cron/scheduler
```

---

## 14. One-Line Quick Setup (Copy-Paste Ready)

Run these individually or in sequence:

```bash
apt update && apt upgrade -y && pveupgrade && apt install -y curl wget git vim nano htop tmux sudo openssh-client openssh-server && bash -c "$(wget -qLO - https://github.com/community-scripts/ProxmoxVE/raw/main/misc/post-pve-install.sh)" && zpool status rpool && reboot
```

---

## Notes for R730XD + ZFS RAID1 Setup

- **After fresh ZFS RAID1 install**: Run post-install script to configure repositories and disable single-node clustering.
- **Storage**: Use `zfs create rpool/data` for VM storage; Proxmox auto-detects ZFS datasets.
- **Snapshots**: Enable automated snapshots via Proxmox UI (Datacenter → Storage → local-zfs).
- **Backups**: Store backups on separate pool or external NAS; use `proxmox-backup-client` for automated backups.
- **HBA330 mode**: Ensure HBA is flashed to IT-mode; ZFS will auto-detect drives.

---

## Troubleshooting

```bash
# If repos fail to update:
apt clean all

# If ZFS pool appears degraded:
zpool scrub rpool

# Check for ZFS errors:
zpool status -v rpool

# If Proxmox services fail:
systemctl restart pveproxy pvedaemon pvestatd
journalctl -xe  # View last errors
```

---

**Last Updated**: December 2025  
**Tested on**: Proxmox VE 8.x, 9.x  
**Hardware**: Dell PowerEdge R730XD with ZFS RAID1 mirrored boot drives
