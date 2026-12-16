# Route
> How to add a route in windows

## Print existing routes

```powershell
route print
```
It will show the existing routes on your system along with other network information.

## Adding a route
1. Open your terminal as an administrator (terminal dropdown > Run as administrator):

2. Run the following command:
    ```powershell
    route -p ADD [network range] mask [subnet mask] [interface IP or gateway]
    ```
    `-p` makes it persistent, the config will survive a reboot.

3. Reboot if necessary.

---
####  Example:

```powershell
route -p ADD 192.168.1.0 mask 255.255.255.0 192.168.1.1
```
this route add the network of 192.168.1.0 with a subnet mask of 255.255.255.0 and a gateway of 192.168.1.1.
