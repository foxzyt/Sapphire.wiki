# The Build System

This section describes how Sapphire is built from source, detailing the role of CMake, the directory layout involved in compilation, and the overall build workflow. The build system is designed to be simple, portable, and reproducible across platforms.

## Build Tooling

Sapphire uses **CMake** as its primary build system. CMake is responsible for generating platform-specific build files (Makefiles, Ninja files, Visual Studio solutions, etc.) while keeping the project configuration centralized and consistent.

### Requirements

To build Sapphire from source, the following tools are required:

- A C++17-compatible compiler  
  - GCC / Clang (Linux, macOS)  
  - MSVC (Windows)
- **CMake** (minimum version defined in `CMakeLists.txt`)
- A supported build backend (Make, Ninja, or Visual Studio)

Optional dependencies (such as SFML) must already be present in the `libs/` directory or discoverable by CMake.

## CMakeLists.txt Overview

The root `CMakeLists.txt` file defines:

- Project name and version
- Compiler standards and flags
- Source file aggregation from `src/`
- Include directories (`src/`, `libs/`)
- Output targets (CLI executable, static or shared libraries)
- Platform-specific definitions

All subcomponents of Sapphire are built from a **single unified configuration**, avoiding fragmented build logic.

## Build Workflow

A standard out-of-source build is recommended.

### Step 1: Create the Build Directory

```
mkdir build
cd build
```

### Step 2: Generate Build Files

```
cmake ..
```

This step:
- Detects the compiler and platform
- Locates required libraries
- Configures build options
- Generates backend-specific files

### Step 3: Compile

```
cmake --build .
```

This produces the Sapphire executable and any associated binaries inside the `build/` directory.

## Build Outputs

After a successful build, the `build/` directory typically contains:

- The `sapphire` executable
- Intermediate object files
- CMake cache and configuration files

No source files are modified during this process.

## Configuration Options

Build behavior can be adjusted via CMake options, such as:

- **Debug vs Release builds**
- Enabling or disabling optional native modules
- Platform-specific optimizations

Example:

```
cmake -DCMAKE_BUILD_TYPE=Release ..
```

## Cross-Platform Considerations

- **Windows**: Generates Visual Studio projects or uses Ninja/Make with MSVC or MinGW.
- **Linux**: Typically uses GCC or Clang with Make or Ninja.
- **macOS**: Uses Clang and standard Unix-like build tooling.

CMake abstracts these differences, ensuring consistent build behavior across environments.

## Design Goals

The Sapphire build system is designed to:

- Minimize manual configuration
- Avoid platform-specific build scripts
- Keep dependencies explicit
- Allow clean rebuilds at any time

By relying on CMake and a clean directory structure, Sapphire maintains a reliable and maintainable build process as the project grows.

## Final Note

At the current stage of development, **Sapphire officially supports only 64-bit (x86_64) systems**. Builds for 32-bit architectures are not supported.

Regarding compiler support, there is an important distinction between **official releases** and **experimental/development builds**:

- **Official Releases**  
  - Support **MinGW (64-bit)** only.
  - Precompiled binaries and provided build configurations are tested exclusively with MinGW.

- **Experimental / Development Builds**  
  - It is possible to compile Sapphire using **MSVC**, but this is **not officially supported**.
  - To do so, you must:
    1. Download the `libs.tar.xz` file from the release  
       **Sapphire v1.0.7 Experimental (a) – Required Libraries**
    2. Extract and use those libraries in the `libs/` directory.
    3. Take the `CMakeLists.txt` file from the `devel` branch.
    4. Replace the existing `CMakeLists.txt` in your local copy with the one from `devel`.

With this setup, Sapphire can be successfully compiled using **MSVC**, but stability and compatibility are **not guaranteed**. This path is intended for contributors and advanced users only.

Official MSVC support is planned for future stable releases.
