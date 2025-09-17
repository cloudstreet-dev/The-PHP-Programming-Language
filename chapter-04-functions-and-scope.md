# Chapter 4: Functions and Scope - Don't Repeat Yourself (DRY)

## Why Functions Matter

Imagine you're building a house and every time you need to hammer a nail, you have to reinvent the hammer. Sounds ridiculous, right? That's programming without functions. Functions are your tools—reusable pieces of code that do specific jobs. Write once, use everywhere.

The difference between a maintainable codebase and a nightmare isn't the framework you choose or the design patterns you implement—it's how well you organize your code into logical, reusable functions.

## Your First Function

Let's start simple:

```php
<?php
// Defining a function
function sayHello() {
    echo "Hello, World!\n";
}

// Calling the function
sayHello();  // Output: Hello, World!
sayHello();  // Output: Hello, World!
sayHello();  // Output: Hello, World!
?>
```

That's it! You've created a reusable piece of code. But this is like having a hammer that can only hit one specific nail. Let's make it more flexible.

## Function Parameters: Making Functions Flexible

Parameters (also called arguments) let you pass data into functions:

```php
<?php
function greet($name) {
    echo "Hello, $name!\n";
}

greet("Alice");   // Hello, Alice!
greet("Bob");     // Hello, Bob!

// Multiple parameters
function introduce($name, $age, $city) {
    echo "$name is $age years old and lives in $city.\n";
}

introduce("Charlie", 25, "New York");
// Charlie is 25 years old and lives in New York.

// Parameters are passed by position
introduce(25, "Charlie", "New York");  // Oops!
// 25 is Charlie years old and lives in New York.
?>
```

## Return Values: Getting Data Back

Functions can send data back using `return`:

```php
<?php
function add($a, $b) {
    return $a + $b;
}

$result = add(5, 3);
echo $result;  // 8

// Without return, functions return null
function noReturn($x) {
    $x * 2;  // This calculates but doesn't return
}

$value = noReturn(5);
var_dump($value);  // NULL

// Return stops function execution
function checkAge($age) {
    if ($age < 0) {
        return "Invalid age";  // Function stops here if age < 0
    }
    if ($age < 18) {
        return "Minor";
    }
    return "Adult";
}

// Multiple return points are fine
function calculateGrade($score) {
    if ($score >= 90) return 'A';
    if ($score >= 80) return 'B';
    if ($score >= 70) return 'C';
    if ($score >= 60) return 'D';
    return 'F';
}
?>
```

## Default Parameters: Optional Arguments

Sometimes parameters should be optional:

```php
<?php
// Default values must come after required parameters
function createUser($name, $role = 'member', $active = true) {
    return [
        'name' => $name,
        'role' => $role,
        'active' => $active
    ];
}

// Using defaults
print_r(createUser('Alice'));
// Array([name] => Alice [role] => member [active] => 1)

// Overriding defaults
print_r(createUser('Bob', 'admin', false));
// Array([name] => Bob [role] => admin [active] => )

// Common pattern: configuration functions
function connectToDatabase(
    $host = 'localhost',
    $port = 3306,
    $database = 'myapp',
    $username = 'root',
    $password = ''
) {
    return "mysql:host=$host;port=$port;dbname=$database";
}

echo connectToDatabase();  // Uses all defaults
echo connectToDatabase('remote.server.com', 3307);  // Override some
?>
```

## Type Declarations: Making Functions Safer

PHP 7+ lets you specify types for parameters and return values:

```php
<?php
declare(strict_types=1);  // Enable strict type checking

// Parameter type declarations
function calculateArea(float $width, float $height): float {
    return $width * $height;
}

echo calculateArea(5.5, 3.2);  // 17.6

// Return type declarations
function isAdult(int $age): bool {
    return $age >= 18;
}

// Nullable types (PHP 7.1+)
function findUser(?string $email): ?array {
    if ($email === null) {
        return null;
    }
    // Database lookup here...
    return ['email' => $email, 'name' => 'John'];
}

// Union types (PHP 8+)
function processNumber(int|float $number): int|float {
    return $number * 2;
}

// Mixed type (PHP 8+) - accepts anything
function debug(mixed $value): void {
    var_dump($value);
}
?>
```

