# Ezyx Linux Roadmap

Ezyx Linux is in **early development**. This roadmap is a planning document, not a release guarantee. Items are completed only when the corresponding implementation or documentation is present in the repository.

## 1. Project foundation

- [x] Establish the public repository
- [x] Define the Ezyx Linux project identity
- [ ] Document project principles and initial system design
- [ ] Define supported architecture and build host requirements

## 2. Base system

- [ ] Document the initial Linux From Scratch based system layout
- [ ] Define the target filesystem hierarchy and boot flow
- [ ] Establish a repeatable base-system build
- [ ] Record kernel configuration and required firmware decisions

## 3. Build infrastructure

- [ ] Design a clean build directory structure
- [ ] Automate repetitive build steps
- [ ] Add dependency and build-order tracking
- [ ] Make builds reproducible and verifiable
- [ ] Add automated checks for build scripts

## 4. System integration

- [ ] Finalize the init-system direction
- [ ] Define service management and system configuration
- [ ] Decide on package format and package management
- [ ] Establish system update and recovery strategies

## 5. User experience

- [ ] Define the initial desktop or graphical-session direction
- [ ] Document display-manager and session integration
- [ ] Define default applications and system utilities
- [ ] Establish accessibility and localization goals

## 6. Distribution and releases

- [ ] Create an installation-image build process
- [ ] Test installation in virtual machines
- [ ] Document installation and recovery
- [ ] Publish an experimental ISO
- [ ] Establish release notes, checksums, and upgrade guidance

## Current limitations

There is currently no official installer, downloadable ISO, package repository, stable release, or finalized hardware-support list.

## Updating this roadmap

When a task is completed, link the relevant implementation, commit, or documentation in the pull request that updates its checkbox.
