# 🏠 My Homelab

A small server at home that stores my files and streams my media.

## 🗺️ How it fits together

```mermaid
flowchart TD
    HW[Aoostar WTR Max] --> PVE[Proxmox VE]
    PVE --> NVME[NVMe: host and VM disks]
    PVE --> OMV[OpenMediaVault VM]
    SATA[SATA controller + drives] -->|PCIe passthrough| OMV
    OMV --> POOL[mergerfs pool]
    POOL --> APPS[Jellyfin and Filebrowser]
```

## 🧰 The stack

| Tool | What it does for me |
|---|---|
| **Proxmox** | Runs my virtual machines |
| **OpenMediaVault** | Manages storage |
| **mergerfs** | Makes several drives look like one |
| **Jellyfin** | Streams my media |
| **Filebrowser** | Browses files from the web |

## 🤔 Why I built it this way
- **Only one system touches the data drives:** the storage VM.
- **Mixed drive sizes are fine:** mergerfs pools them.
- **System and storage are separate:** VMs live on the NVMe.

## 💡 Lessons learned the hard way
- A crash during a file transfer corrupted two drives. I redesigned around clear disk ownership.
- Never let Windows "initialize" a Linux drive. It can overwrite your data.

## 🚧 Next
- [ ] Write up the setup steps
- [ ] Share config files (secrets removed)