## Variable Scope: Where Variables Live

Understanding scope is crucial for writing bug-free code:

```php
<?php
$global_var = "I'm global";

function testScope() {
    $local_var = "I'm local";
    echo $local_var;  // Works
    // echo $global_var;  // Error! Can't see global
}

// Accessing global variables (use sparingly!)
function useGlobal() {
    global $global_var;
    echo $global_var;  // Now it works

    // Alternative: $GLOBALS array
    echo $GLOBALS['global_var'];
}

// Function parameters create local copies
function modifyParameter($param) {
    $param = "Modified";
    return $param;
}

$original = "Original";
$result = modifyParameter($original);
echo $original;  // Still "Original"
echo $result;    // "Modified"
?>
```

## Pass by Reference: Modifying Original Values

Sometimes you want to modify the original variable:

```php
<?php
// Use & to pass by reference
function doubleValue(&$number) {
    $number *= 2;
}

$value = 10;
doubleValue($value);
echo $value;  // 20 (original was modified)

// Practical example: array sorting
function removeEmpty(&$array) {
    $array = array_filter($array, function($item) {
        return !empty($item);
    });
}

$data = ['apple', '', 'banana', null, 'cherry', false];
removeEmpty($data);
print_r($data);  // ['apple', 'banana', 'cherry']

// Returning by reference (advanced)
class Config {
    private $settings = [];

    function &getSetting($key) {
        return $this->settings[$key];
    }
}

$config = new Config();
$setting =& $config->getSetting('debug');
$setting = true;  // Modifies the original in the class
?>
```

## Variable Functions: Functions as Variables

PHP lets you call functions dynamically:

```php
<?php
function add($a, $b) {
    return $a + $b;
}

function multiply($a, $b) {
    return $a * $b;
}

// Store function name in variable
$operation = 'add';
echo $operation(5, 3);  // 8

$operation = 'multiply';
echo $operation(5, 3);  // 15

// Practical use: callbacks
function processArray($array, $callback) {
    $result = [];
    foreach ($array as $item) {
        $result[] = $callback($item);
    }
    return $result;
}

function double($n) {
    return $n * 2;
}

$numbers = [1, 2, 3, 4, 5];
$doubled = processArray($numbers, 'double');
print_r($doubled);  // [2, 4, 6, 8, 10]
?>
```

## Anonymous Functions (Closures): Functions Without Names

Sometimes you need a function just once:

```php
<?php
// Anonymous function assigned to variable
$greet = function($name) {
    return "Hello, $name!";
};

echo $greet("World");  // Hello, World!

// Used as callbacks
$numbers = [1, 2, 3, 4, 5];
$squared = array_map(function($n) {
    return $n * $n;
}, $numbers);
print_r($squared);  // [1, 4, 9, 16, 25]

// Closures: accessing parent scope
$message = "Hello";
$say = function($name) use ($message) {
    return "$message, $name!";
};
echo $say("PHP");  // Hello, PHP!

// Modifying parent scope variables
$counter = 0;
$increment = function() use (&$counter) {
    $counter++;
};
$increment();
$increment();
echo $counter;  // 2

// Real-world example: database query builder
function where($field) {
    return function($operator, $value = null) use ($field) {
        if ($value === null) {
            $value = $operator;
            $operator = '=';
        }
        return "$field $operator '$value'";
    };
}

$whereAge = where('age');
echo $whereAge('>', 18);  // age > '18'
echo $whereAge(25);        // age = '25'
?>
```

## Arrow Functions: Even Shorter Syntax (PHP 7.4+)

Arrow functions are compact anonymous functions:

```php
<?php
// Traditional anonymous function
$double = function($n) {
    return $n * 2;
};

// Arrow function - same thing, shorter
$double = fn($n) => $n * 2;

echo $double(5);  // 10

// Arrow functions auto-capture variables
$factor = 10;
$multiply = fn($n) => $n * $factor;  // No 'use' needed!
echo $multiply(5);  // 50

// Great for array operations
$numbers = [1, 2, 3, 4, 5];
$doubled = array_map(fn($n) => $n * 2, $numbers);
$filtered = array_filter($numbers, fn($n) => $n > 3);

// Limitations: single expression only
// This won't work:
// $invalid = fn($n) => {
//     $result = $n * 2;
//     return $result;
// };
?>
```

## Recursive Functions: Functions That Call Themselves

Some problems are naturally recursive:

```php
<?php
// Classic example: factorial
function factorial($n) {
    if ($n <= 1) {
        return 1;  // Base case
    }
    return $n * factorial($n - 1);  // Recursive call
}

echo factorial(5);  // 120 (5 * 4 * 3 * 2 * 1)

// Fibonacci sequence
function fibonacci($n) {
    if ($n <= 1) {
        return $n;
    }
    return fibonacci($n - 1) + fibonacci($n - 2);
}

// Directory traversal
function listFiles($dir, $indent = 0) {
    $files = scandir($dir);
    foreach ($files as $file) {
        if ($file === '.' || $file === '..') {
            continue;
        }

        echo str_repeat('  ', $indent) . $file . "\n";

        $path = $dir . '/' . $file;
        if (is_dir($path)) {
            listFiles($path, $indent + 1);  // Recurse into subdirectory
        }
    }
}

// Flatten nested array
function flatten($array) {
    $result = [];
    foreach ($array as $item) {
        if (is_array($item)) {
            $result = array_merge($result, flatten($item));
        } else {
            $result[] = $item;
        }
    }
    return $result;
}

$nested = [1, [2, 3], [4, [5, 6]], 7];
print_r(flatten($nested));  // [1, 2, 3, 4, 5, 6, 7]

// Watch out for infinite recursion!
function infinite($n) {
    return infinite($n + 1);  // No base case = stack overflow
}
?>
```

## Variadic Functions: Variable Number of Arguments

Sometimes you don't know how many arguments you'll get:

```php
<?php
// Old way (PHP 5.5 and earlier)
function oldSum() {
    $args = func_get_args();
    return array_sum($args);
}

// Modern way (PHP 5.6+)
function sum(...$numbers) {
    return array_sum($numbers);
}

echo sum(1, 2, 3);        // 6
echo sum(1, 2, 3, 4, 5);  // 15

// Combining with regular parameters
function formatMessage($template, ...$values) {
    return vsprintf($template, $values);
}

echo formatMessage("Name: %s, Age: %d", "Alice", 30);
// Name: Alice, Age: 30

// Unpacking arrays as arguments (splat operator)
$numbers = [1, 2, 3, 4, 5];
echo sum(...$numbers);  // 15

// Combining arrays
$first = [1, 2, 3];
$second = [4, 5, 6];
$all = [...$first, ...$second];  // [1, 2, 3, 4, 5, 6]

// Type hinting with variadic
function concatenate(string ...$strings): string {
    return implode('', $strings);
}

echo concatenate("Hello", " ", "World");  // Hello World
?>
```

## Named Arguments (PHP 8+)

PHP 8 introduced named arguments, making function calls clearer:

```php
<?php
function createProduct(
    string $name,
    float $price,
    string $category = 'general',
    bool $featured = false,
    ?string $description = null
) {
    return compact('name', 'price', 'category', 'featured', 'description');
}

// Positional arguments (old way)
$product1 = createProduct('Laptop', 999.99, 'electronics', true, 'High-end laptop');

// Named arguments (new way)
$product2 = createProduct(
    name: 'Laptop',
    price: 999.99,
    featured: true,  // Skip category, use default
    description: 'High-end laptop'
);

// Mix positional and named (positional must come first)
$product3 = createProduct(
    'Mouse',
    29.99,
    featured: true
);

// Great for functions with many optional parameters
function sendEmail(
    string $to,
    string $subject,
    string $body,
    ?string $from = null,
    ?array $cc = null,
    ?array $bcc = null,
    bool $isHtml = true,
    ?array $attachments = null
) {
    // Send email...
}

// Much clearer than remembering parameter order
sendEmail(
    to: 'user@example.com',
    subject: 'Hello',
    body: 'Content here',
    isHtml: false  // Skip all the nulls!
);
?>
```

