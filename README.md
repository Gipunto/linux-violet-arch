Linux-violet custom kernel and modules with BORE scheduler and some other responsiveness/gaming optimizations. This is a PKGBUILD repo temporarily hosted on Github until AUR registrations open.

Linux-violet kernel featuring:
 - Arch Linux mainline patches
 - BORE scheduler
 - 1000HZ Tickrate
 - CONFIG_X86_NATIVE_CPU set to y (from 7.3.8.violet1-3)
 - CONFIG_NO_HZ_FULL set to y
 - CONFIG_PREEMPT set to y
 - CONFIG_NTSYNC set to y

Updated to 7.3.8

# Documentation

- [Building and Installation](#building-and-installation)
    - [Prerequisites](#prerequisites)
    - [Cloning the repository](#cloning-the-repository)
    - [Starting build and installation](#starting-build-and-installation)
- [Booting into `linux-violet`](#booting-into-linux-violet)
    - [GRUB](#grub)
    - [systemd-boot](#systemd-boot)
    - [Other bootloaders](#other-bootloaders)
    - [Kernel check after reboot](#kernel-check-after-reboot)
- [NVIDIA drivers](#nvidia-drivers)

## Building and Installation

### Prerequisites
First, make sure you have `base-devel` and `git` installed:
```bash
sudo pacman -S --needed base-devel git
```

You also need to import Torvalds, Kroah-Hartman and Steffens' GPG keys, if you haven't already done so:
```bash
gpg --recv-keys ABAF11C65A2970B130ABE3C479BE3E4300411886 647F28654894E3BD457199BE38DBBDC86092693E 83BC8889351B5DEBBB68416EB8AC08600F108CDF
```
### Cloning the repository
Clone the repository and move into the working directory:
```bash
git clone https://github.com/Gipunto/linux-violet-arch.git && cd linux-violet-arch
```

You should be on `master`, which is updated to the latest commit. If you want to move to an older version use:
```bash
git checkout <commit_hash_or_tag>
```

### Starting build and installation

To build and install automatically use:
```bash
makepkg -si
```
This will build and install all the packages.

If you just want to start the build use:
```bash
makepkg -s
```
This will generate three `.pkg.tar.zst` files, which are the kernel, the headers and the docs packages. To install them use:
```bash
sudo pacman -U linux-violet-*.pkg.tar.zst
```


## Booting into `linux-violet`

### GRUB
If you're using GRUB, run `sudo grub-mkconfig -o /boot/grub/grub.cfg` to add `linux-violet` to the GRUB menu.
Then reboot your system and select "`Advanced options for ...`" in the GRUB menu and boot `linux-violet`. See [Arch Wiki about GRUB](https://wiki.archlinux.org/title/GRUB) and [GRUB documentation](https://www.gnu.org/software/grub/grub-documentation.html) for more information.

### systemd-boot
If you're using systemd-boot, you have to manually edit or create an entry: edit or create `<entry_name>.conf` in `/boot/loader/entries/` and set the "`linux`" key to "`/vmlinuz-linux-violet`" and the "`initrd`" key to "`/initramfs-linux-violet.img`".
If you're creating a new entry you will have to set all the other required keys (eg. adding the title, the ucode and the root partition) depending on your machine. See [Arch Wiki about systemd-boot](https://wiki.archlinux.org/title/Systemd-boot) and [systemd-boot documentation](https://systemd.io/BOOT/) for more information.

### Other bootloaders
If you're using a different bootloader than GRUB or systemd-boot, see your bootloader documentation.  [Arch Wiki about Boot loader](https://wiki.archlinux.org/title/Arch_boot_process#Boot_loader)

### Kernel check after reboot
Once you have booted into your system, run `uname -r` to verify if you booted into the right kernel.
If you see "`violet`" in the output, the kernel was loaded successfully.


## NVIDIA drivers

If you want to use nvidia drivers, remember to use the `nvidia-open-dkms` package instead of `nvidia-open`:
```bash
sudo pacman -S nvidia-open-dkms
```

`nvidia-open` and `nvidia-open-lts` won't work because they include prebuilt modules for the mainline kernel. See [Arch Wiki about NVIDIA](https://wiki.archlinux.org/title/NVIDIA) for more information.
