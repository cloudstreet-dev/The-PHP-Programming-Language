# Chapter 9: Error Handling and Debugging - When Things Go Wrong (And They Will)

## The Reality of Bugs

Let me tell you a secret: every programmer writes bugs. Even the most experienced developers write bugs daily. The difference between junior and senior developers isn't that seniors don't make mistakes—it's that they've gotten really good at finding and fixing them quickly. Debugging isn't a skill you use when you're bad at programming; it's a skill that makes you good at programming.

PHP has evolved from showing cryptic error messages (or worse, white screens of death) to providing sophisticated debugging tools. But here's the catch: these tools only help if you know how to use them. A good error handling strategy can mean the difference between spending 5 minutes or 5 hours tracking down a problem.

## Understanding PHP Errors

PHP has several types of errors, each with different severity levels:

```php
<?php
// Error levels (most common ones)
// E_ERROR      - Fatal run-time errors (execution stops)
// E_WARNING    - Run-time warnings (execution continues)
// E_PARSE      - Compile-time parse errors
// E_NOTICE     - Run-time notices (minor issues)
// E_STRICT     - Suggestions for forward compatibility
// E_DEPRECATED - Warnings about deprecated features

// Examples of each error type

// E_ERROR - Fatal error
function causeError() {
    nonexistent_function(); // Fatal error: Call to undefined function
}

// E_WARNING - Warning
$file = fopen('nonexistent.txt', 'r'); // Warning: failed to open stream

// E_NOTICE - Notice
echo $undefined_variable; // Notice: Undefined variable

// E_PARSE - Parse error
// if ($x == 1 { echo "x"; } // Parse error: syntax error

// E_DEPRECATED - Deprecated feature
// $obj =& new stdClass(); // Deprecated: Assigning new by reference

// Configure error reporting
error_reporting(E_ALL); // Report all errors
error_reporting(E_ALL & ~E_NOTICE); // All except notices
error_reporting(E_ERROR | E_WARNING | E_PARSE); // Only serious errors
error_reporting(0); // Turn off error reporting (never do this in development!)

// Display errors (development vs production)
ini_set('display_errors', 1); // Development
ini_set('display_startup_errors', 1); // Development
ini_set('log_errors', 1); // Production
ini_set('error_log', '/path/to/error.log'); // Production
?>
```

## Custom Error Handlers

Take control of how PHP handles errors:

