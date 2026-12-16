# UCS C240 M8: F1004 RAID controller inoperable (SPDM authentication failed)

UCS C240 M8SX shows fault F1004 on MRAID1 and MRAID2. Cause: the CIMC clock is behind the certificate date. Fix: sync CIMC time via NTP.

## Symptom
- CIMC shows two critical F1004 faults, one per RAID controller.
- Reseating the controllers, power draining and rebooting CIMC do not clear them.

![F1004 faults](./assets/f1004-faults.png)

- The CIMC CLI shows the real reason:

```shell
/chassis # show storageadapter detail
PCI Slot MRAID1:
    Health: Severe Fault
    Controller Status:
SPDM Authentication Failed
```

- The M.2 boot controller (`MSTOR-RAID`) stays `Good`.

## Cause
- Cisco defect CSCwr46765.
- The CIMC clock is earlier than the certificate date, so SPDM authentication fails.
- The controllers are marked `Severe Fault` / inoperable.
- Not a hardware fault.

![CIMC clock](./assets/cimc-clock.png)

![CIMC certificate](./assets/cimc-certificate.png)

## Fix
1. On a Catalyst switch connected to the server, make the switch an NTP server:

```shell
ntp master 4
```

2. In CIMC, go to Management Network > Settings > NTP Properties. Enable NTP, set Server 1 to the switch IP and save.

![CIMC NTP settings](./assets/cimc-ntp-settings.png)

3. Reboot CIMC.
4. After CIMC syncs, check that the time is correct and the F1004 faults are gone.

**p/s: `ntp master 4` serves the switch's own clock. Set the switch time first (`clock set`), otherwise CIMC syncs to the wrong time.**

## Status
- CIMC time corrected after reboot; faults cleared.

## Reference
- Cisco defect CSCwr46765
- Fault: `fltStorageControllerInoperable` (F1004)
