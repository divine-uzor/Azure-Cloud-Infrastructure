# Azure Lab 5: Scaling Virtual Machines Up and Out with VM Resizing and Autoscale

## Introduction

An online shop can have quiet days followed by sudden traffic increases during a sale or at month-end. With a fixed number of servers, the business either pays for machines it does not need or risks slow service when demand increases.

In this lab, I demonstrated two ways to increase Azure compute capacity. First, I resized a single Windows Server virtual machine from 2 to 4 vCPUs to demonstrate vertical scaling and its limits. I then deployed an Azure Virtual Machine Scale Set (VMSS) with Flexible orchestration and configured autoscale rules to add instances when CPU usage increased and remove them when demand fell.

## Business impact

- Capacity can follow demand, reducing the cost of running idle servers.
- A minimum of two instances helps maintain service availability, while a maximum of five places a limit on instance count and cost.
- CPU-based autoscale can respond to traffic increases without an administrator manually adding servers.
- The VMSS instances have no public IP addresses and no public inbound RDP port, reducing direct exposure to the internet.

## Key definitions

- **Vertical scaling (scale up or down):** Changing the size of one VM, for example from 2 to 4 vCPUs. The VM restarts during the change.
- **Horizontal scaling (scale out or in):** Changing the number of VMs. Scaling out adds VMs and scaling in removes them.
- **Virtual Machine Scale Set (VMSS):** A group of VMs managed as one unit, with a load balancer that spreads traffic across them. There is no extra charge for the scale set itself; charges apply to the resources it uses.
- **Flexible orchestration:** The recommended scale set mode for new deployments. The mode is selected when the scale set is created and cannot be changed afterward.
- **Instance:** One VM inside the scale set.
- **Application health monitoring:** An extension that checks from inside each instance whether the VM or its application is responding. Azure uses the result to manage updates and, if enabled, repair unhealthy instances.
- **Metric:** A measurement Azure Monitor collects, such as average CPU percentage.
- **Autoscale rule:** A condition on a metric and an action. For example, if CPU is above 70% for 5 minutes, add one instance.
- **Cooldown:** The wait after a scaling action before another can happen.
- **Minimum, maximum and default count:** The lowest and highest instance counts autoscale may use, and the count used when metrics are not available.
- **Run command:** A portal feature that runs a script inside a VM without remote desktop.
- **Cloud Shell:** A command line that runs in the browser inside the Azure portal. It can be used to run commands inside VMs without opening a remote desktop port.

## Architecture

| Resource | Name | Details | Region |
|---|---|---|---|
| Single VM (vertical scaling) | `Divine-Resize-VM` | Windows Server 2025, `D2nls_v6` resized to `D4nls_v6` | East US |
| Scale set | `Divine-VMSS` | Flexible orchestration, Windows Server 2025, `D2nls_v6`, 2 to 5 instances | East US |
| Load balancer | Created with the scale set | Spreads traffic across the instances | East US |
| Network | `Divine-VNET` | Existing virtual network, `Divine-Subnet-1` | East US |

All resources are created in the existing resource group.

---

## Task 1: Deploy a single virtual machine

1. In the Azure portal, search for **Virtual machines** and select **Create** > **Azure virtual machine**.
2. Select your existing resource group, then enter the name `Divine-Resize-VM` and the region **East US**.
3. For the image, select **Windows Server 2025 Datacenter - x64 Gen2**.
4. For the size, select `D2nls_v6`.
5. Set an administrator username and password.
6. For public inbound ports, select **None**.
7. On the **Networking** tab, select `Divine-VNET` and `Divine-Subnet-1`, and set **Public IP** to **None**.
8. Select **Review + create**, then **Create**.
9. When the deployment is complete, select **Go to resource**.

   ![Source virtual machine deployment completed](images/01.png)

## Task 2: Scale the VM up (vertical scaling)

