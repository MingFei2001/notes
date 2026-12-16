# Meraki AP to Catalyst (C9800 WLC) Conversion Guide

Steps to set up a C9800 WLC and the MR switch so Meraki-mode APs join and convert to controller-managed Catalyst APs.

You will need to configure a few things first:

- IP DHCP pool and domain name
- Dedicated VLAN for APs and WLC
- SVI interface for the VLAN
- WLC IP address and IP route to WLC if needed

## Config on MR Switch

Create the subnet for AP to join later.

```shell
# Create Vlan for AP subnet
vlan 850
  name AP_Project

# Configure SVI
interface Vlan850
  ip address 10.10.50.254 255.255.255.0

# Assign DHCP pool with option 43
ip dhcp pool AP_Project
  network 10.10.50.0 255.255.255.0
  dns-server 8.8.8.8
  default-router 10.10.50.254
  domain-name example.com
  option 43 hex f1040a0a3203

# Exclude WLC from DHCP pool
ip dhcp excluded-address 10.10.50.3

# Set route from AP to WLC
ip route 10.10.50.0 255.255.255.0 10.10.50.3
```

Option 43 is usually not needed when the APs sit in the same subnet as the WLC — they will find it via broadcast. In some edge cases, though, adding it makes discovery and conversion noticeably faster, so it is included here.

### How the option 43 string is formed

Think of the option 43 string as a note the DHCP server hands to each AP saying "your controller lives here". It is just the WLC's IP address written in hex, wrapped with two small markers. It always starts with `f1` (Cisco's code for "WLC address"), then `04` (meaning one IP address follows), then the four parts of the WLC IP converted to hex. For our WLC at 10.10.50.3 that is 10 → `0a`, 10 → `0a`, 50 → `32`, 3 → `03`, so the full string is `f1040a0a3203`. If the WLC IP ever changes, only the last eight characters need to be updated.

## Config on WLC

If rebuilding from scratch, factory reset first. Answer `no` at the initial configuration dialog, then `enable`.

```shell
write erase
reload
```

1. Align AP vlan and set up web gui for sake of our sanity.
  ```shell
  hostname WLC

  ip http-server
  ip http authentication local
  ip http secure-server

  vlan 850

  interface vlan 850
    ip address 10.10.50.3 255.255.255.0
    no shutdown

  interface TwoGigabitEthernet0/0/0
   switchport access vlan 850
   switchport mode access
   negotiation auto
   no snmp trap link-status
   no shutdown
  ```
2. Set the wireless management interface.
  ```shell
  wireless management interface Vlan850
  ```
3. Set the country code. `ap country SG` fails with `% 802.11bg/802.11a  Network must be disabled`, so shut down the radios first. Skip the 6 GHz lines if the CLI rejects them.
  ```shell
  ap dot11 24ghz shutdown
  ap dot11 5ghz shutdown
  ap dot11 6ghz shutdown
  ap country SG
  no ap dot11 24ghz shutdown
  no ap dot11 5ghz shutdown
  no ap dot11 6ghz shutdown
  ```
4. Check the clock. DTLS validates certificate dates against the WLC clock, so a wrong date blocks the AP join. `clock set` is run from `WLC#`, not config mode.
  ```shell
  show clock detail
  show ntp status
  clock set 14:30:00 11 November 2026
  ```
5. Save and verify.
  ```shell
  end
  write memory
  show wireless country configured
  show clock detail
  show ap summary
  ```

Once the WLC is reachable at 10.10.50.3 on any of its ports, you are done on the WLC side. Plug the APs into VLAN 850 and they will take care of the rest:

Each AP picks up an IP from the DHCP pool, finds the WLC (via broadcast or the option 43 hint), and joins it. The WLC then pushes the correct image to the AP and converts it to a controller-managed AP.

Expect each AP to reboot once or twice during this process — it usually takes 5–10 minutes, so give it time before troubleshooting. Use the QA commands below to confirm the APs have joined and are running the right image.

## Verifying the AP Adoption

```shell
# do a line count to see how many AP are adopted
show wireless stats ap join summary | count 0
```

### QA Command

```shell
show ap config general | i AP Serial Number|Cisco AP Identifier
show ap uptime
show ap image
show ap summary
```

## Troubleshooting

APs not joining the WLC:

1. Country code was `US`, needed `SG`.
2. Check the clock — a wrong WLC date blocks the join (see Config on WLC, step 4).
3. Check join status. Empty output means no CAPWAP join request has reached the WLC.
  ```shell
  show wireless stats ap join summary
  ```
4. Check AP discovery. Same VLAN is not enough. The AP needs DHCP option 43, DNS, or a static controller IP.

## Notes

- `wireless country SG` is not valid on 17.18. Use `ap country SG`.
- `clock set` is an EXEC command, not a config command.
- No local user was configured (lab). SSH and GUI login need `username admin privilege 15 secret <password>`.
- The Day 0 rebuild was done on VLAN 851 (10.10.51.3, option 43 `f1040a0a3303`). Same steps, swap the VLAN and IP.

## References

- [Configure DHCP OPTION 43 for Lightweight Access Points - Cisco](https://www.cisco.com/c/en/us/support/docs/wireless-mobility/wireless-lan-wlan/97066-dhcp-option-43-00.html)
- [Solved: Re: 9174i Not Joining 9800 WLC - Cisco Community](https://community.cisco.com/t5/wireless/9174i-not-joining-9800-wlc/m-p/5373085)
- [Troubleshooting and diagnostics | Troubleshooting | Cisco Wireless 9174I Series Wi-Fi 7 Access Point Hardware Installation Guide - Cisco](https://www.cisco.com/c/en/us/td/docs/wireless/access_point/cw917x/c9174I/b-hig-cw9174i/troubleshooting/troubleshooting-and-diagnostics.html)
- [Cisco Wireless CW9174 Series Access Point Deployment Guide - Cisco](https://www.cisco.com/c/en/us/td/docs/wireless/access_point/technical-reference/cw9174-dg.html)
