# Chapter 2: Variables and Data Types - The Building Blocks of PHP

## What's in a Variable?

Remember when you were in algebra class and your teacher wrote `x = 5` on the board? Variables in programming are similar, except instead of just numbers, they can hold text, dates, entire database records, or even other variables. They're like labeled boxes where you store information for later use.

In PHP, variables are easy to spot—they always start with a dollar sign (`$`). This might seem weird at first, but you'll quickly appreciate how easy it makes scanning code. You can immediately spot what's a variable and what's not.

```php
<?php
$age = 25;
$name = "Alice";
$is_student = true;
$bank_balance = -43.50;  // We've all been there
$meaning_of_life = null; // Still searching...
?>
```

### The Rules of Variable Naming

PHP is pretty relaxed about variable names, but there are rules:

1. **Must start with a letter or underscore** (after the `$`)
2. **Can contain letters, numbers, and underscores**
3. **Case-sensitive** (`$name` and `$Name` are different variables)
4. **Can't contain spaces or special characters** (except underscore)

```php
<?php
// Valid variable names
$firstName = "John";
$first_name = "John";
$_private = "secret";
$variable2 = "second";
$reallyLongVariableNameThatGoesOnForever = "why though?";

// Invalid variable names (these will cause errors)
// $2fast2furious = "error";  // Can't start with number
// $my-variable = "error";    // Hyphens not allowed
// $my variable = "error";    // Spaces not allowed
// $my.variable = "error";    // Dots not allowed
?>
```

### Variable Variables (Yes, That's a Thing)

One of PHP's party tricks is "variable variables." You can use the value of one variable as the name of another variable. It's like inception for variables:

```php
<?php
$animal = "cat";
$$animal = "Whiskers";  // This creates a variable called $cat

echo $cat;  // Outputs: Whiskers

// This is actually useful sometimes
$field_name = "email";
$$field_name = "user@example.com";
echo $email;  // Outputs: user@example.com

// But please use this power responsibly
// Your future self will thank you
?>
```

## PHP's Data Types: The Magnificent Eight

PHP has eight primitive data types, divided into three categories. Don't worry about memorizing these—PHP handles type conversion so smoothly you barely need to think about it (which is both wonderful and occasionally terrifying).

### Scalar Types (The Simple Ones)

#### 1. Boolean (bool)
The simplest type—either `true` or `false`. Like a light switch, it's either on or off.

```php
<?php
$is_logged_in = true;
$has_permission = false;
$file_exists = file_exists("important.txt");  // Returns true or false

// These all evaluate to false in PHP (the "falsy" values)
$false = false;
$zero = 0;
$zero_float = 0.0;
$empty_string = "";
$string_zero = "0";
$empty_array = [];
$null = null;

// Everything else is true (including these surprising ones)
$negative = -1;        // true (any non-zero number)
$string = "false";     // true (non-empty string)
$spaces = "   ";       // true (spaces count as content)
$array = [false];      // true (non-empty array)

// Common gotcha
if ("false") {
    echo "This will print!";  // The string "false" is truthy!
}
?>
```

#### 2. Integer (int)
Whole numbers, positive or negative. In PHP, integers can be huge—the limit depends on your system, but it's typically ±9,223,372,036,854,775,807 on 64-bit systems. That's nine quintillion. If you need bigger numbers than that, we need to talk about your project.

```php
<?php
$age = 30;
$temperature = -5;
$population = 7800000000;

// Different number formats
$decimal = 255;
$octal = 0377;        // Starts with 0
$hexadecimal = 0xFF;  // Starts with 0x
$binary = 0b11111111; // Starts with 0b

echo $decimal;     // 255
echo $octal;       // 255
echo $hexadecimal; // 255
echo $binary;      // 255

// Integer overflow - PHP converts to float automatically
$big_number = PHP_INT_MAX;
$too_big = $big_number + 1;  // Becomes a float
var_dump($too_big);  // float(9.223372036854776E+18)
?>
```

