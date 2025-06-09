# Hysteria VPN Installer

Hysteria VPN Installer allows users to effortlessly set up the Hysteria VPN service. Use a simple command to initiate a secure and fast VPN connection on your system.

## Features

- 🚀 Quick installation using a single command
- 🔒 Secure connection setup
- 🖥️ Supports multiple platforms

## Prerequisites

- Supported Operating Systems: macOS, Linux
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
