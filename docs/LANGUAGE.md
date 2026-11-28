# The eta language

eta is designed a step at a time. This file holds only what has been decided,
each part shown by example. What is not here is not decided yet.

## Principles

**Maximal type inference.** A program should need as few types written down
as possible. A feature that would force an annotation the checker could
otherwise do without needs a strong reason to exist.

**No panics.** A program that type-checks does not stop on its own: nothing
in the language aborts it. Where another language would panic, eta gives an
answer that is defined, or a variant that returns an `Option`.

**Whitespace matters as little as possible.** The one rule is where a
definition starts. Everything else is the formatter's business, not the
language's.

## Definitions

A definition starts at column 0, and every line that continues it is
indented, by any amount. There is no keyword to mark where a definition
starts, so the column does it.

```eta
data Point = _ F64 F64

data Shape = Circle F64
           | Rect   Point Point
```

A line that starts at column 0 always begins a new definition, so a
continuation can never sit there, not even a closing bracket.

The same rule holds inside a block, such as the members of a class or the
arms of a `match`: the first member sets the block's column, a line at that
column begins the next member, and a line indented further continues the one
before. The top level
is a block whose column is 0. A line indented less than the block's column
ends it.

## Comments

`//` runs to the end of the line. `///` is a doc comment: it belongs to the
definition below it, is written in Markdown, and is what the language server
shows for that definition.

```eta
/// A point in the plane, as `x` then `y`.
data Point = _ F64 F64 // in meters
```

## Names

The language does not decide what a name means by its case. A rule that
reads meaning from case is added only where nothing else can tell two
readings apart.

There is one such place. A type variable can appear in a signature without
being declared, so in a type a lowercase name is a type variable, and any
other name is a type. The types a program defines therefore start with an
uppercase letter, and type parameters with a lowercase one.

```eta
data Option a = Some a // a is a variable
              | None

data option = _ U8 // refused
```

`fn` is reserved: it may not name anything, so that the language can give it
a meaning later without breaking a program.

## Numbers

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

## Operators

An operator is another way to write a call to a class member. Every member
has a name, and there is no function named `+`:

```eta
class Add a with
    add : a -> a -> a

double x = x + x // the same as add x x
```

Each operator has its class, so a type can support `+` without supporting
`*`. A partial application is written with the member's name: `add 1` is a
function that adds 1. Arguments are given in order, so `sub 1` subtracts from
1, not 1 from its argument.

`&&` and `||` are the exception. They stop as soon as their left side has
decided, which no function can do, since a function's arguments are worked
out before it is called. So they are part of the language rather than
members of a class, and no type can give them a meaning of its own. `!` is an
ordinary operator, a call to `not`.

From tightest to loosest:

| level | operators | members | grouping |
| --- | --- | --- | --- |
| 1 | application `f x` | | left |
| 2 | prefix `-` `!` | `neg` `not` | |
| 3 | `*` `/` `%` | `mul` `div` `rem` | left |
| 4 | `+` `-` | `add` `sub` | left |
| 5 | `<<` `>>` | `shl` `shr` | left |
| 6 | `&` | `band` | left |
| 7 | `^` | `bxor` | left |
| 8 | `\|` | `bor` | left |
| 9 | `==` `!=` `<` `<=` `>` `>=` | `eq` `ne` `lt` `le` `gt` `ge` | chains |
| 10 | `&&` | | left |
| 11 | `\|\|` | | left |

Application binds tighter than every operator, so `f x + g y` is
`(f x) + (g y)`, and `-f x` is `-(f x)`. Nothing depends on whitespace, so
`f -1` is `f - 1`, a subtraction; a negative argument is written `f (-1)`.
`%` takes the sign of its left side.

A comparison may chain, and means each neighbouring pair compared, with
every operand worked out once and the chain stopping at the first pair that
fails, as `&&` does:

```eta
inside lo x hi = lo <= x < hi // lo <= x && x < hi
same a b c = a == b == c      // a == b && b == c
```

A chain is all `==`, all `<` and `<=`, or all `>` and `>=`. A chain that
mixes directions, or holds a `!=`, is refused:

```eta
f a b c = a < b > c   // refused
g a b c = a != b != c // refused: a and c may be equal
```

## Data types

Every type a program defines is written with `data`, as a list of variants
separated by `|`. A variant is a constructor name followed by its fields.

```eta
data Shape = Circle F64
           | Rect   Point Point
```

A constructor is always reached through its type: `Shape::Circle`,
`Shape::Rect`. Two types may therefore have constructors of the same name.

### Structs

