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
  bites, and how it meets members reached through a type (`I32::from`).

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
Settled, written up in docs/LANGUAGE.md:
- [x] Layout: definitions at column 0, blocks laid out by column
- [x] Comments `//` and doc comments `///`
- [x] Names: case matters only for type variables
- [x] Number types, literals and their defaults, overflow
- [x] Data types: structs, enums, fields, type parameters, no recursion
- [x] Type aliases
- [x] Functions and currying, closures as hidden types
- [x] Match: exhaustive, qualified constructors, nested patterns, no literals
- [x] Classes, as a first draft (see the type classes discussion below)
- [x] Operators: precedence, comparison chains, bitwise operators
- [x] Bool and if
- [x] Named field access, as field constraints
- [x] Patterns in parameters, single-variant only
- [x] No tuples; structs with no fields take no space
- [x] Recursion: tail calls only, so the stack's size is known when compiled
- [x] Packages and flat modules; circular within a package, not between
- [x] Visibility: private, `int` (package), `ext` (everywhere), as lists

Expressions:
- [ ] Number conversions, after type classes. A conversion that cannot lose
  information is plain; a lossy one is always explicit: wrap, clamp, or exact
  (returning Option). Nothing panics
- [ ] Strings and characters

Types:
- [ ] A dedicated discussion of type classes and what they allow. The
  Classes section of docs/LANGUAGE.md is a first draft, not settled. Raised so
  far, none of it decided:
  - classes over several types (`From a b`), needed for conversions
  - `for` in every class and impl, as in Rust: `class From a for b`,
    `impl Add for I32`, constraints like `I32 : From a`
  - parentheses around applied class arguments, `t : From (Option U8)`
  - concrete types on the left of a constraint
  - reaching a member through a type, `I32::from x`
  - a wider orphan rule. Modules within a package may now be circular and the
    rule is per package, as in Rust, which makes this simpler
  - blanket impls, and how they collide with no specialization
  - inference cost: `from x` needs its target known from context
- [ ] The standard classes and their names (Eq, Ord, Show, literals)
- [ ] Deriving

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
