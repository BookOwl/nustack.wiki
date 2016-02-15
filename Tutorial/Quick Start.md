# Nustack Quick Start
Getting started with Nustack is easy, just follow these steps:

1. Install Nustack by following the instructions in the README
2. Start the Nustack interactive prompt by running the following command line: `python -m nustack`
3. Now you can start running Nustack code. Try entering in `"Hello, Nustack!" show`. If all goes well, you should see Hello, Nustack! printed.
4. Now try entering in `1 1 +` You shouldn't see anything. Now try entering `show`. 2 should be printed. How did the show command find the 2? The answer is simple. Because Nustack is a stack-oriented programming language, all operations take their parameters from the stack and push their results to the stack. When `1 1 +` was run, the `+` pushed its result (2) to the stack, and then `show` popped off that 2 and displayed it.
5. Now let's try defining a variable. Run the following code:
```
"spam" `x define
```
This defines `x` to be the value `"spam"`. Now run `x show`. `spam` should have been printed to the screen.
6. Now let's learn about conditional statements. In Nustack, there is only one conditional statement, `if`. Try running the following code:
```
#t { "In true branch" show } { "In false branch" show } if
```
This code is rather complicated and uses several features that we haven't learned yet, so let's go through this one token at a time.
  - `#t` is the boolean value True.
  - `{ "In true branch" show }` is a *code object*. In Nustack, you can wrap any code in { and } to create a code object. Code objects defer execution of any code inside until the code object is run.
  - `{ "In false branch" show }` is another code object.
  - `if` Now we can finally understand what `if` does. It pops off three values, a bool and two code objects. If the bool has a truth value, the first code object is run. Otherwise, the second code object is run.

  Now we can explain what our original code does. It pops off three values, `#t`, `{ "In true branch" show }`, and`{ "In false branch" show }`. Since `#t` is true, the first code object (`{ "In true branch" show }`) is run, which prints "In true branch"

7. For one last example, let's try defining a function. Functions are easy to define in Nustack. We use the same syntax for defining variables. Run the following code that defines a function named spam:
```
{ "spam" show } `spam define
```
Now try running it with `spam`. You should see "spam" appear on your screen.
