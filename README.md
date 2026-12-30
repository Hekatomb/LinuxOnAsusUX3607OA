# ASUS Zenbook A16 (UX3607OA)
Notes about trying to run Linux on the Asus Zenbook A16.
The patchset I am currently running (2026-12-24) is in the patches folder.  It should apply cleanly to Linux Kernel 7.4.0.
The patches comes for the most part from the Linux Kernel Mailing List.

Original author and description has been kept for transparency, attribution, and copyright reasons. Depending the  on the patchset and when it was original posted I may have done a little bit of porting to get them to work with  the 7.4 kernel.

The current kernel isn't 100% stabil. Still struggle with random crashes, hangs and resets. 
Useful boot parameters: ` clk_ignore_unused irqchip.gicv3_pseudo_nmi=1 ` 

## Booting
### This applies to the version 314 of the BIOS/UEFI.
Press Esc at boot to get the UEFI boot menu.
F2 is the BIOS menu.
The  press has to be done before the boot logo has done doing its flare thing.
Just press repeatly until you get a boot menu.

Disabling Secure boot is an option in the UEFI menu. It is one of a handfull of options in the entire UEFI menu.
Boot order is *not* an option in the UEFI menu.

Boot order on this Laptop is very quirky.

What I have deduced:
Writing to UEFI variable, including bootorder and  boot manager, from  Linux has a depancancy on the gcc_qupv3_oob_m_ahb_clk running. 
See [UEFI variable workaround](patches/0337-qcom-glymur-workaround-Keep-clock-alive-for-UEFI-var.patch).
If the clock is not running the writes will either fail or corrupt the UEFI variable.

If  the UEFI things the boot list is corrupt it will try to recreate based on the  following logic:

The UEFI will look for known files and paths. 

* If it doesnt find anything it will default to EFI/BOOT/bootaa64.efi
* It will try to find a known system in the following paths

|    Path                                |  Boot menu text         |      ??                 |
| -------------------------------------- | ----------------------- | ----------------------- |
|  `\EFI\android\bootx64.efi`            |  Android                |                         |
|  `\EFI\fedora\shim.efi`                |  Fedora                 |                         |
|  `\EFI\Microsoft\Boot\bootmgfw.efi`    |  Windows Boot Manager   |                         |
|  `\EFI\opensuse\grubx64.efi`           |  openSUSE               |                         |
|  `\EFI\redhat\grub.efi`                |  Red Hat Linux          |                         |
|  `\EFI\SuSE\elilo.efi`                 |  SuSE Linux             |                         |
|  `\EFI\ubuntu\grub.efi`                |  ubuntu                 |  NORMAL                 |
|  `\EFI\ubuntu\grub$cpu$.efi`           |  ubuntu                 |  NORMAL                 |
|  `\EFI\ubuntu\shim.efi`                |  ubuntu                 |  SECURE                 |
|  `\EFI\ubuntu\shim$cpu$.efi`           |  ubuntu                 |  SECURE                 |

`$cpu$` resolves to `aa64`.

## Partition
The harddisk has eleven firmware partitions followed by a EFI partition followed by Windows + Windows and Asus recovery parititons. 
Doesnt seem to be any harmful effects of deleting them.
Factory  Partition table is saved in the *info* folder.

## Firmware
Copy the update folder into your */lib/firmware* (or your firmware search path).
The files are in a folder called update folder so the board file is not overwritten laster by the package manager
Make sure the currect firmware is in /lib/firmware/ath12k/QCC2072/hw1.0.
Get the current firmware from the Linux Firmware Project (todo: verify Linux Firmware from december will recognize the Foxconn QC2072 Wifi adapter).

To recreate:
Download the current driver pack from Asus' website and extract it by running the exe by using 7-zip.
 
Find the file *bdwlan_qcc2072_1p0_ncm820A.elf* which was in the folder: *SOCPackage..../QualcommBSP/WIFI_BT/qcwlancol8480*

The board-2.bin was edited using the qca-swiss-army-knife using the following command:
```bash
    $ python3 ath12k --addboard board-2.bin.orig bdwlan_qcc2072_1p0_ncm820A.elf \
    'bus=pci,vendor=17cb,device=1112,subsystem-vendor=105b,subsystem-device=e14f,qmi-chip-id=33,qmi-board-id=255,variant=UX3407Q'\
    'bus=pci,vendor=17cb,device=1112,subsystem-vendor=105b,subsystem-device=e14f,qmi-chip-id=33,qmi-board-id=255'
```
Information about the card taken from dmesg on a running system:.
```text
    [    7.476086] kernel: ath12k_wifi7_pci 0004:01:00.0: failed to fetch board data for 
    bus=pci,vendor=17cb,device=1112,subsystem-vendor=105b,subsystem-device=e14f,qmi-chip-id=33,qmi-board-id=255,variant=UX3407Q 
    from ath12k/QCC2072/hw1.0/board-2.bin
```

## USB 4

Firmware files 'usb4.bin' and 'usb4_v2.bin' has been extracted from Asus drivers, ``Drivers/QualcommBSP/USB/QcUsb4Filter8480/QcUsb4Filter8480.sys`` (3e9c6388a76a7e0df41436d47954b880951944ef2d400a521d3a8092974ae467)
| Hardware | Extracted file | Where to find it |
|---|---|---|
| USB4-router @ `0x15600000` | `qcom/glymur/usb4.bin` | 39.152 bytes @ file offset `0x74dd0` i begge modellers `QcUsb4Filter8480.sys`. 0f2eb991490ce26b7d3932f2af44987f61e033f5b689e5bf7642f457a13cbb1d|
| USB4-router @ `0x15800000` | `qcom/glymur/usb4_v2.bin` | 48.268 bytes @ file offset `0x5d4f0` (2fc59d3dba382135defd85dc303052c85aefb22001f675f33ade0b7f6a52963f).|

## RTC
[Qualcomm RTC driver](https://lore.kernel.org/r/20261218-gio-framework-rtc-driver-2026-10-12-v6-3-b1cb790c2d66@oss.qualcomm.com)
 