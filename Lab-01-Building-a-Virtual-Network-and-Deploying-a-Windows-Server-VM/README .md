# Azure Lab 1: Building a Virtual Network and Deploying a Windows Server VM

## Introduction

This lab demonstrates how to build an Azure network environment and
deploy a Windows Server virtual machine within it. You will configure a
virtual network with two subnets, a public IP address, a network
security group (NSG), and a network interface before deploying and
connecting to the VM through Remote Desktop Protocol (RDP).

The lab also explores NSG rule priorities, private IP addressing, and
the use of a secondary network interface. You will verify the
configuration and clean up the resources at the end.

## What You Will Practice

- Create an Azure virtual network and subnets.
- Deploy a Windows Server VM with a public IP and network security
  controls.
- Test RDP access and NSG rule priority.
- Configure private IP addressing and a second network interface.
- Verify and clean up Azure resources.

## What you will create

| Resource               | Name                    | Details                                |
|:-----------------------|:------------------------|:---------------------------------------|
| Resource group         | Existing Resource group | Already exists. All resources go here. |
| Virtual network        | Divine-VNET             | 192.168.12.0/24                        |
| Subnet 1               | Divine-subnet-1         | 192.168.12.0/26                        |
| Subnet 2               | Divine-subnet-2         | 192.168.12.64/26                       |
| Public IP address      | Divine-pip              | Standard SKU, Regional tier            |
| Network security group | Divine-NSG              | Controls traffic to and from the VM    |
| Network interface      | Divine-NIC              | Connects the VM to subnet 1            |
| Virtual Machine        | Divine-VM               | Windows Server 2025 Datacenter         |

Every resource in this lab uses the East US region. A virtual machine,
its network interface, and the virtual network must all be in the same
region.

------------------------------------------------------------------------

## Part 1: Create the Virtual Network

1.  Sign in to the Azure portal at portal.azure.com.

2.  In the search bar, type Virtual network and select Virtual network
    under Marketplace.

![Search for Virtual Network](images/01-search-virtual-network.png)

3.  On the Basics tab, choose your Subscription.

4.  Select the resource group.

5.  Enter the virtual network name Divine-VNET.

6.  Select East US as the Region, then click Next.

![Configure Virtual Network Basics](images/02-configure-virtual-network-basics.png)

7.  On the Security tab, leave every option unticked, then click Next.

8.  On the Address space tab, set the Starting address to 192.168.12.0
    and the Size to /24.

![Configure VNet Address Space](images/03-configure-vnet-address-space.png)

9.  Click the pencil icon on the default subnet. Change the name to
    Divine-subnet-1, the starting address to 192.168.12.0, and the size
    to /26, then save.

![Configure First Subnet](images/04-configure-first-subnet.png)

10. Click + Add a subnet. Enter the name Divine-subnet-2, the starting
    address 192.168.12.64, and the size /26, then click Add.

![Add Second Subnet](images/05-add-second-subnet.png)

11. Click Next, add a tag if you like, then click Review + create.

![Configure Resource Tags](images/06-configure-resource-tags.png)

12. When you see Validation passed, click Create.

![Review and Create Virtual Network](images/07-review-and-create-vnet.png)

13. When the deployment is complete, click Go to resource.

![Confirm VNet Deployment](images/08-confirm-vnet-deployment.png)

14. In the left menu under Settings, click Subnets and confirm both
    subnets are listed.

![Verify VNet Subnets](images/09-verify-vnet-subnets.png)

------------------------------------------------------------------------

## Part 2: Create the Public IP Address

A public IP address lets people on the internet reach a resource.

1.  In the search bar, type Public IP address and select Public IP
    address under Marketplace.

![Search Public IP Address](images/10-search-public-ip-address.png)

2.  Choose your Subscription and the resource group.

3.  Select East US as the Region.

4.  Enter the name Divine-pip.

5.  Set the SKU to Standard and the Tier to Regional.

6.  Leave every other setting at its default.

7.  Click Review + create, then Create.

![Configure Public IP Address](images/11-configure-public-ip-address.png)

8.  When the deployment finishes, open Divine-pip and note its IP
    address.

![Verify Public IP Address](images/12-verify-public-ip-address.png)

------------------------------------------------------------------------

