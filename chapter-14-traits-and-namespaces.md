# Chapter 14: Traits and Namespaces

PHP gives us two powerful organizational tools that solve common development challenges: traits for sharing code between unrelated classes, and namespaces for organizing code and avoiding naming conflicts. This chapter explores both features, showing you how to write more modular, reusable, and conflict-free PHP code.

## Understanding Traits

Traits are PHP's solution to single inheritance limitations. While a class can only extend one parent class, it can use multiple traits. Think of traits as "copy and paste" for methods - they let you share code between classes that don't share a common ancestor.

### Basic Trait Usage

A trait looks like a class but can't be instantiated on its own. It's a collection of methods that can be "used" by classes.

```php
<?php
trait Timestampable {
    protected $created_at;
    protected $updated_at;

    public function setCreatedAt($timestamp = null) {
        $this->created_at = $timestamp ?: time();
    }

    public function setUpdatedAt($timestamp = null) {
        $this->updated_at = $timestamp ?: time();
    }

    public function getCreatedAt() {
        return $this->created_at;
    }

    public function getUpdatedAt() {
        return $this->updated_at;
    }

    public function touch() {
        $this->setUpdatedAt();
    }

    public function getAge() {
        if (!$this->created_at) {
            return 0;
        }
        return time() - $this->created_at;
    }

    public function getFormattedCreatedAt($format = 'Y-m-d H:i:s') {
        return $this->created_at ? date($format, $this->created_at) : null;
    }

    public function getFormattedUpdatedAt($format = 'Y-m-d H:i:s') {
        return $this->updated_at ? date($format, $this->updated_at) : null;
    }
}

trait Sluggable {
    protected $slug;

    public function setSlug($text) {
        $this->slug = $this->generateSlug($text);
    }

    public function getSlug() {
        return $this->slug;
    }

    protected function generateSlug($text) {
        // Convert to lowercase
        $slug = strtolower($text);

        // Replace non-alphanumeric characters with dashes
        $slug = preg_replace('/[^a-z0-9]+/', '-', $slug);

        // Remove leading/trailing dashes
        $slug = trim($slug, '-');

        return $slug;
    }

    public function generateUniqueSlug($text, $existing_slugs = []) {
        $base_slug = $this->generateSlug($text);
        $slug = $base_slug;
        $counter = 1;

        while (in_array($slug, $existing_slugs)) {
            $slug = $base_slug . '-' . $counter;
            $counter++;
        }

        $this->slug = $slug;
        return $slug;
    }
}

// Using traits in different classes
class BlogPost {
    use Timestampable, Sluggable;

    private $title;
    private $content;
    private $author;

    public function __construct($title, $content, $author) {
        $this->title = $title;
        $this->content = $content;
        $this->author = $author;
        $this->setCreatedAt();
        $this->setUpdatedAt();
        $this->setSlug($title);
    }

    public function update($content) {
        $this->content = $content;
        $this->touch(); // From Timestampable trait
    }

    public function getTitle() {
        return $this->title;
    }

    public function getUrl() {
        return "/blog/" . $this->getSlug(); // From Sluggable trait
    }
}

class Product {
    use Timestampable, Sluggable;

    private $name;
    private $price;
    private $sku;

    public function __construct($name, $price, $sku) {
        $this->name = $name;
        $this->price = $price;
        $this->sku = $sku;
        $this->setCreatedAt();
        $this->setSlug($name);
    }

    public function updatePrice($new_price) {
        $this->price = $new_price;
        $this->touch(); // From Timestampable trait
    }

    public function getProductUrl() {
        return "/products/" . $this->getSlug(); // From Sluggable trait
    }
}

// Both classes have the same functionality from traits
$post = new BlogPost("Understanding PHP Traits", "Traits are awesome...", "John Doe");
echo "Post created at: " . $post->getFormattedCreatedAt() . "\n";
echo "Post URL: " . $post->getUrl() . "\n";
echo "Post age: " . $post->getAge() . " seconds\n\n";

$product = new Product("Wireless Mouse", 29.99, "WM-001");
echo "Product slug: " . $product->getSlug() . "\n";
echo "Product URL: " . $product->getProductUrl() . "\n";
echo "Product created: " . $product->getFormattedCreatedAt() . "\n";
```

### Multiple Traits and Conflict Resolution

When using multiple traits, you might encounter method name conflicts. PHP provides ways to resolve these conflicts.

