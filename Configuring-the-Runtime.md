# Installation and CLI

To use the Sapphire environment, you must install the pre-compiled binaries from the official releases. This guide covers the installation process and the primary commands available through the Command Line Interface (CLI).

## Installation

Sapphire is distributed as a binary release. You do not need to clone the repository to use the language; instead, follow these steps to set up your environment:

1. **Download**: Obtain the latest release archive (e.g., `Sapphire-v1.0.6`) from the official GitHub repository.
2. **Extract**: Unpack the contents of the archive to a permanent directory on your system.
3. **Path Configuration**: To run Sapphire from any terminal window, add the `build` folder inside the extracted directory to your system's PATH environment variable.

## Command Line Interface (CLI)

The `sapphire` executable is a multi-purpose tool used for executing scripts, compiling bytecode, and managing plugins.

### Displaying Information

To verify your installation and view version details, use the `--info` flag:

```bash
C:\Users\berna\Downloads\mods\Sapphire-v1.0.6\Sapphire-v1.0.5\build>sapphire --info
```

This command displays the Sapphire logo, version number, build date, and a summary of available usage options.

### Usage Options

| Command | Description |
|-------|-------------|
| `sapphire <script.sp>` | Compiles and executes a raw source script immediately. |
| `sapphire <bytecode.sbc>` | Executes a pre-compiled bytecode file via the VM. |
| `sapphire compile <in.sp> <out.sbc>` | Specifically triggers the compiler to save binary bytecode to disk. |
| `sapphire mine get <plugin>` | Searches and downloads a plugin from the **Mine** repository. |
| `sapphire --info` | Shows versioning and developer information. |

### Technical Specifications

The current stable build includes the following metadata:

- **Version**: 1.0.6 (build 0031-12282025)  
- **Release Date**: December 28, 2025  
- **Developer**: Bernardo Alvim  
- **License**: MIT License  

### Plugin Management (Mine)

The `mine get` command automates the acquisition of external modules. When invoked, the tool attempts to download the specified `.sp` file from the remote **Sapphire-Mine** repository and stores it in the local `appdata` directory for future imports.
