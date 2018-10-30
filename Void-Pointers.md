Void pointers are challenging because we have no idea what type is being referenced, so we can't automatically create a corresponding Go type and copy across the data.

To tackle this, a TOML configuration file should be supplied that specifies a mapping from each void pointer instance to a C type. Note: this is currently only supported for function parameters.

For example, given this input file, we have a void pointer `a1` that we need to map:

```c
typedef struct {
  int a;
} TypeA;

int functionA(void *a1, long a2);
```

If we know that `a1` is always a pointer to a `TypeA`, we can pass a config file to header2go containing this information:

```toml
[[voidType]]
function = "functionA"
parameter = "a1"
type = "TypeA"

# [[voidType]]
# Add more like this...
```

In this case, we reference the C type using `type = <typedef-name>`. If instead we need to reference a struct name, then we should use `struct = <struct-name>`. You must specify `type` or `struct` in each mapping, but not both.