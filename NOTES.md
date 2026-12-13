# Goals
- performance
- powerful type system
- elegant in syntax and use
- a stable ABI early on, and playing nicely with C

# Ground rules
- We are the only users of eta. There is no versioning and no backwards
  compatibility to keep, so any decision can be changed later.

# To revisit
- `&&` and `||` are built in rather than class members, as in Rust, because a
  function cannot short-circuit. Look into whether there is a better answer.
- Tail calls and memory: if a caller frees values after a call returns, the
  call is not really last. The memory design must keep tail calls tail calls,
  for instance by freeing before the call, as Rust's proposed `become` does.
  With linear values and no `drop`, a tail call hands everything it hasn't
  consumed to the callee, so nothing runs after it; check this holds.

- A constructor may not share its name with a field of its type, so that
  `Config::retries` in a visibility list names one thing. Check whether this
  bites. `Config::from` as a field in a list and as a member in an expression
  is not a collision today (docs/CLASSES.md), but would be if expressions
  could reach a field through its type.

- Recursion is tail calls only. Once collections exist, see where it hurts
  (divide and conquer, parsers for nested syntax). A way to loosen it: allow
  other recursion, with a result that is `None` when the stack would run out.

# Planned, not yet in the language
- Lambdas, written `fn a b c -> body`. A lambda is a closure with a hidden
  type of its own, like a partial application, and its body runs as far right
  as it can, so one given as an argument is parenthesised:
  `map (fn x -> x * 2) xs`. Waiting until they earn their place.
- Local bindings. Waiting until they earn their place.
- `use` imports, so a path need not be written in full. A convenience, for
  later.
- Workspaces, for splitting a large codebase into several packages.
- A linter, which could ask for `int` and `ext` lists at the top of a file.

# Checklist
Settled, written up in spec/:
- [x] Layout: definitions at column 0, blocks laid out by column
- [x] Comments `//` and doc comments `///`
- [x] Names: case matters only for type variables
- [x] Number types, literals with no defaults and Rust-style suffixes, overflow
- [x] Literal syntax: hex, binary, octal, `_` separators, exponents; float
  literals round, integer literals must fit, `-128` checked as one literal
- [x] Number conversions: Widen, Wrap, Clamp, Round, Exact; NaN clamps to 0
- [x] Data types: structs, enums, fields, type parameters, no recursion
- [x] Type aliases
- [x] Functions and currying, closures as hidden types
- [x] Match: exhaustive, qualified constructors, nested patterns, no literals
- [x] Classes: several types, associated types, higher kinds, the ambiguity
  rule and the orphan rule. Pitfalls and their examples are in docs/CLASSES.md
- [x] Operators: precedence, comparison chains, bitwise operators
- [x] Bool and if
- [x] Standard classes: one per operator, PartialEq/Eq/PartialOrd/Ord as in
  Rust with IEEE floats, IntLiteral/FloatLiteral closed to number types
- [x] Prelude: Bool, Option, Result e a, Ordering, standard classes; its
  names can't be defined again
- [x] Deriving: an impl with no `with` takes compiler-written defaults; its
  constraints are written out
- [x] Named field access, as field constraints
- [x] Patterns in parameters, single-variant only
- [x] No tuples; structs with no fields take no space
- [x] Recursion: tail calls only, so the stack's size is known when compiled
- [x] Packages and flat modules; circular within a package, not between
- [x] Visibility: private, `int` (package), `ext` (everywhere), as lists

Expressions:
- [ ] Strings and characters. Paused until memory is settled. Proposed, not
  decided: `Char` is a Unicode scalar value, strings are always-valid UTF-8,
  positions are bytes, slicing returns `Option`, iteration gives `Char`s

Memory, without a GC (examples and pitfalls in docs/MEMORY.md):
- [x] Direction (2026-12-03): LLMs are the main users, so restrictive is fine.
  Values are immutable, allocations as scarce as possible, no GC, linear types
  for values that own memory. Only the standard library may contain unchecked
  code, exposed through linear APIs, and that surface is kept to a minimum:
  solve problems in the language first. Every other package is fully checked
- [x] No references at all, not even second-class borrows. A function that
  only reads a linear value takes it and gives it back. Passing by value is
  cheap: heap data never moves, large values can be passed by address, and a
  rebuilt struct reuses the old one's memory
- [x] Paths into a struct (`len c.db.names`) are written directly and the
  compiler expands them into taking apart and rebuilding. Only through types
  with one variant
- [x] Values are given back through one prelude type, `data Back a r = _ a r`,
  nested to the right. Position i of the chain is where argument i comes
  back: `len : Vector a -> Back (Vector a) U64`. A path's expansion replaces
  the entry at its position with the rebuilt root, so it never depends on
  what the function means. Two paths from one root give it back once
- [x] Paths through an enum result: the expansion matches it and applies the
  position rule in every variant. The expansion has no exceptions: a variant
  without the value rebuilds nothing, and linearity refuses the unused parts.
  Errors in expanded code are reported at the path
- [x] No `drop` (2026-12-06). A value that owns memory is consumed by a
  function or given back, up to `main`; whatever is alive when `main` ends
  dies with the program. Revisit only with a real example that needs a drop
- [x] A fallible heap operation that fails gives back all its arguments, as if
  the call never happened: `push : Vector a -> a -> Result (Back (Vector a) a)
  (Vector a)`. This replaces the `try_` idea; nothing panics
- [x] Vector, on the heap, starts with `new`, `len`, `push`, `pop` as its
  trusted primitives; `new` allocates nothing. Nothing is freed before `main`
  ends. A `release` that frees only an empty vector was considered, not taken
- [x] No fixed-size arrays or const generics (`[T; N]`) for now
- [ ] Don't think about `Copy` yet, and make no exceptions for types that own
  no memory. Whether such types may be used more than once (`x + x`) or not
  at all is therefore open
- [ ] `get` (reading an element without taking it) is set aside: it would
  need two owners of one element. `fold` and `map` don't need it, since they
  consume each element once (see docs/MEMORY.md)
- [ ] Resume here: a function called many times, like `f` in `fold`, must not
  own memory, so a signature needs to say "callable many times" versus
  "callable once" (Rust's `Fn` and `FnOnce`). Closures have hidden types, so
  the compiler knows which a closure is; the question is how a signature
  asks for it
- [ ] `fold` on `pop` runs from the end, and `map` with `pop` and `push`
  reverses. Consuming from the front needs another primitive or an O(n) shift
- [ ] `let x in y` may come back, to avoid one-arm matches when threading
- [ ] Recursive types through a heap pointer (`Box`)
- [ ] Many readers of one value (the ring buffer with several consumers):
  sharing needs something in the standard library
- [ ] Linear values and closures: a partial application that captures a
  linear value can only be called once

Program structure:
- [ ] The entry point, `main`
- [ ] Effects and IO (deferred)
- [ ] Calling C, and a stable ABI early on. Generics are monomorphized and
  closures have hidden types, so neither can cross a compiled ABI; tailcc is
  internal only

Implementation:
- [ ] Compiler crate layout, LLVM backend (textual IR or inkwell)
- [ ] Formatter
- [ ] Tree-sitter grammar
- [ ] LSP
