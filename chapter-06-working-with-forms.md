# Chapter 6: Working with Forms and User Input - Where PHP Meets the Real World

## The Gateway to Interactivity

Static websites are like TV—you can watch, but you can't interact. Forms change that. They're how users talk to your application: logging in, posting comments, uploading photos, buying products. If PHP is the engine of the web, forms are the steering wheel.

Here's the thing about user input: it's simultaneously the most important and most dangerous part of web development. Important because without it, you just have a digital brochure. Dangerous because users will input things you never imagined. If there's a text field on your site, someone will inevitably try to put the entire works of Shakespeare in it, or worse, malicious code.

## HTML Forms: The Basics

Before PHP can process data, HTML needs to collect it:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Contact Form</title>
</head>
<body>
    <form action="process.php" method="POST">
        <!-- Text input -->
        <label for="name">Name:</label>
        <input type="text" id="name" name="name" required>

        <!-- Email input -->
        <label for="email">Email:</label>
        <input type="email" id="email" name="email" required>

        <!-- Password input -->
        <label for="password">Password:</label>
        <input type="password" id="password" name="password">

        <!-- Textarea -->
        <label for="message">Message:</label>
        <textarea id="message" name="message" rows="4" cols="50"></textarea>

        <!-- Radio buttons -->
        <p>Gender:</p>
        <input type="radio" id="male" name="gender" value="male">
        <label for="male">Male</label>
        <input type="radio" id="female" name="gender" value="female">
        <label for="female">Female</label>
        <input type="radio" id="other" name="gender" value="other">
        <label for="other">Other</label>

        <!-- Checkboxes -->
        <p>Interests:</p>
        <input type="checkbox" name="interests[]" value="sports"> Sports
        <input type="checkbox" name="interests[]" value="music"> Music
        <input type="checkbox" name="interests[]" value="reading"> Reading

        <!-- Dropdown -->
        <label for="country">Country:</label>
        <select id="country" name="country">
            <option value="">Select...</option>
            <option value="us">United States</option>
            <option value="uk">United Kingdom</option>
            <option value="ca">Canada</option>
        </select>

        <!-- Hidden field -->
        <input type="hidden" name="form_id" value="contact_form_v1">

        <!-- Submit button -->
        <input type="submit" value="Send Message">
    </form>
</body>
</html>
```

### The Critical Form Attributes

```html
<!-- Method: How data is sent -->
<form method="GET">   <!-- Data in URL: page.php?name=value -->
<form method="POST">  <!-- Data in request body (invisible in URL) -->

<!-- Action: Where data goes -->
<form action="process.php">        <!-- Different file -->
<form action="">                    <!-- Same file -->
<form action="<?php echo $_SERVER['PHP_SELF']; ?>">  <!-- Explicitly same file -->

<!-- Enctype: How data is encoded (important for file uploads) -->
<form enctype="application/x-www-form-urlencoded">  <!-- Default -->
<form enctype="multipart/form-data">                <!-- For file uploads -->
<form enctype="text/plain">                         <!-- Don't use this -->
```

## GET vs POST: Choosing Your Method

```php
<?php
// GET: Data visible in URL
// http://example.com/search.php?q=php&category=tutorials
$search = $_GET['q'] ?? '';
$category = $_GET['category'] ?? '';

// Use GET for:
// - Search forms
// - Filters
// - Anything that should be bookmarkable
// - Idempotent operations (no side effects)

// POST: Data hidden in request body
$username = $_POST['username'] ?? '';
$password = $_POST['password'] ?? '';

// Use POST for:
// - Login forms
// - Data submission
// - File uploads
// - Operations that change data
// - Sensitive information

