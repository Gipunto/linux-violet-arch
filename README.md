Linux-violet custom kernel and modules with BORE scheduler and some other responsiveness/gaming optimizations. This is a PKGBUILD repo temporarily hosted on Github until AUR registrations open.

Linux-violet kernel featuring:
 - Arch Linux mainline patches
 - BORE scheduler
 - 1000HZ Tickrate
 - CONFIG_NO_HZ_FULL set to y
 - CONFIG_PREEMPT set to y
 - CONFIG_NTSYNC set to y

Updated to 7.3.6

# Documentation

- [Building and Installation](#building-and-installation)
    - [Prerequisites](#prerequisites)
    - [Cloning the repository](#cloning-the-repository)
    - [Starting build and installation](#starting-build-and-installation)
- [Nvidia drivers](#nvidia-drivers)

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


## Nvidia drivers

If you want to use nvidia drivers, remember to use the `nvidia-open-dkms` package instead of `nvidia-open`:
```bash
sudo pacman -S nvidia-open-dkms
```

`nvidia-open` and `nvidia-open-lts` won't work because they include prebuilt modules for the mainline kernel. See [Arch Wiki](https://wiki.archlinux.org/title/NVIDIA) for more information about Nvidia drivers.
