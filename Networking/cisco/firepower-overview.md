# What the eff is Firepower
> cuz i have no idea what even is firepower - if this is you, this guide is for you

Cisco Firepower is just a overkilled firewall for enterprise network cuz security needs in network layer, and compliance and EU are a thing too. Usually use for firewall rules and identity stuff like figure out you are using facebook during work hour or uploading to where you are not supposed to.

## Intro into Firepower
- Firepower is the old branding but the name kinda sticks around in PID 
  - e.g. `FPR4245-NGFW-K9` - the `FPR` prefix stands for Firepower
- the new branding is Secure Firewall 
  - e.g. `Secure Firewall 4245` / `Firewall Management Center`

*The lineup goes like this:*

|Series|Positioning|
|---|---|
|Secure Firewall 1200|Branch / desktop, SoC-based|
|Secure Firewall 3100|Mid-enterprise|
|Secure Firewall 4200|High-end enterprise / DC (4245 lives here)|
|Secure Firewall 9300|Carrier / modular chassis|

Firepower is an all-in-one:
- FMC == Palo Alto Panorama (centralized management)
- Cisco Talos == Palo Unit 42 / CheckPoint Threat Cloud (online intel feed)
- Snort 3 == kinda industry standard for IPS engine (open source unlike Palo Alto proprietary engine)

How firepower works is more like a hypervisor running a VM for workloads.
- hypervisor: FXOS
- VMs: FTD
- workloads: FDM / Talos / Snort

On legacy firepower devices, the software literally ran as a logical device (similar to a container like LXD or docker). Newer devices the architecure is hidden but works similarly.

## FXOS
> also known as Cisco Secure eXtensible Operating System

Linux-based OS that managed the chassis:
- boot process (ROMMON)
- hardware inventory (Netmod/Fan/PSU)
- port enable/disable on PHY level
- breakout config (idk what this means)
- software image storage

This thing boots up before anything can run on top of it, basically the platform for everything else. Anything hardware related, its FXOS's job.

Legacy FXOS has a GUI, can be log in separately from the software layer. The newer FXOS doesn't even expose its CLI, you will be dropped into FTD prompt.

### FXOS CLI
FXOS uses a different method to present the hardware, mainly grouping it by objects. Basically splitting it into folders that you navigate to and make changes, a little bit like how avocent CLI works.

Each folder (mode) belongs to a managed object - something physical like a chassis or network adapter, or something logical like a license or user role. The prompt shows your full path down the tree so you always know where you are, e.g. `/system/services #`.

#### Getting Around

| Command | Like... | Works when... |
|---|---|---|
| `scope <object>` | `cd` into an existing folder | the object already exists (errors if not) |
| `create <object>` | `mkdir` + `cd` into it | the object does NOT exist yet (errors if it does) |
| `enter <object>` | `mkdir -p` + `cd` (create-or-enter) | either - creates it if missing, just enters if present |
| `delete <object>` | `rmdir` | the object already exists (errors if not) |
| `up` | `cd ..` | move up one mode level |
| `top` | `cd /` | jump straight back to EXEC mode (`#`) |

#### Example: Adding an NTP Server

Config changes don't apply the moment you type them - they sit **pending** until you run `commit-buffer`. An asterisk (`*`) shows up in the prompt while changes are queued.

```bash
Firepower# scope system
Firepower /system # scope services
Firepower /system/services # create ntp-server 192.0.2.101
Firepower /system/services* # show configuration pending
 scope services
+    create ntp-server 192.0.2.101
 exit
Firepower /system/services* # commit-buffer
Firepower /system/services #
```
- `scope system` / `scope services` - navigate down into the `services` object under `system`
- `create ntp-server ...` - creates a new object; note the `*` appears in the prompt once the change is pending
- `show configuration pending` - review what's queued before committing
- `commit-buffer` - applies the pending change, asterisk disappears. Use `discard-buffer` instead to drop pending changes.

