# Cisco ASR9010 RSP Upgrade/Downgrade Guide

This guide provides step-by-step instructions for upgrading or downgrading the Cisco ASR9010 router ISO XR software `ver 7.11.21`.

**Quick note: some version might fall under service pack on cisco firmware download page**

## Preparation: Disk Cleanup
At least 2GB of free space is needed to perform the system upgrade/downgrade. \
If copying the packages and SMUs to the harddisk, ensure 50% free space on the harddisk

```shell
install remove inactive all
```

## Software Upgrade/Downgrade

1. Tar the iso and optional rpm into a single tar file.
  ```shell
  tar -cvf 7.11.21-iso-and-rpms.tar 7.11.21.iso optional-rpm.rpm
  ```
2. Copy the tar file to the device.
  ```shell
  copy disk2:/7.11.21-iso-and-rpms.tar harddisk:
  ```
3. Perform install add from harddisk:
  ```shell
  install add source harddisk:/ 7.11.21-iso-and-rpms.tar
  ```
  **p/s: take note of the install operation id for this process**

4. Add additional SMU for this version if not done so in the tar file.
  ```shell
  install add source harddisk:/ 7.11.21-smu.tar
  ```
  **p/s: take note of the install operation id for this process**
  
5. Prepare the package added in previous step.
  ```shell
  # multiple operation id is allowed
  install prepare id  <id#1 id#2>
  ```
6. Activate all packages.
  ```shell
  install activate
  ```
  Router will reload at the end of the activation to apply the changes.

7. Verify upon reboot
  ```shell
  show version
  show install active
  show configuration failed startup
  ```
8. Commit the upgrade
  ```shell
  install commit
  ```
  **install commit is required after any `install activate` operation else after router reload, nodes will go back to previously committed software**

9. Post-upgrade cleanup
  ```shell
  install remove inactive all
  
  # File system verification
  cfs check
  ```