## Generator Functions: Memory-Efficient Iteration

Generators produce values on-demand instead of creating arrays:

```php
<?php
// Traditional approach - uses lots of memory
function getRange($start, $end) {
    $result = [];
    for ($i = $start; $i <= $end; $i++) {
        $result[] = $i;
    }
    return $result;
}

// Generator approach - memory efficient
function generateRange($start, $end) {
    for ($i = $start; $i <= $end; $i++) {
        yield $i;  // Produces one value at a time
    }
}

// Both work the same in foreach
foreach (generateRange(1, 1000000) as $num) {
    if ($num > 10) break;  // Only generates what we use
    echo $num;
}

// Reading large files
function readLines($filename) {
    $file = fopen($filename, 'r');
    while (!feof($file)) {
        yield fgets($file);
    }
    fclose($file);
}

// Process huge file without loading it all into memory
foreach (readLines('huge.log') as $line) {
    if (strpos($line, 'ERROR') !== false) {
        echo $line;
    }
}

// Infinite sequences
function fibonacci() {
    $prev = 0;
    $current = 1;

    while (true) {
        yield $current;
        $next = $prev + $current;
        $prev = $current;
        $current = $next;
    }
}

// Get first 10 Fibonacci numbers
$fib = fibonacci();
for ($i = 0; $i < 10; $i++) {
    echo $fib->current() . ' ';
    $fib->next();
}
?>
```

## Built-in Functions: PHP's Swiss Army Knife

PHP comes with hundreds of built-in functions. Here are the essential ones:

### String Functions
```php
<?php
$text = "  Hello PHP World  ";

// Trimming
echo trim($text);           // "Hello PHP World"
echo ltrim($text);          // "Hello PHP World  "
echo rtrim($text);          // "  Hello PHP World"

// Case conversion
echo strtoupper($text);     // "  HELLO PHP WORLD  "
echo strtolower($text);     // "  hello php world  "
echo ucfirst("hello");      // "Hello"
echo ucwords("hello world"); // "Hello World"

// Finding and replacing
echo strpos("Hello World", "World");    // 6
echo str_replace("World", "PHP", "Hello World");  // "Hello PHP"
echo substr("Hello World", 6, 5);       // "World"

// Splitting and joining
$parts = explode(" ", "Hello PHP World");  // Array
$joined = implode("-", $parts);            // "Hello-PHP-World"
?>
```

### Array Functions
```php
<?php
$numbers = [3, 1, 4, 1, 5, 9, 2, 6];

// Sorting
sort($numbers);                // Sorts in place
rsort($numbers);               // Reverse sort
asort($numbers);               // Preserve keys
ksort($assoc_array);          // Sort by keys

// Filtering and mapping
$even = array_filter($numbers, fn($n) => $n % 2 == 0);
$doubled = array_map(fn($n) => $n * 2, $numbers);
$sum = array_reduce($numbers, fn($carry, $n) => $carry + $n, 0);

// Array information
echo count($numbers);          // 8
echo array_sum($numbers);      // 31
echo in_array(5, $numbers);    // true
$unique = array_unique($numbers);

// Array manipulation
array_push($numbers, 10);      // Add to end
$last = array_pop($numbers);   // Remove from end
array_unshift($numbers, 0);    // Add to beginning
$first = array_shift($numbers); // Remove from beginning
?>
```

