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
```
# Functions
The basic unit of a KSIL program is the function. A function declaration must start with the keyword `function`, followed by the name of the function, the parameter list, then the keyword `returns` and the return type.

In KSIL:
```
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


