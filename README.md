# Azure Cloud Infrastructure

Hands-on Azure infrastructure projects focused on deployment, networking, remote access, compute scaling, storage, and recovery. Each lab documents the business scenario, implementation steps, validation, and practical considerations, with supporting screenshots.

## About this repository

This repository documents practical Azure administration work through guided infrastructure labs. The projects use the Azure portal and PowerShell to build, configure, test, and troubleshoot common cloud infrastructure scenarios.

The emphasis is on understanding how infrastructure decisions support business needs: secure connectivity, reliable access, appropriate capacity, data protection, and cost awareness.

## Azure labs

| Lab | Project | What it covers |
|---|---|---|
| 01 | [Building a Virtual Network and Deploying a Windows Server VM](Lab-01-Building-a-Virtual-Network-and-Deploying-a-Windows-Server-VM/README%20.md) | Creating an Azure virtual network and subnet, then deploying a Windows Server virtual machine. |
| 02 | [Deploying Windows and Linux VMs Across Subnets](Lab-02-Deploying-Windows-and-Linux-VMs-Across-Subnets/README.md) | Deploying Windows and Linux virtual machines across subnets and availability zones, connecting to the VMs, and hosting a web page with IIS. |
| 03 | [VNet Peering and Temporary Disk Data Loss](Lab-03-VNet-Peering-and-Temporary-Disk-Data-Loss/README.md) | Connecting two virtual networks with VNet peering and demonstrating what happens to data stored on a VM's temporary disk after deallocation. |
| 04 | [Azure Disk Snapshot and File Recovery](Lab-04-Azure-Disk-Snapshot-and-File-Recovery/README.md) | Creating and attaching a managed data disk, taking an incremental snapshot, restoring a disk, and recovering a deleted file with SHA256 verification. |
| 05 | [Azure VM Resizing and VMSS Autoscaling](Lab-05-Azure-VM-Resizing-and-VMSS-Autoscaling/README.md) | Demonstrating vertical VM resizing, deploying a Virtual Machine Scale Set, and configuring CPU-based scale-out and scale-in rules. |
| 06 | [Remote Access to a Private Windows Server VM Using Azure Bastion](Lab-06-Remote-Access-to-a-Private-Windows-Server-VM-Using-Azure-Bastion/README.md) | Deploying Azure Bastion and securely connecting to a Windows Server VM that has no public IP address. |
| 07 | [Connecting a Remote Computer to Azure with a Point-to-Site VPN](Lab-07-Connecting-a-Remote-Computer-to-Azure-with-a-Point-to-Site-VPN/README%20.md) | Creating a VPN gateway, generating certificates, configuring Point-to-Site VPN, installing Azure VPN Client, and testing access to a private VM. |

## Skills and services demonstrated

- **Azure networking:** Virtual Networks, subnets, address planning, VNet peering, GatewaySubnet, VPN gateways, and Point-to-Site VPN.
- **Compute and availability:** Windows Server and Linux virtual machines, availability zones, VM resizing, Virtual Machine Scale Sets, and autoscale.
- **Secure remote access:** Azure Bastion, private VM access, certificate-based VPN authentication, and Remote Desktop connectivity testing.
- **Storage and recovery:** Managed data disks, temporary disks, incremental snapshots, disk restoration, file recovery, and SHA256 integrity checks.
- **Administration and validation:** Azure portal configuration, PowerShell, network connectivity tests, and documented verification steps.
- **Operational awareness:** Cost considerations, capacity limits, private access patterns, and production considerations.

## Repository structure

Each lab is maintained in its own folder and includes a Markdown guide and supporting screenshots.

```text
Azure-Cloud-Infrastructure/
├── Lab-01-Building-a-Virtual-Network-and-Deploying-a-Windows-Server-VM/
│   ├── README.md
│   └── images/
├── Lab-02-Deploying-Windows-and-Linux-VMs-Across-Subnets/
│   ├── README.md
│   └── images/
├── ...
└── README.md
```

Open an individual lab folder to review its full procedure, configuration details, validation steps, and screenshots.

## Ongoing work

This is an evolving portfolio of Azure infrastructure labs. Additional labs and projects will be added as I expand the range of Azure administration scenarios documented here.

