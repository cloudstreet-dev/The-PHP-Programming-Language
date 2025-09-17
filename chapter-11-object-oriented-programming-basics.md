# Chapter 11: Object-Oriented Programming Basics - Thinking in Objects

## The Paradigm Shift

For the first 10 chapters, we've been writing procedural code—a series of instructions executed from top to bottom. It's like following a recipe: do this, then that, check this, loop through that. Object-Oriented Programming (OOP) is different. Instead of writing instructions, you're creating things—objects that know things (properties) and can do things (methods).

Think of it this way: procedural programming is like being a micromanager, telling everyone exactly what to do step by step. OOP is like being a good manager—you create capable team members (objects) who know their job and can work independently. Understanding OOP is what separates PHP scripters from PHP developers.

## What Are Objects?

Objects are containers that bundle data and functionality together. Instead of having separate variables and functions floating around, you organize them into logical units.

```php
<?php
// Procedural approach - data and functions are separate
$carMake = 'Toyota';
$carModel = 'Camry';
$carYear = 2020;
$carSpeed = 0;

function accelerateCar(&$speed, $amount) {
    $speed += $amount;
}

function brakeCar(&$speed, $amount) {
    $speed = max(0, $speed - $amount);
}

accelerateCar($carSpeed, 30);

// Object-oriented approach - data and functions are bundled
class Car {
    public $make;
    public $model;
    public $year;
    private $speed = 0;

    public function __construct($make, $model, $year) {
        $this->make = $make;
        $this->model = $model;
        $this->year = $year;
    }

    public function accelerate($amount) {
        $this->speed += $amount;
    }

    public function brake($amount) {
        $this->speed = max(0, $this->speed - $amount);
    }

    public function getSpeed() {
        return $this->speed;
    }
}

$myCar = new Car('Toyota', 'Camry', 2020);
$myCar->accelerate(30);
echo $myCar->getSpeed(); // 30
?>
```

## Classes: The Blueprints

A class is a template for creating objects. It's like an architect's blueprint—it defines what the house will look like, but it's not a house itself. You use the blueprint to build actual houses (objects).

```php
<?php
// This is a class - a blueprint
class User {
    // Properties (attributes, fields)
    public $username;
    public $email;
    private $password;
    protected $createdAt;

    // Constructor - runs when object is created
    public function __construct($username, $email, $password) {
        $this->username = $username;
        $this->email = $email;
        $this->setPassword($password);
        $this->createdAt = date('Y-m-d H:i:s');
    }

    // Methods (functions)
    public function setPassword($password) {
        $this->password = password_hash($password, PASSWORD_DEFAULT);
    }

    public function verifyPassword($password) {
        return password_verify($password, $this->password);
    }

    public function getInfo() {
        return "User: {$this->username} ({$this->email})";
    }

    // Destructor - runs when object is destroyed
    public function __destruct() {
        // Cleanup code if needed
        echo "User {$this->username} object destroyed\n";
    }
}

// Creating objects (instances) from the class
$user1 = new User('john_doe', 'john@example.com', 'secret123');
$user2 = new User('jane_smith', 'jane@example.com', 'password456');

// Each object is independent
echo $user1->getInfo(); // User: john_doe (john@example.com)
echo $user2->getInfo(); // User: jane_smith (jane@example.com)

// Objects have their own data
$user1->username = 'john_updated';
echo $user1->username; // john_updated
echo $user2->username; // jane_smith (unchanged)
?>
```

## Properties: What Objects Know

Properties are variables that belong to an object. They can have different visibility levels:

