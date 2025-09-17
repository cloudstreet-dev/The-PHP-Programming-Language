# Chapter 13: Inheritance and Interfaces

Welcome to the world of inheritance and interfaces! If classes are the building blocks of object-oriented PHP, then inheritance is the construction crane that lets you build higher, and interfaces are the blueprints that ensure everything fits together properly. This chapter explores how PHP lets you create rich object hierarchies and enforce contracts between classes.

## Understanding Inheritance

Inheritance is one of the fundamental principles of object-oriented programming. It allows you to create new classes based on existing ones, inheriting their properties and methods while adding or modifying functionality. Think of it as genetic inheritance, but without the awkward family dinners.

### The Basics of Inheritance

When one class inherits from another, we call the original class the "parent" or "base" class, and the new class the "child" or "derived" class. The child class automatically gets all the public and protected properties and methods of the parent.

```php
<?php
class Vehicle {
    protected $speed = 0;
    protected $passengers = 0;

    public function accelerate($amount) {
        $this->speed += $amount;
        echo "Accelerating to {$this->speed} mph\n";
    }

    public function brake($amount) {
        $this->speed = max(0, $this->speed - $amount);
        echo "Slowing to {$this->speed} mph\n";
    }

    public function setPassengers($count) {
        $this->passengers = $count;
    }
}

class Car extends Vehicle {
    private $doors = 4;

    public function honk() {
        echo "Beep beep!\n";
    }

    public function openTrunk() {
        echo "Trunk opened\n";
    }
}

class Motorcycle extends Vehicle {
    private $hasHelmet = false;

    public function __construct() {
        $this->passengers = 2; // Max 2 passengers
    }

    public function wheelie() {
        if ($this->speed > 20) {
            echo "Doing a wheelie! (Don't try this at home)\n";
        } else {
            echo "Need more speed for a wheelie\n";
        }
    }

    public function putOnHelmet() {
        $this->hasHelmet = true;
        echo "Safety first!\n";
    }
}

// Using our inherited classes
$myCar = new Car();
$myCar->accelerate(30);  // Inherited method
$myCar->honk();          // Car-specific method
$myCar->brake(10);       // Inherited method

$myBike = new Motorcycle();
$myBike->putOnHelmet();
$myBike->accelerate(25);
$myBike->wheelie();
```

### Method Overriding

Child classes can override parent methods to provide their own implementation. This is where inheritance really shines - you can customize behavior while maintaining the same interface.

```php
<?php
class Animal {
    protected $name;
    protected $sound = "Some generic animal sound";

    public function __construct($name) {
        $this->name = $name;
    }

    public function makeSound() {
        echo "{$this->name} says: {$this->sound}\n";
    }

    public function sleep() {
        echo "{$this->name} is sleeping... Zzz\n";
    }

    public function eat($food) {
        echo "{$this->name} is eating {$food}\n";
    }
}

class Dog extends Animal {
    protected $sound = "Woof!";
    private $breed;

    public function __construct($name, $breed) {
        parent::__construct($name);  // Call parent constructor
        $this->breed = $breed;
    }

    // Override the parent method
    public function makeSound() {
        echo "{$this->name} the {$this->breed} barks: {$this->sound}\n";
    }

    // Add new method
    public function wagTail() {
        echo "{$this->name} is wagging their tail happily!\n";
    }
}

class Cat extends Animal {
    protected $sound = "Meow";
    private $isIndoorCat;

    public function __construct($name, $isIndoorCat = true) {
        parent::__construct($name);
        $this->isIndoorCat = $isIndoorCat;
    }

    // Override with different behavior
    public function makeSound() {
        $mood = rand(0, 2);
        switch($mood) {
            case 0:
                echo "{$this->name} purrs contentedly\n";
                break;
            case 1:
                echo "{$this->name} meows: {$this->sound}\n";
                break;
            case 2:
                echo "{$this->name} ignores you completely\n";
                break;
        }
    }

    // Override sleep with cat-specific behavior
    public function sleep() {
        echo "{$this->name} finds a sunny spot and curls up for a 16-hour nap\n";
    }
}

$buddy = new Dog("Buddy", "Golden Retriever");
$buddy->makeSound();  // Uses overridden method
$buddy->wagTail();    // Dog-specific method
$buddy->eat("kibble"); // Inherited method
$buddy->sleep();       // Inherited method

$whiskers = new Cat("Whiskers");
$whiskers->makeSound(); // Cat's random implementation
$whiskers->sleep();     // Overridden sleep method
```

### The parent:: Keyword

When you override a method, you might still want to use the parent's implementation as part of your new version. The `parent::` keyword lets you call the parent class's version of a method.

```php
<?php
class Product {
    protected $name;
    protected $price;
    protected $tax_rate = 0.08;

    public function __construct($name, $price) {
        $this->name = $name;
        $this->price = $price;
    }

    public function calculateTotal() {
        $tax = $this->price * $this->tax_rate;
        return $this->price + $tax;
    }

    public function getDescription() {
        return "{$this->name}: $" . number_format($this->price, 2);
    }
}

class DiscountedProduct extends Product {
    private $discount_percentage;

    public function __construct($name, $price, $discount_percentage) {
        parent::__construct($name, $price);
        $this->discount_percentage = $discount_percentage;
    }

    public function calculateTotal() {
        // Apply discount first
        $discounted_price = $this->price * (1 - $this->discount_percentage / 100);

        // Then calculate tax on the discounted price
        $tax = $discounted_price * $this->tax_rate;
        return $discounted_price + $tax;
    }

    public function getDescription() {
        $parent_description = parent::getDescription();
        return $parent_description . " ({$this->discount_percentage}% off!)";
    }
}

class BundleProduct extends Product {
    private $items = [];

    public function __construct($name) {
        $this->name = $name;
        $this->price = 0;
    }

    public function addItem($item_name, $item_price) {
        $this->items[] = ['name' => $item_name, 'price' => $item_price];
        $this->price += $item_price;
    }

    public function getDescription() {
        $description = "Bundle: {$this->name}\n";
        foreach ($this->items as $item) {
            $description .= "  - {$item['name']}: $" . number_format($item['price'], 2) . "\n";
        }
        $description .= "Total: " . parent::getDescription();
        return $description;
    }
}

$laptop = new Product("Laptop", 999.99);
echo $laptop->getDescription() . "\n";
echo "Total with tax: $" . number_format($laptop->calculateTotal(), 2) . "\n\n";

$discounted_laptop = new DiscountedProduct("Gaming Laptop", 1499.99, 15);
echo $discounted_laptop->getDescription() . "\n";
echo "Total with tax: $" . number_format($discounted_laptop->calculateTotal(), 2) . "\n\n";

$office_bundle = new BundleProduct("Home Office Setup");
$office_bundle->addItem("Desk", 299.99);
$office_bundle->addItem("Chair", 199.99);
$office_bundle->addItem("Lamp", 49.99);
echo $office_bundle->getDescription() . "\n";
echo "Total with tax: $" . number_format($office_bundle->calculateTotal(), 2) . "\n";
```

