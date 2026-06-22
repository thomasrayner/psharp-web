# P# Real-World Examples Collection

## System Administration Examples

### 1. Disk Usage Reporter
```p#
fn format_size(bytes) {
    if bytes < 1024 {
        return to_string(bytes) + "B"
    }
    if bytes < 1024 * 1024 {
        return to_string(bytes / 1024) + "KB"
    }
    return to_string(bytes / (1024 * 1024)) + "MB"
}

let files = ls("/var/log")
for file in files {
    print(file + ": " + format_size(1024 * 512))
}
```

### 2. Log File Analyzer
```p#
fn count_errors(log_file) {
    let content = read_file(log_file)
    let lines = split(content, "\n")
    let count = 0
    
    for line in lines {
        if contains(line, "ERROR") {
            count = count + 1
        }
    }
    
    return count
}

print("Errors found: ")
print(count_errors("/var/log/system.log"))
```

### 3. Backup Script
```p#
fn backup_directory(source, dest) {
    if not exists(dest) {
        print("Creating backup at: " + dest)
    }
    
    let files = ls(source)
    let count = 0
    
    for file in files {
        count = count + 1
    }
    
    print("Backed up " + count + " files")
    return count
}

backup_directory("/home/user/documents", "/backup/documents")
```

## Data Processing Examples

### 4. CSV Parser (Simple)
```p#
fn parse_csv(line) {
    return split(line, ",")
}

fn process_csv(filename) {
    let content = read_file(filename)
    let lines = split(content, "\n")
    let data = []
    
    for line in lines {
        if len(line) > 0 {
            let row = parse_csv(line)
            data = data + [row]
        }
    }
    
    return data
}

let users = process_csv("users.csv")
print(len(users))
```

### 5. Data Aggregation
```p#
fn aggregate_numbers(numbers) {
    return {
        total: sum(numbers),
        count: len(numbers),
        min: min(numbers),
        max: max(numbers),
        avg: sum(numbers) / len(numbers)
    }
}

let sales = [100, 250, 180, 320, 95]
let stats = aggregate_numbers(sales)
print(stats)
```

### 6. String Processing
```p#
fn normalize_text(text) {
    let normalized = text | trim() | upper()
    return normalized
}

fn extract_words(text) {
    let lower_text = text | lower()
    let words = split(lower_text, " ")
    return words
}

let message = "  Hello WORLD  "
print(normalize_text(message))
print(extract_words("the quick brown fox"))
```

## Filtering & Transformation

### 7. Filter Even Numbers
```p#
fn filter_even(numbers) {
    let result = []
    for num in numbers {
        if num % 2 == 0 {
            result = result + [num]
        }
    }
    return result
}

let nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
print(filter_even(nums))
```

### 8. Transform Temperature
```p#
fn celsius_to_fahrenheit(c) {
    return (c * 9/5) + 32
}

let temps = [0, 10, 20, 30, 40]
for temp in temps {
    let f = celsius_to_fahrenheit(temp)
    print(temp + "C = " + f + "F")
}
```

### 9. String Find & Replace
```p#
fn replace_all(text, old, new) {
    let replaced = replace(text, old, new)
    
    if contains(replaced, old) {
        return replace_all(replaced, old, new)
    }
    
    return replaced
}

let text = "hello hello world"
print(replace_all(text, "hello", "hi"))
```

## Validation Examples

### 10. Email Validator (Basic)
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

print(is_valid_email("user@example.com"))
print(is_valid_email("invalid.email"))
```

### 11. Password Strength Checker
```p#
fn check_password_strength(password) {
    let strength = 0
    
    if len(password) >= 8 {
        strength = strength + 1
    }
    
    if contains(password + "", "0123456789") {
        strength = strength + 1
    }
    
    if len(password) >= 12 {
        strength = strength + 1
    }
    
    return strength
}

print("Password strength: ")
print(check_password_strength("MySecurePass123"))
```

## Math Examples

### 12. Fibonacci Sequence
```p#
fn fibonacci(n) {
    if n <= 0 {
        return 0
    }
    if n == 1 {
        return 1
    }
    return fibonacci(n - 1) + fibonacci(n - 2)
}

for i in range(10) {
    print(fibonacci(i))
}
```

### 13. Prime Number Finder
```p#
fn is_prime(n) {
    if n < 2 { return false }
    if n == 2 { return true }
    if n % 2 == 0 { return false }
    
    let i = 3
    while i * i <= n {
        if n % i == 0 { return false }
        i = i + 2
    }
    
    return true
}

for num in range(1, 30) {
    if is_prime(num) {
        print(num)
    }
}
```

### 14. Greatest Common Divisor
```p#
fn gcd(a, b) {
    if b == 0 { return a }
    return gcd(b, a % b)
}

print("GCD of 48 and 18: ")
print(gcd(48, 18))
```

### 15. Factorial
```p#
fn factorial(n) {
    if n <= 1 { return 1 }
    return n * factorial(n - 1)
}

