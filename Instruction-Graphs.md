# Instruction Graphs
Each instruction creates a graph as it is executed.

#### Simple Assignment:
```
x = 3
------------
x <- 3(int)
```

#### Binary operators:
```
y = 2
x = 4 * y + 5
------------
y = 2   :   y <- 2 (int)
t1 = y * 4  :  t3 <- y (int)
                     4 (int)
x = t1 + 5 :  x <- t3 (int)
                   5 (int)
```

#### Functions

Each function defines a class of functions with parameters and a return type.

If the return type is fixed, then the graph is a fixed output type regardless of inputs:

```
fn foo(a, b, c) -> int:
    ...

y = foo(1, 2, 3)
-----------------------
foo... -> int       :   foo <- (int)
y = foo(1, 2, 3)    :   y <- foo(int)
```

If a function does't have a valid binding for a set of input types, the binding must still
be created, even with a known return type:
```
fn foo(a, b, c) -> int:
    return a + b + c

y = foo(1, 2, 3)          # valid, instantiates foo(int, int, int)
z = foo(1, false, none)   # error, addition not valid for false + none
```

If the return type is not fixed, the output type varies:

```
fn foo(a, b):
    return a + b

x = foo(1, 2)
y = foo(1.2, 3.4)
z = foo("a", "b")
w = foo(3.1415, 5.252)
-------
# create subgraph of foo with local vars
a = 1       :   a <- 1 (int)
b = 2       :   b <- 2 (int)
t1 = a + b  :   t1 <- int + int
return t1   :   foo <- t1 (int)

x = foo(1, 2)  : x <- foo(int, int) (int)

# do we have foo(float, float)?  If no, create subgraph
# binding foo(float, float)
a = 1.2     :   a <- (float)
b = 3.4     :   b <- (float)
t1 = a + b  :   t1 <- float + float
return t1   :   foo(float, float) <- float
y = foo(float, float)   :   y <- float

# do we have a binding for foo(str, str)?  No, create a binding:
a = "a"     :   a <- (str)
b = "b"     :   b <- (str)
t1 = a + b  :   t1 <- str + str
return t1   :   foo(str, str) <- str
y = foo(str, str)   :   y <- str

# do we have binding for foo(float, float)? If yes, just use solved type:
w = foo(float, float)   : w <- float
```

#### Class references:
When an object is constructed, we know the concrete type:
```
class Pair:
    var a, b

x = Pair(a="count", b=3)      :   x <- Pair<a:str, b:int>
```

Whenever an object is referenced, we can determine the type of the property:
```
x = Pair(a="key", b=4)
foo = x.b
----
x = Pair(str, b)    :   x   <- Pair(str, int)
t1 = get(x, 'b')    :   t1  <- x.b (int)
foo = t1            :   foo <- t1 (int)
```

If a function is called with an object, the function may have to change based on
the properties of the object itself:
```
fn foo(pair):
    return pair.b + 3

# Since we only reference pair.b here, we are creating the class of functions foo(Pair<any, int>)
foo(Pair(3, 4))
foo(Pair(3, 5))

class Triple:
    var a, b, c

# here is another class, with a property .b, a new template is created
# now using foo(Triple<any, int, any>)
foo(Triple(a="foo", b=2, c="c"))
# uses same alternative since b is still integer
foo(Triple(a=4, b=2, c=5))
# This creates a new alternative foo(Triple<a:any, b:str, c:any>)
foo(Triple(a=4, b=2, c=5))  # uses same alternative since b is still integer
```

#### Data structures with unknown types

