# AZURE LAB 6: REMOTE ACCESS TO A PRIVATE WINDOWS SERVER VM USING AZURE BASTION

## Introduction

In this lab, I connect to a Windows Server virtual machine that has no public IP address, using Azure Bastion through my web browser.

## The Business Problem

A small accounting firm runs its finance application on an Azure virtual machine. The IT team needs to manage that server remotely, but opening Remote Desktop (RDP) to the internet would expose it to password-guessing attacks.

## The Solution

Keep the server private and use Azure Bastion as the secure way in. Administrators sign in to the Azure portal and reach the server without it ever having a public IP address.

## Key Terms

- **Virtual network (VNet):** a private network in Azure.
- **Subnet:** a smaller section of a virtual network.
- **Azure Bastion:** a managed service that provides RDP and SSH access to VMs from the Azure portal.
- **AzureBastionSubnet:** the dedicated subnet where Bastion is deployed.
- **Public IP on Bastion:** Bastion has a public IP so you can reach it from the Azure portal. The VM behind it keeps only a private IP address, so it can't be reached directly from the internet.

## Task 1: Create the Network

1. In the Azure portal, search for virtual network and select from marketplace.
2. Choose your resource group, name the network Divine-VNET and keep the same region.
3. On the IP addresses tab, set the address space to `192.168.12.0/24`.
4. Edit the default subnet: name it Divine-Subnet-1 with the range `192.168.12.0/26`.
5. Select Add a subnet, set the subnet purpose to Azure Bastion, and use `192.168.12.64/26`.
6. Select Review + create, then Create.

![Virtual network and subnet configuration](images/pic-01.png)

## Task 2: Create a Virtual Machine

1. In the search bar, type Virtual machines and select from marketplace.
2. Choose your resource group and name the VM Divine-VM.
3. Select Windows Server 2025 Datacenter and a small size such as D2ns_v6.
4. Create a username and a strong password and save them for Task 4.
5. Set Public inbound ports to None.
6. On the Networking tab, choose Divine-VNET and Divine-Subnet-1.
7. Set Public IP to None.
8. Select Review + create.
9. Select Create and wait for deployment to finish.

![Virtual machine deployment completed](images/pic-02.png)

## Task 3: Create a Public IP

1. Search for Public IP addresses and select Create.
2. Choose same resource group and region.
3. Name it Divine-Bastion-IP.
4. Keep the SKU as Standard and the assignment as Static.
5. Set Availability zone to Zone-redundant (or tick zones 1, 2 and 3).

![Public IP address configuration](images/pic-03.png)

6. Select Review + create, then Create.

![Public IP address deployment completed](images/pic-04.png)

## Task 4: Deploy Azure Bastion

1. In the search bar at the top of the portal, type Bastions and open the Create a Bastion page.
2. Choose your resource group.
3. Name it Divine-Bastion and set the region to Central US.

![Azure Bastion basic settings](images/pic-05.png)

4. Set the SKU to Basic.
5. Choose Divine-VNET as the virtual network.

![Azure Bastion SKU and virtual network](images/pic-06.png)

6. Select AzureBastionSubnet.

7. Under Public IP address, choose Use existing and select Divine-Bastion-IP.
8. Select Review + create.

![Azure Bastion subnet and public IP configuration](images/pic-07.png)

10. Select Create and wait for deployment to finish, about 10 minutes.

![Azure Bastion deployment completed](images/pic-08.png)

## Task 5: Connect to the VM

1. Open Divine-VM and select Connect, then Bastion.
2. Set the authentication type to VM Password.
3. Enter the username and password from Task 2 and select connect

![Azure Bastion connection settings](images/pic-09.png)

4. Allow pop-ups if your browser blocks the new tab. The VM desktop then opens in a new browser tab.

![Windows Server desktop accessed through Azure Bastion](images/pic-10.png)

5. Inside the VM, open PowerShell and run:

```powershell
hostname
ipconfig
```

![PowerShell hostname and IP configuration verification](images/pic-11.png)

## Business Impact

- The server has no public IP, so it can't be reached directly from the internet.
- Administrators need only a browser, with no VPN client to set up.
- Azure manages the Bastion service, so there is no jump server to patch.

## Conclusion

I built a private network, deployed a VM without a public IP and connected to it securely through Azure Bastion. Next, I'll connect a computer to this network using a point-to-site VPN.
