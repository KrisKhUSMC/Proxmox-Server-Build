# Proxmox Server Build Documentation

**By Kris**

I built a home server around an Intel Core i5-3570K, five drives I already owned, and an uninterruptible power supply (UPS). I wanted one place to share files, stream my movie collection, and recover earlier versions of documents. I installed Proxmox Virtual Environment (VE) directly on the hardware and gave Samba and Jellyfin their own Linux containers.

<!-- PHOTO: finished-server.jpg
![Completed SilverStone GD09 home server beside the CyberPower UPS](images/finished-server.jpg)
-->

## System layout

![Proxmox VE hosts Samba in CT 100 and Jellyfin in CT 101. Samba data is backed up nightly to a second disk. Jellyfin reads the external media drive through a read-only mount.](images/server-layout.png)

## What I verified

| Component | Responsibility | Result I verified |
| --- | --- | --- |
| Proxmox VE | Host, storage and container management | Both containers running |
| Samba · CT 100 | File sharing over SMB | Signed in from my iPhone and PCs |
| Jellyfin · CT 101 | Read-only access to the movie library | Direct Play on my iPhone and TV |
| Backup service | Copy shared files to a second disk | Successful service execution |
| CyberPower UPS | Report power events over USB | Battery and online states observed |

## Walkthrough

