# Chapter 3: Control Flow - Teaching Your Code to Make Decisions and Repeat Itself

## The Fork in the Road

So far, our PHP scripts have been like a train on a single track—they start at the top and chug along line by line until they reach the bottom. But real programs need to make decisions, repeat tasks, and respond to different situations. That's where control flow comes in.

Think of control flow as the traffic signals, intersections, and roundabouts of your code. They determine which path your program takes and how many times it travels down certain roads.

## If Statements: The Decision Makers

The `if` statement is the workhorse of decision-making in PHP. It's simple: if something is true, do this; otherwise, don't.

```php
<?php
$age = 18;

if ($age >= 18) {
    echo "You can vote!";
}

// The basic anatomy:
// if (condition) {
//     code to execute if condition is true
// }
?>
```

### Adding Else: Plan B

Sometimes you need to do something when the condition is false:

```php
<?php
$balance = 50;
$price = 75;

if ($balance >= $price) {
    echo "Purchase successful!";
    $balance -= $price;
} else {
    echo "Insufficient funds. You need $" . ($price - $balance) . " more.";
}
?>
```

### Elseif: Multiple Choices

Life is rarely binary. Often you need to check multiple conditions:

```php
<?php
$score = 85;

if ($score >= 90) {
    $grade = 'A';
    echo "Excellent work!";
} elseif ($score >= 80) {
    $grade = 'B';
    echo "Good job!";
} elseif ($score >= 70) {
    $grade = 'C';
    echo "Not bad!";
} elseif ($score >= 60) {
    $grade = 'D';
    echo "You passed, but just barely.";
} else {
    $grade = 'F';
    echo "See me after class.";
}

echo "Your grade: $grade";
?>
```

### The Alternative Syntax (For Templates)

When mixing PHP with HTML, there's a cleaner syntax using colons:

```php
<?php $logged_in = true; ?>
<!DOCTYPE html>
<html>
<body>
    <?php if ($logged_in): ?>
        <h1>Welcome back!</h1>
        <a href="logout.php">Logout</a>
    <?php else: ?>
        <h1>Please log in</h1>
        <a href="login.php">Login</a>
    <?php endif; ?>
</body>
</html>
```

This is much cleaner than trying to match curly braces across HTML tags.

### Complex Conditions: && (AND), || (OR), ! (NOT)

Real decisions often involve multiple factors:

```php
<?php
$age = 25;
$has_license = true;
$insurance_valid = true;
$car_available = false;

// AND operator - all conditions must be true
if ($age >= 18 && $has_license && $insurance_valid) {
    echo "You're legally allowed to drive";
}

// OR operator - at least one condition must be true
if (!$car_available || !$insurance_valid) {
    echo "You can't drive today";
}

// Combining operators (use parentheses for clarity)
$is_weekend = true;
$has_homework = false;
$parents_permission = true;

if (($is_weekend || !$has_homework) && $parents_permission) {
    echo "You can go to the party!";
}

// The NOT operator flips the boolean
$is_raining = false;
if (!$is_raining) {
    echo "Nice weather!";
}
?>
```

### Short-Circuit Evaluation

PHP is lazy (in a good way). It stops evaluating conditions as soon as it knows the answer:

```php
<?php
function expensive_check() {
    echo "Running expensive check...\n";
    sleep(2);  // Simulate slow operation
    return true;
}

$quick_check = false;

// This won't call expensive_check() because $quick_check is false
if ($quick_check && expensive_check()) {
    echo "Both checks passed";
}

// This WILL call expensive_check() because $quick_check is false
if ($quick_check || expensive_check()) {
    echo "At least one check passed";
}

// Practical use: checking if array key exists before accessing
$data = ['name' => 'Alice'];
if (isset($data['email']) && filter_var($data['email'], FILTER_VALIDATE_EMAIL)) {
    echo "Valid email";
}
// The filter_var won't run if email doesn't exist, preventing warnings
?>
```

## The Ternary Operator: If's Compact Cousin

The ternary operator (`? :`) is a shorthand for simple if-else statements:

