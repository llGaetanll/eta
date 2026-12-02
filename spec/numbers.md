# Numbers

Signed integers, unsigned integers, and floats, each with its width in bits:

```
I8  I16  I32  I64  I128
U8  U16  U32  U64  U128
F32 F64
```

A literal takes whichever of these its use asks for. When nothing asks, an
integer literal is an `I32` and a float literal is an `F32`. An integer
literal may be a float, so `scale 2 x` works on an `F32`, but a float literal
is never an integer. A literal its type cannot hold exactly is refused when
the program is compiled:

```eta
small : U8
small = 300 // refused

big : F32
big = 16777217 // refused: the nearest F32 is 16777216
```

An integer operation that overflows wraps around, in every build. An integer
divided by zero is 0. Each has a checked variant that returns an `Option`
instead, `None` where the plain one would have wrapped or given 0:

```eta
a = 7 / 0           // 0
b = checked_div 7 0 // Option::None
```

Floats follow IEEE 754: dividing by zero gives an infinity or NaN.
