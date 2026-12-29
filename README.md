<p align="center">
  <img src="assets/qube.svg" alt="QubeVM" width="140"/>
</p>

<h1 align="center">QubeVM</h1>

<p align="center">A QEMU-based emulator and virtualizer for Android</p>

<p align="center">
  <a href="https://discord.gg/dZbQeakC6Y"><img src="https://img.shields.io/badge/Discord-5865F2?logo=discord&logoColor=ffffff&style=flat" alt="Discord"></a>
</p>

## What it does

Emulates full virtual machines on Android, allowing you to install and run guest operating systems natively inside the app

QubeVM currently ships with **QEMU 11.2.0 and 7.2.22**, compiled natively for Android as a `.so` library without third-party wrappers

## Requirements

- **Android 11+**
- **2 GB RAM minimum** (more depending on guest OS)
- **64-bit CPU** (ARM64 or x86_64)
- **Root (optional)** for KVM on custom kernels

## Docs

For more information, check the [docs](https://qubevm.vercel.app/docs)

## License

This project is licensed under the **GNU General Public License v3.0**
See [COPYING](COPYING) for more details

## Credits

QubeVM is a forked and improved version of the [Limbo PC Emulator](https://github.com/limboemu/limbo), however it depends on these projects too:

- [qemu](https://github.com/qemu/qemu)
- [glib](https://gitlab.gnome.org/GNOME/glib.git)
- [virglrenderer](https://gitlab.freedesktop.org/virgl/virglrenderer)
- [libepoxy](https://github.com/anholt/libepoxy)
- [pixman](https://gitlab.freedesktop.org/pixman)
- [libffi](https://github.com/libffi/libffi)
- [libslirp](https://gitlab.freedesktop.org/slirp/libslirp)
- [avnc](https://github.com/gujjwal00/avnc)


## ARM64 desktop guest performance preset

New ARM64 virtual machines use a conservative phone-friendly baseline:
- 2048 MB guest RAM (instead of the generic 64 MB constructor default)
- 1 virtual CPU by default, avoiding forced SMP on experimental guests
- 128 MB QEMU TCG translation-block cache when no custom value is selected
- A modest scheduling boost for the VM worker thread

Saved ARM64 profiles that still contain the old 64 MB default receive the same
2 GB minimum at launch. Explicit RAM and TCG cache values above those defaults
are preserved. This improves the baseline for ARM64 desktop guests such as
LiberNT, but software CPU emulation remains the main performance limit when
hardware virtualization is unavailable on the Android device.


## LiberNT / ARM64 performance
See [the performance notes](docs/libernt-performance.md) for the conservative ARM64 starting profile and compatibility limits.

## AdrenoTools Custom Vulkan Driver Support

KING WINDECK 10 includes AdrenoTools-based custom Vulkan driver loading in the Vortek renderer. To import a compatible driver package, open the Vortek graphics configuration, use the AdrenoTools Driver import control, and select the driver's ZIP package. The package must include a JSON manifest with a valid `libraryName` entry and the referenced Vulkan library.

The `System` option keeps the Android device's default Vulkan driver. Custom drivers are optional and should only be selected when they are compatible with the device GPU and Android version. AdrenoTools is a developer-side driver-loading library; it does not make an incompatible GPU driver compatible.
