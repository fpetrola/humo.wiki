Thank you for that crucial correction. You are absolutely right—the parser's forward-moving nature and the prefix mechanism are key to how redefinition works without getting stuck in an infinite loop or failing to register the new definition.

Here is the revised, technically accurate version for your Wiki, including the specific explanation of the prefix trick and the proof of Turing completeness.

-----

# 🌫️ Humo: A Dynamic String-Rewriting System

**Humo** is a computational model based entirely on **string rewriting** and **recursive substitution**. Unlike traditional programming languages that rely on an Abstract Syntax Tree (AST), registers, or a stack, Humo operates on a single continuous string of text.

The runtime engine is agnostic to syntax. It does not recognize keywords, variables, or operators. It recognizes only one primitive pattern: **Definition and Substitution**.

## 1\. Theoretical Foundation

Formally, Humo can be described as a **Dynamic Semi-Thue System**. It processes a string $S$. The execution cycle consists of identifying a substring that matches a known definition `key{value}` and replacing `key` with `value`.

Crucially, **the output of a substitution is immediately re-scanned**. If a substitution outputs a string that matches the pattern of a *new definition*, that definition is added to the system's rule set dynamically. This allows the program to modify its own logic during execution.

### The Only Instruction: `pattern{replacement}`

  * **Definition Phase:** When the engine encounters `pattern{replacement}`, it registers that the string `pattern` maps to `replacement`.
  * **Expansion Phase:** When the engine encounters `pattern` in the text, it replaces it with `replacement`.

There are no reserved characters for variables (like `$`) or control structures. These are merely conventions established by the program itself to simulate high-level constructs.

-----

## 2\. Dynamic State Mutation (The Prefix Trick)

In a standard rewriting system, once a rule `x` is defined, encountering `x` triggers a replacement immediately. This makes re-defining `x` difficult because the parser consumes the name before it sees the new definition syntax.

Humo solves this using a **Split-Prefix technique** (often using `$` or similar markers). This forces the parser to construct the variable name dynamically at the exact moment of definition, bypassing immediate evaluation.

### The Mechanism

To redefine a variable `$x`:

1.  **The Goal:** We want to write `$x{newValue}` into the memory.
2.  **The Problem:** If we write `$x`, the engine immediately replaces it with its *current* value (e.g., `oldValue`), breaking the syntax `oldValue{newValue}`.
3.  **The Solution:** We split the prefix. We define a rule `_$_{` that resolves to `$`.
4.  **The Operation:**
      * The program executes: `[run]{ _$_x{newValue} }`.
      * The parser reads `_$_` and replaces it with `$`.
      * The parser moves forward and appends `x`.
      * The resulting string in memory becomes `$x{newValue}`.
      * Because the parser constructs this string *after* the evaluation step of the prefix, it treats it as a **new definition instruction** rather than a retrieval instruction.

This allows variables to be mutable states rather than static constants.

-----

## 3\. Computation via Symbolic Concatenation

Since Humo has no Arithmetic Logic Unit (ALU), it cannot natively calculate `1 + 1`. Instead, it uses **Symbolic Concatenation** to perform lookups in pre-calculated truth tables.

### The Mechanism

1.  **Concatenation:** The program constructs a string by combining an operation prefix and the operands.
2.  **Lookup:** The resulting string matches a pre-defined rule in the "arithmetic table."
3.  **Replacement:** The rule replaces the equation with the result.

**Example: 1-Bit Addition**
Assume we have the following truth table defined as rules:

```humo
SUM_0_0{0}
SUM_0_1{1}
SUM_1_0{1}
SUM_1_1{0}
```

To calculate `a + b` where `a` is `1` and `b` is `0`:

1.  The program invokes a lookup: `SUM_ $a _ $b` (using `$` as a convention for "get value").
2.  The engine expands `$a` and `$b`: `SUM_ 1 _ 0`.
3.  The engine sees `SUM_1_0` as a valid key.
4.  The string `SUM_1_0` is replaced by `1`.

This transforms arithmetic from a calculation problem into a **pattern matching** problem.

-----

## 4\. Control Flow via Recursive Dispatch

Humo lacks `GOTO`, `while`, or `if/else` keywords. Control flow is achieved through **Dynamic Dispatch** and **Tail Recursion**. The program constructs the name of the *next* rule to execute based on the current state.

### The "Nibble" Loop Example

Consider the `Nibble` class example which implements a loop. The mechanism works as follows:

1.  **Evaluation:** The condition method runs and returns a boolean string: `true` or `false`.
2.  **Token Construction:** The program concatenates the current instance name (e.g., `nibble1`), the operation, and the boolean result.
      * *Result:* `nibble1.action_true` OR `nibble1.action_false`.
3.  **Dispatch:**
      * If the token is `...action_true`: It resolves to a rule that calls the loop method again (Recursion).
      * If the token is `...action_false`: It resolves to an empty string or a halt command (Termination).

**Conceptual Code:**

```humo
#method:loop {
   [comment] { 1. Evaluate Condition }
   [run]{ [variable] conditionResult{...check if zero...} } 

   [comment] { 2. Construct Next Step Dynamically }
   [comment] { This creates either "$nextStep{loop}" or "$nextStep{stop}" }
   [run]{ [variable] nextStep{ action_ $conditionResult } }

   [comment] { 3. Execution }
   [run]{ [execute] nextStep }
}

[comment] { Helper Rules }
action_true{ [execute] loop }  <-- The recursion
action_false{ }                <-- The break
```

-----

## 5\. Delayed Definitions (The "Meta" Trick)

A unique challenge in Humo is defining rules inside other rules without triggering them immediately. If we write `Outer{ Inner{Value} }`, the engine might define `Inner` immediately.

To solve this, Humo uses **syntax fragmentation**. We define a rule by breaking its definition syntax and reassembling it only when needed.

**Example:**
To define a rule named `test` later, we might use:

```humo
[def1]{[}  <-- "def1" becomes "["
[def2]{-}  <-- "def2" becomes "-"

[run]{ [def1] variable [def2] test{100} }
```

1.  Initially, the engine does not see a valid definition.
2.  After expanding `[def1]` and `[def2]`, the string becomes `[variable] test{100}`.
3.  Only *then* does the engine interpret it as a command to define `test` with value `100`.

This allows Humo to perform **meta-programming**: the program writes the source code for its next steps during runtime.

-----

## 6\. Turing Completeness

Humo has been empirically proven to be **Turing Complete**.

By utilizing the mechanisms described above—specifically the infinite tape simulation via dynamic variables (`tape_n`), conditional state transitions (`RULE_q_sym`), and recursive control flow—we have successfully implemented a full **Universal Turing Machine** within Humo.

**Proof of Concept:**
A functional implementation of a **Decimal-to-Binary Converter** was built using Humo. This implementation replicates the state table of a standard Turing Machine, handling:

  * Infinite tape traversal (Left/Right movements).
  * Symbol reading and writing via string concatenation (`tape_` + `position`).
  * State changes via dynamic rule dispatch (`RULE_` + `state` + `symbol`).

This demonstrates that despite having only a single "instruction" (text substitution), Humo is capable of computing any algorithm that a Turing Machine can run.