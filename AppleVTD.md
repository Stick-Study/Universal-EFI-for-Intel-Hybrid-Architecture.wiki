## Overview

From macOS Monterey, Apple's native hardware requires VT-d to provide a DMA remapping strategy. Aiming to enable Network Adapters and Thunderbolt. 
> For example: *Aquantia 10GbE* and *Intel 2.5GbE* require this.

## Requirements

| Device | |
| -- | -- |
| Motherboard | VT-d supported motherboard |
| CPU | Intel VT-d compatible CPU. Generally, from the year 2012 and later. |

Enabling AppleVTD requires the following (every single item below is necessary):
1. Kernel --> Quirks --> DisableIoMapper --> disabled (affects macOS only)
2. ACPI --> Add --> [SSDT-DMAR.aml](https://github.com/Fu-Yuxuan-hub/General-EFI-for-H610-B660-Z690-B760-Z790/wiki/AppleVTD#fixing-dmar-table) --> enabled **(IF NEEDED)** (affects all operating systems)
3. ACPI --> Delete --> [Drop DMAR](https://github.com/Fu-Yuxuan-hub/General-EFI-for-H610-B660-Z690-B760-Z790/wiki/AppleVTD#step-4-dropping-the-native-dmar-table) --> enabled **(IF NEEDED)** (affects all operating systems)
4. BIOS Setup --> VT-d --> Enabled

**The following is the detailed operation**

## Enabling AppleVTD

### STEP 1: Enable VT-d in BIOS/UEFI
1. On your target machine, boot the system into BIOS.
2. Under BIOS, find Intel VT-d. On some machines, the name can be simply VT-d. On a few server motherboards, the option is hidden under Northbridge or Chipset Tab.
3. Set VT-d to Enabled.
4. Restart your system and boot into macOS.

### STEP 2: Configure Quirks

1. Mount your ESP
2. Open your *config.plist* from the EFI/OC directory.
3. Disable ***DisableIoMapper*** quirk in the Kernel section.
![DisableIoMapper](https://user-images.githubusercontent.com/74492520/219931914-fcb60875-9dcf-44d5-84bb-f164dc4c14a9.png)
4. Remove `dart=0` from boot-args key under the 7C436110-AB2A-4BBB-A880-FE41995C9F82 UUID list in NVRAM section of your config.plist.
5. Save your *config.plist*

### STEP 3: Restarting your System
After performing all the above steps, restart your system for the applied changes to take effect. It is recommended to twice at least. You should have VT-d enabled now.

**NOTE**: 
If you do not see AppleVTD or have a network issue, you need to [fix your DMAR Table](https://github.com/Fu-Yuxuan-hub/General-EFI-for-H610-B660-Z690-B760-Z790/wiki/AppleVTD#fixing-dmar-table).
> From Intel 600 series motherboard, it found that there is no *Reserved Memory Region* in DMAR, only IOAPIC. 

## Fixing DMAR Table

On a few systems (typically Desktops with less than 64GB and Laptops with less than 16GB of memory), when you enable VT-d which is required for some major functioning of a few particular devices such as Antelope Audio Interface and other Thunderbolt capable Devices, and a few Ethernet Cards, the system starts acting weird and all of a sudden, the network devices no longer work including Ethernet and WiFi. When checking the Devices in System Preferences>Network, the network adapters are in a loop, infinite link-up and link-down but never connect. In addition, the WiFi can be disrupted if you enable additional devices in BIOS (such as IGPU).

From OpenCore Documentation (DisableioMapper section)

"Misconfigured IOMMU in the firmware may result in broken devices such as ethernet or Wi-Fi adapters. For instance, an ethernet adapter may cycle in link-up link-down state infinitely and a Wi-Fi adapter may fail to discover networks. Gigabyte is one of the most common OEMs with these issues."

Such issues were seen on systems running Big Sur and later. To overcome this issue, a user @yosoyoco came up with a fix and the idea was to fix the DMAR Table by removing the reserved memory regions from the native OEM DMAR Table, and then further dropping the OEM DMAR Table, and using the fixed DMAR Table, with the removed reserved regions. Although, this fix is required for the systems (mostly consumer Desktops and a fewer Laptops) running Big Sur and Later, a few users have reported such issues on Catalina and prior too.

### STEP 1: Extracting Native ACPI Tables

The very first step is to extract the native ACPI Tables. You can directly use MaciASL to extract the DMAR Table. Follow the steps below to extract the DMAR Table using MaciASL.

1. Download [MaciASL](https://github.com/acidanthera/MaciASL).
2. Extract the MaciASL and move it to the Applications folder.
3. Open MaciASL
4. Open the DMAR Table using File>New From ACPI option and then select the DMAR
![ACPI_DMAR](https://user-images.githubusercontent.com/74492520/220623582-eedef6a3-3945-4fbe-9ec0-3d646ba5a8b5.png)
5. Go to File and then select Save As option.
6. A dialogue box will appear asking for the location and the file format to save the file. Select the location of your choice and select ACPI Machine Language Binary in the File Format option.
7. Click on Save.

### STEP 2: Remove Reserved Memory Regions

Once you have obtained the DMAR Table, the next step is to remove the Reserved Memory Regions. To remove the reserved memory regions, follow the steps below.

1. Open the DMAR.aml file using MaciASL. 
2. Find the Memory Regions and delete them. 
![Remove_Reserved_Memory_Regions](https://user-images.githubusercontent.com/74492520/220623679-36149499-44fa-4431-9231-a4efbe9845b7.png)
3. Click on compile button and look for errors in the Compiler Summary. If there's an error, fix it and again click on Compile.
4. Save the changes to the SSDT using File>Save option.

### STEP 3: Installing the SSDT

The next step is to install the fixed DMAR SSDT. Follow the steps below to install the SSDT.

1. Mount your ESP
2. Copy SSDT-DMAR.aml to EFI/OC/ACPI directory. You'll also need to add the ACPI entry for the same in ACPI>Add section of your config.plist.
![SSDT-DMAR](https://user-images.githubusercontent.com/74492520/220623754-5778fe21-22b2-4d2a-862d-db37980107ca.png)
3. Save your config.plist

### STEP 4: Dropping the Native DMAR Table

The next step is to drop the native DMAR Table to prevent from loading and instead use the fixed version of the DMAR Table. Follow the steps below to drop the native DMAR Table.

1. Open your config.plist using any editor from the EFI/OC directory.
2. Add DMAR into the TableSignature key under ACPI>Delete section of your config.plist and also enable the entry.
![Drop_DMAR](https://user-images.githubusercontent.com/74492520/220623816-f063cd72-0090-4a8e-82ce-707d34a86c74.png)
3. Save your config.plist

### STEP 5: Restarting your System

After performing all the above steps, restart your system for the applied changes to take effect. It is recommended to reset NVRAM twice at least. The network adapters should be stable now.

## Verifying AppleVTD

After restarting, the final step is to check and verify the AppleVTD function, whether it is loading under macOS or not. Follow the steps below to verify AppleVTD.

### STEP 1: Download and open [IOReg](https://github.com/utopia-team/IORegistryExplorer).

Verify the AppleVTD property. The AppleVTD property is located under the *AppleACPIPlatformExpert* node.
![IOReg_AppleVTD](https://user-images.githubusercontent.com/74492520/219931829-cb2a3b1c-68c9-4d0e-810f-a13ff3e85f41.png)
**NOTE**: 
If it still does not work, you need to add [***SSDT-DMAC***](https://github.com/Fu-Yuxuan-hub/General-EFI-for-H610-B660-Z690-B760-Z790/wiki/AppleVTD#dmac-direct-memory-access-controller)

## DMAC (Direct Memory Access Controller)

If AppleVTD is still not working, adding a DMAC device via *SSDT-DMAC* might resolve this issue. It's supposed to exist so that macOS can access all memory regions in order for AppleVTD to work. However, AppleVTD works fine without injecting DMAC xin most cases, so it's not common.

<details>
<summary>DMAC is present in the following SMBIOS variants:</summary>
<pre><code>iMac: 5,1 to 20,x
iMacPro1,1
MacBook: 1,1 to 9,1
MacBookAir: 1,1 to 9,1
MacBookPro: 1,1 to 16,1
MacMini: 1,1 to 8,1
MacPro: 1,1 to 7,1
Xserve: 1,3 to 3,1;
</code></pre>
</details>

### STEP 1: Add SSDT-DMAC

**SSDT-DMAC**:
```
//Add DMAC
DefinitionBlock ("", "SSDT", 2, "OCLT", "DMAC", 0)
{
    External(_SB.PCI0.LPCB, DeviceObj)
    Scope (_SB.PCI0.LPCB)
    {
        Device (DMAC)
        {
            Name (_HID, EisaId ("PNP0200"))
            Name (_CRS, ResourceTemplate ()
            {
                IO (Decode16,
                    0x0000,             // Range Minimum
                    0x0000,             // Range Maximum
                    0x01,               // Alignment
                    0x20,               // Length
                    )
                IO (Decode16,
                    0x0081,             // Range Minimum
                    0x0081,             // Range Maximum
                    0x01,               // Alignment
                    0x11,               // Length
                    )
                IO (Decode16,
                    0x0093,             // Range Minimum
                    0x0093,             // Range Maximum
                    0x01,               // Alignment
                    0x0D,               // Length
                    )
                IO (Decode16,
                    0x00C0,             // Range Minimum
                    0x00C0,             // Range Maximum
                    0x01,               // Alignment
                    0x20,               // Length
                    )
                DMA (Compatibility, NotBusMaster, Transfer8_16, )
                    {4}
            })
            Method (_STA, 0, NotSerialized)
            {
                If (_OSI ("Darwin"))
                {
                    Return (0x0F)
                }
                Else
                {
                    Return (Zero)
                }
            }
        }
    }
}
```
**NOTE**:<br> 
In DSDT, search for: `PNP0200` or `DMAC`<br>
If missing, add this (export as .aml)<br>
⚠️ When using this patch, ensure that the ACPI path of the LPC Bus (LPC or LPCB) used in the SSDT is consistent with the one used in your system's DSDT.

### Verifying that the patch is working
1. Incorporate SSDT-DMAC.aml in your EFI's ACPI folder and config.plist.
2. Restart your system
3. Open IOReg and search for DMAC
4. If the Device is present, it should look like this. The array "IODeviceMemory" should contain further entries and data:
![IOReg_DMAC](https://user-images.githubusercontent.com/74492520/219932813-1614e450-eb97-4b25-a28a-6f12ef33e1fe.png)
