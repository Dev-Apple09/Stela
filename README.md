
# Stela

> **Disclaimer:** This is an independent community archive and fork of Stela. It is not affiliated with, maintained by, or endorsed by the original author.

**Stela** is an experimental, open-source UEFI boot layer and dynamic translation environment written in Rust, designed to boot and run Apple Silicon (`arm64` / `arm64e`) macOS on standard `x86-64` PC hardware.

## Overview

Stela operates at the UEFI level before the operating system kernel loads, providing:
* **ARM64 / ARM64e Translation:** Ahead-of-Time (AOT) and Just-in-Time (JIT) binary translation from Apple Silicon ARM64 instructions to x86-64.
* **Hardware Simulation:** Virtualized Apple Silicon device tree and platform environment (emulating Apple Silicon SoC peripherals).
* **Graphics Translation:** Experimental Metal-to-NIR translation layer targeting supported NVIDIA GPUs.

## Current Status & Limitations

This codebase is an **early-stage research prototype** and is **not** a daily-driver Hackintosh replacement:
* Boot reliability and overall system performance are experimental.
* Many hardware subsystems (such as Wi-Fi, audio, and Bluetooth) are unimplemented or incomplete.
* Intended for developers, OS researchers, and low-level emulation enthusiasts.

## System Requirements

* **CPU:** `x86-64-v2` or newer (64-bit processor with SSE4.2 / POPCNT support)
* **RAM:** 8 GB minimum (16 GB+ recommended)
* **GPU:** Supported NVIDIA GPU (GTX 16-series / RTX 20-series or newer) for hardware graphics translation
* **Firmware:** UEFI-capable motherboard (CSM / Legacy BIOS disabled)

## Building from Source

### Prerequisites
* [Rust toolchain](https://rustup.rs) (`nightly` toolchain may be required depending on UEFI target features)
* `rust-src` component and UEFI target (`x86_64-unknown-uefi`)
* Standard build tools (`clang`, `lld`, `make` / `just` — check repository configuration files for exact build scripts)

### Build Steps
```bash
# Clone this repository
git clone https://github.com<YOUR-USERNAME>/<YOUR-REPO-NAME>.git
cd <YOUR-REPO-NAME>

# Install required UEFI target (if not already installed)
rustup target add x86_64-unknown-uefi

# Build the UEFI bootloader (adjust flags if a build script or Makefile is present)
cargo build --release --target x86_64-unknown-uefi
```

*(Note: Check `Cargo.toml`, `Makefile`, or `.github/workflows` inside your local snapshot for any project-specific build flags or workspace targets.)*

## Contributing

Contributions, bug fixes, and hardware compatibility reports are welcome via Pull Requests and Issues.

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)**—see the [LICENSE](LICENSE) file for full details. All original copyright notices and license terms from the upstream codebase remain intact.