A struct is a data type with one variant. Its constructor may be named `_`,
and the type's own name is then the constructor: `Point`, not `Point::_`.

```eta
data Point = _ F64 F64
data Unit  = _
```

A struct with no fields, like `Unit`, has one value and takes no space: it
compiles to nothing, and a field of its type adds nothing to the size of the
type that holds it. So does a struct whose fields all take no space.

There are no tuples. A struct is as short, and its name says what it holds:

```eta
data Pair a b = _ a b

split n = Pair (n / 2) (n % 2)
```

`_` is allowed only when there is exactly one variant:

```eta
data Bad = _     U8 // refused
         | Other U16
```

A single variant may still be named, and is then reached like any other:

```eta
data Wrapper = Wrapper U8 // constructed as Wrapper::Wrapper
```

### Fields

The fields of a variant are all positional or all named, never a mix.

A positional field is a type. One that is applied to arguments is written in
parentheses, so that it cannot run into the next field:

```eta
data Config = _ U8 (Option U32)
```

A named field is `name : Type`. A name followed by `:` always starts the next
field, since `:` appears in no type, so named fields need no parentheses:

```eta
data NamedConfig = _
                   retries : U8
                   timeout : Option U32

data NamedShape = Circle r : F64
                | Rect   x : Point y : Point
```

```eta
data Mixed = _ U8 timeout : U32 // refused
```

A constructor may not share its name with a field of its type, so that
`Config::retries` names one thing:

```eta
data Config = retries retries : U8 // refused
```

### Type parameters

A data type may take type parameters, written lowercase after its name.

```eta
data Option a = Some a
              | None

data Pair a b = _
                first : a
                second : b
```

### No recursive types

A value's size is known when it is compiled, and there is no garbage
collector, so a type may not contain itself, directly or through other types:

```eta
data List a = Cons a (List a) // refused
            | Nil

data A = _ B // refused, with B
data B = _ A

data Tree a = _ a (Option (Tree a)) // refused
```

## Aliases

`type` gives another name to a type that already exists. The two names are
the same type, interchangeable everywhere.

```eta
type Meters   = F64
type Lookup a = Option a
```

An alias may take type parameters, like a data type.

## Functions

A function is one equation: its name, its parameters, `=`, and its body. A
signature may sit directly above it, a name followed by `:` and a type, and is
checked rather than trusted. Without one, the type is inferred.

```eta
radius : Shape -> F64
radius s = match s with
    Shape::Circle r -> r
    Shape::Rect _ _ -> 0.0
```

A function has exactly one equation. Taking a value apart by its variants is
the job of `match`, not of several equations.

A parameter may be a pattern, as long as it cannot fail: a name, `_`, or a
type with a single variant taken apart, which may hold more patterns of the
same kind.

```eta
first (Point x _) = x

corner (Shape::Rect (Point x y) _) = x // refused: Shape has two variants
```

### Currying

Every function takes one argument at a time, and `->` groups to the right, so
`Point -> Point -> Shape` is `Point -> (Point -> Shape)`. A constructor is a
function like any other.

```eta
origin = Point 0.0 0.0

from : Point -> Shape
from = Shape::Rect origin

box = from (Point 1.0 1.0)
```

A function given all its arguments is called directly. One given fewer is a
closure: a function waiting for the rest, holding a copy of the arguments it
has been given so far.

Every closure has a type of its own, which is never written and never shown:
`Shape::Rect origin` and `flip origin` are both `Point -> Shape`, but are not
the same type underneath. Code that takes a function is compiled once for each
closure it is given, so a closure's size is always known and nothing is put on
the heap. The cost is that two different closures cannot meet in one place:

```eta
flip : Point -> Point -> Shape
flip a b = Shape::Rect b a

pick o = match o with // refused: two different closures
    Option::Some p -> Shape::Rect p
    Option::None -> flip origin
```

Two partial applications of the same function, with arguments of the same
types, are the same closure, and may meet.

### Recursion

There are no loops: a function repeats by calling itself. Definitions in a
module may call each other in any order, and in a circle.

```eta
sum_to n = go 0 n

go acc n = if n == 0 then acc else go (acc + n) (n - 1)
```

A call that is the last thing its function does is a tail call, and never
grows the stack, in every build. So `go` runs in the same space whatever `n`
is, as a loop would. A call is a tail call when it is the whole body, or a
branch of an `if`, an arm of a `match`, or the right side of `&&` or `||`
that is itself in that position. This holds between functions too, not only
for a function calling itself.

Every call that recursion goes through must be a tail call. A call into a
group of functions that call each other, from inside that group, that is not
a tail call is refused:

