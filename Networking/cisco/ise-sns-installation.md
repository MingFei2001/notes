# Cisco SNS ISE Installation Guide

## Reference
- [Cisco Secure Network Server 3800 Series Appliance Hardware Installation Guide](https://www.cisco.com/c/en/us/td/docs/security/ise/sns3800hig/b_sns_3800_hardware_install_guide.html)
- [Install Cisco ISE using Cisco Integrated Management Interface
](https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/install_guide/b_ise_Installation_Guide_35/g_installciscoise/t_installciscoise.html)
- [Localized ISE installation](https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/cli_guide/b_ise_CLI_Reference_Guide_35/b_ise_CLIReferenceGuide_chapter_01.html#wp3407085100)

Before you begin, these are some assumptions of things that you should know:
- how to set up CIMC and access the CIMC web interface

## Booting into ISO image via vKVM
- Connect to CIMC and login to the web interface
- Launch the KVM console
- select Virtual Media > Activate Virtual Devices
- select Virtual Media > Map CD/DVD - select the Cisco ISE ISO image and map device
- select Macros > Static Macros > `Ctrl+Alt+Del` to boot the device with the ISO image
![boot menu](./assets/ise-boot-menu.png)
- press F6 to enter boot menu > select `Cisco vKVM-Mapped vDVD`
```bash
**********************************************
Please type 'setup' to configure the appliance
**********************************************
```
- at the prompt, type `setup` and go through the setup program
```bash
Type 'setup' to configure the appliance
localhost login:
```

## Setup
- you can configure the host with IPv4, IPv6 or both
- use `reset-config` to switch between IPv4 and IPv6 configurations
- after the network configuration, the appliance will automatically reboot and return to shell prompt mode
- exit the shell prompt mode by typing `exit` and the appliance will start

## Verify the installation
Once you are at the login prompt, login with the username configured (default:admin) and press `enter`, enter a new password when prompted.

To verify the installation, enter `show application`
```bash
ise/admin# show application
<name>          <Description> 
ise             Cisco Identity Services Engine
```

To check the status of ISE processes, enter `show application status ise`
```bash
ise/admin# show application status ise

ISE PROCESS NAME                     STATE           PROCESS ID  
-----------------------------------------------------------------
Database Listener                    running          13020
Database Server                      running          77 PROCESSES
ISE Data Grid Service                running          55236
Application Server                   running          19206
Profiler Database                    running          19749
ISE Elasticsearch                    running          57532
AD Connector                         running          65930
M&T Session Database                 running          15303
M&T Log Processor                    running          67726
Certificate Authority Service        running          43809
EST Service                          running          66580
SXP Engine Service                   disabled              
TC-NAC Service                       disabled              
PassiveID WMI Service                disabled              
Pass iveID Syslog Service            disabled              
PassiveID API Service                disabled              
PassiveID Agent Service              disabled              
Pass iveID Endpoint Service          disabled              
Pass iveID SPAN Service              disabled              
DHCP Server (dhcpd)                  disabled              
DNS Server (named)                   disabled              
ISE Messaging Service                running          21836
ISE API Gateway Database Service     running          21575
ISE API Gateway Service              running          47690
ISE pxGrid Direct Service            running          50173
ISE pxGrid Direct Pusher             running          56063
Segmentation Policy Service          disabled              
REST Auth Service                    running          56645
SSE Connector                        disabled              
Hermes (pxGrid Cloud Agent)          disabled              
MFA (Duo Sync Service)               disabled              
McTrust (Meraki Sync Service)        disabled              
aciconn (ACI Connection Service)     disabled              
Workload Connector Service           disabled              
ISE Prometheus Service               disabled              
ISE Prometheus Exporter              disabled              
ISE Grafana Service                  disabled              
ISE MNT LogAnalytics Elasticsearch   running          69229
ISE Kibana Service                   disabled              
ISE Native IPSec Service             running          21169
Remote Support Authorization Service disabled             
MFC Profiler                         running          64432
ISE Prometheus Alertmanager Service  disabled              
Protocols Engine                     running          69522

ise/admin# 
```

## Localized ISE Installation (Reinstallation)
> only works when reinstalling current or higher versions of ISE not older versions

1. enter `application configure ise` and this menu appears

```bash
Selection configuration option
[1]Reset M&T Session Database
[2]Rebuild M&T Unusable Indexes
[3]Purge M&T Operational Data
[4]Reset M&T Database
[5]Refresh Database Statistics
[6]Display Profiler Statistics
[7]Export Internal CA Store
[8]Import Internal CA Store
[9]Create Missing Config Indexes
[10]Create Missing M&T Indexes
[12]Generate Daily KPM Stats
[13]Generate KPM Stats for last 8 Weeks
[14]Enable/Disable Counter Attribute Collection
[15]View Admin Users
[16]Get all Endpoints
[19]Establish Trust with controller
[20]Reset Context Visibility
[21]Synchronize Context Visibility With Database
[22]Generate Heap Dump
[23]Generate Thread Dump
[24]Force Backup Cancellation
[25]Localised ISE Install
[26]Recreate undotablespace
[27]Reset Upgrade Tables
[28]Recreate Temp tablespace
[29]Clear Sysaux tablespace
[30]Fetch SGA/PGA Memory usage
[31]Generate Self-Signed Admin Certificate
[32]View Certificates in NSSDB or CA_NSSDB
[33]Recreate REPLOGNS tablespace
[34]View Native IPsec status
[35]Enable/Disable/Current_status of Audit-Session-ID Uniqueness
[36]Check and Repair Filesystem
[37]CA Diagnostic Tool
[0]Exit
```

2. Choose [25] Localised ISE Install - it will list the ISO file stored in local disk. Select the ISO file to reinstall ISE.

3. Then, it will verify the MD5 checksum and if the checksum does not match, it will display the following message:
      ```bash
      Error in mounting ISO
      ```
    - You might face this error if the ISO file download was interrupted due to any network issue. 
    - In this case, download the ISO file and verify the MD5 checksum again.

4. Press `Y` to proceed with the installation.

The ISO will be copy to the installer directory and device will reboot into the ISO file:
```bash
ISO files present in the disk are:
[1] ise-3.x.x.xxx.SPA.x86_64.iso
Choose the ISO you want to install: 1

Computing MD5 hash value of the selected ISO...
File selected: ise-3.x.x.xxx.SPA.x86_64.iso (MD5: 8c3a2a73620bed0e3024044af9ccdf8e)

Warning: Verify the MD5 checksum of the ISO before you proceed.

Proceed with Installation? [y/n] y

Copying ISO contents to installer directories. The copy may take around 5 minutes.

% Notice: The appliance will reboot to install the chosen Cisco ISE release now.
```

## Logging into Cisco ISE Web Interface
> not sure if this is required tho for configuration but putting this here just in case

Logging into Cisco ISE Web Interface for the first time will make use of the preinstalled evaluation license.

Once the reboot is complete, in your browser, navigate to `https://<ISE_IP>/admin/` and log in using credentials set during installation.

side note: there is CLI admin and web admin, default credentials for CLI admin is `admin` and it will prompt to set up a password during installation. A web admin does not have a default username or password. You can initially access the web interface with the CLI admin credentials and it will copy the first CLI admin logged in to the web admin user database. The difference is CLI admin have different rights and capabilities than web admin and can perform additional administrative tasks.
