linuxlive is early. Everything below is known; nothing here needs reporting again, but an issue with new details is always welcome. The README's "Spike results" section has the technical detail behind each item.

## What linuxlive can't do yet

| Limitation | What it means for you |
| --- | --- |
| **No installer** | The ISOs are live only. You can't install your distro to a disk yet. Fedora's KDE welcome window even offers an installer that isn't there. Installers (Calamares on Ubuntu, `bootc install` on Fedora) are planned. |
| **Nothing is saved** | There's no persistent storage. Files, settings and apps added in the live session are gone after shutdown. |
| **64-bit Intel and AMD only** | No ARM builds. Macs with Apple silicon can't boot the ISOs. |
| **Customisation is desktop, apps and branding** | You can't choose the kernel, add distribution packages, change default settings beyond the branding, or bundle your own scripts or files. Kernel choice and shared scripts are planned. |
| **20 apps in the catalog** | Only apps listed in the catalog can go in a spec. New apps are easy to add; see [Writing a Spec: Apps](Writing-a-Spec#apps). |
| **Big ISOs** | The example ISOs are 2.7 to 2.9 GiB on Ubuntu and 4 to 4.5 GiB on Fedora. The Fedora KDE example doesn't fit on a single-layer DVD (4.7 GB), so use a USB stick. |
| **GitHub keeps ISOs for a limited time** | A build from the template keeps its ISO for 7 days (you can change that); the project's own CI keeps them for one day. linuxlive.com doesn't host ISOs yet. |

## Not tested yet

| Where | Status |
| --- | --- |
| **Real hardware** | Nothing has been booted on a real PC yet. Every boot so far has been in QEMU (in CI) and VirtualBox. Reports from real machines are very welcome; see [Testing and Booting: Reporting a problem](Testing-and-Booting#reporting-a-problem). |
| **Secure Boot on real PCs** | It works with Secure Boot firmware in QEMU, using each base's signed boot chain, but hasn't been tried on a real PC. |
| **GNOME on Fedora, KDE on Ubuntu** | These compile and pass the unit tests but aren't built or booted in CI. They should work. |
| **VirtualBox** | Only the TestOS Ubuntu ISO has been tried in VirtualBox. |
| **Ventoy and "ISO mode" USB writers** | Untested. Use a tool that writes the image byte for byte (Rufus in DD mode, Fedora Media Writer, balenaEtcher, `dd`). |

## Known problems in the live session

| Problem | Affects | Harm |
| --- | --- | --- |
| Some upstream logos remain: the app grid button in the GNOME dock, and the application launcher icon in Fedora's KDE panel. | Ubuntu GNOME, Fedora KDE | Cosmetic. |
| A "Software updates available" notification pops up. | Ubuntu GNOME | Cosmetic. Updating a live session is pointless, since it's lost at shutdown. |
| `casper-md5check.service` fails, because the ISO has no `md5sum.txt` for the medium check. | Ubuntu | None: the system works. It shows up in `systemctl --failed`. Writing `md5sum.txt` into Ubuntu ISOs would fix it. |
| `plymouth-start.service` is reported as failed. The cause isn't known yet. | Fedora Cinnamon | None seen: the session starts normally. |
| `mcelog.service` fails in QEMU, which doesn't emulate machine-check hardware. | Fedora, in virtual machines | None. |
| An occasional SELinux denial early in boot (systemd reading a uevent socket opened before the policy loaded). It appeared in 3 of 7 Fedora KDE CI runs. | Fedora | None seen; it looks like a harmless race, but that isn't confirmed. |
| The boot splash may show as a text screen with your distro's name instead of your logo. | VirtualBox, Ubuntu | Cosmetic. It happens when early graphics aren't available. |
| The initramfs is about 265 MB, because one image serves both live and installed boots. | Fedora | Boots take a little longer to load. |

## Planned

Roughly in order: downloadable example ISOs on linuxlive.com, installers for both bases, removing the remaining upstream logos, presets (ready-made app sets), and accounts on linuxlive.com so people can publish their distros to its Library. Kernel and init choice come later.
