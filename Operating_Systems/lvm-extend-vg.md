# Guide to Resizing a Partition with PV, LV, and VG (Linux LVM)

This guide provides steps to resize a partition, extending Physical Volumes (PVs), Logical Volumes (LVs), and Volume Groups (VGs) within a Linux guest using LVM. This is particularly useful after increasing the virtual disk size of a VM in Proxmox VE.

**Important Note:** This guide assumes you have already enlarged the virtual disk for your guest VM in Proxmox VE (either via the GUI or `qm resize` command). This guide focuses on the steps *inside* the Linux guest.

## 1. Verify Disk Size Change in Linux Guest

First, ensure that the Linux kernel has detected the increased size of the hard drive. You can verify this by observing the `SIZE` column for your main disk (e.g., `sda`) and its LVM partition (e.g., `sda3`) using `lsblk`.

```bash
lsblk
```

You should see output similar to this. Note that your main disk (e.g., `sda`) and its LVM partition (e.g., `sda3`) should reflect the new, larger size (e.g., `2T`), while the LVM logical volume (e.g., `ubuntu--vg-ubuntu--lv`) still shows its original size (e.g., `99G`):
```bash
NAME                      MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
sda                         8:0    0   2T  0 disk 
├─sda1                      8:1    0   1M  0 part 
├─sda2                      8:2    0   1G  0 part /boot
└─sda3                      8:3    0   2T  0 part 
  └─ubuntu--vg-ubuntu--lv 253:0    0  99G  0 lvm  /
```

## 2. Enlarge the Partition in the Virtual Disk

This step involves resizing the partition that holds your LVM Physical Volume to occupy the newly available space on the disk. For LVM setups, this is typically the partition designated for LVM (e.g., `/dev/vda3`). This guide uses `parted`.

**Prerequisite:** The partition you want to enlarge should be at the end of the disk. If not, you might need to use an offline method with tools like GParted.

1.  **Print the current partition table:**
    ```/dev/null/command.sh
    fdisk -l /dev/vda | grep ^/dev
    ```
    or
    ```/dev/null/command.sh
    parted /dev/vda print
    ```
    Identify the partition number corresponding to your Linux LVM partition (e.g., `/dev/vda3`).

2.  **Start `parted` to resize the partition:**
    ```/dev/null/command.sh
    parted /dev/vda
    ```

3.  **Print the partition table within `parted` and fix any GPT size mismatch (if prompted):**
    ```/dev/null/command.sh
    (parted) print
    ```
    If you see a warning like `GPT PMBR size mismatch... Fix/Ignore?`, type `F` and press Enter to fix it.

4.  **Resize the LVM partition to 100% of the available space:**
    Replace `3` with your LVM partition number.
    ```/dev/null/command.sh
    (parted) resizepart 3 100%
    ```

5.  **Verify the new partition table:**
    ```/dev/null/command.sh
    (parted) print
    ```
    Ensure the LVM partition now reflects the increased size.

6.  **Exit `parted`:**
    ```/dev/null/command.sh
    (parted) quit
    ```

## 3. Enlarge LVM Components and Filesystem

Now that the underlying partition has been extended, you need to extend the LVM Physical Volume, Logical Volume, and finally, the filesystem.

1.  **Resize the Physical Volume (PV):**
    Extend the physical volume to use all the newly available space within its partition. Replace `/dev/vda3` with your LVM partition.
    ```/dev/null/command.sh
    pvresize /dev/vda3
    ```

2.  **List Logical Volumes (LVs):**
    Identify the logical volume you want to extend. Note the `LV Path` and `VG Name`.
    ```/dev/null/command.sh
    lvdisplay
    ```
    Example output snippet:
    ```/dev/null/output.txt
     --- Logical volume ---
     LV Path                /dev/your_volume_group_name/root
     LV Name                root
     VG Name                your_volume_group_name
     ...
    ```

3.  **Enlarge the Logical Volume and Filesystem:**
    You have two main options:
    *   **Extend by a specific size:**
        ```/dev/null/command.sh
        lvresize --size +20G --resizefs /dev/your_volume_group_name/root
        ```
        This command increases the logical volume and resizes the filesystem on it by 20 Gigabytes.

    *   **Extend to use all remaining free space in the Volume Group:**
        This is often the preferred method to utilize all the newly available space. Replace `{volume group name}` and `root` with your actual volume group and logical volume names.
        ```/dev/null/command.sh
        lvresize --extents +100%FREE --resizefs /dev/{volume group name}/root
        ```
        The `--resizefs` flag automatically resizes the filesystem (e.g., `ext4`, `xfs`) on the logical volume after extending it. This can be done online, meaning the filesystem can remain mounted.

4.  **Verify the new filesystem size:**
    Check the new size of your filesystem using `df -h` and confirm the LVM logical volume size with `lsblk`.
    ```/dev/null/command.sh
    df -h
    ```
    You should see the increased size reflected for your LVM-managed mount point.

    You can also verify the new size with `lsblk`:
    ```/dev/null/command.sh
    lsblk
    ```
    After successful expansion, the `SIZE` for your logical volume (e.g., `ubuntu--vg-ubuntu--lv`) should now reflect the new, larger size:
    ```/dev/null/output.txt
    NAME                      MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
    sda                         8:0    0   2T  0 disk 
    ├─sda1                      8:1    0   1M  0 part 
    ├─sda2                      8:2    0   1G  0 part /boot
    └─sda3                      8:3    0   2T  0 part 
      └─ubuntu--vg-ubuntu--lv 253:0    0   2T  0 lvm  /
    ```
