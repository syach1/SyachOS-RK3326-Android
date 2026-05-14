# SyachOS 18.1 for XF40H

Target device:

```text
XiFan XF40H
Rockchip RK3326
1 GB LPDDR3 RAM
RK915 Wi-Fi
```

This image is not a generic R36S, R36 Ultra, RG351, or RK3326 image. It uses XF40H-specific kernel, DTB, input, display, Wi-Fi, USB, and bootloader changes. That being said, this image may also work with other XiFan clones. Feel free to test it at your own risk.

I am not affiliated with, connected to, or representing any Discord or Telegram group working on Android ports. This port was made single-handedly by me using agentic coding workflows. If you have a problem with AI-assisted development, I understand, but this project may not be for you.

I would like to help support Android ports for other RK3326-based handheld game consoles, but only when the work is repeatable and practical. That means I need to be able to obtain the exact same model number and have the specific hardware physically in my hands. Porting requires a lot of resources, testing, debugging, and device-specific work.

I already have the know-how, equipment, and development environment needed for this kind of work. What I still need for each new device is access to the actual hardware so the port can be properly tested and maintained.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/syach1)

## Flashing

Use a 32 GB or larger branded microSD card. A larger card is recommended because first boot expands Android userdata to fill the card. Flashing erases the selected card.

On Linux, replace `/dev/sdX` with the whole SD-card device, not a partition:

```sh
sha256sum -c SyachOS-18.1-20260514-XF40H-patched.img.sha256
sudo dd if=SyachOS-18.1-20260514-XF40H-patched.img of=/dev/sdX bs=4M status=progress conv=fsync
sync
```

On Windows or macOS, use a normal raw-image flasher such as Balena Etcher, Raspberry Pi Imager, or a similar tool.

## First Time Setup

The first boot is not a normal Android phone setup flow.

Lineage SetupWizard is pre-marked complete so it does not cover the handheld UI. Instead, SyachOS runs its own first-boot storage setup after Android reaches the launcher.

Leave the device powered on until the resize notice is finished. This can take a few minutes depending on the SD card. If you mount the SD card directly on Linux, the Android data partition appears as the `syach1` ext4 partition. User media is under:

```text
/data/media/0/
```

Inside Android this is exposed as:

```text
/sdcard/
/storage/emulated/0/
```

## Main Features

- LineageOS 18.1 based Android image adapted for XF40H.
- XF40H RK3326/RK915 kernel and Syach1 DTB set.
- SyachOS U-Boot, boot logo, and 720x720 boot animation.
- Device model/name changed to `SyachOS 18.1 for RK3326`.
- Daijishou 1.5.0 is preinstalled as the launcher.
- RetroArch AArch64 is preinstalled as a privileged system app.
- Root ADB is enabled in ADB/peripheral USB mode.
- Android `userdata` partition is created, formatted with Android-compatible ext4 features, and expanded on first boot.
- SystemUI component state is fixed so Android volume and brightness overlays can appear over Daijishou and emulators.
- RK817 audio mixer route is patched so speaker output works even with the vendor headphone route issue.
- BOOT partition DTBs use Syach1 names/provenance instead of old R36S aliases.
- Panel variant DTBs are staged under `BOOT/Panels` for advanced recovery or panel matching.

## System Hotkeys

These hotkeys are provided by the XF40H system helpers, not by RetroArch.

| Combo | Action |
| --- | --- |
| `Volume Up` | Raise Android media volume with hold-repeat. |
| `Volume Down` | Lower Android media volume with hold-repeat. |
| `Select + Volume Up` | Raise brightness and show Android brightness dialog. |
| `Select + Volume Down` | Lower brightness and show Android brightness dialog. |
| `Select + Start`, tapped twice within 1 second | Force-stop the foreground app, then return to Android Home. If Daijishou is already foreground, it only sends Home. |
| `Select + L3` | Toggle USB mode between ADB/peripheral and USB host by installing the target DTB and rebooting. |
| `L3 + R3` | Toggle the virtual mouse. |
| Right analog stick | Move the virtual mouse pointer while virtual mouse is enabled. |
| `R3` | Virtual mouse left click. |
| Hold `R3` + right analog Y | Virtual mouse wheel scroll. |

## USB ADB And Host Mode

Default boot mode is USB ADB/peripheral mode.

USB host mode is available for devices such as a USB mouse or keyboard, but the mode is boot-time DTB based. It is not a live Android role switch.

Use:

```text
Select + L3
```

Behavior:

```text
ADB/peripheral mode -> Select+L3 -> host DTB is installed -> reboot/cold boot into host mode
Host mode           -> Select+L3 -> ADB DTB is installed  -> reboot/cold boot into ADB mode
```

Important:

- Do not switch to host mode while the PC ADB cable is attached.
- If a warm reboot does not change the USB role cleanly, fully power off and cold boot.

## RetroArch Controls

RetroArch is patched for XF40H-friendly controller combos and ships with a custom `GO-Super Gamepad` autoconfig profile.

Default RetroArch combo hotkeys:

| Combo | RetroArch action |
| --- | --- |
| `Select + Y` | Toggle RetroArch menu. |
| `Select + X` | Toggle FPS display. |
| `Select + L2` | Toggle turbo fire. |
| `Down + Select` | Toggle fast-forward. |
| Hold `R2` | Hold fast-forward. |
| `Select + L1` | Load state. |
| `Select + R1` | Save state. |

The built-in controller is configured as:

```text
Input device: GO-Super Gamepad
Display name: XF40H Built-in Gamepad
Vendor ID: 18507
Product ID: 4352
```

The autoconfig maps A/B/X/Y, Start, Select, D-pad, L1/R1, L2/R2, L3/R3, and both analog sticks. RetroArch menu confirm/cancel is adjusted so the physical XF40H buttons feel natural in the menu.

## Wi-Fi

RK915 Wi-Fi is patched for Android use
Use 2.4 GHz Wi-Fi. Phone hotspots should be set to 2.4 GHz compatibility mode.

## Included Apps

- Daijishou 1.5.0 launcher.
- RetroArch AArch64 with XF40H controller patch.
- SyachOS first-boot setup notice app.

No games, ROMs, BIOS files, or copyrighted game content are included.

## Known Limitations

- USB ADB/host mode switching requires reboot or cold boot. Runtime no-reboot switching is intentionally not used.
- Do not enter host mode while connected to a PC over USB.
- Wi-Fi is 2.4 GHz only in this build.
- Background Wi-Fi scans are suppressed while connected.
- This image is tested for XF40H. Other RK3326 handhelds need their own DTB, input, panel, and bootloader validation.

## Credits And Source Notes

This image builds on Android, LineageOS, Rockchip RK3326 work, Libretro/RetroArch, Daijishou, and the wider RK3326 handheld community.

Project links:

- LineageOS: https://lineageos.org/
- LineageOS on Rockchip RK3326 common device tree: https://github.com/lineageos-on-rockchip/android_device_rockchip_rk3326-common
- RetroArch: https://github.com/libretro/RetroArch
- Libretro license notes: https://docs.libretro.com/development/licenses/
- Daijishou: https://github.com/TapiocaFox/Daijishou
- Andr36oid: https://github.com/andr36oid/releases

Redistributors should provide proper credits and comply with the licenses of the components in the image. Modified GPL components such as the kernel, U-Boot, and RetroArch need corresponding source, patches, or a valid source offer when distributing binaries.
# SyachOS-RK3326-Android