// REQUEST combines GET, POST, and COOKIE (avoid it)
$value = $_REQUEST['key'];  // Don't do this - be explicit
?>
```

## Receiving Form Data in PHP

```php
<?php
// Basic form processing
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    // Form was submitted
    $name = $_POST['name'] ?? '';
    $email = $_POST['email'] ?? '';
    $message = $_POST['message'] ?? '';

    // Process the data
    echo "Thank you, $name! We received your message.";
} else {
    // Display the form
    ?>
    <form method="POST">
        <input type="text" name="name" placeholder="Your name">
        <input type="email" name="email" placeholder="Your email">
        <textarea name="message" placeholder="Your message"></textarea>
        <input type="submit" value="Send">
    </form>
    <?php
}
?>
```

## Input Validation: Never Trust User Input

The golden rule: **NEVER trust user input**. Always validate on the server, even if you have client-side validation.

```php
<?php
function validateForm($data) {
    $errors = [];

    // Required field validation
    if (empty($data['name'])) {
        $errors['name'] = 'Name is required';
    } elseif (strlen($data['name']) < 2) {
        $errors['name'] = 'Name must be at least 2 characters';
    } elseif (strlen($data['name']) > 100) {
        $errors['name'] = 'Name is too long';
    } elseif (!preg_match("/^[a-zA-Z\s'-]+$/", $data['name'])) {
        $errors['name'] = 'Name contains invalid characters';
    }

    // Email validation
    if (empty($data['email'])) {
        $errors['email'] = 'Email is required';
    } elseif (!filter_var($data['email'], FILTER_VALIDATE_EMAIL)) {
        $errors['email'] = 'Invalid email format';
    } else {
        // Check if email domain exists
        $domain = substr(strrchr($data['email'], "@"), 1);
        if (!checkdnsrr($domain, "MX")) {
            $errors['email'] = 'Email domain does not exist';
        }
    }

    // Phone validation
    if (!empty($data['phone'])) {
        $phone = preg_replace('/[^0-9]/', '', $data['phone']);
        if (strlen($phone) < 10 || strlen($phone) > 15) {
            $errors['phone'] = 'Invalid phone number';
        }
    }

    // Age validation
    if (!empty($data['age'])) {
        if (!is_numeric($data['age'])) {
            $errors['age'] = 'Age must be a number';
        } elseif ($data['age'] < 13 || $data['age'] > 120) {
            $errors['age'] = 'Age must be between 13 and 120';
        }
    }

    // URL validation
    if (!empty($data['website'])) {
        if (!filter_var($data['website'], FILTER_VALIDATE_URL)) {
            $errors['website'] = 'Invalid URL format';
        } elseif (!in_array(parse_url($data['website'], PHP_URL_SCHEME), ['http', 'https'])) {
            $errors['website'] = 'URL must start with http:// or https://';
        }
    }

    // Date validation
    if (!empty($data['birth_date'])) {
        $date = DateTime::createFromFormat('Y-m-d', $data['birth_date']);
        if (!$date || $date->format('Y-m-d') !== $data['birth_date']) {
            $errors['birth_date'] = 'Invalid date format (use YYYY-MM-DD)';
        } elseif ($date > new DateTime()) {
            $errors['birth_date'] = 'Birth date cannot be in the future';
        } elseif ($date < new DateTime('-120 years')) {
            $errors['birth_date'] = 'Birth date is too far in the past';
        }
    }

    return $errors;
}

// Usage
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $errors = validateForm($_POST);

    if (empty($errors)) {
        // Process valid data
        echo "Form submitted successfully!";
    } else {
        // Display errors
        foreach ($errors as $field => $error) {
            echo "<p class='error'>$field: $error</p>";
        }
    }
}
?>
```

## Input Sanitization: Making Data Safe

Validation checks if data is correct; sanitization makes it safe:

```php
<?php
// Different sanitization for different contexts
function sanitizeInput($input, $type = 'text') {
    // Remove whitespace
    $input = trim($input);

    switch ($type) {
        case 'text':
            // Remove HTML and PHP tags
            $input = strip_tags($input);
            // Convert special characters to HTML entities
            $input = htmlspecialchars($input, ENT_QUOTES, 'UTF-8');
            break;

        case 'email':
            // Remove all illegal characters from email
            $input = filter_var($input, FILTER_SANITIZE_EMAIL);
            $input = strtolower($input);
            break;

        case 'url':
            // Remove all illegal characters from URL
            $input = filter_var($input, FILTER_SANITIZE_URL);
            break;

        case 'number':
            // Remove all except numbers, +, and -
            $input = filter_var($input, FILTER_SANITIZE_NUMBER_INT);
            break;

        case 'float':
            // Remove all except numbers, +, -, and .
            $input = filter_var($input, FILTER_SANITIZE_NUMBER_FLOAT, FILTER_FLAG_ALLOW_FRACTION);
            break;

        case 'filename':
            // Sanitize filename
            $input = preg_replace('/[^a-zA-Z0-9._-]/', '', $input);
            $input = preg_replace('/\.+/', '.', $input);  // Remove multiple dots
            break;

        case 'html':
            // Allow some HTML tags
            $allowed_tags = '<p><br><strong><em><u><a><ul><ol><li>';
            $input = strip_tags($input, $allowed_tags);
            break;
    }

    return $input;
}

// Example usage
$name = sanitizeInput($_POST['name'], 'text');
$email = sanitizeInput($_POST['email'], 'email');
$website = sanitizeInput($_POST['website'], 'url');
$age = sanitizeInput($_POST['age'], 'number');
$bio = sanitizeInput($_POST['bio'], 'html');
?>
```

## Preventing Common Attacks

### SQL Injection Prevention

```php
<?php
// NEVER do this - vulnerable to SQL injection
$email = $_POST['email'];
$password = $_POST['password'];
$query = "SELECT * FROM users WHERE email = '$email' AND password = '$password'";
// If someone enters: ' OR '1'='1
// Query becomes: SELECT * FROM users WHERE email = '' OR '1'='1' AND password = ''