#### Getting Unstuck
- Press `Tab` to auto-complete a command
- Press `?` at any point to list available commands/keywords for where you are
- Use `↑` / `↓` to step through command history in the current session
- Max 32 concurrent CLI sessions (not configurable)

### **Link goes here brrrr:** 
- [Upgrade FXOS on the Firepower 4100/9300](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/upgrade/management-center/710/upgrade-fmc-710/upgrade-fxos.html)
- [Cisco Firepower 4100/9300 FXOS Command Reference](https://www.cisco.com/c/en/us/td/docs/security/firepower/fxos/CLI_Reference_Guide/b_FXOS_CLI_reference/b_CLI_reference_chapter_00.html)

## FTD
> also known as Cisco Secure Firewall Threat Defense

The software layer that does the whole firewall stuff:
- Data interfaces
- L2/L3 forwarding, routing (OSPF/BGP/Static)
- Zones, access control policies, NAT
- Snort 3 IPS engine
- VPN termination - site-to-site IPsec, RA VPN
- Registration to FMC (the main controller a.k.a. adoption)

Though you can run ASA as well as an alternative to FTD, reimage via the Cisco Reimage Guide. Same chassis but the SKU suffix determines that which one will be shipped OOTB, NGSW for FTD and ASA for ASA.

The console login prompt `firepower login: ` will land you in FTD not FXOS.

### FTD CLI

#### Access & Credentials
- OOTB credentials: `admin` / `Admin123`
- Max 3 concurrent management connections - e.g. 1 console + 2 SSH, or 3 SSH. Console is never blocked.
- Access path depends on platform:
  - ASA platform: console/SSH lands directly in FTD CLI
  - other platforms: console/SSH lands in FXOS CLI first - run `connect` to reach FTD CLI

#### CLI Modes
Multiple modes exist in FTD CLI, identifiable by the command prompt. `exit` returns to Regular CLI mode from any mode.

| Mode | Prompt | Enter with |
|---|---|---|
| Regular CLI | `>` | (default on login) |
| Diagnostic CLI - user exec | `firepower>` | `system support diagnostic-cli` |
| Diagnostic CLI - privileged exec | `firepower#` | `enable` (press Enter at the password prompt) |
| Expert Mode | `admin@firepower:~$` | `expert` |

1. **Regular CLI mode**
> FTD management configuration and troubleshooting.
```bash
>
```

2. **Diagnostic CLI**
> `system support diagnostic-cli` enters user exec; `enable` steps up to privileged exec.
```bash
firepower> enable
Password: <press enter, do not enter a password>
firepower#
```

> **Recovery-config mode** (7.7+) is a separate alternate path, not reached via the enable sequence above - it only appears if you lose management access.
```bash
firepower(recovery-config)#
```

3. **Expert Mode**
> Linux shell with some FTD-specific commands. Only use if documentation or Cisco Support directs you to - other uses are unsupported **(you are on your own)**.
```bash
admin@firepower:~$
```

### Command References
Here are some useful commands you can run in FTD CLI:

| Category | Commands |
|---|---|
| General / Navigation | Filtering, Connect to FXOS |
| File & Flash Management | Copy, Delete, `show disk`, `show file` |
| Network & System Configuration | Configure management interface, Configure data interface, Configure password |
| Hardware & Diagnostics | `show environment`, `show interfaces`, `show version`, `show upgrade` |

#### General / Navigation

1. **Filtering Commands**
> filter `show` command output, similar to IOS pipe syntax
```bash
show command | { grep | include | exclude | begin } regular_expression
```
- `grep | include | exclude | begin` - work similar to ios cli
- regex: usual regex syntax applies but do not enclose in single or double quotes.

2. **Connecting to FXOS CLI**
> switch into the FXOS shell from FTD CLI
```bash
# run `connect fxos` to enter FXOS CLI from FTD CLI 
# enter `exit` to return to FTD CLI.
> connect fxos
```

#### File & Flash Management

1. **Copying Files to and from Flash Memory**
> copy files to/from flash memory over various protocols
```bash
copy [ /noconfirm | /noverify ] [ interface_name ] src_url dest_url
```

- disk*n*:/ - `disk0` is internal memory (boot drive) - other number is external storage
- smb:// & ftp:// & tftp:// - copy with SMB, FTP or TFTP protocol
- http[s]://[[user[:password] @]server[:port]/[path/]filename] - copy with HTTP or HTTPS protocol
- system:/[[path/]filename] - represent from system memory

2. **Deleting Files from Flash Memory**
> delete files from flash memory
```bash
# similar syntax to copy command
delete /noconfirm [ /recursive] [ /replicate] [ diskn: | flash:][ path/] filename
```

3. **show disk**
> display content of flash memory or information about file system

```bash
show { disk0: | disk1:} [ filesys | all | controller]
```
|syntax|description|
|---|---|
|disk*n*:|display content of flash memory on specified disk, enter with no number will show file system information|
|all|show content of flash memory plus file system & controller information|
|filesys|display information about the compact flash card|
|controller|display flash controller number|

4. **show file**
> display file system information or information about a specific file

```bash
show file [ descriptors | system | information filename]
```
|syntax|description|
|---|---|
|descriptors|display file descriptors|
|system|display file system information|
|information *filename*|display information about a specific file|

#### Network & System Configuration

1. **Configure Management Interface**
> configure network settings for management-interface, should be quite self-explanatory

```bash
# only default management interface supported DHCP
configure network ipv4 dhcp [ management_interface ]

# configure static IP
configure network ipv4 manual

# configure hostname for management interface
configure network hostname { name }
 
# shows management interface configuration
show network

# restore management interface to default IP address, network mask and gateway
configure network ipv4 dhcp-dp-route
```

2. **Configure Data Interface**
> configure network settings for data interface for FMC access

```bash
configure network managament-data-interface [{ ipv4 { dhcp | [ manual ip_address netmask ] [ default-gw gateway_ip ]} | nameif name | client ip_address mask-or-prefix | } interface id | disable ]
```

|syntax|description
|---|---|
|ipv4|specify IPv4 for IP address. reenter to make changes to IPv4 settings|
|dhcp|specify DHCP for IPv4 address|
|manual *ip_address* *netmask*|specify manual IP address & netmask, netmask cannot be `255.255.255.254` or `/31`|
|default-gw *gateway_ip*|specify default gateway IP address, some perks applies, check documentation|
|nameif *name*|specify name of interface|
|client *ip_address*|limit data interface access to a specific FMC on a network|
|interface *id*|specify the data interface ID to use for FMC management access, can only specify 1 data interface for FMC access|
|disable|disable interface|

3. **Configure Password**
> yeah it just pop the wizard to change password for current user, include here in case you need to change it. **Do not use the `passwd` command, it can cause file system corruption**

#### Hardware & Diagnostics

1. **show environment**
> display environment information, should be quite self-explanatory

```bash
show environment [ alarm-contact | driver | fans | power-supplies | power_consumption | voltage | temperature [ accelerator | chassis | cpu | io-hub | mother-board | power-supply ]]
```
- some model doesn't support in FTD CLI, need to connect to FXOS CLI and run `show env`

2. **show interfaces**
> display interface statistics

```bash
show interfaces [{ physical_interface | redundant number }[ . subinterface ] | interface_name | BVI id | ] [ summary | stats |  detail ]
```
|syntax|description|
|---|---|
|stats|(default) display interfaces information and statistics|
|physical_interface|(optional) identify physical interface ID e.g. `gigabitethernet0/1`|
|redundant number|(optional) identify redundant interface by ID e.g. `redundant1`|
|interface_name|(optional) identify interface by logical name|
|BVI id|(optional) display statistics for a BVI interface with BVI ID from 1-250|
|summary|(optional) show summary about an interface|
|detail|(optional) display detailed statistics for interfaces|
|subinterface|(optional) identify an integer between 1-2^32 designating a logical subinterface, tbh i also dunno what this means|

running `show interfaces` without any arguments will display statistics for all interfaces.

3. **show version**
> show version as it says but i throw in some bonus for funsies

|command|description|
|---|---|
|`show version [ system \| detail ]`|show software and other device version information|
|`show model`|show device model information|
|`show serial-number`|show device serial number|
|`show module [ id [ details \| recover \| log console]] \| all]`|show information about module installed on the device|
|`show summary`|show most commonly used information e.g. version, type, UUID|

4. **show upgrade**
> show information about system software upgrade

```bash
show upgrade { revert-info | status [ detail ] [ continuous ] }
```

- `revert-info`: show which version can be reverted to
- `status`: show status of ongoing upgrade

### **Link goes here brrrr:**
- [Cisco Firepower Threat Defense Upgrade Guide for Firepower Management Center](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/upgrade/management-center/710/upgrade-fmc-710/upgrade-threat-defense.html)
  - official FTD upgrade guide for FMC,  might not be relevant
- [Using the Command Line Interface (CLI)](https://www.cisco.com/c/en/us/td/docs/security/firepower/command_ref/b_Command_Reference_for_Firepower_Threat_Defense/using_the_FTD_CLI.html)
  - introduction to FTD CLI and how to use it
- [Cisco Secure Firewall Threat Defense Command Reference: Table of Contents](https://www.cisco.com/c/en/us/td/docs/security/firepower/command_ref/b_Command_Reference_for_Firepower_Threat_Defense.html) 
  - this leads to the full command reference
- [Logging Into the Firepower System](https://www.cisco.com/c/en/us/td/docs/security/firepower/70/configuration/guide/fpmc-config-guide-v70/logging_into_the_firepower_system.pdf) 
  - *might be outdated tho*
- [Cisco Secure Firewall Device Manager Configuration Guide, Version 10.x](https://www.cisco.com/c/en/us/td/docs/security/firepower/10-0/fdm/fptd-fdm-config-guide-10-0/fptd-fdm-get-started.html)
  - you can see sample configs and default settings here

## Upgrading FTD with FXOS
Before you start,
- download the latest FXOS image from Cisco's website and load it to USB or FTP server

1. Connect to the console port using the default password. During the first login, you will be prompted to change the password.

2. View the current FTD firmware by entering the following command:
```bash
scope firmware
show image
```

3. Download the OS image to the device:
```bash
scope firmware

# if you are downloading from USB
download image usbA:/Cisco_Secure_FW_TD_4200-7.6.4-69.sh.REL.tar

# if you are downloading from sftp or http
download image sftp://<user>@<server-ip>/Cisco/Cisco_Secure_FW_TD_4200-7.6.4-69.sh.REL.tar
download image http://<server-ip>/Cisco/Cisco_Secure_FW_TD_4200-7.6.4-69.sh.REL.tar

# Verify the download status
scope download task Cisco_Secure_FW_TD_4200-7.6.4-69.sh.REL.tar
show detail
```

4. return to firmware scope and enter auto-install mode
```bash
up
scope auto-install
install security-pack version 7.6.4-69

# system will check compatibility and prompt for confirmation twice
yes
```
The installation will take roughly 10-15 minutes, it will automatically reboot.

To monitor the upgrade process:
```bash
scope system
show firmware monitor
# wait for all component to display Upgrade-Status: Ready
```

5. Once rebooted, connect back to FTD module:
```bash
cd exit
connect ftd
```

6. Accept the EULA once you are in FTD.

Hit enter > CTRL C (CTRL+SHIFT+C in SecureCRT) to exit system initialization
```bash
You must accept the EULA to continue.

Press <ENTER> to display the EULA: ^C CTRL C to break out of the wizard

System not yet ready.  Really exit to shell? (y/n) [n]: y
```

7. Verify the FTD firmware version matches what you downloaded:
```bash
show version detail
exit
```