### Date and Time Functions
```php
<?php
// Current time
echo time();                        // Unix timestamp
echo date('Y-m-d H:i:s');          // 2024-03-15 14:30:00
echo date('l, F j, Y');            // Friday, March 15, 2024

// Creating dates
$timestamp = mktime(14, 30, 0, 3, 15, 2024);
$parsed = strtotime("next Monday");
$future = strtotime("+1 week 2 days");

// DateTime object (preferred)
$date = new DateTime();
$date->add(new DateInterval('P1D'));  // Add 1 day
echo $date->format('Y-m-d');
?>
```

## Real-World Function Examples

### Example 1: Input Validation Suite

```php
<?php
function validateEmail(string $email): bool {
    // Remove whitespace
    $email = trim($email);

    // Basic format check
    if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
        return false;
    }

    // Check domain has MX record
    $domain = substr(strrchr($email, "@"), 1);
    return checkdnsrr($domain, "MX");
}

function validatePassword(string $password): array {
    $errors = [];

    if (strlen($password) < 8) {
        $errors[] = "Password must be at least 8 characters";
    }

    if (!preg_match('/[a-z]/', $password)) {
        $errors[] = "Password must contain lowercase letter";
    }

    if (!preg_match('/[A-Z]/', $password)) {
        $errors[] = "Password must contain uppercase letter";
    }

    if (!preg_match('/[0-9]/', $password)) {
        $errors[] = "Password must contain number";
    }

    if (!preg_match('/[^a-zA-Z0-9]/', $password)) {
        $errors[] = "Password must contain special character";
    }

    return $errors;
}

function sanitizeInput(string $input, string $type = 'text'): string {
    $input = trim($input);

    switch ($type) {
        case 'email':
            return filter_var($input, FILTER_SANITIZE_EMAIL);

        case 'url':
            return filter_var($input, FILTER_SANITIZE_URL);

        case 'number':
            return filter_var($input, FILTER_SANITIZE_NUMBER_INT);

        case 'html':
            return htmlspecialchars($input, ENT_QUOTES, 'UTF-8');

        default:
            return strip_tags($input);
    }
}

// Usage
$email = "  user@EXAMPLE.com  ";
if (validateEmail($email)) {
    $clean_email = sanitizeInput($email, 'email');
    echo "Valid email: $clean_email";
}

$password = "MyP@ssw0rd";
$errors = validatePassword($password);
if (empty($errors)) {
    echo "Strong password!";
} else {
    foreach ($errors as $error) {
        echo "- $error\n";
    }
}
?>
```

### Example 2: Database Helper Functions

```php
<?php
function dbConnect(
    string $host = 'localhost',
    string $database = 'myapp',
    string $username = 'root',
    string $password = ''
): PDO {
    static $connection = null;

    if ($connection === null) {
        try {
            $dsn = "mysql:host=$host;dbname=$database;charset=utf8mb4";
            $connection = new PDO($dsn, $username, $password);
            $connection->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
            $connection->setAttribute(PDO::ATTR_DEFAULT_FETCH_MODE, PDO::FETCH_ASSOC);
        } catch (PDOException $e) {
            throw new Exception("Connection failed: " . $e->getMessage());
        }
    }

    return $connection;
}

function dbQuery(string $sql, array $params = []): array {
    $pdo = dbConnect();
    $stmt = $pdo->prepare($sql);
    $stmt->execute($params);
    return $stmt->fetchAll();
}

function dbInsert(string $table, array $data): int {
    $pdo = dbConnect();

    $columns = array_keys($data);
    $placeholders = array_map(fn($col) => ":$col", $columns);

    $sql = sprintf(
        "INSERT INTO %s (%s) VALUES (%s)",
        $table,
        implode(', ', $columns),
        implode(', ', $placeholders)
    );

    $stmt = $pdo->prepare($sql);
    $stmt->execute($data);

    return $pdo->lastInsertId();
}

// Usage
$users = dbQuery("SELECT * FROM users WHERE age > :age", ['age' => 18]);

$userId = dbInsert('users', [
    'name' => 'Alice',
    'email' => 'alice@example.com',
    'created_at' => date('Y-m-d H:i:s')
]);
?>
```

### Example 3: File Upload Handler

