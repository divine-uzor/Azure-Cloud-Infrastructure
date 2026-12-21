# Azure Lab 2: Deploying Windows and Linux Virtual Machines Across Subnets

## Introduction

In this lab, I deployed two virtual machines (VMs) in Azure: a Windows Server VM and a Linux VM. I placed them in different availability zones and different subnets of the virtual network I built earlier. I connected to both, installed a web server on the Windows VM, opened port 80 so the page could be reached from the internet, and changed the page title to my name. At the end, I stopped and deleted the VMs to avoid unnecessary cost.

## Key terms

- **Region:** The geographic area where your resources run. This lab uses East US.
- **Availability zone:** A physically separate datacenter inside a region, with its own power, cooling, and networking.
- **Virtual machine (VM):** A computer that runs in Azure.
- **Web server:** Software that answers a browser's request with a web page. This lab uses IIS, the web server built into Windows Server.

## Why two VMs can cost different amounts

| Factor | What it means |
|---|---|
| VM size | More vCPUs and memory cost more. |
| Family and Series | D-series is general purpose, E-series is memory optimized, F-series is compute optimized, and L-series is storage optimized. A memory optimized VM costs more than a general purpose VM of a similar size. |
| Disk size and type | A bigger or faster disk costs more. The "s" in a size name such as `Standard_D2s_v5` means it supports premium disks. |
| Operating System | Windows VMs include a Windows license, so they usually cost more than Linux VMs. |
| Region | Prices vary from region to region. |

**Cost reminder:** You pay for a VM only while it is allocated. Stopping a VM from the portal deallocates it, which stops the compute charge, but disks and public IP addresses can still be billed. This lab ends by deleting everything except the virtual network, which is free.

## What I will create

| Resource | Windows VM | Linux VM |
|---|---|---|
| Name | `Divine-WinVM` | `Divine-LinuxVM` |
| Image | Windows Server 2025 Datacenter | Ubuntu Server |
| Availability zone | Zone 1 | Zone 2 |
| Subnet | `Divine-subnet-1` | `Divine-subnet-2` |
| Public IP | `Divine-WinVM-pip` | `Divine-LinuxVM-pip` |
| Sign-in method | Remote Desktop (RDP), port 3389 | SSH, port 22 |

**Already in place:** The resource group and the virtual network `Divine-VNET` (`192.168.12.0/24`) with its two subnets. The disk, network interface, public IP, and security group for each VM are created in the VM wizard.

---

## Part 1: Create the Windows VM