```php
<?php
class BankAccount {
    // Public - accessible from anywhere
    public $accountNumber;

    // Private - only accessible within this class
    private $balance = 0;

    // Protected - accessible within this class and child classes
    protected $accountType = 'savings';

    // Static - belongs to the class, not instances
    private static $totalAccounts = 0;

    // Constants - unchangeable values
    const MINIMUM_BALANCE = 100;

    public function __construct($accountNumber, $initialDeposit = 0) {
        $this->accountNumber = $accountNumber;
        $this->balance = $initialDeposit;
        self::$totalAccounts++; // Accessing static property
    }

    // Getter method - controlled access to private property
    public function getBalance() {
        return $this->balance;
    }

    // Setter method - controlled modification of private property
    public function deposit($amount) {
        if ($amount > 0) {
            $this->balance += $amount;
            return true;
        }
        return false;
    }

    public function withdraw($amount) {
        if ($amount > 0 && $this->balance - $amount >= self::MINIMUM_BALANCE) {
            $this->balance -= $amount;
            return true;
        }
        return false;
    }

    // Static method - can be called without an instance
    public static function getTotalAccounts() {
        return self::$totalAccounts;
    }
}

// Using the class
$account = new BankAccount('ACC001', 500);

// Accessing public property
echo $account->accountNumber; // ACC001

// Can't access private property directly
// echo $account->balance; // Error!

// Use getter method instead
echo $account->getBalance(); // 500

// Using methods to modify private data
$account->deposit(200);
echo $account->getBalance(); // 700

// Accessing constants
echo BankAccount::MINIMUM_BALANCE; // 100

// Calling static method
echo BankAccount::getTotalAccounts(); // 1
?>
```

## Methods: What Objects Can Do

Methods are functions that belong to an object. They define the object's behavior:

```php
<?php
class ShoppingCart {
    private $items = [];
    private $total = 0;

    // Regular method
    public function addItem($product, $price, $quantity = 1) {
        // $this refers to the current object
        $this->items[] = [
            'product' => $product,
            'price' => $price,
            'quantity' => $quantity
        ];

        $this->calculateTotal();
    }

    // Private method - internal use only
    private function calculateTotal() {
        $this->total = 0;
        foreach ($this->items as $item) {
            $this->total += $item['price'] * $item['quantity'];
        }
    }

    // Method with return value
    public function getTotal() {
        return $this->total;
    }

    // Method that returns $this for chaining
    public function removeItem($index) {
        if (isset($this->items[$index])) {
            unset($this->items[$index]);
            $this->items = array_values($this->items); // Reindex
            $this->calculateTotal();
        }
        return $this; // Enable method chaining
    }

    // Method that calls other methods
    public function clear() {
        $this->items = [];
        $this->calculateTotal();
        return $this;
    }

    // Method with type hints (PHP 7+)
    public function applyDiscount(float $percentage): float {
        if ($percentage < 0 || $percentage > 100) {
            throw new InvalidArgumentException('Discount must be between 0 and 100');
        }

        $discount = $this->total * ($percentage / 100);
        $this->total -= $discount;
        return $discount;
    }

    // Static method
    public static function createFromArray(array $items) {
        $cart = new self(); // self refers to the class
        foreach ($items as $item) {
            $cart->addItem($item['product'], $item['price'], $item['quantity'] ?? 1);
        }
        return $cart;
    }
}

// Using the cart
$cart = new ShoppingCart();
$cart->addItem('Laptop', 999.99, 1)
     ->addItem('Mouse', 29.99, 2)  // Method chaining
     ->addItem('Keyboard', 79.99, 1);

echo $cart->getTotal(); // 1139.96

$discount = $cart->applyDiscount(10);
echo "Discount: $discount\n"; // Discount: 113.996
echo "New total: " . $cart->getTotal(); // New total: 1025.964

// Using static method
$items = [
    ['product' => 'Book', 'price' => 19.99],
    ['product' => 'Pen', 'price' => 2.99, 'quantity' => 5]
];
$cart2 = ShoppingCart::createFromArray($items);
?>
```

## The Magic Methods

PHP has special methods that start with double underscores. These are called "magic methods" because PHP calls them automatically in certain situations:

