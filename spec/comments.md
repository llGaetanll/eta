# Comments

`//` runs to the end of the line. `///` is a doc comment: it belongs to the
definition below it, is written in Markdown, and is what the language server
shows for that definition.

```eta
/// A point in the plane, as `x` then `y`.
data Point = _ F64 F64 // in meters
```
