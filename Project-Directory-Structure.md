# Project Directory Structure

This section documents the **internal directory structure of the Sapphire language itself**, not user projects. It describes how the Sapphire source tree is organized for development, compilation, and maintenance of the language runtime, compiler, and virtual machine.

## Root Directory

At the top level, the Sapphire repository is organized to clearly separate build configuration, third-party dependencies, source code, and tests.

```
sapphire/
├── libs/
├── build/
├── src/
├── tests/
├── CMakeLists.txt
└── README.md
```

### Root Files

- **README.md**  
  Provides a high-level overview of Sapphire, build instructions, and general documentation for contributors.

- **CMakeLists.txt**  
  The primary build configuration file used by CMake.  
  It defines:
  - Compiler options
  - Target binaries
  - Include directories
  - Linked libraries
  - Platform-specific build rules

## libs/

The `libs/` directory contains **all third-party and external libraries** required to compile Sapphire.

Typical contents include:
- Graphics libraries (SFML)
- Networking and HTTP dependencies
- JSON and SSL libraries.

These libraries are **not part of Sapphire’s core logic**, but are required for optional modules or native bindings. Keeping them isolated ensures:
- Cleaner source code
- Easier dependency updates
- Reproducible builds

## build/

The `build/` directory contains **all generated build artifacts** produced by CMake and the compiler.

This directory may include:
- Object files
- Generated binaries (`sapphire.exe`, shared libraries, etc.)
- Intermediate CMake files
- Platform-specific build outputs

The `build/` folder is considered **disposable** and can be safely deleted and regenerated at any time.

## src/

The `src/` directory contains **the complete implementation of the Sapphire language**. This is the core of the project.

It includes, but is not limited to:

### Virtual Machine (VM)

- `vm.cpp`
- `vm.h`

Responsible for:
- Bytecode execution
- Stack management
- Call frames
- Runtime error handling
- Soft Mode enforcement

### Parser

- `parser.cpp`
- `parser.h`

Responsible for:
- Grammar rules
- Expression parsing
- Statement parsing
- Pratt parsing logic
- Compile-time error detection

### Lexer (Scanner)

- `lexer.cpp`
- `lexer.h`

Responsible for:
- Tokenizing source code
- Keyword recognition
- Literal scanning
- Comment and whitespace handling

### Core Definitions

Additional critical files include:
- `token.h` — token types and structures
- `opcodes.h` — VM instruction definitions
- `value.h` — Sapphire value representation
- `object.h` — runtime object model
- `compiler.cpp / compiler.h` — bytecode generation
- Native module bindings and utilities

All language behavior, from syntax to runtime execution, originates in this directory.

## tests/

The `tests/` directory contains:
- Unit tests
- Regression tests
- Language feature validation scripts

These tests ensure:
- Compiler correctness
- VM stability
- Backward compatibility
- Bug prevention across versions

## Design Rationale

This structure reflects Sapphire’s design goals:

- **Clear separation of concerns**
- **Reproducible builds**
- **Easy onboarding for contributors**
- **Maintainable compiler and VM codebase**

By isolating dependencies, build artifacts, and core logic, Sapphire remains scalable as the language evolves.
