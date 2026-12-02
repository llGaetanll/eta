# Field access

A named field is read with `.`: `cfg.timeout`. It binds tighter than
application, so `f cfg.timeout` gives `f` one argument.

Reading a field does not decide the type it is read from. It adds a
constraint, that the type has a field of that name, which is checked once the
type is known, like the constraint a class member adds:

```eta
data Config = _
              retries : U8
              timeout : U32

timeout_of c = c.timeout // timeout_of : t -> b where t.timeout : b

wait = timeout_of (Config 3 500) // t is Config, so b is U32
```

So no signature is needed for a field to be read, and two types may share a
field name. Once the code is compiled for a type, a field read is a read at a
known place, and costs nothing more.

The type a field is read from decides the field's type, so once `t` is known,
`b` is too. A type that has no such field is refused where it is given, which
is the call, not the `.timeout` that asked for it.

Only a type with a single variant can satisfy a field constraint, since a
field of one variant of an enum may not be there. Only named fields can be
read: a positional field, or a field of an enum, is read with a pattern.

```eta
radius s = s.r // refused when s is a NamedShape, which has two variants
```

Field constraints and class constraints are written together after `where`:

```eta
sooner : t -> t -> t where t : Ord t.timeout : U32
```
