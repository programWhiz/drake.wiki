## Purpose
Drake compiles raw code into an intermediate file with extension `.dkc` which is easier for the compiler to understand and use for generating machine code.  This will take nested or complex expressions and convert them into a series of basic operations.

This "compiled" drake file is not executable in any way, its merely an intermediate representation of the user code.

## Format
The format of the compiled file is a series of lines / instructions.
The file is plain text, and each line has this format:

```<instr>;<location>;<label>;```

`instr` is one of the defined instructions below.

`location` is a space-separated pair of numbers indicating line and column in the file.

`label` is an optional string which gives a reference to the instruction, used for goto/jump.

## Instruction Set
Each instruction is a list of items and always has the same number of arguments.

### Variables

`[decl0 x]` Declare a variable of type x with implicit type

`[decl1 x type]` Declare a variable of type x with the given type

`[get var name]` Get the value of symbol `name` in local scope, and store in `var`.

`[set dst src]` Set the value referred to by dst using value referred to by src.  In C this is the equivalent of saying: `*dst = *src`.

`[load dst src]` loads the reference of `src` into variable `dst`. This is equivalent in C to saying:
`void* dst = &src`.

`[del x]` Removes the node x from the graph, useful for pruning or deletion of items.

### Blocks

Code is orgnanized into "blocks".  A block has a beginning and an end.  Entering a block creates a new local scope to hold variables.  Exiting a block discards all local variables and continues executing the parent block.

`[begin_block name]`  Begin the block with name.

`[end_block name]` End the block with name.

### Binary Operators
All binary operators have this form:

```[op dest left right]```

`op` the operator to use, e.g. "add", "sub", "mul".

`dest` destination variable to hold output

`left` left input variable to the binary operator.

`right` right input variable to the binary operator.

#### Numeric Operators

`add` addition, add `left` to `right`.

`sub` subtraction, subtract `left` from `right`.

`mul` multiplication, multiply `left` to `right`.

`div` division, divide `left` by `right`.

`int_div` integer division (floor division)

`pow` exponentiation, raise `left` to the power `right`.

#### Bitwise Operators

`lshift`, `rshift` : bit-shift the bits in `left` by the amount in `right`.

`bitor`, `bitand`, `bitxor` : perform bitwise boolean operations in `left` using `right` as mask.

#### Boolean Logic

`and` : store `true` if both `left` and `right` are true.

`or` : store `true` if either `left` or `right` are true.

#### Comparison Operators
For each of these operators, the value of the `left` is compared to the value on the `right` and a boolean is stored.

`gt`, `lt` : greater than, less than.  The value of `left` is compared to `right`.

`gte`, `lte` : greater than or equal to, less than or equal to.

`eq`, `is` : test that the two operands are equal.

`neq`, `isnot` : the the two operands are not equal.

`in`, `notin` : test the `left` operand is (not) in the `right` operand (a collection).

`isa` : test that the `left` operand is the `right` operand (must be a type).

### Unary Operators

Unary operators always have the form:

`[op dst src]` : Where `op` is the operator name, `dst` is the output / destination variable to store the result in, and `src` is the source variable to send to the operator.

`not` : logical / boolean not, inverts a boolean value

`bitnot` : bitwise inversion

`neg` : stores the negative value of a number (equivalent to `[mul dst src -1]`).

`pos` : stores the positive value of a number (equivalent to `[mul dst src 1]`).

### Type Operations

`[cast dest src type]` Cast the src var as the specified type, storing the result in `dest`.

### Exceptions

`[raise0 label]` Raises the exception in the current scope (must be used in catch block).  The label refers to the parent catch block start position.

`[raise1 e]` Raises the exception passed as the first arg

## Flow Control

`[yield0]` tells current function to yield to caller

`[yield1 arg]` yields to calling function, with an argument

`[yield_from arg]` induces a nested yield scope to the arg (which should be a function / iterable)

`[return0 label]` A return statement for a function without an explicit value. Param `label` is the end of function label.  A default value for the function return type will be used as the return value.

`[return1 label arg]` A return statement for a function, `label` is the end of function label, and `arg` is the value to return.

`[jump label]` Causes control execution to jump to the specified label.

`[jump_if arg label]` Jump to the label if `arg` evaluates to true

`[jump_not arg label]` Jump to the label if `arg` evaluates to false.
