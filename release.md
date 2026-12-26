
# Hermes Desktop Light

Unofficial community-built portable version of Hermes Desktop Light.

## Build information

| Property | Value |
|---|---|
| Source | NousResearch/hermes-agent |
| Source ref | {{SOURCE_REF}} |
| Commit | `{{SOURCE_COMMIT}}` |
| Build date | {{BUILD_DATE}} |
| Variant | Light |
| Targets | Windows x64 / arm64 (portable ZIP), Linux x64 / arm64 (AppImage) |

## Features

- Native desktop application (Windows and Linux).
- Remote-only Light variant.
- No bundled local Hermes Agent payload.
- No bundled Python runtime.
- Designed to connect to an existing remote Hermes Gateway.

## Download

{{ARTIFACTS}}

## Installation

### Windows (portable ZIP)

1. Download the `Hermes-DesktopLight-Windows-x64.zip` or `Hermes-DesktopLight-Windows-arm64.zip` archive for your architecture.
2. Extract the ZIP to any directory.
3. Open the extracted directory.
4. Run `Hermes.exe`.
5. Configure the remote Gateway connection.

No installer is required.

### Linux (AppImage)

1. Download the `Hermes-DesktopLight-Linux-x64.AppImage` or `Hermes-DesktopLight-Linux-arm64.AppImage` file for your architecture.
2. Make it executable: `chmod +x Hermes-DesktopLight-Linux-<arch>.AppImage`.
3. Run it and configure the remote Gateway connection.

If the AppImage cannot mount on your system, run it with `--appimage-extract-and-run`.

## Requirements

- Windows 10 / 11 (x64 or arm64), or a Linux desktop with FUSE (AppImage).
- A reachable remote Hermes Gateway.
- Network access to your remote Hermes server.

## Build details

- Build repository: {{BUILD_REPOSITORY}}
- Workflow: {{WORKFLOW_URL}}

## Disclaimer

This is an unofficial community build. It is not an official release from Nous Research.

Source: https://github.com/NousResearch/hermes-agent
