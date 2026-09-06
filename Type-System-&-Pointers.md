# The type system & pointers

mysz relies on strict static type resolution to guarantee type-safe execution and zero overhead. The compiler calculates and validates all data sizes and memory layouts before code generation begins.

## Primitive Types

Primitive types represent single scalar values that map directly to native machine registers.

1. `int`: A 64-bit signed integer.
2. `uint`: A 64-bit unsigned integer.
3. `i8`: A 8-bit signed integer.
4. `u8`: A 8-bit unsigned integer.
5. `bool`: A boolean.
6. `char`: A single character byte.
7. `str`: A raw, immutable string literal reference pointing to read-only data.
8. `void`: An empty type used specifically to indicate that a function has no return value.
9. `nil`: An empty type used to specify that a value is empty.
10. `double`: A double-precision floating point (f64).
11. `float`: A floating point (f32).

## Floating point types

### Doubles

you can make a double literal by adding the `d` onto a float literal:

0.3d -> double literal of 0.3

### Floats

you can make a float literal by having to integer values between a period:

0.3 -> float literal of 0.3

## Fixed-Size Arrays ([T; N])

Arrays in Mysz store a contiguous layout of elements directly inside the active stack frame. They are declared with a syntax that specifies the element type and a constant integer size.

### Syntax & Allocation

```mysz
var someArr: [int; 4] = [10, 20, 30, 40];
```

### Accessing Elements

Array elements can be indexed from their respective array beginning at 0:

```mysz
var value = someArr[2];
someArr[0] = 99;
```

## Raw Pointers (ptr<T>)

Mysz supports raw typed pointers using the `ptr<T>` syntax, where T is the primitive (or, pointer and, array) type for the pointer.

### Referencing (&)

The unary `&` is used to get the memory address of something

```mysz
var base: int = 42;
var address: ptr<int> = &base;
```

### Dereferencing (^)

To read or rewrite the data residing at a pointer's target address, prepend the dereference operator ^.

```mysz
^address = 100;
print_int(base, true);
```

### Indexing

You can index pointers to get the value after or before the pointer:

```mysz
use std::string;

fn pub main(): int {
    var examplestr = "Hello, world!";
    var examplestring: ptr<char> = String(examplestr);
    examplestring[13] = '?';
    var len: int = String_len(examplestring);
    for (var i = 0; i < len; i = i + 1) {
        print_char(examplestring[i], false);
    };
    return 0;
}
```
```
> ./program
Hello, world?
```

## Structs

Structs in Mysz are C-compliant structs that act as usertypes:

### Syntax for decleration

```mysz
struct MyStruct {
    val_one: int,
    val_two: str,
    val_three: ptr<ptr<[int; 3]>>,
};
```

### Syntax for assignment

```mysz
var x: [int; 3] = [1,2,3];
var y: ptr<[int;3]> = &x;
var z: ptr<ptr<[int;3]>> = &y;

var value: MyStruct = MyStruct { val_one: x[0], val_two: "Hello, world!", val_three: z };
```

### Dot access

You can access fields within structs using dot access syntax:

```mysz
fn main(): int {
    var a = value.val_one;
    return 0;
};
```