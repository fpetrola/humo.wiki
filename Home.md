
# 🤖 Humo: A Dynamic String-Rewriting System

**Humo** is a computational model proven to be **Turing Complete**, built entirely upon **string rewriting** and **recursive substitution**. It differs fundamentally from traditional interpreters by operating only on a single, continuous string of text and possessing no internal keywords or reserved memory structures.

## 1. Theoretical Foundation

Formally, Humo functions as a **Dynamic Semi-Thue System** where the set of substitution rules evolves during execution.

### The Axiom: `pattern{replacement}`

The engine recognizes only one primitive operation: the **Rule Definition**.

1.  **Definition Phase:** When the engine encounters `pattern{replacement}`, it registers that the string `pattern` maps to `replacement`.
2.  **Expansion Phase:** When the engine encounters `pattern` later, it replaces it with `replacement`.

The core principle is **recursive expansion**: the output of a substitution is immediately re-scanned. This capability is what allows the program to **dynamically modify its own rule set** (meta-programming) and create complex control flow. Crucially, all standard syntax (e.g., `[run]`, `$`) is **user-defined convention**, not part of the engine itself.

---

## 2. Core Mechanisms (The Humo Patterns)

Due to the parser's strict forward-moving nature, specific architectural patterns are mandatory to simulate common programming concepts.

### A. Dynamic State Mutation (Mutable Variables)

To simulate a mutable variable (e.g., `$x`), the program must output a new definition that **overwrites** the old one. This requires the **Split-Prefix Technique** to trick the parser into accepting a definition instead of retrieving a value.

| Concept | Action Required | Humo Pattern |
| :--- | :--- | :--- |
| **Problem** | Directly outputting `$x{newValue}` fails because the parser resolves `$x` to its `oldValue` immediately. | |
| **Solution** | A rule is used to output the prefix, forcing the parser to construct the full definition string after the prefix has been inserted. | Define `_$` as `$`. Then: `[run]{ _$_x{newValue} }` |
| **Result** | The engine resolves `_$` to `$`, leaving the string `$x{newValue}` to be parsed as a **new definition instruction**, updating the state of `$x`. | |

### B. Computation via Symbolic Concatenation

Humo lacks an internal Arithmetic Logic Unit (ALU). All arithmetic is performed by transforming calculations into a **pattern matching lookup** against a pre-calculated table.

1.  **Delimiter Substitution:** To prevent the parser from breaking its variable search (e.g., stopping after `$a` when encountering `_`), **every component of the final lookup key, including delimiters, must be the result of a substitution.**
    *Example:* Define `_DELIMITER{_}`.

2.  **Sequential Resolution:** The values of the operands are fully resolved before being concatenated into the final key.

| Step | Humo Code/State | Engine Action |
| :--- | :--- | :--- |
| **1. Token Resolution** | `[run]{ [variable] TmpToken{ $a _DELIMITER $b } }` | Resolves `$a`, then `_DELIMITER`, then `$b` into a single string (e.g., `1_0`). |
| **2. Final Key Construction** | `[run]{ [variable] Result{ SUM_PREFIX $TmpToken } }` | Concatenates `SUM_PREFIX` and `1_0` to form the consumable key (`SUM_1_0`). |
| **3. Lookup** | `[run]{ $Result }` | Looks up the key in the arithmetic table to get the final value (`1`). |

### C. Control Flow via Recursive Dispatch

Control structures (`while`, `if/else`) are achieved through **Dynamic Dispatch** and **Tail Recursion**.

* A method evaluates a condition (e.g., `isZero`).
* It then constructs the name of the *next* rule to execute by concatenating the result with a command prefix: `ACTION_` + `true` or `ACTION_` + `false`.
* **Termination:** `ACTION_false` resolves to an empty string.
* **Recursion:** `ACTION_true` resolves to the method that calls the loop again.

### D. Object-Oriented Programming

These patterns are enough to build a full Java-like object model (classes, properties, methods, `this`, argument lists, inheritance and dynamic dispatch) written in Humo itself. See **[[Object-Oriented Programming|Object-Oriented-Programming]]**.

Those programs can also be written in a compact Java-like **[[Clean Syntax|Clean-Syntax]]**, translated to Humo by a small converter.

---

## 3. Turing Completeness

Humo is confirmed to be **Turing Complete** due to its ability to simulate all necessary components of a **Universal Turing Machine (UTM)**.

This was proven by implementing a functional **Decimal-to-Binary Converter** in Humo, which successfully replicates:

* **Infinite Tape:** Simulated by dynamically defining and redefining variables for tape indices (e.g., `tape_n`).
* **Tape Head Movement:** Implemented via Symbolic Concatenation using `INC_N` and `DEC_N` lookup tables.
* **Transition Function:** Achieved through dynamic dispatch by concatenating the current state and the symbol read: `RULE_` + `state` + `symbol`.

This confirms that the single operation of text substitution is sufficient for general-purpose computation.