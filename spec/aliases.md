# Aliases

`type` gives another name to a type that already exists. The two names are
the same type, interchangeable everywhere.

```eta
type Meters   = F64
type Lookup a = Option a
```

An alias may take type parameters, like a data type.