// Do this instead - use prepared statements
$pdo = new PDO('mysql:host=localhost;dbname=myapp', 'user', 'pass');
$stmt = $pdo->prepare('SELECT * FROM users WHERE email = :email AND password = :password');
$stmt->execute([
    'email' => $_POST['email'],
    'password' => password_hash($_POST['password'], PASSWORD_DEFAULT)
]);
?>
```

### Cross-Site Scripting (XSS) Prevention

```php
<?php
// Vulnerable to XSS
echo "Welcome, " . $_POST['username'];
// If username contains: <script>alert('XSS')</script>

// Safe from XSS
echo "Welcome, " . htmlspecialchars($_POST['username'], ENT_QUOTES, 'UTF-8');

// For URLs in attributes
$url = $_POST['website'];
// Vulnerable: <a href="<?php echo $url; ?>">
// If $url is: javascript:alert('XSS')

// Safe approach
function safeUrl($url) {
    $url = filter_var($url, FILTER_SANITIZE_URL);
    $allowed_protocols = ['http', 'https'];
    $protocol = parse_url($url, PHP_URL_SCHEME);

    if (!in_array($protocol, $allowed_protocols)) {
        return '#';
    }

    return htmlspecialchars($url, ENT_QUOTES, 'UTF-8');
}
?>
```

### Cross-Site Request Forgery (CSRF) Prevention

```php
<?php
// Generate CSRF token
session_start();

function generateCSRFToken() {
    if (empty($_SESSION['csrf_token'])) {
        $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    }
    return $_SESSION['csrf_token'];
}

function verifyCSRFToken($token) {
    if (!isset($_SESSION['csrf_token'])) {
        return false;
    }
    return hash_equals($_SESSION['csrf_token'], $token);
}

// In your form
?>
<form method="POST">
    <input type="hidden" name="csrf_token" value="<?php echo generateCSRFToken(); ?>">
    <!-- Other form fields -->
</form>

<?php
// When processing form
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    if (!verifyCSRFToken($_POST['csrf_token'] ?? '')) {
        die('CSRF token validation failed');
    }
    // Process form...
}
?>
```

## Complete Form Processing Example

Let's build a registration form with all best practices:

```php
<?php
session_start();

// Configuration
define('MIN_PASSWORD_LENGTH', 8);
define('MAX_USERNAME_LENGTH', 30);

// CSRF Protection
function generateToken() {
    if (!isset($_SESSION['token'])) {
        $_SESSION['token'] = bin2hex(random_bytes(32));
    }
    return $_SESSION['token'];
}

function verifyToken($token) {
    return isset($_SESSION['token']) && hash_equals($_SESSION['token'], $token);
}

// Validation functions
function validateUsername($username) {
    if (empty($username)) {
        return 'Username is required';
    }
    if (strlen($username) < 3) {
        return 'Username must be at least 3 characters';
    }
    if (strlen($username) > MAX_USERNAME_LENGTH) {
        return 'Username is too long';
    }
    if (!preg_match('/^[a-zA-Z0-9_]+$/', $username)) {
        return 'Username can only contain letters, numbers, and underscores';
    }
    // Check if username exists (in real app, check database)
    $existing_users = ['admin', 'root', 'test'];
    if (in_array(strtolower($username), $existing_users)) {
        return 'Username already taken';
    }
    return null;
}

function validateEmail($email) {
    if (empty($email)) {
        return 'Email is required';
    }
    if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
        return 'Invalid email format';
    }
    // Verify domain
    $domain = substr(strrchr($email, "@"), 1);
    if (!checkdnsrr($domain, "MX")) {
        return 'Email domain appears invalid';
    }
    return null;
}

function validatePassword($password, $confirm) {
    if (empty($password)) {
        return 'Password is required';
    }
    if (strlen($password) < MIN_PASSWORD_LENGTH) {
        return 'Password must be at least ' . MIN_PASSWORD_LENGTH . ' characters';
    }
    if (!preg_match('/[A-Z]/', $password)) {
        return 'Password must contain at least one uppercase letter';
    }
    if (!preg_match('/[a-z]/', $password)) {
        return 'Password must contain at least one lowercase letter';
    }
    if (!preg_match('/[0-9]/', $password)) {
        return 'Password must contain at least one number';
    }
    if (!preg_match('/[^A-Za-z0-9]/', $password)) {
        return 'Password must contain at least one special character';
    }
    if ($password !== $confirm) {
        return 'Passwords do not match';
    }
    return null;
}