### Protected vs Private Visibility

Understanding visibility is crucial when working with inheritance. Protected members are accessible to child classes, while private members are not.

```php
<?php
class BankAccount {
    private $pin = "1234";           // Only accessible in this class
    protected $balance = 0;          // Accessible in child classes
    public $account_number;          // Accessible everywhere

    public function __construct($account_number, $initial_balance = 0) {
        $this->account_number = $account_number;
        $this->balance = $initial_balance;
    }

    protected function logTransaction($type, $amount) {
        echo "[LOG] {$type}: $" . number_format($amount, 2) . " on account {$this->account_number}\n";
    }

    private function validatePin($pin) {
        return $pin === $this->pin;
    }

    public function deposit($amount) {
        if ($amount > 0) {
            $this->balance += $amount;
            $this->logTransaction("Deposit", $amount);
            return true;
        }
        return false;
    }

    public function getBalance() {
        return $this->balance;
    }
}

class SavingsAccount extends BankAccount {
    private $interest_rate = 0.02;
    private $minimum_balance = 100;

    public function __construct($account_number, $initial_balance = 0) {
        parent::__construct($account_number, $initial_balance);

        // We can access protected $balance
        if ($this->balance < $this->minimum_balance) {
            echo "Warning: Minimum balance is $" . $this->minimum_balance . "\n";
        }

        // We CANNOT access private $pin
        // echo $this->pin;  // This would cause an error!
    }

    public function addInterest() {
        $interest = $this->balance * $this->interest_rate;
        $this->balance += $interest;

        // We can use protected method
        $this->logTransaction("Interest", $interest);

        // We CANNOT use private method
        // $this->validatePin("1234");  // This would cause an error!
    }

    public function withdraw($amount) {
        if ($this->balance - $amount >= $this->minimum_balance) {
            $this->balance -= $amount;
            $this->logTransaction("Withdrawal", $amount);
            return true;
        }
        echo "Cannot withdraw: would go below minimum balance\n";
        return false;
    }
}

class CheckingAccount extends BankAccount {
    private $overdraft_limit = 500;

    public function withdraw($amount) {
        if ($this->balance - $amount >= -$this->overdraft_limit) {
            $this->balance -= $amount;
            $this->logTransaction("Withdrawal", $amount);

            if ($this->balance < 0) {
                echo "Warning: Account overdrawn by $" . abs($this->balance) . "\n";
            }
            return true;
        }
        echo "Cannot withdraw: would exceed overdraft limit\n";
        return false;
    }

    public function writeCheck($amount, $recipient) {
        echo "Writing check to {$recipient} for $" . number_format($amount, 2) . "\n";
        return $this->withdraw($amount);
    }
}

$savings = new SavingsAccount("SAV-001", 50);
$savings->deposit(100);
$savings->addInterest();
echo "Savings balance: $" . number_format($savings->getBalance(), 2) . "\n\n";

$checking = new CheckingAccount("CHK-001", 200);
$checking->writeCheck(250, "Electric Company");
echo "Checking balance: $" . number_format($checking->getBalance(), 2) . "\n";
```

## Working with Interfaces

Interfaces define contracts that classes must follow. They specify what methods a class must implement, but not how those methods should work. Think of an interface as a promise: "If you implement me, you promise to have these methods."

### Defining and Implementing Interfaces

An interface contains method signatures (declarations) but no implementation. Classes that implement an interface must provide implementations for all the interface's methods.

