# P# Quick Reference

## Getting Started

```bash
# Install P#
git clone https://github.com/thomasrayner/psharp
cd psharp
cargo build --release
./target/release/psharp

# Run a file
./target/release/psharp script.ps

# Start interactive REPL
./target/release/psharp
```

## Basic Syntax

### Comments
```p#
# This is a comment
# P# uses # for single-line comments
```

### Variables
```p#
let name = "Alice"
let age = 30
let active = true
name = "Bob"  # Reassign variables
```

### Data Types
```p#
let null_val = null          # Nothing
let bool_val = true          # Boolean
let number = 42              # Float (all numbers are f64)
let string = "hello"         # String
let array = [1, 2, 3]        # Array
let object = { a: 1, b: 2 }  # Object/Map
```

## Operators

### Arithmetic
```p#
1 + 2          # Addition
5 - 3          # Subtraction
4 * 5          # Multiplication
10 / 2         # Division
10 % 3         # Modulo
2 ** 3         # Power
```

### Comparison
```p#
1 < 2          # Less than
2 <= 2         # Less than or equal
3 > 2          # Greater than
3 >= 3         # Greater than or equal
5 == 5         # Equality
5 != 3         # Not equal
```

### Logical
```p#
true and false # Logical AND
true or false  # Logical OR
not true       # Logical NOT
```

## Control Flow

### If/Else
```p#
let age = 18

if age < 13 {
    print("Child")
} else if age < 18 {
    print("Teen")
} else {
    print("Adult")
}
```

### While Loop
```p#
let i = 0
while i < 5 {
    print(i)
    i = i + 1
}
```

### For Loop
```p#
# Iterate over array
for item in [1, 2, 3, 4, 5] {
    print(item)
}

# Iterate over string
for char in "hello" {
    print(char)
}

# Using range
for i in range(1, 10) {
    print(i)
}
```

### Break & Continue
```p#
for i in range(10) {
    if i == 3 {
        continue  # Skip to next iteration
    }
    if i == 7 {
        break     # Exit loop
    }
    print(i)
}
```

## Functions

### Define Functions
```p#
fn greet(name) {
    print("Hello, " + name)
}

greet("World")
```

### Return Values
```p#
fn add(a, b) {
    return a + b
}

let sum = add(5, 3)
print(sum)  # 8
```

### Recursion
```p#
fn factorial(n) {
    if n <= 1 {
        return 1
    }
    return n * factorial(n - 1)
}

print(factorial(5))  # 120
```

## Arrays

### Create & Access
```p#
let arr = [10, 20, 30, 40]
let first = arr[0]        # 10
let second = arr[1]       # 20
```

### Array Functions
```p#
let nums = [1, 2, 3, 4, 5]

len(nums)        # 5 - Length
reverse(nums)    # [5, 4, 3, 2, 1] - Reverse
sum(nums)        # 15 - Sum
min(nums)        # 1 - Minimum
max(nums)        # 5 - Maximum
sort(nums)       # [1, 2, 3, 4, 5] - Sort
contains(nums, 3) # true - Check if contains
join(nums, ",")   # "1,2,3,4,5" - Join to string
```

### Iterating Arrays
```p#
for item in [1, 2, 3, 4, 5] {
    print(item)
}
```

## Objects/Maps

### Create & Access
```p#
let person = {
    name: "Alice",
    age: 30,
    city: "NYC"
}

print(person.name)      # Alice
print(person["age"])    # 30
```

### Object Functions
```p#
let obj = { a: 1, b: 2, c: 3 }

keys(obj)     # ["a", "b", "c"] - Get keys
values(obj)   # [1, 2, 3] - Get values
```

### Adding Properties
```p#
let obj = { name: "Bob" }
obj.age = 25
obj["email"] = "bob@example.com"
print(obj)
```

## Strings

### Create & Concatenate
```p#
let str1 = "Hello"
let str2 = "World"
let combined = str1 + " " + str2  # "Hello World"
```