```php
<?php
// Traditional if-else
if ($age >= 18) {
    $status = "adult";
} else {
    $status = "minor";
}

// Ternary operator - same result, one line
$status = ($age >= 18) ? "adult" : "minor";

// You can nest them (but don't go crazy)
$discount = ($is_member) ? (($years > 5) ? 0.20 : 0.10) : 0;

// Common use cases
$greeting = ($hour < 12) ? "Good morning" : "Good afternoon";
$class = ($error) ? "error" : "success";
echo "<div class='$class'>$message</div>";

// Elvis operator (?:) - PHP 5.3+
// Returns first operand if true, otherwise second
$username = $input_name ?: "Guest";  // If $input_name is falsy, use "Guest"

// Null coalescing operator (??) - PHP 7+
// Only checks for null/undefined, not other falsy values
$username = $_GET['user'] ?? 'anonymous';
$config = $user_config ?? $default_config ?? [];
?>
```

## Switch Statements: The Multiple Choice Expert

When you're checking one variable against many values, `switch` is cleaner than multiple `elseif`s:

```php
<?php
$day = 'Monday';

switch ($day) {
    case 'Monday':
        echo "Ugh, Mondays...";
        $coffee_cups = 3;
        break;

    case 'Tuesday':
    case 'Wednesday':
    case 'Thursday':
        echo "The grind continues";
        $coffee_cups = 2;
        break;

    case 'Friday':
        echo "TGIF!";
        $coffee_cups = 1;
        break;

    case 'Saturday':
    case 'Sunday':
        echo "Weekend vibes";
        $coffee_cups = 0;
        break;

    default:
        echo "What planet are you from?";
        $coffee_cups = 5;
}

echo "You need $coffee_cups cups of coffee today.";
?>
```

### The Importance of Break

Forgetting `break` causes "fall-through"—sometimes useful, often a bug:

```php
<?php
$grade = 'B';
$privileges = [];

switch ($grade) {
    case 'A':
        $privileges[] = 'Honor roll';
        // Intentional fall-through
    case 'B':
        $privileges[] = 'Library access';
        // Intentional fall-through
    case 'C':
        $privileges[] = 'Computer lab';
        break;
    case 'D':
        $privileges[] = 'Study hall required';
        break;
    default:
        $privileges[] = 'Summer school';
}

print_r($privileges);
// Grade B gets: ['Library access', 'Computer lab']
// Grade A would get all three privileges
?>
```

## Match Expressions: Switch's Modern Sibling (PHP 8+)

PHP 8 introduced `match`, which is like `switch` but better:

```php
<?php
$status_code = 404;

// Match returns a value
$message = match($status_code) {
    200 => 'OK',
    301, 302 => 'Redirect',
    404 => 'Not Found',
    500 => 'Server Error',
    default => 'Unknown Status'
};

// Match uses strict comparison (===)
$value = '1';
$result = match($value) {
    1 => 'Integer one',        // Won't match
    '1' => 'String one',        // This matches
    default => 'Something else'
};

// Match doesn't fall through (no break needed)
// Match throws error if no match and no default
?>
```

## While Loops: Keep Going Until...

While loops repeat code as long as a condition is true:

```php
<?php
// Basic while loop
$countdown = 10;
while ($countdown > 0) {
    echo "$countdown... ";
    $countdown--;
}
echo "Blast off! 🚀\n";

// Reading a file line by line
$file = fopen('data.txt', 'r');
while (!feof($file)) {
    $line = fgets($file);
    echo "Processing: $line";
}
fclose($file);

// Infinite loop with break condition
$attempts = 0;
while (true) {  // Infinite loop
    $attempts++;
    $password = readline("Enter password: ");

    if ($password === 'secret123') {
        echo "Access granted!";
        break;  // Exit the loop
    }

    if ($attempts >= 3) {
        echo "Too many attempts. Account locked.";
        break;
    }

    echo "Wrong password. Try again.\n";
}

// Common pattern: process queue items
$queue = ['task1', 'task2', 'task3'];
while (!empty($queue)) {
    $task = array_shift($queue);  // Remove first element
    echo "Processing $task\n";

    // Might add new tasks to queue
    if ($task === 'task2') {
        $queue[] = 'task2b';  // Add to end
    }
}
?>
```

## Do-While Loops: Act First, Think Later

Do-while loops always execute at least once:

