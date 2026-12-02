# Functions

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

## Currying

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

## Recursion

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