```eta
sum n = if n == 0 then 0 else n + sum (n - 1) // refused: + comes after
```

So the only calls that can repeat without end reuse their frame, and the
deepest the stack can ever get is known when the program is compiled. A
program reserves that much stack when it starts, and from then on no call can
run out of it. Recursion that would combine results after a call is written
with an accumulator instead:

```eta
sum n = sum_from 0 n

sum_from acc n = if n == 0 then acc else sum_from (acc + n) (n - 1)
```

A function may not call itself at a different type, since each call would
need another copy of the function compiled, without end:

```eta
nest x = nest (Pair x x) // refused
```

## Match

`match` takes a value and, after `with`, its arms as a block, each
`pattern -> body`. A
constructor pattern binds the fields of the variant it matches, and `_`
matches anything and binds nothing. A constructor is written in full, as
`Shape::Circle`, and a struct is matched by its type's name.

```eta
first p = match p with
    Point x _ -> x
```

A `match` must cover every variant of the type it takes apart. One that
leaves a variant out is refused, so a type like `Shape -> F64` always means
the function works for every `Shape`.

```eta
radius s = match s with // refused: Shape::Rect is not covered
    Shape::Circle r -> r
```

The arms are a block, so the layout says which `match` an arm belongs to,
and a `match` inside an arm needs nothing around it:

```eta
f o = match o with
    Option::Some s -> match s with
        Shape::Circle r -> r
        Shape::Rect _ _ -> 0.0
    Option::None -> 1.0
```

`Option::None` is at the outer block's column, so it ends the inner block
and is an arm of the outer `match`. A `match` followed by more of an
expression on its line is written in parentheses:

```eta
total a b = 1 + (match a with
    Shape::Circle r -> r
    Shape::Rect _ _ -> 0.0) + area b
```

A pattern may hold other patterns, in parentheses like an applied field:

```eta
left s = match s with
    Shape::Circle _ -> 0.0
    Shape::Rect (Point x _) _ -> x
```

A pattern writes every field of its variant, in the order they are declared,
with `_` for one it does not need. This holds for named fields too: a pattern
is read by position, and the names it binds are its own.

```eta
size s = match s with
    NamedShape::Circle r -> r
    NamedShape::Rect (Point x _) _ -> x
```

A name in a pattern need not be the field's name, but it should be, unless
there is a reason for it not to be. `NamedShape::Circle radius` is accepted;
`NamedShape::Circle r` says what it binds without a reader having to look.

There are no literal patterns. A pattern matches constructors, binds names,
or is `_`, so whether a `match` covers every case is a question about
variants and nothing else.

```eta
f n = match n with
    0 -> 1 // refused
    _ -> 2
```

## Bool and if

`Bool` is an ordinary data type, the one the comparisons return:

```eta
data Bool = False
          | True
```

Its constructors are written in full like any other, `Bool::True`, and a
`match` takes it apart like any other.

`if c then a else b` is a `match` on a `Bool` written shorter. It always has
an `else`, its two branches have one type between them, and only the branch
taken is worked out. The condition must be a `Bool`: nothing else counts as
true or false.

```eta
abs x = if x < 0 then -x else x

sign x = if x < 0 then -1 else if x == 0 then 0 else 1
```

Since every `if` has an `else`, an `if` inside a branch has one reading:
`if a then if b then x else y else z`. The `else` branch runs as far as it
can, like an arm's body, so an `if` followed by more of an expression is
written in parentheses.

## Classes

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

## Field access

A named field is read with `.`: `cfg.timeout`. It binds tighter than
application, so `f cfg.timeout` gives `f` one argument.

Reading a field does not decide the type it is read from. It adds a
constraint, that the type has a field of that name, which is checked once the
type is known, like the constraint a class member adds:

```eta
data Config = _
              retries : U8
              timeout : U32

timeout_of c = c.timeout // timeout_of : t -> b where t.timeout : b

wait = timeout_of (Config 3 500) // t is Config, so b is U32
```

So no signature is needed for a field to be read, and two types may share a
field name. Once the code is compiled for a type, a field read is a read at a
known place, and costs nothing more.

The type a field is read from decides the field's type, so once `t` is known,
`b` is too. A type that has no such field is refused where it is given, which
is the call, not the `.timeout` that asked for it.

Only a type with a single variant can satisfy a field constraint, since a
field of one variant of an enum may not be there. Only named fields can be
read: a positional field, or a field of an enum, is read with a pattern.

```eta
radius s = s.r // refused when s is a NamedShape, which has two variants
```