### String Functions
```p#
let text = "  Hello World  "

len(text)                    # 15 - Length
upper(text)                  # "  HELLO WORLD  " - Uppercase
lower(text)                  # "  hello world  " - Lowercase
trim(text)                   # "Hello World" - Trim whitespace
split(text, " ")             # ["", "", "Hello", "World", "", ""] - Split
contains(text, "World")      # true - Check if contains
starts_with(text, "  H")     # true - Check start
ends_with(text, "  ")        # true - Check end
replace(text, "World", "P#") # "  Hello P#  " - Replace
```

### String Indexing
```p#
let str = "hello"
print(str[0])   # "h"
print(str[1])   # "e"
```

## The Pipe Operator

The pipe operator `|` chains functions together:

```p#
# These are equivalent:
let result = upper("hello world")

result = "hello world" | upper()

# Chaining
"hello world" | upper() | print()

# With arrays
[1, 2, 3, 4, 5] | sum() | print()  # 15
```

## Built-in Functions

### I/O
```p#
print("Hello")                    # Print
echo("Hello", "World")            # Print with spaces
read_file("file.txt")             # Read file content
write_file("file.txt", "content") # Write to file
```

### Type & Inspection
```p#
type(42)                  # "number"
type("hello")             # "string"
type([1, 2, 3])           # "array"
len("hello")              # 5
len([1, 2, 3])            # 3
keys({ a: 1, b: 2 })      # ["a", "b"]
values({ a: 1, b: 2 })    # [1, 2]
```

### Math
```p#
abs(-42)       # 42 - Absolute value
sqrt(16)       # 4 - Square root
pow(2, 3)      # 8 - Power
floor(3.7)     # 3 - Floor
ceil(3.2)      # 4 - Ceiling
round(3.5)     # 4 - Round
```

### String & Array Processing
```p#
join(["a", "b", "c"], ",")    # "a,b,c"
split("a,b,c", ",")            # ["a", "b", "c"]
```

### System
```p#
exec("ls -la")           # Execute shell command
exists("file.txt")       # Check if file exists
ls()                     # List current directory
ls("/path/to/dir")       # List directory
```

### Type Conversion
```p#
to_string(42)            # "42"
to_number("42")          # 42
```

## Common Patterns

### Map/Transform
```p#
# Transform every element
for i in range(1, 6) {
    print(i * 2)  # 2, 4, 6, 8, 10
}
```

### Filter
```p#
# Filter elements
for i in range(1, 11) {
    if i % 2 == 0 {
        print(i)  # 2, 4, 6, 8, 10
    }
}
```

### Sum/Aggregate
```p#
let total = sum([1, 2, 3, 4, 5])
print(total)  # 15
```

### Check Conditions
```p#
let arr = [1, 2, 3, 4, 5]
if contains(arr, 3) {
    print("Found it!")
}
```

## Pro Tips

1. **Use pipes for readability**
   ```p#
   # Better
   "hello world" | upper() | print()
   
   # vs
   print(upper("hello world"))
   ```

2. **Combine operations**
   ```p#
   let numbers = [1, 2, 3, 4, 5]
   let total = numbers | sum() | print()
   ```

3. **Use meaningful variable names**
   ```p#
   # Good
   let user_count = len(users)
   
   # Not great
   let c = len(u)
   ```

4. **Extract repeated code into functions**
   ```p#
   fn format_output(title, value) {
       print(title + ": " + to_string(value))
   }
   ```

5. **Use objects for structured data**
   ```p#
   let person = {
       name: "Alice",
       age: 30,
       email: "alice@example.com"
   }
   ```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Variable not found | Make sure you declared it with `let` |
| Type mismatch | Check that you're using compatible types |
| Function undefined | Make sure function is defined before use |
| Array index out of bounds | Check array length with `len()` |
| Division by zero | Add a check before dividing |

---

**Happy scripting with P#!** 🎵
