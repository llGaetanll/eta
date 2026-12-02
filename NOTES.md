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
- [ ] Strings and characters

Memory, without a GC:
- [ ] Copy or move when a value is passed or stored
- [ ] Ownership and borrowing, references, lifetimes
- [ ] Mutability
- [ ] Pointers or Box, which would let recursive types back in
- [ ] Arrays, slices, vectors, heap allocation

Control:
- [ ] No panics: heap exhaustion is what is left. Allocation is fallible, in
  the spirit of Rust's `try_` functions; with no aborting variants, whether
  the prefix is needed at all is for the memory discussion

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
