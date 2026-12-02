# Match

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
