# Hysteria VPN Installer

Hysteria VPN Installer allows users to effortlessly set up the Hysteria 2 VPN service using the custom core binary from [poryajp/hysteria](https://github.com/poryajp/hysteria). Use a simple command to initiate a secure and fast VPN connection on your system.

## Features

- 🚀 Quick installation using a single command
- 🔧 Uses custom Hysteria 2 core binaries (`poryajp/hysteria`)
- 🔒 Secure connection setup
- 🖥️ Supports Linux (`amd64` and `arm64` / `aarch64`)

## Prerequisites

- Supported Operating System: Linux (`linux/amd64`, `linux/arm64`)
- `curl` must be installed on your system
- Internet connection

## Installation

1. **Download and Run the Installer Script**

   ```bash
   bash <(curl -fsSL https://raw.githubusercontent.com/poryajp/Hysteria2-Installer/main/hysteria.sh)
   ```

## Changes:

1. Added custom SNI input setting
2. Fixed installation issue on ARM64 architectures (Aarch64)
3. Switched core binary download to custom releases from `poryajp/hysteria` (`linux/amd64` and `linux/arm64`)
4. Switched binary download to `curl` with error handling and temporary-file verification
5. Added `Update Core Binary` option to the installer menu
6. Fixed systemd service startup and process cleanup (`systemctl` instead of `pkill -f` and duplicate background start)
