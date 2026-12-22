# Azure Lab 3: Connecting Two Azure Virtual Networks with VNet Peering and Testing Temporary Disk Data Loss

## Introduction

In Parts 1 and 2 of this series, I built virtual machines in Azure. In this lab, I address two problems a growing company can run into.

**Business scenario:** The company is building two Azure networks: an application network (`Divine-VNET`) that will host application servers, and a headquarters network (`Divine-HQ-VNET`) for HQ systems. Azure virtual networks are isolated from each other by default, but HQ systems need private access to the application servers.

**Problem 1: Private connectivity.** A VPN gateway can connect the two networks, but it is billed for the time it runs and takes longer to set up. Routing over the public internet adds exposure. VNet peering joins the networks over Microsoft's private backbone, without a gateway or public internet.

**Problem 2: Hidden data loss when cutting costs.** Teams deallocate VMs to stop paying for compute. Files saved on a VM's temporary disk are erased when the VM is deallocated. I prove this in a controlled test and show where business data should be stored instead.

### Business impact

- Private, low-latency connectivity between two networks without a VPN gateway to pay for or manage.
- Non-overlapping address planning, allowing the company to add networks without rebuilding the design.
- Protection against losing business files when VMs are deallocated to save money.
- A secure setup: Windows Firewall stays enabled, and remote access is restricted to one IP address.

## Key definitions

- **Virtual network (VNet):** A private network in Azure where resources such as virtual machines communicate securely.
- **Subnet:** A smaller section of a VNet. Azure reserves five IP addresses in every subnet.
- **CIDR notation:** A way of writing an address range, for example `172.16.12.0/24`.
- **VNet peering:** Connects two VNets so resources communicate over private IP addresses on Microsoft's backbone network. Each VNet has its own peering link, and peering is not transitive. For example, A↔B and B↔C do not automatically provide connectivity between A and C.
- **Regional vs. global peering:** Regional peering connects VNets in the same region, while global peering connects VNets in different regions. This lab uses regional peering in Central US.
- **Temporary disk:** Local storage on the physical host that comes with certain VM sizes, identified by a `d` in the size name. It is not durable storage.
- **Managed data disk:** Durable Azure storage that remains attached to the VM when it is deallocated.
- **Deallocate:** The VM stops and Azure releases its compute resources, so compute billing stops. Storage resources can continue to incur charges.

## Architecture

| Resource | Name | Address space / size | Region |
|---|---|---|---|
| Application network | `Divine-VNET` (`Divine-subnet-1`) | `192.168.12.0/24` | Central US |
| HQ network | `Divine-HQ-VNET` (`HQ-Subnet`) | `172.16.12.0/24` (subnet `172.16.12.0/26`) | Central US |
| VM with a temporary disk | `Divine-HQ-VM` | `D2lds_v6` | Central US |
| VM without a temporary disk | `Divine-VM` | `D2ls_v6` | Central US |

All resources are created in the existing resource group. The two VNet address spaces do not overlap, which is required for this peering design.

---

## Task 1: Create the two virtual networks

### Create the HQ virtual network

1. In the Azure portal, search for **Virtual networks** and select **Create**.
2. On the **Basics** tab, select your subscription and your existing resource group.
3. Enter the name `Divine-HQ-VNET` and select the region **Central US**.

   ![Enter the HQ virtual network name and region](images/01.png)

4. Go to the **IP addresses** tab and set the address space to `172.16.12.0/24`.
5. Edit the default subnet: set the name to `HQ-Subnet` and the range to `172.16.12.0/26`.
6. Select **Review + create**, then **Create**.

   ![Configure the HQ VNet address space and subnet](images/02.png)

7. When validation passes, select **Create**.
8. When the deployment is complete, click **Go to resource**.

   ![HQ virtual network deployment completed](images/03.png)

### Create the second virtual network

1. Repeat steps 1 and 2 above.
2. Enter the name `Divine-VNET` and select the region **Central US**.

   ![Enter the application virtual network name and region](images/04.png)

3. Go to the **IP addresses** tab and set the address space to `192.168.12.0/24`.
4. Edit the default subnet: set the name to `Divine-subnet-1` and the range to `192.168.12.0/26`.
5. Select **Review + create**, then **Create**.
6. When you see **Validation passed**, select **Create**.
7. When the deployment is complete, click **Go to resource**.

   ![Configure the application VNet address space and subnet](images/05.png)

   ![Application virtual network deployment completed](images/06.png)