```php
<?php
class ErrorHandler {
    private $error_levels = [
        E_ERROR             => 'Fatal Error',
        E_WARNING           => 'Warning',
        E_PARSE             => 'Parse Error',
        E_NOTICE            => 'Notice',
        E_CORE_ERROR        => 'Core Error',
        E_CORE_WARNING      => 'Core Warning',
        E_COMPILE_ERROR     => 'Compile Error',
        E_COMPILE_WARNING   => 'Compile Warning',
        E_USER_ERROR        => 'User Error',
        E_USER_WARNING      => 'User Warning',
        E_USER_NOTICE       => 'User Notice',
        E_STRICT            => 'Strict Notice',
        E_RECOVERABLE_ERROR => 'Recoverable Error',
        E_DEPRECATED        => 'Deprecated',
        E_USER_DEPRECATED   => 'User Deprecated'
    ];

    private $log_file;
    private $email_errors = false;
    private $email_to;
    private $development_mode;

    public function __construct($log_file = null, $development_mode = true) {
        $this->log_file = $log_file ?: 'errors.log';
        $this->development_mode = $development_mode;
    }

    public function register() {
        set_error_handler([$this, 'handleError']);
        set_exception_handler([$this, 'handleException']);
        register_shutdown_function([$this, 'handleShutdown']);
    }

    public function handleError($level, $message, $file = '', $line = 0) {
        // Check if error reporting is turned off
        if (!(error_reporting() & $level)) {
            return false;
        }

        $error_type = $this->error_levels[$level] ?? 'Unknown Error';

        // Format error message
        $error = [
            'type' => $error_type,
            'message' => $message,
            'file' => $file,
            'line' => $line,
            'time' => date('Y-m-d H:i:s'),
            'url' => $_SERVER['REQUEST_URI'] ?? 'CLI',
            'method' => $_SERVER['REQUEST_METHOD'] ?? 'CLI',
            'ip' => $_SERVER['REMOTE_ADDR'] ?? '127.0.0.1',
            'user_agent' => $_SERVER['HTTP_USER_AGENT'] ?? 'CLI'
        ];

        // Log error
        $this->logError($error);

        // Send email for critical errors
        if ($this->email_errors && in_array($level, [E_ERROR, E_PARSE, E_CORE_ERROR, E_COMPILE_ERROR])) {
            $this->sendErrorEmail($error);
        }

        // Display error in development
        if ($this->development_mode) {
            $this->displayError($error);
        } else {
            // In production, show user-friendly message
            if (in_array($level, [E_ERROR, E_PARSE, E_CORE_ERROR, E_COMPILE_ERROR])) {
                $this->displayProductionError();
            }
        }

        // Don't execute PHP internal error handler
        return true;
    }

    public function handleException($exception) {
        $error = [
            'type' => 'Exception',
            'message' => $exception->getMessage(),
            'file' => $exception->getFile(),
            'line' => $exception->getLine(),
            'time' => date('Y-m-d H:i:s'),
            'trace' => $exception->getTraceAsString(),
            'url' => $_SERVER['REQUEST_URI'] ?? 'CLI',
            'method' => $_SERVER['REQUEST_METHOD'] ?? 'CLI'
        ];

        $this->logError($error);

        if ($this->email_errors) {
            $this->sendErrorEmail($error);
        }

        if ($this->development_mode) {
            $this->displayException($exception);
        } else {
            $this->displayProductionError();
        }
    }

    public function handleShutdown() {
        $error = error_get_last();

        if ($error && in_array($error['type'], [E_ERROR, E_PARSE, E_CORE_ERROR, E_COMPILE_ERROR])) {
            $this->handleError($error['type'], $error['message'], $error['file'], $error['line']);
        }
    }

    private function logError($error) {
        $log_message = sprintf(
            "[%s] %s: %s in %s on line %d\n",
            $error['time'],
            $error['type'],
            $error['message'],
            $error['file'],
            $error['line']
        );

        if (isset($error['trace'])) {
            $log_message .= "Stack trace:\n" . $error['trace'] . "\n";
        }

        $log_message .= sprintf(
            "Request: %s %s from %s\n",
            $error['method'] ?? 'N/A',
            $error['url'] ?? 'N/A',
            $error['ip'] ?? 'N/A'
        );

        $log_message .= str_repeat('-', 80) . "\n";

        error_log($log_message, 3, $this->log_file);
    }

    private function displayError($error) {
        if (php_sapi_name() === 'cli') {
            // CLI output
            echo "\n\033[31m{$error['type']}: {$error['message']}\033[0m\n";
            echo "File: {$error['file']}:{$error['line']}\n";
        } else {
            // Web output
            ?>
            <!DOCTYPE html>
            <html>
            <head>
                <title>Error</title>
                <style>
                    body { font-family: sans-serif; margin: 20px; }
                    .error { background: #f8d7da; border: 1px solid #f5c6cb; padding: 15px; border-radius: 5px; }
                    .error h2 { color: #721c24; margin-top: 0; }
                    .error-details { background: #f8f9fa; padding: 10px; margin-top: 10px; border-radius: 3px; }
                    .error-file { color: #004085; }
                    .error-line { color: #856404; }
                    pre { background: #f8f9fa; padding: 10px; overflow-x: auto; }
                </style>
            </head>
            <body>
                <div class="error">
                    <h2><?php echo htmlspecialchars($error['type']); ?></h2>
                    <p><?php echo htmlspecialchars($error['message']); ?></p>
                    <div class="error-details">
                        <span class="error-file">File: <?php echo htmlspecialchars($error['file']); ?></span><br>
                        <span class="error-line">Line: <?php echo htmlspecialchars($error['line']); ?></span>
                    </div>
                    <?php if (isset($error['trace'])): ?>
                        <h3>Stack Trace:</h3>
                        <pre><?php echo htmlspecialchars($error['trace']); ?></pre>
                    <?php endif; ?>
                </div>
            </body>
            </html>
            <?php
        }
    }

    private function displayException($exception) {
        if (php_sapi_name() === 'cli') {
            echo "\n\033[31mUncaught Exception: " . $exception->getMessage() . "\033[0m\n";
            echo "File: " . $exception->getFile() . ":" . $exception->getLine() . "\n";
            echo "Stack trace:\n" . $exception->getTraceAsString() . "\n";
        } else {
            ?>
            <!DOCTYPE html>
            <html>
            <head>
                <title>Exception</title>
                <style>
                    body { font-family: monospace; margin: 20px; background: #f8f9fa; }
                    .exception { background: white; border-left: 4px solid #dc3545; padding: 20px; }
                    .exception h1 { color: #dc3545; margin-top: 0; }
                    .trace { background: #263238; color: #aed581; padding: 15px; overflow-x: auto; }
                    .trace-item { margin-bottom: 10px; padding: 10px; background: #37474f; }
                    .file { color: #4fc3f7; }
                    .line { color: #ffd54f; }
                    .function { color: #81c784; }
                </style>
            </head>
            <body>
                <div class="exception">
                    <h1>Uncaught <?php echo get_class($exception); ?></h1>
                    <h2><?php echo htmlspecialchars($exception->getMessage()); ?></h2>
                    <p>
                        <span class="file"><?php echo htmlspecialchars($exception->getFile()); ?></span>:<span class="line"><?php echo $exception->getLine(); ?></span>
                    </p>
                    <div class="trace">
                        <h3>Stack Trace:</h3>
                        <?php foreach ($exception->getTrace() as $i => $trace): ?>
                            <div class="trace-item">
                                #<?php echo $i; ?>
                                <?php if (isset($trace['file'])): ?>
                                    <span class="file"><?php echo htmlspecialchars($trace['file']); ?></span>(<span class="line"><?php echo $trace['line']; ?></span>)
                                <?php endif; ?>
                                <?php if (isset($trace['class'])): ?>
                                    <span class="function"><?php echo htmlspecialchars($trace['class'] . $trace['type'] . $trace['function']); ?>()</span>
                                <?php elseif (isset($trace['function'])): ?>
                                    <span class="function"><?php echo htmlspecialchars($trace['function']); ?>()</span>
                                <?php endif; ?>
                            </div>
                        <?php endforeach; ?>
                    </div>
                </div>
            </body>
            </html>
            <?php
        }
    }

    private function displayProductionError() {
        if (php_sapi_name() === 'cli') {
            echo "\nAn error occurred. Please check the error log for details.\n";
        } else {
            http_response_code(500);
            ?>
            <!DOCTYPE html>
            <html>
            <head>
                <title>Error</title>
                <style>
                    body { font-family: sans-serif; text-align: center; padding: 50px; }
                    h1 { color: #dc3545; }
                    p { color: #6c757d; }
                </style>
            </head>
            <body>
                <h1>Oops! Something went wrong.</h1>
                <p>We're sorry, but something went wrong. Please try again later.</p>
                <p>Error Reference: <?php echo uniqid(); ?></p>
            </body>
            </html>
            <?php
        }
    }

    private function sendErrorEmail($error) {
        if (!$this->email_to) {
            return;
        }

        $subject = "Error on {$_SERVER['HTTP_HOST']}: {$error['type']}";
        $message = "Error Details:\n\n";
        $message .= "Type: {$error['type']}\n";
        $message .= "Message: {$error['message']}\n";
        $message .= "File: {$error['file']}\n";
        $message .= "Line: {$error['line']}\n";
        $message .= "Time: {$error['time']}\n";
        $message .= "URL: {$error['url']}\n";

        if (isset($error['trace'])) {
            $message .= "\nStack Trace:\n{$error['trace']}\n";
        }

        mail($this->email_to, $subject, $message);
    }

    public function setEmailNotification($email) {
        $this->email_to = $email;
        $this->email_errors = true;
    }
}

// Usage
$errorHandler = new ErrorHandler('logs/errors.log', true);
$errorHandler->register();

// Test it
echo $undefined; // Will be caught by error handler
throw new Exception('Test exception'); // Will be caught by exception handler
?>
```

