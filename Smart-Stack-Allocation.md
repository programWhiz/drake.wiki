The Drake compiler examines allocation within functions to determine if an instance is "stack scoped".

"Stack scoped" instances can use stack allocation and do not need a smart pointer, which makes them much faster and lighter.

**Example Stack Alloc:**

Here s3 can be stack allocated and released at the end of `print_string_cat` since no external references can be made, and no functions called within `print_string_cat` store any references.

```
fn print_string_cat(s1, s2):
    s3 = s1 + s2
    println(s3)
```

**Example Heap Alloc:**
In this case, `s3` is created as a local var in `calc_string_cat`, but because it returns a reference to `s3`, `s3` must be heap allocated, and stored as a reference counted object pointer.

```
fn calc_string_cat(s1, s2):
   s3 = s1 + s2
   return s3
```

### Size Consideration

Any local primitive (int, bool, float) can safely be stack-allocated, since they are always copied (never referenced).

For more complex types, the total size of stack allocation should be considered.  If the total size of stack allocation in the function is above a threshold, then heap allocation can be used as a fallback.

The total available stack is `ulimit -s` or `ulimit -a` and is around 8MB on Linux, and 1MB on windows.  So care should be taken not to exceed this value with automatic stack allocation.