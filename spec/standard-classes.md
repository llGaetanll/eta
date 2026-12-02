# Standard classes

## Operators

Each operator has a class of its own, named after its member:

| operator | class | member |
| --- | --- | --- |
| `+` | `Add` | `add` |
| `-` | `Sub` | `sub` |
| `*` | `Mul` | `mul` |
| `/` | `Div` | `div` |
| `%` | `Rem` | `rem` |
| prefix `-` | `Neg` | `neg` |
| `!` | `Not` | `not` |
| `<<` | `Shl` | `shl` |
| `>>` | `Shr` | `shr` |
| `&` | `Band` | `band` |
| `^` | `Bxor` | `bxor` |
| `\|` | `Bor` | `bor` |

```eta
class Add for a with
    add : a -> a -> a
```

## Comparison

Comparison follows IEEE for floats, so it comes in two levels, as in Rust: a
partial one that every comparable type has, and a total one that promises
more.

```eta
data Ordering = Less
              | Equal
              | More

class PartialEq for a with
    eq : a -> a -> Bool

    ne : a -> a -> Bool
    ne x y = !(eq x y)

class Eq for a where a : PartialEq

class PartialOrd for a where a : PartialEq with
    partial_cmp : a -> a -> Option Ordering

    lt : a -> a -> Bool
    lt x y = ...

    le : a -> a -> Bool
    le x y = ...

    gt : a -> a -> Bool
    gt x y = ...

    ge : a -> a -> Bool
    ge x y = ...

class Ord for a where a : Eq + PartialOrd with
    cmp : a -> a -> Ordering
```

`==` and `!=` call `PartialEq`, and `<`, `<=`, `>`, `>=` call `PartialOrd`.
`Eq` has no members, so it has no `with`: it promises that `eq x x` is
always true. `Ord` promises that `partial_cmp` always has an answer, and gives
it as `cmp`, so code that needs one, like sorting, never has a `None` to
handle.

Integers implement all four. Floats implement only `PartialEq` and
`PartialOrd`, with IEEE's answers:

```eta
nan = 0.0f32 / 0.0

a = nan == nan       // Bool::False
b = nan < 1.0        // Bool::False
c = nan >= 1.0       // Bool::False
d = partial_cmp nan 1.0 // Option::None
```

## Literals

An integer literal needs `IntLiteral`, and a float literal `FloatLiteral`.
Only the number types implement them, since the compiler checks that each
literal fits its type exactly. Every number type implements `IntLiteral`,
and the floats implement `FloatLiteral`.

```eta
three = 3     // three : a where a : IntLiteral
half  = 0.5   // half : a where a : FloatLiteral
```

## Deriving

The compiler writes defaults for the members of `PartialEq`, `PartialOrd` and
`Ord`, worked out from the type. An `impl` with no `with` takes every default,
so it derives the class:

```eta
data Point = _ F64 F64

impl PartialEq for Point  // eq compares the fields in order
impl PartialOrd for Point // the first field that differs decides
```

An enum compares its variants in the order they are declared, then the
fields within a variant, so `Bool::False < Bool::True` and
`Ordering::Less < Ordering::More`.

A generic type writes its constraints out. They are not inferred:

```eta
impl PartialEq for Option a where a : PartialEq
impl PartialEq for Option a // refused: a field has type a, which needs PartialEq
```

Every field must implement the class, or the `impl` is refused. A member
written in the `impl` replaces the generated one, as with any default.
