# Azure Lab 4: Creating a Managed Data Disk, Backing It Up with a Snapshot, Restoring It, and Recovering Deleted Business Files

## Introduction

A company stores important business files, such as customer orders and invoices, on a data disk attached to a server. If a file is accidentally deleted or the disk becomes corrupted, the team may be unable to continue working until the data is recovered. Without a recovery copy, the data may be lost permanently.

In this lab, I created a managed data disk on a Windows Server virtual machine, stored sample business files on it, and captured an incremental snapshot. I then created a new managed disk from that snapshot, attached it to a second virtual machine, and verified that the original files were available. Finally, I simulated the accidental deletion of an invoice on the source VM and recovered it from the restored disk. SHA256 hashes were used to verify that the recovered file matched the original.

## Business impact

- Files lost through accidental deletion can be recovered from a known point in time.
- The live disk is not modified during the recovery or testing process.
- A recovery copy can be created while the source VM remains online.
- The recovery process can be repeated when something goes wrong.

## Key definitions

- **Managed disk:** A disk whose storage is managed by Azure.
- **Data disk:** A separate disk attached to a VM to store data apart from the operating system disk.
- **Snapshot:** A read-only, point-in-time copy of a disk. A new disk can be created from it.
- **Incremental snapshot:** A snapshot that stores only the changes since the previous snapshot. The first snapshot is a full copy.
- **Restored disk:** A new, independent disk created from a snapshot. Changes to the original disk do not affect it.
- **Initialize a disk:** Prepare a blank disk for use by writing a partition table. This is needed only for new, empty disks because initializing a disk that already contains data can erase that data.
- **File hash (SHA256):** A fingerprint of a file. Matching hashes show that the files are identical.

## Architecture

| Resource | Name | Details | Region |
|---|---|---|---|
| Source VM | `Divine-Source-VM` | Windows Server 2025, 2 vCPUs | East US |
| Data disk | `Divine-DataDisk` | Standard SSD, 4 GiB | East US |
| Snapshot | `Divine-DataDisk-Snapshot` | Incremental | East US |
| Restored disk | `Divine-RestoredDisk` | Created from the snapshot | East US |
| Second VM | `Divine-Restore-VM` | Windows Server 2025, 2 vCPUs | East US |
| Network | `Divine-VNET` | Existing virtual network | East US |

All resources are created in the existing resource group.

---

## Task 1: Deploy the source virtual machine

1. In the Azure portal, search for **Virtual machines** and select **Create** > **Azure virtual machine**.
2. Select your existing resource group, then enter the name `Divine-Source-VM` and the region **East US**.
3. For the image, select **Windows Server 2025 Datacenter - x64 Gen2**.
4. For the size, select `D2ls_v6`.
5. Set an administrator username and password.
6. For inbound ports, select **RDP (3389)**.
7. On the **Networking** tab, under **Virtual network**, enter the existing `Divine-VNET`, select `Divine-Subnet-1`, and select **OK**.
8. Select **Review + create**, then **Create**.
9. When the deployment is complete, select **Go to resource**.

   ![Source virtual machine deployment completed](images/01.png)

10. Go to **Networking** > **Network settings** and open the RDP inbound rule.
11. Change **Source** to **My IP address** and select **Save**.

   ![Restrict the source VM RDP inbound rule to My IP address](images/02.png)

## Task 2: Attach a managed data disk

1. Open `Divine-Source-VM` and select **Disks** under **Settings**.
2. Under **Data disks**, select **Create and attach a new disk**. Azure automatically creates a new, empty disk.

   ![Create and attach a new data disk to the source VM](images/03.png)

3. In the new disk row, enter the disk name `Divine-DataDisk`.
4. Open the **Storage type** dropdown and select **Standard SSD** (or **Standard SSD LRS**).
5. Click inside the **Size (GiB)** box and change the value to `4`.
6. Select **Apply** at the bottom of the Disks page.

   ![Configure the new data disk name, storage type, and 4 GiB size](images/04.png)

## Task 3: Create a volume on the new disk and add the business files

1. Open `Divine-Source-VM`, select **Connect** > **RDP**, then download the RDP file.

   ![Open the RDP connection settings for the source VM](images/05.png)

2. Open the file and sign in with the administrator credentials.
3. Right-click the **Start** button and open **Disk Management**.
4. Find the new 4 GiB disk (**Disk 1**). It is already online and shows 3.98 GB of unallocated space. If an **Initialize Disk** window appears instead, or the disk shows as **Not Initialized**, select **GPT**, then **OK**, to initialize it first.

   ![Locate the new 4 GiB data disk in Windows Disk Management](images/06.png)

5. Right-click the unallocated space and select **New Simple Volume**.
6. Assign the drive letter `F`, format it as **NTFS**, and name it `BusinessData`.

   ![Complete the New Simple Volume wizard for the BusinessData volume](images/07.png)

7. Open PowerShell as Administrator and run the commands below, which create a folder and three sample business files.

   ```powershell
   New-Item -ItemType Directory -Path F:\BusinessData

   Set-Content -Path F:\BusinessData\customer-orders.txt -Value "Order 1001 - Paid"

   Set-Content -Path F:\BusinessData\invoices-q4.txt -Value "Invoice 5001 - Due 31 December"

   Set-Content -Path F:\BusinessData\staff-contacts.txt -Value "Support desk - ext 200"
   ```

8. Run the command below, which lists the files to confirm they exist.

   ```powershell
   Get-ChildItem F:\BusinessData
   ```

   ![Create and list the three sample business files on the data disk](images/08.png)

9. Run the command below, which records a fingerprint (hash) of each file. Keep this output for later.

   ```powershell
   Get-FileHash F:\BusinessData\* -Algorithm SHA256 | Select-Object Hash, Path
   ```

   ![Record the original SHA256 hashes of the business files](images/09.png)

