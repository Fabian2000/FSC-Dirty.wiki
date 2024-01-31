# FSC.Beauty Syntax: A Detailed Overview

FSC.Beauty's syntax is designed to be user-friendly and intuitive, catering to both beginners and experienced programmers. This guide will delve into the specifics of its syntax, highlighting the use of variables, data types, control structures, input/output operations, and commenting styles. The focus will be on the automatic data types, as well as the distinct `void`, `text`, and `number` types.

## Variables and Data Types

### Automatic Data Types
- **Automatic Type Assignment (`var`)**: FSC.Beauty allows automatic data type assignment using the `var` keyword. The compiler statically determines the data type based on the assigned value.
  ```fsc
  var myAutoVariable = 10 // Automatically recognized as a number
  ```
_Var does not work in combination with the extern keyword_

### Specific Data Types
- **Void**: Used for functions that do not return a value.
- **Text**: Represents string data.
  ```fsc
  text myString = "Hello World"
  ```
- **Number**: Used for numerical values (integers, floats).
  ```fsc
  number myNumber = 42
  ```

## Control Structures

### Conditional Statements
- **If Statements**: For executing code based on conditions.
  ```fsc
  if condition
      // code to execute
  ```

### Loops
- **While Loop**: For repeating code as long as a condition is true.
  ```fsc
  while condition
      // repeated code
  ```

## Input and Output Operations

### Reading Input
- **Reading from Console**: Use `extern ReadLine()` to read user input.
  ```fsc
  text userInput = extern ReadLine()
  ```

### Writing Output
- **Console Output**: `extern WriteLine()` is used for displaying text.
  ```fsc
  extern WriteLine("Your message")
  ```

## Comments

### Single-Line Comments
- **Syntax**: Use `//` for short, single-line comments.
  ```fsc
  // This is a single-line comment
  ```

### Multi-Line Comments
- **Syntax**: Use `/*` to start and `*/` to end multi-line comments.
  ```fsc
  /* This is a
     multi-line comment */
  ```

## Example Script

Here's a simple script illustrating these concepts:

```fsc
// Greet the user script
extern WriteLine("Enter your name:")

// Reading user input
text userName = extern ReadLine()

// Preparing the greeting message using StrConcat
text greeting = extern StrConcat("Hello, ", userName)

// Outputting the greeting
extern WriteLine(greeting)

// Wait for user input before closing
extern Pause()
```
![image](https://github.com/Fabian2000/FSC-Dirty/assets/35495166/9102af1a-456c-4cc0-9574-45d72d3f932c)
![image](https://github.com/Fabian2000/FSC-Dirty/assets/35495166/1b1c36f8-b48c-4169-94f7-ec05cb144212)
