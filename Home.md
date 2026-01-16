# Home

Welcome to the official documentation for **Sapphire**, a high-performance, stack-based bytecode virtual machine and programming language. Sapphire is designed to provide a balance between ease of use and low-level execution control, featuring a custom compiler, a robust execution engine, and an integrated Immediate Mode Graphical User Interface (IMGUI) system.



---

## Core Features

* **Bytecode Execution**: Source code is compiled into a custom binary format (`.sbc`) for optimized, portable execution.
* **Automatic Memory Management**: A built-in Mark-and-Sweep Garbage Collector manages memory allocation and deallocation for all objects.
* **SapphireUI**: A powerful UI engine backed by SFML, allowing for the creation of desktop applications directly within the language.
* **Soft Mode**: A unique execution flag that allows scripts to continue running by suppressing non-fatal runtime and type errors.
* **Extensible Natives**: A straightforward C++ API for registering native functions, classes, and modules such as `HTTP`, `JSON`, and `Math`.

---

## System Architecture

Sapphire operates through a structured compilation and execution pipeline:

1.  **The Lexer**: Scans raw `.sp` source files and converts them into a stream of tokens.
2.  **The Parser**: Analyzes tokens using a recursive descent strategy to generate bytecode instructions (Opcodes).
3.  **The Compiler**: Packages bytecode, constants, and function metadata into a `Chunk`.
4.  **The VM**: A stack-based virtual machine that interprets bytecode using a high-speed dispatch table.



---

## Instruction Set and Modules

The language functionality is extended through a series of internal opcodes and built-in modules:

* **Instruction Set**: A comprehensive list of Opcodes used for stack manipulation, control flow, and arithmetic.
* **IO Module**: Supports file system operations including reading, writing, and deleting files.
* **Math Module**: Provides advanced mathematical functions including trigonometry, square roots, and random number generation.
* **HTTP Module**: Enables network communication via GET and POST requests.
* **System Module**: Allows interaction with the host operating system, environment variables, and clipboard.