# Welcome to Sapphire

Sapphire is a high-performance, stack-based programming language and virtual machine environment designed for modularity and ease of integration. The system is built around a custom bytecode architecture that separates the compilation process from the execution environment, allowing for efficient distribution and execution of scripts.



## Project Overview

The Sapphire project consists of several core components working in tandem:

* **Sapphire Compiler**: A front-end that performs lexical analysis and parsing to transform source code into bytecode.
* **Sapphire VM**: A robust virtual machine that executes instructions using a high-speed dispatch table and manages memory via a garbage collector.
* **SapphireUI**: An integrated graphical framework powered by SFML for building immediate-mode user interfaces.

## Core Philosophy

Sapphire was developed with three primary goals in mind:

1. **Performance**: By utilizing a bytecode format and a optimized VM dispatch loop, Sapphire achieves execution speeds suitable for real-time applications and tools.
2. **Safety and Flexibility**: Through the implementation of Soft Mode, the language allows developers to choose between strict type/error checking or a more permissive execution environment.
3. **Integration**: The engine is designed to be highly extensible, allowing for the seamless addition of native C++ functions and classes to the Sapphire environment.



## Development Context

As of the current build (v1.0.6), Sapphire includes a standard library covering essential needs such as file I/O, networking (HTTP), JSON processing, and advanced mathematical operations. The environment supports both direct execution of source scripts (.sp) and the loading of pre-compiled bytecode (.sbc).