```php
<?php
class MagicClass {
    private $data = [];

    // __construct - Called when object is created
    public function __construct($name) {
        echo "__construct called with $name\n";
    }

    // __destruct - Called when object is destroyed
    public function __destruct() {
        echo "__destruct called\n";
    }

    // __get - Called when accessing inaccessible property
    public function __get($name) {
        echo "__get called for $name\n";
        return $this->data[$name] ?? null;
    }

    // __set - Called when setting inaccessible property
    public function __set($name, $value) {
        echo "__set called for $name = $value\n";
        $this->data[$name] = $value;
    }

    // __isset - Called when using isset() on inaccessible property
    public function __isset($name) {
        echo "__isset called for $name\n";
        return isset($this->data[$name]);
    }

    // __unset - Called when using unset() on inaccessible property
    public function __unset($name) {
        echo "__unset called for $name\n";
        unset($this->data[$name]);
    }

    // __call - Called when calling inaccessible method
    public function __call($name, $arguments) {
        echo "__call called for $name with arguments: " . implode(', ', $arguments) . "\n";
    }

    // __callStatic - Called when calling inaccessible static method
    public static function __callStatic($name, $arguments) {
        echo "__callStatic called for $name\n";
    }

    // __toString - Called when object is treated as string
    public function __toString() {
        return "MagicClass with data: " . json_encode($this->data);
    }

    // __invoke - Called when object is called as function
    public function __invoke($param) {
        echo "__invoke called with $param\n";
    }

    // __clone - Called when object is cloned
    public function __clone() {
        echo "__clone called\n";
        // Deep copy if needed
        $this->data = array_map(function($item) {
            return is_object($item) ? clone $item : $item;
        }, $this->data);
    }

    // __sleep - Called before serialization
    public function __sleep() {
        echo "__sleep called\n";
        return ['data']; // Properties to serialize
    }

    // __wakeup - Called after unserialization
    public function __wakeup() {
        echo "__wakeup called\n";
        // Reinitialize resources
    }

    // __serialize - Alternative to __sleep (PHP 7.4+)
    public function __serialize(): array {
        return ['data' => $this->data];
    }

    // __unserialize - Alternative to __wakeup (PHP 7.4+)
    public function __unserialize(array $data): void {
        $this->data = $data['data'];
    }

    // __debugInfo - Called by var_dump()
    public function __debugInfo() {
        return [
            'data' => $this->data,
            'info' => 'Debug information'
        ];
    }
}

// Testing magic methods
$obj = new MagicClass('test'); // __construct called

$obj->property = 'value'; // __set called
echo $obj->property; // __get called

isset($obj->property); // __isset called
unset($obj->property); // __unset called

$obj->someMethod('arg'); // __call called
MagicClass::staticMethod(); // __callStatic called

echo $obj; // __toString called
$obj('parameter'); // __invoke called

$clone = clone $obj; // __clone called

$serialized = serialize($obj); // __sleep/__serialize called
$unserialized = unserialize($serialized); // __wakeup/__unserialize called

var_dump($obj); // __debugInfo called
// Object is destroyed at end of script - __destruct called
?>
```

## Encapsulation: Hiding the Details

Encapsulation is about bundling data and methods together while hiding internal details. It's like a car—you don't need to know how the engine works to drive it:

```php
<?php
class EmailService {
    private $server;
    private $port;
    private $username;
    private $password;
    private $connection = null;

    public function __construct($server, $port, $username, $password) {
        $this->server = $server;
        $this->port = $port;
        $this->username = $username;
        $this->password = $password;
    }

    // Public interface - what users of this class need to know
    public function send($to, $subject, $message) {
        $this->connect();
        $this->authenticate();
        $result = $this->sendMessage($to, $subject, $message);
        $this->disconnect();

        return $result;
    }

    // Private implementation - hidden details
    private function connect() {
        // Complex connection logic hidden from users
        echo "Connecting to {$this->server}:{$this->port}\n";
        $this->connection = true; // Simplified
    }

    private function authenticate() {
        // Authentication logic
        echo "Authenticating as {$this->username}\n";
    }

    private function sendMessage($to, $subject, $message) {
        // Actual sending logic
        echo "Sending email to $to: $subject\n";
        return true;
    }

    private function disconnect() {
        // Cleanup
        echo "Disconnecting\n";
        $this->connection = null;
    }
}

// Users don't need to know the internal steps
$mailer = new EmailService('smtp.gmail.com', 587, 'user@gmail.com', 'password');
$mailer->send('recipient@example.com', 'Hello', 'This is a test message');
// The complex process is hidden behind a simple interface
?>
```

## Inheritance: Building on What Exists

Inheritance allows you to create new classes based on existing ones. The child class inherits properties and methods from the parent:

```php
<?php
// Base class (parent/superclass)
class Animal {
    protected $name;
    protected $age;
    protected $species;

    public function __construct($name, $age) {
        $this->name = $name;
        $this->age = $age;
    }

    public function eat() {
        echo "{$this->name} is eating\n";
    }

    public function sleep() {
        echo "{$this->name} is sleeping\n";
    }

    public function getInfo() {
        return "{$this->name} is a {$this->age} year old {$this->species}";
    }
}

// Derived class (child/subclass)
class Dog extends Animal {
    private $breed;

    public function __construct($name, $age, $breed) {
        parent::__construct($name, $age); // Call parent constructor
        $this->breed = $breed;
        $this->species = 'dog'; // Set inherited property
    }

    // Add new method
    public function bark() {
        echo "{$this->name} says Woof!\n";
    }

    // Override parent method
    public function eat() {
        echo "{$this->name} is eating dog food\n";
    }

    // Extend parent method
    public function getInfo() {
        return parent::getInfo() . " ({$this->breed})";
    }
}

class Cat extends Animal {
    public function __construct($name, $age) {
        parent::__construct($name, $age);
        $this->species = 'cat';
    }

    public function meow() {
        echo "{$this->name} says Meow!\n";
    }

    public function eat() {
        echo "{$this->name} is eating cat food\n";
    }
}

// Using inheritance
$dog = new Dog('Buddy', 3, 'Golden Retriever');
$dog->eat();    // Buddy is eating dog food (overridden)
$dog->sleep();  // Buddy is sleeping (inherited)
$dog->bark();   // Buddy says Woof! (new method)
echo $dog->getInfo(); // Buddy is a 3 year old dog (Golden Retriever)

$cat = new Cat('Whiskers', 2);
$cat->eat();    // Whiskers is eating cat food
$cat->sleep();  // Whiskers is sleeping
$cat->meow();   // Whiskers says Meow!
?>
```

## Abstract Classes: Incomplete Blueprints

Abstract classes are partially implemented classes that cannot be instantiated. They're meant to be extended:

```php
<?php
abstract class Shape {
    protected $color;

    public function __construct($color) {
        $this->color = $color;
    }

    // Abstract methods must be implemented by child classes
    abstract public function getArea();
    abstract public function getPerimeter();

    // Concrete methods can be inherited
    public function getColor() {
        return $this->color;
    }

    public function setColor($color) {
        $this->color = $color;
    }

    // Template method pattern
    public function describe() {
        return sprintf(
            "This %s shape has an area of %.2f and a perimeter of %.2f",
            $this->color,
            $this->getArea(),
            $this->getPerimeter()
        );
    }
}

class Rectangle extends Shape {
    private $width;
    private $height;

    public function __construct($color, $width, $height) {
        parent::__construct($color);
        $this->width = $width;
        $this->height = $height;
    }

    public function getArea() {
        return $this->width * $this->height;
    }

    public function getPerimeter() {
        return 2 * ($this->width + $this->height);
    }
}

class Circle extends Shape {
    private $radius;

    public function __construct($color, $radius) {
        parent::__construct($color);
        $this->radius = $radius;
    }

    public function getArea() {
        return pi() * pow($this->radius, 2);
    }

    public function getPerimeter() {
        return 2 * pi() * $this->radius;
    }
}

// Can't instantiate abstract class
// $shape = new Shape('red'); // Error!

// Must instantiate concrete classes
$rectangle = new Rectangle('blue', 10, 5);
echo $rectangle->describe(); // This blue shape has an area of 50.00...

$circle = new Circle('red', 7);
echo $circle->describe(); // This red shape has an area of 153.94...
?>
```

## Interfaces: Contracts for Classes

Interfaces define what methods a class must implement without providing the implementation:

