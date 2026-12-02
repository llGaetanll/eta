# Classes: pitfalls

## Classes over several types

A class over one type describes a property: "`a` can be added". A class over
two types describes a relationship: "`b` can be made from `a`". Every pitfall
below shows up at that jump from one type to two. Going from two to three adds
nothing new.

The syntax here is the one under discussion, not settled:

```eta
class From a for b with
    from : a -> b

class Size for a with
    size : a -> U64
```

### Which type is the implementing one

Without `for`, a constraint on a class over two types doesn't say which side is
which:

```eta
class Convert a b with
    convert : a -> b

f : a -> I32 where a : Convert I32 // a to I32, or I32 to a?
```

With `for`, the implementing type is always the one on the left of `:`, and the
class's other types come before `for`:

```eta
f : a -> I32 where I32 : From a
```

### Concrete types on the left

With one type, the left of `:` was always a type variable. With two, it may be a
concrete type, because the variable can sit among the class's arguments:

```eta
widen : a -> I32 where I32 : From a
```

### Applied class arguments need parentheses

Class arguments are types, so an applied one needs parentheses, or `+` and
application get mixed up:

```eta
f : t -> I32 where t : From (Option U8) + Add
```

### The result type isn't fixed by the arguments

With one type, a member's type always mentions the class's type, so using it
fixes the type. With two, it may not:

```eta
y = from x // nothing says what y is
```

That's fine when the function stays generic, or when the use fixes the type:

```eta
f x = from x // f : a -> b where b : From a, each caller picks b

total : I64 -> I32 -> I64
total a b = a + from b // + fixes the target: I64
```

### A type that appears only in constraints

```eta
g x = size (from x) // g : a -> U64 where b : From a + Size
```

`b` isn't in `a -> U64`, so no call to `g` can ever fix it. Converting to `I32`
or to `I64` could give different sizes. The checker refuses `g`. The fix is
to name the type, or to give the middle value a definition with a signature:

```eta
g x = size (I32::from x)

to_i32 : a -> I32 where I32 : From a
to_i32 x = from x

g x = size (to_i32 x)
```

Literals hit the same rule with a single-type class: `size 3` is refused,
because nothing picks the type of `3`. A suffix fixes it: `size 3u8`.

### Members reached through a type look like field paths

`I32::from x` reaches a member through the implementing type. Visibility lists
use `::` for fields:

```eta
data Config = _ from : U8

impl From U8 for Config with
    from x = ...

ext Config::from // the field
y = Config::from 3u8 // the member
```

This is not a collision: in an expression `Config::from` is always the member,
since fields are read with `c.from`. In a list it is always the field, since
members are never listed. It would become one if expressions could reach a
field through its type.

### A type that is determined by another

```eta
class Container e for c with
    get : c -> U64 -> Option e

data Bag = _ I32 I32 I32

impl Container I32 for Bag with
    get b i = ...

first b = get b 0 // Option I32? Nothing forbids impl Container I64 for Bag
```

A `Bag` only ever holds `I32`, but a class over two types allows one `impl`
per pair, so the element type stays ambiguous. The class has to say that `c`
determines `e`. Rust and GHC do it with associated types:

```eta
class Container for c with
    type Item
    get : c -> U64 -> Option Item

impl Container for Bag with
    type Item = I32
    get b i = ...
```

Field constraints already work this way: `t` determines the type of `t.a`.

For containers that hold any element type, Haskell's answer is classes over
type constructors (higher kinds), which don't need a second type at all. They
can't describe `Bag`, which has no element type parameter:

```eta
class Container for f with // f has kind * -> *
    get : f a -> U64 -> Option a

impl Container for Vector with
    get v i = ...
```

### Who may write an impl

With one type, an `impl` lives with the class or with the type. With two, a
package may own a type that is only one of the class's arguments:

```eta
// in the package that defines Celsius
impl From Celsius for F32 with ...   // F32 and From are both foreign
```

Allowing every package that owns any of the types is unsound when type variables
are involved:

```eta
// package x defines A
impl Convert A b for T with ...

// package y defines B
impl Convert a B for T with ...
```

Both cover `Convert A B for T`, and neither package sees the other, so nothing
catches the overlap.

### Overlap needs unification across all types

Whether two `impl`s overlap depends on every type at once:

```eta
impl From a for a with ...        // every type from itself
impl From I8 for I32 with ...     // no overlap: I8 isn't I32
impl From a for Option a with ... // no overlap: a can't equal Option a
impl From I32 for I32 with ...    // overlaps the first
```

### Blanket impls

An `impl` whose implementing type is a bare variable covers every type:

```eta
class Into b for a with
    into : a -> b

impl Into b for a where b : From a with
    into x = from x
```

With no overlap and no specialization, nobody can ever write another
`impl Into`. That's what Rust intends for `Into`, but it means the orphan rule
has to say who may write a blanket impl, at least the package that defines the
class.

## Higher kinds

A class can range over a type that still needs an argument, like `Option`
alone. `Option` has kind `* -> *`: give it a type, get a type.

```eta
class Map for f with
    map : (a -> b) -> f a -> f b

impl Map for Option with
    map g o = ...
```

### Only the last parameter can be left off

`Result` takes two types, so its kind is `* -> * -> *`. To get something of
kind `* -> *`, apply it to its first parameter:

```eta
data Result e a = Error e
                | Ok    a

impl Map for Result e with // maps over the a
    map g r = ...
```

There is no way to write "`Result` with its first parameter missing", so a
`Map` over the `e` can't be written. It would need a lambda over types,
something like `fn e -> Result e a`, which breaks inference. The workaround is
a type with the parameters swapped:

```eta
data Failure a e = _ (Result e a)

impl Map for Failure a with // maps over the e
    map g f = ...
```

### Aliases must be fully applied

The checker solves `f x = Option I32` by matching the two sides piece by
piece: `f` is `Option` and `x` is `I32`. That only works because there is
exactly one way to split `Option I32` that way.

An alias used without its argument breaks this:

```eta
data Pair a b = _ a b
type Twice a  = Pair a a

impl Map for Pair a with ... // maps over the second
impl Map for Twice with ...  // maps over both
```

Now `f I32 = Pair I32 I32` has two answers: `f` is `Pair I32`, or `f` is
`Twice`. They pick different `impl`s, and `map` does different things. So an
alias is always used with all its arguments, and the checker replaces it with
what it stands for before anything else.