```php
<?php
interface Payable {
    public function calculatePay();
    public function getPaymentSchedule();
}

interface Trackable {
    public function getStatus();
    public function updateStatus($status);
    public function getHistory();
}

class Employee implements Payable {
    private $name;
    private $hourly_rate;
    private $hours_worked;

    public function __construct($name, $hourly_rate) {
        $this->name = $name;
        $this->hourly_rate = $hourly_rate;
        $this->hours_worked = 0;
    }

    public function work($hours) {
        $this->hours_worked += $hours;
    }

    // Implementing Payable interface
    public function calculatePay() {
        $pay = $this->hours_worked * $this->hourly_rate;
        $this->hours_worked = 0; // Reset after payment
        return $pay;
    }

    public function getPaymentSchedule() {
        return "Bi-weekly";
    }
}

class Contractor implements Payable {
    private $name;
    private $project_fee;
    private $project_complete;

    public function __construct($name, $project_fee) {
        $this->name = $name;
        $this->project_fee = $project_fee;
        $this->project_complete = false;
    }

    public function completeProject() {
        $this->project_complete = true;
    }

    // Implementing Payable interface differently
    public function calculatePay() {
        if ($this->project_complete) {
            $this->project_complete = false;
            return $this->project_fee;
        }
        return 0;
    }

    public function getPaymentSchedule() {
        return "On project completion";
    }
}

class Freelancer implements Payable, Trackable {
    private $name;
    private $invoices = [];
    private $status = "Available";
    private $history = [];

    public function __construct($name) {
        $this->name = $name;
        $this->history[] = date('Y-m-d H:i:s') . " - Freelancer registered";
    }

    public function submitInvoice($amount, $description) {
        $this->invoices[] = [
            'amount' => $amount,
            'description' => $description,
            'paid' => false,
            'date' => date('Y-m-d')
        ];
    }

    // Implementing Payable interface
    public function calculatePay() {
        $total = 0;
        foreach ($this->invoices as &$invoice) {
            if (!$invoice['paid']) {
                $total += $invoice['amount'];
                $invoice['paid'] = true;
            }
        }
        return $total;
    }

    public function getPaymentSchedule() {
        return "Net 30 days from invoice";
    }

    // Implementing Trackable interface
    public function getStatus() {
        return $this->status;
    }

    public function updateStatus($status) {
        $this->status = $status;
        $this->history[] = date('Y-m-d H:i:s') . " - Status changed to: {$status}";
    }

    public function getHistory() {
        return $this->history;
    }
}

// Function that works with any Payable object
function processPayroll(Payable $worker) {
    $payment = $worker->calculatePay();
    $schedule = $worker->getPaymentSchedule();

    echo "Processing payment: $" . number_format($payment, 2) . "\n";
    echo "Payment schedule: {$schedule}\n\n";
}

$employee = new Employee("Alice", 25);
$employee->work(80);
processPayroll($employee);

$contractor = new Contractor("Bob", 5000);
$contractor->completeProject();
processPayroll($contractor);

$freelancer = new Freelancer("Charlie");
$freelancer->submitInvoice(1500, "Website design");
$freelancer->submitInvoice(500, "Logo creation");
$freelancer->updateStatus("Working on project");
processPayroll($freelancer);
```

### Interface Inheritance

Interfaces can extend other interfaces, allowing you to build more specific contracts on top of general ones.

```php
<?php
interface Vehicle {
    public function start();
    public function stop();
    public function getSpeed();
}

interface LandVehicle extends Vehicle {
    public function drive($distance);
    public function turn($direction);
}

interface WaterVehicle extends Vehicle {
    public function sail($distance);
    public function anchor();
}

interface AmphibiousVehicle extends LandVehicle, WaterVehicle {
    public function switchMode($mode);
}

class Car implements LandVehicle {
    private $speed = 0;
    private $engine_on = false;
    private $total_distance = 0;

    public function start() {
        $this->engine_on = true;
        echo "Car engine started. Vroom!\n";
    }

    public function stop() {
        $this->engine_on = false;
        $this->speed = 0;
        echo "Car stopped.\n";
    }

    public function getSpeed() {
        return $this->speed;
    }

    public function drive($distance) {
        if ($this->engine_on) {
            $this->total_distance += $distance;
            $this->speed = 60; // Cruising speed
            echo "Driving {$distance} miles. Total distance: {$this->total_distance} miles\n";
        } else {
            echo "Need to start the engine first!\n";
        }
    }

    public function turn($direction) {
        echo "Turning {$direction}\n";
    }
}

class Boat implements WaterVehicle {
    private $speed = 0;
    private $engine_on = false;
    private $anchored = true;

    public function start() {
        $this->engine_on = true;
        echo "Boat engine started. Ready to sail!\n";
    }

    public function stop() {
        $this->engine_on = false;
        $this->speed = 0;
        echo "Boat engine stopped.\n";
    }

    public function getSpeed() {
        return $this->speed;
    }

    public function sail($distance) {
        if ($this->engine_on && !$this->anchored) {
            $this->speed = 25; // Knots
            echo "Sailing {$distance} nautical miles at {$this->speed} knots\n";
        } elseif ($this->anchored) {
            echo "Raise the anchor first!\n";
        } else {
            echo "Start the engine first!\n";
        }
    }

    public function anchor() {
        $this->anchored = !$this->anchored;
        $status = $this->anchored ? "dropped" : "raised";
        echo "Anchor {$status}.\n";
    }
}

class Hovercraft implements AmphibiousVehicle {
    private $speed = 0;
    private $engine_on = false;
    private $mode = "land";
    private $air_cushion = false;

    public function start() {
        $this->engine_on = true;
        $this->air_cushion = true;
        echo "Hovercraft started. Air cushion inflated!\n";
    }

    public function stop() {
        $this->engine_on = false;
        $this->air_cushion = false;
        $this->speed = 0;
        echo "Hovercraft stopped. Air cushion deflated.\n";
    }

    public function getSpeed() {
        return $this->speed;
    }

    public function drive($distance) {
        if ($this->mode !== "land") {
            echo "Switching to land mode first...\n";
            $this->switchMode("land");
        }
        $this->speed = 45;
        echo "Hovering over land for {$distance} miles\n";
    }

    public function turn($direction) {
        echo "Turning {$direction} using vectored thrust\n";
    }

    public function sail($distance) {
        if ($this->mode !== "water") {
            echo "Switching to water mode first...\n";
            $this->switchMode("water");
        }
        $this->speed = 35;
        echo "Hovering over water for {$distance} nautical miles\n";
    }

    public function anchor() {
        echo "Hovercrafts don't need anchors - we can hover in place!\n";
    }

    public function switchMode($mode) {
        $this->mode = $mode;
        echo "Switched to {$mode} mode\n";
    }
}

// Testing our vehicles
$car = new Car();
$car->start();
$car->drive(100);
$car->turn("left");
$car->stop();

echo "\n";

$boat = new Boat();
$boat->start();
$boat->anchor(); // Raise anchor
$boat->sail(50);
$boat->anchor(); // Drop anchor
$boat->stop();

echo "\n";

$hovercraft = new Hovercraft();
$hovercraft->start();
$hovercraft->drive(30);
$hovercraft->sail(20);
$hovercraft->stop();
```

