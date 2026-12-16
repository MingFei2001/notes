# Cisco N9K ACI Leaf Firmware Upgrade/Downgrade Guide
> This method allow us to bypass the 40% storage limits in ACI switches.

```bash
# The system deletes your uploaded image when the storage space utilization exceeds 40%.
# if you can not see the image when you upload the image to the /bootflash folder.
# Please apply the workaround before uploading the image.
touch /tmp/install_in_progress

# Copy the firmware from USB to bootflash
cp /usb/usb1/aci-n9000-dk9.16.0.7e-cs_64.bin /bootflash/
clear-bootvars.sh
setup-bootvars.sh aci-n9000-dk9.16.0.7e-cs_64.bin
setup-clean-config.sh -k

# Verify the boot variables is pointed at the correct filename
cat /mnt/cfg/0/boot/grub/menu.lst.local
cat /mnt/cfg/1/boot/grub/menu.lst.local
sync

reload
```

**But you still need to contact Cisco support for the BIOS upgrade/downgrade as only they can generate the root password needed for BIOS upgrade/downgrade.**
