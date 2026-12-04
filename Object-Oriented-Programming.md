# Object-Oriented Programming in Humo

Humo has a single operation, `pattern{replacement}`, and no keywords at all. Even so, a small **runtime written in Humo itself** gives it a Java-like object model:

* classes with **properties** and **methods**
* **instances** created with `new`
* method calls with **argument lists**: `obj.method ({a}, {b})`
* **`this`** inside methods
* **static** methods
* **inheritance** and **method overriding** (`cm.extend ({Parent})`)
* **dynamic dispatch** (sending a message whose name is computed at runtime)

Everything in this page is plain string rewriting: classes, `new`, `this`, `(`, `,` and `)` are all productions defined by the runtime.

To write these programs without the escapes and brackets, see **[[Clean Syntax|Clean-Syntax]]**.

![Humo sprites](https://raw.githubusercontent.com/fpetrola/humo/master/humo-sprites.gif)

*The animation above is produced by [`humo/tests/t2/humo-sprites.humo`](https://github.com/fpetrola/humo/blob/master/humo/tests/t2/humo-sprites.humo), a program built entirely with the object model described here.*

---

## 1. Program layout

An object-oriented Humo program has four parts:

```css
[comment] {1. Runtime: escapes, ClassMaker, argument passing, `this` stack, lookup tables}
...                                    (lines 1-321 of humo-sprites.humo)

[comment] {2. Declarations: every global object name}
#declare {cm};
#declare {sys};
#declare {myObject};

[comment] {3. Classes: a class body plus one production per method}
$MyClass:class { ... }
$MyClass.myMethod { ... }

[comment] {4. Main program}
$main { ... }
[run]{ $main }
```

The runtime is the first 321 lines (up to the `[+] {+}  [=] {=} ...` line) of [`humo-sprites.humo`](https://github.com/fpetrola/humo/blob/master/humo/tests/t2/humo-sprites.humo). Copy it as-is at the top of your program.

---

## 2. A first example

```css
#declare {cm};
#declare {sys};
#declare {rex};
#declare {tom};

[comment] {Sys: static helpers. Results are left in sys.result}
$Sys:class {
    [run]{ cm.addStatic ({add}) }
    [run]{ cm.addStatic ({out}) }
}
$Sys.add { [run]{ <**>calc{<*>arg1 [+] $arg2 [=]} } [run]{ <..>[_sys.]result {<*>calc} } }
$Sys.out { [run]{ <**>out{<*>arg1 [|] $arg2} } }

[comment] {Animal: base class}
$Animal:class {
    [run]{ cm.addProperty ({name}) }
    [run]{ cm.addProperty ({age}) }
    [run]{ cm.addMethod ({init}) }
    [run]{ cm.addMethod ({birthday}) }
    [run]{ cm.addMethod ({speak}) }
}
$Animal.init {
    [run]{ this.set_name ({$arg1}) }
    [run]{ this.set_age ({$arg2}) }
}
$Animal.birthday {
    [run]{ sys.add ({this.age}, {1}) }
    [run]{ this.set_age ({sys.result}) }
}
$Animal.speak {
    [run]{ sys.out ({this.name}, {...}) }
}

[comment] {Dog: inherits everything from Animal and overrides speak}
$Dog:class {
    [run]{ cm.extend ({Animal}) }
    [run]{ cm.addMethod ({speak}) }
}
$Dog.speak {
    [run]{ sys.out ({this.name}, {woof}) }
}

$main {
    [run]{ var {cm} = new ClassMaker }
    [run]{ cm.createClass ({Sys}) }
    [run]{ cm.createClass ({Animal}) }
    [run]{ cm.createClass ({Dog}) }

    [run]{ var {sys} = new Sys }
    [run]{ var {tom} = new Animal }
    [run]{ var {rex} = new Dog }

    [run]{ tom.init ({Tom}, {3}) }
    [run]{ rex.init ({Rex}, {5}) }
    [run]{ tom.speak ({}) }
    [run]{ rex.speak ({}) }
    [run]{ rex.birthday ({}) }
    [run]{ rex.birthday ({}) }
    [run]{ sys.out ({rex.name}, {rex.age}) }
    [run]{ sys.out ({tom.name}, {tom.age}) }
}

[run]{ $main }
```

Output (the `$out` productions defined during execution):

```css
$out{Tom|...}
$out{Rex|woof}
$out{Rex|7}
$out{Tom|3}
```

`Dog` inherited `init` and `birthday` from `Animal`, overrode `speak`, and each instance kept its own `name` and `age`.

---

## 3. How to use it

### 3.1 Declaring object names: `#declare {name};`

Every name used as an object (`cm`, `sys`, `rex`, ...) must be declared **once, before any code that mentions it**:

```css
#declare {rex};
```

This defines `rex` as an alias of an internal name `_rex`, written in an escaped form. Because of the escape, a call such as `rex.speak ({})` written inside a method body is **not executed while the body is being defined**. It only runs when the method runs.

`this` is declared the same way by the runtime (`#declare {this};`).

### 3.2 The class maker

`ClassMaker` is the class that builds classes. Create one instance, conventionally called `cm`, before anything else:

```css
[run]{ var {cm} = new ClassMaker }
```

### 3.3 Defining a class: `$Name:class`

A class is a production called `$Name:class` whose body calls the class maker to declare its members:

| Call | Declares |
| :--- | :--- |
| `cm.addProperty ({p})` | a property `p`, readable as `obj.p` / `this.p` and writable with `obj.set_p ({v})` / `this.set_p ({v})` |
| `cm.addMethod ({m})` | an instance method `m`; its code is the production `$Name.m` |
| `cm.addStatic ({m})` | a static method `m` (no `this`); its code is `$Name.m` |
| `cm.extend ({Parent})` | inherit every property and method of `Parent`. Put it **first** in the class body |

```css
$Point:class {
    [run]{ cm.addProperty ({x}) }
    [run]{ cm.addProperty ({y}) }
    [run]{ cm.addMethod ({moveTo}) }
}
```

### 3.4 Writing methods: `$Name.method`

The code of method `m` of class `Name` is the production `$Name.m`. Arguments are available as `$arg1`, `$arg2`, ... in order:

```css
$Point.moveTo {
    [run]{ this.set_x ({$arg1}) }
    [run]{ this.set_y ({$arg2}) }
}
```

Each statement goes in its own `[run]{ ... }`.

### 3.5 Creating the class and its instances

Classes are materialized at runtime by the class maker, and instances are created with `new`:

```css
[run]{ cm.createClass ({Point}) }
[run]{ var {point} = new Point }
```

`#declare {point};` must appear earlier in the file.

### 3.6 Calling methods and passing arguments

```css
[run]{ point.moveTo ({3}, {4}) }        [comment] {two arguments}
[run]{ point.reset ({}) }               [comment] {no arguments: keep the empty ({})}
[run]{ point.moveTo ({other.x}, {7}) }  [comment] {arguments may be expressions}
```

Each argument goes inside braces, arguments are separated by `,`, and the list is wrapped in `( ... )`. A call with no arguments is still written `({})`.

### 3.7 Properties and `this`

Inside a method, `this` is the receiver:

```css
[run]{ this.set_age ({7}) }        [comment] {write}
[run]{ sys.add ({this.age}, {1}) } [comment] {read, used as an argument}
[run]{ this.birthday ({}) }        [comment] {call another method on the same object}
```

From outside, the same properties are read as `obj.prop`, for example `sys.out ({rex.name}, {rex.age})`.

### 3.8 Static helpers: the `Sys` class

Humo has no arithmetic, comparisons or I/O, so programs usually define a `Sys` class with static methods that perform **table lookups** and leave the result in the property `sys.result`:

```css
$Sys:class {
    [run]{ cm.addStatic ({next}) }
    [run]{ cm.addStatic ({add}) }
    [run]{ cm.addStatic ({rule}) }
    [run]{ cm.addStatic ({put}) }
    [run]{ cm.addStatic ({get}) }
    [run]{ cm.addStatic ({send}) }
    [run]{ cm.addStatic ({out}) }
}
$Sys.next { [run]{ <**>calc{<*>arg1 $arg2 [=]} }                  [run]{ <..>[_sys.]result {<*>calc} } }
$Sys.add  { [run]{ <**>calc{<*>arg1 [+] $arg2 [=]} }              [run]{ <..>[_sys.]result {<*>calc} } }
$Sys.rule { [run]{ <**>calc{<**>$arg1 $arg2 $arg3} }              [run]{ <*>calc } }
$Sys.put  { [run]{ <..>$arg1 $arg2 [.] {<*>arg3} } }
$Sys.get  { [run]{ <**>calc{<*>arg1 $arg2 [.]} }                  [run]{ <..>[_sys.]result {<*>calc} } }
$Sys.send { [run]{ <**>calc{<*>arg1 [.] $arg2 [(] <*>closeargs} } [run]{ <*>calc } }
$Sys.out  { [run]{ <**>out{<*>arg1} } }
```

| Call | Meaning | Uses the table |
| :--- | :--- | :--- |
| `sys.add ({a}, {b})` | `sys.result = a + b` | `3+4={7}` ... |
| `sys.next ({n}, {R})` | `sys.result = n + 1`. `D` also adds 1; `L` and `U` subtract 1 | `3R={4}`, `4L={3}` ... |
| `sys.put ({arr:}, {i}, {v})` | store `v` at `arr:i` (a dynamic variable) | |
| `sys.get ({arr:}, {i})` | `sys.result = arr:i` | |
| `sys.rule ({prefix:}, {v}, {})` | run the production `$prefix:v` **if it exists** | |
| `sys.send ({obj}, {msg})` | call `obj.msg ({})`, where `msg` is computed at runtime | |
| `sys.out ({v})` | output: defines the production `$out{v}` | |

The lookup tables (`a+b=`, `nR=`, `nL=`, `n.inc`, `n.dec`, ...) are part of the runtime section of `humo-sprites.humo`. Extend them if you need bigger numbers.

### 3.9 Conditionals and loops

There is no `if` or `while`. Both come from `sys.rule`, which builds a production name from a prefix and a value and runs it **only if such a production exists**. Otherwise the name is left as inert text.

```css
$Counter:class {
    [run]{ cm.addProperty ({n}) }
    [run]{ cm.addProperty ({going}) }
    [run]{ cm.addMethod ({countdown}) }
    [run]{ cm.addMethod ({tick}) }
}
$Counter.countdown {
    [run]{ this.set_n ({$arg1}) }
    [run]{ this.set_going ({yes}) }
    [run]{ this.tick ({}) }
}
$Counter.tick {
    [run]{ sys.out ({this.n}) }
    [run]{ sys.rule ({done:}, {this.n}, {}) }      [comment] {if n == 0: going = no}
    [run]{ sys.next ({this.n}, {L}) }
    [run]{ this.set_n ({sys.result}) }
    [run]{ sys.rule ({again:}, {this.going}, {}) } [comment] {while going == yes}
}
$done:0    { [run]{ this.set_going ({no}) } }
$again:yes { [run]{ this.tick ({}) } }
```

`counter.countdown ({3})` outputs `3`, `2`, `1`, `0`.

* **if**: define a rule only for the values you care about (`$done:0`). Any other value does nothing.
* **while**: the loop body ends by calling itself through a rule (`$again:yes`) that only exists while the condition holds.
* Rule bodies run in the context of the current object, so `this` works inside them.

### 3.10 Polymorphism and dynamic dispatch

Overriding works as shown with `Dog.speak`. `sys.send ({obj}, {msg})` goes one step further: it calls `obj.msg ({})` when **both the object and the method name are values** (arguments, properties, ...), not names written in the code.

In this example `Show.perform` receives a pet and a trick, and it does not know which class the pet belongs to or which method will run:

```css
#declare {felix};
#declare {rex};
#declare {show};

$Cat:class {
    [run]{ cm.addMethod ({talk}) }
    [run]{ cm.addMethod ({jump}) }
}
$Cat.talk { [run]{ sys.out ({meow}) } }
$Cat.jump { [run]{ sys.out ({cat-jumps}) } }

$Dog:class {
    [run]{ cm.addMethod ({talk}) }
    [run]{ cm.addMethod ({jump}) }
}
$Dog.talk { [run]{ sys.out ({woof}) } }
$Dog.jump { [run]{ sys.out ({dog-jumps}) } }

$Show:class {
    [run]{ cm.addProperty ({pet}) }
    [run]{ cm.addProperty ({trick}) }
    [run]{ cm.addMethod ({perform}) }
}
$Show.perform {
    [run]{ this.set_pet ({$arg1}) }
    [run]{ this.set_trick ({$arg2}) }
    [run]{ sys.send ({this.pet}, {this.trick}) }
}

$main {
    [run]{ var {cm} = new ClassMaker }
    [run]{ cm.createClass ({Sys}) }
    [run]{ cm.createClass ({Cat}) }
    [run]{ cm.createClass ({Dog}) }
    [run]{ cm.createClass ({Show}) }
    [run]{ var {sys} = new Sys }
    [run]{ var {felix} = new Cat }
    [run]{ var {rex} = new Dog }
    [run]{ var {show} = new Show }

    [comment] {static call: object and method written in the code}
    [run]{ felix.talk ({}) }                  [comment] {meow}

    [comment] {dynamic call: object and method passed as data}
    [run]{ show.perform ({felix}, {talk}) }   [comment] {meow}
    [run]{ show.perform ({rex}, {talk}) }     [comment] {woof}
    [run]{ show.perform ({rex}, {jump}) }     [comment] {dog-jumps}
    [run]{ show.perform ({felix}, {jump}) }   [comment] {cat-jumps}
}

[run]{ $main }
```

`Sys` here is the class from section 3.8, with at least `send` and `out`.

`World` in `humo-sprites.humo` uses this to call `draw` and `step` on every sprite of a list:

```css
$each:yes {
    [run]{ sys.get ({item:}, {this.idx}) }
    [run]{ sys.send ({sys.result}, {this.msg}) }
    [run]{ sys.next ({this.idx}, {R}) }
    [run]{ this.set_idx ({sys.result}) }
    [run]{ this.visit ({}) }
}
```

### 3.11 Collections, object variables and lambdas

The same pieces are enough for a small `Collection` class with a `forEach` that takes a block of code. This needs one optional addition to the runtime: an **object variable** called `elem`.

#### An object variable: `elem`

`elem.talk ({})` calls `talk` on whatever object `$elem` holds at that moment, just like assigning an instance to a variable in Java and calling a method on it. It works like `this`: for every method `m`, `addMethod` also creates a forwarder `_elem.m (` that reads `$elem` when the call is made. Add these lines to the runtime, next to the ones for `this`:

```css
[comment] {next to [selfdot]}
[_elem.] {_elem.}
[elemdot] {<**>elem [.]}

[comment] {inside addMethod, after the forwarder for _this.}
[create]<..>[_elem.] $arg1 ({
    <..>init-args{<...>[elemdot] $arg1}
    <..>end-args
}
```

Then declare it like any object name, `#declare {elem};`, and assign it with `<**>elem {$arg1}`.

#### The collection

```css
$Collection:class {
    [run]{ cm.addProperty ({size}) }
    [run]{ cm.addProperty ({idx}) }
    [run]{ cm.addProperty ({fn}) }
    [run]{ cm.addMethod ({init}) }
    [run]{ cm.addMethod ({add}) }
    [run]{ cm.addMethod ({forEach}) }
    [run]{ cm.addMethod ({visit}) }
    [run]{ cm.addMethod ({bind}) }
}
$Collection.init { [run]{ this.set_size ({0}) } }
$Collection.add {
    [run]{ sys.put ({slot:}, {this.size}, {$arg1}) }
    [run]{ sys.put ({has:}, {this.size}, {yes}) }
    [run]{ sys.next ({this.size}, {R}) }
    [run]{ this.set_size ({sys.result}) }
}
$Collection.forEach {
    [run]{ this.set_fn ({$arg1}) }
    [run]{ this.set_idx ({0}) }
    [run]{ this.visit ({}) }
}
$Collection.visit {
    [run]{ sys.get ({has:}, {this.idx}) }
    [run]{ sys.rule ({visit:}, {sys.result}, {}) }
}
$Collection.bind { [run]{ <**>elem {$arg1} } }
$visit:yes {
    [run]{ sys.get ({slot:}, {this.idx}) }
    [run]{ this.bind ({sys.result}) }
    [run]{ sys.rule ({lambda:}, {this.fn}, {}) }
    [run]{ sys.next ({this.idx}, {R}) }
    [run]{ this.set_idx ({sys.result}) }
    [run]{ this.visit ({}) }
}
```

`Sys` needs `next`, `rule`, `put`, `get` and `out` (section 3.8).

#### Lambdas

A lambda is a named production `$lambda:<name>`. `forEach` receives only its name and runs it for every element with `sys.rule ({lambda:}, {this.fn}, {})`, the same mechanism used for conditionals. Inside the lambda, `elem` is the current element:

```css
#declare {felix};
#declare {rex};
#declare {tom};
#declare {pets};
#declare {elem};

$lambda:speak { [run]{ elem.talk ({}) } }
$lambda:twice {
    [run]{ elem.talk ({}) }
    [run]{ elem.talk ({}) }
}

$main {
    [run]{ var {cm} = new ClassMaker }
    [run]{ cm.createClass ({Sys}) }
    [run]{ cm.createClass ({Cat}) }
    [run]{ cm.createClass ({Dog}) }
    [run]{ cm.createClass ({Collection}) }
    [run]{ var {sys} = new Sys }
    [run]{ var {felix} = new Cat }
    [run]{ var {rex} = new Dog }
    [run]{ var {tom} = new Cat }
    [run]{ var {pets} = new Collection }
    [run]{ pets.init ({}) }
    [run]{ pets.add ({felix}) }
    [run]{ pets.add ({rex}) }
    [run]{ pets.add ({tom}) }
    [run]{ pets.forEach ({speak}) }     [comment] {meow woof meow}
    [run]{ pets.forEach ({twice}) }     [comment] {meow meow woof woof meow meow}
}
[run]{ $main }
```

Limitations:

* **Lambdas have names and are defined at the top level**, not inline. Code passed directly as an argument, such as `pets.forEach ({ elem.talk ({}) })`, runs while the argument is being collected, not when `forEach` calls it.
* **`elem` is global.** A `forEach` nested inside a lambda overwrites the element of the outer loop.
* **`slot:` and `has:` are global**, so there is one collection per program. To have several, include the instance name in the key.
* **Avoid `item` and `each` as variable names**: they are prefixes of `item:` and `each:`, used by `World` in `humo-sprites.humo`.

---

## 4. How it works

All of this is built from three ideas.

### 4.1 Delayed expansion with escapes

The runtime defines a few productions that **peel one layer off each time they are expanded**:

```css
<**{<*}     [comment] {<**> becomes <*> ...}
<*>{$}      [comment] {... and <*> becomes $}
<..{<.}     [comment] {<..> becomes <.> ...}
<.>{}       [comment] {... and <.> becomes nothing}
```

Writing `<**>x` or `<..>x` instead of `$x` or `x` delays the expansion by one or two levels. Bodies of methods are expanded once when they are defined and once more each time they run. The runtime uses these escapes so that each piece of code fires at the right moment. For example, `#declare {rex};` makes `rex` expand to `<..>_rex`, which survives the definition of a method body and becomes `_rex` when the method runs.

### 4.2 Classes are code generators

`var {x} = new C` sets `$instance:name` to `x` and runs `$newC`. `cm.createClass ({C})` defines `$newC` so that it runs the class body `$C:class` with the class maker. Each `cm.addMethod ({m})` in that body generates, **for that particular instance**, the productions:

* `_x.m (`: starts an argument list for the call.
* `_x.m _`: pushes `x` as `self` and `C` as the current class, runs `$C.m`, and pops them again.

`cm.addProperty ({p})` generates `set_p` and the bindings that make `this.p` point to the storage of the current object (`_x.p`). `cm.extend ({P})` runs `$P:class` first, so the child gets every member of `P`. Members added afterwards replace inherited ones, which is how overriding works.

### 4.3 Argument passing: `(` `,` `)`

* `obj.m (` runs `init-args`. It pushes the state of any call that is still being built, resets the argument counter, remembers `obj.m` as the callee, and emits the name `$narg1`, so the following `{a}` becomes the definition `$narg1{a}`.
* `,` increments the counter and emits `$narg2`, so the next `{b}` becomes `$narg2{b}`, and so on, up to 6 arguments.
* `)` runs `closeargs`. It evaluates the pending arguments, copies them to `$arg1` ... `$arg6`, pops the state saved by `init-args`, and calls the callee (`_obj.m _`).

The arguments being collected (`$nargN`) are kept apart from the arguments of the method that is running (`$argN`). That is why a method can pass its own arguments on to another call, for example `sys.put ({slot:}, {this.size}, {$arg1})`. While that call collects its own arguments, `$arg1` still holds the value the current method received.

The state of a call under construction (callee, argument counter and pending arguments) is kept in a stack indexed by `$adep`, stored as `zc:<depth>.`, `zn:<depth>.` and `z1:<depth>.` ... `z6:<depth>.`. Calling a method while another call is still collecting its arguments therefore does not corrupt it.

### 4.4 `this` and the call stack

`$self`, `$curcls` and `$dep` (the call depth) are global variables. On entering a method, the runtime saves the previous values as `prev:<depth>.` and `prevc:<depth>.`, increments the depth with the `n.inc` table, and rebinds `this.p` for every property of the class. On leaving, it restores them with `n.dec`. Nested calls therefore see the right `this`.

---

## 5. Running a program

Use the **trie-based interpreter** ([Trie Based Interpreter](Trie-Based-Interpreter), branch `lsp`). The source must have all whitespace (spaces, tabs and line breaks) removed first:

```java
String src = Files.readString(Path.of("program.humo")).replaceAll("[ \\t\\r\\n]", "");
char[] buffer = new char[50_000_000];          // room for the program to grow
src.getChars(0, src.length(), buffer, 0);
int end = new TrieArrayInterpreter().parse(buffer, src.length());
String result = new String(buffer, src.length(), end - src.length());
// result contains every production defined during execution, e.g. $out{...}
```

Run it with a bounded JVM (for example `-Xmx1g -Xss16m`), so a runaway program cannot exhaust the machine's memory.

---

## 6. Pitfalls

* **Object names are prefix-matched.** Productions fire as soon as their name is recognized, so a short object name breaks others. For example, an object called `c` fires inside `cm.`, `calc`, `count`, and so on. Use distinctive names (`counter`, not `c`).
* **Declare before use.** A `#declare` must come before any code that mentions the name. The runtime itself must come first.
* **Empty argument lists** are written `({})`. Never omit the parentheses.
* **Methods return no value.** A call inside an argument, such as `box.show ({box.ping ({x})})`, does not pass the result of `ping`, and it breaks the call. Call first and pass the result in a second step: `box.ping ({x})`, then `box.show ({sys.result})`.
* **Loops are recursion.** Every iteration adds call depth, and the depth is tracked with the `n.inc` table, which goes up to 200. Extend the tables for longer loops. The `nR=` table, which goes up to 100, also limits counters built with `sys.next`.
* **Numbers are table lookups.** `sys.add` only knows the sums listed in the `a+b=` table.

---

## 7. Full example

[`humo/tests/t2/humo-sprites.humo`](https://github.com/fpetrola/humo/blob/master/humo/tests/t2/humo-sprites.humo) puts everything together:

* `Sys`: static primitives
* `Pen`: draws points relative to an origin
* `Sprite`: base class with position, direction and color, plus `init`, `step` and `prepare`
* `Square`, `Triangle`, `Cross`: subclasses of `Sprite`, each with its own `draw`
* `World`: a list of sprites with `add`, `forEach` (dynamic dispatch), `tick` and `run` (loop until frame 40)
* bouncing implemented with `sys.rule ({edge:}, ...)` and four rules `$edge:33R`, `$edge:0L`, `$edge:19D` and `$edge:0U`

Each frame is emitted as `$fr{n}` followed by one `$px{x|y|color}` per pixel. The GIF at the top of this page was rendered from that output.
