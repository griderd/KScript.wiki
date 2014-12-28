* Smart Assembly allows constant variables with the `const` keyword.
* Smart Assembly includes the `string` keyword, which is a macro for `unsigned byte array`.
* Smart Assembly requires arrays to be declared in `type[count]` format instead of `type array count` format. For example: `int[5] foo` in Smart Assembly becomes `int array 5 foo` in Basic Assembly.
* Smart Assembly does not allow arrays that are zero-length.