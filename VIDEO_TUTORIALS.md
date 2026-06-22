# P# Video Tutorial Scripts

## Tutorial 1: Getting Started with P# (3:45 min)

**INTRO (0:00-0:15)**

[Visual: Purple gradient background, animated P# logo bounces in]

**Host:** "Hey there! Ready to write shell scripts with pure joy? Welcome to P#, the PowerShell replacement that'll make you smile. I'm excited to show you how to get started in just a few minutes."

---

**SECTION 1: What is P#? (0:15-0:45)**

[Visual: Side-by-side comparison - traditional shell vs P#]

**Host:** "P# is a modern scripting language built with Rust. It runs on Linux, Mac, and Windows. Think of it as a spiritual successor to PowerShell, but lighter, faster, and infinitely more joyful."

[Show code snippets floating across screen]

**Host:** "It's got all the power you need: variables, functions, arrays, objects, and tons of built-in tools. But here's the kicker – the syntax is so clean, so intuitive, you'll forget you're even scripting."

---

**SECTION 2: Installation (0:45-1:30)**

[Visual: Terminal showing git clone and cargo build]

**Host:** "Installation is dead simple. Head to github.com/thomasrayner/psharp, clone the repo, and run cargo build. Takes about a minute."

[Terminal output scrolling]

**Host:** "Or if you prefer, grab a pre-built binary from the releases page. Then you're ready to rock."

[Show psharp binary being executed]

---

**SECTION 3: Your First Script (1:30-3:00)**

[Visual: Editor showing code, then execution]

**Host:** "Let's write your first P# program. Open your favorite editor and type this:"

```p#
let greeting = "Hello, P#!"
print(greeting)
```

**Host:** "Save it as hello.ps and run it with `psharp hello.ps`. Boom. You just wrote your first P# script."

[Show output on screen: "Hello, P#!"]

**Host:** "Now let's get a little fancier. Variables, loops, and functions are all built in:"

```p#
fn greet(name) {
    return "Welcome, " + name
}

for i in range(1, 4) {
    print(greet("Friend " + i))
}
```

[Show execution with output]

**Host:** "See how clean that is? No weird syntax, just plain logic."

---

**SECTION 4: REPL Mode (3:00-3:45)**

[Visual: Interactive terminal session]

**Host:** "P# also has an interactive REPL. Just run `psharp` with no arguments."

[Show REPL prompt]

**Host:** "Now you can type commands and see results instantly. Perfect for experimenting and learning."

[Show typing in REPL, executing commands]

**Host:** "Type `let x = 5`, press Enter. Type `x * 2`, press Enter. Instant feedback."

---

**OUTRO (3:45-3:50)**

[Visual: P# logo with heart icon]

**Host:** "That's it! You're now ready to start scripting with P#. Check out our docs at psharp.dev for more examples and tutorials. Happy coding! 🎵"

[Fade to black with social links]

---

## Tutorial 2: Arrays and Data Processing (4:20 min)

**INTRO (0:00-0:15)**

**Host:** "Arrays are the backbone of data processing. Let's master them in P#!"

---

**SECTION 1: Creating and Accessing Arrays (0:15-1:00)**

```p#
let numbers = [1, 2, 3, 4, 5]
print(numbers)           # [1, 2, 3, 4, 5]

let first = numbers[0]   # 1
let last = numbers[4]    # 5

print("First: " + first)
print("Last: " + last)
```

**Host:** "Arrays are ordered lists. Access elements by their index, starting at zero. Simple as that."

---

**SECTION 2: Built-in Array Functions (1:00-2:30)**

```p#
let data = [5, 2, 8, 1, 9]

print("Original: " + data)
print("Sorted: " + sort(data))
print("Reversed: " + reverse(data))
print("Length: " + len(data))
print("Sum: " + sum(data))
print("Min: " + min(data))
print("Max: " + max(data))

# Check if contains
if contains(data, 8) {
    print("Found 8!")
}
```

**Host:** "P# gives you all the tools you need. Sorting, reversing, summing, finding min/max. No need to reinvent the wheel."

---

**SECTION 3: Iterating and Transforming (2:30-3:45)**

```p#
let nums = [1, 2, 3, 4, 5]

# Simple iteration
for num in nums {
    print("Number: " + num)
}

# Transforming with loops
for num in nums {
    let squared = num * num
    print(num + " squared is " + squared)
}

# Filtering
for num in nums {
    if num % 2 == 0 {
        print("Even: " + num)
    }
}
```

**Host:** "Loops are your friends. Transform data, filter, aggregate – all with clean, readable code."

---

**SECTION 4: Practical Example (3:45-4:20)**

```p#
# Calculate statistics
let sales = [100, 250, 180, 320, 95, 215]

print("Total Sales: " + sum(sales))
print("Average: " + (sum(sales) / len(sales)))
print("Best Day: " + max(sales))
print("Worst Day: " + min(sales))

# Find days above average
let avg = sum(sales) / len(sales)
print("Above average days:")
for sale in sales {
    if sale > avg {
        print("  " + sale)
    }
}
```

**Host:** "Real-world data processing made simple. Arrays are powerful, and P# makes them a joy to work with."

---

**OUTRO (4:20-4:25)**

**Host:** "Master arrays, master P#! Next up: functions and objects. Stay tuned! 🎵"

---

## Tutorial 3: Functions That Do Amazing Things (4:15 min)

**INTRO (0:00-0:20)**

**Host:** "Functions are the building blocks of great code. Learn to write them in P# and you'll become unstoppable."

---

**SECTION 1: Your First Function (0:20-1:00)**

```p#
fn add(a, b) {
    return a + b
}

let result = add(5, 3)
print(result)  # 8
```

**Host:** "Functions are easy. Define with `fn`, give it a name, parameters, and a body. Call it anytime."

---

**SECTION 2: Multiple Parameters (1:00-2:00)**

```p#
fn greet(name, title) {
    return "Hello, " + title + " " + name
}

print(greet("Alice", "Dr."))
print(greet("Bob", "Mr."))

fn calculate_total(price, quantity, tax_rate) {
    let subtotal = price * quantity
    let tax = subtotal * tax_rate
    return subtotal + tax
}

print(calculate_total(10, 5, 0.1))
```

**Host:** "Functions with multiple parameters let you build complex logic piece by piece."

---

**SECTION 3: Conditional Logic (2:00-3:00)**

```p#
fn age_category(age) {
    if age < 13 {
        return "Child"
    } else if age < 18 {
        return "Teen"
    } else if age < 65 {
        return "Adult"
    } else {
        return "Senior"
    }
}

print(age_category(10))  # Child
print(age_category(25))  # Adult
print(age_category(70))  # Senior
```

**Host:** "Use conditionals inside functions to make decisions based on input."

---

**SECTION 4: Recursion and Loops (3:00-3:45)**

```p#
# Recursive function
fn factorial(n) {
    if n <= 1 {
        return 1
    }
    return n * factorial(n - 1)
}

print(factorial(5))  # 120

# Function with loop
fn sum_to(n) {
    let total = 0
    let i = 1
    while i <= n {
        total = total + i
        i = i + 1
    }
    return total
}

print(sum_to(10))  # 55
```

**Host:** "Functions can call themselves (recursion) or use loops. The power is in your hands."

---

**SECTION 5: Practical Example (3:45-4:15)**

```p#
fn is_valid_email(email) {
    if not contains(email, "@") {
        return false
    }
    let parts = split(email, "@")
    if len(parts) != 2 {
        return false
    }
    return len(parts[0]) > 0 and len(parts[1]) > 0
}

print(is_valid_email("alice@example.com"))    # true
print(is_valid_email("invalid.email"))         # false
```

**Host:** "Here's a real example: email validation. Combine strings, conditionals, and logic to solve real problems."

---

**OUTRO (4:15-4:20)**

**Host:** "Functions unlock endless possibilities. You're ready for anything. Keep learning! 🎵"

---

## Tutorial 4: Working with Objects (3:50 min)

**INTRO (0:00-0:15)**

**Host:** "Objects let you organize data in meaningful ways. Let's dive in!"

---

**SECTION 1: Creating Objects (0:15-1:00)**

```p#
let person = {
    name: "Alice",
    age: 30,
    city: "New York"
}

print(person)
print(person.name)      # Alice
print(person["age"])    # 30
```

**Host:** "Objects are key-value pairs. Define them with curly braces, access with dot notation or brackets."

---

**SECTION 2: Modifying Objects (1:00-1:45)**

```p#
let user = {
    name: "Bob",
    email: "bob@example.com"
}

# Add new property
user.age = 25
user["status"] = "active"

# Update existing
user.name = "Robert"

print(user)
```

**Host:** "Objects are flexible. Add, update, and modify properties on the fly."

---

**SECTION 3: Object Functions (1:45-2:45)**

```p#
let product = {
    name: "Laptop",
    price: 999,
    stock: 15,
    category: "Electronics"
}

# Get all keys and values
let keys_list = keys(product)
let values_list = values(product)

print("Keys: " + keys_list)
print("Values: " + values_list)

# Iterate through properties
for key in keys(product) {
    print(key + ": " + product[key])
}
```

**Host:** "Use keys() and values() to introspect objects. Perfect for iteration and processing."

---

**SECTION 4: Practical Example (2:45-3:50)**

```p#
# Create a user profile system
fn create_user(name, email, role) {
    return {
        name: name,
        email: email,
        role: role,
        created: "2024",
        active: true
    }
}

fn display_user(user) {
    print("=== User Profile ===")
    print("Name: " + user.name)
    print("Email: " + user.email)
    print("Role: " + user.role)
    print("Active: " + user.active)
}

let user1 = create_user("Alice", "alice@company.com", "Admin")
display_user(user1)
```

**Host:** "Objects shine when combined with functions. Create structured data and pass it around with ease."

---

**OUTRO (3:50-3:55)**

**Host:** "Objects are your secret weapon for organizing complex data. Go build amazing things! 🎵"

---

## Tutorial 5: Real-World Shell Script (5:20 min)

**INTRO (0:00-0:20)**

**Host:** "Now let's put it all together. I'll show you a real-world shell script that actually does something useful."

---

**SECTION 1: The Problem (0:20-0:50)**

**Host:** "Imagine you need to analyze log files, find errors, and generate a report. Here's how you'd do it in P#:"

---

**SECTION 2: Reading and Parsing (0:50-2:00)**

```p#
fn read_log_file(filename) {
    let content = read_file(filename)
    let lines = split(content, "\n")
    return lines
}

fn parse_log_entry(line) {
    # Simple parsing: "2024-01-01 ERROR message"
    if len(line) > 0 {
        let parts = split(line, " ")
        if len(parts) > 2 {
            return {
                date: parts[0],
                level: parts[1],
                message: parts[2]
            }
        }
    }
    return null
}

let lines = read_log_file("system.log")
print("Total lines: " + len(lines))
```

**Host:** "First, read the file and parse each line into structured data."

---

**SECTION 3: Analysis (2:00-3:30)**

```p#
fn analyze_logs(filename) {
    let lines = read_log_file(filename)
    let errors = 0
    let warnings = 0
    let info = 0
    
    for line in lines {
        if contains(line, "ERROR") {
            errors = errors + 1
        } else if contains(line, "WARNING") {
            warnings = warnings + 1
        } else if contains(line, "INFO") {
            info = info + 1
        }
    }
    
    return {
        errors: errors,
        warnings: warnings,
        info: info,
        total: len(lines)
    }
}

let stats = analyze_logs("system.log")
print("=== Log Analysis ===")
print("Errors: " + stats.errors)
print("Warnings: " + stats.warnings)
print("Info: " + stats.info)
print("Total: " + stats.total)
```

**Host:** "Count errors, warnings, and info messages. Simple counting, big impact."

---

**SECTION 4: Report Generation (3:30-4:45)**

```p#
fn generate_report(filename) {
    let stats = analyze_logs(filename)
    
    # Build report
    let report = "=== System Log Report ===\n"
    report = report + "Date: 2024-01-15\n"
    report = report + "File: " + filename + "\n\n"
    report = report + "Statistics:\n"
    report = report + "  Total entries: " + stats.total + "\n"
    report = report + "  Errors: " + stats.errors + "\n"
    report = report + "  Warnings: " + stats.warnings + "\n"
    report = report + "  Info: " + stats.info + "\n\n"
    
    # Recommendations
    if stats.errors > 10 {
        report = report + "⚠️  WARNING: High error count detected!\n"
    } else {
        report = report + "✓ System appears healthy.\n"
    }
    
    return report
}

let report = generate_report("system.log")
print(report)

# Optionally save to file
write_file("report.txt", report)
```

**Host:** "Generate a professional report and save it to a file. You just built a real tool!"

---

**OUTRO (4:45-5:20)**

**Host:** "That's a complete real-world script – reading files, analyzing data, generating reports. You can do this with P#. Create system monitoring scripts, data processors, automation tools. The possibilities are endless. Start building! 🎵"

[Show all five scripts working together on screen with beautiful output formatting]

---

## Tutorial 6: Tips & Tricks (3:35 min)

**INTRO (0:00-0:15)**

**Host:** "Want to write better P# code? Here are my favorite tips and tricks."

---

**TIP 1: Use the Pipe Operator (0:15-1:00)**

```p#
# Instead of:
let result = upper("hello world")

# Use pipes:
result = "hello world" | upper()

# Chain them:
"hello world" | upper() | print()

# With arrays:
[1, 2, 3, 4, 5] | sum() | print()  # 15
```

**Host:** "The pipe operator makes code flow naturally left to right. Use it!"

---

**TIP 2: Extract Repeated Logic (1:00-1:45)**

```p#
# Bad: Repeated code
print("User: " + user1)
print("Admin: " + admin1)
print("Guest: " + guest1)

# Good: Use a function
fn format_role(name, role) {
    return role + ": " + name
}

print(format_role(user1, "User"))
print(format_role(admin1, "Admin"))
print(format_role(guest1, "Guest"))
```

**Host:** "If you write the same code twice, make it a function."

---

**TIP 3: Use Objects for Structured Data (1:45-2:30)**

```p#
# Bad: Separate variables
let user_name = "Alice"
let user_age = 30
let user_email = "alice@example.com"

# Good: One object
let user = {
    name: "Alice",
    age: 30,
    email: "alice@example.com"
}

# Pass it around easily
fn send_welcome(user) {
    print("Welcome, " + user.name)
}

send_welcome(user)
```

**Host:** "Objects keep related data together. Much cleaner."

---

**TIP 4: Error Handling (2:30-3:15)**

```p#
fn safe_divide(a, b) {
    if b == 0 {
        return "Error: Division by zero"
    }
    return a / b
}

print(safe_divide(10, 2))   # 5
print(safe_divide(10, 0))   # Error: Division by zero

# Check before operations
fn process_file(filename) {
    if not exists(filename) {
        return "File not found"
    }
    return read_file(filename)
}
```

**Host:** "Always check before you assume. Guard clauses prevent bugs."

---

**OUTRO (3:15-3:35)**

**Host:** "These tips will level up your P# game. Write cleaner code, fewer bugs, more joy. Keep coding! 🎵"

---

These scripts are ready for video production and provide a complete learning path for P# users!
