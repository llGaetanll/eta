# Prelude

A few names are visible in every module without a path:

- the number types, `I8` to `I128`, `U8` to `U128`, `F32` and `F64`
- `Bool`, `Option`, `Result` and `Ordering`
- the standard classes and their members: operators, comparison, literals and
  conversions
- the checked arithmetic, such as `checked_div`

```eta
data Option a = None
              | Some a

data Result e a = Error e
                | Ok    a
```

Constructors are still qualified: `Option::Some`, `Result::Ok`.

`Result` puts the error first, so `impl Map for Result e` maps over the value.
The error is mapped by an ordinary function:

```eta
map_error : (e -> f) -> Result e a -> Result f a
map_error g r = match r with
    Result::Error e -> Result::Error (g e)
    Result::Ok a    -> Result::Ok a
```

Everything else in the standard library is reached by its path, like any other
package.

A prelude name can't be defined again, so it always means the same thing:

```eta
data Option a = Nothing | Just a // refused: Option is in the prelude
```
