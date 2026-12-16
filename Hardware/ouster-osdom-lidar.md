# Ouster Dome Lidar Sensor Setup Guide

## 1. Preparing the switch

### PoE+ Power Delivery Configuration

Ouster Dome Lidar sensors requires minimum of 30W to operate properly.

On a Cisco Catalyst PoE+ Switch (in this case, C9300-24T):

```bash
conf t
interface Gi1/0/x                   # alternatively use interface range Gi1/0/x-y for bulk config
power inline static max 30000
exit
```

### Configuring VLANs and DCHP pools

By default, osdom sensors have DHCP enabled out of the box. Use that to assign an ip address to allow for sensors discovery purpose.

To set up a new VLAN or configure an existing one:

```bash
conf t
interface vlan 100                  # you can use any vlan number
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit
```
*Run `show ip interface brief | include vlan 100` to verify the VLAN has been created successfully.*

To set up a new dhcp pool:

```bash
conf t
ip dhcp pool VLAN100_POOL
 network 192.168.1.0 255.255.255.0
 ip dhcp excluded-address 192.168.1.1
exit
```
*Run `show running-config | section dhcp` to verify the dhcp pool has been created successfully.*

#### Network Range Quick Reference

For `/28` networks (subnet mask `255.255.255.240`), each subnet provides 14 usable IP addresses. Below is a quick reference table showing the network address, usable host range, and broadcast address based on the last octet.

| Last Octet Range | Network Address (.x) | Usable Host Pool (.x to .y) | Broadcast Address (.x) |
| :--------------- | :------------------- | :-------------------------- | :--------------------- |
| .0 - .15         | .0                   | .1 - .14                    | .15                    |
| .16 - .31        | .16                  | .17 - .30                   | .31                    |
| .32 - .47        | .32                  | .33 - .46                   | .47                    |
| .48 - .63        | .48                  | .49 - .62                   | .63                    |
| .64 - .79        | .64                  | .65 - .78                   | .79                    |
| .80 - .95        | .80                  | .81 - .94                   | .95                    |
| .96 - .111       | .96                  | .97 - .110                  | .111                   |
| .112 - .127      | .112                 | .113 - .126                 | .127                   |
| .128 - .143      | .128                 | .129 - .142                 | .143                   |
| .144 - .159      | .144                 | .145 - .158                 | .159                   |
| .160 - .175      | .160                 | .161 - .174                 | .175                   |
| .176 - .191      | .176                 | .177 - .190                 | .191                   |
| .192 - .207      | .192                 | .193 - .206                 | .207                   |
| .208 - .223      | .208                 | .209 - .222                 | .223                   |
| .224 - .239      | .224                 | .225 - .238                 | .239                   |
| .240 - .255      | .240                 | .241 - .254                 | .255                   |

### Assign ports to VLAN

To assign ports to the newly created VLAN:

```bash
conf t
interface range Gi1/0/x-y
 switchport mode access
 switchport access vlan 100
 no shutdown
exit
```
*Run `show run | section interface` to verify the config has been applied correctly.*

*Run `show ip dhcp binding` to see the exact assignment of ip address to ports.*

## 2. Preparing the client

### Install Ouster Studio

Download and install [Ouster Studio](https://www.ouster.com/products/software/ouster-studio).

### Allow Ouster Studio through the firewall

Firewall might blocked sensor discovery or video stream from the sensors. To mitigate this issue, disable the firewall using the following method.

**Possible reason**: Ouster sensors use TCP port 7501 (`_roger._tcp`) to transmit data stream, that might get blocked by firewall if not excluded.

### On Windows

Search windows for `Allow an App through Windows Firewall`.

![Control Panel](./assets/ouster-firewall-allow-app.png)

Add Ouster Studio to the list from `Allow another app` in this interface.

Usually the path is `C:\Users\$username\AppData\Local\Programs\ouster-studio\Ouster Studio.exe`

### On Linux

Disable through command line or use GUI application like gufw to disable.

```bash
# Disable via command line
sudo ufw disable
```

## 3. Preparing the sensors

Connect the PoE Splitter to the sensors then connect the device to configured ports on the PoE switch.

Make sure the indicator light on the sensor's ethernet port is lit up.

## 4. Configure and visualize the sensor

Connect the client (laptop or PC) to the same VLAN as the sensors.

Open Ouster Studio and wait for the sensors to appear under the device list.

Click on `Configure and Visualize` to load the live image viewer.

*P/S: It might take a few minutes for the sensors to fully initialized. Please wait a few minutes until the status changed to `RUNNING` under the sensor tab.*

### Troubleshooting IP Address Exhaustion

With a small IP range (e.g., 14 IPs) and frequent client device changes, stale DHCP bindings can quickly exhaust available addresses.
The `clear ip dhcp binding` command is crucial to free up these IPs.

#### Clearing DHCP Bindings
1.  **Clear all dynamic bindings:** This is usually the fastest way to refresh the pool when swapping devices.
    ```bash
    clear ip dhcp binding *
    ```
2.  **Verify:** Confirm bindings are cleared and your device can now apply for a new IP.
    ```bash
    show ip dhcp binding
    ```

## 5. Things to look out for
If you need to operate multiple sensors at the same time, configure the switch with separate VLANs and assign each sensor to its own VLAN. This allows each sensor to function independently and prevents image glitches or interference. Make sure each client device is connected to the correct VLAN to view the intended sensor stream.

If more than one sensor is powered on and connected to the same network, Ouster Studio may display a static or glitched image instead of a live stream. To avoid this, only power on one sensor per VLAN unless using the VLAN separation method above.

Currently, neither the web interface nor Ouster Studio provides uptime information, so burn-in status cannot be verified.