// Process form
$errors = [];
$success = false;
$form_data = [
    'username' => '',
    'email' => '',
    'newsletter' => false,
    'terms' => false
];

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    // Verify CSRF token
    if (!verifyToken($_POST['csrf_token'] ?? '')) {
        die('Invalid request');
    }

    // Collect and sanitize input
    $form_data['username'] = trim($_POST['username'] ?? '');
    $form_data['email'] = trim($_POST['email'] ?? '');
    $form_data['newsletter'] = isset($_POST['newsletter']);
    $form_data['terms'] = isset($_POST['terms']);
    $password = $_POST['password'] ?? '';
    $confirm_password = $_POST['confirm_password'] ?? '';

    // Validate
    if ($error = validateUsername($form_data['username'])) {
        $errors['username'] = $error;
    }

    if ($error = validateEmail($form_data['email'])) {
        $errors['email'] = $error;
    }

    if ($error = validatePassword($password, $confirm_password)) {
        $errors['password'] = $error;
    }

    if (!$form_data['terms']) {
        $errors['terms'] = 'You must accept the terms and conditions';
    }

    // If no errors, process registration
    if (empty($errors)) {
        // Hash password
        $hashed_password = password_hash($password, PASSWORD_DEFAULT);

        // In real app, save to database
        // $user_id = saveUser($form_data['username'], $form_data['email'], $hashed_password);

        // Clear form data
        $form_data = [
            'username' => '',
            'email' => '',
            'newsletter' => false,
            'terms' => false
        ];

        // Regenerate session ID for security
        session_regenerate_id(true);

        $success = true;
    }
}
?>

