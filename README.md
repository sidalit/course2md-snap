<div align="center">

<img src="snap/gui/course2md.png" alt="Course2MD logo" width="128" />

# Course2MD

**Turn video courses into illustrated Markdown notes.**

[![course2md](https://snapcraft.io/course2md/badge.svg)](https://snapcraft.io/course2md)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architecture: amd64](https://img.shields.io/badge/Architecture-amd64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Course2MD](https://github.com/mizorewww/course2md), a tool for turning lectures into notes with screenshots and transcripts.

</div>

---

## Getting Started

<a href="https://snapcraft.io/course2md"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install course2md --beta
```

Open Course2MD from the application menu or run `course2md.cli --help` for the command line. Set up speech recognition in the app. Local models download on demand and are kept across refreshes under `~/snap/course2md/common/.cache/course2md/models/`.

To save service credentials in the desktop keyring, run `sudo snap connect course2md:password-manager-service`. For files on removable drives, run `sudo snap connect course2md:removable-media`.

## Configure

There are no `snap set` options.

## Limitations

- The desktop and CLI are packaged for amd64.
- Local speech recognition supports CPU and Vulkan. Intel NPU recognition and automatic access to browser cookies are unavailable.

## Build

```bash
git clone https://github.com/sidalit/course2md-snap.git
cd course2md-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/course2md-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/mizorewww/course2md/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/course2md-snap/blob/main/LICENSE).