```php
<?php
trait Logger {
    protected $log_file = 'app.log';

    public function log($message) {
        $timestamp = date('Y-m-d H:i:s');
        $formatted = "[{$timestamp}] {$message}\n";
        file_put_contents($this->log_file, $formatted, FILE_APPEND);
    }

    public function setLogFile($file) {
        $this->log_file = $file;
    }

    protected function formatMessage($message, $level = 'INFO') {
        return "[{$level}] {$message}";
    }
}

trait Debugger {
    protected $debug_mode = false;

    public function debug($message) {
        if ($this->debug_mode) {
            echo "DEBUG: {$message}\n";
        }
    }

    public function setDebugMode($enabled) {
        $this->debug_mode = $enabled;
    }

    // Same method name as Logger trait!
    protected function formatMessage($message, $level = 'DEBUG') {
        return "*** {$level}: {$message} ***";
    }
}

trait EventEmitter {
    private $listeners = [];

    public function on($event, callable $callback) {
        if (!isset($this->listeners[$event])) {
            $this->listeners[$event] = [];
        }
        $this->listeners[$event][] = $callback;
    }

    public function emit($event, ...$args) {
        if (isset($this->listeners[$event])) {
            foreach ($this->listeners[$event] as $callback) {
                call_user_func_array($callback, $args);
            }
        }
    }

    public function off($event) {
        unset($this->listeners[$event]);
    }

    public function getListeners($event = null) {
        if ($event === null) {
            return $this->listeners;
        }
        return $this->listeners[$event] ?? [];
    }
}

// Resolving conflicts with insteadof and as
class Application {
    use Logger, Debugger, EventEmitter {
        // Resolve conflict: use Logger's formatMessage
        Logger::formatMessage insteadof Debugger;

        // But still make Debugger's version available with alias
        Debugger::formatMessage as debugFormat;
    }

    private $name;

    public function __construct($name) {
        $this->name = $name;
        $this->setLogFile($name . '.log');

        // Register some events
        $this->on('start', function() {
            $this->log("Application {$this->name} started");
        });

        $this->on('error', function($error) {
            $this->log($this->formatMessage($error, 'ERROR'));
        });
    }

    public function run() {
        $this->emit('start');
        $this->debug("Running application logic");

        // Simulate some work
        for ($i = 1; $i <= 3; $i++) {
            $this->debug("Processing step {$i}");
            sleep(1);
        }

        // Using both formatting methods
        $message = "Task completed";
        echo "Logger format: " . $this->formatMessage($message) . "\n";
        echo "Debug format: " . $this->debugFormat($message) . "\n";
    }

    public function simulateError($error_message) {
        $this->emit('error', $error_message);
    }
}

$app = new Application("MyApp");
$app->setDebugMode(true);
$app->run();
$app->simulateError("Something went wrong!");
```

### Trait Properties and Method Visibility

Traits can define properties and modify method visibility when used in classes.

```php
<?php
trait Cacheable {
    private $cache = [];
    private $cache_ttl = 3600; // 1 hour default
    private $cache_timestamps = [];

    public function setCacheTTL($seconds) {
        $this->cache_ttl = $seconds;
    }

    protected function getFromCache($key) {
        if (!isset($this->cache[$key])) {
            return null;
        }

        // Check if cache has expired
        if (isset($this->cache_timestamps[$key])) {
            $age = time() - $this->cache_timestamps[$key];
            if ($age > $this->cache_ttl) {
                $this->clearCache($key);
                return null;
            }
        }

        return $this->cache[$key];
    }

    protected function setCache($key, $value) {
        $this->cache[$key] = $value;
        $this->cache_timestamps[$key] = time();
    }

    protected function clearCache($key = null) {
        if ($key === null) {
            $this->cache = [];
            $this->cache_timestamps = [];
        } else {
            unset($this->cache[$key]);
            unset($this->cache_timestamps[$key]);
        }
    }

    public function getCacheStats() {
        $stats = [
            'items' => count($this->cache),
            'memory' => strlen(serialize($this->cache)),
            'oldest' => null
        ];

        if (!empty($this->cache_timestamps)) {
            $oldest_time = min($this->cache_timestamps);
            $stats['oldest'] = time() - $oldest_time;
        }

        return $stats;
    }
}

trait Validatable {
    private $errors = [];
    private $rules = [];

    public function addRule($field, callable $validator, $error_message) {
        if (!isset($this->rules[$field])) {
            $this->rules[$field] = [];
        }

        $this->rules[$field][] = [
            'validator' => $validator,
            'message' => $error_message
        ];
    }

    protected function validate($data) {
        $this->errors = [];

        foreach ($this->rules as $field => $field_rules) {
            $value = $data[$field] ?? null;

            foreach ($field_rules as $rule) {
                if (!$rule['validator']($value)) {
                    if (!isset($this->errors[$field])) {
                        $this->errors[$field] = [];
                    }
                    $this->errors[$field][] = $rule['message'];
                }
            }
        }

        return empty($this->errors);
    }

    public function getErrors() {
        return $this->errors;
    }

    public function hasErrors() {
        return !empty($this->errors);
    }

    public function getFirstError() {
        if (empty($this->errors)) {
            return null;
        }

        $first_field = array_key_first($this->errors);
        return $this->errors[$first_field][0] ?? null;
    }
}

// Changing method visibility
class UserRepository {
    use Cacheable {
        clearCache as public; // Make clearCache public
        getFromCache as private getUserFromCache; // Make private with alias
    }
    use Validatable;

    private $users = [];

    public function __construct() {
        // Set up validation rules
        $this->addRule('email', function($value) {
            return filter_var($value, FILTER_VALIDATE_EMAIL) !== false;
        }, "Invalid email address");

        $this->addRule('age', function($value) {
            return is_numeric($value) && $value >= 18 && $value <= 120;
        }, "Age must be between 18 and 120");

        $this->addRule('username', function($value) {
            return !empty($value) && strlen($value) >= 3;
        }, "Username must be at least 3 characters");
    }

    public function createUser($data) {
        if (!$this->validate($data)) {
            return false;
        }

        $id = uniqid('user_');
        $this->users[$id] = $data;

        // Cache the user
        $this->setCache($id, $data);

        return $id;
    }

    public function getUser($id) {
        // Try cache first (using private alias)
        $cached = $this->getUserFromCache($id);
        if ($cached !== null) {
            echo "Retrieved from cache\n";
            return $cached;
        }

        // Get from "database"
        if (isset($this->users[$id])) {
            echo "Retrieved from database\n";
            $user = $this->users[$id];
            $this->setCache($id, $user);
            return $user;
        }

        return null;
    }
}

$repo = new UserRepository();
$repo->setCacheTTL(5); // 5 second cache

// Valid user
$user_data = [
    'username' => 'johndoe',
    'email' => 'john@example.com',
    'age' => 25
];

if ($id = $repo->createUser($user_data)) {
    echo "User created with ID: {$id}\n";
    $repo->getUser($id); // From cache
    sleep(2);
    $repo->getUser($id); // Still from cache

    echo "Cache stats: " . json_encode($repo->getCacheStats()) . "\n";

    // Public clearCache method (visibility changed)
    $repo->clearCache();
    echo "Cache cleared\n";

    $repo->getUser($id); // From database
} else {
    echo "Validation failed:\n";
    print_r($repo->getErrors());
}

// Invalid user
$invalid_data = [
    'username' => 'ab', // Too short
    'email' => 'not-an-email',
    'age' => 15 // Too young
];

if (!$repo->createUser($invalid_data)) {
    echo "\nValidation errors:\n";
    foreach ($repo->getErrors() as $field => $errors) {
        echo "{$field}: " . implode(', ', $errors) . "\n";
    }
}
```