Field constraints and class constraints are written together after `where`:

```eta
sooner : t -> t -> t where t : Ord t.timeout : U32
```

## Packages and modules

A package is a library or a binary. Its source is a flat directory: every
file in `src/` is a module named after the file, so `src/shape.eta` is the
module `shape`, and there are no directories inside `src/`. There is no
keyword that declares a module, and no module inside a file.

```
geometry/
  src/lib.eta     the root of a library
  src/shape.eta   the module shape
  src/point.eta   the module point
```

A binary's root is `src/main.eta` instead.

`::` separates the parts of a path, and each part is found by looking it up.
Within a package, another module is reached by its name, and another package
by its own:

```eta
total = shape::area s
far = geometry::point::distance a b
```

`geometry::shape::Shape::Circle` is the constructor `Circle` of the type
`Shape` in the module `shape` of the package `geometry`. A module and a
package, or a module and a type, reached by the same path would be
ambiguous, and are refused.

The modules of a package may use each other in any order, and in a circle,
so a package's types are inferred together. Packages may not use each other
in a circle.

## Visibility

A definition is private to its module unless a list says otherwise. `int`
makes names visible to every module of the package, and `ext` to other
packages as well:

```eta
ext Point Shape area
int helper

data Shape = Circle F64
           | Rect   Point Point
```

A file may have any number of `int` and `ext` lists, anywhere in it, since
order in a file does not matter. A name may be in only one of them.

An enum's variants, and their fields, are visible wherever the enum is.

A struct's named fields are private unless listed, as `Config::retries`, at
the level they should be visible at. A positional struct's fields are all or
nothing: they are visible wherever the struct is. A struct can be built or
matched only where all its fields are visible. Where they are not, it is
opaque: it can be held and passed on, and used through what its module makes
visible, but not taken apart.

```eta
ext Config Config::retries

data Config = _
              retries : U8
              timeout : U32 // private: Config cannot be built outside
```

A field is named with `::` in a list because a list names definitions, and
`::` reaches into what a definition holds. `.` reads a field of a value, as
`c.retries`. A private field does not satisfy a field constraint, so
`c.timeout` is refused outside the module even though `Config` has a
`timeout`.

What a visible definition shows must be visible at its level too. An `ext`
function's signature may name only `ext` types, and an `ext` enum's fields
only `ext` types, though those may be opaque. The same holds for `int`.

```eta
ext Shape // refused when Point is not ext: Rect holds one
```

## Formatting

The language does not care about indentation beyond column 0. The formatter
does, and writes:

- **Four spaces** for an indent.
- **Parentheses around a field** only when it needs them.
- **One space on each side** of a field's `:`. Field types are not aligned.
- **A data type with more than one variant** puts each variant on a line of
  its own, with the `|` under the `=`, and the fields of every variant
  starting at the same column.
- **A struct with more than one named field** puts its constructor alone on
  the first line, and each field on a line below it, starting where the
  constructor's name starts. A struct with one field, or with positional
  fields, stays on one line.
- **Neighbouring definitions**, those with no blank line between them, have
  their `=` aligned, by adding spaces before it.
- **A `where` that does not fit on its line** puts each constraint on a line
  of its own, one indent in, with `with` after the last, a blank line, and
  then the members:
  ```eta
  impl Show (Foo a b) where
      a : A + B
      b : C + D with

      show f = ...
  ```
- **Visibility lists** are merged, all the `ext` lists of a file into one and
  all the `int` lists into another, each where the first of its kind was.
  Within a list, types come first, then fields, then functions, each group
  in alphabetical order.
- **A comparison chain** stays on one line when it fits. When it does not,
  it breaks before every comparison, not just some, with each one indented
  under the first operand, so the chain reads as one list of operands:
  ```eta
  ordered = first_value
            <= second_value
            <= third_value
  ```
  A chain is never written in parentheses inside itself, since
  `(a < b) < c` is a different expression.
- **An if** stays on one line when it fits. When it does not, it breaks
  after `else`, and what follows starts a line of its own, lined up with the
  `if`. In a chain, where an `else` is followed by another `if`, every link
  gets its own line once one does, and the last `else` stays on the last
  link's line:
  ```eta
  sign x = if x < 0 then -1 else
           if x == 0 then 0 else 1
  ```
- **A match** puts each arm on a line of its own, one indent in, and the `)`
  of a parenthesised `match` right after the body of its last arm.

```eta
data Point = _ F64 F64
data Unit  = _

data Shape = Circle F64
           | Rect   Point Point

data NamedConfig = _
                   retries : U8
                   timeout : Option U32
```