#### 3. Float (floating point numbers, aka double)
Numbers with decimal points. Fair warning: floats can be weird due to how computers store them. Never use floats for money calculations—use integers (store cents, not dollars) or use a proper money library.

```php
<?php
$pi = 3.14159;
$price = 19.99;
$scientific = 1.2e3;  // 1200 in scientific notation
$tiny = 2E-10;        // 0.0000000002

// The classic float precision problem
$a = 0.1 + 0.2;
echo $a;  // 0.3 right?
echo ($a === 0.3) ? "Equal" : "Not equal";  // Not equal!
// Why? Because 0.1 + 0.2 = 0.30000000000000004 in binary

// Never compare floats directly
// Do this instead:
$epsilon = 0.00001;
if (abs($a - 0.3) < $epsilon) {
    echo "Close enough for government work";
}

// Money calculation anti-pattern (DON'T DO THIS)
$price = 19.99;
$tax = $price * 0.08;
$total = $price + $tax;  // Might not be what you expect

// Better approach: use cents
$price_cents = 1999;
$tax_cents = (int)($price_cents * 0.08);
$total_cents = $price_cents + $tax_cents;
$total_dollars = $total_cents / 100;
?>
```

#### 4. String
Text data. In PHP, strings can be created in four different ways, each with its own superpowers.

```php
<?php
// Single quotes - What you see is what you get (almost)
$simple = 'Just plain text';
$with_quote = 'It\'s escaped';  // Escape single quotes with backslash
$literal = 'Variables like $name are NOT parsed';

// Double quotes - PHP processes these
$name = "World";
$greeting = "Hello, $name!";  // Variables are parsed
$with_escapes = "Line 1\nLine 2\tTabbed";  // Escape sequences work
$complex = "The value is {$array['key']}";  // Complex expressions

// Heredoc - Like double quotes but for multiple lines
$html = <<<HTML
<div class="greeting">
    <h1>Hello, $name!</h1>
    <p>Welcome to our site.</p>
</div>
HTML;

// Nowdoc - Like single quotes for multiple lines
$code = <<<'CODE'
$variable = 'This $variable won\'t be parsed';
echo "It's treated as literal text";
CODE;

// String concatenation
$first = "Hello";
$second = "World";
$combined = $first . " " . $second;  // "Hello World"
$combined .= "!";  // "Hello World!"

// Some useful string functions (PHP has hundreds)
$text = "  PHP is fun!  ";
echo strlen($text);           // 15 (length)
echo trim($text);             // "PHP is fun!" (no spaces)
echo strtoupper($text);       // "  PHP IS FUN!  "
echo str_replace("fun", "awesome", $text);  // "  PHP is awesome!  "
echo substr($text, 2, 7);    // "PHP is"
?>
```

### Compound Types

#### 5. Array
Arrays in PHP are incredibly flexible. They're actually ordered maps, which means they can act as lists, hash tables, dictionaries, collections, stacks, queues, and more. This flexibility is one of PHP's greatest strengths.

```php
<?php
// Indexed array (traditional)
$fruits = ["apple", "banana", "cherry"];
$old_syntax = array("apple", "banana", "cherry");  // Pre-PHP 5.4

// Accessing elements
echo $fruits[0];  // "apple"
echo $fruits[2];  // "cherry"

// Associative array (hash/dictionary)
$person = [
    "name" => "Alice",
    "age" => 30,
    "email" => "alice@example.com"
];

echo $person["name"];  // "Alice"
$person["age"] = 31;   // Happy birthday!

// Mixed arrays (PHP doesn't judge)
$mixed = [
    "first",
    "name" => "Bob",
    "third",
    42,
    "nested" => ["a", "b", "c"]
];

// Multidimensional arrays
$matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];
echo $matrix[1][2];  // 6

// Dynamic arrays (they grow as needed)
$tasks = [];
$tasks[] = "Write code";      // Index 0
$tasks[] = "Test code";        // Index 1
$tasks[] = "Debug code";       // Index 2
$tasks["priority"] = "high";  // Mixed indexes!

// Useful array functions (there are 80+ of them)
$numbers = [3, 1, 4, 1, 5, 9, 2, 6];
sort($numbers);                        // Sorts in place
$unique = array_unique($numbers);      // Remove duplicates
$sum = array_sum($numbers);            // Add them up
$has_five = in_array(5, $numbers);     // Check existence
$first_three = array_slice($numbers, 0, 3);  // Get subset

// Array destructuring (PHP 7.1+)
[$first, $second, $third] = $fruits;
["name" => $userName, "age" => $userAge] = $person;
?>
```