We may have several unknown alternatives, e.g. a dict of items:
```
# This has type dict<str|int, str|int|none>
x = { "foo": 1, 2: 3, "bar": "baz", "none": none }

fn foo(some_dict):
    return some_dict["foo"]

y = foo(x)
z = y + 3
----
x = dict<str|int, str|int|none>
y = foo(x)                  : no alternative for type, create a function binding
fn foo(dict<str|int, str|int|none>)
some_dict = x               : <- some_dict = dict<str|int, str|int|none>
return some_dict["foo"]     : <- Could be str|int|none

y = foo(x)  : <- y = (str|int|none)
z = y + 3   : <- we have 3 alternatives here, addition is not defined for all of them (none, str)
              <- Error is raised: `"y" could be type: int, str, or none. Operation "y + 3" not valid for: str, none"`
```

Dictionaries can be used as adhoc structs:
```
x = { "foo": "bar" }  <- the key foo is fixed in code
x["foo"] = 3          <- Works like normal assignment to a variable x.foo

# If we receive unknown keys, then we must truly use a hash table
x[some_user_key] = some_user_value
```

Lists can be used as adhoc tuples if small and constant:
```
x = [ 1, "foo", "bar" ]   # hardcoded, becomes tuple<int, str, str>

# When we read info from a non-source-code location, we must
# a real list to store dynamically sized inputs.
x = [ line.strip() for line in user_file ]

# When the number of inputs is large, but known constant, we should
# still use a list (limit should be approx 8-12)
x = [ i for i in range(100) ]
```

#### Function callbacks

Function callbacks must also be typed to understand the output of the function.

```
fn add(x, cbk, z):
    y = cbk(z)
    return x + y

fn multiply(x):
    return 3 * x

add(4, multiply, 1)        # returns 4 + 3
add("aaa", multiply, b)    # returns "aaabbb"
add("aaa", multiply, none) # invalid operation `none * 3`

----

add(4, multiply, 1) : No alternative for `add(int, fn<1>, int)`, create

fn add(x, cbk, z)
x = 4               : x <- 4 (int)
cbk = multiply      : cbk <- multiply (fn<?>)
z = 1               : z <- 1 (int)
y = cbk(z)          : No alternative for multiply(int)

fn multiply(int)
tmp2 = 3 * x        : tmp2 <- int * int (int)
return tmp2         : multiply(int) <- tmp2 (int)

y = cbk(z)          : y <- multiply(int) (int)
tmp3 = x + y        : tmp3 <- int + int (int)
return tmp3         : add(int, fn<int, int>, int)
```

There can be unknowable function callbacks, in which case, all the alternatives are tried.
```
fn add(x, y):
    return x + y

fn mult(x, y):
    return x * y

fn neg(x):
    return -x

my_funcs = { "add": add, "mult": mult, "neg": neg }

# could be add, mul, or neg
my_func = my_funcs[user_input]
# error, not all functions take 2 args
my_func(3, 4)

----

# assume my_funcs is defined dict<str, (fn<2> | fn<1>)>
my_func = my_funcs[user_input] : my_func <- (fn<2> | fn<1>)
                               : we know all possible values (add, mult, neg)

my_func(3, 4)   : bind every possible alternative here and check types, we may have
                : certainty, or it may be an error, or may result in multiple possible types
```

#### If Conditions

If conditions can clarify using `in` or `is`:

```
my_funcs = { "add": add, "mult": mult, "neg": neg }

# Here we establish a new local var for the "if" block `x` assigned to the literal "add"
if x == "add":
    y = my_funcs[x](3, 4)  # works, add accepts two args
# In this block, we know x is either mult or neg, these are the possible
# alternatives for the value.
elif x in ("mult", "neg"):
    my_func = my_funcs[x]   # can be mult or neg
    my_func(3, 4)           # error, coudl be "neg", neg doesn't take 2 args

# assume y is type str|none
if y is not none:
    y + "foo"       # this works, alternative `none` was eliminated
```

They can also clarify the types of objects:

```
if y isa str:    # replaced by local var `y` with type <str>
    return y + "foo"
elif y isa int:  # replaced by local var `y` with fixed type <int>
    return y * 3
elif y isa (bool, none):   # `y` is now <bool|none>
    return bool(y)         # output is now <bool>, bool() is valid for both types
```