| Phase | Jump to a section |
| --- | --- |
| Hardware and installation | [1. Inventory](#step-1-hardware-inventory) · [2. Assembly](#step-2-installation-media-and-assembly) · [3. First boot and troubleshooting](#step-3-first-boot-and-proxmox-installation) |
| Host configuration | [4. UPS](#step-4-battery-backup-and-shutdown-timing) · [5. Access and firewall](#step-5-management-access-and-firewall) · [6. Storage and containers](#step-6-storage-and-containers) |
| Services | [7. Samba](#step-7-samba-file-sharing) · [8. Jellyfin](#step-8-jellyfin-media-streaming) · [9. Backups](#step-9-scheduled-file-backups) |
| Maintenance | [10. Daily checks and recovery](#step-10-operations-and-recovery) |
| Configuration examples | [A. Mounts and backup timer](#appendix-a-mounts-and-backup-timer) · [B. UPS monitoring](#appendix-b-ups-monitoring) |

**Reading the commands.** I marked commands I ran as **Recorded** and setup or diagnostic examples as **Example**. Each block identifies the host or container where it belongs. CT means container. Linux commands assume a root shell in the indicated environment. Substitute your own device names, addresses, and paths.

## Step 1. Hardware inventory

Before ordering parts, I checked what I had in storage, what I could recover from other computers, and what I still needed to buy. I had sold my spare power supply years earlier, so I added a new unit to the order. During testing, I also traced a boot failure to one of my original RAM modules and decided to replace the set.

### 1.1 Reuse parts from storage

| Component | Hardware on hand |
| --- | --- |
| Processor and board | Intel Core i5-3570K already seated in an MSI Z77A-G45 ATX motherboard |
| Graphics | Gigabyte NVIDIA GeForce GTX 970 |
| Cooling and cables | Two Thermaltake 120 mm case fans and four SATA data cables |
| Local console | Wired USB keyboard and mouse |
| Power protection | CyberPower CP1500 AVR LCD, 1500 VA |

### 1.2 Assign each recovered drive a role

| Drive | Where it came from | Assigned role |
| --- | --- | --- |
| Micron 256 GB M.2 SATA SSD | Broken laptop | Proxmox VE system disk |
| Samsung 850 EVO 1 TB SSD | Primary laptop | VM and container storage |
| Seagate 1 TB SSHD | Previous PC build | Samba data |
| Seagate 1 TB HDD | Previous PC build | Samba backup copies |
| Seagate 4 TB HDD via USB | Existing movie collection | Jellyfin media library |

The 4 TB Seagate drive already contained my movies. I kept that collection intact and gave Jellyfin read-only access. The two 1 TB Seagate drives hold the active Samba files and their backups. The movie library sits outside that backup set.

### 1.3 Acquire the remaining parts

I purchased the remaining parts through Amazon. I chose a SilverStone GD09 home theater PC case, an MSI MAG 650 W power supply, a Noctua NH-L9x65 CPU cooler, and 32 GB of Silicon Power DDR3-1600 memory. I also bought an M.2 SATA adapter from SilverStone for a PCIe slot, a TP-Link 2.5 GbE network card, a 7-inch portable IPS display, and replacement batteries for the UPS.

**Design decision.** Keeping the operating system, applications, shared files, and backups on separate drives gave me a specific disk to check when a service lost access to its files. The network initially ran at 1 GbE. The add-in card provided a path to 2.5 GbE.

## Step 2. Installation media and assembly

### 2.1 Prepare the Proxmox USB installer

1. On my Windows desktop, I downloaded the [Proxmox VE installer ISO](https://proxmox.com/en/downloads/proxmox-virtual-environment/iso) and located the SHA-256 value for that release.
2. I opened PowerShell in the download directory and calculated the hash. Replace the shortened filename below with the actual ISO filename.

   **Example · Windows PowerShell**

   ```powershell
   Get-FileHash -Path .\proxmox-ve.iso -Algorithm SHA256
   ```
3. I compared the full hash with the published value. Once they matched, I opened balenaEtcher, selected the ISO and the intended USB drive, and flashed the installer.

### 2.2 Install the board, memory, and cooling

1. I removed the case brackets, drive bays, and filters for working room. I fitted the rear I/O shield, installed the CPU cooler bracket, and secured the motherboard.
2. I replaced the CR2032 CMOS battery, seated the memory, and mounted the power supply. I initially used the existing Crucial RAM during testing.
3. I applied thermal paste, mounted the Noctua cooler, and connected its fan to the CPU fan header. I connected the case switches and LEDs to the front-panel header.
4. I connected the 24-pin motherboard and 8-pin CPU power leads. I arranged two intake fans on the right and one exhaust fan on the left, then connected the fans to the board.

### 2.3 Fit the drives and expansion cards

<!-- PHOTO: drive-bay.jpg
![How I fitted two hard drives and a SATA SSD in the GD09 drive bay](images/drive-bay.jpg)
-->

1. I mounted the Micron M.2 SATA SSD on its adapter and fitted the adapter in the PCIe 2.0 x16-size slot. The adapter used a SATA data connection for this drive.
2. The drive bay had limited clearance. I adjusted the mounting arrangement to secure both 3.5-inch drives and the Samsung SSD, then connected SATA data and power.
3. I seated the GTX 970 in the PCIe 3.0 x16 slot and connected its 6-pin and 8-pin power leads. I installed the TP-Link NIC in a PCIe 2.0 x1 slot.

<!-- PHOTO: case-interior.jpg
![Open GD09 case showing the cooler, expansion cards, and case fans](images/case-interior.jpg)
-->

## Step 3. First boot and Proxmox installation

### 3.1 Isolate the startup failures

Each change uncovered a different symptom. I powered down between hardware changes and checked the RAM, graphics card, CPU fan connection, CMOS battery, and drive power connections individually.

| Symptom | What I changed | Result |
| --- | --- | --- |
| No lights or response from the power button | Checked the MSI manual and corrected the case switch and LED header connections. | The button and lights worked. The machine then shut down within seconds. |
| Immediate power loss with drives attached | Found EVGA SATA power cables connected to the MSI PSU. Replaced them with the leads supplied by MSI. | The system stayed on longer but still cycled. |
| Repeated power cycling | Tested the four Crucial DDR3-1600 modules (16 GB total) individually. One module prevented a successful boot. | Two working modules gave me a stable 8 GB configuration. I later installed 32 GB. |

### 3.2 Resolve the network and display problems

The onboard Ethernet adapter initially had no LAN connection. Before repurposing the Micron SSD, I booted its existing Windows 11 installation and removed suspected conflicting network software. The onboard Ethernet connection worked afterward. I could verify connectivity, but I could not establish whether the original fault was in the driver or firmware.

The 7-inch monitor cropped part of the installer. I temporarily connected a full-size monitor so I could see the complete disk selection and network screens.

### 3.3 Install the host operating system

1. I entered the BIOS, checked drive detection and the Secure Boot setting, and selected the Proxmox USB device. Secure Boot was off on this build.
2. I selected the **256 GB Micron SSD** as the installation target. I checked its model and capacity before confirming because installation erases the selected disk.
3. I followed the installer prompts, set the root password, and configured the management network. After rebooting, I opened `https://HOST_IP:8006` from another device on the LAN.

**Example · Proxmox host** — Check the installed version, interface addresses, and default route. Compare the management address with the address used in the browser.

```bash
pveversion -v
ip -br addr
ip route
```

## Step 4. Battery backup and shutdown timing

### 4.1 Connect the UPS and confirm communication

I cleaned the CyberPower UPS, replaced its batteries, connected it to wall power, and plugged the server into a battery-backed outlet. The USB cable lets Network UPS Tools (NUT) read the UPS state. I configured NUT on the host so it could coordinate shutdown of the physical server.

<!-- PHOTO: ups.jpg
![CyberPower UPS and the USB connection to the Proxmox host](images/ups.jpg)
-->

**Example · Proxmox host** — Identify the USB device and check the monitoring services. The USB vendor and product IDs on my unit were 0764:0501.

```bash
lsusb
systemctl is-active nut-server nut-monitor
journalctl -u nut-server -u nut-monitor -n 30 --no-pager
```

### 4.2 Trace the shutdown sequence

My NUT setup used the `usbhid-ups` driver and the name `cyberpower@localhost`. I checked USB device permissions when the driver initially had difficulty starting. The monitor passes battery events to `upssched`, which starts or cancels a timer.

**Example · Host configuration** — These are the relevant lines in `/etc/nut/upssched.conf` for the original ten-minute delay. They depend on the NUT monitor, event notifications, and scheduler paths already being configured.

```text
CMDSCRIPT /usr/local/sbin/upssched-cmd
AT ONBATT * START-TIMER onbatt_shutdown 600
AT ONLINE * CANCEL-TIMER onbatt_shutdown
```

When the timer expires, my handler logs the event and requests a coordinated shutdown through `upsmon`. I later considered a 20-minute delay, equivalent to 1,200 seconds. The original test used 600 seconds.

### 4.3 Verify power loss and restoration

**Recorded · Proxmox host** — I ran these checks during the power test and again when utility power returned.

```bash
upsc cyberpower@localhost ups.status
ps -ef | grep '[u]pssched'
```

On battery, I saw `OB DISCHRG` and an active scheduler process. After power returned, I saw `OL` and the process disappeared. That verified the power-state change and timer cancellation. A full shutdown after timer expiry remains a separate test.

## Step 5. Management access and firewall

### 5.1 Define who needs access

My design keeps administration on the home LAN. I planned to allow connections from trusted management devices, leave internet port forwarding disabled, and use a default-deny policy for other incoming host traffic. I treated access to the containers separately.

| Destination | Protocol and port | Purpose |
| --- | --- | --- |
| Proxmox host | TCP 8006 | Web interface over HTTPS |
| Proxmox host | TCP 22 | SSH administration |
| Samba container | TCP 445 | SMB file access from permitted clients |
| Jellyfin container | TCP 8096 | Local web interface and streaming |
| Jellyfin container | UDP 7359 and 1900 | Jellyfin discovery and DLNA discovery on the LAN |

### 5.2 Configure and verify management access

These steps describe my **host security plan**. I verified the Jellyfin container rules separately. The host rules and account settings still need an end-to-end sign-in check.

1. Keep the local console available. In the Proxmox firewall settings, review the management network and allow the intended LAN sources for SSH and HTTPS before applying a restrictive inbound policy.
2. Create a named administrator account for routine work and assign the Proxmox permissions it needs. Check Linux shell privileges independently of Proxmox web roles.
3. Enroll the named account and `root@pam` in two-factor authentication for the web interface. Store recovery codes offline. Test each account in a second browser session before closing the existing one.
4. From a trusted LAN device, test a new SSH session and the web interface. Check the router for unwanted forwarding rules. Verify permitted client access to each container.

**Example · Proxmox host** — Inspect accounts, permissions, and listening sockets. A listening socket confirms a local process. Test the network path from a client as well.

```bash
pveum user list
pveum acl list
ss -lntp
```

**Verified on CT 101.** I enabled the container firewall with an inbound `DROP` policy and LAN rules for the Jellyfin ports above. I also tested a restricted media account for a Samsung TV.

## Step 6. Storage and containers

### 6.1 Confirm the disk layout

I used filesystem UUIDs in `/etc/fstab` to identify the data drives across reboots. I matched each filesystem to its mount point before attaching directories to the containers.

| Host path | Filesystem | Purpose |
| --- | --- | --- |
| `/` | ext4 on LVM | Proxmox operating system |
| `/mnt/pve/ssd-storage` | ext4 | Additional Proxmox storage |
| `/mnt/samba-data` | ext4 | Active shared files |
| `/mnt/samba-backup` | ext4 | Backup copies and dated snapshots |
| `/mnt/media` | exFAT | Existing USB movie library |

**Recorded · Proxmox host**

```bash
cat /etc/fstab
pvesm status
df -h /mnt/samba-backup
```

The Proxmox storage list showed `local`, `local-lvm`, and `ssd-storage` as active. I checked the separate data drives at the filesystem level. My backup drive showed about 916 GiB of usable filesystem capacity.

**Example · Proxmox host** — Match the disk identity to each mount. A directory can still exist when its disk is absent.

```bash
lsblk -o NAME,MODEL,SIZE,FSTYPE,UUID,MOUNTPOINTS
findmnt --verify
findmnt --mountpoint /mnt/samba-data
findmnt --mountpoint /mnt/samba-backup
findmnt --mountpoint /mnt/media
```

### 6.2 Create the two Linux containers

1. In the Proxmox web interface, choose storage that supports container templates, open **CT Templates**, and download a supported Linux template.
2. Select **Create CT**. Choose an unused ID, hostname, template, root disk, CPU, memory, and LAN bridge. Configure an address and DNS for each guest. My IDs are 100 for Samba and 101 for Jellyfin.
3. Attach the appropriate data directory before starting each service. Review existing mount slots before adding any new mapping.

**Recorded · Proxmox host** — Both guests appeared as `running`.

```bash
pct list
```

<!-- PHOTO: containers.png
![Proxmox VE showing Samba in CT 100 and Jellyfin in CT 101](images/containers.png)
-->

## Step 7. Samba file sharing

### 7.1 Map the storage and create a share

The live data sits on `/mnt/samba-data`. Samba runs inside CT 100. I use `/srv/share`, `files`, and `fileuser` as examples for the guest path, share name, and account.

**Example · Proxmox host** — Inspect the mapping and disk first. For a fresh, stopped container with `mp0` free, the second block attaches the data path. Skip that block on a configured guest.

```bash
pct config 100
findmnt --mountpoint /mnt/samba-data
```

**Example · Host, new CT 100 only**

```bash
pct set 100 -mp0 /mnt/samba-data,mp=/srv/share
pct start 100
```

**Example · CT 100 console** — On a fresh Debian-based guest, install Samba, create a local account, and set its SMB password interactively.

```bash
apt update
apt install samba
adduser fileuser
smbpasswd -a fileuser
runuser -u fileuser -- test -w /srv/share && echo "Writable"
```

If the write check fails, compare the guest UID and GID with the host directory ownership and container ID mapping. Resolve access for the intended user before enabling writes. Unprivileged containers translate IDs across the host boundary.

### 7.2 Validate the configuration and test a client

**Example · CT 100** — Save a copy of `/etc/samba/smb.conf`, then add this section once.

```ini
[files]
    path = /srv/share
    read only = no
    guest ok = no
    valid users = fileuser
```

Validate the file in CT 100. Restarting Samba interrupts active sessions.

```bash
testparm -s && systemctl restart smbd
systemctl is-active smbd
```

I opened **Files → Browse → Connect to Server** on my iPhone, entered the Samba address, and signed in as a registered user. I also verified access on my PCs. A separate device had trouble signing in. [Step 10](#step-10-operations-and-recovery) shows how I would capture a new attempt.

<!-- PHOTO: samba-share.png
![A test folder opened through the Samba share](images/samba-share.png)
-->

## Step 8. Jellyfin media streaming

### 8.1 Attach the existing movie library

I wanted Jellyfin to scan the collection without modifying the original files. I mapped `/mnt/media` on the host to `/media` inside CT 101 with the read-only option `ro=1`.

**Example · Proxmox host** — Check the external drive and inspect CT 101. If the mapping already exists, keep it. For a new stopped container with a free `mp0` slot and the correct drive mounted, apply the mapping in the second block.

```bash
findmnt --mountpoint /mnt/media
pct config 101
```

**Example · Host, new CT 101 only**

```bash
pct set 101 -mp0 /mnt/media,mp=/media,ro=1
pct start 101
```

### 8.2 Install and configure Jellyfin

**Example · CT 101 console** — For a fresh supported Debian or Ubuntu container, obtain the Jellyfin installer and its checksum. Review the script after verification. Skip installation on an existing Jellyfin server.

```bash
apt update
apt install curl ca-certificates
curl -fSLO https://repo.jellyfin.org/install-debuntu.sh
curl -fSLO https://repo.jellyfin.org/install-debuntu.sh.sha256sum
sha256sum -c install-debuntu.sh.sha256sum
```

Continue only after `install-debuntu.sh: OK` and a review of the downloaded script.

```bash
bash install-debuntu.sh
systemctl is-active jellyfin
runuser -u jellyfin -- ls /media/Movies
```

1. Open `http://JELLYFIN_IP:8096` from a LAN client and complete the initial setup.
2. Add a Movies library using `/media/Movies`. Let the scan finish, then play a known file and check the playback method in the dashboard.

### 8.3 Verify playback

**Recorded · Proxmox host** — I restarted Jellyfin during troubleshooting. This interrupts active streams.

```bash
pct exec 101 -- systemctl restart jellyfin
```

Playback worked after the restart. The NVIDIA driver build had failed against my Proxmox kernel. My iPhone and TV could play the original files through Direct Play, so I kept that configuration.

<!-- PHOTO: jellyfin-playback.png
![Jellyfin playback details showing Direct Play](images/jellyfin-playback.png)
-->

## Step 9. Scheduled file backups

### 9.1 Follow one file through the backup

I scheduled the backup on the host, where both disks are mounted. The service calls `/usr/local/bin/samba-backup.sh`. It mirrors the shared files into `/mnt/samba-backup/current/` and uses hard links to create a dated directory. Unchanged files can share disk space across snapshots.

My original script used `rsync -a --delete`. Deletions from the source also propagate to the current mirror. Before a manual run, I check both mount points, verify the disk identities from [Step 6](#step-6-storage-and-containers), and preview the changes.

**Example · Proxmox host** — The `-n` option makes this a dry run. Stop if the drive identities are wrong or the preview shows unexpected deletions.

```bash
findmnt --mountpoint /mnt/samba-data
findmnt --mountpoint /mnt/samba-backup
rsync -ani --delete /mnt/samba-data/ /mnt/samba-backup/current/
```

### 9.2 Inspect the script and schedule

**Example · Proxmox host** — Check the actual copy, cleanup, and scheduling settings before making changes.

```bash
cat /usr/local/bin/samba-backup.sh
systemctl cat samba-backup.service
systemctl cat samba-backup.timer
```

**Recorded script logic · For review only.** The script defines both paths before it runs these steps. On a rebuild, stop on a missing mount or a failed copy before creating a snapshot.

```text
DATE=$(date +%Y-%m-%d_%H-%M-%S)
rsync -a --delete "$SOURCE" "$BACKUP/current/"
cp -al "$BACKUP/current" "$BACKUP/$DATE"
```

### 9.3 Confirm that the service ran

**Recorded · Proxmox host**

```bash
systemctl list-timers --all
systemctl status samba-backup.service
```

The timer showed an 11 p.m. run. The service showed `inactive (dead)` after it exited with `status=0/SUCCESS`. That is the expected idle state between runs. My original cleanup rule used `-mtime +30`. An additional 11 a.m. run and a 15-day threshold were proposed changes. I would verify both against the live files above.

<!-- PHOTO: backup-result.png
![Backup service exit status and the next scheduled timer run](images/backup-result.png)
-->

## Step 10. Operations and recovery

### 10.1 Run a daily check

**Example · Proxmox host** — Check for failed units, recent errors, storage pressure, and service availability. A running container can still have a failed application.

```bash
systemctl --failed --no-pager
journalctl --since "24 hours ago" -p err --no-pager
df -hT
pct list
pct exec 100 -- systemctl is-active smbd
pct exec 101 -- systemctl is-active jellyfin
systemctl list-timers --all samba-backup.timer
journalctl -u samba-backup.service -n 20 --no-pager
upsc cyberpower@localhost ups.status
```

### 10.2 Investigate a failed sign-in or missing movie

**Example · Proxmox host** — For a failed SMB login, I would compare the saved server address and username with the working iPhone. Retry once while watching the service journal. Press `Ctrl+C` to finish. If the journal shows only startup messages, inspect the Samba logs.

```bash
pct exec 100 -- journalctl -u smbd -n 30 -f
pct exec 100 -- ls -lt /var/log/samba
```

My motherboard sometimes stopped at code `B4` before Linux loaded when the USB drive was attached. Booting with it disconnected worked. After reconnecting it, I check the mount before starting Jellyfin. When the disk is present but unmounted, `mount /mnt/media` uses the existing `fstab` entry. Once CT 101 is running, I check whether the service account can see the movies.

```bash
findmnt --mountpoint /mnt/media
pct exec 101 -- runuser -u jellyfin -- ls /media/Movies
```

### 10.3 Test a recovery without overwriting live data

**Example · Proxmox host** — **Proposed restore test.** Choose an existing dated snapshot and a known file. Substitute both values below. Work in a temporary directory and verify the copy before opening it.

```bash
snapshot=/mnt/samba-backup/YYYY-MM-DD_HH-MM-SS
file="path/to/known-file.txt"
checkdir=$(mktemp -d) && cp -- "$snapshot/$file" "$checkdir/test" &&
  cmp -- "$snapshot/$file" "$checkdir/test" && echo "Copy matches"
```

A matching copy verifies the transfer. Open the file and compare its contents with the version you expected. Record the snapshot date, file, and outcome. My original service log confirmed script completion. This restore test remains to be performed.

## Appendix A. Mounts and backup timer

### A.1 Recreate the mount layout

**Example · Proxmox host** — Run `lsblk -f` first. Substitute the filesystem UUIDs below and keep the existing root and boot entries. Make a dated copy before editing the mount table.

```bash
cp -a /etc/fstab "/etc/fstab.bak-$(date +%Y%m%d-%H%M%S)"
mkdir -p /mnt/samba-data /mnt/samba-backup /mnt/media
mkdir -p /mnt/pve/ssd-storage
nano /etc/fstab
```

**Example · /etc/fstab** — The `nofail` option applies during Linux startup, after the B4 firmware check.

```text
UUID=DATA_UUID /mnt/samba-data ext4 defaults 0 2
UUID=BACKUP_UUID /mnt/samba-backup ext4 defaults 0 2
UUID=SSD_UUID /mnt/pve/ssd-storage ext4 defaults 0 2
UUID=MEDIA_UUID /mnt/media exfat defaults,nofail,x-systemd.device-timeout=10 0 0
```

Run `findmnt --verify`, correct any errors, then run `systemctl daemon-reload`. Mount each disk by path, for example `mount /mnt/samba-data`. Verify the mounts as in [Step 6](#step-6-storage-and-containers).

### A.2 Schedule the existing backup script

**Example · /etc/systemd/system/samba-backup.service** — This unit checks both mounts. Verify the existing script and complete the dry run in [Step 9](#step-9-scheduled-file-backups) first.

```ini
[Unit]
Description=Back up Samba data
RequiresMountsFor=/mnt/samba-data /mnt/samba-backup

[Service]
Type=oneshot
ExecStartPre=/usr/bin/mountpoint -q /mnt/samba-data
ExecStartPre=/usr/bin/mountpoint -q /mnt/samba-backup
ExecStart=/usr/local/bin/samba-backup.sh
```

**Example · /etc/systemd/system/samba-backup.timer**

```ini
[Timer]
OnCalendar=*-*-* 23:00:00
[Install]
WantedBy=timers.target
```

**Example · Proxmox host**

```bash
systemctl daemon-reload
systemctl enable --now samba-backup.timer
systemctl list-timers --all samba-backup.timer
```

## Appendix B. UPS monitoring

### B.1 Identify the UPS and driver

**Example · Proxmox host** — On a fresh Debian-based host, install the local monitoring tools and confirm that the CyberPower device appears over USB.

```bash
apt update
apt install nut-server nut-client usbutils
lsusb -d 0764:0501
```

I used standalone mode because this host monitors its own UPS. Set `MODE=standalone` in `/etc/nut/nut.conf`. The following excerpts show how the device name and events connect. Keep the local monitor credentials private and use matching values in the protected NUT files.

**Example · /etc/nut/ups.conf**

```ini
[cyberpower]
    driver = usbhid-ups
    port = auto
    vendorid = 0764
    productid = 0501
```

### B.2 Connect the monitor to the scheduler

Configure a local primary monitor in `/etc/nut/upsd.users` and the matching `MONITOR` entry for `cyberpower@localhost` in `/etc/nut/upsmon.conf`. Verify the scheduler location with `command -v upssched`. Use that path for `NOTIFYCMD`.

**Example · /etc/nut/upsmon.conf** — These event lines work with the timer rules in [Step 4](#step-4-battery-backup-and-shutdown-timing). The scheduler also needs writable pipe and lock paths. Preserve the local scheduler settings when editing.

```text
NOTIFYCMD /usr/sbin/upssched
NOTIFYFLAG ONBATT SYSLOG+WALL+EXEC
NOTIFYFLAG ONLINE SYSLOG+WALL+EXEC
```

### B.3 Check the shutdown handler without triggering it

**Recorded · Proxmox host** — I read the handler to confirm which event initiates shutdown. The `onbatt_shutdown` branch logs the event and calls `upsmon` with the forced-shutdown flag.

```bash
cat /usr/local/sbin/upssched-cmd
```

**Example · Proxmox host** — After configuring the driver and starting the monitor, check for a current reading and review the journal for communication failures.

```bash
upsc cyberpower@localhost battery.charge
upsc cyberpower@localhost ups.status
journalctl -u nut-monitor --since today --no-pager
```
