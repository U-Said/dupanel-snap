# DuPanel snap

Build recipe for the DuPanel snap (Snap Store name `dupanel`).

It repackages the official Linux x64 release file from
[U-Said/DuPanel-releases](https://github.com/U-Said/DuPanel-releases) unchanged.
Nothing is compiled here. The version and the SHA-256 of the release file are in
[`snap/snapcraft.yaml`](snap/snapcraft.yaml).

- App and downloads: https://dupanel.dev
- Terms of Use: https://dupanel.dev/terms (the full English text ships in the snap
  as `opt/dupanel/TERMS.txt`, from [`snap/local/TERMS.txt`](snap/local/TERMS.txt))
- Privacy Policy: https://dupanel.dev/privacy
- Source code of the LGPL libraries in the app: attached to every Linux release
  (`DuPanel-libmpv-linux-sources.tar`, `DuPanel-linux-system-libs-sources.tar`)
- Bug reports: https://github.com/U-Said/DuPanel-releases/issues

Status: in the Snap Store, channel beta (`snap install dupanel --beta`).
Stable follows after a test on a real Linux desktop.

To build it yourself, run `snapcraft` in this folder (Ubuntu with snapcraft and LXD).
