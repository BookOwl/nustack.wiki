
# Control - Extra control flow tools
Import with `std::Control importext
## Exported Functions:

### break
`( -- )`

Breaks out of a loop


### forever
`(c -- )`

Executes a code object repeatedly forever


### while
`(c c -- )`

Pops two code objects. While running the first code object results in #t, the second code object is run.