### Traits Using Traits

Traits can use other traits, allowing you to compose complex behaviors.

```php
<?php
trait Identifiable {
    protected $id;

    public function setId($id) {
        $this->id = $id;
    }

    public function getId() {
        return $this->id;
    }

    public function generateId() {
        $this->id = uniqid('id_', true);
        return $this->id;
    }
}

trait Nameable {
    protected $name;

    public function setName($name) {
        $this->name = $name;
    }

    public function getName() {
        return $this->name;
    }

    public function getDisplayName() {
        return ucwords($this->name);
    }
}

trait Describable {
    protected $description;

    public function setDescription($description) {
        $this->description = $description;
    }

    public function getDescription() {
        return $this->description;
    }

    public function getSummary($length = 100) {
        if (strlen($this->description) <= $length) {
            return $this->description;
        }
        return substr($this->description, 0, $length - 3) . '...';
    }
}

// Composite trait using other traits
trait Entity {
    use Identifiable, Nameable, Describable;

    protected $metadata = [];

    public function toArray() {
        return [
            'id' => $this->id ?? null,
            'name' => $this->name ?? null,
            'description' => $this->description ?? null,
            'metadata' => $this->metadata
        ];
    }

    public function fromArray(array $data) {
        if (isset($data['id'])) $this->setId($data['id']);
        if (isset($data['name'])) $this->setName($data['name']);
        if (isset($data['description'])) $this->setDescription($data['description']);
        if (isset($data['metadata'])) $this->metadata = $data['metadata'];
    }

    public function setMetadata($key, $value) {
        $this->metadata[$key] = $value;
    }

    public function getMetadata($key = null) {
        if ($key === null) {
            return $this->metadata;
        }
        return $this->metadata[$key] ?? null;
    }
}

trait Versionable {
    protected $version = 1;
    protected $version_history = [];

    public function incrementVersion() {
        $this->version_history[] = [
            'version' => $this->version,
            'timestamp' => time(),
            'snapshot' => $this->createSnapshot()
        ];
        $this->version++;
    }

    public function getVersion() {
        return $this->version;
    }

    public function getVersionHistory() {
        return $this->version_history;
    }

    public function revertToVersion($version) {
        foreach ($this->version_history as $history) {
            if ($history['version'] == $version) {
                $this->restoreSnapshot($history['snapshot']);
                $this->version = $version + 1;
                return true;
            }
        }
        return false;
    }

    abstract protected function createSnapshot();
    abstract protected function restoreSnapshot($snapshot);
}

// Complex trait composition
trait AuditableEntity {
    use Entity, Versionable;

    protected $created_by;
    protected $modified_by;
    protected $created_at;
    protected $modified_at;

    public function setCreatedBy($user) {
        $this->created_by = $user;
        $this->created_at = time();
    }

    public function setModifiedBy($user) {
        $this->modified_by = $user;
        $this->modified_at = time();
        $this->incrementVersion();
    }

    protected function createSnapshot() {
        return $this->toArray();
    }

    protected function restoreSnapshot($snapshot) {
        $this->fromArray($snapshot);
    }

    public function getAuditInfo() {
        return [
            'created_by' => $this->created_by,
            'created_at' => $this->created_at ? date('Y-m-d H:i:s', $this->created_at) : null,
            'modified_by' => $this->modified_by,
            'modified_at' => $this->modified_at ? date('Y-m-d H:i:s', $this->modified_at) : null,
            'version' => $this->version
        ];
    }
}

// Using the composite trait
class Document {
    use AuditableEntity;

    private $content;
    private $type;

    public function __construct($name, $content, $type = 'text') {
        $this->generateId();
        $this->setName($name);
        $this->content = $content;
        $this->type = $type;
    }

    public function updateContent($content, $user) {
        $this->content = $content;
        $this->setModifiedBy($user);
    }

    public function getContent() {
        return $this->content;
    }

    protected function createSnapshot() {
        $snapshot = parent::createSnapshot();
        $snapshot['content'] = $this->content;
        $snapshot['type'] = $this->type;
        return $snapshot;
    }

    protected function restoreSnapshot($snapshot) {
        parent::restoreSnapshot($snapshot);
        $this->content = $snapshot['content'] ?? '';
        $this->type = $snapshot['type'] ?? 'text';
    }
}

$doc = new Document("Project Proposal", "Initial content");
$doc->setDescription("A proposal for the new project");
$doc->setCreatedBy("Alice");

echo "Document ID: " . $doc->getId() . "\n";
echo "Document Name: " . $doc->getDisplayName() . "\n";
echo "Version: " . $doc->getVersion() . "\n\n";

$doc->updateContent("Updated content with more details", "Bob");
echo "After update - Version: " . $doc->getVersion() . "\n";

$doc->updateContent("Final version with all changes", "Charlie");
echo "After second update - Version: " . $doc->getVersion() . "\n\n";

echo "Audit Info:\n";
print_r($doc->getAuditInfo());

echo "\nReverting to version 1...\n";
$doc->revertToVersion(1);
echo "Content after revert: " . $doc->getContent() . "\n";
echo "Current version: " . $doc->getVersion() . "\n";
```

