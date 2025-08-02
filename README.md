# !!! THIS IS WIP

# String-Only Object Notation

This dataformat is subset of JSON. It concists only of arrays, objects and strings. It completely ditches number type and true, false and null literals. As it is called "Object Notation", the outermost element should be always object (as in JSON specification meaning).

# Example

Considering this JSON:

```
{
    "name": "Gordon Freeman",
    "age": 27,
    "spouse": null
}
```

Equivalent SOON would be:

```
{
    "name": "Gordon Freeman",
    "age": "27",
    "spouse": "null"
}
```