## Exception Handling

Exceptions provide a more structured way to handle errors:

```php
<?php
// Basic exception handling
try {
    // Code that might throw an exception
    $result = riskyOperation();
} catch (Exception $e) {
    // Handle the exception
    echo "Error: " . $e->getMessage();
}

// Multiple catch blocks
try {
    $db = new PDO('mysql:host=localhost;dbname=test', 'user', 'pass');
    $result = $db->query('SELECT * FROM users');
} catch (PDOException $e) {
    // Database-specific exception
    echo "Database error: " . $e->getMessage();
} catch (Exception $e) {
    // Generic exception
    echo "General error: " . $e->getMessage();
} finally {
    // Always executed, even if exception is thrown
    echo "Cleanup code";
}

// Custom exceptions
class ValidationException extends Exception {
    private $field;
    private $value;

    public function __construct($message, $field, $value, $code = 0, Exception $previous = null) {
        $this->field = $field;
        $this->value = $value;
        parent::__construct($message, $code, $previous);
    }

    public function getField() {
        return $this->field;
    }

    public function getValue() {
        return $this->value;
    }

    public function __toString() {
        return __CLASS__ . ": [{$this->code}]: {$this->message} (Field: {$this->field}, Value: {$this->value})\n";
    }
}

// Using custom exception
function validateEmail($email) {
    if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
        throw new ValidationException('Invalid email format', 'email', $email);
    }
    return true;
}

try {
    validateEmail('not-an-email');
} catch (ValidationException $e) {
    echo "Validation failed for field: " . $e->getField() . "\n";
    echo "Invalid value: " . $e->getValue() . "\n";
    echo "Error: " . $e->getMessage() . "\n";
}

// Rethrowing exceptions
function processData($data) {
    try {
        return dangerousOperation($data);
    } catch (Exception $e) {
        // Log the error
        error_log($e->getMessage());

        // Rethrow with additional context
        throw new Exception("Failed to process data: " . $e->getMessage(), 0, $e);
    }
}

// Exception chaining
try {
    try {
        connectToDatabase();
    } catch (Exception $e) {
        throw new Exception("Database connection failed", 0, $e);
    }
} catch (Exception $e) {
    echo $e->getMessage() . "\n";

    // Get previous exception
    $previous = $e->getPrevious();
    if ($previous) {
        echo "Caused by: " . $previous->getMessage() . "\n";
    }
}
?>
```

## Debugging Techniques

### 1. var_dump() and print_r()