#### 6. Object
Objects are instances of classes. We'll dive deep into object-oriented programming later, but here's a taste:

```php
<?php
// Simple object using stdClass
$user = new stdClass();
$user->name = "Charlie";
$user->email = "charlie@example.com";

// Converting arrays to objects
$array = ["name" => "David", "age" => 25];
$object = (object) $array;
echo $object->name;  // "David"

// Real-world example (preview of OOP)
class Task {
    public $title;
    public $completed = false;

    public function __construct($title) {
        $this->title = $title;
    }

    public function complete() {
        $this->completed = true;
    }
}

$task = new Task("Learn PHP");
$task->complete();
echo $task->completed ? "Done!" : "Not yet...";
?>
```

### Special Types

#### 7. NULL
The absence of a value. It's like an empty box that doesn't even have air in it.

```php
<?php
$nothing = null;
$not_set;  // Warning: undefined variable (becomes null)
$explicitly_null = NULL;  // Case-insensitive

// Checking for null
if (is_null($nothing)) {
    echo "It's null";
}

if ($nothing === null) {  // Strict comparison
    echo "Definitely null";
}

// Null coalescing operator (PHP 7+) - super useful!
$username = $_GET['user'] ?? 'guest';  // Use 'guest' if not set
$config = $settings['config'] ?? $defaults['config'] ?? [];

// Null coalescing assignment (PHP 7.4+)
$config ??= loadDefaultConfig();  // Only loads if $config is null
?>
```

#### 8. Resource
A special type that holds references to external resources like file handles, database connections, or image resources. You can't create these directly—PHP functions create them for you.

```php
<?php
// File resource
$file = fopen("data.txt", "r");
if ($file) {
    $line = fgets($file);
    fclose($file);  // Always clean up resources
}

// Database resource (old MySQL, don't use this anymore)
// $connection = mysql_connect("localhost", "user", "pass");

// Modern approach uses objects (PDO/mysqli)
$pdo = new PDO("mysql:host=localhost;dbname=test", "user", "pass");
// This is actually an object, not a resource
?>
```

## Type Juggling: PHP's Magic Trick

PHP is "dynamically typed," which means variables can change types on the fly. PHP will automatically convert between types as needed. This is called "type juggling," and it's both a blessing and a curse.

```php
<?php
$number = "5";        // String
$result = $number + 3;  // PHP converts string to int
echo $result;         // 8

// More examples of automatic conversion
echo "3" * "2";       // 6 (strings to integers)
echo "10.5" + "0.5";  // 11 (strings to floats)
echo 1 + "2 apples";  // 3 (PHP uses the numeric part)
echo "apples" + 3;    // 3 (non-numeric string becomes 0)

// The infamous PHP type comparisons
var_dump("5" == 5);   // true (loose comparison)
var_dump("5" === 5);  // false (strict comparison)
var_dump(0 == false); // true
var_dump(0 === false); // false

// This is why we use strict comparison
if ("0" == false) {
    echo "This prints (loose)";
}
if ("0" === false) {
    echo "This doesn't print (strict)";
}

// Type casting - taking control
$string = "123";
$int = (int) $string;      // 123
$float = (float) $string;  // 123.0
$bool = (bool) $string;    // true

$number = 456;
$string = (string) $number;  // "456"
$array = (array) $number;    // [456]

// Gotchas with type juggling
echo "10" + "20.5";        // 30.5 (math)
echo "10" . "20.5";        // "1020.5" (concatenation)

$foo = 1 + "10.5 liters";  // 11.5 (with warning)
$bar = "10.5 liters" + 1;  // 11.5 (with warning)
?>
```

