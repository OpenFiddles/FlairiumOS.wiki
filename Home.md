# FlairiumOS Wiki

FlairiumOS is a small Linux system built from Alpine Linux. It uses KDE Plasma,
the EmberKen kernel, and AirCake packages to provide desktop, mobile, and
lightweight system profiles.

## Start here

- [Getting Started](Getting-Started) - requirements, builds, and USB images
- [Architecture](Architecture) - how the OS, kernel, installer, and packages fit together
- [Building](Building) - build modes, commands, and output artifacts
- [Installer](Installer) - the cage wizard, payloads, and install process
- [Boot and Setup](Boot-and-Setup) - GRUB, Plymouth, and first-boot setup
- [Desktop and Branding](Desktop-and-Branding) - Plasma, Xfce, wallpaper, and colour system
- [EmberKen](EmberKen) - the pinned Linux kernel project
- [Development](Development) - repository layout and validation workflow

## Project links

- [Source repository](https://github.com/OpenFiddles/FlairiumOS)
- [EmberKen kernel](https://github.com/OpenFiddles/EmberKen)
- [Repository documentation](https://github.com/OpenFiddles/FlairiumOS/tree/main/docs)

## Current baseline

| Component | Baseline |
| --- | --- |
| Base userspace | Alpine Linux 3.22.8 |
| Desktop | KDE Plasma 6.3.6 |
| Kernel | EmberKen 6.12.121-flarium-ember |
| Architecture | amd64 (x86_64) |
| Package manager | AirCake |
| Bootloader | Flybuc / GRUB |