## Task 2: Deploy the two virtual machines

### Create Divine-HQ-VM (with a temporary disk)

1. Search for **Virtual machines** and select **Create** > **Azure virtual machine**.
2. Select your existing resource group, then enter the name `Divine-HQ-VM` and the region **Central US**.
3. For the image, select **Windows Server 2025 Datacenter - x64 Gen2**.

   ![Configure Divine-HQ-VM with the Windows Server image](images/07.png)

4. For the size, select `D2lds_v6`. The `d` in the name means it includes local temporary storage.
5. Set an administrator username and password.
6. For inbound ports, select **RDP (3389)**.

   ![Select the VM size and configure administrator credentials and RDP](images/08.png)

7. On the **Networking** tab, select `Divine-HQ-VNET` and `HQ-Subnet`.
8. Select **Review + create**, then **Create**.

   ![Configure Divine-HQ-VM networking](images/09.png)

   ![Divine-HQ-VM deployment completed](images/10.png)

### Create Divine-VM (without a temporary disk)

1. Create another VM in the same resource group named `Divine-VM` in **Central US**, with the same Windows Server image.

   ![Configure Divine-VM with the Windows Server image](images/11.png)

2. For the size, select `D2ls_v6`. It has no `d` in its name, so it has no temporary storage.
3. Set an administrator username and password, and select **RDP (3389)** as the inbound port.

   ![Select the VM size and configure administrator credentials and RDP](images/12.png)

4. On the **Networking** tab, select `Divine-VNET` and `Divine-subnet-1`.
5. Select **Review + create**, then **Create**.

   ![Configure Divine-VM networking](images/13.png)

   ![Divine-VM deployment completed](images/14.png)

## Task 3: Restrict remote access to my own IP address

1. Open `Divine-HQ-VM`, go to **Networking** > **Network settings**, and open the RDP inbound rule.
2. Change **Source** to **My IP Addresses**.
3. Select **Save**.

   ![Restrict the Divine-HQ-VM RDP rule to my IP address](images/15.png)

4. Repeat the same change on `Divine-VM`.

   ![Restrict the Divine-VM RDP rule to my IP address](images/16.png)

## Task 4: Connect to both VMs and record their private IP addresses

1. Open `Divine-HQ-VM`, select **Connect** > **RDP**, then download the RDP file.
2. Open the file and sign in with the administrator credentials.
3. Open Command Prompt and run the command below, which shows the VM's private IP address:

   ```cmd
   ipconfig /all
   ```

   ![Check the private IP address of Divine-HQ-VM](images/17.png)

4. Repeat steps 1 to 3 for `Divine-VM`.

   ![Check the private IP address of Divine-VM](images/18.png)

5. Write down both private IPs. The private IP of `Divine-HQ-VM` is `172.16.12.4`, and the private IP of `Divine-VM` is `192.168.12.4`. They are used in the next tasks.

## Task 5: Allow ping with a scoped firewall rule (firewall stays on)

Windows Firewall blocks ping by default. Instead of turning the firewall off, I add one rule that allows only ping requests from the other VM's IP address.

1. On `Divine-HQ-VM`, open PowerShell as Administrator.
2. Run the command below, which allows incoming ping only from `Divine-VM`.

   ```powershell
   New-NetFirewallRule -DisplayName "Allow ICMPv4 Echo from Divine-VM" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow -RemoteAddress 192.168.12.4
   ```

   ![Create the scoped ICMPv4 firewall rule on Divine-HQ-VM](images/19.png)

3. On `Divine-VM`, open PowerShell as Administrator and run the command below, which allows incoming ping only from `Divine-HQ-VM`.

   ```powershell
   New-NetFirewallRule -DisplayName "Allow ICMPv4 Echo from Divine-HQ-VM" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow -RemoteAddress 172.16.12.4
   ```

   ![Create the scoped ICMPv4 firewall rule on Divine-VM](images/20.png)

4. On each VM, run the command below to confirm the rule exists and that the firewall is still on.

   ```powershell
   Get-NetFirewallProfile | Select-Object Name, Enabled
   ```

   ![Confirm that the Windows Firewall profiles remain enabled](images/21.png)