### Type Declarations with Interfaces

Interfaces are incredibly useful for type hinting. You can require that a parameter implements a specific interface, ensuring it has the methods you need.

```php
<?php
interface Logger {
    public function log($message, $level = 'info');
    public function error($message);
    public function warning($message);
    public function info($message);
}

interface Formatter {
    public function format($data);
}

class FileLogger implements Logger {
    private $filename;

    public function __construct($filename) {
        $this->filename = $filename;
    }

    public function log($message, $level = 'info') {
        $timestamp = date('Y-m-d H:i:s');
        $formatted = "[{$timestamp}] [{$level}] {$message}\n";
        file_put_contents($this->filename, $formatted, FILE_APPEND);
    }

    public function error($message) {
        $this->log($message, 'ERROR');
    }

    public function warning($message) {
        $this->log($message, 'WARNING');
    }

    public function info($message) {
        $this->log($message, 'INFO');
    }
}

class ConsoleLogger implements Logger {
    private $colors = [
        'ERROR' => "\033[31m",   // Red
        'WARNING' => "\033[33m", // Yellow
        'INFO' => "\033[32m",    // Green
        'reset' => "\033[0m"
    ];

    public function log($message, $level = 'info') {
        $timestamp = date('H:i:s');
        $color = $this->colors[strtoupper($level)] ?? '';
        $reset = $this->colors['reset'];

        echo "{$color}[{$timestamp}] [{$level}] {$message}{$reset}\n";
    }

    public function error($message) {
        $this->log($message, 'ERROR');
    }

    public function warning($message) {
        $this->log($message, 'WARNING');
    }

    public function info($message) {
        $this->log($message, 'INFO');
    }
}

class JsonFormatter implements Formatter {
    public function format($data) {
        return json_encode($data, JSON_PRETTY_PRINT);
    }
}

class XmlFormatter implements Formatter {
    public function format($data) {
        $xml = new SimpleXMLElement('<root/>');
        $this->arrayToXml($data, $xml);
        return $xml->asXML();
    }

    private function arrayToXml($data, &$xml) {
        foreach($data as $key => $value) {
            if(is_array($value)) {
                $subnode = $xml->addChild($key);
                $this->arrayToXml($value, $subnode);
            } else {
                $xml->addChild($key, htmlspecialchars($value));
            }
        }
    }
}

// Application class that uses interfaces
class DataProcessor {
    private Logger $logger;
    private Formatter $formatter;

    public function __construct(Logger $logger, Formatter $formatter) {
        $this->logger = $logger;
        $this->formatter = $formatter;
    }

    public function process(array $data) {
        $this->logger->info("Starting data processing");

        try {
            // Validate data
            if (empty($data)) {
                throw new Exception("Empty data set");
            }

            // Format the data
            $formatted = $this->formatter->format($data);
            $this->logger->info("Data formatted successfully");

            // Process (simplified)
            $this->logger->info("Processing " . count($data) . " items");

            return $formatted;

        } catch (Exception $e) {
            $this->logger->error("Processing failed: " . $e->getMessage());
            return null;
        }
    }

    public function setLogger(Logger $logger) {
        $this->logger = $logger;
        $this->logger->info("Logger changed");
    }

    public function setFormatter(Formatter $formatter) {
        $this->formatter = $formatter;
        $this->logger->info("Formatter changed to " . get_class($formatter));
    }
}

// Using our interfaces
$fileLogger = new FileLogger('app.log');
$consoleLogger = new ConsoleLogger();
$jsonFormatter = new JsonFormatter();
$xmlFormatter = new XmlFormatter();

$processor = new DataProcessor($consoleLogger, $jsonFormatter);

$data = [
    'users' => [
        ['name' => 'Alice', 'age' => 30],
        ['name' => 'Bob', 'age' => 25]
    ],
    'timestamp' => time()
];

echo "Processing with JSON formatter:\n";
$result = $processor->process($data);
echo $result . "\n\n";

echo "Switching to XML formatter:\n";
$processor->setFormatter($xmlFormatter);
$result = $processor->process($data);
echo $result . "\n";
```

## Abstract Classes

Abstract classes sit between regular classes and interfaces. They can contain both abstract methods (like interfaces) and concrete implementations (like regular classes). You can't instantiate an abstract class directly - it must be extended.

### Creating Abstract Classes