```php
<?php
function handleUpload(
    array $file,
    string $targetDir = 'uploads/',
    array $allowedTypes = ['jpg', 'jpeg', 'png', 'gif'],
    int $maxSize = 5242880  // 5MB
): array {
    // Check for upload errors
    if ($file['error'] !== UPLOAD_ERR_OK) {
        return [
            'success' => false,
            'error' => getUploadErrorMessage($file['error'])
        ];
    }

    // Validate file size
    if ($file['size'] > $maxSize) {
        return [
            'success' => false,
            'error' => 'File too large. Maximum size: ' . formatBytes($maxSize)
        ];
    }

    // Validate file type
    $extension = strtolower(pathinfo($file['name'], PATHINFO_EXTENSION));
    if (!in_array($extension, $allowedTypes)) {
        return [
            'success' => false,
            'error' => 'Invalid file type. Allowed: ' . implode(', ', $allowedTypes)
        ];
    }

    // Generate unique filename
    $newName = uniqid() . '_' . time() . '.' . $extension;
    $targetPath = $targetDir . $newName;

    // Create directory if it doesn't exist
    if (!is_dir($targetDir)) {
        mkdir($targetDir, 0755, true);
    }

    // Move uploaded file
    if (move_uploaded_file($file['tmp_name'], $targetPath)) {
        return [
            'success' => true,
            'filename' => $newName,
            'path' => $targetPath,
            'size' => $file['size'],
            'type' => $file['type']
        ];
    }

    return [
        'success' => false,
        'error' => 'Failed to save file'
    ];
}

function getUploadErrorMessage(int $error): string {
    $messages = [
        UPLOAD_ERR_INI_SIZE => 'File exceeds upload_max_filesize',
        UPLOAD_ERR_FORM_SIZE => 'File exceeds MAX_FILE_SIZE',
        UPLOAD_ERR_PARTIAL => 'File was only partially uploaded',
        UPLOAD_ERR_NO_FILE => 'No file was uploaded',
        UPLOAD_ERR_NO_TMP_DIR => 'Missing temporary folder',
        UPLOAD_ERR_CANT_WRITE => 'Failed to write file to disk',
        UPLOAD_ERR_EXTENSION => 'File upload stopped by extension'
    ];

    return $messages[$error] ?? 'Unknown upload error';
}

function formatBytes(int $bytes, int $precision = 2): string {
    $units = ['B', 'KB', 'MB', 'GB', 'TB'];

    for ($i = 0; $bytes > 1024 && $i < count($units) - 1; $i++) {
        $bytes /= 1024;
    }

    return round($bytes, $precision) . ' ' . $units[$i];
}

// Usage
if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_FILES['upload'])) {
    $result = handleUpload($_FILES['upload']);

    if ($result['success']) {
        echo "File uploaded successfully: " . $result['filename'];
    } else {
        echo "Upload failed: " . $result['error'];
    }
}
?>
```

## Function Best Practices

### 1. Single Responsibility Principle
Each function should do one thing well:

```php
<?php
// Bad - doing too many things
function processUser($email, $password) {
    // Validate email
    // Hash password
    // Save to database
    // Send welcome email
    // Log the action
}

// Good - separated concerns
function validateEmail($email) { /* ... */ }
function hashPassword($password) { /* ... */ }
function saveUser($userData) { /* ... */ }
function sendWelcomeEmail($email) { /* ... */ }
function logUserCreation($userId) { /* ... */ }
?>
```

### 2. Meaningful Names
Function names should describe what they do:

```php
<?php
// Bad names
function process($data) { }
function doStuff($x) { }
function handler($input) { }

// Good names
function calculateTotalPrice($items) { }
function validateCreditCard($number) { }
function sendPasswordResetEmail($email) { }
?>
```

### 3. Consistent Return Types
Functions should return consistent types:

```php
<?php
// Bad - inconsistent returns
function findUser($id) {
    if ($user = getUserFromDB($id)) {
        return $user;  // array
    }
    return false;  // boolean
}

// Good - consistent returns
function findUser($id): ?array {
    return getUserFromDB($id) ?: null;  // Always array or null
}
?>
```

