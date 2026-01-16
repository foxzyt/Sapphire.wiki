# The Sapphire Philosophy

The design of Sapphire is guided by a specific set of principles that prioritize developer flexibility, execution efficiency, and a seamless bridge between low-level system performance and high-level scripting logic.



## Core Principles

* **Optional Strictness (Soft Mode)**: Sapphire introduces the concept of Soft Mode, allowing developers to decide whether the VM should halt on type mismatches and non-fatal errors or attempt to recover and continue execution.
* **Stack-Based Execution**: The VM utilizes a stack-based architecture for its simplicity and efficiency in interpreting bytecode instructions.
* **Implicit Result Handling**: Most operations and functions in Sapphire are designed to return a value by default, typically `nil` if no explicit return is provided, ensuring the stack remains predictable.

## The Bytecode Pipeline

Sapphire follows a traditional but optimized pipeline to ensure that the transition from human-readable code to machine execution is as fast as possible:

1. **Tokenization**: The Lexer breaks source code into the smallest possible units of meaning.
2. **Analysis**: The Parser enforces the language's grammar rules and validates structural integrity.
3. **Compilation**: The Compiler converts the validated structure into a compact binary format (Opcodes).
4. **Interpretation**: The VM executes the bytecode using a high-speed dispatch table to minimize overhead.



## Design Trade-offs

* **Manual vs. Managed**: While Sapphire uses a Garbage Collector to manage object lifecycles, it provides explicit control over global state and module loading to prevent memory bloat in long-running applications.
* **Intermediate Representation**: By compiling to an intermediate bytecode (`.sbc`), Sapphire avoids the overhead of parsing text at runtime while maintaining portability across different systems.
* **UI Integration**: Unlike many scripting languages that require external libraries for graphics, Sapphire treats UI as a first-class citizen with its integrated IMGUI system.

## Future-Proofing

The choice of using 16-bit constant offsets and 8-bit opcodes provides a lightweight footprint, while the architecture is designed to eventually scale to 32-bit offsets if the complexity of compiled scripts requires it.