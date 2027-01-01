
# Hermes Desktop Light

**轻量级便携桌面客户端，连接部署在远程服务器上的 Hermes Agent。**

[![Build Light](https://github.com/CHonesetDoPa/Hermes-DesktopLight/actions/workflows/build-desktop-light.yml/badge.svg)](https://github.com/CHonesetDoPa/Hermes-DesktopLight/actions/workflows/build-desktop-light.yml)
[![Latest release](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FCHonesetDoPa%2FHermes-DesktopLight%2Freleases%2Flatest&query=%24.name&label=latest%20release)](https://github.com/CHonesetDoPa/Hermes-DesktopLight/releases)
[![Downloads](https://img.shields.io/github/downloads/CHonesetDoPa/Hermes-DesktopLight/total)](https://github.com/CHonesetDoPa/Hermes-DesktopLight/releases)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%C2%B7%20Linux%20(x64%2C%20arm64)-blue)](https://github.com/CHonesetDoPa/Hermes-DesktopLight/releases)
[![Variant light](https://img.shields.io/badge/variant-light-brightgreen)](https://github.com/CHonesetDoPa/Hermes-DesktopLight)
[![License CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](https://github.com/CHonesetDoPa/Hermes-DesktopLight/blob/main/LICENSE)
[![Unofficial community build](https://img.shields.io/badge/build-unofficial%20community%20edition-yellow)](https://github.com/CHonesetDoPa/Hermes-DesktopLight)

Hermes Desktop Light 是基于官方 [NousResearch Hermes Agent](https://github.com/NousResearch/hermes-agent) 项目构建的非官方社区版本，支持 Windows（x64、arm64）与 Linux（x64、arm64）。

本项目面向已经在 Ubuntu、Linux VPS 或其他远程服务器上部署 Hermes Agent 的用户。本地电脑只负责运行桌面 GUI 客户端，Hermes Agent 和 Gateway 则运行在远程服务器上。

> 本项目属于非官方社区构建版本，并非 NousResearch 官方发布。

[English](README.md)

## 项目特点

- 支持 Windows 10 / 11（x64、arm64）便携 ZIP，以及 Linux（x64、arm64）AppImage。
- 基于官方 Hermes Desktop 源码。
- 使用官方 `light` 构建变体。
- 面向纯远程连接场景设计。
- 连接部署在远程服务器上的 Hermes Gateway。
- 不提供 MSIX 安装包。
- 通过 GitHub Actions 每日检查 Hermes 官方最新 Release；如果对应上游 commit 尚未打包，则自动构建并发布。
- 仍可通过 GitHub Actions 手动触发构建。

## 下载

前往项目的 [Releases 发布页面](../../releases)，下载对应平台的包：

- **Hermes-DesktopLight-Windows-x64.zip**
- **Hermes-DesktopLight-Windows-arm64.zip**
- **Hermes-DesktopLight-Linux-x64.AppImage**
- **Hermes-DesktopLight-Linux-arm64.AppImage**

### 使用方法

#### Windows（便携 ZIP）

1. 下载对应架构的 Windows ZIP 压缩包（x64 或 arm64）。
2. 将压缩包解压到任意目录。
3. 运行 `Hermes.exe`。
4. 配置远程 Hermes Gateway 连接。
5. 连接远程 Hermes Agent 并开始使用。

无需安装 MSIX。

#### Linux（AppImage）

1. 下载对应架构的 Linux AppImage（x64 或 arm64）。
2. 赋予可执行权限：`chmod +x Hermes-DesktopLight-Linux-x64.AppImage`。
3. 运行并配置远程 Hermes Gateway 连接。

如果 AppImage 无法在系统上挂载，可使用 `--appimage-extract-and-run` 运行。

## 运行要求

### 桌面客户端

- Windows 10 / 11，或带 FUSE 的 Linux 桌面（AppImage）。
- 可以访问远程 Hermes Gateway。
- 满足对应 Hermes Desktop 版本的运行要求。

### 远程服务器

- Ubuntu 或其他受支持的 Linux 发行版。
- 已安装并配置 Hermes Agent。
- Hermes Gateway 正在运行。
- 拥有可以从外部访问的 HTTPS 地址。
- 已正确配置 Gateway 身份验证。

## 重要说明

- 本项目是非官方社区维护的构建版本。
- 本项目与 NousResearch 没有隶属或官方背书关系。
- 软件基于 Hermes Agent 官方源码构建。
- `light` 变体的目标是纯远程连接模式。
- 设计上，Hermes Agent 和运行环境应保留在远程服务器。
- CI 构建成功并不代表已经证明应用首次启动时绝不会尝试安装本地运行环境。建议在一台干净的电脑上进行首次启动测试。
- 实际兼容性取决于所选择的上游源码版本。

## 许可证与上游项目

Hermes Desktop Light 基于 Hermes Agent 官方项目构建。

- 上游项目：https://github.com/NousResearch/hermes-agent
- 上游许可证及版权声明：请参考上游仓库。
- 本仓库内容：社区构建工作流及 Release 打包配置。

重新分发或修改构建版本前，请仔细阅读上游项目的许可证及相关版权声明。