```php
<?php
abstract class Shape {
    protected $color;
    protected $filled;

    public function __construct($color = 'black', $filled = false) {
        $this->color = $color;
        $this->filled = $filled;
    }

    // Abstract methods - must be implemented by child classes
    abstract public function calculateArea();
    abstract public function calculatePerimeter();

    // Concrete methods - inherited by child classes
    public function getColor() {
        return $this->color;
    }

    public function setColor($color) {
        $this->color = $color;
    }

    public function isFilled() {
        return $this->filled;
    }

    public function fill() {
        $this->filled = true;
    }

    public function getDescription() {
        $fillText = $this->filled ? 'filled' : 'outlined';
        return "A {$fillText} {$this->color} " . $this->getShapeName();
    }

    // Protected method for child classes to override
    protected function getShapeName() {
        return 'shape';
    }
}

class Rectangle extends Shape {
    private $width;
    private $height;

    public function __construct($width, $height, $color = 'black', $filled = false) {
        parent::__construct($color, $filled);
        $this->width = $width;
        $this->height = $height;
    }

    public function calculateArea() {
        return $this->width * $this->height;
    }

    public function calculatePerimeter() {
        return 2 * ($this->width + $this->height);
    }

    protected function getShapeName() {
        return 'rectangle';
    }

    public function getWidth() {
        return $this->width;
    }

    public function getHeight() {
        return $this->height;
    }
}

class Circle extends Shape {
    private $radius;

    public function __construct($radius, $color = 'black', $filled = false) {
        parent::__construct($color, $filled);
        $this->radius = $radius;
    }

    public function calculateArea() {
        return pi() * pow($this->radius, 2);
    }

    public function calculatePerimeter() {
        return 2 * pi() * $this->radius;
    }

    protected function getShapeName() {
        return 'circle';
    }

    public function getRadius() {
        return $this->radius;
    }
}

class Triangle extends Shape {
    private $side1;
    private $side2;
    private $side3;

    public function __construct($side1, $side2, $side3, $color = 'black', $filled = false) {
        parent::__construct($color, $filled);

        // Validate triangle inequality
        if ($side1 + $side2 <= $side3 ||
            $side1 + $side3 <= $side2 ||
            $side2 + $side3 <= $side1) {
            throw new Exception("Invalid triangle sides");
        }

        $this->side1 = $side1;
        $this->side2 = $side2;
        $this->side3 = $side3;
    }

    public function calculateArea() {
        // Using Heron's formula
        $s = ($this->side1 + $this->side2 + $this->side3) / 2;
        return sqrt($s * ($s - $this->side1) * ($s - $this->side2) * ($s - $this->side3));
    }

    public function calculatePerimeter() {
        return $this->side1 + $this->side2 + $this->side3;
    }

    protected function getShapeName() {
        return 'triangle';
    }
}

// Using our abstract class hierarchy
function printShapeInfo(Shape $shape) {
    echo $shape->getDescription() . "\n";
    echo "Area: " . number_format($shape->calculateArea(), 2) . " square units\n";
    echo "Perimeter: " . number_format($shape->calculatePerimeter(), 2) . " units\n\n";
}

$rectangle = new Rectangle(10, 5, 'blue', true);
printShapeInfo($rectangle);

$circle = new Circle(7, 'red', false);
printShapeInfo($circle);

$triangle = new Triangle(3, 4, 5, 'green', true);
printShapeInfo($triangle);

// This would cause an error - can't instantiate abstract class
// $shape = new Shape('yellow', true);
```

### Abstract Classes with Interfaces

You can combine abstract classes with interfaces for maximum flexibility. The abstract class provides common functionality while interfaces ensure specific contracts.

```php
<?php
interface Renderable {
    public function render();
}

interface Cacheable {
    public function getCacheKey();
    public function getCacheDuration();
}

abstract class Widget implements Renderable {
    protected $id;
    protected $title;
    protected $data = [];

    public function __construct($id, $title) {
        $this->id = $id;
        $this->title = $title;
    }

    // Abstract method that child classes must implement
    abstract protected function getContent();

    // Concrete implementation of Renderable interface
    public function render() {
        $content = $this->getContent();
        return $this->wrapInContainer($content);
    }

    // Protected helper method
    protected function wrapInContainer($content) {
        return "<div class='widget' id='{$this->id}'>
                    <h3>{$this->title}</h3>
                    <div class='widget-content'>
                        {$content}
                    </div>
                </div>";
    }

    public function setData($data) {
        $this->data = $data;
    }

    public function getId() {
        return $this->id;
    }
}

class NewsWidget extends Widget implements Cacheable {
    private $feed_url;

    public function __construct($id, $title, $feed_url) {
        parent::__construct($id, $title);
        $this->feed_url = $feed_url;
    }

    protected function getContent() {
        // Simulating news feed
        $news = $this->data ?: [
            "Breaking: PHP continues to be awesome",
            "Tutorial: Building widgets with abstract classes",
            "Update: New features in PHP 8.3"
        ];

        $html = "<ul class='news-list'>";
        foreach ($news as $item) {
            $html .= "<li>{$item}</li>";
        }
        $html .= "</ul>";

        return $html;
    }

    // Implementing Cacheable interface
    public function getCacheKey() {
        return 'news_widget_' . md5($this->feed_url);
    }

    public function getCacheDuration() {
        return 300; // 5 minutes
    }
}

class WeatherWidget extends Widget implements Cacheable {
    private $location;

    public function __construct($id, $title, $location) {
        parent::__construct($id, $title);
        $this->location = $location;
    }

    protected function getContent() {
        // Simulating weather data
        $temp = rand(60, 90);
        $conditions = ['Sunny', 'Partly Cloudy', 'Cloudy', 'Rainy'];
        $condition = $conditions[array_rand($conditions)];

        return "<div class='weather'>
                    <div class='location'>{$this->location}</div>
                    <div class='temp'>{$temp}°F</div>
                    <div class='condition'>{$condition}</div>
                </div>";
    }

    public function getCacheKey() {
        return 'weather_widget_' . str_replace(' ', '_', $this->location);
    }

    public function getCacheDuration() {
        return 1800; // 30 minutes
    }
}

class CounterWidget extends Widget {
    private $count = 0;

    protected function getContent() {
        $this->count++;
        return "<div class='counter'>
                    <span class='count'>{$this->count}</span>
                    <button>Increment</button>
                </div>";
    }
}

// Widget manager that handles rendering and caching
class WidgetManager {
    private $cache = [];

    public function renderWidget(Widget $widget) {
        // Check if widget is cacheable
        if ($widget instanceof Cacheable) {
            $cacheKey = $widget->getCacheKey();

            // Check cache
            if (isset($this->cache[$cacheKey])) {
                $cached = $this->cache[$cacheKey];
                if (time() - $cached['time'] < $widget->getCacheDuration()) {
                    echo "<!-- From cache -->\n";
                    return $cached['content'];
                }
            }

            // Generate and cache
            $content = $widget->render();
            $this->cache[$cacheKey] = [
                'content' => $content,
                'time' => time()
            ];
            echo "<!-- Cached for {$widget->getCacheDuration()} seconds -->\n";
            return $content;
        }

        // Non-cacheable widget
        echo "<!-- Not cached -->\n";
        return $widget->render();
    }
}

// Using our widget system
$manager = new WidgetManager();

$newsWidget = new NewsWidget('news-1', 'Latest News', 'http://example.com/feed');
echo $manager->renderWidget($newsWidget) . "\n\n";

$weatherWidget = new WeatherWidget('weather-1', 'Weather', 'San Francisco');
echo $manager->renderWidget($weatherWidget) . "\n\n";

$counterWidget = new CounterWidget('counter-1', 'Page Views');
echo $manager->renderWidget($counterWidget) . "\n\n";

// Render news widget again - should come from cache
echo "Rendering news widget again:\n";
echo $manager->renderWidget($newsWidget) . "\n";
```

