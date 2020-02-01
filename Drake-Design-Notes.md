### Keyword `fn`
Drake: `fn foo(bar):`

Python: `def foo(bar):`

C: `int foo(int bar) {`

javascript: `function foo(bar) {`

ES6: `foo = ((bar) => {})`

The reason keyword `fn` was chosen to declare functions is that it uses fingers from opposite hands in typing, is only two characters, and clearly denotes the purpose (function).

Keyword "def" in Python is harder to type (requiring 3 fingers from the same hand), uses 3 letters, and doesn't really indicate purpose (looks like "define" but what are we defining?)

The C-like idiom of declaring functions by using return type as the first statement is problematic because it makes searching much harder.  To find the definition of a function, the user has to know the return type.  By using keyword `fn` finding the definition is as easy as finding `fn <name>`.

The javascript idioms are even worse.  The arrow notation is esoteric and hard to search.  There are so many ways of declaring functions that knowing where a function is declared is difficult (as object properties, in a module, as function or arrow function).   The word `function`, despite being perhaps the most important keyword in JS is 8 characters.

### Boolean and null constants
Drake: `true, false, none`

Python: `True, False, None`

C, Java, JS: `true, false, null`

Lisp: `nil t`

These constants are some of the most used words in the language, so their design is paramount.

The words true and false have inherent meaning to the reader and don't require additional learning (like `nil` and `t`).  These are also short and easy enough to type.  The words are kept lower-case for two reasons.  First, it prohibits variables using those words, and it also removes the need to constantly press shift while writing code.

The symbol `none` is being used to denote "null pointer" for a few reasons.  The word `none` has more semantic meaning to the reader, who will more easily comprehend english-like phrases such as `if my_var is none` instead of `if my_var == null`.  Secondly, the value `none` is easy to type as the N-O-N are just a finger twiddle, and the E uses the middle finger of the left hand.  As for the word "null" it is much harder to type, requiring the first finger of the right hand to jump from N to U, then to double-tap the letter L with the fourth finger.

In the case of Python, the symbol names are correct, but requiring the user to press "shift" before typing each of these words is problematic.  Capital-case also connotes types or class names in the language, creating a conflict between all type names and these 3 constants.  Capital case also leaves the door open for easy variable names.  The fact that a variable can be declared as `true = False` in Python is a problem.

For the C/C++/Java/JS case, I believe the only issue is the word "null" which is difficult to type, and is a programmer lingo word, which doesn't have semantic meaning in many cases (other than indicating a memory value is zero).

For the lisp case, using the letter `t` as a constant value is a problem because `t` is an incredibly useful variable name that should be left to the programmer.   Secondly, using a one-letter lowercase letter as a constant makes code denser and harder to interpret.  

The word `nil` to denote false, and null, has a few problems.  First, its an overloaded term in the language.  The idea that anything `nil` will stand for any "falsey" value seems ok in theory, but in practice, cases arise where its unclear if `nil` means one or the other, and the job of keeping track of which falls to the mental notes of the programmer.  For example, differentiating a boolean value which is initialized but set to `false`, vs an uninitialized boolean value `none`.  In a language like lisp, this requires declaring additional variables to track that state, or a programmer with good mental notes about the current state of code.

Lastly, `nil` is harder to type than none, invoking the fourth finger of the right hand.

### Class definitions
Drake:
```
class Foo:
   x = 3
   y
   int32 u, v, w

   fn bar():
       return x

   fn set_x(x):
       if x > 0:
          me.x = x

   fn add_var_z(z):
       me.z = z   # z is added to instance of Foo
```

The keyword "class" denotes a type definition in Drake.  Other words such as `type` and `struct` were considered.  Both seem harder to type, and have less history and mindshare than "class".

#### Instance Variables
Instance variables can be declared in the class body, with a default value to be set during construction.

Instance variables can also be added in any function inside the class via direct assignment.

This system was setup for a couple of reasons.  Requiring declaration of all instance variables "up front" in languages like C/C++/Java leads to lost time during class creation.  During experimentation, the programmer should feel free to simply add assignments to the class and treat it like a dictionary to store program state.

Even implicitly added variables in instance methods are added to the constructor definition so a statement like this would be valid:
```
my_foo = Foo(z=3)   # z is only defined in Foo.add_var_z
```

Once the class is finalized, the purpose of declaring all variables "up top" is to both document the contents of the class for the reader.  While the implicit instance variable declaration could be problematic if variables are buried deep within the function and undocumented, the payoff is high.

