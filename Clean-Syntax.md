# Clean Syntax

Programs for the [[Object-Oriented Programming|Object-Oriented-Programming]] runtime are verbose: every statement needs `[run]{ ... }`, every argument goes inside `{...}`, parameters are `$arg1`, `$arg2`..., and conditionals are separate named rules.

**Clean syntax** is a small Java/JavaScript-like language for writing those programs. A converter, [`humo/tools/hl2humo.py`](https://github.com/fpetrola/humo/blob/master/humo/tools/hl2humo.py), translates it into plain Humo, and the result runs on the normal interpreter. The language adds nothing to Humo itself: every construct becomes productions of the OOP runtime.

The same method in both forms:

```js
method dot(dx, dy) {
    sys.plot(this.ox + dx, this.oy + dy, this.color)
}
```

```css
$Pen.dot {
    [run]{ this.set_ppdotdx ({$arg1}) }
    [run]{ this.set_ppdotdy ({$arg2}) }
    [run]{ sys.add ({this.ox}, {this.ppdotdx}) }
    [run]{ sys.put ({h:}, {1}, {sys.result}) }
    [run]{ sys.add ({this.oy}, {this.ppdotdy}) }
    [run]{ sys.put ({h:}, {2}, {sys.result}) }
    [run]{ sys.plot ({h:1.}, {h:2.}, {this.color}) }
}
```

The sprites example ([`humo-sprites.hl`](https://github.com/fpetrola/humo/blob/master/humo/tests/t2/humo-sprites.hl)) converted this way produces exactly the same frames as the hand-written [`humo-sprites.humo`](https://github.com/fpetrola/humo/blob/master/humo/tests/t2/humo-sprites.humo).

---

## 1. Usage

```
cd humo
python3 tools/hl2humo.py tests/t2/humo-sprites.hl tools/oop-runtime.humo > sprites.humo
```

The converter prepends the runtime ([`tools/oop-runtime.humo`](https://github.com/fpetrola/humo/blob/master/humo/tools/oop-runtime.humo)) to the generated code. Run the result as any OOP program: remove spaces, tabs and line breaks and use the trie-based interpreter (see [[Running a program|Object-Oriented-Programming#5-running-a-program]]).

---

## 2. A complete example

```js
class Sys {
    static add   native { [run]{ <**>calc{<*>arg1 [+] $arg2 [=]} } [run]{ <..>[_sys.]result {<*>calc} } }
    static rule  native { [run]{ <**>calc{<**>$arg1 $arg2 $arg3} } [run]{ <*>calc } }
    static put   native { [run]{ <..>$arg1 $arg2 [.] {<*>arg3} } }
    static get   native { [run]{ <**>calc{<*>arg1 $arg2 [.]} } [run]{ <..>[_sys.]result {<*>calc} } }
    static frame native { [run]{ <**>fr{<*>arg1} } }
}

class Calc {
    prop total

    method sum3(a, b, c) {
        this.total = a + b + c
        sys.frame(this.total)
    }

    method check(v) {
        if (v != 7) {
            sys.frame(different)
        } else {
            sys.frame(equal)
            if (this.total == 9) {
                sys.frame(nested)
            }
        }
    }
}

main {
    var sys = new Sys
    var calc = new Calc
    calc.sum3(2, 3, 4)
    calc.check(7)
    calc.check(5)
}
```

Output: `$fr{9} $fr{equal} $fr{nested} $fr{different}`.

---

## 3. Reference

### 3.1 Program structure

| Clean syntax | Meaning |
| :--- | :--- |
| `class X { ... }` | a class |
| `class X extends Y { ... }` | a subclass; methods of `Y` are inherited and can be overridden |
| `prop a, b, c` | properties |
| `method m(p, q) { ... }` | a method with named parameters |
| `static s native { ... }` | a static method whose body is written directly in Humo (used for the `Sys` primitives) |
| `rule name:value { ... }` | a named rule, as in [[section 3.9|Object-Oriented-Programming#39-conditionals-and-loops]] (rarely needed now that there is `if`) |
| `main { ... }` | the program entry point |
| `// ...` | comment |

### 3.2 Statements

| Clean syntax | Generated Humo |
| :--- | :--- |
| `var x = new C` | `#declare {x};` at the top, `cm.createClass ({C})` once, and `[run]{ var {x} = new C }` |
| `this.p = e` | `[run]{ this.set_p ({e}) }` |
| `obj.p = e` | `[run]{ obj.set_p ({e}) }` |
| `obj.m(a, b)` | `[run]{ obj.m ({a}, {b}) }` |
| `obj.m()` | `[run]{ obj.m ({}) }` |
| `obj.m(a, )` | an empty last argument: `[run]{ obj.m ({a}, {}) }` |
| `if (a == b) { ... } else { ... }` | see 4.1 |

`cm` (the class maker) is created automatically, and `createClass` is generated for every class used with `new`, in order of first use.

### 3.3 Expressions

An expression is one of:

* a literal word or number: `40`, `yes`, `red`, `item:`
* a parameter: `dx`
* a property: `this.x`, `sys.result`
* a sum: `a + b + c`

Expressions can be used on the right of `=`, as call arguments and on both sides of `==` / `!=`.

---

## 4. How it is translated

### 4.1 `if` / `else`

Humo has no comparison, so equality uses the key/value store of `sys.put` / `sys.get`:

```css
[run]{ sys.put ({eq:}, {a}, {no}) }     [comment] {eq:a = no}
[run]{ sys.put ({eq:}, {b}, {yes}) }    [comment] {eq:b = yes, overwrites eq:a only if a equals b}
[run]{ sys.get ({eq:}, {a}) }           [comment] {sys.result = yes when a equals b}
[run]{ sys.rule ({if1:}, {sys.result}, {}) }
```

The branches become the rules `$if1:yes { ... }` and `$if1:no { ... }`. A missing `else` simply leaves `$if1:no` undefined, so nothing happens. `!=` swaps the two branches. This works for any value, numbers or words, without extra tables.

### 4.2 Sums

`a + b + c` chains `sys.add` calls. When a sum is used as an argument, its result is stored in a register `h:1.`, `h:2.`, ... (one per argument position), so a call can take several computed arguments:

```css
[run]{ sys.add ({this.ox}, {this.ppdotdx}) }
[run]{ sys.put ({h:}, {1}, {sys.result}) }
[run]{ sys.add ({this.oy}, {this.ppdotdy}) }
[run]{ sys.put ({h:}, {2}, {sys.result}) }
[run]{ sys.plot ({h:1.}, {h:2.}, {this.color}) }
```

### 4.3 Parameters

`$arg1` ... `$arg6` are redefined by **every** call, so after `sys.add(...)` a method's own `$arg2` is gone. The converter therefore copies the parameters into hidden properties when the method starts (`pp<method><param>`, for example `ppdotdx`) and reads them from there. This also makes them visible inside `if` branches, which run as separate rules.

---

## 5. Limitations

* **Only `+`**, and only for the sums listed in the runtime's `a+b=` table. `-`, `*`, `<` and `>` would need new tables.
* **No `else if`**: nest an `if` inside the `else`.
* **Parameters are not reentrant.** They live in properties of the instance, so a method that calls itself overwrites the caller's values. Recursion without parameters (like `World.visit`) is fine.
* **No nested calls in expressions**: methods return no value. Call first and use `sys.result`.
* **Line-based parser**: one statement per line, `{` at the end of the `class` / `method` / `if` line, and `} else {` on a single line.
* **Name rules still apply**: avoid short object names and names that are prefixes of others (see [[Pitfalls|Object-Oriented-Programming#6-pitfalls]]).

---

## 6. Full example

[`humo/tests/t2/humo-sprites.hl`](https://github.com/fpetrola/humo/blob/master/humo/tests/t2/humo-sprites.hl) is the sprites animation in clean syntax:

```js
class Sprite {
    prop x, y, dx, dy, paint

    method step() {
        sys.next(this.x, this.dx)
        this.x = sys.result
        sys.next(this.y, this.dy)
        this.y = sys.result
        if (this.x == 33) {
            this.dx = L
        }
        if (this.x == 0) {
            this.dx = R
        }
        if (this.y == 19) {
            this.dy = U
        }
        if (this.y == 0) {
            this.dy = D
        }
    }
}

class World {
    method run() {
        this.tick()
        if (this.going == yes) {
            this.run()
        } else {
            sys.frame(end)
        }
    }
}
```

![Humo sprites](https://raw.githubusercontent.com/fpetrola/humo/master/humo-sprites.gif)
