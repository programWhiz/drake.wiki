* A program consists of one or more drake modules.  A module is a single drake file.
```
main.dk
foo.dk
bar/baz.dk
```

* When compiling, the "main" module is assigned to the main compilation target.  All other modules are "secondary" modules and will only be included if they are directly imported by the main module.