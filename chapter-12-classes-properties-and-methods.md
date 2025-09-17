# Chapter 12: Classes, Properties, and Methods - Deep Dive into OOP

## Beyond the Basics

In Chapter 11, we learned what objects are and how to create simple classes. Now it's time to master the details. This chapter is about understanding the nuances of properties and methods—the building blocks that make your classes powerful, flexible, and maintainable.

Think of a well-designed class like a Swiss watch. On the outside, it's simple and elegant—just tells time. But inside, there are carefully crafted components working together in precise ways. That's what we're building: classes that are simple to use but sophisticated under the hood.

## Property Deep Dive

### Property Visibility in Practice

Visibility isn't just about following rules—it's about designing interfaces that guide developers (including future you) toward correct usage:

```php
<?php
class BankTransaction {
    // Public - Part of the public API
    public $transactionId;

    // Protected - For subclasses to extend functionality
    protected $amount;
    protected $timestamp;

    // Private - Internal implementation details
    private $internalReference;
    private $validationRules;
    private $processed = false;

    public function __construct($amount) {
        $this->transactionId = $this->generateTransactionId();
        $this->amount = $amount;
        $this->timestamp = time();
        $this->internalReference = $this->generateInternalReference();
        $this->validationRules = $this->loadValidationRules();
    }

    // Private methods hide complexity
    private function generateTransactionId() {
        return 'TXN' . date('Ymd') . substr(uniqid(), -6);
    }

    private function generateInternalReference() {
        return hash('sha256', $this->transactionId . $this->timestamp);
    }

    private function loadValidationRules() {
        return [
            'min_amount' => 0.01,
            'max_amount' => 10000,
            'require_approval' => 1000
        ];
    }
}

// Users of the class only see what they need
$transaction = new BankTransaction(500);
echo $transaction->transactionId;  // Public - accessible
// echo $transaction->amount;      // Error - protected
// echo $transaction->processed;   // Error - private
?>
```

### Dynamic Properties and Property Overloading

PHP allows you to add properties dynamically, but it's often better to control this behavior:

```php
<?php
class FlexibleConfig {
    private $data = [];
    private $locked = false;

    // Control dynamic property access
    public function __get($name) {
        if (!isset($this->data[$name])) {
            throw new Exception("Property '$name' does not exist");
        }
        return $this->data[$name];
    }

    public function __set($name, $value) {
        if ($this->locked) {
            throw new Exception("Cannot modify locked configuration");
        }

        // Add validation based on property name
        switch ($name) {
            case 'email':
                if (!filter_var($value, FILTER_VALIDATE_EMAIL)) {
                    throw new Exception("Invalid email format");
                }
                break;
            case 'port':
                if (!is_int($value) || $value < 1 || $value > 65535) {
                    throw new Exception("Port must be between 1 and 65535");
                }
                break;
        }

        $this->data[$name] = $value;
    }

    public function __isset($name) {
        return isset($this->data[$name]);
    }

    public function __unset($name) {
        if ($this->locked) {
            throw new Exception("Cannot modify locked configuration");
        }
        unset($this->data[$name]);
    }

    public function lock() {
        $this->locked = true;
    }
}

// Usage
$config = new FlexibleConfig();
$config->database = 'myapp';
$config->host = 'localhost';
$config->port = 3306;
$config->email = 'admin@example.com';

$config->lock(); // Prevent further changes
// $config->database = 'other'; // Exception: Cannot modify locked configuration
?>
```

### Static Properties: Shared State

Static properties belong to the class itself, not instances:

```php
<?php
class Database {
    private static $instances = [];
    private static $defaultConfig = [
        'host' => 'localhost',
        'port' => 3306,
        'charset' => 'utf8mb4'
    ];
    private static $queryCount = 0;

    private $connectionName;
    private $connection;

    private function __construct($name, $config) {
        $this->connectionName = $name;
        // Initialize connection with config
    }

    public static function getInstance($name = 'default', $config = []) {
        if (!isset(self::$instances[$name])) {
            $config = array_merge(self::$defaultConfig, $config);
            self::$instances[$name] = new self($name, $config);
        }
        return self::$instances[$name];
    }

    public function query($sql) {
        self::$queryCount++;
        // Execute query
    }

    public static function getQueryCount() {
        return self::$queryCount;
    }

    public static function resetStats() {
        self::$queryCount = 0;
    }

    public static function closeAll() {
        foreach (self::$instances as $instance) {
            $instance->close();
        }
        self::$instances = [];
    }

    private function close() {
        // Close connection
        $this->connection = null;
    }
}

// Static properties are shared across all instances
$db1 = Database::getInstance('primary');
$db2 = Database::getInstance('replica');

$db1->query("SELECT * FROM users");
$db2->query("SELECT * FROM posts");

echo Database::getQueryCount(); // 2 - shared counter
?>
```