## Final Classes and Methods

The `final` keyword prevents inheritance. A final class can't be extended, and a final method can't be overridden.

```php
<?php
final class CryptographyService {
    private $key;

    public function __construct($key) {
        $this->key = $key;
    }

    public function encrypt($data) {
        // Simplified encryption (don't use in production!)
        return base64_encode($data . $this->key);
    }

    public function decrypt($encrypted) {
        // Simplified decryption
        $decoded = base64_decode($encrypted);
        return str_replace($this->key, '', $decoded);
    }
}

// This would cause an error - can't extend final class
// class MyCustomCrypto extends CryptographyService {}

class User {
    protected $id;
    protected $username;
    protected $role;

    public function __construct($id, $username, $role = 'user') {
        $this->id = $id;
        $this->username = $username;
        $this->role = $role;
    }

    // Final method - can't be overridden
    final public function getId() {
        return $this->id;
    }

    // Can be overridden
    public function getDisplayName() {
        return $this->username;
    }

    public function hasPermission($permission) {
        // Basic permission check
        $permissions = [
            'user' => ['read'],
            'admin' => ['read', 'write', 'delete']
        ];

        return in_array($permission, $permissions[$this->role] ?? []);
    }
}

class AdminUser extends User {
    private $department;

    public function __construct($id, $username, $department) {
        parent::__construct($id, $username, 'admin');
        $this->department = $department;
    }

    // This is allowed - overriding non-final method
    public function getDisplayName() {
        return "[Admin] " . $this->username . " ({$this->department})";
    }

    // This would cause an error - can't override final method
    // public function getId() {
    //     return "ADMIN-" . $this->id;
    // }
}

$user = new User(1, 'john_doe');
$admin = new AdminUser(2, 'jane_admin', 'IT');

echo "User: " . $user->getDisplayName() . " (ID: " . $user->getId() . ")\n";
echo "Admin: " . $admin->getDisplayName() . " (ID: " . $admin->getId() . ")\n";
```

## Practical Example: Building a Game System

Let's combine everything we've learned to build a simple game system with characters, items, and battles.