## Type Declarations: PHP Grows Up

Starting with PHP 7, you can declare types for function parameters and return values. This helps catch bugs early and makes code more self-documenting.

```php
<?php
// Without type declarations (PHP 5 style)
function addOld($a, $b) {
    return $a + $b;
}

// With type declarations (PHP 7+ style)
function add(int $a, int $b): int {
    return $a + $b;
}

// This works
echo add(5, 3);  // 8

// This also works (type juggling)
echo add("5", "3");  // 8

// Strict types mode (put at the very top of the file)
declare(strict_types=1);

function multiply(float $a, float $b): float {
    return $a * $b;
}

// Now this would cause an error in strict mode
// multiply("5", "3");  // TypeError!

// Union types (PHP 8+)
function processValue(int|float $value): int|float {
    return $value * 2;
}

// Nullable types
function getName(?string $name): string {
    return $name ?? "Anonymous";
}

echo getName(null);      // "Anonymous"
echo getName("Alice");   // "Alice"
?>
```

## Constants: Variables That Don't Vary

Sometimes you need values that never change. That's what constants are for.

```php
<?php
// Old style (still works)
define("PI", 3.14159);
define("SITE_NAME", "My Awesome Site");

// New style (PHP 5.3+)
const MAX_UPLOAD_SIZE = 5242880;  // 5MB in bytes
const STATUS_ACTIVE = 'active';

// Using constants
echo PI * 2;  // 6.28318
echo "Welcome to " . SITE_NAME;

// Class constants (preview)
class User {
    const STATUS_ACTIVE = 1;
    const STATUS_INACTIVE = 0;
    const STATUS_BANNED = -1;
}

echo User::STATUS_ACTIVE;  // 1

// Magic constants (PHP provides these)
echo __FILE__;     // Current file path
echo __DIR__;      // Current directory
echo __LINE__;     // Current line number
echo __FUNCTION__; // Current function name
echo __CLASS__;    // Current class name

// Checking if a constant exists
if (defined('PI')) {
    echo "PI is defined";
}
?>
```

## Variable Scope: Where Variables Live and Die

Understanding scope is crucial. It determines where variables can be accessed.

```php
<?php
$global_var = "I'm global";

function testScope() {
    $local_var = "I'm local";
    echo $local_var;  // Works
    // echo $global_var;  // Undefined variable error!

    // Accessing global variables (don't do this often)
    global $global_var;
    echo $global_var;  // Now it works

    // Alternative way
    echo $GLOBALS['global_var'];
}

// Function parameters create local scope
function greet($name) {  // $name is local to this function
    $greeting = "Hello, $name!";  // $greeting is also local
    return $greeting;
}

// Block scope doesn't exist in PHP (unlike JavaScript)
if (true) {
    $created_in_if = "I exist";
}
echo $created_in_if;  // This works! Variable survives the if block

// Loop variables persist
for ($i = 0; $i < 3; $i++) {
    $loop_var = $i;
}
echo $i;        // 3 (still exists)
echo $loop_var; // 2 (still exists)

// Static variables - they remember!
function counter() {
    static $count = 0;
    $count++;
    return $count;
}

echo counter();  // 1
echo counter();  // 2
echo counter();  // 3
?>
```

## Superglobals: The VIPs of PHP Variables

PHP provides several predefined variables that are available everywhere. These are called superglobals:

```php
<?php
// $_GET - Data from URL parameters
// URL: example.com/page.php?name=Alice&age=30
echo $_GET['name'];  // "Alice"
echo $_GET['age'];   // "30"

// $_POST - Data from form submissions
// From: <form method="post"><input name="username"></form>
echo $_POST['username'];

// $_SESSION - User session data
session_start();
$_SESSION['user_id'] = 123;
$_SESSION['cart'] = ['item1', 'item2'];

// $_COOKIE - Cookie values
echo $_COOKIE['preferences'];

// $_SERVER - Server and environment info
echo $_SERVER['REQUEST_METHOD'];  // "GET" or "POST"
echo $_SERVER['HTTP_HOST'];       // "example.com"
echo $_SERVER['REQUEST_URI'];     // "/page.php?id=5"
echo $_SERVER['HTTP_USER_AGENT']; // Browser info

// $_FILES - Uploaded file information
// From: <form enctype="multipart/form-data">
$uploaded_file = $_FILES['avatar']['tmp_name'];

// $_ENV - Environment variables
echo $_ENV['PATH'];

// $GLOBALS - All global variables
$GLOBALS['my_var'] = 'value';
?>
```

## Practical Examples: Putting It All Together

Let's build something real to see these concepts in action:

```php
<?php
// A simple user registration validator

function validateRegistration($data) {
    $errors = [];

    // Check username
    $username = trim($data['username'] ?? '');
    if (strlen($username) < 3) {
        $errors[] = "Username must be at least 3 characters";
    }

    // Check email
    $email = filter_var($data['email'] ?? '', FILTER_VALIDATE_EMAIL);
    if (!$email) {
        $errors[] = "Invalid email address";
    }

    // Check age
    $age = filter_var($data['age'] ?? 0, FILTER_VALIDATE_INT, [
        'options' => ['min_range' => 13, 'max_range' => 120]
    ]);
    if (!$age) {
        $errors[] = "Age must be between 13 and 120";
    }

    // Check password
    $password = $data['password'] ?? '';
    if (strlen($password) < 8) {
        $errors[] = "Password must be at least 8 characters";
    }

    // Check if passwords match
    $confirm = $data['confirm_password'] ?? '';
    if ($password !== $confirm) {
        $errors[] = "Passwords don't match";
    }

    // Return results
    if (empty($errors)) {
        return [
            'valid' => true,
            'data' => [
                'username' => $username,
                'email' => $email,
                'age' => $age,
                'password_hash' => password_hash($password, PASSWORD_DEFAULT)
            ]
        ];
    } else {
        return [
            'valid' => false,
            'errors' => $errors
        ];
    }
}

// Test the function
$test_data = [
    'username' => 'alice',
    'email' => 'alice@example.com',
    'age' => '25',  // Note: string, will be converted
    'password' => 'securepass123',
    'confirm_password' => 'securepass123'
];

$result = validateRegistration($test_data);
if ($result['valid']) {
    echo "Registration successful!\n";
    print_r($result['data']);
} else {
    echo "Registration failed:\n";
    foreach ($result['errors'] as $error) {
        echo "- $error\n";
    }
}
?>
```

## Common Pitfalls and How to Avoid Them

### 1. The Loose Comparison Trap
```php
<?php
// The problem
if ("123" == 123) {  // true
    echo "This might not be what you wanted";
}

// The solution
if ("123" === 123) {  // false
    echo "This won't print";
}

// Real-world example
$user_id = $_GET['id'];  // "0" from URL
if ($user_id == false) {  // Oops! "0" == false is true
    echo "No user specified";  // This runs even though id=0
}

// Better approach
if ($user_id === false || $user_id === null || $user_id === '') {
    echo "No user specified";
}
// Or just use isset()
if (!isset($_GET['id']) || $_GET['id'] === '') {
    echo "No user specified";
}
?>
```

### 2. The Undefined Variable Warning
```php
<?php
// The problem
echo $undefined_variable;  // Warning + outputs nothing

// The solutions
// 1. Initialize variables
$variable = '';
echo $variable;

// 2. Check before using
if (isset($maybe_undefined)) {
    echo $maybe_undefined;
}

// 3. Use null coalescing
echo $maybe_undefined ?? 'default value';

// 4. Suppress the warning (don't do this!)
echo @$undefined_variable;  // Bad practice!
?>
```