### Property Type Declarations (PHP 7.4+)

Modern PHP allows you to declare property types for better safety:

```php
<?php
class StrictProduct {
    public int $id;
    public string $name;
    public float $price;
    public ?string $description = null;  // Nullable
    public array $tags = [];  // Default value
    private bool $active = true;
    protected DateTime $created;

    // Union types (PHP 8.0+)
    public int|string $sku;

    // Mixed type (PHP 8.0+)
    public mixed $metadata;

    public function __construct(int $id, string $name, float $price) {
        $this->id = $id;
        $this->name = $name;
        $this->price = $price;
        $this->created = new DateTime();
        $this->sku = "SKU-$id";
    }

    // Type errors are caught immediately
    public function setPrice(float $price): void {
        if ($price < 0) {
            throw new InvalidArgumentException("Price cannot be negative");
        }
        $this->price = $price;
    }
}

// Type safety in action
$product = new StrictProduct(1, 'Laptop', 999.99);
// $product->price = "not a number"; // TypeError!
$product->tags = ['electronics', 'computers'];
// $product->tags = 'not an array'; // TypeError!
?>
```

### Readonly Properties (PHP 8.1+)

Readonly properties can only be initialized once:

```php
<?php
class ImmutableUser {
    public readonly int $id;
    public readonly string $username;
    public readonly DateTime $createdAt;

    private string $password; // Not readonly - can be changed

    public function __construct(int $id, string $username, string $password) {
        $this->id = $id;  // Can only be set once
        $this->username = $username;
        $this->createdAt = new DateTime();
        $this->setPassword($password);
    }

    public function setPassword(string $password): void {
        $this->password = password_hash($password, PASSWORD_DEFAULT);
    }

    // This would cause an error:
    public function changeUsername(string $newUsername): void {
        // $this->username = $newUsername; // Error! Cannot modify readonly property
    }
}

// Readonly class (PHP 8.2+)
readonly class ImmutableConfig {
    public string $appName;
    public string $version;
    public array $settings;

    public function __construct(string $appName, string $version, array $settings) {
        $this->appName = $appName;
        $this->version = $version;
        $this->settings = $settings;
    }
    // All properties are implicitly readonly
}
?>
```

## Method Mastery

### Method Overloading with __call and __callStatic

PHP doesn't support traditional method overloading, but you can simulate it:

```php
<?php
class SmartRouter {
    private $routes = [];

    // Handle dynamic method calls
    public function __call($method, $arguments) {
        // Handle HTTP verb methods dynamically
        if (in_array($method, ['get', 'post', 'put', 'delete', 'patch'])) {
            return $this->addRoute($method, ...$arguments);
        }

        // Handle find* methods
        if (strpos($method, 'find') === 0) {
            $property = lcfirst(substr($method, 4));
            return $this->findBy($property, ...$arguments);
        }

        throw new BadMethodCallException("Method $method does not exist");
    }

    public static function __callStatic($method, $arguments) {
        // Handle static create* methods
        if (strpos($method, 'create') === 0) {
            $type = lcfirst(substr($method, 6));
            return self::createInstance($type, ...$arguments);
        }

        throw new BadMethodCallException("Static method $method does not exist");
    }

    private function addRoute($method, $path, $handler) {
        $this->routes[$method][$path] = $handler;
        return $this;
    }

    private function findBy($property, $value) {
        // Search logic
        return "Finding by $property = $value";
    }

    private static function createInstance($type, ...$args) {
        return new self(...$args);
    }
}

// Dynamic methods in action
$router = new SmartRouter();
$router->get('/users', 'UserController@index')
       ->post('/users', 'UserController@store')
       ->delete('/users/{id}', 'UserController@destroy');

echo $router->findByEmail('user@example.com');
echo $router->findByUsername('johndoe');

$newRouter = SmartRouter::createFromConfig(['setting' => 'value']);
?>
```

### Method Chaining and Fluent Interfaces

Create methods that return `$this` for elegant chaining:

```php
<?php
class QueryBuilder {
    private $query = [];

    public function select(...$columns): self {
        $this->query['select'] = $columns ?: ['*'];
        return $this;
    }

    public function from(string $table): self {
        $this->query['from'] = $table;
        return $this;
    }

    public function where(string $column, $operator = null, $value = null): self {
        // Handle two or three argument syntax
        if (func_num_args() === 2) {
            $value = $operator;
            $operator = '=';
        }

        if (!isset($this->query['where'])) {
            $this->query['where'] = [];
        }

        $this->query['where'][] = compact('column', 'operator', 'value');
        return $this;
    }

    public function orderBy(string $column, string $direction = 'ASC'): self {
        $this->query['orderBy'] = compact('column', 'direction');
        return $this;
    }

    public function limit(int $limit): self {
        $this->query['limit'] = $limit;
        return $this;
    }

    public function build(): string {
        $sql = 'SELECT ' . implode(', ', $this->query['select'] ?? ['*']);

        if (isset($this->query['from'])) {
            $sql .= ' FROM ' . $this->query['from'];
        }

        if (isset($this->query['where'])) {
            $conditions = array_map(function($w) {
                return "{$w['column']} {$w['operator']} '{$w['value']}'";
            }, $this->query['where']);
            $sql .= ' WHERE ' . implode(' AND ', $conditions);
        }

        if (isset($this->query['orderBy'])) {
            $sql .= " ORDER BY {$this->query['orderBy']['column']} {$this->query['orderBy']['direction']}";
        }

        if (isset($this->query['limit'])) {
            $sql .= ' LIMIT ' . $this->query['limit'];
        }

        return $sql;
    }

    // Allow the object to be used as a string
    public function __toString(): string {
        return $this->build();
    }
}

// Elegant chaining
$query = (new QueryBuilder())
    ->select('id', 'name', 'email')
    ->from('users')
    ->where('status', 'active')
    ->where('age', '>', 18)
    ->orderBy('created_at', 'DESC')
    ->limit(10);

echo $query; // Automatically calls __toString()
?>
```

### Variadic Methods and Argument Unpacking

Handle variable numbers of arguments elegantly:

```php
<?php
class Calculator {
    public function add(float ...$numbers): float {
        return array_sum($numbers);
    }

    public function multiply(float ...$numbers): float {
        return array_product($numbers);
    }

    public function calculate(string $operation, float ...$numbers): float {
        return match($operation) {
            'add' => $this->add(...$numbers),
            'multiply' => $this->multiply(...$numbers),
            'average' => $this->average(...$numbers),
            default => throw new InvalidArgumentException("Unknown operation: $operation")
        };
    }

    private function average(float ...$numbers): float {
        if (count($numbers) === 0) {
            return 0;
        }
        return array_sum($numbers) / count($numbers);
    }

    // Method that accepts both individual args and arrays
    public function process(...$args): array {
        $flattened = [];
        foreach ($args as $arg) {
            if (is_array($arg)) {
                $flattened = array_merge($flattened, $arg);
            } else {
                $flattened[] = $arg;
            }
        }
        return $flattened;
    }
}

$calc = new Calculator();
echo $calc->add(1, 2, 3, 4, 5); // 15

$numbers = [10, 20, 30];
echo $calc->multiply(...$numbers); // 6000

$mixed = $calc->process(1, 2, [3, 4], 5, [6, 7, 8]);
// Result: [1, 2, 3, 4, 5, 6, 7, 8]
?>
```

### Abstract Methods and Template Method Pattern

Force subclasses to implement specific behavior while providing a framework:

```php
<?php
abstract class DataProcessor {
    // Template method - defines the algorithm structure
    public final function process(array $data): array {
        $this->validateInput($data);
        $filtered = $this->filterData($data);
        $transformed = $this->transformData($filtered);
        $this->saveResults($transformed);
        return $transformed;
    }

    // Concrete method - common to all processors
    protected function validateInput(array $data): void {
        if (empty($data)) {
            throw new InvalidArgumentException('Data cannot be empty');
        }
    }

    // Abstract methods - must be implemented by subclasses
    abstract protected function filterData(array $data): array;
    abstract protected function transformData(array $data): array;

    // Hook method - optional override
    protected function saveResults(array $data): void {
        // Default implementation - can be overridden
        file_put_contents('results.json', json_encode($data));
    }
}

class CsvProcessor extends DataProcessor {
    protected function filterData(array $data): array {
        // Remove empty rows
        return array_filter($data, function($row) {
            return !empty(array_filter($row));
        });
    }

    protected function transformData(array $data): array {
        // Convert to associative array using first row as headers
        $headers = array_shift($data);
        return array_map(function($row) use ($headers) {
            return array_combine($headers, $row);
        }, $data);
    }

    protected function saveResults(array $data): void {
        // Override to save as CSV instead of JSON
        $fp = fopen('results.csv', 'w');

        // Write headers
        if (!empty($data)) {
            fputcsv($fp, array_keys($data[0]));
        }

        // Write data
        foreach ($data as $row) {
            fputcsv($fp, $row);
        }

        fclose($fp);
    }
}

// The template method ensures the algorithm is followed
$processor = new CsvProcessor();
$result = $processor->process($csvData); // Follows the defined process
?>
```

### Method Visibility and Scope Resolution

Understanding how methods are resolved in inheritance chains:

```php
<?php
class Parent {
    public function publicMethod() {
        return "Parent::publicMethod";
    }

    protected function protectedMethod() {
        return "Parent::protectedMethod";
    }

    private function privateMethod() {
        return "Parent::privateMethod";
    }

    public function callMethods() {
        $results = [];
        $results[] = $this->publicMethod();
        $results[] = $this->protectedMethod();
        $results[] = $this->privateMethod();
        return $results;
    }
}

class Child extends Parent {
    public function publicMethod() {
        return "Child::publicMethod";
    }

    protected function protectedMethod() {
        return "Child::protectedMethod";
    }

    // Cannot override private methods
    private function privateMethod() {
        return "Child::privateMethod";  // This is a new method, not an override
    }

    public function callParentMethods() {
        $results = [];
        $results[] = parent::publicMethod();
        $results[] = parent::protectedMethod();
        // $results[] = parent::privateMethod(); // Error! Cannot access
        return $results;
    }

    public function demonstrateScope() {
        return [
            'this->publicMethod()' => $this->publicMethod(),
            'parent::publicMethod()' => parent::publicMethod(),
            'self::publicMethod()' => self::publicMethod(),
            'static::publicMethod()' => static::publicMethod()
        ];
    }
}

$child = new Child();
$results = $child->callMethods();
// Results: ["Child::publicMethod", "Child::protectedMethod", "Parent::privateMethod"]
// Note: privateMethod is not overridden!

class GrandChild extends Child {
    public function publicMethod() {
        return "GrandChild::publicMethod";
    }
}

$grandChild = new GrandChild();
$scope = $grandChild->demonstrateScope();
// self:: refers to Child class
// static:: refers to GrandChild class (late static binding)
?>
```

## Advanced Class Features

### Cloning and Deep Copying

Control how objects are copied:

```php
<?php
class Document {
    public $title;
    public $content;
    public $metadata;
    private $id;
    private $created;

    public function __construct($title, $content) {
        $this->id = uniqid();
        $this->title = $title;
        $this->content = $content;
        $this->created = new DateTime();
        $this->metadata = new stdClass();
    }

    public function __clone() {
        // Generate new ID for clone
        $this->id = uniqid();

        // Deep copy objects
        $this->created = clone $this->created;
        $this->metadata = clone $this->metadata;

        // Modify title to indicate it's a copy
        $this->title = "Copy of " . $this->title;
    }

    public function getId() {
        return $this->id;
    }
}

// Shallow vs Deep copying
class ShallowCopy {
    public $data;

    public function __construct() {
        $this->data = new stdClass();
        $this->data->value = 'original';
    }
}

class DeepCopy {
    public $data;

    public function __construct() {
        $this->data = new stdClass();
        $this->data->value = 'original';
    }

    public function __clone() {
        $this->data = clone $this->data; // Deep copy
    }
}

// Demonstrating the difference
$shallow1 = new ShallowCopy();
$shallow2 = clone $shallow1;
$shallow2->data->value = 'modified';
echo $shallow1->data->value; // 'modified' - both share the same object!

$deep1 = new DeepCopy();
$deep2 = clone $deep1;
$deep2->data->value = 'modified';
echo $deep1->data->value; // 'original' - separate objects
?>
```

### Serialization Control

Manage how objects are serialized and unserialized:

