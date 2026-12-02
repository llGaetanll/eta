# Names

The language does not decide what a name means by its case. A rule that
reads meaning from case is added only where nothing else can tell two
readings apart.

There is one such place. A type variable can appear in a signature without
being declared, so in a type a lowercase name is a type variable, and any
other name is a type. The types a program defines therefore start with an
uppercase letter, and type parameters with a lowercase one.

```eta
data Option a = Some a // a is a variable
              | None

data option = _ U8 // refused
```

`fn` is reserved: it may not name anything, so that the language can give it
a meaning later without breaking a program.
