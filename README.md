ChronoLite

A fast, lightweight desktop calendar application built in Rust. ChronoLite compiles to a standalone native Windows executable with zero external runtime dependencies.

Features

Lightweight & Fast: Built in Rust for low memory usage and instant startup.

Standalone Windows Build: Statically links the Visual C++ Runtime so it runs out-of-the-box on any 64-bit Windows PC.

Event Parsing & Notifications: Includes dedicated modules for schedule parsing, data modeling, and desktop notifications.

Easy Installation: Packaged with a Windows setup wizard (ChronoLite-Setup.exe) including Start Menu and Desktop shortcuts.

Installation (Windows Users)

Go to the Releases page of this repository.

Download the latest ChronoLite-Setup.exe installer.

Run the installer and follow the on-screen setup wizard.

(No Rust installation or extra runtime libraries are required.)

Project Structure

calandar project/
├── .cargo/
│   └── config.toml          # Configures static CRT linking (+crt-static) for Windows
├── assets/
│   ├── logo.ico             # Application & installer icon
│   ├── wizard-large.bmp     # Inno Setup welcome/finish side banner (164x314)
│   └── wizard-small.bmp     # Inno Setup header corner logo (55x58)
├── src/
│   ├── main.rs              # Application entry point and UI initialization
│   ├── model.rs             # Calendar data structures and state models
│   ├── notefier.rs          # Reminder and notification handling
│   └── parser.rs            # Event/date parsing logic
├── build.rs                 # Embeds the Windows .ico resource during compilation
├── Cargo.toml               # Rust dependencies and package metadata
├── Cargo.lock               # Locked dependency versions
└── chronolite-installer.iss # Inno Setup script for building ChronoLite-Setup.exe


Building from Source

Prerequisites

Rust & Cargo (Windows MSVC toolchain)

Inno Setup (optional, only required to build the installer)

1. Clone the Repository

git clone https://github.com/your-username/chronolite.git
cd chronolite


2. Build the Release Executable

Make sure .cargo/config.toml contains the static CRT flag so the resulting .exe does not depend on external VCRUNTIME140.dll files:

[target.x86_64-pc-windows-msvc]
rustflags = ["-C", "target-feature=+crt-static"]


Compile the release binary:

cargo build --release


The compiled executable will be generated at target\release\chronolite.exe.

3. Build the Windows Installer (Optional)

Open chronolite-installer.iss in Inno Setup Compiler.

Press Ctrl + F9 (or select Build → Compile).

The installer will be output to installer_output\ChronoLite-Setup.exe.

License

This project is open source. Feel free to add a LICENSE file (such as MIT or Apache-2.0) to specify your distribution terms.