```php
<?php
class SecureSession implements Serializable {
    private $userId;
    private $username;
    private $token;
    private $connection; // Should not be serialized

    public function __construct($userId, $username) {
        $this->userId = $userId;
        $this->username = $username;
        $this->token = bin2hex(random_bytes(32));
        $this->connection = $this->establishConnection();
    }

    public function serialize() {
        // Only serialize what's necessary
        return serialize([
            'userId' => $this->userId,
            'username' => $this->username,
            'token' => $this->token
        ]);
    }

    public function unserialize($data) {
        $values = unserialize($data);
        $this->userId = $values['userId'];
        $this->username = $values['username'];
        $this->token = $values['token'];

        // Reestablish connection after unserialization
        $this->connection = $this->establishConnection();
    }

    // PHP 7.4+ alternative
    public function __serialize(): array {
        return [
            'userId' => $this->userId,
            'username' => $this->username,
            'token' => $this->token
        ];
    }

    public function __unserialize(array $data): void {
        $this->userId = $data['userId'];
        $this->username = $data['username'];
        $this->token = $data['token'];
        $this->connection = $this->establishConnection();
    }

    private function establishConnection() {
        // Establish database connection
        return "connection_resource";
    }

    // Control what var_export() outputs
    public static function __set_state($properties) {
        $obj = new self($properties['userId'], $properties['username']);
        $obj->token = $properties['token'];
        return $obj;
    }
}

// Usage
$session = new SecureSession(123, 'johndoe');
$serialized = serialize($session); // Connection is not included
$restored = unserialize($serialized); // Connection is reestablished
?>
```

### Class Constants and Enumerations

Using constants effectively in classes:

```php
<?php
class HttpStatus {
    // Group related constants
    const OK = 200;
    const CREATED = 201;
    const ACCEPTED = 202;

    const BAD_REQUEST = 400;
    const UNAUTHORIZED = 401;
    const FORBIDDEN = 403;
    const NOT_FOUND = 404;

    const INTERNAL_SERVER_ERROR = 500;
    const BAD_GATEWAY = 502;
    const SERVICE_UNAVAILABLE = 503;

    // Visibility modifiers for constants (PHP 7.1+)
    public const PUBLIC_CONST = 'visible';
    protected const PROTECTED_CONST = 'inherited';
    private const PRIVATE_CONST = 'hidden';

    // Constant arrays (PHP 5.6+)
    const SUCCESS_CODES = [200, 201, 202, 204];
    const ERROR_CODES = [400, 401, 403, 404, 500, 502, 503];

    // Methods to work with constants
    public static function getMessage(int $code): string {
        return match($code) {
            self::OK => 'OK',
            self::CREATED => 'Created',
            self::NOT_FOUND => 'Not Found',
            self::INTERNAL_SERVER_ERROR => 'Internal Server Error',
            default => 'Unknown Status'
        };
    }

    public static function isSuccess(int $code): bool {
        return in_array($code, self::SUCCESS_CODES);
    }

    public static function isError(int $code): bool {
        return in_array($code, self::ERROR_CODES);
    }
}

// Using enumerations (PHP 8.1+)
enum Status: string {
    case PENDING = 'pending';
    case PROCESSING = 'processing';
    case COMPLETED = 'completed';
    case FAILED = 'failed';

    public function label(): string {
        return match($this) {
            self::PENDING => 'Waiting to process',
            self::PROCESSING => 'Currently processing',
            self::COMPLETED => 'Successfully completed',
            self::FAILED => 'Processing failed'
        };
    }

    public function color(): string {
        return match($this) {
            self::PENDING => 'gray',
            self::PROCESSING => 'blue',
            self::COMPLETED => 'green',
            self::FAILED => 'red'
        };
    }
}

// Usage
$status = Status::PROCESSING;
echo $status->value;  // 'processing'
echo $status->label(); // 'Currently processing'
echo $status->color(); // 'blue'
?>
```

## Real-World Class Example: Shopping Cart

Let's build a complete, production-ready shopping cart:

```php
<?php
class ShoppingCart {
    private array $items = [];
    private float $taxRate;
    private array $discounts = [];
    private ?string $couponCode = null;

    public function __construct(float $taxRate = 0.08) {
        $this->taxRate = $taxRate;
    }

    public function addItem(CartItem $item): self {
        $id = $item->getId();

        if (isset($this->items[$id])) {
            $this->items[$id]->increaseQuantity($item->getQuantity());
        } else {
            $this->items[$id] = $item;
        }

        return $this;
    }

    public function removeItem(string $itemId): self {
        unset($this->items[$itemId]);
        return $this;
    }

    public function updateQuantity(string $itemId, int $quantity): self {
        if ($quantity <= 0) {
            return $this->removeItem($itemId);
        }

        if (isset($this->items[$itemId])) {
            $this->items[$itemId]->setQuantity($quantity);
        }

        return $this;
    }

    public function applyCoupon(string $code): self {
        // Validate coupon code
        $discount = $this->validateCoupon($code);

        if ($discount) {
            $this->couponCode = $code;
            $this->discounts['coupon'] = $discount;
        } else {
            throw new InvalidArgumentException("Invalid coupon code");
        }

        return $this;
    }

    public function getSubtotal(): float {
        return array_reduce($this->items, function($total, CartItem $item) {
            return $total + $item->getTotal();
        }, 0);
    }

    public function getDiscountAmount(): float {
        $subtotal = $this->getSubtotal();
        $discountAmount = 0;

        foreach ($this->discounts as $discount) {
            if ($discount['type'] === 'percentage') {
                $discountAmount += $subtotal * ($discount['value'] / 100);
            } else {
                $discountAmount += $discount['value'];
            }
        }

        return min($discountAmount, $subtotal); // Can't discount more than total
    }

    public function getTaxAmount(): float {
        $taxableAmount = $this->getSubtotal() - $this->getDiscountAmount();
        return $taxableAmount * $this->taxRate;
    }

    public function getTotal(): float {
        return $this->getSubtotal() - $this->getDiscountAmount() + $this->getTaxAmount();
    }

    public function getItemCount(): int {
        return array_reduce($this->items, function($count, CartItem $item) {
            return $count + $item->getQuantity();
        }, 0);
    }

    public function isEmpty(): bool {
        return empty($this->items);
    }

    public function clear(): self {
        $this->items = [];
        $this->discounts = [];
        $this->couponCode = null;
        return $this;
    }

    public function toArray(): array {
        return [
            'items' => array_map(function(CartItem $item) {
                return $item->toArray();
            }, $this->items),
            'subtotal' => $this->getSubtotal(),
            'discount' => $this->getDiscountAmount(),
            'tax' => $this->getTaxAmount(),
            'total' => $this->getTotal(),
            'item_count' => $this->getItemCount(),
            'coupon_code' => $this->couponCode
        ];
    }

    private function validateCoupon(string $code): ?array {
        // In real app, check database
        $coupons = [
            'SAVE10' => ['type' => 'percentage', 'value' => 10],
            'SAVE20' => ['type' => 'percentage', 'value' => 20],
            'MINUS5' => ['type' => 'fixed', 'value' => 5.00]
        ];

        return $coupons[$code] ?? null;
    }
}

class CartItem {
    private string $id;
    private string $name;
    private float $price;
    private int $quantity;
    private array $attributes;

    public function __construct(
        string $id,
        string $name,
        float $price,
        int $quantity = 1,
        array $attributes = []
    ) {
        $this->id = $id;
        $this->name = $name;
        $this->setPrice($price);
        $this->setQuantity($quantity);
        $this->attributes = $attributes;
    }

    public function getId(): string {
        return $this->id;
    }

    public function getName(): string {
        return $this->name;
    }

    public function getPrice(): float {
        return $this->price;
    }

    public function setPrice(float $price): void {
        if ($price < 0) {
            throw new InvalidArgumentException("Price cannot be negative");
        }
        $this->price = $price;
    }

    public function getQuantity(): int {
        return $this->quantity;
    }

    public function setQuantity(int $quantity): void {
        if ($quantity < 1) {
            throw new InvalidArgumentException("Quantity must be at least 1");
        }
        $this->quantity = $quantity;
    }

    public function increaseQuantity(int $amount = 1): void {
        $this->quantity += $amount;
    }

    public function decreaseQuantity(int $amount = 1): void {
        $this->setQuantity($this->quantity - $amount);
    }

    public function getTotal(): float {
        return $this->price * $this->quantity;
    }

    public function getAttribute(string $key) {
        return $this->attributes[$key] ?? null;
    }

    public function setAttribute(string $key, $value): void {
        $this->attributes[$key] = $value;
    }

    public function toArray(): array {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'price' => $this->price,
            'quantity' => $this->quantity,
            'total' => $this->getTotal(),
            'attributes' => $this->attributes
        ];
    }
}

// Usage
$cart = new ShoppingCart(0.0825); // 8.25% tax

$laptop = new CartItem('LAPTOP-01', 'Dell XPS 13', 1299.99);
$mouse = new CartItem('MOUSE-01', 'Logitech MX Master', 99.99, 2);
$keyboard = new CartItem(
    'KB-01',
    'Mechanical Keyboard',
    149.99,
    1,
    ['color' => 'black', 'switches' => 'blue']
);

$cart->addItem($laptop)
     ->addItem($mouse)
     ->addItem($keyboard)
     ->applyCoupon('SAVE10');

echo "Items in cart: " . $cart->getItemCount() . "\n";
echo "Subtotal: $" . number_format($cart->getSubtotal(), 2) . "\n";
echo "Discount: $" . number_format($cart->getDiscountAmount(), 2) . "\n";
echo "Tax: $" . number_format($cart->getTaxAmount(), 2) . "\n";
echo "Total: $" . number_format($cart->getTotal(), 2) . "\n";

print_r($cart->toArray());
?>
```

