# Numbers

Signed integers, unsigned integers, and floats, each with its width in bits:

```
I8  I16  I32  I64  I128
U8  U16  U32  U64  U128
F32 F64
```

A literal takes whichever of these its use asks for. An integer literal may be
a float, so `scale 2 x` works on an `F32`, but a float literal is never an
integer. Nothing is picked by default: a definition with only literals in it
is generic, and each use picks the type.

```eta
three = 3        // any number type
half  = three / 2 // the same
```

A literal that nothing asks a type of is refused, like any other ambiguous
type. A suffix names the type, as in Rust:

```eta
b = 3 < 4    // refused: 3 and 4 could be any number type
b = 3u8 < 4  // fine
c = 1.5f64
d = 0x5u8
```

## Writing literals

```eta
a = 1_000_000
b = 0xff_FF     // hex, in either case
c = 0b1010_0101 // binary
d = 0o17        // octal
e = 1.5e-3      // a float
f = 1_000u32    // the suffix follows the digits
```

`_` may separate digits anywhere after the first. A float literal has a digit
on both sides of its `.`, so `1.` and `.5` are refused, and a `.` after a
digit always belongs to the number. `e` is an exponent only in a decimal
literal, so `0x1e5` is a hex integer. A hex literal has no float suffix:
`0x5f32` is the hex number `5f32`.

## Literals that don't fit

An integer literal its type cannot hold exactly is refused when the program
is compiled, at each use of a generic definition too:

```eta
small : U8
small = 300 // refused

big : F32
big = 16777217 // refused: the nearest F32 is 16777216

many = 300

few : U8
few = many // refused: many is 300, and here it is a U8
```

A float literal rounds to the nearest float, since most decimals have no
exact binary form. It is refused only when it lies beyond the type's range:

```eta
tenth : F32
tenth = 0.1 // the nearest F32 to 0.1

huge : F32
huge = 1e40 // refused: F32 reaches about 3.4e38
```

`-` applied directly to a literal is checked as one negative literal, so the
lowest value of each type can be written:

```eta
low : I8
low = -128 // fine, although 128 alone would not fit

nudge : U8
nudge = -1 // refused
```

This changes only the check, not the parse: `f -1` is still a subtraction.

## Arithmetic

An integer operation that overflows wraps around, in every build. An integer
divided by zero is 0. Each has a checked variant that returns an `Option`
instead, `None` where the plain one would have wrapped or given 0:

```eta
a = 7 / 0           // 0
b = checked_div 7 0 // Option::None
```

Floats follow IEEE 754: dividing by zero gives an infinity or NaN.

## Conversions

A number never changes type on its own. A conversion is a member of one of
five classes, called through the target type:

```eta
class Widen a for b with // only where nothing can be lost
    widen : a -> b

class Wrap a for b with  // integer to integer: keep the low bits
    wrap : a -> b

class Clamp a for b with // the nearest value the target can hold
    clamp : a -> b

class Round a for b with // to a float: the nearest float
    round : a -> b

class Exact a for b with // None unless the value fits exactly
    exact : a -> Option b

x = I64::widen n
y = U8::wrap 300i32           // 44
z = U8::clamp 300i32          // 255
w = U8::exact 300i32          // Option::None
v = F32::round 16777217i32    // 16777216
```

A literal given straight to a conversion needs a suffix. Only the target is
named, so nothing picks the literal's type, and `U8::wrap 300` is refused as
ambiguous.

`Widen` covers only the pairs that lose nothing:

- an integer to a wider one of the same sign, `I8` to `I32`
- an unsigned integer to a wider signed one, `U8` to `I16`
- an integer of up to 16 bits to `F32`, of up to 32 bits to `F64`
- `F32` to `F64`

The others cover every pair they make sense for, lossless ones too, so
generic code can use one class for all types:

- `Wrap`: integer to integer
- `Clamp`: integer to integer, and float to integer
- `Round`: integer to float, and float to float
- `Exact`: every pair

`Clamp` from a float sends infinities to the target's lowest and highest
values, and NaN to 0:

```eta
a = I32::clamp (0.0f32 / 0.0) // 0
b = U8::exact (0.0f32 / 0.0)  // Option::None
```
