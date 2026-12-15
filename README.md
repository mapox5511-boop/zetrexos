# ZetrexOS

ZetrexOS is a Debian 13 (Trixie) based live ISO project.

## Build
The GitHub Actions workflow builds an amd64 hybrid ISO when you push to `main`
or manually run **Build ZetrexOS ISO** from the Actions tab.

The generated artifact is named `ZetrexOS-amd64-ISO`.

## Current foundation
- Debian 13 Trixie
- amd64
- LXQt desktop
- SDDM display manager
- Arabic and English locale packages
- Debian firmware packages (including non-free-firmware)
- Firefox ESR, VLC, Flatpak and basic desktop utilities

## Important limitations
This is the first bootable foundation, not the finished feature set.
Waydroid requires a compatible kernel, Wayland session and host configuration.
ARM translation layers are not bundled: availability, licensing and compatibility
must be checked separately. Hardware firmware packages do not guarantee every
HP EliteBook 745 G2 device will work; identify the exact Wi-Fi and other PCI/USB
hardware IDs before adding vendor-specific packages.

## Next milestones
1. Test boot on the HP EliteBook 745 G2.
2. Identify exact hardware IDs and validate firmware.
3. Add ZetrexOS branding, settings app and launcher.
4. Integrate Waydroid and evaluate ARM translation.
