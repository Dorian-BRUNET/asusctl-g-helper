# asusctl-g-helper

A Linux interface inspired by G-Helper for controlling ASUS laptops on Fedora/Nobara, built on asusctl.

## MVP

- Overview dashboard with CPU, GPU, battery and fan telemetry.
- Performance profile and battery charge-limit controls.
- GPU mode selection through the existing asusd D-Bus API.
- Navigation to fan curves, keyboard RGB, AniMe Matrix, Slash, battery and settings pages.

The hardware backend, daemon and advanced controls come from [OpenGamingCollective/asusctl](https://github.com/OpenGamingCollective/asusctl). Windows-only G-Helper features such as NVAPI overclocking, ETW overlay and Windows peripherals are not included.

## Requirements

- An ASUS laptop supported by asusctl and a recent kernel with the required ASUS drivers.
- The `asusd` system service running.
- Rust and Cargo for building from source.
- Wayland is the recommended display server; X11 support is optional.

## Build on Fedora/Nobara

Install the build dependencies:

```sh
sudo dnf install git make cmake clang-devel libxkbcommon-devel systemd-devel expat-devel pcre2-devel libzstd-devel gtk3-devel rust cargo gettext
```

Start the daemon and build the control center:

```sh
sudo systemctl enable --now asusd.service
cargo check -p rog-control-center
cargo run -p rog-control-center
```

Feature availability depends on the laptop, firmware and kernel. Test hardware changes carefully.

## Hardware validation

See [the Fedora/Nobara hardware testing guide](docs/hardware-testing.md) for diagnostic commands and a manual validation checklist. CI validates the software build but cannot test ASUS hardware.

## Licenses

This project is distributed under GPL-3.0; see `LICENSE`.

Files derived from asusctl remain under MPL-2.0; see `LICENSE.asusctl` and `NOTICE.md`.
