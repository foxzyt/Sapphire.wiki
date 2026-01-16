# The Soft Mode Paradigm

The **Soft Mode** is a specialized execution state in the Sapphire Virtual Machine designed to prioritize program continuity over strict error enforcement. When enabled, the VM and Compiler attempt to suppress non-fatal errors that would typically terminate a process, such as type mismatches or missing global references.

## Enabling Soft Mode

Soft Mode is not a command-line flag but is instead triggered by the content of the source code itself. To enable this mode, you must include a specific configuration string anywhere within your script:

```sapphire
bool config_soft_mode = true;
```

The system utility scans the source file for this exact substring before compilation begins. If found, the `soft_mode` flag is set to `true` on the VM instance.

## Behavioral Differences

### 1. Type Compatibility

In standard execution, the `+` operator requires strictly two numbers or two strings. In Soft Mode, if the types are incompatible (e.g., adding a number to a boolean), the compiler suppresses the error and the VM pushes a `nil` value or an empty result instead of crashing.

### 2. Global Variable Access

When a script attempts to access a global variable that has not been defined:

- **Standard Mode**: The VM returns a runtime error and halts.
- **Soft Mode**: The VM pushes a `nil` value onto the stack and continues execution.

### 3. Native Function Safety

Native modules like **SFML**, **Math**, and **HTTP** use the Soft Mode flag to decide how to handle incorrect argument counts. If Soft Mode is active, the engine will often print a warning to the console but allow the script to proceed with a default return value.

## Use Cases and Risks

| Aspect | Standard Mode | Soft Mode |
|------|---------------|-----------|
| Debugging | Easier to catch logic errors early. | Harder to track why values are becoming `nil`. |
| Stability | Strict and predictable. | High uptime for non-critical applications. |
| Performance | Minimal overhead. | Identical performance; only error logic changes. |

## Technical Implementation

During the compilation phase, the Parser references the `vm->soft_mode` flag to bypass `error()` function calls during binary operator analysis. Similarly, the VM’s main execution loop (`run()`) checks this flag during `OP_GET_GLOBAL` and `OP_ADD` instructions to prevent the interpreter from returning `false`.
