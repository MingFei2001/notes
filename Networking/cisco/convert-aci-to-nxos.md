# Cisco N9K ACI Leaf — Convert ACI Boot Mode back to NX-OS

Steps to flip an N9K leaf out of ACI boot mode and back to standalone NX-OS. Reformats the file system, so the first boot is slow — subsequent reloads are normal speed.

**p/s: you can delete the ACI image from bootflash first to free up space, not required though**

## Conversion Steps

1. Reload the switch.
  ```shell
  switch# reload
  ```
2. During boot, break into the loader prompt.
  ```shell
  Ctrl-C
  loader>
  ```
3. Set the boot process to stop at the boot prompt.
  ```shell
  loader> cmdline recoverymode=1
  ```
4. Boot the active supervisor with the NX-OS image.
  ```shell
  loader> boot nxos.9.2.3.bin
  ```
  **p/s: if the image isn't in bootflash, it'll drop back to loader — boot a different image already on bootflash, tftpboot, or boot off USB instead**

5. Reset the file system to NX-OS partitioning (also wipes the ACI image).
  ```shell
  switch(boot)# init system
  ```
6. Load the NX-OS image.
  ```shell
  switch(boot)# load-nxos
  ```
7. Copy the NX-OS image to bootflash and set the boot variable.
  ```shell
  # TFTP
  switch# copy tftp://<tftp-server-ip>/<nxos-image> bootflash:

  # or USB
  switch# copy usb1:<nxos-image> bootflash:

  switch# configure terminal
  switch(config)# boot nxos bootflash:<nxos-image>
  switch(config)# copy running-config startup-config
  switch(config)# end
  ```
8. Wait ~15-20 min for the system controllers to come up — this is the slow, reformatting boot.
9. Confirm the supervisor and controllers are active, then log in and verify NX-OS is running.
  ```shell
  switch# show module
  ```
  **p/s: dual-sup systems — repeat steps 3-6 on the standby sup too**

## Troubleshooting

> `!!Fatal error!! Can't reserve space for RPM repo` — start over from step 1. After step 3, run `cmdline init_system` instead, then go straight to step 4. It'll boot straight into NX-OS, skipping the `switch(boot)#` prompt.

> Device comes up as `bash-4.2#` instead of `switch#` — power cycle, get back to `loader>`, and boot NX-OS via TFTP or USB instead:
  ```shell
  # TFTP method
  loader> set ip 192.0.2.10 255.255.255.0
  loader> set gw 192.0.2.1
  loader> boot tftp://<tftp-server-ip>/<nxos-image>

  # USB method
  loader> dir
  loader> boot usb1:/<nxos-image>
  ```
  `init system` wipes existing config, so the TFTP method needs the IP/gateway set manually first.

## Reference

- [Convert a N9000 Series switch back to NX-OS — Cisco](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/106x/upgrade/cisco-nexus-9000-series-nx-os-software-upgrade-and-downgrade-guide-106x/convert-from-nx-os-to-aci-boot-mode-and-from-aci-back-to-nx-os-boot-mode-/convert-an-n9000-series-switch-back-to-nx-os.html)
