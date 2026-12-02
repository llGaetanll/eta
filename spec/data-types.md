# Data types

Every type a program defines is written with `data`, as a list of variants
separated by `|`. A variant is a constructor name followed by its fields.

```eta
data Shape = Circle F64
           | Rect   Point Point
```

A constructor is always reached through its type: `Shape::Circle`,
`Shape::Rect`. Two types may therefore have constructors of the same name.

## Structs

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

## Fields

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

## Type parameters

A data type may take type parameters, written lowercase after its name.

```eta
data Option a = Some a
              | None

data Pair a b = _
                first : a
                second : b
```

## No recursive types

A value's size is known when it is compiled, and there is no garbage
collector, so a type may not contain itself, directly or through other types:

```eta
data List a = Cons a (List a) // refused
            | Nil

data A = _ B // refused, with B
data B = _ A

data Tree a = _ a (Option (Tree a)) // refused
```
