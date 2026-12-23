# Vireo

Vireo is a browser for 64-bit Windows and Linux, based on Firefox.

The interface is black and white. The main logo is a white bird on a black tile. Private windows use a black bird on a rounded white tile.

## Download

Windows (64-bit): [Download Vireo](https://github.com/proxyvxy/vireo/releases/latest/download/vireo-setup.exe)

Linux (x86_64):

- [Debian and Ubuntu (`.deb`)](https://github.com/proxyvxy/vireo/releases/latest/download/vireo-linux.deb)
- [Fedora, RHEL, and openSUSE (`.rpm`)](https://github.com/proxyvxy/vireo/releases/latest/download/vireo-linux.rpm)
- [Arch Linux (`.pkg.tar.zst`)](https://github.com/proxyvxy/vireo/releases/latest/download/vireo-linux.pkg.tar.zst)
- [Any distro (portable `.tar.xz`)](https://github.com/proxyvxy/vireo/releases/latest/download/vireo-linux.tar.xz)

Install commands are in [docs/LINUX.md](docs/LINUX.md) inside the source zip. The Linux packages repackage the Mozilla Firefox 153.9.0esr Linux x64 build with the Vireo files. They were built and checked on Windows and were not run on Linux.

[Source code (zip)](https://github.com/proxyvxy/vireo/releases/latest/download/vireo-source.zip)

[Update manifest](https://github.com/proxyvxy/vireo/releases/latest/download/update.json)

Vireo checks GitHub for a new build shortly after launch, every 30 minutes, and when you press Check for updates in Settings. When an update is ready, Vireo shows a small screen with Update now and Update later. On Windows, Update now downloads and runs the installer. On Linux, Update now opens the release page so you can pick the package for your system.
