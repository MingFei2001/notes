# PNET_LAB User Guide

## Introduction
Welcome to the PNET_LAB guide! This document is designed for anyone preparing for Cisco certifications to help you use PNETLab in a local area network (LAN) environment.

PNETLab is a powerful virtual environment that allows you to explore and practice networking scenarios. It is particularly useful for trying out professionally designed Cisco labs, providing hands-on experience with routing, switching, and other essential networking concepts in a controlled and flexible virtual setup.

## Prerequisites
Before you begin, ensure you have the following:
- **Access to PNETLab**:
  - The PNETLab address (e.g., `http://<pnetlab-ip>`).
  - Default login: **Username**: `admin`, **Password**: `pnet`.
  - Remember to complete the captcha as well.
- **Web Browser**:
  - A Chromium-based browser (e.g., Microsoft Edge, Google Chrome) for compatibility reasons.
  - Ensure pop-ups are enabled for the PNETLab site to use the HTML console effectively.
- **Network Connection**:
  - Your computer must be on the same LAN as the PNETLab VM.

## Quick Access Information
- **PNETLab Address**: `http://<pnetlab-ip>` (Note: this address may change if it is DHCP-assigned)
- **Username**: admin
- **Password**: pnet
- **Proxmox Address**: `http://<proxmox-ip>:8006`

### Troubleshooting Connection Issues
If you cannot access the PNETLab interface, the Proxmox instance hosting the VM might be down. Follow these steps to restart the VM:

1. Open a browser and navigate to the Proxmox interface at `http://<proxmox-ip>:8006`.
2. Log in as `root` with your Proxmox password.
3. Locate the PNETLab VM in the Proxmox dashboard.
4. Select the VM, find the power button, and click **Start** to restart the VM.

## Instructions for Using PNETLab
1. **Getting Started**

![Web Login Screen](./assets/pnet-web-login.png)

   - **Accessing PNETLab**: Open a Chromium-based browser and navigate to the PNETLab address (e.g., `http://<pnetlab-ip>`).
   - **Logging in**: Use the credentials provided:
     - **Username**: `admin`
     - **Password**: `pnet`

2. **Downloading and Importing a Lab**

![Download Labs Button](./assets/pnet-download-lab.png)

   - After logging in, locate the **Download Labs** button in the navigation bar.
   - Click the button and search for labs tagged as "Free."
   - Select a lab and download it. The PNETLab interface will automatically handle the import process.

3. **Starting and Using a Lab**

![Pnetlab main tab](./assets/pnet-main.png)

   - Navigate to the **Main** tab in the PNETLab interface.
   - Locate the newly downloaded lab in the list. When you click on the lab, its details will appear on the right-hand side of the interface.
   - Click the **Open** button in the lab details to start the lab.
   - Once the lab is started, access the nodes by double-clicking on them to open their HTML consoles.

4. **Basic Troubleshooting**
   - **Common Issues and Solutions**: Ensure your computer is on the same network as the PNETLab VM.
   - **Checking VM Status in Proxmox**: If the PNETLab interface is inaccessible, refer to the troubleshooting section for restarting the VM.
   - **Verifying Node Binary Files**: Right-click on the node and check its settings to ensure it is using the correct binary file. If the current binary file does not work, try testing with other available binary files, as the lab might be pointing to an outdated or incorrect file.
