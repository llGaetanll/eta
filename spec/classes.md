# Classes

A class names operations a type may support. The implementing type follows
`for`, and `with` opens the members, which are signatures, laid out as a
block.

```eta
class Add for a with
    add : a -> a -> a
```

`impl` gives a type's members, as equations, each with an optional signature
above it, checked like any other.

```eta
impl Add for I32 with
    add x y = ...
```

A class may relate several types. The others come before `for`:

```eta
class From a for b with
    from : a -> b

impl From I8 for I32 with
    from x = ...
```

## Constraints

`a : Add` says that `a` implements `Add`, and `a : Add + Mul` that it
implements both. A constraint is written after a type, following `where`, and
is inferred when there is no signature:

```eta
double : a -> a where a : Add
double x = add x x

twice x = add x x // inferred: a -> a where a : Add
```

The implementing type is on the left, and may be a concrete type when a
variable is among the class's other types:

```eta
widen : a -> I32 where I32 : From a
widen x = from x
```

Several constraints follow one another, and a name followed by `:` starts the
next one. An applied type given to a class is in parentheses:

```eta
f : t -> u -> I32 where t : From (Option U8) + Add u : Mul
```

An `impl` can depend on constraints of its own, written before `with`. The
type after `for` needs no parentheses:

```eta
impl Size for Option a where a : Size with
    size o = ...
```

## Members through a type

A member can be reached through the implementing type, which picks the
`impl`:

```eta
y = I32::from x
```

## Ambiguity

Every type variable in a definition's type must appear in the type itself, or
be determined by one that does, through an associated type or a field
constraint. Otherwise the definition is refused, since nothing could ever
pick that type:

```eta
class Size for a with
    size : a -> U64

f x = from x             // f : a -> b where b : From a, fine
g x = size (from x)      // refused: the middle type is nowhere in a -> U64
g x = size (I32::from x) // fine
```

The fixes are `T::member`, or a definition with a signature for the middle
value. There is no annotation on an expression.

```eta
to_i32 : a -> I32 where I32 : From a
to_i32 x = from x

g x = size (to_i32 x)
```

## Defaults

A member may have a default, an equation in the class below its signature.
An `impl` that leaves the member out gets the default, and one that gives it
wins. An `impl` that takes every default has no `with`:

```eta
impl PartialEq for Point
```

The standard classes use this for deriving: the compiler writes their
defaults from the type's fields.

```eta
class PartialEq for a with
    eq : a -> a -> Bool

    ne : a -> a -> Bool
    ne x y = !(eq x y)
```

## Superclasses

A class may require others, written as a constraint on the class itself. Here
`Num` is a subclass of `Add` and `Mul`, its superclasses: every type that
implements `Num` must implement both, and a constraint `a : Num` lets a body
use their members too.

```eta
class Num for a where a : Add + Mul with
    abs : a -> a
```

A class may have several superclasses, and be a superclass of several
classes. What it inherits is only the requirement, never an equation, so two
paths to the same superclass reach the same `impl`. A class may not require
itself, directly or through others.

## Associated types

A class may declare a type that each `impl` fixes. It is determined by the
implementing type, so there is one `impl` per type, and the checker finds it:

```eta
class Container for c with
    type Item

    get : c -> U64 -> Option Item

data Bag = _ I32 I32 I32

impl Container for Bag with
    type Item = I32
    get b i = ...

first b = get b 0 // on a Bag, an Option I32
```

Outside the class, it is named through the type, and can be constrained:

```eta
total : c -> c::Item where c : Container c::Item : Add
```

The class may constrain it too. Every `impl` must then pick a type that meets
the constraint, and `c : Container` implies it, so users don't repeat it:

```eta
class Container for c with
    type Item : Add

    get : c -> U64 -> Option Item
```

## Higher kinds

A class may range over a type that still needs arguments. `Option` alone takes
a type and gives a type, and `f a` in the class says `f` is used that way. The
checker infers this.

```eta
class Map for f with
    map : (a -> b) -> f a -> f b

impl Map for Option with
    map g o = match o with
        Option::Some x -> Option::Some (g x)
        Option::None   -> Option::None
```

Only the last parameters can be left out. With `data Result e a`,
`impl Map for Result e` maps over the `a`, and there is no way to map over
the `e` instead.

An alias is always given all its arguments, so it never stands in for `f`.

## Coherence

A type has at most one `impl` of a class in the whole program, so a member
called on it has one answer. To keep that true without looking at the whole
program, an `impl` lives in a package that defines:

1. the class, or
2. the outermost name of the `for` type, or
3. the outermost name of one of the class's other types, if the `impl` has
   no type variables.

```eta
// in the package that defines Celsius
impl From Celsius for F32 with ...     // fine, by 3
impl From Celsius for Option a with ... // refused: it has a variable
impl From (Option Celsius) for F32 with ... // refused: the outermost name is Option
```

An `impl` whose `for` type is a variable covers every type, so only the
class's package may write it:

```eta
class Into b for a with
    into : a -> b

impl Into b for a where b : From a with
    into x = from x
```

Two `impl`s of one class may not overlap, even in the same package:

```eta
impl From a for a with ...        // every type from itself
impl From I8 for I32 with ...     // fine: I8 isn't I32
impl From a for Option a with ... // fine: a can't be Option a
impl From I32 for I32 with ...    // refused: the first covers it
```

## Cost

A call to a member is resolved when the program is compiled, and code that
uses one is compiled once for each type it is used at, so a member costs no
more than an ordinary function.