```php
<?php
// The body runs before checking the condition
do {
    $number = rand(1, 10);
    echo "Generated: $number\n";
} while ($number != 7);
echo "Lucky 7!\n";

// Menu system - perfect use case for do-while
do {
    echo "\n=== Main Menu ===\n";
    echo "1. View profile\n";
    echo "2. Edit settings\n";
    echo "3. Check messages\n";
    echo "4. Exit\n";
    echo "Choice: ";

    $choice = trim(fgets(STDIN));

    switch ($choice) {
        case '1':
            echo "Viewing profile...\n";
            break;
        case '2':
            echo "Editing settings...\n";
            break;
        case '3':
            echo "You have 0 messages (you're not that popular)\n";
            break;
        case '4':
            echo "Goodbye!\n";
            break;
        default:
            echo "Invalid choice!\n";
    }
} while ($choice != '4');

// Input validation
do {
    echo "Enter a number between 1 and 100: ";
    $input = (int) trim(fgets(STDIN));
} while ($input < 1 || $input > 100);
echo "You entered: $input\n";
?>
```

## For Loops: The Counting Expert

For loops are perfect when you know how many times to repeat:

```php
<?php
// Classic for loop
for ($i = 1; $i <= 10; $i++) {
    echo "$i ";
}
echo "\n";

// You can count backwards
for ($i = 10; $i >= 1; $i--) {
    echo "$i ";
}
echo "Blast off!\n";

// Multiple variables in for loop
for ($i = 0, $j = 10; $i < $j; $i++, $j--) {
    echo "i=$i, j=$j\n";
}

// Any of the three parts can be empty
$i = 0;
for (; $i < 5; ) {  // Condition only
    echo $i++;
}

// Creating an HTML table
echo "<table border='1'>\n";
for ($row = 1; $row <= 5; $row++) {
    echo "<tr>";
    for ($col = 1; $col <= 5; $col++) {
        $value = $row * $col;
        echo "<td>$value</td>";
    }
    echo "</tr>\n";
}
echo "</table>\n";

// Nested loops for patterns
for ($i = 1; $i <= 5; $i++) {
    for ($j = 1; $j <= $i; $j++) {
        echo "* ";
    }
    echo "\n";
}
// Output:
// *
// * *
// * * *
// * * * *
// * * * * *
?>
```

## Foreach Loops: The Array Specialist

Foreach is designed specifically for iterating over arrays and objects:

```php
<?php
// Simple array iteration
$fruits = ['apple', 'banana', 'cherry'];
foreach ($fruits as $fruit) {
    echo "I like $fruit\n";
}

// Getting the index/key too
foreach ($fruits as $index => $fruit) {
    echo "$index: $fruit\n";
}

// Associative arrays
$person = [
    'name' => 'Bob',
    'age' => 30,
    'city' => 'New York'
];

foreach ($person as $key => $value) {
    echo "$key: $value\n";
}

// Modifying array values (use reference &)
$numbers = [1, 2, 3, 4, 5];
foreach ($numbers as &$num) {
    $num *= 2;  // Double each number
}
unset($num);  // Important! Unset the reference
print_r($numbers);  // [2, 4, 6, 8, 10]

// Nested arrays
$users = [
    ['name' => 'Alice', 'age' => 25],
    ['name' => 'Bob', 'age' => 30],
    ['name' => 'Charlie', 'age' => 35]
];

foreach ($users as $user) {
    echo "{$user['name']} is {$user['age']} years old\n";
}

// Using foreach with objects (preview)
$directory = new DirectoryIterator('.');
foreach ($directory as $file) {
    if (!$file->isDot()) {
        echo $file->getFilename() . "\n";
    }
}
?>
```

## Break and Continue: Loop Control

Sometimes you need to exit a loop early or skip iterations:

```php
<?php
// Break - exits the loop completely
for ($i = 1; $i <= 10; $i++) {
    if ($i === 7) {
        echo "Lucky number! Stopping.\n";
        break;
    }
    echo "$i ";
}
// Output: 1 2 3 4 5 6 Lucky number! Stopping.

// Continue - skips to next iteration
for ($i = 1; $i <= 10; $i++) {
    if ($i % 2 == 0) {
        continue;  // Skip even numbers
    }
    echo "$i ";
}
// Output: 1 3 5 7 9

// Breaking out of nested loops
for ($i = 1; $i <= 3; $i++) {
    for ($j = 1; $j <= 3; $j++) {
        if ($i == 2 && $j == 2) {
            break 2;  // Break out of both loops
        }
        echo "($i,$j) ";
    }
}
// Output: (1,1) (1,2) (1,3) (2,1)

// Practical example: searching
$haystack = ['apple', 'banana', 'cherry', 'date'];
$needle = 'cherry';
$found = false;

foreach ($haystack as $index => $value) {
    if ($value === $needle) {
        echo "Found '$needle' at index $index\n";
        $found = true;
        break;  // No need to continue searching
    }
}

if (!$found) {
    echo "'$needle' not found\n";
}
?>
```

## Alternative Control Structure Syntax

PHP offers alternative syntax for control structures, especially useful in templates:

```php
<?php $items = ['Apple', 'Banana', 'Cherry']; ?>

<!-- Traditional syntax (hard to match braces in HTML) -->
<?php if (count($items) > 0) { ?>
    <ul>
    <?php foreach ($items as $item) { ?>
        <li><?php echo $item; ?></li>
    <?php } ?>
    </ul>
<?php } ?>

<!-- Alternative syntax (cleaner in templates) -->
<?php if (count($items) > 0): ?>
    <ul>
    <?php foreach ($items as $item): ?>
        <li><?= $item ?></li>
    <?php endforeach; ?>
    </ul>
<?php else: ?>
    <p>No items to display</p>
<?php endif; ?>

<!-- Works with all control structures -->
<?php while ($condition): ?>
    <!-- content -->
<?php endwhile; ?>

<?php for ($i = 0; $i < 10; $i++): ?>
    <!-- content -->
<?php endfor; ?>

<?php switch ($value):
    case 1: ?>
        <!-- content -->
        <?php break; ?>
    <?php default: ?>
        <!-- content -->
<?php endswitch; ?>
```

## Practical Examples: Real-World Control Flow

### Example 1: Form Validation with Multiple Checks

```php
<?php
function validateForm($data) {
    $errors = [];
    $valid_data = [];

    // Username validation
    if (empty($data['username'])) {
        $errors['username'] = 'Username is required';
    } elseif (strlen($data['username']) < 3) {
        $errors['username'] = 'Username must be at least 3 characters';
    } elseif (!preg_match('/^[a-zA-Z0-9_]+$/', $data['username'])) {
        $errors['username'] = 'Username can only contain letters, numbers, and underscores';
    } else {
        $valid_data['username'] = $data['username'];
    }

    // Email validation with nested conditions
    if (empty($data['email'])) {
        $errors['email'] = 'Email is required';
    } else {
        $email = filter_var($data['email'], FILTER_SANITIZE_EMAIL);
        if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
            $errors['email'] = 'Invalid email format';
        } else {
            // Check if email domain exists
            $domain = substr(strrchr($email, "@"), 1);
            if (!checkdnsrr($domain, "MX")) {
                $errors['email'] = 'Email domain does not exist';
            } else {
                $valid_data['email'] = $email;
            }
        }
    }

    // Password strength checker
    if (empty($data['password'])) {
        $errors['password'] = 'Password is required';
    } else {
        $password = $data['password'];
        $strength = 0;

        // Check various criteria
        if (strlen($password) >= 8) $strength++;
        if (preg_match('/[a-z]/', $password)) $strength++;
        if (preg_match('/[A-Z]/', $password)) $strength++;
        if (preg_match('/[0-9]/', $password)) $strength++;
        if (preg_match('/[^a-zA-Z0-9]/', $password)) $strength++;

        switch ($strength) {
            case 0:
            case 1:
                $errors['password'] = 'Password is too weak';
                break;
            case 2:
                $errors['password'] = 'Password is weak';
                break;
            case 3:
                // Acceptable
                $valid_data['password'] = password_hash($password, PASSWORD_DEFAULT);
                break;
            case 4:
            case 5:
                // Strong
                $valid_data['password'] = password_hash($password, PASSWORD_DEFAULT);
                $valid_data['strong_password'] = true;
                break;
        }
    }

    return [
        'valid' => empty($errors),
        'errors' => $errors,
        'data' => $valid_data
    ];
}
?>
```