```php
<?php
// var_dump - shows type and value
$data = ['name' => 'John', 'age' => 30, 'active' => true];
var_dump($data);
/*
array(3) {
  ["name"]=>
  string(4) "John"
  ["age"]=>
  int(30)
  ["active"]=>
  bool(true)
}
*/

// print_r - human-readable format
print_r($data);
/*
Array
(
    [name] => John
    [age] => 30
    [active] => 1
)
*/

// Capture output instead of displaying
$output = print_r($data, true); // Second parameter returns instead of printing

// Pretty print for debugging
function debug($data, $label = '') {
    echo "<pre style='background:#f8f9fa;padding:10px;border:1px solid #dee2e6;'>";
    if ($label) {
        echo "<strong>$label:</strong>\n";
    }
    print_r($data);
    echo "</pre>";
}

// Die and dump
function dd($data) {
    echo "<pre>";
    var_dump($data);
    echo "</pre>";
    die();
}

// Debug backtrace
function whereAmI() {
    $trace = debug_backtrace();
    foreach ($trace as $i => $call) {
        echo "#{$i} ";
        if (isset($call['file'])) {
            echo $call['file'] . ':' . $call['line'] . ' ';
        }
        if (isset($call['class'])) {
            echo $call['class'] . $call['type'];
        }
        echo $call['function'] . "()\n";
    }
}
?>
```

### 2. Error Logging

```php
<?php
class Logger {
    const DEBUG = 1;
    const INFO = 2;
    const WARNING = 3;
    const ERROR = 4;
    const CRITICAL = 5;

    private $log_file;
    private $log_level;
    private $date_format = 'Y-m-d H:i:s';

    private $level_names = [
        self::DEBUG => 'DEBUG',
        self::INFO => 'INFO',
        self::WARNING => 'WARNING',
        self::ERROR => 'ERROR',
        self::CRITICAL => 'CRITICAL'
    ];

    public function __construct($log_file, $log_level = self::DEBUG) {
        $this->log_file = $log_file;
        $this->log_level = $log_level;

        // Create log directory if it doesn't exist
        $dir = dirname($log_file);
        if (!is_dir($dir)) {
            mkdir($dir, 0755, true);
        }
    }

    public function log($level, $message, $context = []) {
        if ($level < $this->log_level) {
            return;
        }

        $timestamp = date($this->date_format);
        $level_name = $this->level_names[$level] ?? 'UNKNOWN';

        // Interpolate context into message
        if (!empty($context)) {
            $message = $this->interpolate($message, $context);
        }

        // Add caller information
        $trace = debug_backtrace(DEBUG_BACKTRACE_IGNORE_ARGS, 2);
        $caller = $trace[1] ?? [];
        $file = basename($caller['file'] ?? 'unknown');
        $line = $caller['line'] ?? 0;

        // Format log entry
        $log_entry = sprintf(
            "[%s] %s %s:%d - %s\n",
            $timestamp,
            $level_name,
            $file,
            $line,
            $message
        );

        // Write to file with locking
        file_put_contents($this->log_file, $log_entry, FILE_APPEND | LOCK_EX);

        // Also output to console in development
        if (php_sapi_name() === 'cli' && $this->log_level === self::DEBUG) {
            $this->consoleOutput($level_name, $message);
        }
    }

    private function interpolate($message, array $context) {
        $replacements = [];
        foreach ($context as $key => $value) {
            if (is_array($value) || is_object($value)) {
                $value = json_encode($value);
            }
            $replacements['{' . $key . '}'] = $value;
        }
        return strtr($message, $replacements);
    }

    private function consoleOutput($level, $message) {
        $colors = [
            'DEBUG' => "\033[36m",      // Cyan
            'INFO' => "\033[32m",       // Green
            'WARNING' => "\033[33m",    // Yellow
            'ERROR' => "\033[31m",      // Red
            'CRITICAL' => "\033[35m"    // Magenta
        ];

        $color = $colors[$level] ?? "\033[0m";
        echo $color . "[$level] " . $message . "\033[0m\n";
    }

    // Convenience methods
    public function debug($message, $context = []) {
        $this->log(self::DEBUG, $message, $context);
    }

    public function info($message, $context = []) {
        $this->log(self::INFO, $message, $context);
    }

    public function warning($message, $context = []) {
        $this->log(self::WARNING, $message, $context);
    }

    public function error($message, $context = []) {
        $this->log(self::ERROR, $message, $context);
    }

    public function critical($message, $context = []) {
        $this->log(self::CRITICAL, $message, $context);
    }

    // Log exceptions
    public function logException(Exception $e) {
        $this->error($e->getMessage(), [
            'exception' => get_class($e),
            'file' => $e->getFile(),
            'line' => $e->getLine(),
            'trace' => $e->getTraceAsString()
        ]);
    }

    // Performance logging
    public function startTimer($label) {
        $this->timers[$label] = microtime(true);
    }

    public function endTimer($label) {
        if (!isset($this->timers[$label])) {
            return;
        }

        $duration = microtime(true) - $this->timers[$label];
        $this->debug("Timer '$label' took {duration}ms", [
            'duration' => round($duration * 1000, 2)
        ]);

        unset($this->timers[$label]);
    }
}

// Usage
$logger = new Logger('logs/app.log', Logger::DEBUG);

$logger->info('Application started');
$logger->debug('Loading configuration', ['file' => 'config.php']);

try {
    $logger->startTimer('database_query');
    $result = $db->query('SELECT * FROM users');
    $logger->endTimer('database_query');
} catch (Exception $e) {
    $logger->logException($e);
}

$logger->warning('Deprecated function used', ['function' => 'old_function']);
$logger->error('Failed to connect to API', ['url' => 'https://api.example.com']);
?>
```

