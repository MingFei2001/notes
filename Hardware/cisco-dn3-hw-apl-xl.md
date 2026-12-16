# DN3-HW-APL-XL Setup Guide

## Reference
- [Front and rear panels](https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center/3-2-x/install_guide/3rdgen/cisco-catalyst-center-32x-3rdgen-install-guide/g_review_appliance_features_2_x_x_3rdgen/c_front_and_rear_panels_3rdgen.html)
- [Cisco Catalyst Center Upgrade Guide](https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/dna-center/upgrade/b_cisco_catalyst_center_upgrade_guide.html)

## Available Ports
Port numbers below follow the callouts in the rear panel figure in the first reference above.

### Primary Interfaces
- Port 1 & 4. Enterprise Port (10G):
  - identified as Network Adapter 1 in **Maglev**
  - primary on port 1 (callout 1); secondary on port 4 (callout 4)
  - mainly used to connect to enterprise network
- Port 2 & 3. Intracluster Port 

### Secondary Interfaces
- 10. Management Ports (1G/10G): 
  - identified as Network Adapter 3 in **Maglev**
  - primary management interface

- 11. Internet Ports (1G/10G): 
  - identified as Network Adapter 4 in **Maglev**
  - connecting to internet when not possible to do so thru enterprise port

- 12. CIMC Port (1G):
  - embedded port on the chassis; reserved for out-of-band management
  - enable browser access to CIMC web GUI when given ip address

## For our use case
use port 4 for enterprise port to connect to Catalyst Center GUI;

use port 12 to connect to CIMC web GUI;
