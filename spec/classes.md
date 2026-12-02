# Classes

A class names operations a type may support. `with` opens its members, which
are signatures, laid out as a block.

```eta
class Add a with
    add : a -> a -> a
    sub : a -> a -> a
```

`impl` gives a type's members, as equations, each with an optional signature
above it, checked like any other.

```eta
impl Add I32 with
    add x y = ...
    sub x y = ...
```

A class takes one type, and `a : Add` says that `a` implements it, and
`a : Add + Mul` that it implements both. A constraint is written after a type,
following `where`, and is inferred when there is no signature:

```eta
double : a -> a where a : Add
double x = add x x

twice x = add x x // inferred: a -> a where a : Add
```

Several constraints follow one another. A constraint names classes, which
take no arguments of their own, so nothing in it needs parentheses: a name
followed by `:` always starts the next one.

```eta
scale : a -> b -> a where a : Add + Mul b : Show
```

An `impl` can depend on constraints of its own, written before `with`:

```eta
impl Show (Option a) where a : Show with
    show o = ...
```

A member may have a default, an equation in the class below its signature.
An `impl` that leaves the member out gets the default, and one that gives it
wins.

```eta
class Add a with
    add : a -> a -> a
    neg : a -> a
    sub : a -> a -> a
    sub x y = add x (neg y)
```

A class may require others, written as a constraint on the class itself. Here
`Num` is a subclass of `Add` and `Mul`, its superclasses: every type that
implements `Num` must implement both, and a constraint `a : Num` lets a body
use their members too.

```eta
class Num a where a : Add + Mul with
    abs : a -> a
```

A class may have several superclasses, and be a superclass of several
classes. What it inherits is only the requirement, never an equation, so two
paths to the same superclass reach the same `impl`. A class may not require
itself, directly or through others.

A type has at most one `impl` of a class in the whole program, so a member
called on it has one answer. To keep that true without looking at the whole
program, an `impl` lives in the package that defines its class or the
package that defines its type. A type here is named by its outermost name, so
`impl Show (Option Point)` belongs with `Show` or with `Option`, not with
`Point`.

```eta
// in a package that defines neither Show nor Option
impl Show (Option a) where a : Show with // refused
    show o = ...
```

Two `impl`s of one class may not overlap, even in the same package: with
`impl Show (Option a)`, an `impl Show (Option I32)` is refused, since both
would answer for `Option I32`.

A call to a member is resolved when the program is compiled, and code that
uses one is compiled once for each type it is used at, so a member costs no
more than an ordinary function.
