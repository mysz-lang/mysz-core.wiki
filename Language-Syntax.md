# Language Specification & Syntax

Mysz code uses explicit statement structuring. Lines containing inline statements or assignments must end with a semicolon, including block statements like if, while and functions.

## Variables & Value assignment

Variables are declared using the `var` keyword. Type annotation is optional as inferred from the right-hand value expression.

```mysz
var message = "Hello, world!!!";
var counter: int = 0;
var flag = true;

counter = counter + 1;
```

## Functions & Linkage Visibility

Functions are defined with the `fn` keyword. To expose an entry point to the system linker or share it across modules, append the `pub` modifier keyword right after `fn`.

### private function

```mysz
fn square(n: int): int {
    return n * n;
}
```

### public function

```
use std::io;

fn pub main(): int {
    var message = "Hello, world!";
    var len: int = 13;
    
    for (var i = 0; i < len; i = i + 1) {
        print_char(x[i], false);
    };
    print_char('\n', false);
    return 0;
};
```

## Control flow

### If / Else

If / Else requires parentheses around the condition expression:

```mysz
if (flag == true) {
    print_str("Condition is true", true);
} else {
    print_str("Condition is false", true);
};
```

### For loops

for loops also have parentheses around the init; condition; and step statements and expression.

They follow this structure:
```pseudo-code mysz
for (initial; condition; step) {
    ... body ...
}
```

E.G.

``` mysz
for (var i = 0; i < 10; i = i + 1) {
    print_int(i, true);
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

Mysz code structures separate logic packages using file-level tracking injections via the use keyword. Namespaces are written using path sequences separated by double colons (::).

```mysz
use stdlib::io;
use stdlib::string;
```

When the compiler hits a use statement during the flattening pass, it looks up the corresponding file (stdlib/io.mysz ; stdlib/string.mysz), parses its syntax trees, and directly injects its components into the global AST scope.

## External functions (extern)

To bridge compilation to external modules like the underlying C runtime, Mysz provides the `extern fn` header block declaration. These define the function name and type signature so the compiler can validate calls safely without needing a function body block.

```mysz
extern fn print_str(a: str, newline: bool);
extern fn print_int(n: int, newline: bool);
extern fn print_char(c: char, newline: bool);
```