1. In the Azure portal, open **Cloud Shell** (the `>_` icon at the top) and select **Bash**.
2. Run the command below, which stores the resource group name so the next commands are shorter. Replace the placeholder with your resource group name.

   ```bash
   RG="<your-resource-group>"
   ```

3. Run the command below, which runs a PowerShell command inside the VM to count its logical processors.

   ```bash
   az vm run-command invoke --resource-group $RG --name Divine-Resize-VM --command-id RunPowerShellScript --scripts "(Get-CimInstance Win32_ComputerSystem).NumberOfLogicalProcessors" --query "value[0].message" -o tsv
   ```

4. Note the output (`2`).

   ![Cloud Shell reports two logical processors before resizing](images/02.png)

5. Open `Divine-Resize-VM`, go to **Availability + scale** > **Size**, select `D4nls_v6`, and select **Resize**. The VM restarts during the resize.

   ![Select the D4nls_v6 VM size and resize the virtual machine](images/03.png)

6. When the **Overview** page shows the size `D4nls_v6` and the status **Running**, wait about two minutes for the VM agent to reconnect.
7. In Cloud Shell, run the command from step 3 again.
8. Note the output (`4`).

   ![Cloud Shell reports four logical processors after resizing](images/04.png)

9. Open the **Overview** page and note the updated size, **Standard D4nls v6 (4 vCPUs, 8 GiB memory)**.

   ![Verify the updated VM size on the Overview page](images/05.png)

## Task 3: Create a scale set with 2 instances

1. Search for **Virtual Machine Scale Sets** and select **Create**.

   ![Open Virtual Machine Scale Sets and select Create](images/06.png)

2. On the **Basics** tab, select your existing resource group, then enter the scale set name `Divine-VMSS` and the region **East US**.
3. Under **Orchestration**, select **Flexible**.
4. Under **Scaling**, set the scaling mode to **Manually update the capacity** and the initial instance count to `2`.

   ![Configure Flexible orchestration, manual capacity and two initial instances](images/07.png)

5. For the image, select **Windows Server 2025 Datacenter - x64 Gen2**, and for the size select `D2nls_v6`.

   ![Select the Windows Server image and D2nls_v6 size](images/08.png)

6. Set an administrator username and password.
7. Leave the **Disks** tab at its defaults.
8. On the **Networking** tab, select `Divine-VNET`, and select `Divine-Subnet-1` for the network interface subnet. Set public inbound ports to **None** and disable the public IP address.

   ![Configure the VMSS virtual network and subnet with no public IP address](images/09.png)

9. Under **Load balancing**, select **Azure load balancer** and create a new one with the default settings.

   ![Select Azure Load Balancer and create a new load balancer](images/10.png)

10. On the **Health** tab, select **Enable application health monitoring**, select **Configure**, set the protocol to **TCP** and the port to `3389`, and leave automatic instance repairs off. The Windows Server image uses Azure-orchestrated patching, which requires a health check, and port 3389 is the service every instance already runs.
11. Select **Review + create**, then **Create**.
12. When the deployment is complete, select **Go to resource**.

   ![VMSS deployment completed](images/11.png)

13. Open **Instances** and confirm two instances are **Running**.

   ![Verify that the VM scale set has two running instances](images/12.png)

## Task 4: Scale out manually to 5 instances (horizontal scaling)

1. Open `Divine-VMSS` and select **Scaling**.
2. With **Manual scale** selected, change the instance count to `5`.
3. Select **Save**.

   ![Set the manual VMSS instance count to five and save](images/13.png)

4. Open **Instances** and refresh until all five show **Running**.

   ![Verify that all five VMSS instances are running](images/14.png)

## Task 5: Configure autoscale rules

1. On the **Scaling** page of `Divine-VMSS`, select **Custom autoscale**.
2. Set the scale mode to **Scale based on a metric**.
3. Select **Add a rule** and configure the scale-out rule:

   | Setting | Value |
   |---|---|
   | Metric | Percentage CPU |
   | Time grain statistic | Average |
   | Operator | Greater than |
   | Threshold | 70 |
   | Duration | 5 minutes |
   | Operation | Increase count by |
   | Instance count | 1 |
   | Cooldown | 5 minutes |

   Select **Add**.

