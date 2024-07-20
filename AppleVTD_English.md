## Overview

The purpose of this article is to talk about the features of ***AppleVTD*** and how to enable it properly under *Hackintosh*.

## Requirements

| Devices | |
| :--------- | :--------------------------- |
| Motherboards | Motherboards that support ***Intel VT-d*** |
| CPU | Compatible with ***Intel VT-d*** CPU |
| macOS Versions | macOS Monterey and newer |

## AppleVTD and [DriverKit](https://developer.apple.com/documentation/driverkit) 

### AppleVTD

AppleVTD is Apple Virtualisation, the main functionality of which is provided by Intel VT-d. It allows the use of [VT-d] for Apple-native hardware. It provides DMA remapping policies for Apple native hardware using the [DriverKit](https://developer.apple.com/documentation/driverkit) driver.

* Starting with macOS Monterey, Thunderbolt controllers require this feature to be enabled.
* Starting with macOS Ventura, network adapters can use this feature.

### [DriverKit](https://developer.apple.com/documentation/driverkit)

DriverKit builds drivers that run in "user space" rather than as "kernel extensions", which improves system stability and security.

> * But does it really improve system stability? In fact, no. Most of DriverKit's drivers are **extremely** unstable. Moreover, DriverKit runs at the user level, which theoretically does not lead to Kernel Panic, but once it crashes, it will crash the DriverKit framework, and the crash log after the crash is not clear, making it difficult to troubleshoot the problem.

Another purpose of DriverKit** is to pave the way for Apple Silicon**. For example, the Apollo Thunderbolt driver and the Blackmagic Design driver are DriverKit drivers on Apple Silicon Macs, while they remain kernel extensions on Intel-powered Macs.

## Enabling AppleVTD

### I: Enable VT-d in BIOS/UEFI

### II: Configure Quirks in OpenCore

1. Mount the EFI partition
2. open *config.plist* from the EFI/OC directory
3. in the Kernel - Quirks option
   * DisableIoMapper: to enable AppleVTD, disable this option
   * DisableIoMapperMapping (macOS 13.3 and later only): Enable this option when you meet any of the following conditions
     * With **16G** or more RAM
     * Nucleus is enabled
     * When your DMAR table contains one or more Reserved Memory Regions. For details on DMAR tables and Reserved Memory Regions, see [Fix DMAR Tables]().
   ! [Quirks](https://github.com/Fu-Yuxuan-hub/General-EFI-for-H610-B660-Z690-B760-Z790/assets/74492520/3863af7d-2ca7-4978-967b- d84687535b0e)
4. remove `dart=0` from boot-args in config.plist
5. Save *config.plist*.

### Three: Reboot

At this point, only some computers should be able to enable AppleVTD properly. you should continue reading this article to enable AppleVTD properly.

## Repairing the DMAR Table

There are two scenarios we need to discuss in this section of fixing the DMAR table.

* PCs with Intel 12th generation processors (600 series motherboards) and newer configurations, **and without core graphics enabled **.
* PCs with Intel 11th generation processors (500 series motherboards) and earlier configurations, PCs with Intel 12th generation processors (600 series motherboards) and newer configurations, ** and with Nucleus enabled **.

If you are in the first category, congratulations, your AppleVTD should have been enabled correctly; if you are in the second category, please continue reading this article to fix your DMAR table.

### One: Extracting the native DMAR table

The first step is to extract the native DMAR table. You can use MaciASL to extract DMAR table directly. 

1. open [MaciASL](https://github.com/acidanthera/MaciASL)
2. Click on the File - Get from ACPI option to open the DMAR table.
   Open the DMAR table by clicking on the File - Get from ACPI option. [ACPI_DMAR](https://user-images.githubusercontent.com/74492520/220623582-eedef6a3-3945-4fbe-9ec0-3d646ba5a8b5.png)

### II: Removing Reserved Memory Regions

After obtaining the DMAR table, the next step is to delete the Reserved Memory Regions.

1. Locate the sections with Reserved Memory Region and delete them.

   **Note**: The two blank lines under Reserved Memory Region need to be deleted as well.

   ! [Remove_Reserved_Memory_Regions](https://user-images.githubusercontent.com/74492520/220623679-36149499-44fa-4431-9231-a4efbe9845b7 Remove_Reserved_Memory_Regions]( .png)

   2. Click File - Save As in the upper left corner, select ACPI Machine Language Binary in the File Format option, and rename it to ***SSDT-DMAR***.

### III: Enabling SSDT

The next step is to enable the modified ***SSDT-DMAR***. 

1. Mount the EFI partition
2. Copy SSDT-DMAR.aml to the EFI/OC/ACPI directory. You will also need to add the same ACPI entry in ACPI>Add in config.plist
   ! [SSDT-DMAR](https://user-images.githubusercontent.com/74492520/220623754-5778fe21-22b2-4d2a-862d-db37980107ca.png)
3. Save your config.plist

### IV: Deleting the original DMAR table

The next step is to delete the native DMAR table to prevent it from loading and instead use the repaired version of the DMAR table. 

1. Open config.plist in the EFI/OC directory using any editor.
2. Add the DMAR to TableSignature under the ACPI>Delete section of config.plist and enable this.
   ! [Drop_DMAR](https://user-images.githubusercontent.com/74492520/220623816-f063cd72-0090-4a8e-82ce-707d34a86c74.png)
3. save your config.plist

### V: Restart