## Working with Namespaces

Namespaces solve the problem of naming conflicts in large projects. They provide a way to encapsulate classes, interfaces, functions, and constants, similar to how directories organize files.

### Declaring and Using Namespaces

```php
<?php
// File: src/Database/Connection.php
namespace Database;

class Connection {
    private $host;
    private $database;
    private $username;
    private $connected = false;

    public function __construct($host, $database, $username) {
        $this->host = $host;
        $this->database = $database;
        $this->username = $username;
    }

    public function connect() {
        echo "Connecting to {$this->database} on {$this->host} as {$this->username}\n";
        $this->connected = true;
    }

    public function isConnected() {
        return $this->connected;
    }
}

// File: src/Database/Query.php
namespace Database;

class Query {
    private $connection;
    private $table;
    private $conditions = [];

    public function __construct(Connection $connection) {
        $this->connection = $connection;
    }

    public function table($table) {
        $this->table = $table;
        return $this;
    }

    public function where($column, $operator, $value) {
        $this->conditions[] = "{$column} {$operator} '{$value}'";
        return $this;
    }

    public function get() {
        if (!$this->connection->isConnected()) {
            throw new \Exception("Not connected to database");
        }

        $sql = "SELECT * FROM {$this->table}";
        if (!empty($this->conditions)) {
            $sql .= " WHERE " . implode(" AND ", $this->conditions);
        }

        echo "Executing: {$sql}\n";
        return []; // Simulated results
    }
}

// File: src/Http/Request.php
namespace Http;

class Request {
    private $method;
    private $url;
    private $headers = [];
    private $body;

    public function __construct($method, $url) {
        $this->method = $method;
        $this->url = $url;
    }

    public function setHeader($name, $value) {
        $this->headers[$name] = $value;
    }

    public function setBody($body) {
        $this->body = $body;
    }

    public function send() {
        echo "Sending {$this->method} request to {$this->url}\n";

        if (!empty($this->headers)) {
            echo "Headers:\n";
            foreach ($this->headers as $name => $value) {
                echo "  {$name}: {$value}\n";
            }
        }

        if ($this->body) {
            echo "Body: {$this->body}\n";
        }

        // Simulated response
        return new Response(200, "Success");
    }
}

// File: src/Http/Response.php
namespace Http;

class Response {
    private $status_code;
    private $body;
    private $headers = [];

    public function __construct($status_code, $body) {
        $this->status_code = $status_code;
        $this->body = $body;
    }

    public function getStatusCode() {
        return $this->status_code;
    }

    public function getBody() {
        return $this->body;
    }

    public function setHeader($name, $value) {
        $this->headers[$name] = $value;
    }

    public function getHeaders() {
        return $this->headers;
    }
}

// File: app.php - Using the namespaced classes
namespace App;

// Import classes from other namespaces
use Database\Connection;
use Database\Query;
use Http\Request;
use Http\Response;

class Application {
    private $db_connection;

    public function __construct() {
        // Using the imported classes
        $this->db_connection = new Connection('localhost', 'myapp', 'user');
        $this->db_connection->connect();
    }

    public function fetchUsers() {
        $query = new Query($this->db_connection);
        return $query->table('users')
                    ->where('active', '=', 1)
                    ->get();
    }

    public function makeApiCall($endpoint) {
        $request = new Request('GET', $endpoint);
        $request->setHeader('Authorization', 'Bearer token123');

        $response = $request->send();

        if ($response->getStatusCode() === 200) {
            echo "API call successful: " . $response->getBody() . "\n";
        }
    }
}

// Using the application
$app = new Application();
$app->fetchUsers();
$app->makeApiCall('https://api.example.com/data');
```

### Namespace Aliases and Importing

PHP provides several ways to work with long namespace names more conveniently.