### 3. Xdebug Integration

```php
<?php
// Check if Xdebug is installed
if (extension_loaded('xdebug')) {
    // Enhanced var_dump with Xdebug
    ini_set('xdebug.var_display_max_depth', 10);
    ini_set('xdebug.var_display_max_children', 256);
    ini_set('xdebug.var_display_max_data', 1024);

    // Profiling
    xdebug_start_trace('trace.txt');
    // Your code here
    xdebug_stop_trace();

    // Code coverage
    xdebug_start_code_coverage();
    // Your code here
    $coverage = xdebug_get_code_coverage();
    xdebug_stop_code_coverage();
}

// Custom debug function that uses Xdebug if available
function enhanced_debug($var, $label = '') {
    if (php_sapi_name() === 'cli') {
        if ($label) echo "=== $label ===\n";

        if (extension_loaded('xdebug')) {
            var_dump($var); // Xdebug-enhanced output
        } else {
            print_r($var); // Fallback
        }

        echo "\n";
    } else {
        echo '<div style="background:#f8f9fa;border:1px solid #dee2e6;padding:10px;margin:10px;">';
        if ($label) echo "<h3>$label</h3>";
        echo '<pre>';

        if (extension_loaded('xdebug')) {
            var_dump($var);
        } else {
            print_r($var);
        }

        echo '</pre></div>';
    }
}
?>
```

## Assertions and Testing

```php
<?php
// Assertions for development debugging
assert_options(ASSERT_ACTIVE, 1);
assert_options(ASSERT_WARNING, 0);
assert_options(ASSERT_CALLBACK, 'assert_handler');

function assert_handler($file, $line, $code, $desc = null) {
    echo "Assertion failed in $file:$line: $code";
    if ($desc) {
        echo " - $desc";
    }
    echo "\n";
}

// Using assertions
function divide($a, $b) {
    assert($b != 0, 'Division by zero');
    return $a / $b;
}

// Assertion with exception (PHP 7+)
ini_set('assert.exception', 1);

try {
    assert(false, new AssertionError('This should not happen'));
} catch (AssertionError $e) {
    echo $e->getMessage();
}

// Custom assertion functions
class Assert {
    public static function notNull($value, $message = 'Value cannot be null') {
        if ($value === null) {
            throw new InvalidArgumentException($message);
        }
    }

    public static function isArray($value, $message = 'Value must be an array') {
        if (!is_array($value)) {
            throw new InvalidArgumentException($message);
        }
    }

    public static function inRange($value, $min, $max, $message = null) {
        if ($value < $min || $value > $max) {
            $message = $message ?: "Value must be between $min and $max";
            throw new OutOfRangeException($message);
        }
    }

    public static function email($value, $message = 'Invalid email address') {
        if (!filter_var($value, FILTER_VALIDATE_EMAIL)) {
            throw new InvalidArgumentException($message);
        }
    }

    public static function equals($actual, $expected, $message = null) {
        if ($actual !== $expected) {
            $message = $message ?: "Expected $expected but got $actual";
            throw new UnexpectedValueException($message);
        }
    }
}

// Usage
try {
    Assert::notNull($user);
    Assert::isArray($data);
    Assert::inRange($age, 18, 120);
    Assert::email($email);
    Assert::equals($status, 'active');
} catch (Exception $e) {
    echo "Assertion failed: " . $e->getMessage();
}
?>
```

## Performance Profiling

