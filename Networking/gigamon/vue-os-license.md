# Gigamon Vue OS License Installation Guide

This guide provides step-by-step instructions for installing a license on Gigamon Vue OS.

## 1. Obtain Your License Key

1. **Request the Entitlement ID** from whoever placed the order.
2. **Contact Gigamon Support** with the Entitlement ID to request the full license key.
3. **Receive the License Key** from Gigamon Support.

The key will look similar to the following example:

   ```
   LK2-GVOS-XXXX-XXXX-XXXX-XXXX-XXXX-XXXX-XXXX-XXXX-...
   ```

> **Important:**  
> Before proceeding, verify that all device information (such as serial number and box ID) is correct and matches the details provided to Gigamon Support. Incorrect information may result in license installation failure or invalidation.


## 2. Prepare the Device

1. **Log in** to your Gigamon Vue OS device via SSH or console.
2. Enter configuration mode:
   ```
   conf t
   ```

3. **Check the Serial Number**:
   ```
   show chassis
   ```
   - Note the serial number from the output.

4. **Check for Existing Box ID**:
   ```
   show chassis box-id
   ```
   - If no Box ID is set, proceed to the next step.

5. **Set the Box ID** (if not already set):
   ```
   chassis box-id 1
   ```

6. **Link the Box ID to the NIC Card**:
   ```
   card all box-id 1
   ```

## 3. Install the License

1. **Install the License Key**:
   ```
   license install box-id 1 key <your-license-key>
   ```
   - Replace `<your-license-key>` with the key provided by Gigamon Support.

2. **Install Additional Licenses** (if applicable):
   - Repeat the above command with each additional license key.

## 4. Verify License Installation

1. **Check License Status**:
   ```
   show license
   ```
   - A successful installation will display output similar to:
     ```bash
     gigamon-391720 # show license
     ---------
     Box 1
     ---------
     Chassis-Feature  Parameters  Start Date  Expiration Date     Type   
     --------------------------------------------------------------------
     ADV_FEATURES     -           2025/07/08  2026/07/07       Commercial
     GVOS             -           2025/07/08  2026/07/07       Commercial
     ```

## 5. Support

If you encounter any issues during the installation process, contact Gigamon Support for assistance.