```php
<?php
// File: src/Company/Project/Module/Authentication/UserAuthenticator.php
namespace Company\Project\Module\Authentication;

class UserAuthenticator {
    private $users = [];

    public function addUser($username, $password) {
        $this->users[$username] = password_hash($password, PASSWORD_DEFAULT);
    }

    public function authenticate($username, $password) {
        if (!isset($this->users[$username])) {
            return false;
        }
        return password_verify($password, $this->users[$username]);
    }
}

// File: src/Company/Project/Module/Authentication/TokenGenerator.php
namespace Company\Project\Module\Authentication;

class TokenGenerator {
    public function generate($length = 32) {
        return bin2hex(random_bytes($length / 2));
    }

    public function generateJWT($payload) {
        // Simplified JWT generation
        $header = base64_encode(json_encode(['alg' => 'HS256', 'typ' => 'JWT']));
        $payload = base64_encode(json_encode($payload));
        $signature = base64_encode(hash_hmac('sha256', "{$header}.{$payload}", 'secret'));

        return "{$header}.{$payload}.{$signature}";
    }
}

// File: src/Company/Project/Module/Database/UserRepository.php
namespace Company\Project\Module\Database;

class UserRepository {
    private $users = [];

    public function save($user) {
        $this->users[$user['id']] = $user;
    }

    public function find($id) {
        return $this->users[$id] ?? null;
    }

    public function findByEmail($email) {
        foreach ($this->users as $user) {
            if ($user['email'] === $email) {
                return $user;
            }
        }
        return null;
    }
}

// File: main.php - Different ways to use namespaced classes
namespace MyApp;

// Method 1: Fully qualified name
$auth1 = new \Company\Project\Module\Authentication\UserAuthenticator();

// Method 2: Import with use
use Company\Project\Module\Authentication\UserAuthenticator;
use Company\Project\Module\Authentication\TokenGenerator;

$auth2 = new UserAuthenticator();
$token_gen = new TokenGenerator();

// Method 3: Aliasing
use Company\Project\Module\Database\UserRepository as UserRepo;
use Company\Project\Module\Authentication\UserAuthenticator as Auth;

$repo = new UserRepo();
$auth3 = new Auth();

// Method 4: Importing multiple classes from same namespace
use Company\Project\Module\Authentication\{
    UserAuthenticator as Authenticator,
    TokenGenerator as TokenGen
};

$auth4 = new Authenticator();
$token_gen2 = new TokenGen();

// Method 5: Global namespace
class LocalClass {
    public function useGlobalClass() {
        // Accessing PHP's built-in DateTime (global namespace)
        $date = new \DateTime();

        // Without the \, PHP would look for MyApp\DateTime
        return $date->format('Y-m-d');
    }
}

// Practical example combining everything
class UserService {
    private UserRepo $repository;
    private Authenticator $authenticator;
    private TokenGen $tokenGenerator;

    public function __construct() {
        $this->repository = new UserRepo();
        $this->authenticator = new Authenticator();
        $this->tokenGenerator = new TokenGen();
    }

    public function register($email, $password) {
        // Create user
        $user = [
            'id' => uniqid('user_'),
            'email' => $email,
            'created_at' => time()
        ];

        // Save to repository
        $this->repository->save($user);

        // Add to authenticator
        $this->authenticator->addUser($email, $password);

        // Generate token
        $token = $this->tokenGenerator->generateJWT([
            'user_id' => $user['id'],
            'email' => $email
        ]);

        return [
            'user' => $user,
            'token' => $token
        ];
    }

    public function login($email, $password) {
        // Find user
        $user = $this->repository->findByEmail($email);
        if (!$user) {
            return false;
        }

        // Authenticate
        if ($this->authenticator->authenticate($email, $password)) {
            $token = $this->tokenGenerator->generateJWT([
                'user_id' => $user['id'],
                'email' => $email
            ]);

            return [
                'user' => $user,
                'token' => $token
            ];
        }

        return false;
    }
}

$service = new UserService();
$result = $service->register('user@example.com', 'password123');
echo "Registered user: " . $result['user']['id'] . "\n";
echo "Token: " . $result['token'] . "\n";

$login = $service->login('user@example.com', 'password123');
if ($login) {
    echo "Login successful!\n";
}
```

### Sub-namespaces and Organization

Namespaces can be nested to create a hierarchy that mirrors your project structure.

