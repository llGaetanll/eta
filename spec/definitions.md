# Definitions

A definition starts at column 0, and every line that continues it is
indented, by any amount. There is no keyword to mark where a definition
starts, so the column does it.

```eta
data Point = _ F64 F64

data Shape = Circle F64
           | Rect   Point Point
```

A line that starts at column 0 always begins a new definition, so a
continuation can never sit there, not even a closing bracket.

The same rule holds inside a block, such as the members of a class or the
arms of a `match`: the first member sets the block's column, a line at that
column begins the next member, and a line indented further continues the one
before. The top level
is a block whose column is 0. A line indented less than the block's column
ends it.