```php
<?php
// Interfaces defining contracts
interface Combatant {
    public function attack(Combatant $target);
    public function takeDamage($amount);
    public function isAlive();
    public function getHealth();
}

interface Equipped {
    public function equip(Item $item);
    public function unequip($slot);
    public function getEquipment();
}

interface Magical {
    public function castSpell($spell, Combatant $target = null);
    public function getMana();
    public function useMana($amount);
}

// Abstract base classes
abstract class Character implements Combatant, Equipped {
    protected $name;
    protected $health;
    protected $maxHealth;
    protected $level;
    protected $attack_power;
    protected $defense;
    protected $equipment = [
        'weapon' => null,
        'armor' => null,
        'accessory' => null
    ];

    public function __construct($name, $level = 1) {
        $this->name = $name;
        $this->level = $level;
        $this->initializeStats();
    }

    abstract protected function initializeStats();
    abstract protected function getClassName();

    public function attack(Combatant $target) {
        $damage = $this->calculateDamage();
        echo "{$this->name} attacks for {$damage} damage!\n";
        $target->takeDamage($damage);
    }

    protected function calculateDamage() {
        $base_damage = $this->attack_power;

        // Add weapon damage if equipped
        if ($this->equipment['weapon']) {
            $base_damage += $this->equipment['weapon']->getDamageBonus();
        }

        // Add some randomness
        return $base_damage + rand(-2, 2);
    }

    public function takeDamage($amount) {
        // Apply defense
        $reduced_damage = max(1, $amount - $this->defense);

        // Check for armor
        if ($this->equipment['armor']) {
            $reduced_damage -= $this->equipment['armor']->getDefenseBonus();
            $reduced_damage = max(1, $reduced_damage);
        }

        $this->health -= $reduced_damage;
        $this->health = max(0, $this->health);

        echo "{$this->name} takes {$reduced_damage} damage! (Health: {$this->health}/{$this->maxHealth})\n";

        if (!$this->isAlive()) {
            echo "{$this->name} has been defeated!\n";
        }
    }

    public function isAlive() {
        return $this->health > 0;
    }

    public function getHealth() {
        return $this->health;
    }

    public function equip(Item $item) {
        $slot = $item->getSlot();

        if (!isset($this->equipment[$slot])) {
            echo "Cannot equip {$item->getName()} - invalid slot\n";
            return;
        }

        // Unequip current item if any
        if ($this->equipment[$slot]) {
            echo "{$this->name} unequips {$this->equipment[$slot]->getName()}\n";
        }

        $this->equipment[$slot] = $item;
        echo "{$this->name} equips {$item->getName()}\n";
    }

    public function unequip($slot) {
        if ($this->equipment[$slot]) {
            echo "{$this->name} unequips {$this->equipment[$slot]->getName()}\n";
            $this->equipment[$slot] = null;
        }
    }

    public function getEquipment() {
        return $this->equipment;
    }

    public function levelUp() {
        $this->level++;
        $old_max = $this->maxHealth;
        $this->initializeStats();
        $health_gain = $this->maxHealth - $old_max;
        $this->health += $health_gain;

        echo "{$this->name} leveled up to level {$this->level}! Gained {$health_gain} HP!\n";
    }

    public function getInfo() {
        $class = $this->getClassName();
        return "{$this->name} - Level {$this->level} {$class} ({$this->health}/{$this->maxHealth} HP)";
    }
}

// Concrete character classes
class Warrior extends Character {
    protected function initializeStats() {
        $this->maxHealth = 100 + ($this->level * 20);
        $this->health = $this->maxHealth;
        $this->attack_power = 15 + ($this->level * 3);
        $this->defense = 5 + ($this->level * 2);
    }

    protected function getClassName() {
        return "Warrior";
    }

    public function rage() {
        echo "{$this->name} enters a rage! Attack power doubled for next attack!\n";
        $this->attack_power *= 2;
    }
}

class Rogue extends Character {
    private $stealth = false;

    protected function initializeStats() {
        $this->maxHealth = 70 + ($this->level * 15);
        $this->health = $this->maxHealth;
        $this->attack_power = 20 + ($this->level * 4);
        $this->defense = 3 + $this->level;
    }

    protected function getClassName() {
        return "Rogue";
    }

    public function stealth() {
        $this->stealth = true;
        echo "{$this->name} vanishes into the shadows!\n";
    }

    public function attack(Combatant $target) {
        if ($this->stealth) {
            echo "{$this->name} performs a sneak attack!\n";
            $original_power = $this->attack_power;
            $this->attack_power *= 3;
            parent::attack($target);
            $this->attack_power = $original_power;
            $this->stealth = false;
        } else {
            parent::attack($target);
        }
    }
}

class Mage extends Character implements Magical {
    private $mana;
    private $maxMana;
    private $spells = [
        'fireball' => ['damage' => 25, 'mana' => 10],
        'heal' => ['healing' => 30, 'mana' => 15],
        'lightning' => ['damage' => 40, 'mana' => 20]
    ];

    protected function initializeStats() {
        $this->maxHealth = 60 + ($this->level * 10);
        $this->health = $this->maxHealth;
        $this->attack_power = 8 + ($this->level * 2);
        $this->defense = 2 + $this->level;
        $this->maxMana = 50 + ($this->level * 10);
        $this->mana = $this->maxMana;
    }

    protected function getClassName() {
        return "Mage";
    }

    public function castSpell($spell, Combatant $target = null) {
        if (!isset($this->spells[$spell])) {
            echo "{$this->name} doesn't know the spell '{$spell}'!\n";
            return;
        }

        $spell_data = $this->spells[$spell];

        if ($this->mana < $spell_data['mana']) {
            echo "{$this->name} doesn't have enough mana!\n";
            return;
        }

        $this->useMana($spell_data['mana']);

        if (isset($spell_data['damage']) && $target) {
            echo "{$this->name} casts {$spell}!\n";
            $target->takeDamage($spell_data['damage']);
        } elseif (isset($spell_data['healing'])) {
            $this->health = min($this->maxHealth, $this->health + $spell_data['healing']);
            echo "{$this->name} casts {$spell} and heals for {$spell_data['healing']} HP!\n";
        }
    }

    public function getMana() {
        return $this->mana;
    }

    public function useMana($amount) {
        $this->mana = max(0, $this->mana - $amount);
    }
}

// Item system
abstract class Item {
    protected $name;
    protected $value;

    public function __construct($name, $value) {
        $this->name = $name;
        $this->value = $value;
    }

    abstract public function getSlot();

    public function getName() {
        return $this->name;
    }

    public function getValue() {
        return $this->value;
    }
}

class Weapon extends Item {
    private $damage_bonus;

    public function __construct($name, $value, $damage_bonus) {
        parent::__construct($name, $value);
        $this->damage_bonus = $damage_bonus;
    }

    public function getSlot() {
        return 'weapon';
    }

    public function getDamageBonus() {
        return $this->damage_bonus;
    }
}

class Armor extends Item {
    private $defense_bonus;

    public function __construct($name, $value, $defense_bonus) {
        parent::__construct($name, $value);
        $this->defense_bonus = $defense_bonus;
    }

    public function getSlot() {
        return 'armor';
    }

    public function getDefenseBonus() {
        return $this->defense_bonus;
    }
}

// Battle system
class Battle {
    private $participants = [];
    private $turn = 0;

    public function addParticipant(Combatant $participant) {
        $this->participants[] = $participant;
    }

    public function start() {
        echo "\n=== BATTLE START ===\n";

        while ($this->hasCombatantsOnBothSides()) {
            $this->turn++;
            echo "\n--- Turn {$this->turn} ---\n";

            foreach ($this->participants as $participant) {
                if (!$participant->isAlive()) {
                    continue;
                }

                // Find a random alive enemy
                $enemies = array_filter($this->participants, function($p) use ($participant) {
                    return $p !== $participant && $p->isAlive();
                });

                if (empty($enemies)) {
                    break;
                }

                $target = $enemies[array_rand($enemies)];

                // Use special abilities sometimes
                if ($participant instanceof Warrior && rand(0, 2) === 0) {
                    $participant->rage();
                }

                if ($participant instanceof Rogue && rand(0, 3) === 0) {
                    $participant->stealth();
                }

                if ($participant instanceof Mage && rand(0, 2) === 0) {
                    $spells = ['fireball', 'lightning'];
                    $participant->castSpell($spells[array_rand($spells)], $target);
                } else {
                    $participant->attack($target);
                }
            }
        }

        echo "\n=== BATTLE END ===\n";
        $this->announceWinner();
    }

    private function hasCombatantsOnBothSides() {
        $alive_count = 0;
        foreach ($this->participants as $participant) {
            if ($participant->isAlive()) {
                $alive_count++;
            }
        }
        return $alive_count > 1;
    }

    private function announceWinner() {
        foreach ($this->participants as $participant) {
            if ($participant->isAlive()) {
                echo "\n{$participant->getInfo()} is victorious!\n";

                // Level up the winner
                if ($participant instanceof Character) {
                    $participant->levelUp();
                }
            }
        }
    }
}

// Let's play!
echo "Creating characters...\n\n";

$warrior = new Warrior("Conan", 3);
$rogue = new Rogue("Shadow", 2);
$mage = new Mage("Merlin", 2);

// Create and equip items
$sword = new Weapon("Iron Sword", 100, 5);
$dagger = new Weapon("Poisoned Dagger", 150, 8);
$staff = new Weapon("Wizard Staff", 200, 3);

$chainmail = new Armor("Chainmail", 150, 3);
$leather = new Armor("Leather Armor", 80, 2);
$robe = new Armor("Mystic Robe", 120, 1);

echo "Equipping items...\n";
$warrior->equip($sword);
$warrior->equip($chainmail);

$rogue->equip($dagger);
$rogue->equip($leather);

$mage->equip($staff);
$mage->equip($robe);

// Show character info
echo "\n=== CHARACTER INFO ===\n";
echo $warrior->getInfo() . "\n";
echo $rogue->getInfo() . "\n";
echo $mage->getInfo() . " (Mana: {$mage->getMana()})\n";

// Start a battle
$battle = new Battle();
$battle->addParticipant($warrior);
$battle->addParticipant($rogue);
$battle->addParticipant($mage);
$battle->start();
```

