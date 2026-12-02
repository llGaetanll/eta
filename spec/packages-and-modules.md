# Packages and modules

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