```php
<?php
// File structure:
// src/
//   Core/
//     Config.php
//     Logger.php
//   Controllers/
//     BaseController.php
//     UserController.php
//     ProductController.php
//   Models/
//     BaseModel.php
//     User.php
//     Product.php
//   Views/
//     Template.php
//     Renderer.php

// File: src/Core/Config.php
namespace App\Core;

class Config {
    private static $settings = [];

    public static function set($key, $value) {
        self::$settings[$key] = $value;
    }

    public static function get($key, $default = null) {
        return self::$settings[$key] ?? $default;
    }

    public static function load($file) {
        if (file_exists($file)) {
            $config = include $file;
            self::$settings = array_merge(self::$settings, $config);
        }
    }
}

// File: src/Core/Logger.php
namespace App\Core;

class Logger {
    private $log_level;
    private $log_file;

    const LEVEL_DEBUG = 0;
    const LEVEL_INFO = 1;
    const LEVEL_WARNING = 2;
    const LEVEL_ERROR = 3;

    public function __construct($log_file = 'app.log', $log_level = self::LEVEL_INFO) {
        $this->log_file = $log_file;
        $this->log_level = $log_level;
    }

    public function debug($message) {
        $this->log($message, self::LEVEL_DEBUG);
    }

    public function info($message) {
        $this->log($message, self::LEVEL_INFO);
    }

    public function warning($message) {
        $this->log($message, self::LEVEL_WARNING);
    }

    public function error($message) {
        $this->log($message, self::LEVEL_ERROR);
    }

    private function log($message, $level) {
        if ($level >= $this->log_level) {
            $level_name = $this->getLevelName($level);
            $timestamp = date('Y-m-d H:i:s');
            $formatted = "[{$timestamp}] [{$level_name}] {$message}\n";
            file_put_contents($this->log_file, $formatted, FILE_APPEND);
        }
    }

    private function getLevelName($level) {
        $names = [
            self::LEVEL_DEBUG => 'DEBUG',
            self::LEVEL_INFO => 'INFO',
            self::LEVEL_WARNING => 'WARNING',
            self::LEVEL_ERROR => 'ERROR'
        ];
        return $names[$level] ?? 'UNKNOWN';
    }
}

// File: src/Models/BaseModel.php
namespace App\Models;

use App\Core\Logger;

abstract class BaseModel {
    protected $id;
    protected Logger $logger;
    protected $table;

    public function __construct() {
        $this->logger = new Logger();
        $this->table = $this->getTableName();
    }

    abstract protected function getTableName();

    public function save() {
        if ($this->id) {
            $this->logger->info("Updating {$this->table} with ID: {$this->id}");
            return $this->update();
        } else {
            $this->id = uniqid();
            $this->logger->info("Creating new {$this->table} with ID: {$this->id}");
            return $this->insert();
        }
    }

    protected function insert() {
        // Simulated database insert
        return true;
    }

    protected function update() {
        // Simulated database update
        return true;
    }

    public function delete() {
        $this->logger->info("Deleting {$this->table} with ID: {$this->id}");
        // Simulated delete
        return true;
    }

    public function getId() {
        return $this->id;
    }
}

// File: src/Models/User.php
namespace App\Models;

class User extends BaseModel {
    private $username;
    private $email;
    private $roles = [];

    protected function getTableName() {
        return 'users';
    }

    public function setUsername($username) {
        $this->username = $username;
    }

    public function setEmail($email) {
        $this->email = $email;
    }

    public function addRole($role) {
        if (!in_array($role, $this->roles)) {
            $this->roles[] = $role;
        }
    }

    public function hasRole($role) {
        return in_array($role, $this->roles);
    }

    public function toArray() {
        return [
            'id' => $this->id,
            'username' => $this->username,
            'email' => $this->email,
            'roles' => $this->roles
        ];
    }
}

// File: src/Models/Product.php
namespace App\Models;

class Product extends BaseModel {
    private $name;
    private $price;
    private $stock;

    protected function getTableName() {
        return 'products';
    }

    public function setName($name) {
        $this->name = $name;
    }

    public function setPrice($price) {
        $this->price = $price;
    }

    public function setStock($stock) {
        $this->stock = $stock;
    }

    public function isInStock() {
        return $this->stock > 0;
    }

    public function reduceStock($amount) {
        if ($this->stock >= $amount) {
            $this->stock -= $amount;
            return true;
        }
        return false;
    }

    public function toArray() {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'price' => $this->price,
            'stock' => $this->stock,
            'in_stock' => $this->isInStock()
        ];
    }
}

// File: src/Controllers/BaseController.php
namespace App\Controllers;

use App\Core\Config;
use App\Core\Logger;
use App\Views\Renderer;

abstract class BaseController {
    protected Logger $logger;
    protected Renderer $renderer;

    public function __construct() {
        $this->logger = new Logger();
        $this->renderer = new Renderer();
    }

    protected function json($data, $status = 200) {
        http_response_code($status);
        header('Content-Type: application/json');
        echo json_encode($data);
    }

    protected function redirect($url) {
        header("Location: {$url}");
        exit;
    }

    protected function render($template, $data = []) {
        return $this->renderer->render($template, $data);
    }

    abstract public function index();
}

// File: src/Controllers/UserController.php
namespace App\Controllers;

use App\Models\User;

class UserController extends BaseController {
    public function index() {
        $this->logger->info("UserController::index called");

        // Simulated user list
        $users = [
            ['id' => '1', 'username' => 'alice', 'email' => 'alice@example.com'],
            ['id' => '2', 'username' => 'bob', 'email' => 'bob@example.com']
        ];

        return $this->json(['users' => $users]);
    }

    public function create($data) {
        $user = new User();
        $user->setUsername($data['username']);
        $user->setEmail($data['email']);
        $user->addRole('user');

        if ($user->save()) {
            $this->logger->info("Created user: {$data['username']}");
            return $this->json(['success' => true, 'user' => $user->toArray()], 201);
        }

        return $this->json(['success' => false, 'error' => 'Failed to create user'], 400);
    }

    public function show($id) {
        // Simulated user fetch
        $user = new User();
        $user->setUsername('johndoe');
        $user->setEmail('john@example.com');

        return $this->json(['user' => $user->toArray()]);
    }
}

// File: src/Controllers/ProductController.php
namespace App\Controllers;

use App\Models\Product;

class ProductController extends BaseController {
    public function index() {
        $this->logger->info("ProductController::index called");

        // Simulated product list
        $products = [];
        for ($i = 1; $i <= 3; $i++) {
            $product = new Product();
            $product->setName("Product {$i}");
            $product->setPrice(19.99 * $i);
            $product->setStock(10 * $i);
            $products[] = $product->toArray();
        }

        return $this->json(['products' => $products]);
    }

    public function purchase($product_id, $quantity) {
        // Simulated product
        $product = new Product();
        $product->setName("Sample Product");
        $product->setPrice(29.99);
        $product->setStock(5);

        if ($product->reduceStock($quantity)) {
            $product->save();
            $this->logger->info("Product {$product_id} purchased, quantity: {$quantity}");

            return $this->json([
                'success' => true,
                'message' => 'Purchase successful',
                'remaining_stock' => $product->toArray()['stock']
            ]);
        }

        return $this->json([
            'success' => false,
            'error' => 'Insufficient stock'
        ], 400);
    }
}

// File: src/Views/Renderer.php
namespace App\Views;

class Renderer {
    private $template_path = 'templates/';

    public function render($template, $data = []) {
        $file = $this->template_path . $template . '.php';

        if (!file_exists($file)) {
            throw new \Exception("Template not found: {$template}");
        }

        // Extract variables for use in template
        extract($data);

        // Capture output
        ob_start();
        include $file;
        return ob_get_clean();
    }

    public function setTemplatePath($path) {
        $this->template_path = rtrim($path, '/') . '/';
    }
}

// File: bootstrap.php - Application entry point
namespace App;

use App\Core\Config;
use App\Controllers\UserController;
use App\Controllers\ProductController;

// Configure application
Config::set('app_name', 'My Application');
Config::set('version', '1.0.0');
Config::set('debug', true);

// Example usage
$userController = new UserController();
$productController = new ProductController();

echo "Application: " . Config::get('app_name') . " v" . Config::get('version') . "\n\n";

// Simulate HTTP requests
echo "GET /users:\n";
$userController->index();
echo "\n\n";

echo "POST /users:\n";
$userController->create([
    'username' => 'newuser',
    'email' => 'new@example.com'
]);
echo "\n\n";

echo "GET /products:\n";
$productController->index();
echo "\n\n";

echo "POST /products/1/purchase:\n";
$productController->purchase(1, 2);
```

### Autoloading with Namespaces

PHP's autoloading feature works perfectly with namespaces, allowing you to automatically load classes when they're needed.

