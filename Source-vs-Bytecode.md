# Source vs. Bytecode

The Sapphire ecosystem operates using two primary file formats: the human-readable source file (`.sp`) and the compiled binary format (`.sbc`). Understanding the distinction between these two is essential for optimizing performance and distributing applications.



## Source Code (.sp)

Source files contain raw Sapphire code written in plain text. When you run a source file directly, the system must perform the entire compilation pipeline—lexing, parsing, and bytecode generation—every time the script is executed.

* **Execution Method**: Direct interpretation via the Sapphire CLI.
* **Flexibility**: Ideal for development and rapid prototyping where code changes frequently.
* **Portability**: Readable on any text editor but requires the full compiler logic to run.

## Bytecode (.sbc)

Bytecode is a compact, binary representation of your program after it has been processed by the Sapphire compiler. This format contains specific opcodes, constant pools, and function metadata that the VM can execute immediately without any parsing overhead.

* **Execution Method**: Loaded directly by the VM or via the runner tool.
* **Performance**: significantly faster startup times as the lexing and parsing stages are skipped.
* **Security**: Provides a basic layer of code obfuscation since the original source text is removed.

## The Compilation and Execution Workflow

To achieve the best performance, Sapphire requires a two-step process: you must explicitly compile the source into bytecode and then command the VM to execute that bytecode.

### Step 1: Compiling to Bytecode

You must use the compiler to transform your script into a binary format. This is done through the `compile` command, which invokes the parser and serializes the resulting instructions into a `.sbc` file.



### Step 2: Executing Bytecode

Once you have generated the binary file, you must tell Sapphire to run it. The VM reads the `SBC2` header, verifies the version, and loads the constants and code into memory for immediate execution.



## Summary Table

| Feature | Source (.sp) | Bytecode (.sbc) |
| :--- | :--- | :--- |
| **Format** | Plain Text | Binary |
| **Load Speed** | Slower (requires parsing) | Faster (direct load) |
| **Tool** | `sapphire <file.sp>` | `sapphire <file.sbc>` |
| **Structure** | Tokens and Grammar | Opcodes and Constants |