<!DOCTYPE html>
<html>
<head>
    <title>Registration Form</title>
    <style>
        .error { color: red; font-size: 14px; }
        .success { color: green; padding: 10px; background: #e8f5e9; }
        .form-group { margin-bottom: 15px; }
        label { display: block; margin-bottom: 5px; }
        input[type="text"], input[type="email"], input[type="password"] {
            width: 300px; padding: 8px; border: 1px solid #ddd;
        }
        .error-input { border-color: red; }
    </style>
</head>
<body>
    <h1>Create Account</h1>

    <?php if ($success): ?>
        <div class="success">
            Registration successful! Check your email to activate your account.
        </div>
    <?php else: ?>
        <form method="POST" novalidate>
            <input type="hidden" name="csrf_token" value="<?php echo generateToken(); ?>">

            <div class="form-group">
                <label for="username">Username*</label>
                <input
                    type="text"
                    id="username"
                    name="username"
                    value="<?php echo htmlspecialchars($form_data['username']); ?>"
                    class="<?php echo isset($errors['username']) ? 'error-input' : ''; ?>"
                    maxlength="<?php echo MAX_USERNAME_LENGTH; ?>"
                >
                <?php if (isset($errors['username'])): ?>
                    <div class="error"><?php echo $errors['username']; ?></div>
                <?php endif; ?>
            </div>

            <div class="form-group">
                <label for="email">Email*</label>
                <input
                    type="email"
                    id="email"
                    name="email"
                    value="<?php echo htmlspecialchars($form_data['email']); ?>"
                    class="<?php echo isset($errors['email']) ? 'error-input' : ''; ?>"
                >
                <?php if (isset($errors['email'])): ?>
                    <div class="error"><?php echo $errors['email']; ?></div>
                <?php endif; ?>
            </div>

            <div class="form-group">
                <label for="password">Password*</label>
                <input
                    type="password"
                    id="password"
                    name="password"
                    class="<?php echo isset($errors['password']) ? 'error-input' : ''; ?>"
                >
                <small>Min 8 chars, include uppercase, lowercase, number, and special char</small>
            </div>

            <div class="form-group">
                <label for="confirm_password">Confirm Password*</label>
                <input
                    type="password"
                    id="confirm_password"
                    name="confirm_password"
                    class="<?php echo isset($errors['password']) ? 'error-input' : ''; ?>"
                >
                <?php if (isset($errors['password'])): ?>
                    <div class="error"><?php echo $errors['password']; ?></div>
                <?php endif; ?>
            </div>

            <div class="form-group">
                <label>
                    <input
                        type="checkbox"
                        name="newsletter"
                        <?php echo $form_data['newsletter'] ? 'checked' : ''; ?>
                    >
                    Subscribe to newsletter
                </label>
            </div>

            <div class="form-group">
                <label>
                    <input
                        type="checkbox"
                        name="terms"
                        <?php echo $form_data['terms'] ? 'checked' : ''; ?>
                    >
                    I accept the terms and conditions*
                </label>
                <?php if (isset($errors['terms'])): ?>
                    <div class="error"><?php echo $errors['terms']; ?></div>
                <?php endif; ?>
            </div>

            <button type="submit">Create Account</button>
        </form>
    <?php endif; ?>

    <script>
        // Client-side validation (optional but nice UX)
        document.querySelector('form').addEventListener('submit', function(e) {
            let hasErrors = false;

            // Username validation
            const username = document.getElementById('username');
            if (username.value.length < 3) {
                alert('Username must be at least 3 characters');
                hasErrors = true;
            }

            // Email validation
            const email = document.getElementById('email');
            const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            if (!emailRegex.test(email.value)) {
                alert('Please enter a valid email');
                hasErrors = true;
            }

            // Password match
            const password = document.getElementById('password');
            const confirm = document.getElementById('confirm_password');
            if (password.value !== confirm.value) {
                alert('Passwords do not match');
                hasErrors = true;
            }

            if (hasErrors) {
                e.preventDefault();
            }
        });
    </script>
</body>
</html>
```

## Working with Different Input Types

### Handling Checkboxes

```php
<?php
// Single checkbox
$subscribe = isset($_POST['subscribe']) ? 1 : 0;

// Multiple checkboxes (array)
$interests = $_POST['interests'] ?? [];
// Validate each interest
$valid_interests = ['sports', 'music', 'tech', 'cooking'];
$interests = array_intersect($interests, $valid_interests);

// In the form, use array notation
?>
<input type="checkbox" name="interests[]" value="sports"> Sports
<input type="checkbox" name="interests[]" value="music"> Music
<input type="checkbox" name="interests[]" value="tech"> Technology
```

### Handling Radio Buttons

```php
<?php
// Radio buttons send single value
$gender = $_POST['gender'] ?? '';

// Validate against allowed values
$valid_genders = ['male', 'female', 'other', 'prefer_not_say'];
if (!in_array($gender, $valid_genders)) {
    $gender = '';
}

// Generate radio buttons dynamically
$options = [
    'male' => 'Male',
    'female' => 'Female',
    'other' => 'Other',
    'prefer_not_say' => 'Prefer not to say'
];

foreach ($options as $value => $label) {
    $checked = ($gender === $value) ? 'checked' : '';
    echo "<label><input type='radio' name='gender' value='$value' $checked> $label</label>";
}
?>
```

### Handling Select Dropdowns

```php
<?php
// Single select
$country = $_POST['country'] ?? '';

// Multiple select
$languages = $_POST['languages'] ?? [];

// Generate select options
$countries = [
    'us' => 'United States',
    'uk' => 'United Kingdom',
    'ca' => 'Canada',
    'au' => 'Australia'
];
?>

<select name="country">
    <option value="">Select Country</option>
    <?php foreach ($countries as $code => $name): ?>
        <option value="<?php echo $code; ?>" <?php echo $country === $code ? 'selected' : ''; ?>>
            <?php echo htmlspecialchars($name); ?>
        </option>
    <?php endforeach; ?>
</select>

<!-- Multiple select -->
<select name="languages[]" multiple size="4">
    <?php
    $all_languages = ['php', 'javascript', 'python', 'ruby', 'java'];
    foreach ($all_languages as $lang):
    ?>
        <option value="<?php echo $lang; ?>" <?php echo in_array($lang, $languages) ? 'selected' : ''; ?>>
            <?php echo ucfirst($lang); ?>
        </option>
    <?php endforeach; ?>
</select>
```

### Handling File Uploads

```php
<?php
// File upload form must have enctype="multipart/form-data"
if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_FILES['upload'])) {
    $upload_dir = 'uploads/';
    $max_size = 5 * 1024 * 1024; // 5MB
    $allowed_types = ['jpg', 'jpeg', 'png', 'gif', 'pdf'];

    $file = $_FILES['upload'];

    // Check for upload errors
    if ($file['error'] !== UPLOAD_ERR_OK) {
        $error_messages = [
            UPLOAD_ERR_INI_SIZE => 'File exceeds upload_max_filesize',
            UPLOAD_ERR_FORM_SIZE => 'File exceeds MAX_FILE_SIZE',
            UPLOAD_ERR_PARTIAL => 'File was only partially uploaded',
            UPLOAD_ERR_NO_FILE => 'No file was uploaded',
            UPLOAD_ERR_NO_TMP_DIR => 'Missing temporary folder',
            UPLOAD_ERR_CANT_WRITE => 'Failed to write file to disk',
            UPLOAD_ERR_EXTENSION => 'File upload stopped by extension'
        ];
        $error = $error_messages[$file['error']] ?? 'Unknown upload error';
    }

    // Validate file size
    elseif ($file['size'] > $max_size) {
        $error = 'File is too large. Maximum size: ' . ($max_size / 1024 / 1024) . 'MB';
    }

    // Validate file type
    else {
        $file_ext = strtolower(pathinfo($file['name'], PATHINFO_EXTENSION));

        if (!in_array($file_ext, $allowed_types)) {
            $error = 'Invalid file type. Allowed: ' . implode(', ', $allowed_types);
        }

        // Additional MIME type check for images
        elseif (in_array($file_ext, ['jpg', 'jpeg', 'png', 'gif'])) {
            $image_info = getimagesize($file['tmp_name']);
            if ($image_info === false) {
                $error = 'Invalid image file';
            }
        }
    }

    // If no errors, move the file
    if (!isset($error)) {
        // Generate unique filename
        $new_name = uniqid() . '_' . time() . '.' . $file_ext;
        $destination = $upload_dir . $new_name;

        // Create upload directory if it doesn't exist
        if (!is_dir($upload_dir)) {
            mkdir($upload_dir, 0755, true);
        }

        if (move_uploaded_file($file['tmp_name'], $destination)) {
            $success = "File uploaded successfully: $new_name";

            // For images, you might want to resize
            if (in_array($file_ext, ['jpg', 'jpeg', 'png', 'gif'])) {
                // resizeImage($destination, 800, 600);
            }
        } else {
            $error = 'Failed to save uploaded file';
        }
    }
}
?>