### 4. Avoid Side Effects
Functions should either do something or return something, not both:

```php
<?php
// Bad - side effect
function getUsername($userId) {
    global $accessCount;
    $accessCount++;  // Side effect!
    return getUsernameFromDB($userId);
}

// Good - no side effects
function getUsername($userId) {
    return getUsernameFromDB($userId);
}

function incrementAccessCount() {
    // Separate function for the side effect
}
?>
```

## Common Function Pitfalls

### 1. Too Many Parameters
```php
<?php
// Bad - too many parameters
function createUser($name, $email, $password, $age, $city, $country, $phone, $newsletter) {
    // Hard to remember order
}

// Good - use array or object
function createUser(array $userData) {
    // Access as $userData['name'], etc.
}

// Better - use a class (we'll cover this later)
function createUser(UserData $userData) {
    // Type-safe and documented
}
?>
```

### 2. Global State Dependency
```php
<?php
// Bad - depends on global state
$config = ['debug' => true];

function logMessage($message) {
    global $config;
    if ($config['debug']) {
        echo $message;
    }
}

// Good - pass dependencies
function logMessage($message, $debug = false) {
    if ($debug) {
        echo $message;
    }
}
?>
```

### 3. Forgetting Return
```php
<?php
// Common mistake
function calculateTotal($items) {
    $total = 0;
    foreach ($items as $item) {
        $total += $item['price'];
    }
    $total;  // Forgot return!
}

// Returns null instead of total
$total = calculateTotal($items);  // null
?>
```

## Exercises

### Exercise 1: String Manipulation Library
Create a set of string manipulation functions:
```php
<?php
// Create these functions:
// - reverseWords($string) - Reverse word order
// - isPalindrome($string) - Check if palindrome
// - countVowels($string) - Count vowels
// - toSnakeCase($string) - Convert to snake_case
// - toCamelCase($string) - Convert to camelCase
?>
```

### Exercise 2: Array Statistics
Build statistical functions for arrays:
```php
<?php
// Implement:
// - mean($numbers)
// - median($numbers)
// - mode($numbers)
// - standardDeviation($numbers)
// - percentile($numbers, $percentile)
?>
```

### Exercise 3: Recursive Tree Processor
Create a function that processes nested data:
```php
<?php
// Given a nested array structure representing a file system,
// create functions to:
// - countFiles($tree) - Count all files
// - getTotalSize($tree) - Sum all file sizes
// - findFilesByExtension($tree, $ext) - Find all files with extension
// - getFolderDepth($tree) - Find maximum depth
?>
```

### Exercise 4: Function Composition
Implement function composition:
```php
<?php
// Create a compose() function that combines other functions
// Example: $pipeline = compose('trim', 'strtoupper', 'addExclamation');
// $result = $pipeline("  hello  "); // "HELLO!"
?>
```

### Exercise 5: Memoization
Implement memoization for expensive functions:
```php
<?php
// Create a memoize() function that caches results
// Example: $memoizedFib = memoize('fibonacci');
// First call is slow, subsequent calls are instant
?>
```

## Summary

Functions are the backbone of organized, maintainable PHP code. We've covered:

- **Basic functions** with parameters and return values
- **Scope** and how variables live inside functions
- **Type declarations** for safer code
- **Anonymous functions** and closures for flexibility
- **Generators** for memory efficiency
- **Best practices** for clean, maintainable functions

Functions transform your code from a series of instructions into a toolkit of reusable components. Master them, and you'll write code that's not just functional, but elegant.

Next up in Chapter 5, we'll dive deep into arrays and their manipulation functions—the workhorses of data handling in PHP. Arrays are where functions really shine, and you'll see how PHP's array functions can turn complex data operations into one-liners.

---

*Pro tip: The best function is one that you write once and never have to touch again. Aim for functions that are so clear and well-designed that future you (or your teammates) will thank present you. We've all written code that made us wonder "what was I thinking?" months later—clear functions help avoid that.*