## Best Practices for Classes

### 1. Single Responsibility Principle
Each class should have one reason to change:

```php
<?php
// Bad - too many responsibilities
class User {
    public function save() { }
    public function sendEmail() { }
    public function generateReport() { }
    public function validateCreditCard() { }
}

// Good - separated concerns
class User {
    public function save() { }
}

class EmailService {
    public function sendTo(User $user) { }
}

class ReportGenerator {
    public function forUser(User $user) { }
}

class PaymentValidator {
    public function validateCard($number) { }
}
?>
```

### 2. Dependency Injection
Pass dependencies rather than creating them:

```php
<?php
// Bad - creates dependencies
class OrderProcessor {
    private $db;
    private $mailer;

    public function __construct() {
        $this->db = new Database(); // Hard-coded dependency
        $this->mailer = new Mailer(); // Hard-coded dependency
    }
}

// Good - inject dependencies
class OrderProcessor {
    private $db;
    private $mailer;

    public function __construct(Database $db, Mailer $mailer) {
        $this->db = $db;
        $this->mailer = $mailer;
    }
}
?>
```

### 3. Composition Over Inheritance
Favor composition when inheritance doesn't make semantic sense:

```php
<?php
// Bad - forced inheritance
class Car extends Engine { } // A car is not an engine!

// Good - composition
class Car {
    private Engine $engine;

    public function __construct(Engine $engine) {
        $this->engine = $engine;
    }

    public function start() {
        $this->engine->ignite();
    }
}
?>
```

## Exercises

### Exercise 1: Build a User Authentication Class
Create a complete authentication system with:
- Password hashing and verification
- Session management
- Remember me functionality
- Account locking after failed attempts
- Password reset tokens

### Exercise 2: Create a Flexible Configuration Class
Build a configuration manager that:
- Loads from multiple sources (files, environment, database)
- Supports nested configuration
- Validates configuration values
- Caches processed configuration
- Supports different environments

### Exercise 3: Implement a Cache System
Design a caching system with:
- Multiple storage backends (file, memory, Redis)
- TTL support
- Cache invalidation
- Hit/miss statistics
- Automatic cleanup

### Exercise 4: Build an Event System
Create an event dispatcher with:
- Event listeners registration
- Priority-based execution
- Event propagation control
- Wildcard event matching
- Async event handling

### Exercise 5: Design a Validation Framework
Implement a validation system that:
- Supports multiple validation rules
- Custom validators
- Nested object validation
- Error message customization
- Rule chaining

## Summary

Classes are more than just containers for properties and methods—they're tools for modeling complex systems in manageable pieces. We've explored:

- **Property management** with visibility, types, and dynamic properties
- **Method techniques** including overloading, chaining, and variadic functions
- **Advanced features** like cloning, serialization, and constants
- **Design principles** for maintainable, flexible classes
- **Real-world patterns** that solve common problems

The key to mastering OOP isn't memorizing syntax—it's understanding when and how to use these features to create clean, maintainable code. Good class design makes complex problems manageable and your code a joy to work with.

Next in Chapter 13, we'll explore inheritance and interfaces in depth, learning how to create class hierarchies that are both powerful and flexible.

---

*Pro tip: The best classes are like good tools—they do one thing well, are easy to use correctly, and hard to use incorrectly. If you find yourself writing a class called "Manager" or "Helper," stop and think about what it actually does. Give it a name that reflects its true purpose.*