<form method="POST" enctype="multipart/form-data">
    <input type="hidden" name="MAX_FILE_SIZE" value="<?php echo $max_size; ?>">
    <input type="file" name="upload" accept="image/*,.pdf">
    <input type="submit" value="Upload">
</form>

<?php if (isset($error)): ?>
    <div class="error"><?php echo $error; ?></div>
<?php elseif (isset($success)): ?>
    <div class="success"><?php echo $success; ?></div>
<?php endif; ?>
```

## AJAX Form Submission

Modern forms often submit via AJAX for better UX:

```php
<?php
// ajax_handler.php
header('Content-Type: application/json');

if ($_SERVER['REQUEST_METHOD'] !== 'POST') {
    http_response_code(405);
    echo json_encode(['error' => 'Method not allowed']);
    exit;
}

// Process form data
$response = [
    'success' => false,
    'errors' => [],
    'message' => ''
];

// Validate input
$name = $_POST['name'] ?? '';
$email = $_POST['email'] ?? '';

if (empty($name)) {
    $response['errors']['name'] = 'Name is required';
}

if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
    $response['errors']['email'] = 'Invalid email';
}

if (empty($response['errors'])) {
    // Process successful submission
    $response['success'] = true;
    $response['message'] = 'Form submitted successfully!';

    // In real app, save to database
    // saveFormData($name, $email);
} else {
    http_response_code(400);
}

echo json_encode($response);
?>

<!-- HTML with AJAX -->
<!DOCTYPE html>
<html>
<head>
    <title>AJAX Form</title>
</head>
<body>
    <form id="ajaxForm">
        <div>
            <input type="text" name="name" placeholder="Name">
            <span class="error" id="name-error"></span>
        </div>
        <div>
            <input type="email" name="email" placeholder="Email">
            <span class="error" id="email-error"></span>
        </div>
        <button type="submit">Submit</button>
    </form>

    <div id="message"></div>

    <script>
    document.getElementById('ajaxForm').addEventListener('submit', async (e) => {
        e.preventDefault();

        // Clear previous errors
        document.querySelectorAll('.error').forEach(el => el.textContent = '');

        // Get form data
        const formData = new FormData(e.target);

        try {
            const response = await fetch('ajax_handler.php', {
                method: 'POST',
                body: formData
            });

            const data = await response.json();

            if (data.success) {
                document.getElementById('message').innerHTML =
                    `<div class="success">${data.message}</div>`;
                e.target.reset();
            } else {
                // Display errors
                for (const [field, error] of Object.entries(data.errors)) {
                    const errorEl = document.getElementById(`${field}-error`);
                    if (errorEl) {
                        errorEl.textContent = error;
                    }
                }
            }
        } catch (error) {
            document.getElementById('message').innerHTML =
                `<div class="error">An error occurred. Please try again.</div>`;
        }
    });
    </script>
</body>
</html>
```

## Form Builder Class

Let's create a reusable form builder:

```php
<?php
class FormBuilder {
    private $html = '';
    private $errors = [];
    private $values = [];

    public function __construct($errors = [], $values = []) {
        $this->errors = $errors;
        $this->values = $values;
    }

    public function open($action = '', $method = 'POST', $attributes = []) {
        $attrs = $this->buildAttributes($attributes);
        $this->html .= "<form action='$action' method='$method' $attrs>\n";

        // Add CSRF token
        if ($method === 'POST') {
            $this->hidden('csrf_token', $this->generateCSRFToken());
        }

        return $this;
    }

    public function close() {
        $this->html .= "</form>\n";
        return $this;
    }