## Best Practices and Design Principles

### SOLID Principles

The SOLID principles guide good object-oriented design:

1. **Single Responsibility**: A class should have one reason to change
2. **Open/Closed**: Open for extension, closed for modification
3. **Liskov Substitution**: Child classes should be substitutable for parent classes
4. **Interface Segregation**: Many specific interfaces are better than one general interface
5. **Dependency Inversion**: Depend on abstractions, not concretions

```php
<?php
// Good example following SOLID principles

// Single Responsibility - each class has one job
interface DataStorage {
    public function save($key, $data);
    public function load($key);
    public function delete($key);
}

interface DataValidator {
    public function validate($data);
}

interface DataFormatter {
    public function format($data);
}

// Interface Segregation - specific interfaces
class FileStorage implements DataStorage {
    private $directory;

    public function __construct($directory) {
        $this->directory = $directory;
    }

    public function save($key, $data) {
        $filename = $this->directory . '/' . $key . '.dat';
        file_put_contents($filename, serialize($data));
    }

    public function load($key) {
        $filename = $this->directory . '/' . $key . '.dat';
        if (file_exists($filename)) {
            return unserialize(file_get_contents($filename));
        }
        return null;
    }

    public function delete($key) {
        $filename = $this->directory . '/' . $key . '.dat';
        if (file_exists($filename)) {
            unlink($filename);
        }
    }
}

class EmailValidator implements DataValidator {
    public function validate($data) {
        return filter_var($data, FILTER_VALIDATE_EMAIL) !== false;
    }
}

class JsonFormatter implements DataFormatter {
    public function format($data) {
        return json_encode($data);
    }
}

// Dependency Inversion - depend on abstractions
class UserService {
    private DataStorage $storage;
    private DataValidator $validator;
    private DataFormatter $formatter;

    public function __construct(
        DataStorage $storage,
        DataValidator $validator,
        DataFormatter $formatter
    ) {
        $this->storage = $storage;
        $this->validator = $validator;
        $this->formatter = $formatter;
    }

    public function createUser($email, $name) {
        if (!$this->validator->validate($email)) {
            throw new Exception("Invalid email address");
        }

        $user = [
            'email' => $email,
            'name' => $name,
            'created_at' => time()
        ];

        $this->storage->save($email, $user);
        return $this->formatter->format($user);
    }

    public function getUser($email) {
        $user = $this->storage->load($email);
        if ($user) {
            return $this->formatter->format($user);
        }
        return null;
    }
}

// Open/Closed - can extend without modifying
class MemoryStorage implements DataStorage {
    private $data = [];

    public function save($key, $data) {
        $this->data[$key] = $data;
    }

    public function load($key) {
        return $this->data[$key] ?? null;
    }

    public function delete($key) {
        unset($this->data[$key]);
    }
}

// Usage - easy to swap implementations
$userService = new UserService(
    new FileStorage('/tmp'),
    new EmailValidator(),
    new JsonFormatter()
);

// Can easily swap to memory storage without changing UserService
$testService = new UserService(
    new MemoryStorage(),
    new EmailValidator(),
    new JsonFormatter()
);
```

## Exercises

1. **Vehicle Rental System**: Create a system with abstract Vehicle class, concrete classes (Car, Motorcycle, Truck), and interfaces for Rentable and Insurable.

2. **Media Player**: Build a media player with abstract Media class, concrete types (Video, Audio, Image), and interfaces for Playable and Streamable.

3. **Employee Management**: Design an employee hierarchy with abstract Employee, concrete types (Manager, Developer, Designer), and interfaces for Billable and Reviewable.

4. **E-commerce Products**: Create product classes with inheritance (PhysicalProduct, DigitalProduct, Subscription) and interfaces for Shippable and Downloadable.

5. **Zoo Animals**: Build a zoo system with abstract Animal, specific animals, and interfaces for Feedable, Trainable, and Performable.

## Summary

Inheritance and interfaces are the backbone of object-oriented PHP. Inheritance lets you build on existing code, creating specialized versions of general classes. Interfaces ensure consistency across different implementations. Abstract classes provide a middle ground, offering both concrete implementations and abstract contracts.

Key takeaways:
- Use inheritance to share code between related classes
- Override methods to customize behavior in child classes
- Use `parent::` to extend rather than replace parent functionality
- Protected members are accessible in child classes, private are not
- Interfaces define what a class must do, not how
- Abstract classes can't be instantiated but provide a template
- Final prevents further inheritance
- Follow SOLID principles for maintainable code

Next, we'll explore traits and namespaces, which provide even more ways to organize and reuse code in PHP. Traits let you share methods between unrelated classes, while namespaces help organize your code and avoid naming conflicts. Get ready to level up your PHP architecture skills!