### Example 2: Pagination System

```php
<?php
function paginate($total_items, $current_page = 1, $per_page = 10) {
    // Calculate total pages
    $total_pages = ceil($total_items / $per_page);

    // Validate current page
    if ($current_page < 1) {
        $current_page = 1;
    } elseif ($current_page > $total_pages) {
        $current_page = $total_pages;
    }

    // Calculate offset for database query
    $offset = ($current_page - 1) * $per_page;

    // Generate page links
    $links = [];

    // Previous button
    if ($current_page > 1) {
        $links[] = ['page' => $current_page - 1, 'label' => 'Previous'];
    }

    // Page numbers with ellipsis for large sets
    for ($i = 1; $i <= $total_pages; $i++) {
        // Always show first, last, current, and adjacent pages
        if ($i == 1 || $i == $total_pages ||
            ($i >= $current_page - 2 && $i <= $current_page + 2)) {
            $links[] = [
                'page' => $i,
                'label' => $i,
                'current' => ($i == $current_page)
            ];
        } elseif ($i == $current_page - 3 || $i == $current_page + 3) {
            $links[] = ['page' => null, 'label' => '...'];
        }
    }

    // Next button
    if ($current_page < $total_pages) {
        $links[] = ['page' => $current_page + 1, 'label' => 'Next'];
    }

    return [
        'current_page' => $current_page,
        'total_pages' => $total_pages,
        'per_page' => $per_page,
        'offset' => $offset,
        'links' => $links
    ];
}

// Usage
$pagination = paginate(250, 7);
foreach ($pagination['links'] as $link) {
    if ($link['page'] === null) {
        echo $link['label'] . ' ';
    } elseif (isset($link['current']) && $link['current']) {
        echo "[{$link['label']}] ";
    } else {
        echo "<a href='?page={$link['page']}'>{$link['label']}</a> ";
    }
}
?>
```

### Example 3: Game Loop - Rock, Paper, Scissors

```php
<?php
function playRockPaperScissors() {
    $choices = ['rock', 'paper', 'scissors'];
    $player_score = 0;
    $computer_score = 0;
    $rounds = 0;

    echo "=== Rock, Paper, Scissors ===\n";
    echo "First to 3 wins!\n\n";

    while ($player_score < 3 && $computer_score < 3) {
        $rounds++;
        echo "Round $rounds\n";
        echo "Choose: (r)ock, (p)aper, (s)cissors, or (q)uit: ";
        $input = strtolower(trim(fgets(STDIN)));

        // Handle quit
        if ($input === 'q' || $input === 'quit') {
            echo "Thanks for playing!\n";
            break;
        }

        // Convert shorthand to full choice
        switch ($input) {
            case 'r':
            case 'rock':
                $player_choice = 'rock';
                break;
            case 'p':
            case 'paper':
                $player_choice = 'paper';
                break;
            case 's':
            case 'scissors':
                $player_choice = 'scissors';
                break;
            default:
                echo "Invalid choice! Try again.\n";
                $rounds--;  // Don't count this as a round
                continue 2;  // Continue the while loop
        }

        // Computer's choice
        $computer_choice = $choices[array_rand($choices)];
        echo "You chose: $player_choice\n";
        echo "Computer chose: $computer_choice\n";

        // Determine winner
        if ($player_choice === $computer_choice) {
            echo "It's a tie!\n";
        } elseif (
            ($player_choice === 'rock' && $computer_choice === 'scissors') ||
            ($player_choice === 'paper' && $computer_choice === 'rock') ||
            ($player_choice === 'scissors' && $computer_choice === 'paper')
        ) {
            echo "You win this round!\n";
            $player_score++;
        } else {
            echo "Computer wins this round!\n";
            $computer_score++;
        }

        echo "Score: You $player_score - $computer_score Computer\n\n";
    }

    // Game over
    if ($player_score > $computer_score) {
        echo "🎉 Congratulations! You won the game!\n";
    } elseif ($computer_score > $player_score) {
        echo "💻 Computer wins! Better luck next time.\n";
    } else {
        echo "👔 It's a draw!\n";
    }

    echo "Final score after $rounds rounds: You $player_score - $computer_score Computer\n";
}

// Run the game
playRockPaperScissors();
?>
```

