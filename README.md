<p align="center">
  <img src="assets/ezyx-banner.svg" alt="Ezyx Linux" width="100%">
</p>

# Ezyx Linux

**An independent Linux distribution project focused on building a customizable, understandable, and lightweight operating system.**

Ezyx Linux (pronounced “이직스 리눅스”) is an independently developed Linux distribution project. Its development explores building and configuring a Linux system with **Linux From Scratch (LFS)** as an initial foundation, while working toward a more reproducible and automated build process.

> Ezyx Linux is under active development. This repository does not currently provide an official installer, downloadable ISO image, package repository, or stable release.

## Project goals

- Build an independent Linux distribution.
- Keep the system customizable and understandable.
- Reduce repetitive manual work through build automation.
- Document technical decisions and development progress.
- Publish the source and development process openly.

## Technical direction

| Area | Direction | Status |
| --- | --- | --- |
| Base system | Linux From Scratch (LFS) exploration | In development |
| Linux kernel | Build and configure a custom kernel | In development |
| Init system | Evaluating init-system choices, including dinit | Planned |
| Build process | Reproducible and automated system construction | Planned |
| Package management | Define a package management approach | Not implemented |
| Desktop environment | Configurable desktop experience | Planned |
| Installer and ISO | Installation media for supported systems | Not available |

The table describes project direction, not a promise that every component is already implemented or shipped.

## Development status

**Current stage: Early development**

The project is moving beyond its initial naming and repository setup toward system design, repeatable builds, and technical documentation. The exact supported hardware, installation workflow, package format, and release process have not yet been finalized.

No official ISO or stable release is currently published.

## Roadmap

The detailed development plan is maintained in **[ROADMAP.md](ROADMAP.md)**.

- [x] Establish the public source repository
- [x] Define the Ezyx Linux project identity
- [ ] Document the initial base-system design
- [ ] Make the system build process repeatable
- [ ] Develop build automation
- [ ] Decide and implement package management
- [ ] Define the supported init-system configuration
- [ ] Create installation media
- [ ] Publish the first experimental ISO

Roadmap items will be marked complete only when the corresponding work is available in this repository.

## Contributing

Issues, bug reports, documentation improvements, and code contributions are welcome. Read **[CONTRIBUTING.md](CONTRIBUTING.md)** before submitting a change.

## License

Ezyx Linux is licensed under the **GNU General Public License v3.0 (GPL-3.0)**.

See [LICENSE](LICENSE) for details.

## Project information

- **Name:** Ezyx Linux
- **Type:** Independent Linux distribution
- **Initial system-building foundation:** Linux From Scratch (LFS)
- **Development stage:** Early development
- **License:** GPL-3.0
- **Source code:** [GitHub repository](https://github.com/ezpanglai/Ezyx-Linux)

---

**Ezyx Linux — Build it. Understand it. Make it yours.**