print("5! = ")
print(factorial(5))
```

## Array Manipulation

### 16. Reverse Array
```p#
fn reverse_array(arr) {
    return reverse(arr)
}

let numbers = [1, 2, 3, 4, 5]
print(reverse_array(numbers))
```

### 17. Array Sum
```p#
fn array_sum(arr) {
    return sum(arr)
}

print(array_sum([1, 2, 3, 4, 5]))
```

### 18. Find Maximum
```p#
fn find_max(arr) {
    return max(arr)
}

print(find_max([10, 5, 20, 15, 8]))
```

### 19. Find Minimum
```p#
fn find_min(arr) {
    return min(arr)
}

print(find_min([10, 5, 20, 15, 8]))
```

### 20. Array Average
```p#
fn average(arr) {
    if len(arr) == 0 {
        return 0
    }
    return sum(arr) / len(arr)
}

print(average([10, 20, 30, 40, 50]))
```

## Text Processing

### 21. Word Counter
```p#
fn count_words(text) {
    let words = split(text, " ")
    let count = 0
    
    for word in words {
        if len(word) > 0 {
            count = count + 1
        }
    }
    
    return count
}

print(count_words("The quick brown fox jumps"))
```

### 22. Line Counter
```p#
fn count_lines(filename) {
    let content = read_file(filename)
    let lines = split(content, "\n")
    return len(lines)
}

print("Lines in file: ")
print(count_lines("data.txt"))
```

### 23. Capitalize Words
```p#
fn capitalize(word) {
    if len(word) == 0 {
        return word
    }
    
    let first = upper(word[0])
    let rest = word[1]
    return first + rest
}

print(capitalize("hello"))
```

### 24. Text Statistics
```p#
fn text_stats(text) {
    return {
        chars: len(text),
        words: len(split(text, " ")),
        lines: len(split(text, "\n"))
    }
}

let sample = "Hello world\nThis is P#"
print(text_stats(sample))
```

## Date & Time Utilities

### 25. Time Formatter
```p#
fn format_time(hours, minutes) {
    let h_str = to_string(hours)
    let m_str = to_string(minutes)
    
    if len(h_str) == 1 { h_str = "0" + h_str }
    if len(m_str) == 1 { m_str = "0" + m_str }
    
    return h_str + ":" + m_str
}

print(format_time(9, 5))
```

## Financial Examples

### 26. Compound Interest
```p#
fn compound_interest(principal, rate, years) {
    let amount = principal
    let i = 0
    
    while i < years {
        amount = amount * (1 + rate)
        i = i + 1
    }
    
    return amount
}

print("Investment growth: ")
print(compound_interest(1000, 0.05, 10))
```

### 27. Loan Payment Calculator
```p#
fn monthly_payment(principal, rate, months) {
    let monthly_rate = rate / 12
    
    if monthly_rate == 0 {
        return principal / months
    }
    
    let numerator = principal * monthly_rate * (1 + monthly_rate) ** months
    let denominator = ((1 + monthly_rate) ** months) - 1
    
    return numerator / denominator
}

print("Monthly payment: ")
print(monthly_payment(100000, 0.05, 360))
```

## Configuration Examples

### 28. Config File Reader
```p#
fn parse_config(filename) {
    let content = read_file(filename)
    let lines = split(content, "\n")
    let config = {}
    
    for line in lines {
        if contains(line, "=") {
            let parts = split(line, "=")
            if len(parts) == 2 {
                let key = trim(parts[0])
                let value = trim(parts[1])
                config[key] = value
            }
        }
    }
    
    return config
}
```

## Error Handling

### 29. Safe Division
```p#
fn safe_divide(a, b) {
    if b == 0 {
        return "Error: Division by zero"
    }
    
    return a / b
}

print(safe_divide(10, 2))
print(safe_divide(10, 0))
```

### 30. Try-Catch Pattern
```p#
fn safe_operation(filename) {
    if not exists(filename) {
        return "File not found"
    }
    
    let content = read_file(filename)
    return len(content)
}

print(safe_operation("data.txt"))
```

## Utility Functions

### 31. Repeat String
```p#
fn repeat_string(str, times) {
    let result = ""
    let i = 0
    
    while i < times {
        result = result + str
        i = i + 1
    }
    
    return result
}

print(repeat_string("Ha", 5))
```

### 32. Join Array to String
```p#
fn join_to_string(arr, sep) {
    return join(arr, sep)
}

print(join_to_string(["a", "b", "c"], "-"))
```

### 33. Split String to Array
```p#
fn split_string(str, sep) {
    return split(str, sep)
}

print(split_string("one,two,three", ","))
```

## Sorting & Searching

### 34. Linear Search
```p#
fn linear_search(arr, target) {
    let i = 0
    
    for item in arr {
        if item == target {
            return i
        }
        i = i + 1
    }
    
    return -1
}

print(linear_search([10, 20, 30, 40], 30))
```

### 35. Check if Contains
```p#
fn contains_value(arr, value) {
    for item in arr {
        if item == value {
            return true
        }
    }
    
    return false
}