```php
<?php
// File: autoloader.php

spl_autoload_register(function ($class) {
    // Convert namespace to file path
    // App\Controllers\UserController -> App/Controllers/UserController.php
    $file = str_replace('\\', DIRECTORY_SEPARATOR, $class) . '.php';

    // Check common directories
    $directories = [
        __DIR__ . '/src/',
        __DIR__ . '/lib/',
        __DIR__ . '/vendor/'
    ];

    foreach ($directories as $directory) {
        $full_path = $directory . $file;
        if (file_exists($full_path)) {
            require_once $full_path;
            return true;
        }
    }

    return false;
});

// PSR-4 Autoloader implementation
class Autoloader {
    private $prefixes = [];

    public function register() {
        spl_autoload_register([$this, 'loadClass']);
    }

    public function addNamespace($prefix, $base_dir) {
        // Normalize namespace prefix
        $prefix = trim($prefix, '\\') . '\\';

        // Normalize base directory
        $base_dir = rtrim($base_dir, DIRECTORY_SEPARATOR) . '/';

        // Initialize prefix array
        if (!isset($this->prefixes[$prefix])) {
            $this->prefixes[$prefix] = [];
        }

        // Add base directory for namespace prefix
        $this->prefixes[$prefix][] = $base_dir;
    }

    public function loadClass($class) {
        // Work through each namespace prefix
        foreach ($this->prefixes as $prefix => $base_dirs) {
            // Does the class use this namespace prefix?
            if (strpos($class, $prefix) === 0) {
                // Get the relative class name
                $relative_class = substr($class, strlen($prefix));

                // Replace namespace separators with directory separators
                $file = str_replace('\\', '/', $relative_class) . '.php';

                // Try each base directory
                foreach ($base_dirs as $base_dir) {
                    $full_file = $base_dir . $file;

                    if (file_exists($full_file)) {
                        require_once $full_file;
                        return true;
                    }
                }
            }
        }

        return false;
    }
}

// Using the autoloader
$autoloader = new Autoloader();
$autoloader->register();

// Map namespaces to directories
$autoloader->addNamespace('App', __DIR__ . '/src');
$autoloader->addNamespace('App\\Controllers', __DIR__ . '/src/Controllers');
$autoloader->addNamespace('App\\Models', __DIR__ . '/src/Models');
$autoloader->addNamespace('App\\Core', __DIR__ . '/src/Core');
$autoloader->addNamespace('Vendor\\Package', __DIR__ . '/vendor/package/src');

// Now you can use classes without require/include
use App\Controllers\UserController;
use App\Models\User;
use App\Core\Config;

$controller = new UserController();
$user = new User();
Config::set('loaded', true);
```

## Combining Traits and Namespaces

Here's a practical example that combines traits and namespaces to build a modular system.

```php
<?php
// File: src/Traits/Observable.php
namespace App\Traits;

trait Observable {
    private $observers = [];

    public function attach($event, callable $callback) {
        if (!isset($this->observers[$event])) {
            $this->observers[$event] = [];
        }
        $this->observers[$event][] = $callback;
    }

    public function detach($event) {
        unset($this->observers[$event]);
    }

    protected function notify($event, ...$args) {
        if (isset($this->observers[$event])) {
            foreach ($this->observers[$event] as $callback) {
                call_user_func_array($callback, $args);
            }
        }
    }
}

// File: src/Traits/Singleton.php
namespace App\Traits;

trait Singleton {
    private static $instance;

    public static function getInstance() {
        if (self::$instance === null) {
            self::$instance = new self();
        }
        return self::$instance;
    }

    private function __construct() {
        $this->init();
    }

    protected function init() {
        // Override in implementing class
    }

    private function __clone() {
        // Prevent cloning
    }

    private function __wakeup() {
        // Prevent unserializing
    }
}

// File: src/Services/EventManager.php
namespace App\Services;

use App\Traits\Singleton;

class EventManager {
    use Singleton;

    private $events = [];
    private $event_log = [];

    protected function init() {
        $this->events = [];
        $this->event_log = [];
    }

    public function trigger($event, $data = null) {
        $this->event_log[] = [
            'event' => $event,
            'data' => $data,
            'timestamp' => microtime(true)
        ];

        if (isset($this->events[$event])) {
            foreach ($this->events[$event] as $handler) {
                call_user_func($handler, $data);
            }
        }
    }

    public function on($event, callable $handler) {
        if (!isset($this->events[$event])) {
            $this->events[$event] = [];
        }
        $this->events[$event][] = $handler;
    }

    public function off($event) {
        unset($this->events[$event]);
    }

    public function getEventLog() {
        return $this->event_log;
    }
}

// File: src/Models/Order.php
namespace App\Models;

use App\Traits\Observable;
use App\Services\EventManager;

class Order {
    use Observable;

    private $id;
    private $items = [];
    private $status = 'pending';
    private $total = 0;

    public function __construct($id = null) {
        $this->id = $id ?: uniqid('order_');

        // Integrate with global event system
        $eventManager = EventManager::getInstance();
        $eventManager->on('order.created', function($order) {
            echo "Global event: Order {$order->id} was created\n";
        });
    }

    public function addItem($name, $price, $quantity = 1) {
        $item = [
            'name' => $name,
            'price' => $price,
            'quantity' => $quantity,
            'subtotal' => $price * $quantity
        ];

        $this->items[] = $item;
        $this->total += $item['subtotal'];

        // Notify local observers
        $this->notify('item.added', $item);

        // Trigger global event
        EventManager::getInstance()->trigger('order.item.added', [
            'order_id' => $this->id,
            'item' => $item
        ]);
    }

    public function setStatus($status) {
        $old_status = $this->status;
        $this->status = $status;

        $this->notify('status.changed', $old_status, $status);

        EventManager::getInstance()->trigger('order.status.changed', [
            'order_id' => $this->id,
            'old_status' => $old_status,
            'new_status' => $status
        ]);
    }

    public function complete() {
        $this->setStatus('completed');
        $this->notify('completed', $this);

        EventManager::getInstance()->trigger('order.completed', $this);
    }

    public function getTotal() {
        return $this->total;
    }

    public function getId() {
        return $this->id;
    }
}

// File: src/Services/NotificationService.php
namespace App\Services;

use App\Traits\Singleton;

class NotificationService {
    use Singleton;

    private $channels = [];

    protected function init() {
        $this->registerChannel('email', [$this, 'sendEmail']);
        $this->registerChannel('sms', [$this, 'sendSms']);
        $this->registerChannel('push', [$this, 'sendPush']);

        // Listen to order events
        $eventManager = EventManager::getInstance();

        $eventManager->on('order.completed', function($order) {
            $this->notify('email', [
                'to' => 'admin@example.com',
                'subject' => 'Order Completed',
                'body' => "Order {$order->getId()} has been completed. Total: $" .
                         number_format($order->getTotal(), 2)
            ]);
        });
    }

    public function registerChannel($name, callable $handler) {
        $this->channels[$name] = $handler;
    }

    public function notify($channel, $data) {
        if (isset($this->channels[$channel])) {
            call_user_func($this->channels[$channel], $data);
        }
    }

    private function sendEmail($data) {
        echo "📧 Email sent to {$data['to']}: {$data['subject']}\n";
        echo "   {$data['body']}\n";
    }

    private function sendSms($data) {
        echo "📱 SMS sent to {$data['number']}: {$data['message']}\n";
    }

    private function sendPush($data) {
        echo "🔔 Push notification: {$data['title']} - {$data['message']}\n";
    }
}

// File: app.php - Putting it all together
namespace App;

use App\Models\Order;
use App\Services\EventManager;
use App\Services\NotificationService;

// Initialize services (singletons)
$eventManager = EventManager::getInstance();
$notificationService = NotificationService::getInstance();

// Create an order with local observers
$order = new Order();

// Attach local observer to this specific order
$order->attach('item.added', function($item) {
    echo "Local observer: Added {$item['name']} x{$item['quantity']} to order\n";
});

$order->attach('status.changed', function($old, $new) {
    echo "Local observer: Order status changed from {$old} to {$new}\n";
});

// Add items
$order->addItem("Laptop", 999.99, 1);
$order->addItem("Mouse", 29.99, 2);
$order->addItem("Keyboard", 79.99, 1);

echo "\nOrder total: $" . number_format($order->getTotal(), 2) . "\n\n";

// Change status
$order->setStatus('processing');

// Complete the order
$order->complete();

// Check event log
echo "\nEvent Log:\n";
foreach ($eventManager->getEventLog() as $event) {
    echo "  [{$event['timestamp']}] {$event['event']}\n";
}
```

