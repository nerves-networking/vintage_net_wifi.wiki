Device                  | Linux driver | Firmware       | Frequency | Soft AP? | WPA3? | Mesh? | Notes
 ---------------------- | ------------ | -------------- | --------- | -------- | ----- | ----- | ------
Edimax EW7811Un         | rtl8192c     |                | 2.4 GHz   | Maybe?   |       |       | 
TPLink WN725N           | r8188eu      | (A) RTL_81XX   | 2.4 GHz   | No       |       |       | 
Tenda W311MI            | mt7601u      |                | 2.4 GHz   | No       |       |       | 
Tenda W311M             | mt7601u      |                | 2.4 GHz   | No       |       |       | 
AmazonBasics            | mt7601u      |                | 2.4 GHz   | No       |       |       | 
MCM Electronics RT5370  | rt2800usb    |                | 2.4 GHz   | Yes      |       |       | 
CanaKit                 | rt2800usb    |                | 2.4 GHz   | Yes      |       |       | 
TPLink Archer T2U       | ?            | ?              | 2.4/5 GHz | ?        |       |       | 
Broadcom 43430 (RPi3B)  | brcmfmac     | (B)            | 2.4 GHz   | Yes      |       |       | 
Broadcom 43455 (RPi3B+) | brcmfmac     | (B)            | 2.4/5 GHz | Yes      |       |       | 
WiLink WL1835 (BBGW)    | wl18xx       | (A) TI_WL18XX  | 2.4 GHz   | ?        |       | Yes   | 
WiPi                    | rt2800usb    | RT 5390/5370   | 2.4 GHz   | Yes      |       |       | 
GRiSP 2                 | rtl8188eu    | (A) RTL_81XX   | 2.4 GHz   | No       | No    | No    | Requires WEXT

## Firmware

WiFi modules almost universally require the Linux kernel driver to load a large binary blob to work. Several projects
do the hard work of tracking them down since WiFi module vendors don't always make these easy to get. Match the values
in the column of interest above with sections below to find out what to add to your `nerves_defconfig`.

### "A" - The Linux Firmware package

Add the following to your `nerves_defconfig` and replace the `"*"` below with the text that follows the "A" above.

```
BR2_PACKAGE_LINUX_FIRMWARE=y
BR2_PACKAGE_LINUX_FIRMWARE_*=y
```

### "B" - Cypress firmware

The Raspberry Pi foundation collects [WiFi firmware blobs](https://github.com/RPi-Distro/firmware-nonfree) for all of the Cypress modules they put on Raspberry Pis. They appear to
maintain it better than other repositories that I've found for Cypress modules.

Add the following to your `nerves_defconfig`:

```
BR2_PACKAGE_RPI_DISTRO_FIRMWARE_NONFREE=y
```

## Linux drivers

The table above shows the module name for the WiFi drivers. This is what you'll see when you run `lsmod`. The following table maps those to Linux kernel options:

 Linux driver                 | Kernel options
 ---------------------------- | -------------- 
rtl8188eu                     | 
brcmfmac                      | `CONFIG_BRCMFMAC=m`
wl18xx                        | `CONFIG_WL18xx=m`, `CONFIG_WLCORE_SDIO=m`  

You'll also need the following options on:

```
CONFIG_CFG80211=m
CONFIG_MAC80211=m
```

## Notes

1. Requires WEXT - Add `CONFIG_CFG80211_WEXT=y` the Linux configuration. Add `BR2_PACKAGE_WPA_SUPPLICANT_WEXT=y` to `nerves_defconfig`
