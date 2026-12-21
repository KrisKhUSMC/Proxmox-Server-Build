<h1 align="center">Proxmox Home Server</h1>

<p align="center">
  <strong>Assembly · IT Infrastructure · Configuration · Virtualization · Administration · Scripting · Documentation</strong>
</p>

<p align="center">
  A self-hosted server project designed, built, configured, and maintained by Kris.
</p>

<p align="center">
  <img src="images/1finished-server.png" alt="Completed SilverStone GD09 home server beside the CyberPower UPS" width="740">
</p>

<p align="center">
  <a href="#infrastructure-architecture">Architecture</a> ·
  <a href="#hardware-and-storage">Hardware</a> ·
  <a href="#deployed-services">Services</a> ·
  <a href="#project-gallery">Gallery</a> ·
  <a href="#troubleshooting-and-lessons-learned">Troubleshooting</a> ·
  <a href="DOCUMENTATION.md">Full Technical Documentation</a>
</p>

---

## Project overview

I designed and deployed a bare-metal Proxmox Virtual Environment (VE) home server using repurposed hardware and dedicated storage for file sharing, media streaming, and backup operations. The project demonstrates the complete infrastructure lifecycle, from hardware selection and assembly to Linux deployment, service configuration, operational monitoring, and troubleshooting.

**Project objectives**

- Centralize shared files through authenticated SMB access.
- Isolate services in independent Linux containers.
- Preserve an existing media library through a read-only mount.
- Automate scheduled backups to a separate physical disk.
- Monitor UPS power events and coordinate a graceful shutdown.

## Infrastructure architecture

<p align="center">
  <img src="images/2server-layout.png" alt="Proxmox host architecture showing Samba, Jellyfin, separate storage drives, nightly backups, and UPS monitoring" width="900">
</p>

| Hypervisor | Compute | Storage | Power Protection |
| --- | --- | --- | --- |
| Proxmox VE, Bare-Metal | Intel Core i5-3570K, 32 GB DDR3 | Five Dedicated Drives | CyberPower 1500 VA UPS |

## Hardware and Storage

| Component | Specification |
| --- | --- |
| Motherboard | MSI Z77A-G45 |
| Processor | Intel Core i5-3570K |
| Memory | 32 GB DDR3-1600 |
| Graphics | NVIDIA GeForce GTX 970 |
| Chassis | SilverStone GD09 |
| Network | 1 GbE; 2.5 GbE Expansion Capability |
| UPS | CyberPower CP1500 AVR LCD |

| Drive | Assigned role |
| --- | --- |
| 256 GB Micron SSD | Proxmox VE Operating System |
| 1 TB Samsung 850 EVO SSD | Additional VM and Container Storage |
| 1 TB Seagate SSHD | Active Samba Data |
| 1 TB Seagate HDD | Samba Backups and Dated Snapshots |
| 4 TB External USB HDD | Read-only Jellyfin Media Library |