## Task 6: Prove the two networks are isolated before peering

Both firewall rules are in place, so a failure here is caused by network isolation and not by the firewall.

1. On `Divine-HQ-VM`, open Command Prompt and run the command below, which tests connectivity to `Divine-VM`.

   ```cmd
   ping 192.168.12.4
   ```

   ![Ping fails before VNet peering is configured](images/22.png)

2. In PowerShell, run the command below, which tests whether the RDP port on `Divine-VM` is reachable.

   ```powershell
   Test-NetConnection -ComputerName 192.168.12.4 -Port 3389
   ```

   **Result:** The ping times out and `TcpTestSucceeded` is `False`.

   ![Test-NetConnection confirms that the RDP port is unreachable before peering](images/23.png)

## Task 7: Create the VNet peering (both directions)

1. Open `Divine-HQ-VNET`, select **Peerings**, and then **Add**.
2. Under **Remote virtual network summary**, enter the peering link name `Divine-to-HQ`. This is the name of the link created on `Divine-VNET`.
3. Leave **Peering type** as **Virtual network**.
4. Leave **I know my resource ID** unticked, and keep your subscription selected.
5. For **Virtual network**, select `Divine-VNET`.
6. Leave **Enable IPv6 only peering** unticked.

   ![Configure the remote virtual network and peering summary](images/24.png)

7. Under **Remote virtual network peering settings**, keep **Allow the peered virtual network to access 'Divine-HQ-VNET'** ticked and leave the other three options unticked.

   ![Configure remote virtual network peering access settings](images/25.png)

8. Scroll down and enter the **Local peering link name** `HQ-to-Divine`. This is the name of the link created on `Divine-HQ-VNET`.
9. Under **Local virtual network peering settings**, keep **Allow 'Divine-HQ-VNET' to access the peered virtual network** ticked and leave the other options unticked.
10. Select **Add**.

   ![Enter the local peering link name and configure local access settings](images/26.png)

11. When the **Peerings** page refreshes, wait until `HQ-to-Divine` shows **Connected** and **Fully Synchronized**.


   ![Confirm the HQ-to-Divine peering is connected](images/27.png)

12. Open `Divine-VNET` > **Peerings** and confirm that `Divine-to-HQ` also shows **Connected**.

   ![Confirm the Divine-to-HQ peering is connected](images/28.png)

## Task 8: Prove the networks now communicate privately

1. On `Divine-HQ-VM`, run the command below, which tests connectivity to `Divine-VM`.

   ```cmd
   ping 192.168.12.4
   ```

   ![Verify successful ping from Divine-HQ-VM to Divine-VM](images/29.png)

2. Run the command below, which tests the RDP port on `Divine-VM`.

   ```powershell
   Test-NetConnection -ComputerName 192.168.12.4 -Port 3389
   ```

   ![Verify that the RDP port is reachable over the peered VNets](images/30.png)

3. On `Divine-VM`, run the command below, which tests connectivity in the other direction.

   ```cmd
   ping 172.16.12.4
   ```

   ![Verify successful ping from Divine-VM to Divine-HQ-VM](images/31.png)

## Task 9: Prepare the temporary disk and a managed data disk for the data loss test

### Part A: Check that Divine-VM has no temporary disk

1. On `Divine-VM`, open **Disk Management** by right-clicking the Start button.
2. Confirm that only the OS disk is listed.

   ![Confirm that Divine-VM has no temporary disk](images/32.png)

### Part B: Initialize the temporary disk on Divine-HQ-VM

1. On `Divine-HQ-VM`, open **Disk Management**.
2. A 110 GiB disk appears as **Not Initialized**.
3. Right-click it, select **Initialize Disk**, and choose **GPT**.

   ![Identify and initialize the 110 GiB temporary disk](images/33.png)

4. Right-click the unallocated space and select **New Simple Volume**.
5. Assign the drive letter `T`, format it as NTFS, and name it `TempData`.

   ![Create and format the TempData volume on drive T](images/34.png)

### Part C: Attach a managed data disk

1. In the portal, open `Divine-HQ-VM` and select **Disks** > **Create and attach a new disk**.
2. Name it `Divine-HQ-DataDisk`, choose the smallest standard SSD size, and select **Apply**.

   ![Create and attach the managed data disk to Divine-HQ-VM](images/35.png)