    public function text($name, $label = '', $attributes = []) {
        $value = $this->getValue($name);
        $error = $this->getError($name);
        $attrs = $this->buildAttributes($attributes);

        $html = "<div class='form-group'>\n";
        if ($label) {
            $html .= "<label for='$name'>$label</label>\n";
        }
        $html .= "<input type='text' id='$name' name='$name' value='$value' $attrs>\n";
        if ($error) {
            $html .= "<span class='error'>$error</span>\n";
        }
        $html .= "</div>\n";

        $this->html .= $html;
        return $this;
    }

    public function email($name, $label = '', $attributes = []) {
        $attributes['type'] = 'email';
        return $this->input($name, $label, $attributes);
    }

    public function password($name, $label = '', $attributes = []) {
        $attributes['type'] = 'password';
        return $this->input($name, $label, $attributes);
    }

    public function textarea($name, $label = '', $attributes = []) {
        $value = $this->getValue($name);
        $error = $this->getError($name);
        $attrs = $this->buildAttributes($attributes);

        $html = "<div class='form-group'>\n";
        if ($label) {
            $html .= "<label for='$name'>$label</label>\n";
        }
        $html .= "<textarea id='$name' name='$name' $attrs>$value</textarea>\n";
        if ($error) {
            $html .= "<span class='error'>$error</span>\n";
        }
        $html .= "</div>\n";

        $this->html .= $html;
        return $this;
    }

    public function select($name, $label = '', $options = [], $attributes = []) {
        $value = $this->getValue($name);
        $error = $this->getError($name);
        $attrs = $this->buildAttributes($attributes);

        $html = "<div class='form-group'>\n";
        if ($label) {
            $html .= "<label for='$name'>$label</label>\n";
        }
        $html .= "<select id='$name' name='$name' $attrs>\n";

        foreach ($options as $val => $text) {
            $selected = ($value == $val) ? 'selected' : '';
            $html .= "<option value='$val' $selected>$text</option>\n";
        }

        $html .= "</select>\n";
        if ($error) {
            $html .= "<span class='error'>$error</span>\n";
        }
        $html .= "</div>\n";

        $this->html .= $html;
        return $this;
    }

    public function checkbox($name, $label = '', $value = '1', $attributes = []) {
        $checked = $this->getValue($name) ? 'checked' : '';
        $attrs = $this->buildAttributes($attributes);

        $html = "<div class='form-group'>\n";
        $html .= "<label><input type='checkbox' name='$name' value='$value' $checked $attrs> $label</label>\n";
        $html .= "</div>\n";

        $this->html .= $html;
        return $this;
    }

    public function radio($name, $label = '', $options = [], $attributes = []) {
        $value = $this->getValue($name);
        $error = $this->getError($name);

        $html = "<div class='form-group'>\n";
        if ($label) {
            $html .= "<label>$label</label>\n";
        }

        foreach ($options as $val => $text) {
            $checked = ($value == $val) ? 'checked' : '';
            $html .= "<label><input type='radio' name='$name' value='$val' $checked> $text</label>\n";
        }

        if ($error) {
            $html .= "<span class='error'>$error</span>\n";
        }
        $html .= "</div>\n";

        $this->html .= $html;
        return $this;
    }

    public function hidden($name, $value) {
        $this->html .= "<input type='hidden' name='$name' value='$value'>\n";
        return $this;
    }

    public function submit($text = 'Submit', $attributes = []) {
        $attrs = $this->buildAttributes($attributes);
        $this->html .= "<button type='submit' $attrs>$text</button>\n";
        return $this;
    }

    public function render() {
        return $this->html;
    }

    private function input($name, $label = '', $attributes = []) {
        $type = $attributes['type'] ?? 'text';
        $value = ($type !== 'password') ? $this->getValue($name) : '';
        $error = $this->getError($name);
        $attrs = $this->buildAttributes($attributes);

        $html = "<div class='form-group'>\n";
        if ($label) {
            $html .= "<label for='$name'>$label</label>\n";
        }
        $html .= "<input type='$type' id='$name' name='$name' value='$value' $attrs>\n";
        if ($error) {
            $html .= "<span class='error'>$error</span>\n";
        }
        $html .= "</div>\n";

        $this->html .= $html;
        return $this;
    }

    private function getValue($name) {
        return htmlspecialchars($this->values[$name] ?? '', ENT_QUOTES, 'UTF-8');
    }

    private function getError($name) {
        return $this->errors[$name] ?? '';
    }

    private function buildAttributes($attributes) {
        $attrs = [];
        foreach ($attributes as $key => $value) {
            if ($key === 'type') continue; // Skip type attribute
            $attrs[] = "$key='$value'";
        }
        return implode(' ', $attrs);
    }

    private function generateCSRFToken() {
        if (!isset($_SESSION['csrf_token'])) {
            $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
        }
        return $_SESSION['csrf_token'];
    }
}

