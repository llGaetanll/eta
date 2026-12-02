# Formatting

The language does not care about indentation beyond column 0. The formatter
does, and writes:

- **Four spaces** for an indent.
- **Parentheses around a field** only when it needs them.
- **One space on each side** of a field's `:`. Field types are not aligned.
- **A data type with more than one variant** puts each variant on a line of
  its own, with the `|` under the `=`, and the fields of every variant
  starting at the same column.
- **A struct with more than one named field** puts its constructor alone on
  the first line, and each field on a line below it, starting where the
  constructor's name starts. A struct with one field, or with positional
  fields, stays on one line.
- **Neighbouring definitions**, those with no blank line between them, have
  their `=` aligned, by adding spaces before it.
- **A `where` that does not fit on its line** puts each constraint on a line
  of its own, one indent in, with `with` after the last, a blank line, and
  then the members:
  ```eta
  impl Size for Pair a b where
      a : Size + Add
      b : Size + Mul with

      size p = ...
  ```
- **The members of a class** have a blank line between them, so a default
  stays next to its signature:
  ```eta
  class PartialEq for a with
      eq : a -> a -> Bool

      ne : a -> a -> Bool
      ne x y = !(eq x y)
  ```
- **Visibility lists** are merged, all the `ext` lists of a file into one and
  all the `int` lists into another, each where the first of its kind was.
  Within a list, types come first, then fields, then functions, each group
  in alphabetical order.
- **A comparison chain** stays on one line when it fits. When it does not,
  it breaks before every comparison, not just some, with each one indented
  under the first operand, so the chain reads as one list of operands:
  ```eta
  ordered = first_value
            <= second_value
            <= third_value
  ```
  A chain is never written in parentheses inside itself, since
  `(a < b) < c` is a different expression.
- **An if** stays on one line when it fits. When it does not, it breaks
  after `else`, and what follows starts a line of its own, lined up with the
  `if`. In a chain, where an `else` is followed by another `if`, every link
  gets its own line once one does, and the last `else` stays on the last
  link's line:
  ```eta
  sign x = if x < 0 then -1 else
           if x == 0 then 0 else 1
  ```
- **A match** puts each arm on a line of its own, one indent in, and the `)`
  of a parenthesised `match` right after the body of its last arm.

```eta
data Point = _ F64 F64
data Unit  = _

data Shape = Circle F64
           | Rect   Point Point

data NamedConfig = _
                   retries : U8
                   timeout : Option U32
```