4. Select **Add a rule** again and configure the scale-in rule:

   | Setting | Value |
   |---|---|
   | Metric | Percentage CPU |
   | Time grain statistic | Average |
   | Operator | Less than |
   | Threshold | 30 |
   | Duration | 5 minutes |
   | Operation | Decrease count by |
   | Instance count | 1 |
   | Cooldown | 5 minutes |

   Select **Add**.

5. Under **Instance limits**, set the minimum to `2`, the maximum to `5` and the default to `2`.
6. Select **Save**.

   ![Verify the CPU autoscale rules and instance limits](images/15.png)

## Task 6: Watch the scale set scale in automatically

The five instances are idle, so average CPU is below 30% and the scale-in rule applies. Azure removes one instance at a time, waiting out the cooldown between each.

1. Open **Instances** and refresh every few minutes. One instance at a time moves to **Deleting** and disappears.

   ![Verify that the VMSS has scaled in to its two-instance minimum](images/16.png)

2. On the **Scaling** page, select **Run history**. Scroll to the chart and the list of autoscale events. The chart shows the instance count over time, and the list shows each scale-in action.

   ![Review the autoscale run history and scale-in events](images/17.png)

3. Wait until the instance count reaches `2`, the minimum, and stops falling.

## Task 7: Trigger a scale-out with a CPU load

1. On the **Instances** page, open the first instance, then go to **Operations** > **Run command** > **RunPowerShellScript**.
2. Paste the script below, which keeps the VM's processors busy for 15 minutes, and select **Run**.

   ```powershell
   $end = (Get-Date).AddMinutes(15)

   1..2 | ForEach-Object { Start-Job -ScriptBlock { param($e) while ((Get-Date) -lt $e) { $x = 1 } } -ArgumentList $end } | Wait-Job | Out-Null
   ```

3. Repeat steps 1 and 2 on the second instance.
4. On the **Scaling** page, open **Run history** and watch the chart and events list. Autoscale adds instances one at a time as CPU stays high.

   ![Review the autoscale run history after triggering CPU load](images/18.png)

5. Open **Instances** and refresh. After a few minutes, an additional instance appears, and more follow one at a time as the cooldown allows.
6. When the 15 minutes end, watch CPU fall and the scale-in rule remove the extra instances until the count returns to `2`.

   ![Review the scale-out and subsequent scale-in events](images/19.png)

   ![Verify that the VMSS has returned to two running instances](images/20.png)

## Task 8: Results and business impact

| What I observed | What it means for the business |
|---|---|
| Resizing the single VM from 2 to 4 processors required a restart. | Scaling up works for a single server, but it causes a brief interruption and has a size limit. |
| I scaled the set from 2 to 5 instances by hand without disturbing the running ones. | Planned busy periods can be prepared for with no downtime. |
| With no load, autoscale reduced the set to the minimum of 2. | The business stops paying for idle servers while keeping a safe minimum. |
| Under CPU load, autoscale added instances automatically, taking the set from 2 to 4. | Traffic spikes are handled without anyone being on call. |
| The count stayed between the minimum of 2 and the maximum of 5. | Availability has a floor and cost has a ceiling. |
| The instances had no public IP or open remote desktop port. | The setup avoids exposing servers to the internet. |

## Key takeaways

- Scale up for a single server that cannot be split, and scale out for stateless applications that run on many copies.
- A scale-in deletes the instance, so keep important data off the instances, on a database or other durable storage.
- Autoscale reacts with a delay because it averages metrics over a time window and then waits out the cooldown.
- Always set a maximum, so a traffic surge or a mistake cannot create an unlimited bill.
- For predictable peaks, such as a monthly sale, add a schedule-based rule so capacity is ready before demand arrives.

---

**Prepared by Divine Uzor**
