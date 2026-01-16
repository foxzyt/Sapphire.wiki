This section describes how Sapphire programs behave at runtime and how compiled artifacts are distributed and executed across different environments. It focuses on the interaction between source code, bytecode, and the Sapphire Virtual Machine (SVM), as well as best practices for binary distribution.

## Runtime Interaction

At runtime, Sapphire operates through a stack-based Virtual Machine responsible for executing compiled bytecode instructions (`.sbc`). The VM manages memory, global scope, native bindings, and error handling according to the execution mode (Standard Mode or Soft Mode).

### Execution Flow

1. **Source Input**  
   A `.sp` source file is provided to the Sapphire CLI.

2. **Compilation Phase**  
   - The lexer tokenizes the source.
   - The parser builds expressions and statements.
   - Bytecode is generated and optionally written to disk.
   - Configuration flags (such as `soft_mode`) are detected before compilation.

3. **VM Initialization**  
   - A new VM instance is created.
   - Native libraries (Math, IO, SFML, HTTP, etc.) are registered.
   - Global variables and constants are initialized.

4. **Bytecode Execution**  
   - Instructions are executed sequentially in the VM loop.
   - The stack is used for operands and return values.
   - Errors are either enforced or suppressed depending on execution mode.

### Interaction with Native Modules

Sapphire provides native functions implemented in C/C++ for performance and system access. During runtime:

- Native calls are resolved via an internal function table.
- Arguments are validated before execution.
- Return values are pushed back onto the VM stack.
- In Soft Mode, invalid calls may return default or `nil` values instead of terminating execution.

### Error Handling at Runtime

- **Standard Mode**:  
  Any runtime error (invalid opcode, missing global, type mismatch) halts execution immediately.
- **Soft Mode**:  
  Non-fatal errors are suppressed, warnings may be logged, and execution continues.

## Binary Distribution

Sapphire separates source code distribution from execution through a portable bytecode format.

### Bytecode Files (`.sbc`)

- Platform-independent binary representation of Sapphire programs.
- Generated using:
  ```bash
  sapphire compile input.sp output.sbc
  ```
- Executed using:
  ```bash
  sapphire output.sbc
  ```

### Advantages of Bytecode Distribution

- **Source Protection**: Original `.sp` files are not required.
- **Faster Startup**: Parsing and compilation are skipped.
- **Consistency**: Identical behavior across systems with the same VM version.
- **Smaller Footprint**: Bytecode is often more compact than source.

### Compatibility Guarantees

- Bytecode is guaranteed to be compatible within the same **major** Sapphire version.
- Minor updates preserve opcode layout whenever possible.
- Loading incompatible bytecode results in a VM version error.

### Distribution Models

Common ways to distribute Sapphire applications:

- **Script-based**: Ship `.sp` files for modding or educational use.
- **Binary-based**: Ship `.sbc` files for closed-source or commercial projects.
- **Embedded**: Integrate the Sapphire VM into a host application and load bytecode at runtime.

## Security Considerations

- Bytecode is not encrypted and can be reverse-engineered.
- Sensitive logic should be implemented in native modules when necessary.
- Future versions may include optional bytecode obfuscation.

## Summary

Runtime interaction in Sapphire is centered around a lightweight, configurable Virtual Machine capable of balancing strict correctness and fault tolerance. Binary distribution through `.sbc` files enables efficient, portable, and flexible deployment of Sapphire applications across multiple systems.