// Usage example
session_start();

$errors = [];
$values = $_POST;

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    // Validate form...
}

$form = new FormBuilder($errors, $values);
echo $form->open('', 'POST', ['class' => 'my-form'])
    ->text('username', 'Username', ['required' => 'required', 'maxlength' => '30'])
    ->email('email', 'Email Address', ['required' => 'required'])
    ->password('password', 'Password', ['required' => 'required'])
    ->password('confirm', 'Confirm Password', ['required' => 'required'])
    ->select('country', 'Country', [
        '' => 'Select...',
        'us' => 'United States',
        'uk' => 'United Kingdom',
        'ca' => 'Canada'
    ])
    ->checkbox('newsletter', 'Subscribe to newsletter')
    ->checkbox('terms', 'I agree to terms and conditions')
    ->submit('Create Account', ['class' => 'btn btn-primary'])
    ->close()
    ->render();
?>
```

## Form Security Best Practices

### 1. Always Validate Server-Side
```php
<?php
// Even if you have JavaScript validation
// ALWAYS validate on the server
// Client-side validation is just for UX
?>
```

### 2. Use Prepared Statements
```php
<?php
// Never concatenate user input into SQL
$stmt = $pdo->prepare('INSERT INTO users (name, email) VALUES (?, ?)');
$stmt->execute([$name, $email]);
?>
```

### 3. Implement Rate Limiting
```php
<?php
function rateLimit($identifier, $max_attempts = 5, $window = 300) {
    $key = "rate_limit:$identifier";
    $attempts = $_SESSION[$key] ?? [];

    // Remove old attempts
    $attempts = array_filter($attempts, function($time) use ($window) {
        return $time > (time() - $window);
    });

    if (count($attempts) >= $max_attempts) {
        return false; // Too many attempts
    }

    $attempts[] = time();
    $_SESSION[$key] = $attempts;
    return true;
}

// Usage
if (!rateLimit($_SERVER['REMOTE_ADDR'])) {
    die('Too many attempts. Please try again later.');
}
?>
```

### 4. Use HTTPS
```php
<?php
// Force HTTPS for forms
if (!isset($_SERVER['HTTPS']) || $_SERVER['HTTPS'] !== 'on') {
    header('Location: https://' . $_SERVER['HTTP_HOST'] . $_SERVER['REQUEST_URI']);
    exit;
}
?>
```

### 5. Implement Honeypot Fields
```php
<?php
// Add hidden field that bots will fill
// Real users won't see it
?>
<div style="display:none;">
    <input type="text" name="website" value="">
</div>

<?php
// Check honeypot
if (!empty($_POST['website'])) {
    // It's a bot!
    die('Spam detected');
}
?>
```

## Exercises

### Exercise 1: Contact Form with Multiple Validations
Create a contact form that includes:
- Name, email, phone, subject, message
- Multiple validation rules per field
- CSRF protection
- Rate limiting
- Success/error messages

### Exercise 2: Dynamic Form Generator
Build a form generator that creates forms from JSON configuration:
```php
$config = [
    'fields' => [
        ['type' => 'text', 'name' => 'name', 'label' => 'Name', 'required' => true],
        ['type' => 'email', 'name' => 'email', 'label' => 'Email', 'required' => true]
    ]
];
```

### Exercise 3: Multi-Step Form
Create a wizard-style form that:
- Saves progress between steps
- Validates each step before proceeding
- Shows progress indicator
- Allows going back to previous steps

### Exercise 4: File Upload Gallery
Build an image upload system that:
- Accepts multiple images
- Validates file types and sizes
- Creates thumbnails
- Displays uploaded images in a gallery

### Exercise 5: Form with Dependent Fields
Create a form where fields change based on other selections:
- Country/State dropdowns
- Show/hide fields based on checkboxes
- Dynamic validation rules

## Summary

Forms are where your PHP application comes alive, transforming from static pages to interactive experiences. We've covered:

- **Form basics** with different input types and methods
- **Validation** to ensure data integrity
- **Sanitization** to make data safe
- **Security** to protect against common attacks
- **File uploads** with proper validation
- **AJAX submission** for modern UX
- **Form builders** for reusable components

Remember: Never trust user input. Validate everything, sanitize for context, and always assume users will do the unexpected. If you have a form field, someone will try to break it—either accidentally or intentionally. It's not a matter of if, but when.

Next in Chapter 7, we'll explore sessions and cookies, learning how to maintain state across page requests and build features like user authentication, shopping carts, and personalized experiences.

---

*Pro tip: The best form is the one users actually complete. Make validation helpful, not punitive. Show clear error messages, preserve user input when validation fails, and make the happy path as smooth as possible. Your conversion rates will thank you.*