```php
<?php
// Interface definition
interface PaymentInterface {
    public function processPayment(float $amount): bool;
    public function refund(float $amount): bool;
    public function getTransactionHistory(): array;
}

interface NotificationInterface {
    public function sendNotification(string $message): bool;
}

// Classes can implement multiple interfaces
class PayPalPayment implements PaymentInterface, NotificationInterface {
    private $transactions = [];

    public function processPayment(float $amount): bool {
        echo "Processing $$amount via PayPal\n";
        $this->transactions[] = ['type' => 'payment', 'amount' => $amount, 'time' => time()];
        return true;
    }

    public function refund(float $amount): bool {
        echo "Refunding $$amount via PayPal\n";
        $this->transactions[] = ['type' => 'refund', 'amount' => $amount, 'time' => time()];
        return true;
    }

    public function getTransactionHistory(): array {
        return $this->transactions;
    }

    public function sendNotification(string $message): bool {
        echo "PayPal notification: $message\n";
        return true;
    }
}

class StripePayment implements PaymentInterface {
    private $transactions = [];

    public function processPayment(float $amount): bool {
        echo "Processing $$amount via Stripe\n";
        $this->transactions[] = ['amount' => $amount, 'timestamp' => date('Y-m-d H:i:s')];
        return true;
    }

    public function refund(float $amount): bool {
        echo "Refunding $$amount via Stripe\n";
        return true;
    }

    public function getTransactionHistory(): array {
        return $this->transactions;
    }
}

// Using interfaces for type hinting
function processOrder(PaymentInterface $payment, float $total) {
    if ($payment->processPayment($total)) {
        echo "Order processed successfully\n";
    } else {
        echo "Payment failed\n";
    }
}

// Both classes work with the same function
$paypal = new PayPalPayment();
$stripe = new StripePayment();

processOrder($paypal, 99.99);
processOrder($stripe, 149.99);
?>
```

## Polymorphism: Many Forms

Polymorphism allows objects of different types to be treated uniformly when they share a common interface:

```php
<?php
interface Vehicle {
    public function start();
    public function stop();
    public function fuel();
}

class Car implements Vehicle {
    public function start() {
        echo "Car: Turn key, engine starts\n";
    }

    public function stop() {
        echo "Car: Press brake, turn off engine\n";
    }

    public function fuel() {
        echo "Car: Fill with gasoline\n";
    }
}

class ElectricCar implements Vehicle {
    public function start() {
        echo "Electric Car: Press button, motors activate\n";
    }

    public function stop() {
        echo "Electric Car: Press brake, motors deactivate\n";
    }

    public function fuel() {
        echo "Electric Car: Plug in to charge\n";
    }
}

class Bicycle implements Vehicle {
    public function start() {
        echo "Bicycle: Start pedaling\n";
    }

    public function stop() {
        echo "Bicycle: Stop pedaling, apply brakes\n";
    }

    public function fuel() {
        echo "Bicycle: Eat a sandwich\n";
    }
}

// Polymorphism in action
class VehicleController {
    private $vehicles = [];

    public function addVehicle(Vehicle $vehicle) {
        $this->vehicles[] = $vehicle;
    }

    public function startAllVehicles() {
        foreach ($this->vehicles as $vehicle) {
            $vehicle->start(); // Same method, different behavior
        }
    }

    public function refuelAll() {
        foreach ($this->vehicles as $vehicle) {
            $vehicle->fuel(); // Same interface, different implementation
        }
    }
}

$controller = new VehicleController();
$controller->addVehicle(new Car());
$controller->addVehicle(new ElectricCar());
$controller->addVehicle(new Bicycle());

$controller->startAllVehicles();
// Output:
// Car: Turn key, engine starts
// Electric Car: Press button, motors activate
// Bicycle: Start pedaling

$controller->refuelAll();
// Output:
// Car: Fill with gasoline
// Electric Car: Plug in to charge
// Bicycle: Eat a sandwich
?>
```

## Composition vs Inheritance

Sometimes composition (has-a relationship) is better than inheritance (is-a relationship):

```php
<?php
// Composition example
class Engine {
    private $horsepower;

    public function __construct($horsepower) {
        $this->horsepower = $horsepower;
    }

    public function start() {
        echo "Engine with {$this->horsepower}hp starting\n";
    }

    public function stop() {
        echo "Engine stopping\n";
    }
}

class Transmission {
    private $type;

    public function __construct($type) {
        $this->type = $type;
    }

    public function shift($gear) {
        echo "Shifting {$this->type} transmission to gear $gear\n";
    }
}

class Car {
    private $engine;
    private $transmission;
    private $model;

    public function __construct($model, Engine $engine, Transmission $transmission) {
        $this->model = $model;
        $this->engine = $engine; // Composition: Car HAS an engine
        $this->transmission = $transmission; // Car HAS a transmission
    }

    public function start() {
        echo "Starting {$this->model}\n";
        $this->engine->start();
    }

    public function drive() {
        $this->transmission->shift(1);
        echo "{$this->model} is moving\n";
    }
}

// Using composition
$engine = new Engine(300);
$transmission = new Transmission('automatic');
$car = new Car('Toyota Camry', $engine, $transmission);

$car->start();
$car->drive();

// Benefits of composition:
// 1. More flexible - can change engine/transmission at runtime
// 2. Avoids deep inheritance hierarchies
// 3. Can compose from multiple sources
?>
```

