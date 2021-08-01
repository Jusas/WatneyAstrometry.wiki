# Overview

The CLI app is a simple command line interface to the Watney solver. It can be used to run both nearby and blind solves, and outputs the solve result to either stdout (console) or to a file in either JSON or TSV format. It currently supports the common file formats JPEG and PNG and additionally simple standard conforming monochrome FITS files. It's multi-platform, meaning that it runs on Windows, Linux and MacOS. The full list of supported OSes and architectures is longer, as the executables are built with .NET 5 it should run on whatever architectures and platforms it supports. See the [official supported OS list here](https://github.com/dotnet/core/blob/main/release-notes/5.0/5.0-supported-os.md).

# Versions and OSes

Binaries will be provided for the most common platforms:
| OS | Architecture | RID | Notes |
|----|--------------|-----|-------|
| Windows | x64 | win-x64 | Portable Windows |
| Linux | x64 | linux-x64 | Most desktop distributions like CentOS, Debian, Fedora, Ubuntu, and derivatives |
| Linux | arm64 | linux-arm64 | Linux distributions running on 64-bit ARM like Ubuntu Server 64-bit on Raspberry Pi Model 3+ |
| OSX | x64 | osx-x64 | Minimum OS version is macOS 10.12 Sierra |

For convenience reasons, the binaries are distributed as single-file self-contained executables and therefore do not require the dotnet runtime installed. The downloads can be found from the **[Releases page](https://github.com/Jusas/WatneyAstrometry/releases).**

For any other OS/arch combination, if its supported by the .NET 5 platform it can be manually compiled.