# ACS8000 CLI Command Reference

This document provides a comprehensive reference for the ACS8000 CLI commands, covering configuration, monitoring, troubleshooting, and recovery procedures.


## 1. Initial Setup

Depending on the firmware version, the default credentials may differ:

- **v2.8.0:** Username is `root`
- **v2.30.2:** Username is `admin`

At the password prompt, press Enter. You’ll then be prompted to change the password.

After logging in, verify the following:

- Serial Number
- Out-of-the-Box (OOTB) Version Number
- Both boot image versions

**Note:** The ACS8000 series uses an AB root system. When you are in image 1, updates apply to image 2, and vice versa on the next reboot.

If the version number doesn’t match the expected version, update it using the Web GUI.


## 2. Accessing the Web GUI

The ACS8000 has two Ethernet ports:

- `eth0`: Defaults to DHCP
- `eth1`: Static IP `192.168.161.10`

To find the IP address for login (assuming the machine is connected to your network):

```bash
shell
ip a show eth0 | grep inet
```
![ip address example](./assets/acs8000-ip-addr.png)

Use the IPv4 or IPv6 address to log in to the Web GUI.  
Alternatively, connect directly to `eth1` and set your computer’s interface to the same subnet.

![web login prompt](./assets/acs8000-web-login.png)

Log in with the credentials set during initial setup.


## 3. Navigating the Web GUI

After login, you’ll see a wizard page.  

![web_wizard_page](./assets/acs8000-web-wizard.png)  
**Tip:** This page isn’t important—click the **Expert** tab at the top left.

![web_expert_page](./assets/acs8000-web-expert.png)
***Welcome hacker***, this is where you’ll spend most of your time.


## 4. Upgrading Firmware Images
**Recommended:** Use the Web GUI for firmware upgrades.

Go to `System Tools` > `Upgrade Firmware`.
![web_fw_upgrade](./assets/acs8000-web-fw-upgrade.png)

**To upload from your computer:**

1. Choose `My computer`
2. Select the firmware file
3. Click `Download`
4. Confirm the version, then click `Install`
5. Wait for the upgrade to complete, then manually reboot

**To upload via SFTP:**

- Protocol: `SFTP`
- IP Address: `<sftp-server-ip>`
- Username: `<username>`
- Password: `<password>`
- File Directory: `Avocent`
- File Name: `<firmware_file_name>.fl`

Repeat the process for the other firmware image if needed.  
If you’ve never booted from image 2 before, you may need to repeat the initial setup after switching images.


## 5. Collecting Logs

After the burn-in process, use these commands to collect logs:

```bash
shell                                   # if not already in shell mode
uptime

cli                                     # return to CLI
show system/boot_configuration 
show system/information 
show network/settings 
list_configuration
factory_defaults                        # factory reset (if needed)
```

**Note:** Requirements may vary, check before collecting logs.


## 6. Selecting Another Image to Boot (Before Troubleshooting)

If you need to boot from a different firmware image (for example, to factory reset the other image or troubleshoot issues), you can do so from the bootloader prompt without switching images from within the system.

**Steps:**

1. During boot, hit `Esc` to interrupt and enter the bootloader (U-Boot shell).
2. At the U-Boot prompt, enter:

```bash
set currentimage 2   # or use 1 to select image 1
boot
```

This allows you to boot into the alternate image directly.  
It’s especially useful if you need to factory reset the other image after resetting the main image, but are unable to access the reset method from the system itself.

---

## 7. Recovery from Bootloader (U-Boot) Prompt

Sometimes, after a factory reset, the device may drop into the bootloader due to storage issues (especially on firmware older than v2.30.2).  

***Don’t panic—it’s not your fault.***

Example output:
```bash
Hit any key to stop autoboot:  0 
** Bad device mmc 1 **
Booting from hw, image #2 version unknown ...
** Bad device mmc 1 **
** Bad device mmc 1 **
** Bad device mmc 1 **
Booting from hw, image #1 version unknown ...
** Bad device mmc 1 **
** Bad device mmc 1 **
Booting from USB ...
(Re)start USB...
USB0:   usb0 wrong num MIO: 0, Index 0
lowlevel init failed
USB1:   USB EHCI 1.00
scanning bus 1 for devices... 4 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
       scanning usb for ethernet devices... 0 Ethernet Device(s) found
No storage devices, perhaps not 'usb start'ed..?
Booting from network ...
Gem.e000b000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
Gem.e000b000: No link.
Gem.e000c000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
Gem.e000c000: No link.
U-Boot >
```

**Recovery Steps:**

1. Format a USB stick to FAT32.
2. Rename the firmware file to `firmware-ngacs.fl` and copy it to the USB stick.
3. Insert the USB stick into the device.
4. At the U-Boot prompt, enter: `usb_boot`
5. Wait for the device to boot from USB (this may take a while).

Once in the bash shell:
```bash
shell
whoami                                  # ensure you are root
# If not root:
cli
cd users/local_accounts/user_names/root/settings
set status=enabled password=<new-password> confirm_password=<new-password> password_change_at_next_login=no
commit
exit

# Log in as root, then:
./recovery.sh
```

Reboot and repeat the initial setup as needed.

**Note:** This issue is often due to storage driver problems in older firmware. Some setups require older firmware, making this a bit of a “silicon lottery”, where some can survive a reset but most will fail.


***Good luck, hacker.***
