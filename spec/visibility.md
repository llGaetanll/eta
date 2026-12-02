# Visibility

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
