# Operators

An operator is another way to write a call to a class member. Every member
has a name, and there is no function named `+`:

```eta
class Add for a with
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
