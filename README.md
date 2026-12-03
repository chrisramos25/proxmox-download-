# Installing Proxmox VE on a Lenovo ThinkCentre M910q

## Overview

This project covers installing [Proxmox Virtual Environment](https://www.youtube.com/watch?v=KMNS_JoHFhg&pp=ugUEEgJlbg%3D%3D) on a Lenovo ThinkCentre M910q mini PC to build a homelab hypervisor. Instead of using a managed switch as shown in [So, you want to start self-hosting? Part 1 - How to install Proxmox and pick your hardware.](https://www.youtube.com/watch?list=LL&v=BuNvuzizv1c), a [GL.iNet Opal (GL-SFT1200)](https://www.youtube.com/@JamesKennedy33) router provides Wi-Fi and network connectivity, and a local monitor, keyboard, and mouse are used directly instead of a KVM.

## Before Starting You Need

* **Hardware:** Lenovo ThinkCentre M910q mini PC, GL.iNet Opal (GL-SFT1200) router, USB flash drive, Ethernet cable, monitor, keyboard, and mouse (no KVM required).
* **Software & Tools:** Proxmox VE ISO image, [Rufus](https://www.youtube.com/@HaveAnotherTacoPDX) (for writing the bootable USB drive), and a laptop or computer with a web browser to reach the Proxmox web interface.
* **Network & Reference:** Wi-Fi access for the Opal router (via repeater or upstream connection) and [So, you want to start self-hosting? Part 1 - How to install Proxmox and pick your hardware.](https://www.youtube.com/watch?list=LL&v=BuNvuzizv1c) as a reference.

## Steps

1. Download the Proxmox VE ISO file and Rufus onto your computer.
2. Plug in your USB flash drive and use Rufus to create a bootable Proxmox installation USB drive.
3. Connect the GL.iNet Opal (GL-SFT1200) to Wi-Fi or your network so your lab has internet and local connectivity, then plug an Ethernet cable from an Opal LAN port into the Lenovo M910q.
4. Plug a monitor, keyboard, and mouse directly into the Lenovo M910q (instead of using a KVM), and insert the bootable USB drive.
5. Power on the Lenovo M910q and repeatedly press `F12` to open the boot menu.
6. Use the arrow keys to highlight the USB flash drive and press `Enter` to start the Proxmox installer.
7. Follow the on-screen Proxmox installation prompts, choose your target drive, and set your root password and management IP address (such as `192.168.8.10`).
8. Finish the installation and reboot the Lenovo M910q when prompted, removing the USB drive once it starts booting into Proxmox.
9. Connect your laptop to the Opal network and open `https://<your-proxmox-ip>:8006/` (for example, `https://192.168.8.10:8006/`) in a web browser to log in to the Proxmox web dashboard.
10. Switch from the enterprise repository to the no-subscription repository (or run the post-install setup) so system updates install cleanly without subscription errors.