```php
<?php
class Profiler {
    private $start_time;
    private $start_memory;
    private $checkpoints = [];
    private $queries = [];

    public function __construct() {
        $this->start_time = microtime(true);
        $this->start_memory = memory_get_usage();
    }

    public function checkpoint($label) {
        $this->checkpoints[$label] = [
            'time' => microtime(true) - $this->start_time,
            'memory' => memory_get_usage(),
            'peak_memory' => memory_get_peak_usage()
        ];
    }

    public function logQuery($sql, $time) {
        $this->queries[] = [
            'sql' => $sql,
            'time' => $time,
            'trace' => debug_backtrace(DEBUG_BACKTRACE_IGNORE_ARGS, 5)
        ];
    }

    public function getReport() {
        $total_time = microtime(true) - $this->start_time;
        $total_memory = memory_get_usage() - $this->start_memory;

        $report = [
            'total_time' => round($total_time * 1000, 2) . 'ms',
            'total_memory' => $this->formatBytes($total_memory),
            'peak_memory' => $this->formatBytes(memory_get_peak_usage()),
            'checkpoints' => [],
            'queries' => [
                'count' => count($this->queries),
                'total_time' => round(array_sum(array_column($this->queries, 'time')) * 1000, 2) . 'ms',
                'queries' => $this->queries
            ]
        ];

        $last_time = 0;
        foreach ($this->checkpoints as $label => $checkpoint) {
            $report['checkpoints'][$label] = [
                'time' => round($checkpoint['time'] * 1000, 2) . 'ms',
                'time_since_last' => round(($checkpoint['time'] - $last_time) * 1000, 2) . 'ms',
                'memory' => $this->formatBytes($checkpoint['memory']),
                'peak_memory' => $this->formatBytes($checkpoint['peak_memory'])
            ];
            $last_time = $checkpoint['time'];
        }

        return $report;
    }

    private function formatBytes($bytes) {
        $units = ['B', 'KB', 'MB', 'GB'];
        $bytes = max($bytes, 0);
        $pow = floor(($bytes ? log($bytes) : 0) / log(1024));
        $pow = min($pow, count($units) - 1);
        return round($bytes / pow(1024, $pow), 2) . ' ' . $units[$pow];
    }

    public function displayReport() {
        $report = $this->getReport();

        echo "\n=== Performance Report ===\n";
        echo "Total Time: {$report['total_time']}\n";
        echo "Memory Used: {$report['total_memory']}\n";
        echo "Peak Memory: {$report['peak_memory']}\n";

        if (!empty($report['checkpoints'])) {
            echo "\n=== Checkpoints ===\n";
            foreach ($report['checkpoints'] as $label => $checkpoint) {
                echo "$label: {$checkpoint['time']} (Δ {$checkpoint['time_since_last']})\n";
            }
        }

        if ($report['queries']['count'] > 0) {
            echo "\n=== Database Queries ===\n";
            echo "Total: {$report['queries']['count']} queries in {$report['queries']['total_time']}\n";

            // Show slow queries
            $slow_queries = array_filter($report['queries']['queries'], function($q) {
                return $q['time'] > 0.01; // Queries taking more than 10ms
            });

            if (!empty($slow_queries)) {
                echo "\nSlow Queries:\n";
                foreach ($slow_queries as $query) {
                    echo "- " . substr($query['sql'], 0, 100) . "... ({$query['time']}ms)\n";
                }
            }
        }
    }
}

// Usage
$profiler = new Profiler();

$profiler->checkpoint('start_processing');

// Simulate database query
$start = microtime(true);
// $result = $db->query($sql);
$profiler->logQuery("SELECT * FROM users", microtime(true) - $start);

$profiler->checkpoint('after_database');

// Heavy processing
for ($i = 0; $i < 1000000; $i++) {
    // Some work
}

$profiler->checkpoint('after_processing');

$profiler->displayReport();
?>
```

## Debugging Database Queries

