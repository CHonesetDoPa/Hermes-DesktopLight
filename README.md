
# Hermes Desktop Light

**A lightweight portable desktop client for connecting to a remote Hermes Agent.**

[![Build Light](https://github.com/CHonesetDoPa/Hermes-DesktopLight/actions/workflows/build-desktop-light.yml/badge.svg)](https://github.com/CHonesetDoPa/Hermes-DesktopLight/actions/workflows/build-desktop-light.yml)
[![Latest release](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FCHonesetDoPa%2FHermes-DesktopLight%2Freleases%2Flatest&query=%24.name&label=latest%20release)](https://github.com/CHonesetDoPa/Hermes-DesktopLight/releases)
[![Downloads](https://img.shields.io/github/downloads/CHonesetDoPa/Hermes-DesktopLight/total)](https://github.com/CHonesetDoPa/Hermes-DesktopLight/releases)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%C2%B7%20Linux%20(x64%2C%20arm64)-blue)](https://github.com/CHonesetDoPa/Hermes-DesktopLight/releases)
[![Variant light](https://img.shields.io/badge/variant-light-brightgreen)](https://github.com/CHonesetDoPa/Hermes-DesktopLight)
[![License CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](https://github.com/CHonesetDoPa/Hermes-DesktopLight/blob/main/LICENSE)
[![Unofficial community build](https://img.shields.io/badge/build-unofficial%20community%20edition-yellow)](https://github.com/CHonesetDoPa/Hermes-DesktopLight)

Hermes Desktop Light is an unofficial community-built desktop package for Windows (x64, arm64) and Linux (x64, arm64), based on the official [NousResearch Hermes Agent](https://github.com/NousResearch/hermes-agent) project.

It is designed for users who already run Hermes Agent on a remote Linux server or VPS. The local computer acts as a desktop client, while the Hermes Agent and Gateway run on the remote server.

> This is an unofficial community build. It is not an official NousResearch release.

[简体中文](README.zh-CN.md)

## Features

- Windows 10 / 11 (x64 and arm64) portable ZIP, and Linux (x64 and arm64) AppImage.
- Based on the official Hermes Desktop source code.
- Built using the official `light` variant.
- Designed for remote-only operation.
- Connects to a remote Hermes Gateway.
- No MSIX installation package.
- Checks the latest official Hermes release daily and automatically builds and publishes it if that upstream commit has not been packaged yet.
- Manual builds remain available through GitHub Actions.

## Download

Visit the [Releases](../../releases) page and download the package for your platform:

- **Hermes-DesktopLight-Windows-x64.zip**
- **Hermes-DesktopLight-Windows-arm64.zip**
- **Hermes-DesktopLight-Linux-x64.AppImage**
- **Hermes-DesktopLight-Linux-arm64.AppImage**

### Installation

#### Windows (portable ZIP)

1. Download the Windows ZIP archive for your architecture (x64 or arm64).
2. Extract it to a folder of your choice.
3. Run `Hermes.exe`.
4. Configure your remote Hermes Gateway connection.
5. Connect to your remote Hermes Agent.

No MSIX installation is required.

#### Linux (AppImage)

1. Download the Linux AppImage for your architecture (x64 or arm64).
2. Make it executable: `chmod +x Hermes-DesktopLight-Linux-x64.AppImage`.
3. Run it and configure your remote Hermes Gateway connection.

If the AppImage cannot mount on your system, run it with `--appimage-extract-and-run`.

## Requirements

### Desktop client

- Windows 10 / 11 or a Linux desktop with FUSE (for AppImage).
- Network access to your remote Hermes Gateway.
- A supported Hermes Desktop environment.

### Remote server

- Ubuntu or another supported Linux distribution.
- Hermes Agent installed and configured.
- Hermes Gateway running.
- A reachable HTTPS endpoint.
- Valid Gateway authentication credentials.

## Important notes

- This is an unofficial community-maintained build.
- It is not affiliated with or endorsed by NousResearch.
- The application is based on the official Hermes Agent source code.
- The `light` variant is intended for remote-only operation.
- The intended design is to keep Hermes Agent and its runtime on the remote server.
- A successful CI build does not by itself prove that the application never attempts to install a local runtime. First-launch behavior should be tested on a clean machine.
- Compatibility depends on the selected upstream source version.

## License and upstream project

Hermes Desktop Light is built from the official Hermes Agent project.

- Upstream repository: https://github.com/NousResearch/hermes-agent
- Upstream license and notices: Refer to the upstream repository.
- This repository: Community build workflow and release packaging.

Please review the upstream license and applicable notices before redistributing modified builds.