[Detailed hardware inventory and assembly](DOCUMENTATION.md#step-1-hardware-inventory)

## Deployed Services

| Service | Implementation | Observed Outcome |
| --- | --- | --- |
| Proxmox VE | Bare-metal host and container management | Both LXC containers observed running |
| Samba · CT 100 | Authenticated SMB file sharing | Successful access from iPhone and PCs; a separate device has a sign-in issue |
| Jellyfin · CT 101 | Read-only media mount | Direct Play verified on iPhone and TV |
| Backup automation | Host-based rsync, hard-linked snapshots, and systemd timer | Backup service completed successfully |
| Network UPS Tools (NUT) | USB monitoring and scheduled shutdown handler | Battery/online states and timer cancellation verified |

The backup service completed successfully. A non-destructive restore test and a full timed UPS shutdown remain separate validation tasks.

## Project gallery

<details open>
<summary><strong>Hardware Assembly and Service Validation</strong></summary>

<table>
  <tr>
    <td align="center" valign="middle" width="50%">
      <a href="images/10hardware-inventory.png">
        <img src="images/10hardware-inventory.png" alt="Proxmox server hardware inventory" width="400">
      </a>
    </td>
    <td align="center" valign="middle" width="50%">
      <a href="images/3drive-bay.jpg">
        <img src="images/3drive-bay.jpg" alt="Server drive bay with the fitted storage drives" width="400">
      </a>
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Hardware Inventory</strong></td>
    <td align="center"><strong>Storage Installation</strong></td>
  </tr>
  <tr>
    <td align="center" valign="middle">
      <a href="images/4case-interior.png">
        <img src="images/4case-interior.png" alt="Inside the completed SilverStone GD09 server" width="400">
      </a>
    </td>
    <td align="center" valign="middle">
      <a href="images/6containers.png">
        <img src="images/6containers.png" alt="Proxmox VE container overview for Samba and Jellyfin" width="400">
      </a>
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Chassis Assembly</strong></td>
    <td align="center"><strong>Container Deployment</strong></td>
  </tr>
  <tr>
    <td align="center" valign="middle">
      <a href="images/7samba-share.png">
        <img src="images/7samba-share.png" alt="Test folder opened through the Samba share" width="400">
      </a>
    </td>
    <td align="center" valign="middle">
      <a href="images/8jellyfin-playback.png">
        <img src="images/8jellyfin-playback.png" alt="Jellyfin playback details showing Direct Play" width="400">
      </a>
    </td>
  </tr>
  <tr>
    <td align="center"><strong>SMB Access Validation</strong></td>
    <td align="center"><strong>Direct Play Verification</strong></td>
  </tr>
  <tr>
    <td align="center" valign="middle">
      <a href="images/9backup-result.png">
        <img src="images/9backup-result.png" alt="Successful backup service exit status and next scheduled run" width="400">
      </a>
    </td>
    <td align="center" valign="middle">
      <a href="images/5ups.png">
        <img src="images/5ups.png" alt="CyberPower UPS connected to the Proxmox host" width="400">
      </a>
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Backup Execution</strong></td>
    <td align="center"><strong>UPS Installation</strong></td>
  </tr>
</table>

[Complete Build Documentation](DOCUMENTATION.md)

</details>

## Systems Administration Skills Demonstrated

| Competency | Practical application |
| --- | --- |
| Linux administration | Filesystems, mount management, service management, and CLI diagnostics |
| Virtualization | Proxmox VE deployment and LXC lifecycle management |
| Networking | LAN connectivity, SMB access, and verified Jellyfin container firewall rules |
| Storage administration | UUID-based mounts, separate disk roles, and read-only bindings |
| Automation | Bash scripting, rsync, scheduled systemd services, and event handling |
| Availability and recovery | UPS monitoring, backup execution checks, and recovery planning |
| Technical support | Hardware fault isolation, authentication troubleshooting, and log analysis |
| Documentation | Reproducible steps, configuration examples, validated results, and remaining tests |

## Troubleshooting and Lessons Learned

| Issue | Diagnostic Approach and Outcome |
| --- | --- |
| Intermittent power cycling | Checked front-panel connections, power cables, and RAM; isolated a faulty memory module and installed 32 GB of replacement memory. |
| BIOS stopped at B4 with USB drive attached | Isolated the external drive as a boot-time trigger; booting with it disconnected worked. |
| NVIDIA driver build failed | Identified the driver/kernel obstacle; retained direct media playback rather than depending on GPU transcoding. |
| UPS driver startup problem | Investigated USB permissions and verified battery/online events after configuration. |
| SMB login on another client | Documented successful access separately from the unresolved sign-in issue and identified log-based diagnostic steps. |

[Read the troubleshooting and maintenance section](DOCUMENTATION.md#step-10-operations-and-recovery)

## Technical documentation

| Documentation | What it covers |
| --- | --- |
| [Hardware inventory](DOCUMENTATION.md#step-1-hardware-inventory) | Component selection and storage planning |
| [Installation and assembly](DOCUMENTATION.md#step-2-installation-media-and-assembly) | ISO verification and physical build |
| [Proxmox installation](DOCUMENTATION.md#step-3-first-boot-and-proxmox-installation) | First boot and host deployment |
| [Power management](DOCUMENTATION.md#step-4-battery-backup-and-shutdown-timing) | UPS and NUT event handling |
| [Networking and access](DOCUMENTATION.md#step-5-management-access-and-firewall) | Management access and firewall design |
| [Storage and containers](DOCUMENTATION.md#step-6-storage-and-containers) | Host filesystems and LXC deployment |
| [Samba](DOCUMENTATION.md#step-7-samba-file-sharing) | SMB shares and client access |
| [Jellyfin](DOCUMENTATION.md#step-8-jellyfin-media-streaming) | Media storage and playback |
| [Backup automation](DOCUMENTATION.md#step-9-scheduled-file-backups) | rsync, snapshots, and scheduling |
| [Maintenance and recovery](DOCUMENTATION.md#step-10-operations-and-recovery) | Health checks, logs, and recovery procedures |

The [full technical documentation](DOCUMENTATION.md) also includes detailed configuration examples for filesystem mounts, the backup timer, and UPS monitoring. Commands are distinguished as recorded results or illustrative examples.


## Future improvements

- [ ] Complete and document a non-destructive backup restore test.
- [ ] Complete a controlled UPS timer-expiry shutdown test.
- [ ] Validate host management access and firewall settings end to end.
- [ ] Enable and benchmark the 2.5 GbE network upgrade.
- [ ] Resolve the remaining SMB client authentication issue.

