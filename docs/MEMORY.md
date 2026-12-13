# Memory: pitfalls

Values that own memory are linear and there are no references. A function that
only reads a linear value takes it and gives it back. These examples use:

```eta
data Back a r = _ a r // the value given back, then the rest

len  : Vector a -> Back (Vector a) U64
push : Vector a -> a -> Vector a

data Db     = _ src : Vector U64  dst : Vector U64
data Config = _ db : Db  label : Name
```

## Reading a field deep in a struct

Without help, reading takes the whole path apart and builds it again:

```eta
count : Config -> Back Config U64
count (Config (Db src dst) label) = match len src with
    Back src n -> Back (Config (Db src dst) label) n
```

Nothing is copied: the rebuilt struct reuses the old one's memory. The cost is
code that grows with the depth of the path. So paths are written directly, and
the compiler expands them into the code above:

```eta
count c = len c.db.src
```

## The expansion

A function's result is a chain of `Back`s nested to the right, and position
*i* of the chain is where argument *i* comes back. A result that is not a
`Back` is position 1. The expansion takes each path's root apart, calls the
function with the fields, and puts the rebuilt root in place of the entry at
that path's position. It never needs to know what the function does.

```eta
add c x = push c.db.src x // a Config, with src updated in place
```

## Several values given back

A function that takes several linear values gives them all back, nested in
`Back`:

```eta
copy_into : Vector U64 -> Vector U64 -> Back (Vector U64) (Back (Vector U64) U64)

sync c = copy_into c.db.src c.db.dst

// expands to
sync c = match c with
    Config (Db src dst) label -> match copy_into src dst with
        Back src (Back dst n) -> Back (Config (Db src dst) label) n
```

Giving back can't be curried: to give `src` back after the first argument,
`copy_into` would have to let go of it before using it.

Two paths from one root give it back once, at the first of their positions,
and the other position disappears from the chain, as `sync` shows. Paths from
two roots each get their root back at their position:

```eta
copy_into a.src b.dst // Back a (Back b n)
```

## Paths through enums in the result

When the result is an enum, the expansion matches it and applies the position
rule inside each variant. A fallible operation that fails gives back all its
arguments, so its result is a `Result`:

```eta
push : Vector a -> a -> Result (Back (Vector a) a) (Vector a)

add c x = push c.db.src x

// expands to
add c x = match c with
    Config (Db src dst) label -> match push src x with
        Result::Error (Back src x) -> Result::Error (Back (Config (Db src dst) label) x)
        Result::Ok src             -> Result::Ok (Config (Db src dst) label)
```

The expansion is the same in every case. In a variant with nothing at the
path's position, it rebuilds nothing, and the root's other parts are left
unused, which linearity refuses:

```eta
take : Vector a -> Option (Vector a)

f c = take c.db.src

// expands to
f c = match c with
    Config (Db src dst) label -> match take src with
        Option::Some src -> Option::Some (Config (Db src dst) label)
        Option::None     -> Option::None // refused: dst and label are unused
```

An error found in the expanded code is reported at the path that produced it.

## Refused by linearity, not by a rule about paths

```eta
copy_into c.db.src c.db.src // expands to copy_into src src: src used twice
sum c.db.src                // sum consumes src, so c can't be rebuilt
map to_i64 c.db.src         // Db needs a Vector U64, not a Vector I64
```

## Paths only go through one variant

`c.db` works because `Db` has one variant, as field access requires. With
several variants, a `match` is needed first.

## No drop

Nothing can be thrown away. A value that owns memory is consumed by a function
or given back to the caller, up to `main`, and whatever is alive when `main`
ends dies with the program.

A read gives its argument back instead of letting it die:

```eta
word_count : Text -> Back Text U64
```

A function that fails part-way gives back what it hasn't consumed, and the
caller decides:

```eta
parse_all : Vector Line -> Vector Item -> Result (Back (Vector Line) Error) (Vector Item)
```

A value made inside a function has nowhere to die, so it must be returned too:

```eta
word_count t = match words t with // words : Text -> Back Text (Vector Word)
    Back t ws -> len ws           // gives back ws, which word_count must return
```

So code that builds a temporary is pushed towards not building it, here by
counting words while scanning `t`, with no allocation at all.

## Consuming every element

`fold` needs no `get`: it consumes each element once, and gives back the
emptied vector, which keeps its capacity for reuse.

```eta
fold : (b -> a -> b) -> b -> Vector a -> Back (Vector a) b
fold f acc v = match pop v with
    Back v Option::None     -> Back v acc
    Back v (Option::Some x) -> fold f (f acc x) v
```

Two problems it shows, both open:

- `pop` takes from the end, so this `fold` runs right to left, and a `map`
  that pops from one vector and pushes onto another comes out reversed.
- `f` appears twice in the `Some` branch: called, and passed to the next step.
  A closure that captured a vector can't be used twice, so the signature must
  say that `f` can be called many times, like Rust's `Fn` versus `FnOnce`.