## Best Practices

### Trait Best Practices

1. **Use traits for shared behavior**: Traits are perfect for cross-cutting concerns like logging, caching, or timestamping.

2. **Keep traits focused**: Each trait should have a single, clear purpose.

3. **Avoid state in traits**: Traits work best for behavior, not for managing complex state.

4. **Document trait requirements**: If a trait expects certain properties or methods to exist, document them clearly.

5. **Use abstract methods in traits**: Force implementing classes to provide required functionality.

```php
<?php
trait DataExporter {
    abstract protected function getExportData();

    public function exportToJson() {
        return json_encode($this->getExportData());
    }

    public function exportToCsv() {
        $data = $this->getExportData();
        if (empty($data)) return '';

        $output = fopen('php://temp', 'r+');
        fputcsv($output, array_keys(reset($data)));

        foreach ($data as $row) {
            fputcsv($output, $row);
        }

        rewind($output);
        $csv = stream_get_contents($output);
        fclose($output);

        return $csv;
    }
}

class Report {
    use DataExporter;

    private $data = [];

    public function addData($row) {
        $this->data[] = $row;
    }

    protected function getExportData() {
        return $this->data;
    }
}
```

### Namespace Best Practices

1. **Follow PSR-4**: Use PSR-4 autoloading standard for consistent namespace-to-directory mapping.

2. **Use vendor namespaces**: Start with your vendor/company name to avoid conflicts.

3. **Keep namespaces shallow**: Avoid deeply nested namespaces (more than 3-4 levels).

4. **Group related classes**: Use sub-namespaces to group related functionality.

5. **Avoid generic names**: Be specific to prevent conflicts with other libraries.

## Exercises

1. **Create a trait for data validation** that can be used by different model classes to validate their data.

2. **Build a namespace structure** for an e-commerce application with proper organization of controllers, models, and services.

3. **Implement a caching trait** that can be used by any class to cache method results.

4. **Create a plugin system** using namespaces to dynamically load and execute plugins.

5. **Build a trait composition** that combines multiple traits to create a fully-featured entity class.

## Summary

Traits and namespaces are essential tools for organizing modern PHP applications. Traits solve the problem of code reuse across unrelated classes, letting you share functionality without the constraints of single inheritance. Namespaces organize your code into logical groups, preventing naming conflicts and making your codebase more maintainable.

Key takeaways:
- Traits provide horizontal code reuse across classes
- Use `use` statement to include traits in classes
- Resolve trait conflicts with `insteadof` and `as`
- Traits can use other traits for composition
- Namespaces prevent naming conflicts in large projects
- Use `use` statements to import classes from other namespaces
- Follow PSR-4 for autoloading with namespaces
- Combine traits and namespaces for well-organized, reusable code

Next, we'll explore design patterns in PHP - proven solutions to common programming problems that will take your object-oriented skills to the next level!