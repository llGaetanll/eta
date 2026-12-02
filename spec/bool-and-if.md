# Bool and if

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