1. Sign in to the Azure portal at [portal.azure.com](https://portal.azure.com).
2. In the search bar, type **Virtual machine** and select **Virtual machine** under Marketplace.

   ![Search for Virtual machine in the Azure portal](images/01.png)

3. On the **Basics** tab, choose your Subscription and the resource group.
4. Enter the virtual machine name `Divine-WinVM` and select **East US** as the Region.
5. For **Availability options**, select **Availability zone**.

   ![Enter the Windows VM name, region, and availability option](images/02.png)

6. Select **Zone 1** under availability zone.
7. For the Image, select **Windows Server 2025 Datacenter** and set the VM architecture to **x64**.

   ![Select Zone 1, Windows Server 2025 Datacenter, and x64 architecture](images/03.png)

8. Under **Size**, click **See all sizes** and choose a small D-series size with 2 vCPUs. Note the estimated monthly cost shown.
9. Enter the username `divineadmin`, then enter and confirm a password.

   ![Choose the Windows VM size and enter administrator credentials](images/04.png)

10. Under **Inbound port rules**, select **Allow selected ports** and choose **RDP (3389)**.

    ![Allow selected inbound RDP traffic on port 3389](images/05.png)

11. Click **Next: Disks**. Set the OS disk type to **Premium SSD** and leave the other settings at their defaults.

    ![Set the Windows VM OS disk type to Premium SSD](images/06.png)

12. Under **Networking**, set the following:

    | Setting | Value |
    |---|---|
    | Virtual network | `Divine-VNET` |
    | Subnet | `Divine-subnet-1` |
    | Public IP | Create new, named `Divine-WinVM-pip` |

    ![Select Divine-VNET, Divine-subnet-1, and the Windows VM public IP](images/07.png)

13. Set the NIC network security group to **Basic**. Under **Public inbound ports**, select **Allow selected ports** and choose **RDP (3389)**.

    ![Configure the Windows VM NIC security group and allow RDP](images/08.png)

14. Click **Review + create**. When you see **Validation passed**, click **Create**.

    ![Review the Windows VM configuration and create the VM](images/09.png)

15. When the deployment is complete, click **Go to resource**.

    ![Windows VM deployment completed](images/10.png)

## Part 2: Create the Linux VM

1. Click **Virtual machines** in the search bar, then **+ Create**, then **Azure virtual machine**.
2. On the **Basics** tab, choose your Subscription and the resource group.
3. Enter the virtual machine name `Divine-LinuxVM` and select **East US** as the Region.
4. For **Availability options**, select **Availability zone**, then select **Zone 2** only.

   ![Enter the Linux VM name, region, and select Availability Zone 2](images/11.png)

5. For the Image, select **Ubuntu Server** (the LTS version offered) and set the VM architecture to **x64**.

   ![Select the Ubuntu Server image and x64 architecture](images/12.png)

6. Under **Size**, choose the same D-series size you used for the Windows VM. Note the estimated monthly cost and compare it with the Windows VM.
7. For **Authentication type**, select **Password**. Enter the username `divineadmin`, then enter and confirm a password.

   ![Choose the Linux VM size and configure password authentication](images/13.png)

8. Under **Inbound port rules**, select **Allow selected ports** and choose **SSH (22)**.

   ![Allow selected inbound SSH traffic on port 22](images/14.png)

9. Click **Next: Disks**. Set the OS disk type to **Premium SSD**.

   ![Set the Linux VM OS disk type to Premium SSD](images/15.png)

10. Under **Networking**, set the following:

    | Setting | Value |
    |---|---|
    | Virtual network | `Divine-VNET` |
    | Subnet | `Divine-subnet-2` |
    | Public IP | Create new, named `Divine-LinuxVM-pip` |

    ![Select Divine-VNET, Divine-subnet-2, and the Linux VM public IP](images/16.png)

11. Set the NIC network security group to **Basic**. Under **Public inbound ports**, select **Allow selected ports** and choose **SSH (22)**.

    ![Configure the Linux VM NIC security group and allow SSH](images/17.png)

12. Tick **Delete public IP and NIC when VM is deleted**, if the option is shown.
13. Click **Review + create**. When you see **Validation passed**, click **Create**.

    ![Review the Linux VM configuration and create the VM](images/18.png)

14. When the deployment is complete, click **Go to resource**.

    ![Linux VM deployment completed](images/19.png)

## Part 3: Check Both VMs

1. In the search bar, open **Virtual machines** and confirm both VMs are Running.

   ![Confirm that both virtual machines are running](images/20.png)

2. Open `Divine-WinVM`, click **Networking**, and confirm the network interface is in `Divine-subnet-1` with its public IP.

   ![Check the Windows VM network interface, subnet, and public IP](images/21.png)

3. Open `Divine-LinuxVM`, click **Networking**, and confirm the network interface is in `Divine-subnet-2` with its public IP.

   ![Check the Linux VM network interface, subnet, and public IP](images/22.png)

## Part 4: Connect to the Windows VM

1. Open `Divine-WinVM`, click **Connect**, choose **RDP**, and download the RDP file.

   ![Open the Windows VM RDP connection settings](images/23.png)

2. Open the downloaded file and click **Connect**.
3. Enter the username `divineadmin` and your password, then click **OK**. Accept the certificate prompt if you see one.
4. Wait for the desktop. Server Manager opens automatically.

   ![Windows Server desktop after connecting through RDP](images/24.png)

5. Open Command Prompt and run:

   ```cmd
   ipconfig
   ```

6. Confirm the IPv4 Address is in the range `192.168.12.0/26`.

   ![Check the Windows VM IPv4 address using ipconfig](images/25.png)

## Part 5: Install the IIS Web Server

1. In Server Manager, click **Manage**, then **Add Roles and Features**.
2. Click **Next** until you reach **Server Roles**.
3. Tick **Web Server (IIS)**, click **Add Features** when asked, then click **Next** through the remaining pages.

   ![Select the Web Server (IIS) server role](images/26.png)

4. On the confirmation page, click **Install**.

   ![Confirm the IIS role installation](images/27.png)

5. When it succeeds, click **Close**.

   ![Check the IIS installation progress](images/28.png)

6. Open Microsoft Edge inside the VM and go to `http://localhost`. You will see the default IIS page.

   ![View the default IIS page from inside the Windows VM](images/29.png)

## Part 6: Open Port 80

The web server works inside the VM, but the network security group still blocks web traffic from the internet.

1. On your own computer, open a browser and go to `http://` followed by the public IP of `Divine-WinVM` (shown on its Overview page). The page doesn't load.

   ![Verify that the IIS page is not yet reachable from the internet](images/30.png)

2. In the portal, open `Divine-WinVM`, click **Networking**, then **Network settings**.
3. Click **Create port rule**, then **Inbound port rule**.
4. Set the following, then click **Add**:

   | Setting | Value |
   |---|---|
   | Source | Any |
   | Service | HTTP |
   | Destination port ranges | 80 |
   | Protocol | TCP |
   | Action | Allow |
   | Priority | 310 |
   | Name | `Allow-HTTP` |

   ![Create the Allow-HTTP inbound NSG rule](images/31.png)

5. Wait about a minute, then refresh the browser on your own computer. The IIS default page now loads.

   ![Verify that the IIS default page is reachable over HTTP](images/32.png)

## Part 7: Change the Page Title to Your Name

1. In the Windows VM, click **Start**, type **Notepad**, right-click it, and select **Run as administrator**.
2. Click **File**, then **Open**. Go to `C:\inetpub\wwwroot`, set the file type to **All files**, and open `iisstart.htm`.
3. Find the line containing `<title>` and replace the text between `<title>` and `</title>` with your name, for example Divine Uzor.

   ![Edit the IIS start page title in Notepad](images/33.png)

4. Click **File**, then **Save**.
5. Refresh the page in the browser on your own computer. The browser tab now shows your name.

   ![Verify the custom page title in the browser](images/34.png)

## Part 8: Connect to the Linux VM with SSH

1. On your own computer, open PowerShell or Command Prompt.
2. Run the following, replacing the address with the public IP of `Divine-LinuxVM`:

   ```bash
   ssh divineadmin@<public-IP-address>
   ```

3. Type `yes` if asked to continue connecting, then enter your password. The characters won't show as you type.
4. Run these commands:

   ```bash
   hostname
   cat /etc/os-release
   ip addr
   ```

5. Confirm the hostname is `Divine-LinuxVM`, the system is Ubuntu, and the IP address is in the range `192.168.12.64/26`.

   ![Verify the Linux VM hostname, operating system, and IP address](images/35.png)

6. Type `exit` to leave the session.

   ![Exit the SSH session](images/36.png)

## Part 9: Stop the VMs

1. Open `Divine-WinVM` and click **Stop**. Wait until the status shows **Stopped (deallocated)**.

   ![Stop and deallocate the Windows VM](images/37.png)

2. Do the same for `Divine-LinuxVM`.

   ![Stop and deallocate the Linux VM](images/38.png)

**Important:** Stop the VMs from the portal, not by shutting down inside Windows or Linux. Only **Stopped (deallocated)** stops the compute charge.

## Part 10: Review and Delete the Resources

1. Open the resource group. In the **Filter for any field** box, type `Divine`, and delete everything you created except the VNet.

   ![Select the lab resources for deletion while retaining the virtual network](images/39.png)

2. Refresh the list; only `Divine-VNET` should remain.

## Troubleshooting

| Problem | What to check |
|---|---|
| A VM size isn't available | Not every size is offered in every zone. Choose another size, or check the size's availability in that zone. |
| RDP won't connect | Confirm the VM is running, and that the NSG allows RDP (3389). |
| The web page won't load from your own computer | Confirm IIS is installed, the `Allow-HTTP` rule exists, and you're using the VM's public IP. |
| Notepad can't save `iisstart.htm` | Open Notepad as administrator and open the file from there. |
| SSH times out or is refused | Confirm the Linux VM is running, port 22 is allowed, and you're using the Linux VM's public IP. |

## Conclusion

In this lab I deployed a Windows Server VM in availability zone 1 and an Ubuntu Server VM in zone 2, placing them in two different subnets of the same virtual network. I connected to the Windows VM with Remote Desktop and to the Linux VM with SSH. I installed IIS, opened port 80 in the network security group, and changed the page title to my name. I compared why the VMs cost different amounts, stopped them from the portal, and deleted everything except the virtual network. 

