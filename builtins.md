
# Nustack Standard Library
You don't need to import this, it is loaded automatically.
## Exported Functions:

### *
`(n n -- n)`

Multiplies 2 numbers


### +
`(n n -- n)`

Adds two numbers


### -
`(n n -- n)`

Subtracts 2 numbers


### def
`(a s -- )`

Defines a value in the current scope


### div
`(n n -- n)`

Divides 2 numbers


### if
`(b c c -- )`

Performs if branching


### importext
`(sym -- )`

Import extension module


### importnu
`(sym -- )`

Import Nustack module


### input
`(a -- s)`

Shows a, prompts for input, and returns it as a string


### peek
`(a -- a)`

Shows the top of the stack without popping it.


### peek.repr
`(a -- a)`

Shows the top of the stack and its type without popping it.


### show
`(a -- )`

Shows the top of the stack


### show.repr
`(a -- a)`

Shows the top of the stack and its type


### show.scopes
`( -- )`

Shows the current scopes


### to.bool
`(a -- b)`

Pops a value a from the stack and converts it to a bool


### to.float
`(a -- f)`

Pops a value a from the stack and converts it to a float


### to.int
`(a -- i)`

Pops a value a from the stack and converts it to an int


### to.string
`(a -- s)`

Pops a value a from the stack and converts it to a string


### to.symbol
`(a -- sym)`

Pops a value a from the stack and converts it to a symbol
