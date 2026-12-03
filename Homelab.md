# Homelab

My self-hosted setup: Proxmox with a dedicated OpenMediaVault storage VM.

## Architecture

```mermaid
flowchart TD
    HW[Aoostar WTR Max] --> PVE[Proxmox VE]
    PVE --> NVME[NVMe: host and VM disks]
    PVE --> OMV[OpenMediaVault VM]
    SATA[SATA controller + drives] -->|PCIe passthrough| OMV
    OMV --> POOL[mergerfs pool]
    POOL --> APPS[Jellyfin and Filebrowser]
```

## Design decisions
- **One owner for the data disks:** the SATA controller is passed through to the storage VM, so the host can't touch the drives.
- **mergerfs:** combines drives of different sizes into one pool.
- **NVMe stays with the host:** boot and VM disks are separate from bulk storage.

## What I learned
- A crash during a transfer with passed-through drives corrupted two of them. I rebuilt the design around clear disk ownership.
- Never let Windows "initialize" a Linux-formatted drive. It overwrites data you may want back.

## Next
- [ ] Document the setup steps
- [ ] Add sanitized config files