## Real-World Example: User Management System

Let's put it all together with a practical example:

```php
<?php
interface UserInterface {
    public function authenticate($password): bool;
    public function updateProfile(array $data): bool;
    public function delete(): bool;
}

abstract class BaseUser implements UserInterface {
    protected $id;
    protected $username;
    protected $email;
    protected $passwordHash;
    protected $createdAt;
    protected $lastLogin;

    public function __construct($username, $email, $password) {
        $this->id = uniqid();
        $this->username = $username;
        $this->email = $email;
        $this->passwordHash = password_hash($password, PASSWORD_DEFAULT);
        $this->createdAt = new DateTime();
    }

    public function authenticate($password): bool {
        if (password_verify($password, $this->passwordHash)) {
            $this->lastLogin = new DateTime();
            $this->onSuccessfulLogin();
            return true;
        }
        return false;
    }

    public function updateProfile(array $data): bool {
        foreach ($data as $key => $value) {
            if (property_exists($this, $key) && $key !== 'id' && $key !== 'passwordHash') {
                $this->$key = $value;
            }
        }
        return true;
    }

    // Abstract method - child classes must implement
    abstract protected function onSuccessfulLogin();

    public function getId() {
        return $this->id;
    }

    public function getUsername() {
        return $this->username;
    }

    public function getEmail() {
        return $this->email;
    }
}

class AdminUser extends BaseUser {
    private $permissions = [];
    private $adminLevel;

    public function __construct($username, $email, $password, $adminLevel = 1) {
        parent::__construct($username, $email, $password);
        $this->adminLevel = $adminLevel;
        $this->setDefaultPermissions();
    }

    protected function onSuccessfulLogin() {
        $this->logAdminAccess();
    }

    private function setDefaultPermissions() {
        $this->permissions = [
            'user.view' => true,
            'user.edit' => true,
            'user.delete' => $this->adminLevel >= 2,
            'system.configure' => $this->adminLevel >= 3
        ];
    }

    public function hasPermission($permission) {
        return $this->permissions[$permission] ?? false;
    }

    public function grantPermission($permission) {
        $this->permissions[$permission] = true;
    }

    public function revokePermission($permission) {
        $this->permissions[$permission] = false;
    }

    private function logAdminAccess() {
        echo "Admin access logged for {$this->username}\n";
    }

    public function delete(): bool {
        echo "Cannot delete admin users through regular deletion\n";
        return false;
    }

    public function deleteUser(UserInterface $user): bool {
        if ($this->hasPermission('user.delete')) {
            return $user->delete();
        }
        echo "Permission denied\n";
        return false;
    }
}

class RegularUser extends BaseUser {
    private $subscription;
    private $preferences = [];

    public function __construct($username, $email, $password) {
        parent::__construct($username, $email, $password);
        $this->subscription = 'free';
    }

    protected function onSuccessfulLogin() {
        $this->loadPreferences();
    }

    private function loadPreferences() {
        // Load user preferences from storage
        $this->preferences = [
            'theme' => 'default',
            'notifications' => true
        ];
    }

    public function upgradeSubscription($plan) {
        $validPlans = ['free', 'basic', 'premium'];
        if (in_array($plan, $validPlans)) {
            $this->subscription = $plan;
            echo "Subscription upgraded to $plan\n";
            return true;
        }
        return false;
    }

    public function getPreference($key) {
        return $this->preferences[$key] ?? null;
    }

    public function setPreference($key, $value) {
        $this->preferences[$key] = $value;
    }

    public function delete(): bool {
        echo "Deleting user {$this->username}\n";
        // Cleanup code here
        return true;
    }
}

// Usage
$admin = new AdminUser('admin', 'admin@example.com', 'adminpass', 3);
$user = new RegularUser('john', 'john@example.com', 'userpass');

// Authentication
if ($admin->authenticate('adminpass')) {
    echo "Admin logged in\n";
}

if ($user->authenticate('userpass')) {
    echo "User logged in\n";
}

// Admin operations
if ($admin->hasPermission('user.delete')) {
    $admin->deleteUser($user);
}

// User operations
$user->upgradeSubscription('premium');
$user->setPreference('theme', 'dark');

// Polymorphism - treating different users uniformly
function displayUserInfo(UserInterface $user) {
    echo "User: " . $user->getUsername() . "\n";
    echo "Email: " . $user->getEmail() . "\n";
}

displayUserInfo($admin);
displayUserInfo($user);
?>
```

