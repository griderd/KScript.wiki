This guide applies to the assembly language associated with the assembler located in the KScript.Assembler.Assemble class. This differs from the Smart Assembly language which has additional features.

The basic assembly language requires that all instructions be written in their original forms. For example, `pop` and `poprx` are identical except that `poprx` does not store a value anywhere. Contextually, both could be represented by `pop`, and whether `poprx` is used or not can be determined by whether there's a register that follows the instruction. This is how Smart Assembly works, but the basic assembly language does not have this feature. Therefore, each instruction is unique and not context-based. You'll need to know which one you want to use, and using the wrong one with the wrong parameters will generate an error or unexpected behavior.

The basic assembly language also requires you to keep close track of whether your variables are read-only or constant. No protection is offered for those variables, so you can easily overwrite them -- the language won't stop you! You can define constant variables in Smart Assembly.

# Variables and Arrays
Variables are defined by optional signedness, type, name, and optional value. Arrays are defined in a similar format, but include the keyword `array` after the type, followed optionally with the number of elements.

## Variable declaration with default signedness and no value
    type name
Example:

    word foo

## Variable declaration with default signedness, with value
    type name value
Example:

    word foo 10

## Variable declaration with signedness and value
    signedness type name value
Example:

    signed word foo 10
    unsigned word bar 12

## Array declarations based on above
Format: _signedness type_ array _elementCount name value0 value1 value2..._  
Examples:

    word array 3 foo 1 2 3
    unsigned byte array bar "This is a string."
