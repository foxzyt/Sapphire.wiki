# The Sapphire Documentation

<details open>
<summary><b>Part 1: Getting Started</b></summary>

* [1.1 Welcome to Sapphire](Welcome-to-Sapphire)
* [1.2 The Sapphire Philosophy](The-Sapphire-Philosophy)
* [1.3 Source vs. Bytecode](Source-vs-Bytecode)
* [1.4 Configuring the Runtime](Configuring-the-Runtime)
* [1.5 The Soft Mode Paradigm](The-Soft-Mode-Paradigm)
* [1.6 Runtime Interaction and Binary Distribution](Installation-and-CLI)
* [1.7 Project Directory Structure](Project-Directory-Structure)
* [1.8 The Build System](The-Build-System)
* [1.9 Your First Script](Your-First-Script)
* [1.10 Versioning & History](Versioning-and-History)
</details>

<details>
<summary><b>Part 2: Lexical Analysis</b></summary>

* [2.1 Lexer Fundamentals](Lexer-Fundamentals)
* [2.2 Token Anatomy](Token-Anatomy)
* [2.3 Keyword Registry](Keyword-Registry)
* [2.4 Scanning Identifiers](Scanning-Identifiers)
* [2.5 Numeric Literals](Numeric-Literals)
* [2.6 String Scanning](String-Scanning)
* [2.7 Operator Tokenization](Operator-Tokenization)
* [2.8 Whitespace & Comments](Whitespace-and-Comments)
* [2.9 Error Handling in Lexer](Error-Handling-in-Lexer)
* [2.10 Lexer Performance](Lexer-Performance)
</details>

<details>
<summary><b>Part 3: Parser & Grammar</b></summary>

* [3.1 Recursive Descent Parsing](Recursive-Descent-Parsing)
* [3.2 The ParseRule Table](The-ParseRule-Table)
* [3.3 Pratt Parsing Logic](Pratt-Parsing-Logic)
* [3.4 Top-Level Declarations](Top-Level-Declarations)
* [3.5 Statement Parsing](Statement-Parsing)
* [3.6 Expression Parsing](Expression-Parsing)
* [3.7 Parsing Constants](Parsing-Constants)
* [3.8 Synchronization & Panic](Synchronization-and-Panic)
* [3.9 Consume & Advance](Consume-and-Advance)
* [3.10 Parser Constraints](Parser-Constraints)
</details>

<details>
<summary><b>Part 4: Type System</b></summary>

* [4.1 The Sapphire Value](The-Sapphire-Value)
* [4.2 Static vs Dynamic Checks](Static-vs-Dynamic-Checks)
* [4.3 The Nil Type](The-Nil-Type)
* [4.4 Boolean Logic](Boolean-Logic)
* [4.5 Numeric Types](Numeric-Types)
* [4.6 String Objects](String-Objects)
* [4.7 Type Names](Type-Names)
* [4.8 Type Compatibility](Type-Compatibility)
* [4.9 Explicit Casting](Explicit-Casting)
* [4.10 Soft Mode Typing](Soft-Mode-Typing)
</details>

<details>
<summary><b>Part 5: Variables & Scoping</b></summary>

* [5.1 Global Variables](Global-Variables)
* [5.2 Local Variables](Local-Variables)
* [5.3 Scope Depth](Scope-Depth)
* [5.4 Variable Shadowing](Variable-Shadowing)
* [5.5 Initialization Rules](Initialization-Rules)
* [5.6 Resolving Locals](Resolving-Locals)
* [5.7 The Local Array Limits](The-Local-Array-Limits)
* [5.8 Defining Globals](Defining-Globals)
* [5.9 Setting Globals](Setting-Globals)
* [5.10 Constant Pool Globals](Constant-Pool-Globals)
</details>

<details>
<summary><b>Part 6: Functions & Closures</b></summary>

* [6.1 Function Declarations](Function-Declarations)
* [6.2 Function Arity](Function-Arity)
* [6.3 Return Type Checking](Return-Type-Checking)
* [6.4 The Call Stack](The-Call-Stack)
* [6.5 CallFrame Architecture](CallFrame-Architecture)
* [6.6 Native C++ Bindings](Native-Bindings)
* [6.7 Closure Capturing](Closure-Capturing)
* [6.8 The clock() Native](The-clock-Native)
* [6.9 Implicit Returns](Implicit-Returns)
* [6.10 Recursive Functions](Recursive-Functions)
</details>

<details>
<summary><b>Part 7: Object Oriented Programming</b></summary>

* [7.1 Class Declarations](Class-Declarations)
* [7.2 ObjClass Structure](ObjClass-Structure)
* [7.3 Instancing Logic](Instancing-Logic)
* [7.4 Fields & Properties](Fields-and-Properties)
* [7.5 Method Binding](Method-Binding)
* [7.6 The this Keyword](The-this-Keyword)
* [7.7 Class vs Static Functions](Class-vs-Static)
* [7.8 Object Printing](Object-Printing)
* [7.9 Memory Layout](Memory-Layout)
* [7.10 Dynamic Runtime Fields](Dynamic-Runtime-Fields)
</details>

<details>
<summary><b>Part 8: Arrays & Collections</b></summary>

* [8.1 Array Literals](Array-Literals)
* [8.2 The SapphireArray Type](The-SapphireArray-Type)
* [8.3 Subscript Access](Subscript-Access)
* [8.4 Subscript Assignment](Subscript-Assignment)
* [8.5 ListUtil Module Overview](ListUtil-Module)
* [8.6 Appending Data](Appending-Data)
* [8.7 Removing Elements](Removing-Elements)
* [8.8 Searching Arrays](Searching-Arrays)
* [8.9 Multi-dimensional Arrays](Multi-dimensional-Arrays)
* [8.10 The len() Function](The-len-Function)
</details>

<details>
<summary><b>Part 9: VM Architecture</b></summary>

* [9.1 VM Core Structure](VM-Core-Structure)
* [9.2 Instruction Pointer (IP)](Instruction-Pointer)
* [9.3 The Value Stack](The-Value-Stack)
* [9.4 Dispatch Table Gotos](Dispatch-Table-Gotos)
* [9.5 Resetting the VM](Resetting-the-VM)
* [9.6 Global Storage Map](Global-Storage-Map)
* [9.7 Gray Stack Tracking](Gray-Stack-Tracking)
* [9.8 The Interpret Engine](The-Interpret-Engine)
* [9.9 FRAMES and STACK Limits](VM-Limits)
* [9.10 Singleton g_current_vm](Singleton-Pointer)
</details>

<details>
<summary><b>Part 10: Instruction Set</b></summary>

* [10.1 Constant Opcodes](Constant-Opcodes)
* [10.2 Literal Opcodes](Literal-Opcodes)
* [10.3 Stack Operations](Stack-Operations)
* [10.4 Variable Access Ops](Variable-Access-Ops)
* [10.5 Property Access Ops](Property-Access-Ops)
* [10.6 Arithmetic Operations](Arithmetic-Operations)
* [10.7 Comparison Operations](Comparison-Operations)
* [10.8 Control Flow Opcodes](Control-Flow-Opcodes)
* [10.9 Call and Return Ops](Call-and-Return-Ops)
* [10.10 Special Operations](Special-Operations)
</details>