## Task 4: Create a snapshot of the data disk

1. In the Azure portal, search for **Snapshots** and select **Create**.
2. On the **Basics** tab, select your existing resource group.
3. Enter the name `Divine-DataDisk-Snapshot` and the region **East US**.
4. For the source disk, select `Divine-DataDisk`.
5. Set the snapshot type to **Incremental**.
6. Select **Review + create**, then **Create**.

   ![Configure the incremental snapshot from Divine-DataDisk](images/10.png)

7. When the deployment is complete, select **Go to resource**.

   ![Snapshot deployment completed](images/11.png)

## Task 5: Create a new disk from the snapshot

1. Open `Divine-DataDisk-Snapshot` and select **Create disk**.

   ![Open the snapshot and start creating a disk from it](images/12.png)

2. Select your existing resource group and enter the disk name `Divine-RestoredDisk`.
3. Confirm the region is **East US** and the source type is **Snapshot**, with `Divine-DataDisk-Snapshot` selected.
4. Leave the size and storage type at their defaults.
5. Select **Review + create**, then **Create**.

   ![Configure the new managed disk using the snapshot as its source](images/13.png)

6. When the deployment is complete, select **Go to resource**.

   ![Restored managed disk deployment completed](images/14.png)

## Task 6: Deploy the second VM and attach the restored disk

1. Search for **Virtual machines** and select **Create** > **Azure virtual machine**.
2. Select your existing resource group, then enter the name `Divine-Restore-VM` and the region **East US**.
3. Use the image **Windows Server 2025 Datacenter - x64 Gen2** and the size `D2ls_v6`.
4. Set an administrator username and password, and select **RDP (3389)** as the inbound port.
5. On the **Networking** tab, select `Divine-VNET` and `Divine-Subnet-2`.
6. Select **Review + create**, then **Create**.

   ![Second virtual machine deployment completed](images/15.png)

7. Open the VM, go to **Networking** > **Network settings**, and change the RDP rule source to **My IP address**. Select **Save**.

   ![Restrict the restore VM RDP inbound rule to My IP address](images/16.png)

8. Select **Disks** under **Settings**, then **Attach existing disks**.

   ![Open the Attach existing disks option on the restore VM](images/17.png)

9. For the disk name, select `Divine-RestoredDisk`, then select **Apply**.

   ![Attach Divine-RestoredDisk to the restore VM](images/18.png)

## Task 7: Verify the restored files

1. Connect to `Divine-Restore-VM` with RDP and open **Disk Management**.
2. The restored disk appears with the volume `BusinessData`.

   ![Verify that the restored BusinessData volume is present](images/19.png)

3. Right-click the volume, select **Change Drive Letter and Paths**, and set the letter to `R`.

   ![Change the restored BusinessData volume drive letter to R](images/20.png)

4. Open PowerShell as Administrator and run the command below, which lists the restored files.

   ```powershell
   Get-ChildItem R:\BusinessData
   ```

   ![List the files on the restored disk](images/21.png)

5. Run the command below, which records the hash of each restored file.

   ```powershell
   Get-FileHash R:\BusinessData\* -Algorithm SHA256 | Select-Object Hash, Path
   ```

   ![Record the SHA256 hashes of the restored files](images/22.png)

6. Compare these hashes with the ones recorded in Task 3. Each file's hash should be identical.

## Task 8: Simulate an accidental deletion and recover the file

1. On `Divine-Source-VM`, run the command below, which deletes a file to simulate an accident.

   ```powershell
   Remove-Item F:\BusinessData\invoices-q4.txt
   ```

2. Run the command below to confirm the file is gone.

   ```powershell
   Get-ChildItem F:\BusinessData
   ```

   ![Confirm that invoices-q4.txt has been deleted from the source disk](images/23.png)

3. On `Divine-Restore-VM`, run the command below, which shows the file still exists on the restored disk.

   ```powershell
   Get-Content R:\BusinessData\invoices-q4.txt
   ```

4. On `Divine-Restore-VM`, open `R:\BusinessData` in File Explorer, right-click `invoices-q4.txt`, and select **Copy**.
5. On `Divine-Source-VM`, open `F:\BusinessData` in File Explorer and paste the file.
6. On `Divine-Source-VM`, run the command below, which confirms the recovered file matches the original.

   ```powershell
   Get-FileHash F:\BusinessData\invoices-q4.txt -Algorithm SHA256 | Select-Object Hash, Path
   ```

   ![Verify the recovered invoice file using its SHA256 hash](images/24.png)

7. Compare this hash with the `invoices-q4.txt` hash from Task 3. They should be identical.

## Task 9: Results and business impact

| What I observed | What it means for the business |
|---|---|
| I created a snapshot of the data disk while the source VM stayed online. | A recovery point can be taken without shutting the server down. |
| The restored disk contained the same files, with identical hashes. | The copy is exact, so data can be trusted after a restore. |
| The restored disk was attached and used without being initialized. | A restore needs no formatting, which protects the data. |
| Deleting a file on the source disk did not change the restored disk. | The copy is independent, so it is safe for recovery and testing. |
| I recovered the deleted file from the restored disk and its hash matched the original. | Accidental deletions can be undone with no loss. |

## Key takeaways

- A snapshot is a point-in-time copy. Changes made after it is taken are not included.
- For a consistent snapshot, avoid writing to the disk while it is being taken, or use a backup tool that coordinates with the application.
- Never initialize or format a disk restored from a snapshot, because that erases its data.
- Snapshots are good restore points, but for scheduled backups with retention, use Azure Backup.
- Snapshots and restored disks are billed for storage, so delete test copies when they are no longer needed.

---

**Prepared by Divine Uzor**