## Part 3: Create the Network Security Group

A network security group (NSG) holds rules that allow or deny traffic.

1.  In the search bar, type Network security group and select it under
    Marketplace.

2.  Choose your Subscription and the resource group.

3.  Enter the name Divine-NSG and select East US as the Region.

4.  Click Review + create, then Create.

![Create Network Security Group](images/13-create-network-security-group.png)

5.  Open Divine-NSG. Under Settings, click Inbound security rules,
    then + Add.

6.  Set the rule as follows:

| Setting                 | Value                               |
|:------------------------|:------------------------------------|
| Source                  | Any                                 |
| Source port ranges      | \*                                  |
| Destination             | Any                                 |
| Service                 | Custom                              |
| Destination port ranges | 3389 (This is the port used by RDP) |
| Protocol                | TCP                                 |
| Action                  | Allow                               |
| Priority                | 100                                 |
| Name                    | Allow-RDP                           |

![Configure Inbound RDP Rule](images/14-configure-inbound-rdp-rule.png)

7.  Click Add.

![Verify NSG Inbound Rule](images/15-verify-nsg-inbound-rule.png)

------------------------------------------------------------------------

## Part 4: Create the Network Interface

A network interface (NIC) connects a virtual machine to a subnet and
holds its IP addresses.

1.  In the search bar, type Network interfaces and select it, then click
    Create.

2.  Choose your Subscription and resource group.

3.  Enter the name Divine-NIC and select East US as the Region.

4.  Select the virtual network Divine-VNET and the subnet
    Divine-subnet-1.

5.  Leave the private IP address assignment as Dynamic.

6.  Click Review + create, then Create.

![Create Network Interface](images/16-create-network-interface.png)

7.  Once the deployment finishes, click Go to resource.

![Confirm NIC Deployment](images/17-confirm-nic-deployment.png)

8.  In the left-hand menu under Settings, click Network security group.

9.  Click Edit or select Divine-NSG from the dropdown menu, then click
    Save.

![Associate NSG with NIC](images/18-associate-nsg-with-nic.png)

------------------------------------------------------------------------

## Part 5: Create the Virtual Machine

The VM is the last resource you create, because it uses everything built
so far.

1.  In the search bar, type Virtual machines and select it. Click +
    Create, then Azure virtual machine.

2.  On the Basics tab, choose your Subscription and the resource group.

3.  Enter the virtual machine name Divine-VM.

4.  Select East US as the Region.

5.  For Availability options, select No infrastructure redundancy
    required.

6.  For the Image, select Windows Server 2025 Datacenter and set the VM
    architecture to x64.

![Configure VM Basics](images/19-configure-vm-basics.png)

7.  For the Size, select a D-series size. The size determines the cost,
    and this VM will be deleted at the end of the lab.

8.  Enter the username divineadmin, then enter and confirm a password.

9.  Leave Inbound port rules at their defaults.

![Select VM Size and Admin Account](images/20-select-vm-size-and-admin-account.png)

10. Click Next: Disks and set the OS disk type to Premium SSD.

![Configure OS Disk](images/21-configure-os-disk.png)

11. Click Networking and set:

| Setting                    | Value                                         |
|:---------------------------|:----------------------------------------------|
| Virtual Network            | Divine-VNET (the existing one, not a new one) |
| Subnet                     | Divine-subnet-1                               |
| Public IP                  | Divine-pip                                    |
| NIC network security group | Advanced, then select Divine-NSG              |

![Configure VM Networking](images/22-configure-vm-networking.png)

12. Leave every other setting at its default.

![Associate NSG with VM NIC](images/23-associate-nsg-with-vm-nic.png)

13. Click Review + create. click Create.

14. When the deployment is complete, click Go to resource.

![Confirm VM Deployment](images/24-confirm-vm-deployment.png)

------------------------------------------------------------------------

## Part 6: Connect to the VM with Remote Desktop

Remote Desktop (RDP) lets you see and control the VM’s desktop from your
own computer.

1.  On the Divine-VM page, click Connect, choose RDP, and download the
    RDP file.

![Download RDP Connection File](images/25-download-rdp-connection-file.png)

2.  Open the downloaded file and click Connect.

3.  Enter the username divineadmin and your password, then click OK.
    Accept the certificate prompt if you see one.

