# Gigamon Vue OS v6.5.03 Install Guide

## What is Gigamon Vue OS?

Gigamon Vue OS is the operating system that runs on Gigamon network visibility and monitoring devices. It provides the core functionality for managing, monitoring, and securing network traffic across physical and virtual environments. Vue OS enables features such as traffic aggregation, filtering, packet manipulation, and integration with security and analytics tools, helping organizations gain deep visibility into their network infrastructure.

---

This guide walks you through upgrading your Gigamon device to Vue OS v6.5.03. The process includes uploading the new OS image, installing it, updating both image slots, and verifying the installation. Please follow each step in order to ensure a successful upgrade.

---

## Preparation

Before starting the upgrade, complete the following physical and network setup steps:

1. **Connect the Management Port:**  
   Attach the `eth0` or management port of the Gigamon device to a DHCP-enabled switch or router to ensure it receives an IP address.

2. **Set Up SFTP Server:**  
   Make sure there is an SFTP server accessible on the same network, and that it contains the target OS image file.

3. **Console Access:**  
   Connect a console cable to the device’s console port. Use a terminal application such as SecureCRT or PuTTY to access the CLI.  
   - **Baud rate:** 115200  
   - Use the credentials provided in the box for the initial login and setup.

4. **Obtain the Image File:**  
   Download the required OS image file from the Gigamon Partner Portal, or request the download link from Gigamon support via email.

Once these steps are complete and you have CLI access, proceed with the image upgrade process below.

---

## 1. Upload the Image

Transfer the OS image to the device using SFTP.  
**Syntax:**  
```bash
image fetch sftp://<username>@<server>/<path>/<image_file>
```
**Example:**  
```bash
image fetch sftp://<username>@<server>/<path>/<image_file>.img
```
*Replace `<username>`, `<server>`, `<path>`, and `<image_file>` as needed for your environment or image version.*

---

## 2. Install the Image

Install the uploaded image to the device.  
**Syntax:**  
```bash
image install <image_file>
```
**Example:**  
```bash
image install ta25_6503.img
```
*Replace `<image_file>` with the actual filename if different.*

---

## 3. Set the Next Boot Image

Configure the device to boot from the new image on the next restart.  
**Command:**  
```bash
image boot next
```
*This sets the newly installed image as the one to use after reboot.*

---

## 4. Save the Configuration

Save your changes to the device configuration.  
**Command:**  
```bash
wr mem
```
*This writes the running configuration to memory so it persists after reboot.*

---

## 5. Reload the Device

Reboot the device to load the new OS image.  
**Command:**  
```bash
reload
```
*This will restart the device and boot from the image set in the previous step.*

---

## 6. (After Reload) Reinstall the Image

To ensure both image slots are updated, repeat the install steps after the device reloads.  
**Commands:**  
```bash
image install ta25_6503.img
image boot next
wr mem
reload
```
*Repeat these commands using the correct image filename if it differs.*

---

## 7. Verify the Installation

After the device reloads again, check that both image slots are running the latest version.  
**Command:**  
```bash
show images
```
*You should see both image slots running the latest version. If not, repeat the install process.*

---

**P.S. Heads Up During Installation:**

- Ensure you have a backup of your current configuration before starting.
- Confirm you have the correct image file and version for your device model.
- The reload steps will cause network downtime—plan accordingly.
- Watch for any error messages during image upload or installation; resolve them before proceeding.
- After each reload, verify the device boots correctly and the expected image is active.
- If the device does not boot as expected, you may need to revert to the previous image or contact support.
- Always check both image slots are updated at the end to avoid future issues.