Adding an optional "default initializer" to each variable in the declaration removes the need for passing around lots of duplicate lines in constructors and initializer functions.  It also gives the reader and immediate sense of the value that the variable is expected to have.

#### Keyword "me"
Drake: `me.foo`

Python: `self.foo`

C/C++: `this->foo`

Java/C#/JS: `this.foo`

Keyword `me` always refers to the current instance of a class within an instance method of the class. Example:
```
class Foo:
   x = 3
   fn my_func():
      # me is an instance of Foo
      return me.x
```

The choice of keyword "me" is for a few reasons.  First, it seems to be a word rarely used in programming, so it didn't seem to conflict with existing idioms or common variable names.  Secondly, it is only two letters, and the use of "this instance" is used frequently (sometimes multiple times per line in code).

The word "me" is easy to type because it only requires one finger from each hand.  The word "self" is harder to type due to the S-E jump of the left hand, and being that its 4 letters instead of two.  While the word "this" is relatively easy to type, it still requires 4 letters.

#### Implicit Use of Instance variables
In any instance method, the keyword "me" is not explicitly required to access an instance variable.  If a variable is used, and isn't in the local function scope, it will resolve to instance scope.

```
class Area:
   pi = 3.1415
   fn circle_area(radius): 
      # Here, radius is in local scope, so it resolves to the local var
      r2 = radius * radius
      # On this line, pi is not in local scope, but is an instance variable,
      # so it resolves to the value of `me.pi`  
      return r2 * pi   # same as r2 * me.pi
```

When in conflict, the local variable wins, but the instance variable can still be accessed
with `me.<var_name>`:
```
class Square:
   height, width
   
   # In this function, the local variables height and width shadow the instance
   # variables, so me.height and me.width are not used.
   fn calc_area(height, width):
      return height * width   # not me.height or me.width

   fn set_height(height):
      # Since local var height is shadowing the instance var,
      # we must use explicit "me.height" to refer to the instance var
      me.height = height
```

#### Constructors and Destructors
In Drake, any class can be constructed and keywords can be passed to explicitly set values of the class without declaring explicit constructors.

```
my_foo = Foo(x=3, y=4, u=1, z=2)
```

Explicit constructors and destructors can be declared with `ctor` and `dtor`.
```
class Foo:
   fn ctor():   # explicit constructor
       pass
 
   fn dtor():   # explicit destructor
       pass
```

**Keywords ctor and dtor**
These keywords were chosen because they are only 4 characters, and relatively easier to type than something like `__init__` or an entire class name.

Using an entire classname for a constructor / destructor has two problems.  First, it makes it hard to know where to look (vs a fixed location `fn ctor()` for every class).  Secondly, it becomes quite verbose should it ever need to be referred to `MyLongClass.MyLongClass`.  Third, distinguishing constructor and destructor in a language like C++ requires use of the tilde character, which shouldn't be used in function / variable names since it looks like a logical not operator.

**Constructors**

Almost every language with classes supports constructors for the purpose of correctly initializing the internal state of an object based on some inputs.  However, Drake takes this a step further by always allowing the setting of public variables via keywords in the constructor.  This step takes place before invoking the user constructor, allowing the user to do something like this:

```
class MyClass:
    x = -1
    sign_str = "negative"

    fn ctor():
        sign_str = "positive" if x > 0 else "negative"
```

In this case, `x` and `sign_str` will be added to the class and initialized with their default values in the implicit construction of the object.  However, if the user sets `x` then in the explicit constructor, `sign_str` could be initialized to another value.

**Destructors**

In Drake, destructors are called whenever an object is destroyed (out of scope and no more references). The destructors of all objects will run when the stack unwinds during an exception as well.  The system will try to continue invoking destructors if there are exceptions inside other destructors, although this may not be possible (so destructors should be written as safely as possible).

Many languages (especially garbage collected ones), lack explicit destructors. However, in the case of any kind of system resource, destructors make cleanup much easier.  For example, holding a file open during the lifetime of a function can be useful, but without destructors is hard to do.  In python this is solved via a "with" block:

```
with open("my_file.txt") as file_handle:
    # do things with file_handle
# now the file is closed
```

In Drake, though the `with` syntax is a valid idiom, due to constructor / destructor logic, this is possible:
```
class File:
   path
   mode = "rt"
   _fptr

   fn ctor():
      _fptr = open(path, mode)

   fn dtor():
      if _fptr is not none:
         _fptr.close()

fn main():
   # file is automatically opened here by ctor
   file = File("my_file.txt")
   # at end of `main()`, file is closed by `dtor`
```