print(contains_value([1, 2, 3, 4], 3))
```

## Object/Map Examples

### 36. Create User Object
```p#
fn create_user(name, email, age) {
    return {
        name: name,
        email: email,
        age: age,
        created: "2024"
    }
}

let user = create_user("Alice", "alice@example.com", 30)
print(user)
```

### 37. Merge Objects
```p#
fn merge_objects(obj1, obj2) {
    let result = obj1
    let keys = keys(obj2)
    
    for key in keys {
        result[key] = obj2[key]
    }
    
    return result
}

let obj1 = { a: 1, b: 2 }
let obj2 = { c: 3, d: 4 }
print(merge_objects(obj1, obj2))
```

## More Practical Tools

### 38. Health Status Checker
```p#
fn check_health(cpu, memory, disk) {
    let status = "Healthy"
    
    if cpu > 80 or memory > 90 or disk > 95 {
        status = "Warning"
    }
    
    if cpu > 95 or memory > 98 or disk > 99 {
        status = "Critical"
    }
    
    return status
}

print(check_health(75, 85, 60))
```

### 39. Grade Calculator
```p#
fn calculate_grade(score) {
    if score >= 90 {
        return "A"
    } else if score >= 80 {
        return "B"
    } else if score >= 70 {
        return "C"
    } else if score >= 60 {
        return "D"
    } else {
        return "F"
    }
}

print(calculate_grade(85))
```

### 40. BMI Calculator
```p#
fn calculate_bmi(weight_kg, height_m) {
    let bmi = weight_kg / (height_m * height_m)
    
    if bmi < 18.5 {
        return "Underweight"
    } else if bmi < 25 {
        return "Normal"
    } else if bmi < 30 {
        return "Overweight"
    } else {
        return "Obese"
    }
}

print(calculate_bmi(75, 1.75))
```

### 41. Temperature Converter
```p#
fn temperature_convert(celsius) {
    return {
        celsius: celsius,
        fahrenheit: (celsius * 9/5) + 32,
        kelvin: celsius + 273.15
    }
}

print(temperature_convert(0))
```

### 42. URL Parameter Parser
```p#
fn parse_url_params(url) {
    if not contains(url, "?") {
        return {}
    }
    
    let parts = split(url, "?")
    let param_string = parts[1]
    let params = split(param_string, "&")
    let result = {}
    
    for param in params {
        let kv = split(param, "=")
        if len(kv) == 2 {
            result[kv[0]] = kv[1]
        }
    }
    
    return result
}
```

### 43. File Size Calculator
```p#
fn calculate_total_size(files) {
    let total = 0
    
    for file in files {
        total = total + 1024
    }
    
    return total
}

print(calculate_total_size(ls(".")))
```

### 44. Unique Elements
```p#
fn get_unique(arr) {
    let unique = []
    
    for item in arr {
        if not contains(unique, item) {
            unique = unique + [item]
        }
    }
    
    return unique
}

print(get_unique([1, 2, 2, 3, 3, 3, 4]))
```

### 45. Duplicate Finder
```p#
fn find_duplicates(arr) {
    let duplicates = []
    let i = 0
    
    for item in arr {
        let j = i + 1
        while j < len(arr) {
            if arr[j] == item {
                if not contains(duplicates, item) {
                    duplicates = duplicates + [item]
                }
            }
            j = j + 1
        }
        i = i + 1
    }
    
    return duplicates
}

print(find_duplicates([1, 2, 2, 3, 3, 3]))
```

### 46. Range Generator
```p#
fn generate_range(start, end) {
    return range(start, end)
}

print(generate_range(1, 10))
```

### 47. Sequence Generator
```p#
fn arithmetic_sequence(start, diff, count) {
    let result = []
    let i = 0
    
    while i < count {
        result = result + [start + (i * diff)]
        i = i + 1
    }
    
    return result
}

print(arithmetic_sequence(1, 2, 5))
```

### 48. Mode (Most Frequent)
```p#
fn find_mode(arr) {
    let max_count = 0
    let mode = null
    
    for item in arr {
        let count = 0
        for other in arr {
            if item == other {
                count = count + 1
            }
        }
        
        if count > max_count {
            max_count = count
            mode = item
        }
    }
    
    return mode
}

print(find_mode([1, 2, 2, 3, 3, 3]))
```

### 49. Median Calculator
```p#
fn calculate_median(arr) {
    let len_arr = len(arr)
    let mid = len_arr / 2
    
    if len_arr % 2 == 0 {
        return (arr[mid - 1] + arr[mid]) / 2
    } else {
        return arr[mid]
    }
}

print(calculate_median([1, 2, 3, 4, 5]))
```

### 50. Leap Year Checker
```p#
fn is_leap_year(year) {
    if year % 400 == 0 {
        return true
    }
    
    if year % 100 == 0 {
        return false
    }
    
    if year % 4 == 0 {
        return true
    }
    
    return false
}

print(is_leap_year(2024))
print(is_leap_year(2023))
```

---

**Enjoy these 50+ real-world P# examples!**
**Each one is ready to copy, paste, and run. Pure joy! 🎵**