### 3. The Array Key Assumption
```php
<?php
// The problem
$data = ['name' => 'Bob'];
echo $data['email'];  // Warning: Undefined index

// The solutions
// 1. Check if key exists
if (isset($data['email'])) {
    echo $data['email'];
}

// 2. Use null coalescing
echo $data['email'] ?? 'No email provided';

// 3. Use array_key_exists() for null values
if (array_key_exists('email', $data)) {
    echo $data['email'];  // Will output even if value is null
}
?>
```

## Your Turn: Exercises

### Exercise 1: Variable Explorer
Create a script that demonstrates all eight data types:
```php
<?php
// Create one variable of each type
// Use var_dump() to display each one
// Use gettype() to show the type name
?>
```

### Exercise 2: Type Juggling Challenge
Predict the output without running the code:
```php
<?php
$a = "10 dogs";
$b = "5 cats";
echo $a + $b;  // What's the output?

$c = "dogs 10";
$d = 5;
echo $c + $d;  // What's the output?

$e = "10.5 degrees";
$f = 2;
echo $e * $f;  // What's the output?
?>
```

### Exercise 3: Temperature Converter
Build a temperature converter that handles edge cases:
```php
<?php
function convertTemperature($value, $from, $to) {
    // Handle Celsius, Fahrenheit, and Kelvin
    // Validate input
    // Return error messages for invalid input
    // Handle edge cases (absolute zero, etc.)
}
?>
```

### Exercise 4: Shopping Cart Calculator
Create a simple shopping cart that demonstrates arrays and type conversion:
```php
<?php
$cart = [
    ['name' => 'Book', 'price' => '19.99', 'quantity' => 2],
    ['name' => 'Pen', 'price' => '1.50', 'quantity' => 5],
    ['name' => 'Notebook', 'price' => '4.99', 'quantity' => 3]
];

// Calculate subtotal, tax (8%), and total
// Handle the price strings correctly
// Format output as currency
?>
```

### Exercise 5: Data Validator
Create a flexible data validator using everything you've learned:
```php
<?php
function validate($value, $rules) {
    // Rules: 'required', 'numeric', 'min:n', 'max:n', 'email'
    // Return true/false and error message
}

// Test cases
validate('', 'required');
validate('25', 'numeric|min:18|max:65');
validate('test@example', 'email');
?>
```

## Real-World Tips from the Trenches

1. **Always initialize variables** - It prevents warnings and makes code clearer.

2. **Use strict comparison (`===`) by default** - Only use loose comparison (`==`) when you specifically need type juggling.

3. **Validate external input** - Never trust data from `$_GET`, `$_POST`, or any external source.

4. **Choose the right data type** - Using the wrong type (like floats for money) will come back to haunt you.

5. **Name variables meaningfully** - `$u` might save typing now, but `$user` saves debugging time later.

6. **Use constants for values that don't change** - Database credentials, API keys, configuration values.

7. **Be aware of type juggling** - It's powerful but can lead to subtle bugs.

8. **Comment unusual type conversions** - If you're doing something clever with types, explain why.

## Summary

Variables and data types are the foundation of any PHP program. We've covered:

- How to create and name variables
- PHP's eight data types and when to use each
- Type juggling and its implications
- Type declarations for safer code
- Variable scope and superglobals
- Common pitfalls and best practices

In the next chapter, we'll put these variables to work with control structures—the decision-makers and loop-creators that give your programs logic and flow. You'll learn how to make your code think, repeat, and respond to different conditions.

Remember: PHP's flexibility with types is a double-edged sword. It makes getting started easy and prototyping fast, but it requires discipline to use safely in production. Embrace the flexibility, but respect the responsibility that comes with it.

See you in Chapter 3, where we'll make your programs actually *do* something interesting with all these variables!

---

*Pro tip: If you're ever unsure about how PHP will handle a type conversion, don't guess—test it! Create a simple script with `var_dump()` and see exactly what PHP does. The interactive command line (`php -a`) is perfect for these quick experiments.*