```php
<?php
class DatabaseDebugger {
    private $queries = [];
    private $enabled = true;
    private $explain_enabled = true;
    private $slow_query_threshold = 0.01; // 10ms

    public function logQuery($sql, $params = [], $execution_time = null) {
        if (!$this->enabled) {
            return;
        }

        $query_info = [
            'sql' => $sql,
            'params' => $params,
            'time' => $execution_time,
            'trace' => $this->getTrace(),
            'timestamp' => microtime(true)
        ];

        $this->queries[] = $query_info;

        // Log slow queries
        if ($execution_time > $this->slow_query_threshold) {
            $this->logSlowQuery($query_info);
        }
    }

    private function getTrace() {
        $trace = debug_backtrace(DEBUG_BACKTRACE_IGNORE_ARGS);
        $relevant_trace = [];

        foreach ($trace as $i => $frame) {
            if ($i > 10) break; // Limit trace depth

            if (isset($frame['file']) && !$this->isFrameworkFile($frame['file'])) {
                $relevant_trace[] = [
                    'file' => basename($frame['file']),
                    'line' => $frame['line'],
                    'function' => $frame['function'] ?? 'unknown'
                ];
            }
        }

        return $relevant_trace;
    }

    private function isFrameworkFile($file) {
        $framework_dirs = ['vendor', 'system', 'framework'];
        foreach ($framework_dirs as $dir) {
            if (strpos($file, $dir) !== false) {
                return true;
            }
        }
        return false;
    }

    private function logSlowQuery($query_info) {
        $message = sprintf(
            "Slow Query (%.2fms): %s",
            $query_info['time'] * 1000,
            $this->formatQuery($query_info['sql'], $query_info['params'])
        );

        error_log($message);
    }

    private function formatQuery($sql, $params) {
        if (empty($params)) {
            return $sql;
        }

        // Replace placeholders with actual values
        $formatted = $sql;
        foreach ($params as $param) {
            $formatted = preg_replace('/\?/', "'$param'", $formatted, 1);
        }

        return $formatted;
    }

    public function explainQuery($pdo, $sql) {
        if (!$this->explain_enabled) {
            return null;
        }

        // Only explain SELECT queries
        if (stripos(trim($sql), 'SELECT') !== 0) {
            return null;
        }

        try {
            $stmt = $pdo->query("EXPLAIN $sql");
            return $stmt->fetchAll(PDO::FETCH_ASSOC);
        } catch (Exception $e) {
            return null;
        }
    }

    public function getReport() {
        $total_time = array_sum(array_column($this->queries, 'time'));
        $slow_queries = array_filter($this->queries, function($q) {
            return $q['time'] > $this->slow_query_threshold;
        });

        return [
            'total_queries' => count($this->queries),
            'total_time' => round($total_time * 1000, 2),
            'average_time' => round(($total_time / count($this->queries)) * 1000, 2),
            'slow_queries' => count($slow_queries),
            'queries' => $this->queries
        ];
    }

    public function displayHtmlReport() {
        $report = $this->getReport();
        ?>
        <style>
            .db-debug { font-family: monospace; background: #f8f9fa; padding: 20px; }
            .db-summary { background: white; padding: 15px; margin-bottom: 20px; border-radius: 5px; }
            .db-query { background: white; padding: 10px; margin-bottom: 10px; border-left: 3px solid #28a745; }
            .db-slow { border-left-color: #dc3545; }
            .db-sql { background: #263238; color: #aed581; padding: 10px; border-radius: 3px; }
            .db-trace { font-size: 12px; color: #6c757d; margin-top: 5px; }
        </style>
        <div class="db-debug">
            <div class="db-summary">
                <h3>Database Query Report</h3>
                <p>Total Queries: <?php echo $report['total_queries']; ?></p>
                <p>Total Time: <?php echo $report['total_time']; ?>ms</p>
                <p>Average Time: <?php echo $report['average_time']; ?>ms</p>
                <p>Slow Queries: <?php echo $report['slow_queries']; ?></p>
            </div>

            <?php foreach ($report['queries'] as $i => $query): ?>
                <div class="db-query <?php echo $query['time'] > $this->slow_query_threshold ? 'db-slow' : ''; ?>">
                    <div><strong>Query #<?php echo $i + 1; ?></strong> (<?php echo round($query['time'] * 1000, 2); ?>ms)</div>
                    <div class="db-sql"><?php echo htmlspecialchars($this->formatQuery($query['sql'], $query['params'])); ?></div>
                    <?php if (!empty($query['trace'])): ?>
                        <div class="db-trace">
                            Called from:
                            <?php foreach ($query['trace'] as $frame): ?>
                                <?php echo $frame['file'] . ':' . $frame['line'] . ' '; ?>
                            <?php endforeach; ?>
                        </div>
                    <?php endif; ?>
                </div>
            <?php endforeach; ?>
        </div>
        <?php
    }
}

// Usage with PDO
class DebugPDO extends PDO {
    private $debugger;

    public function __construct($dsn, $username = null, $password = null, $options = []) {
        parent::__construct($dsn, $username, $password, $options);
        $this->debugger = new DatabaseDebugger();
    }

    public function query($statement, ...$args) {
        $start = microtime(true);
        $result = parent::query($statement, ...$args);
        $this->debugger->logQuery($statement, [], microtime(true) - $start);
        return $result;
    }

    public function prepare($statement, $options = []) {
        $stmt = parent::prepare($statement, $options);
        return new DebugPDOStatement($stmt, $this->debugger, $statement);
    }

    public function getDebugger() {
        return $this->debugger;
    }
}

class DebugPDOStatement extends PDOStatement {
    private $stmt;
    private $debugger;
    private $sql;

    public function __construct($stmt, $debugger, $sql) {
        $this->stmt = $stmt;
        $this->debugger = $debugger;
        $this->sql = $sql;
    }

    public function execute($params = null) {
        $start = microtime(true);
        $result = $this->stmt->execute($params);
        $this->debugger->logQuery($this->sql, $params ?: [], microtime(true) - $start);
        return $result;
    }
}
?>
```

## Common Debugging Scenarios

### 1. Memory Leaks

```php
<?php
class MemoryDebugger {
    private $checkpoints = [];

    public function checkpoint($label) {
        $this->checkpoints[$label] = [
            'memory' => memory_get_usage(),
            'real_memory' => memory_get_usage(true),
            'peak' => memory_get_peak_usage(),
            'time' => microtime(true)
        ];

        // Look for memory leaks
        if (count($this->checkpoints) > 1) {
            $previous = end(array_slice($this->checkpoints, -2, 1));
            $increase = $this->checkpoints[$label]['memory'] - $previous['memory'];

            if ($increase > 1048576) { // More than 1MB increase
                $this->warnMemoryIncrease($label, $increase);
            }
        }
    }

    private function warnMemoryIncrease($label, $increase) {
        $mb = round($increase / 1048576, 2);
        error_log("Warning: Memory increased by {$mb}MB at checkpoint '$label'");
    }

    public function findLeaks() {
        $leaks = [];

        // Check for objects that should have been destroyed
        $objects = get_defined_vars();
        foreach ($objects as $name => $object) {
            if (is_object($object)) {
                $class = get_class($object);
                $size = strlen(serialize($object));

                if ($size > 10000) { // Objects larger than 10KB
                    $leaks[] = [
                        'variable' => $name,
                        'class' => $class,
                        'size' => $size
                    ];
                }
            }
        }

        return $leaks;
    }

    public function report() {
        echo "\n=== Memory Usage Report ===\n";

        foreach ($this->checkpoints as $label => $checkpoint) {
            echo sprintf(
                "%s: %.2f MB (peak: %.2f MB)\n",
                $label,
                $checkpoint['memory'] / 1048576,
                $checkpoint['peak'] / 1048576
            );
        }

        $leaks = $this->findLeaks();
        if (!empty($leaks)) {
            echo "\nPotential memory leaks:\n";
            foreach ($leaks as $leak) {
                echo sprintf(
                    "- %s (%s): %.2f KB\n",
                    $leak['variable'],
                    $leak['class'],
                    $leak['size'] / 1024
                );
            }
        }
    }
}
?>
```