## Common OOP Pitfalls and Solutions

```php
<?php
// Pitfall 1: Forgetting $this
class WrongWay {
    private $value;

    public function setValue($value) {
        // Wrong - creates local variable
        $value = $value; // This does nothing!
    }
}

class RightWay {
    private $value;

    public function setValue($value) {
        // Right - sets object property
        $this->value = $value;
    }
}

// Pitfall 2: Wrong visibility
class TooOpen {
    public $password; // Bad! Should be private
    public $databaseConnection; // Bad! Internal detail
}

class ProperEncapsulation {
    private $password;
    private $databaseConnection;

    public function setPassword($password) {
        $this->password = password_hash($password, PASSWORD_DEFAULT);
    }
}

// Pitfall 3: God classes (doing too much)
class GodClass {
    // Does everything - bad!
    public function validateEmail() {}
    public function sendEmail() {}
    public function saveToDatabase() {}
    public function generatePDF() {}
    public function processPayment() {}
}

// Better - Single Responsibility
class EmailValidator {
    public function validate($email) {}
}

class EmailSender {
    public function send($to, $subject, $body) {}
}

class PDFGenerator {
    public function generate($data) {}
}

// Pitfall 4: Inheritance abuse
// Don't use inheritance just to share code
class Bird {
    public function fly() {}
}

class Penguin extends Bird {
    // Penguins can't fly! Violates Liskov Substitution Principle
    public function fly() {
        throw new Exception("Penguins can't fly!");
    }
}

// Better - use interfaces
interface Flyable {
    public function fly();
}

class Sparrow implements Flyable {
    public function fly() {}
}

class Penguin {
    // No fly method - penguins don't fly
    public function swim() {}
}
?>
```

## Exercises

### Exercise 1: Build a Library System
Create classes for:
- Books, DVDs, Magazines (inheritance)
- Members who can borrow items
- Librarians who can add/remove items
- Late fee calculation

### Exercise 2: Create a Game Character System
Design classes for:
- Base Character class
- Different character types (Warrior, Mage, Archer)
- Inventory system
- Skills and abilities

### Exercise 3: Implement a Banking System
Build classes for:
- Different account types (Checking, Savings)
- Transactions with history
- Interest calculation
- Account transfers

### Exercise 4: Design a Content Management System
Create classes for:
- Different content types (Article, Video, Gallery)
- Authors and Editors
- Comments and ratings
- Publishing workflow

### Exercise 5: Build an E-commerce Product System
Implement:
- Product categories and variations
- Shopping cart
- Discount strategies (percentage, fixed, BOGO)
- Order processing

## Summary

Object-Oriented Programming transforms how you think about code. Instead of a series of functions and variables, you have objects that model real-world concepts. We've covered:

- **Classes and objects** - blueprints and instances
- **Properties and methods** - what objects know and do
- **Encapsulation** - hiding internal details
- **Inheritance** - building on existing classes
- **Abstract classes and interfaces** - defining contracts
- **Polymorphism** - treating different objects uniformly
- **Composition** - building complex objects from simpler ones

OOP isn't just about syntax—it's about organizing code in a way that's maintainable, reusable, and understandable. It takes practice to think in objects, but once you do, you'll find your code becomes more organized and easier to manage.

In Chapter 12, we'll dive deeper into classes, exploring advanced property and method concepts that will take your OOP skills to the next level.

---

*Pro tip: The hardest part of OOP isn't the syntax—it's figuring out what should be a class, what should be a property, and what should be a method. Start by thinking about nouns (classes), adjectives (properties), and verbs (methods). If you find yourself writing a class called "DataManager" or "Helper," you're probably doing it wrong. Classes should represent specific concepts, not grab bags of functions.*