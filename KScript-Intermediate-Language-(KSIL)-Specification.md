The KScript Intermediate Language is a language that can be translated directly into assembly. Other languages may be compiled into the KScript Intermediate Language, then the ILCompiler may be used to compile the code into machine language.
KSIL is a procedural, structured programming language with a lexical scope and static type system, similar to C. KSIL is also a case-sensitive language.

# Keywords
All keywords in KSIL are lowercase. No user symbol (variable name, function name, etc) can be the same as an existing keyword.

## Existing Keywords
```
byte
sbyte
short
ushort
int
uint
long
ulong
float
double
string
function
endfunction
if
else
endif
while
do
endloop
proto
returns
return
void
null
asm
endasm
true
false
```
# Blocks and Scope
KSIL programs are broken into blocks, each of which have a variable scope. A function, if-statement, loop, inline assembly block, or any other kind of block, can be identified by a keyword declaring the type of block, followed by code inside the block, and ending with `end___`, where the blank is the type of block. For example, a function block always begins with the keyword `function` and ends with `endfunction`, and a while-loop begins with `while` and ends with `endloop`. Do-while loops get more complicated, but they are described in more detail later.

Variables declared inside a block are local to the block itself, and may not be accessed outside of that block. By contrast, a variable declared inside of a block is accessible to blocks inside of the same block. For example:
```c
function ValueEqualsFive(int value) returns int
    // these are known to the language as true and false, but why not.
    int yes = 1;
    int no = 0;

    if (value == 5)
        int foo = 100;
        return yes;  // this is okay, yes is declared in the parent scope.
    endif

    foo = 101;  // this won't work, foo is declared out-of-scope.
    return no;  // this will work, no is declared in the local scope.
endfunction
```

There **MAY NOT** be code or comments written on the same line as a block declaration, or the ending statement of a block. A block declaration or ending statement must exist on their own lines.
```c
// This is legal:
function foo() returns void
endfunction    

function bar() returns void // This is not legal
endfunction                 // And neither is this
```
# Functions
The basic unit of a KSIL program is the function. A function declaration must start with the keyword `function`, followed by the name of the function, the parameter list, then the keyword `returns` and the return type.

In KSIL:
```c
function main(int paramCount, string[] params) returns int

endfunction
```
Is equivalent to, in C:
```c
int main(int paramCount, char** params)
{

}
```
This is a function named `main`, and takes two parameters: a 32-bit integer called `paramCount` and an array of character strings called `params`. The function may only return a 32-bit integer.

Functions may return any of the basic data types, including: byte, sbyte, int, uint, long, ulong, float, double, and string. **These types are hardware-dependent on this level and not all types may be supported by the hardware being run!**

Functions may be declared only in the global scope.

Functions may contain declarations and statements.

## Returns
Any function that returns non-void must call the `return` keyword. Any instance where this does not occur will result an a syntax error.

# Statements
Statements can be made inside of functions that change the state of the program. These statements may only be made inside of function blocks or their children.

Statements are either branching statements or expression statements.

## Branching Statements
Branching statements allow the code to make decisions or loop. Each branching statement introduces a new block. Supported statements are the `if-else` statement, the `while` loop, and `do-while` loop. 

```c
if (condition)
    // Code to execute iff condition is true
else
    // Code to execute iff condition is false
endif

while (condition)
    // Code to execute iff condition is true
endloop

do
    // Code to execute at least once, and while condition is true
while (condition)
```
In the case of the `do-while` loop, the `while` statement acts as an `endloop` and defines the end of scope. NOTE: The condition expression is outside of the scope of the loop's block.

KSIL does not have support for `if-else-if` statements in the normal C/C++ sense. In C:
```c
if (foo)
{
    /* Code */
}
else if (bar)
{
    /* Other code */
}
else
{
    /* More code */
}
```
Is equivalent to, in KSIL:
```c
if (foo)
    // Code
else
    if (bar)
        // Other code
    else
        // Mode code
    endif
endif
```

In all cases, conditional expressions must resolve to a single integer value, where zero is false and non-zero is true.

## Variable Declarations
Variable declarations are written as they are in C/C++. First the data type is listed, followed by the identifier, and if the programmer chooses, the variable may be initialized with a value. An uninitialized variable will result in a warning, but this may be ignored.

> **type** ***identifier*** = *value***;**

```c
int myVar = 5;
byte otherVar;  // Uninitialized variable

// Arrays 
int myArray[] = { 1, 2, 3, 4, 5 };

// Strings
string str = "Hello World!";
```

One difference between C and KSIL is that c-strings are automatically provided as a type, and they do not need to be null-terminated; the compiler will add a null terminator for you.

## Expressions
The other type of supported statement is an expression. Expressions are used for calling functions and/or changing variable states. Expressions are written just as they are in C/C++.

# Hello World Program
This assumes that you have some sort of standard library attached that uses a `print()` function to print strings to the screen.

```c
#include stdlib

function main() returns void
    print("Hello World!");
    return;  // Best practices calls for having a return regardless of return type.
endfunction
```