## Common Control Flow Pitfalls

### 1. The Assignment vs Comparison Trap
```php
<?php
// The bug
if ($user = 'admin') {  // Assignment, always true!
    echo "Admin access granted";  // This always runs
}

// What you meant
if ($user == 'admin') {  // Comparison
    echo "Admin access granted";
}

// Defensive programming (Yoda conditions)
if ('admin' == $user) {  // Can't accidentally assign to a literal
    echo "Admin access granted";
}
?>
```

### 2. The Infinite Loop
```php
<?php
// Forgot to increment
$i = 0;
while ($i < 10) {
    echo $i;
    // Oops, forgot $i++
    // This will run forever!
}

// Condition never becomes false
for ($i = 10; $i >= 0; $i++) {  // Incrementing instead of decrementing
    echo $i;
    // This will run forever!
}
?>
```

### 3. The Break/Continue Confusion
```php
<?php
// Using continue when you meant break
foreach ($items as $item) {
    if ($item === 'stop') {
        continue;  // Skips this iteration
        // Should be: break;  // Exits the loop
    }
    process($item);
}

// Not understanding nested loop breaks
for ($i = 0; $i < 3; $i++) {
    for ($j = 0; $j < 3; $j++) {
        if ($condition) {
            break;  // Only breaks inner loop
            // Use: break 2;  // To break both loops
        }
    }
}
?>
```

## Exercises: Practice Your Control Flow

### Exercise 1: FizzBuzz (The Classic)
```php
<?php
// Print numbers 1 to 100
// But: print "Fizz" for multiples of 3
//      print "Buzz" for multiples of 5
//      print "FizzBuzz" for multiples of both
?>
```

### Exercise 2: Prime Number Checker
```php
<?php
// Write a function that checks if a number is prime
// Use appropriate loops and conditions
// Handle edge cases (negative numbers, 0, 1, 2)
?>
```

### Exercise 3: Password Generator
```php
<?php
// Create a password generator that:
// - Takes length as parameter
// - Has options for uppercase, lowercase, numbers, symbols
// - Ensures at least one of each required type
// - Uses loops and conditions effectively
?>
```

### Exercise 4: Number Guessing Game
```php
<?php
// Build a number guessing game that:
// - Generates a random number 1-100
// - Gives hints (too high/too low)
// - Counts attempts
// - Has difficulty levels
// - Allows replay
?>
```

### Exercise 5: Calendar Display
```php
<?php
// Create a function that displays a calendar month
// - Takes month and year as parameters
// - Shows correct number of days
// - Handles leap years
// - Formats output as a grid
?>
```

## Best Practices

1. **Use the right tool for the job**
   - `foreach` for arrays
   - `for` when you need a counter
   - `while` for unknown iterations
   - `switch/match` for multiple value checks

2. **Keep conditions simple**
   - Extract complex conditions into well-named variables
   - Use functions for repeated condition logic

3. **Avoid deep nesting**
   - Use early returns/continues
   - Extract nested logic into functions
   - Consider restructuring the logic

4. **Be explicit with braces**
   - Always use braces, even for single-line blocks
   - It prevents bugs when adding lines later

5. **Initialize loop variables**
   - Declare and initialize before the loop when possible
   - Be careful with references in foreach loops

## Summary

Control flow structures are what transform PHP from a simple calculator into a powerful programming language. We've covered:

- **Decision making** with if/else/elseif
- **Multiple choice** with switch and match
- **Repetition** with while, do-while, for, and foreach
- **Flow control** with break and continue
- **Alternative syntax** for templates

These structures are the backbone of every PHP application you'll ever write. They're how you validate user input, process data sets, handle different scenarios, and make your programs actually *do* things rather than just store values.

In the next chapter, we'll learn about functions—reusable blocks of code that make your programs modular, maintainable, and DRY (Don't Repeat Yourself). You'll learn how to package your control flow logic into neat, reusable components that you can call whenever you need them.

---

*Remember: The best control flow is the one that makes your intent clear. If another developer (including future you) can understand what your code does at a glance, you've written it well. When in doubt, choose readability over cleverness.*