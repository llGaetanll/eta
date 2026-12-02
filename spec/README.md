# The eta language

eta is designed a step at a time. This directory holds only what has been
decided, each part shown by example. What is not here is not decided yet.

## Principles

**Maximal type inference.** A program should need as few types written down
as possible. A feature that would force an annotation the checker could
otherwise do without needs a strong reason to exist.

**No panics.** A program that type-checks does not stop on its own: nothing
in the language aborts it. Where another language would panic, eta gives an
answer that is defined, or a variant that returns an `Option`.

**Whitespace matters as little as possible.** The one rule is where a
definition starts. Everything else is the formatter's business, not the
language's.

## Contents

- [Definitions](definitions.md)
- [Comments](comments.md)
- [Names](names.md)
- [Numbers](numbers.md)
- [Operators](operators.md)
- [Data types](data-types.md)
- [Aliases](aliases.md)
- [Functions](functions.md)
- [Match](match.md)
- [Bool and if](bool-and-if.md)
- [Classes](classes.md)
- [Standard classes](standard-classes.md)
- [Prelude](prelude.md)
- [Field access](field-access.md)
- [Packages and modules](packages-and-modules.md)
- [Visibility](visibility.md)
- [Formatting](formatting.md)