3. On `Divine-HQ-VM`, open **Disk Management** and initialize the new disk (GPT).

   ![Initialize the newly attached managed data disk](images/36.png)

4. Create a **New Simple Volume** with the drive letter `P`, format it as NTFS, and use the label `PersistentData`.

   ![Create and format the PersistentData volume on drive P](images/37.png)

   ![Confirm that both the TempData and PersistentData volumes are available](images/38.png)

### Part D: Create the test files

1. On `Divine-HQ-VM`, open PowerShell and run the commands below, which create one test file on each disk.

   ```powershell
   Set-Content -Path T:\temp-disk-test.txt -Value "Test file on the TEMP disk"
   Set-Content -Path P:\data-disk-test.txt -Value "Test file on the DATA disk"
   ```

2. Run the command below to confirm both files exist.

   ```powershell
   Get-ChildItem T:\, P:\
   ```

   ![Create the test files and confirm that both are present before the reboot](images/39.png)

## Task 10: Reboot test (nothing should be lost)

1. In the portal, open `Divine-HQ-VM` and select **Restart**.

   ![Restart Divine-HQ-VM from the Azure portal](images/40.png)

2. Wait for the VM to restart, then reconnect with RDP.
3. Run the command below, which checks whether both files survived.

   ```powershell
   Get-ChildItem T:\, P:\
   ```

   ![Confirm that both test files remain after the reboot](images/41.png)

**Result:** Both files are still present because a reboot does not move the VM or replace its temporary disk.

## Task 11: Deallocate test (the temporary disk data is lost)

1. In the portal, open `Divine-HQ-VM` and select **Stop**.
2. Wait until the status shows **Stopped (deallocated)**.
3. Select **Start**, wait for **Running**, then reconnect with RDP.
4. Open **Disk Management** on `Divine-HQ-VM`. The temporary disk is back as **Not Initialized**, with no volume.

   ![Stop Divine-HQ-VM and deallocate it](images/42.png)

5. Run the command below to check the managed data disk.

   ```powershell
   Get-ChildItem P:\
   ```

   ![Confirm that the managed data disk file remains after deallocation](images/43.png)

6. Re-initialize the temporary disk (GPT, New Simple Volume, drive letter `T`, NTFS, label `TempData`).

   ![Re-initialize and format the temporary disk after deallocation](images/44.png)

7. Run the command below to check the temporary disk contents.

   ```powershell
   Get-ChildItem T:\
   ```

   ![Confirm that the temporary disk is empty after deallocation](images/45.png)

**Result:** The managed data disk still holds `data-disk-test.txt`, while the temporary disk is empty and `temp-disk-test.txt` is gone.

## Task 12: Results and business impact

| What I observed | What it means for the business |
|---|---|
| Before peering, HQ and the application network could not reach each other even with the firewall rules in place. | Separate networks are isolated by default, so connectivity must be designed on purpose. |
| After peering, both VMs communicated over private IP addresses. | Teams can share systems privately without a VPN gateway or public internet exposure. |
| Peering carries data-transfer charges in both directions. | Costs scale with the amount of traffic moved, so current Azure pricing should be checked before sizing a design. |
| A reboot kept the temporary disk files. | Routine restarts and patching are safe. |
| Deallocating erased the temporary disk files but not the managed data disk. | Cost-saving shutdowns are safe only when business data is stored on durable disks. |
| The firewall stayed on, with one narrow rule, and RDP was limited to one IP. | The connectivity requirement was met without weakening security. |

### Key takeaways

- Use VNet peering for private network-to-network connectivity, and plan non-overlapping address ranges first.
- Treat the temporary disk as scratch space for caches and temporary files only. Never store business data there.
- Keep important data on managed data disks, and back it up.
- Never disable the firewall to make a test work. Write the narrowest rule that does the job.
- In production, remote access is usually provided through Azure Bastion or just-in-time VM access instead of an open RDP port.

## Task 13: Clean up the resources

Every resource here was created in a resource group that contains my earlier work, so I delete only what this lab created and not the resource group.

1. Open the resource group, select all resources created for this lab, and delete them. Do not delete the resource group or resources belonging to earlier labs.

   ![Select and delete the resources created for Azure Lab 3](images/46.png)