### 2. Infinite Loops Detection

```php
<?php
class LoopDetector {
    private static $iterations = [];
    private static $max_iterations = 10000;

    public static function check($identifier = 'default') {
        if (!isset(self::$iterations[$identifier])) {
            self::$iterations[$identifier] = 0;
        }

        self::$iterations[$identifier]++;

        if (self::$iterations[$identifier] > self::$max_iterations) {
            throw new Exception("Possible infinite loop detected: $identifier");
        }
    }

    public static function reset($identifier = 'default') {
        self::$iterations[$identifier] = 0;
    }
}

// Usage
while ($condition) {
    LoopDetector::check('main_loop');
    // Your code
}
?>
```

## Best Practices

```php
<?php
// 1. Environment-specific error handling
class Environment {
    const DEVELOPMENT = 'development';
    const STAGING = 'staging';
    const PRODUCTION = 'production';

    private static $env;

    public static function setup($environment) {
        self::$env = $environment;

        switch ($environment) {
            case self::DEVELOPMENT:
                error_reporting(E_ALL);
                ini_set('display_errors', 1);
                ini_set('display_startup_errors', 1);
                break;

            case self::STAGING:
                error_reporting(E_ALL & ~E_NOTICE);
                ini_set('display_errors', 0);
                ini_set('log_errors', 1);
                break;

            case self::PRODUCTION:
                error_reporting(0);
                ini_set('display_errors', 0);
                ini_set('log_errors', 1);
                break;
        }
    }

    public static function isDevelopment() {
        return self::$env === self::DEVELOPMENT;
    }

    public static function isProduction() {
        return self::$env === self::PRODUCTION;
    }
}

// 2. Graceful degradation
function safeOperation($callback, $default = null) {
    try {
        return $callback();
    } catch (Exception $e) {
        if (Environment::isDevelopment()) {
            throw $e; // Re-throw in development
        }

        // Log error in production
        error_log($e->getMessage());
        return $default;
    }
}

// 3. Debug mode toggle
class Debug {
    private static $enabled = false;

    public static function enable() {
        self::$enabled = true;
    }

    public static function disable() {
        self::$enabled = false;
    }

    public static function log($message, $data = null) {
        if (!self::$enabled) {
            return;
        }

        echo "[DEBUG] $message";
        if ($data !== null) {
            echo ": " . print_r($data, true);
        }
        echo "\n";
    }

    public static function dump($var, $die = false) {
        if (!self::$enabled) {
            return;
        }

        echo "<pre>";
        var_dump($var);
        echo "</pre>";

        if ($die) {
            die();
        }
    }
}
?>
```

## Exercises

### Exercise 1: Build a Debug Toolbar
Create a debug toolbar that displays:
- Execution time
- Memory usage
- Database queries
- Logged messages
- Included files

### Exercise 2: Create an Error Reporter
Build a system that:
- Catches all errors
- Groups similar errors
- Sends email notifications
- Creates daily error reports

### Exercise 3: Implement a Logger
Create a PSR-3 compliant logger with:
- Multiple handlers (file, email, database)
- Log levels
- Context interpolation
- Log rotation

### Exercise 4: Build a Profiler
Create a profiler that:
- Measures function execution time
- Tracks memory usage
- Identifies bottlenecks
- Generates visual reports

### Exercise 5: Debug Helper Functions
Create a set of helper functions:
- `dd()` - dump and die
- `ray()` - send to external debugger
- `measure()` - measure execution time
- `trace()` - formatted backtrace

## Summary

Error handling and debugging are essential skills that separate professional developers from hobbyists. We've covered:

- **Error types** and how PHP reports them
- **Custom error handlers** for better control
- **Exception handling** for structured error management
- **Debugging techniques** from basic to advanced
- **Logging strategies** for tracking issues
- **Performance profiling** to find bottlenecks
- **Database debugging** for query optimization
- **Best practices** for different environments

Remember: The best debugger is a well-placed `echo` statement. The second best is understanding your error messages. Everything else is just making those two things easier.

In Chapter 10, we'll dive into databases with MySQL and PDO, learning how to store, retrieve, and manipulate data efficiently and securely.

---

*Pro tip: The most expensive bugs are the ones that make it to production. Invest in good error handling and logging from day one. Your future self (and your users) will thank you when something inevitably goes wrong at 3 AM on a Sunday.*