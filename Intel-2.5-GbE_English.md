## Intel 2.5 GbE

### Various IDs

Before we start, we need to know some information (ie. Vendor ID, Device ID, Subsystem ID, Subsystem Vendor Id) on my specific device

* Subsystem ID: Picked by the vendor.
* Subsystem Vendor ID: May or may not be the same as the Vendor Id, and is also registered with the PCI SIG.
* Device ID: It is assigned by the device vendor.
* Vendor ID(VID): A **vendor ID** is a unique number assigned to each piece of computer hardware. The vendor ID helps a computer identify the hardware being installed in the computer. Most vendor IDs start with 0x, like 0x8086 or 8086. Other vendor IDs may be the first few letters of the company's name or an abbreviation.
* Revision ID: Every historical version has a unique revision ID.

Like this:

```
PCI\VEN_uuuu&DEV_vvvv&SUBSYS_wwwwxxxx&REV_yy\zzzzzzzzzzzz
```

where,
**uuuu** is the Vendor Id 
**vvvv** is the Device Id 
**wwww** is the Subsystem Id 
**xxxx** is the Subsystem Vendor Id 
**yy** is the revision
**zzzzzzzzzzzz** is a unique hash code provided by Windows. This allows you to differentiate 2 (or more) identical boards in the same system

### Flashing a custom Firmware

* See [[Gigabyte Z490 Vision G Intel I225-V Fix for macOS Monterey and newer](https://github.com/5T33Z0/Gigabyte-Z490-Vision-G-Hackintosh-OpenCore/blob/main/I225-V_FIX.md#option-2-flashing-a-custom-firmware)](https://github.com/5T33Z0/Gigabyte-Z490-Vision-G-Hackintosh-OpenCore/blob/main/I225-V_FIX.md#option-2-flashing-a-custom-firmware)