# Language Syntax

Mysz code uses explicit statement structuring. Lines containing inline statements or assignments must end with a semicolon, including block statements like if, while and functions.

## Variables & Value assignment

Variables are declared using the `var` keyword. Type annotation is optional as inferred from the right-hand value expression.

```mysz
var message = "Hello, world!!!";
var counter: int = 0;
var flag = true;

counter = counter + 1;
```

## Comments
Mysz supports both single-line and multi-line comments. Comments are stripped during lexing and have no effect on program behavior.
### Single-line
Single-line comments start with `//` and run to the end of the line.
```mysz
// this is a comment!
var x = 5; // trailing comments are also fine
```
### Multi-line
Multi-line comments open with `//'` and close with `'//`. Everything between the delimiters is ignored, including newlines.
```mysz
//'
This is a
multi-line comment
'//
```
Multi-line comments do not nest — the comment ends at the first `'//` encountered.

## Functions & Linkage Visibility

Functions are defined with the `fn` keyword. To expose an entry point to the system linker or share it across modules, append the `pub` modifier keyword right after `fn`.

### private function

```mysz
fn square(n: int): int {
    return n * n;
};
```

### public function

```
use std::cout;
use std::io;

fn pub main(): int {
    var message = "Hello, world!"; 
    print(stdout(), message);
    return 0;
};
```

## Control flow

### If / Else

If / Else requires parentheses around the condition expression:

```mysz
if (flag == true) {
    println(stdout(), "Condition is true");
} else {
    println(stdout(), "Condition is false");
};
```

### For loops

for loops also have parentheses around the (init; condition; step) statements and expression.

They follow this structure:
```pseudo-code
for (initial; condition; step) {
    ... body ...
};
```

E.G.

``` mysz
for (var i = 0; i < 10; i = i + 1) {
    println(stdout(), i);
};
```

### While loops

While loops execute a block repeatedly as long as the wrapped boolean expression evaluates to `true`. They also require parentheses around the condition expression:

```mysz
while (flag) {
    flag = !flag;
};
```

## Module system

Mysz code structures separate logic bits using @ module detection via the use keyword. Namespaces are written using path sequences separated by double colons (::).

```mysz
use std::io;
use std::string;
```

When the compiler hits a use statement during the flattening pass, it looks up the corresponding @ and finds the relevant module, parses it, and directly flattens its components into the global AST scope.

## External symbols (extern)

### External functions (extern fn)

To bridge compilation to external modules like the underlying C runtime, Mysz provides the `extern fn` declaration. These define the function name and type signature so the compiler can validate calls safely without needing a function body block.

```mysz
extern fn print_str(a: str, newline: bool);
extern fn print_int(n: int, newline: bool);
extern fn print_char(c: char, newline: bool);
```

### External constants (extern const)

To bridge compilation even better, Mysz provides the `extern const` declaration. These define external symbols that will past the lifetime of myszc, such as linking.

```mysz
extern const MY_VALUE: int;
```

Then in another language:

```C
#include <stdint.h>
const int64_t MY_VALUE = 20;
```

## Generics
Mysz supports generic structs and generic functions using angle-bracket type parameters (`<T>`), similar to type parameters in other statically-typed languages. A single type parameter is supported per declaration.

### Generic structs
```mysz
struct Box<T> {
    length: int,
    capacity: int,
    elementSize: int,
    data: ptr<T>,
};
```
A generic struct is instantiated by supplying a concrete type in place of `T` when declaring a variable:
```mysz
var x: Box<char> = Box::<char> {length: 0, capacity: 0, elementSize: 0, data: &data};
var nums: Box<int>;
```

### Generic functions
Functions can declare a type parameter the same way, and use it anywhere a type is expected in their signature or body:
```mysz
fn pub Box_init<T>(b: ptr<Box<T>>) {
    box_init::<T>(b, sizeof(T));
};
```

### Calling a generic function: Type or symbol
When instantiating any symbol with a generic, be it a function, struct, or extern, you can either pass a static type:
```mysz
Box_init::<int>(&x);
```

or you may pass a symbol (a defined variable or generic parameter in the current scope):
```mysz
Box_init::<x>(&x);
Box_push::<T>(&x, &1);
```

### Generic extern functions
`extern fn` declarations can also be generic, letting a single external/runtime symbol be called with different concrete types. As with any generic function, the type argument must be given explicitly at the call site:
```mysz
extern fn box_init<T>(b: ptr<Box<T>>, elementSize: int);
extern fn box_push<T>(b: ptr<Box<T>>, element: ptr<T>);
extern fn box_destroy<T>(b: ptr<Box<T>>);
```

## `sizeof`
`sizeof(T)` returns the byte size of a type as an `int`:
```mysz
box_init::<T>(b, sizeof(T));
```

## Constants

Constants are variables defined in the global scope outside of functions, they don't appear in the compiled .o file but instead are immediately swapped with their values during compilation.

```mysz
const x: uint = 20;
use std::io;

fn pub main(): int {
    uint_print(x);
    return 0;
};
```

after compilation, it's effectively:
```mysz
use std::io;

fn pub main(): int {
    uint_print(20);
    return 0;
};
```


## Type Casting

There are 3 types of type casting currently available:

### Bit Cast

Nothing about the value actually changes, just the type

supported bit casts:

ptr<T> <-> ptr<T>

ptr<char> <-> str

char <-> u8

### Extend

Increases how much bytes is used to store the value

supported extends:

I8 | U8 -> Int | UInt

float -> double

### Truncate

Truncates how much bytes is used to store the value, by just ignoring the high bits.

supported truncates:

Int | UInt -> I8 | U8

double -> float

### ftoi / itof

ftoi / itof stands for Float TO Int / Int TO Float, this converts integers to decimals and back.

Supported FTOIs:

double | float -> uint | int

Supported ITOFs:

uint | int -> double | float