4.  Wait for the Windows Server desktop. Server Manager opens
    automatically.

![Verify Windows Server Desktop](images/26-verify-windows-server-desktop.png)

5.  Open Command Prompt and run:

``` cmd
ipconfig
```

6.  Note the IPv4 Address. It is a private address in 192.168.12.0/26,
    usually starting at 192.168.12.4, and the Default Gateway is
    192.168.12.1.

![Verify VM Network Configuration](images/27-verify-vm-network-configuration.png)

ipconfig shows the private IP held by the NIC. It doesn’t show the
public IP, because Azure translates the public address outside the VM.

7.  In the portal, open Divine-VM and click Networking. Click the
    network interface listed there (its name starts with divine-vm),
    then IP configurations. Confirm that the private IP matches the one
    in ipconfig.

![Verify Private IP in Azure](images/28-verify-private-ip-in-azure.png)

------------------------------------------------------------------------

## Part 7: Change the Private IP to Static

A dynamic address can change. A static one stays the same.

1.  Open Divine-VM, click Networking, and click the network interface
    listed there.

2.  Click IP configurations, then ipconfig1.

3.  Change the private IP Assignment from Dynamic to Static, keep the
    address shown, and click Save.

![Configure Static Private IP](images/29-configure-static-private-ip.png)

------------------------------------------------------------------------

## Part 8: Test How NSG Rules and Priority Work

Lower priority numbers are processed first, and once traffic matches a
rule, no more rules are checked. Close the RDP window before each
connection test.

1.  Open Divine-NSG, click Inbound security rules, select Allow-RDP, and
    click Delete.

![Review NSG Inbound Rules](images/30-review-nsg-inbound-rules.png)

2.  Open the RDP file and try to connect. The connection fails, because
    the default rule DenyAllInBound blocks everything else.

![Test RDP Connection Failure](images/31-test-rdp-connection-failure.png)

3.  Add an inbound rule:

| Setting             | Value                                               |
|:--------------------|:----------------------------------------------------|
| Source              | IP Addresses                                        |
| Source IP addresses | Your own public IP address (search “what is my IP”) |
| Destination         | Any                                                 |
| Service             | RDP                                                 |
| Action              | Allow                                               |
| Priority            | 200                                                 |
| Name                | Allow-RDP-MyIP                                      |

![Verify Allow RDP My IP Rule](images/32-verify-allow-rdp-myip-rule.png)

4.  Connect again. It succeeds.

![Verify RDP Access](images/33-verify-rdp-access.png)

5.  Close the RDP window. Add another inbound rule:

| Setting     | Value       |
|:------------|:------------|
| Source      | Any         |
| Destination | Any         |
| Service     | RDP         |
| Action      | Deny        |
| Priority    | 100         |
| Name        | DenyAll-RDP |

![Configure Deny RDP Rule](images/34-configure-deny-rdp-rule.png)

6.  Try to connect. It fails, because the deny rule is checked first.

![Test RDP Deny Rule](images/35-test-rdp-deny-rule.png)

7.  Open DenyAll-RDP, change its Priority to 210, and save.

![Adjust Deny Rule Priority](images/36-adjust-deny-rule-priority.png)

8.  In the rules list, Allow-RDP-MyIP (200) now sits above DenyAll-RDP
    (210). Connect again. It succeeds.

![Verify RDP Access After Priority Change](images/37-verify-rdp-access-after-priority-change.png)

| Rules in place                          | Result   |
|:----------------------------------------|:---------|
| Allow-RDP (100)                         | Connects |
| No RDP rule                             | Fails    |
| Allow-RDP-MyIP (200)                    | Connects |
| DenyAll-RDP (100), above the allow rule | Fails    |
| DenyAll-RDP (210), below the allow rule | Connects |

------------------------------------------------------------------------

## Part 9: Apply an NSG to the Subnet

An NSG can be applied to a subnet as well as to a NIC. Inbound traffic
passes the subnet’s NSG first, then the NIC’s NSG, and both must allow
it.

1.  Create a second NSG named Divine-NSG-subnet in East US. Don’t add
    any rules.

![Create Subnet-Level NSG](images/38-create-subnet-level-nsg.png)

2.  Open Divine-NSG-subnet. Under Settings, click Subnets, then +
    Associate.

3.  Select the virtual network Divine-VNET and the subnet
    Divine-subnet-1, then click OK.

![Associate NSG with Subnet](images/39-associate-nsg-with-subnet.png)

4.  Close the RDP window and try to connect. It fails, because the
    traffic is blocked at the subnet before it reaches the NIC.

![Test Subnet NSG Access](images/40-test-subnet-nsg-access.png)

5.  On Divine-NSG-subnet, open Subnets, select Divine-subnet-1, and
    click Dissociate.

6.  Connect again. It succeeds.

![Verify RDP Access After Dissociation](images/41-verify-rdp-access-after-dissociation.png)

NSGs can be associated with both a subnet and a network interface. In
this configuration, traffic must be allowed by both NSGs to reach the
VM. This lab demonstrates how NSG rules are evaluated at different
levels.

------------------------------------------------------------------------

## Part 10: Attach Your Own Network Interface

A VM can have more than one NIC, and each NIC has its own IP address.

1.  Open Divine-VM and click Stop. Wait until the status shows Stopped
    (deallocated).

![Stop VM Before Attaching Secondary NIC](images/42-stop-vm-before-attaching-secondary-nic.png)

2.  Click Networking, then Attach network interface.

3.  Select Divine-NIC and click OK.

![Attach Secondary Network Interface](images/43-attach-secondary-network-interface.png)

The VM size must support two NICs, and the new NIC must be in the same
virtual network.

4.  Click Start, wait for the VM to be running, then connect with RDP.

5.  Open Command Prompt and run:

``` cmd
ipconfig
```

6.  You will see two adapters. Ethernet has an address and a default
    gateway. Ethernet 2 has an address in the same range but no default
    gateway.

![Verify Primary and Secondary NICs](images/44-verify-primary-and-secondary-nics.png)

Azure gives a default gateway only to the primary NIC. A secondary NIC
can reach other addresses in its own subnet, and traffic to other
networks leaves through the primary NIC.

------------------------------------------------------------------------

## Part 11: Detach the Network Interface

1.  Close the RDP window. In the portal, open Divine-VM, click Stop, and
    wait for Stopped (deallocated).

2.  Click Networking, then Detach network interface.

3.  Select Divine-NIC and click OK.

![Review Network Interface Detachment](images/45-review-network-interface-detachment.png)

------------------------------------------------------------------------

## Part 12: Review Everything You Created

1.  Open the resource group.

2.  In the Filter for any field box, type Divine to show only your
    resources.

3.  Take a screenshot of the full list before you delete anything.

![Review Created Azure Resources](images/46-review-created-azure-resources.png)

------------------------------------------------------------------------

## Part 13: Delete the Resources

Delete the VM and the other resources created for this lab, keeping only
Divine-VNET. The virtual network itself has no direct charge, but
associated resources and services may incur costs. Do not delete the
resource group. Delete dependent resources in the order below to avoid
errors.

1.  Open Divine-VM, click Delete, type delete to confirm, and click
    Delete.

![Delete Virtual Machine](images/47-delete-virtual-machine.png)

2.  Wait for the VM to be deleted. In the resource group, keep the
    Divine filter.

3.  Select the VM’s OS disk, the network interface the portal created
    (its name starts with divine-vm), and Divine-NIC. Click Delete,
    confirm, and wait for it to finish.

4.  Select Divine-pip and delete it.

5.  Select Divine-NSG and Divine-NSG-subnet and delete them.

6.  Refresh the list and confirm that only Divine-VNET remains.

![Verify Resource Cleanup](images/48-verify-resource-cleanup.png)

If a resource has already been deleted along with the VM, skip it. If
Azure says a resource is “in use”, open it, remove whatever is still
linked to it, and try again.

------------------------------------------------------------------------

## Conclusion

In this lab, I built a virtual network with two subnets, then created a
public IP address, a network security group, and a network interface
before deploying a Windows Server VM using these resources. I connected
to the VM through Remote Desktop, confirmed its private IP address using
ipconfig, and tested how NSG rule priorities and subnet-level NSG
associations control network access.

I also attached a second network interface and verified that only the
primary interface had a default gateway. Finally, I deleted the VM and
the other resources created for the lab while retaining the virtual
network.
