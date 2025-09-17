# Chapter 15: Design Patterns in PHP

Design patterns are proven solutions to common programming problems. They're like recipes that experienced developers have refined over decades. This chapter explores the most important design patterns you'll use in PHP, showing you how to write more maintainable, flexible, and professional code.

## Understanding Design Patterns

Design patterns aren't code you copy and paste - they're templates for solving problems. They provide a common vocabulary for developers and help you avoid reinventing the wheel. Let's explore the three main categories: creational, structural, and behavioral patterns.

## Creational Patterns

Creational patterns deal with object creation, providing ways to create objects while hiding the creation logic.

### Singleton Pattern

The Singleton ensures a class has only one instance and provides global access to it. Perfect for database connections, configuration managers, or logging systems.

```php
<?php
class DatabaseConnection {
    private static ?DatabaseConnection $instance = null;
    private $connection;
    private string $host;
    private string $database;
    private string $username;
    private string $password;

    // Private constructor prevents direct instantiation
    private function __construct() {
        $this->host = 'localhost';
        $this->database = 'myapp';
        $this->username = 'root';
        $this->password = 'secret';
        $this->connect();
    }

    // Private clone prevents cloning
    private function __clone() {}

    // Private wakeup prevents unserializing
    public function __wakeup() {
        throw new Exception("Cannot unserialize singleton");
    }

    public static function getInstance(): DatabaseConnection {
        if (self::$instance === null) {
            self::$instance = new DatabaseConnection();
        }
        return self::$instance;
    }

    private function connect() {
        // Simulated connection
        $this->connection = "Connected to {$this->database}@{$this->host}";
        echo "Database connection established\n";
    }

    public function query(string $sql): array {
        echo "Executing: {$sql}\n";
        // Simulated query execution
        return ['result' => 'data'];
    }

    public function getConnection() {
        return $this->connection;
    }
}

// Usage
$db1 = DatabaseConnection::getInstance();
$db2 = DatabaseConnection::getInstance();

// Both variables reference the same instance
var_dump($db1 === $db2); // true

$db1->query("SELECT * FROM users");
$db2->query("SELECT * FROM products");

// Practical Singleton for configuration
class Config {
    private static ?Config $instance = null;
    private array $settings = [];

    private function __construct() {
        $this->loadDefaultSettings();
    }

    public static function getInstance(): Config {
        if (self::$instance === null) {
            self::$instance = new Config();
        }
        return self::$instance;
    }

    private function loadDefaultSettings() {
        $this->settings = [
            'app_name' => 'My Application',
            'debug' => false,
            'timezone' => 'UTC',
            'database' => [
                'driver' => 'mysql',
                'host' => 'localhost',
                'port' => 3306
            ],
            'cache' => [
                'enabled' => true,
                'ttl' => 3600
            ]
        ];
    }

    public function get(string $key, $default = null) {
        $keys = explode('.', $key);
        $value = $this->settings;

        foreach ($keys as $k) {
            if (!isset($value[$k])) {
                return $default;
            }
            $value = $value[$k];
        }

        return $value;
    }

    public function set(string $key, $value): void {
        $keys = explode('.', $key);
        $settings = &$this->settings;

        foreach ($keys as $i => $k) {
            if ($i === count($keys) - 1) {
                $settings[$k] = $value;
            } else {
                if (!isset($settings[$k]) || !is_array($settings[$k])) {
                    $settings[$k] = [];
                }
                $settings = &$settings[$k];
            }
        }
    }

    private function __clone() {}
}

// Using the Config singleton
$config = Config::getInstance();
echo "App name: " . $config->get('app_name') . "\n";
echo "DB host: " . $config->get('database.host') . "\n";
echo "Cache TTL: " . $config->get('cache.ttl') . "\n";

$config->set('debug', true);
$config->set('database.port', 3307);

// Same instance everywhere
$config2 = Config::getInstance();
echo "Debug mode: " . ($config2->get('debug') ? 'ON' : 'OFF') . "\n";
```

### Factory Pattern

The Factory pattern creates objects without specifying their exact classes. It's useful when you need to create different types of objects based on input or configuration.

```php
<?php
// Product interface
interface PaymentGateway {
    public function charge(float $amount): bool;
    public function refund(string $transactionId, float $amount): bool;
    public function getTransactionFee(float $amount): float;
}

// Concrete products
class StripeGateway implements PaymentGateway {
    private string $apiKey;

    public function __construct(string $apiKey) {
        $this->apiKey = $apiKey;
    }

    public function charge(float $amount): bool {
        echo "Charging ${$amount} via Stripe\n";
        // Stripe-specific implementation
        return true;
    }

    public function refund(string $transactionId, float $amount): bool {
        echo "Refunding ${$amount} via Stripe (Transaction: {$transactionId})\n";
        return true;
    }

    public function getTransactionFee(float $amount): float {
        return $amount * 0.029 + 0.30; // 2.9% + 30 cents
    }
}

class PayPalGateway implements PaymentGateway {
    private string $clientId;
    private string $clientSecret;

    public function __construct(string $clientId, string $clientSecret) {
        $this->clientId = $clientId;
        $this->clientSecret = $clientSecret;
    }

    public function charge(float $amount): bool {
        echo "Charging ${$amount} via PayPal\n";
        // PayPal-specific implementation
        return true;
    }

    public function refund(string $transactionId, float $amount): bool {
        echo "Refunding ${$amount} via PayPal (Transaction: {$transactionId})\n";
        return true;
    }

    public function getTransactionFee(float $amount): float {
        return $amount * 0.034 + 0.49; // 3.4% + 49 cents
    }
}

class SquareGateway implements PaymentGateway {
    private string $accessToken;

    public function __construct(string $accessToken) {
        $this->accessToken = $accessToken;
    }

    public function charge(float $amount): bool {
        echo "Charging ${$amount} via Square\n";
        return true;
    }

    public function refund(string $transactionId, float $amount): bool {
        echo "Refunding ${$amount} via Square (Transaction: {$transactionId})\n";
        return true;
    }

    public function getTransactionFee(float $amount): float {
        return $amount * 0.026 + 0.10; // 2.6% + 10 cents
    }
}

// Factory class
class PaymentGatewayFactory {
    private array $config;

    public function __construct(array $config) {
        $this->config = $config;
    }

    public function create(string $type): PaymentGateway {
        switch ($type) {
            case 'stripe':
                if (!isset($this->config['stripe']['api_key'])) {
                    throw new Exception("Stripe API key not configured");
                }
                return new StripeGateway($this->config['stripe']['api_key']);

            case 'paypal':
                if (!isset($this->config['paypal']['client_id']) ||
                    !isset($this->config['paypal']['client_secret'])) {
                    throw new Exception("PayPal credentials not configured");
                }
                return new PayPalGateway(
                    $this->config['paypal']['client_id'],
                    $this->config['paypal']['client_secret']
                );

            case 'square':
                if (!isset($this->config['square']['access_token'])) {
                    throw new Exception("Square access token not configured");
                }
                return new SquareGateway($this->config['square']['access_token']);

            default:
                throw new Exception("Unknown payment gateway: {$type}");
        }
    }

    public function createFromCustomerPreference(string $customerId): PaymentGateway {
        // Simulated customer preference lookup
        $preferences = [
            'customer_1' => 'stripe',
            'customer_2' => 'paypal',
            'customer_3' => 'square'
        ];

        $preference = $preferences[$customerId] ?? 'stripe';
        return $this->create($preference);
    }
}

// Usage
$config = [
    'stripe' => ['api_key' => 'sk_test_123'],
    'paypal' => ['client_id' => 'pp_123', 'client_secret' => 'pp_secret'],
    'square' => ['access_token' => 'sq_token_123']
];

$factory = new PaymentGatewayFactory($config);

// Create different gateways
$stripe = $factory->create('stripe');
$paypal = $factory->create('paypal');

// Process payments
$amount = 100.00;
$stripe->charge($amount);
echo "Stripe fee: $" . number_format($stripe->getTransactionFee($amount), 2) . "\n\n";

$paypal->charge($amount);
echo "PayPal fee: $" . number_format($paypal->getTransactionFee($amount), 2) . "\n\n";

// Create based on customer preference
$gateway = $factory->createFromCustomerPreference('customer_2');
$gateway->charge(50.00);

// Another factory example - Document creation
abstract class Document {
    protected string $title;
    protected string $content = '';

    public function __construct(string $title) {
        $this->title = $title;
    }

    abstract public function render(): string;
    abstract public function save(string $filename): bool;

    public function addContent(string $content): void {
        $this->content .= $content;
    }
}

class PDFDocument extends Document {
    public function render(): string {
        return "PDF Document: {$this->title}\n{$this->content}";
    }

    public function save(string $filename): bool {
        echo "Saving PDF to {$filename}.pdf\n";
        // PDF-specific save logic
        return true;
    }
}

class WordDocument extends Document {
    public function render(): string {
        return "Word Document: {$this->title}\n{$this->content}";
    }

    public function save(string $filename): bool {
        echo "Saving Word document to {$filename}.docx\n";
        return true;
    }
}

class HTMLDocument extends Document {
    public function render(): string {
        return "<html><head><title>{$this->title}</title></head>" .
               "<body>{$this->content}</body></html>";
    }

    public function save(string $filename): bool {
        echo "Saving HTML to {$filename}.html\n";
        file_put_contents("{$filename}.html", $this->render());
        return true;
    }
}

class DocumentFactory {
    public static function create(string $type, string $title): Document {
        return match($type) {
            'pdf' => new PDFDocument($title),
            'word' => new WordDocument($title),
            'html' => new HTMLDocument($title),
            default => throw new Exception("Unknown document type: {$type}")
        };
    }
}

// Using the document factory
$doc = DocumentFactory::create('html', 'My Report');
$doc->addContent('<h1>Introduction</h1>');
$doc->addContent('<p>This is the report content.</p>');
echo $doc->render() . "\n";
$doc->save('report');
```

### Builder Pattern

The Builder pattern constructs complex objects step by step. It's useful when creating objects with many optional parameters.

```php
<?php
class SQLQuery {
    private string $type = '';
    private array $select = [];
    private array $from = [];
    private array $join = [];
    private array $where = [];
    private array $groupBy = [];
    private array $having = [];
    private array $orderBy = [];
    private ?int $limit = null;
    private ?int $offset = null;

    public function __toString(): string {
        $sql = '';

        if (!empty($this->select)) {
            $sql = 'SELECT ' . implode(', ', $this->select);
        }

        if (!empty($this->from)) {
            $sql .= ' FROM ' . implode(', ', $this->from);
        }

        if (!empty($this->join)) {
            $sql .= ' ' . implode(' ', $this->join);
        }

        if (!empty($this->where)) {
            $sql .= ' WHERE ' . implode(' AND ', $this->where);
        }

        if (!empty($this->groupBy)) {
            $sql .= ' GROUP BY ' . implode(', ', $this->groupBy);
        }

        if (!empty($this->having)) {
            $sql .= ' HAVING ' . implode(' AND ', $this->having);
        }

        if (!empty($this->orderBy)) {
            $sql .= ' ORDER BY ' . implode(', ', $this->orderBy);
        }

        if ($this->limit !== null) {
            $sql .= ' LIMIT ' . $this->limit;
        }

        if ($this->offset !== null) {
            $sql .= ' OFFSET ' . $this->offset;
        }

        return trim($sql);
    }

    // Getters for the builder to access
    public function getSelect(): array { return $this->select; }
    public function getFrom(): array { return $this->from; }
    public function getWhere(): array { return $this->where; }
    public function getJoin(): array { return $this->join; }
    public function getGroupBy(): array { return $this->groupBy; }
    public function getHaving(): array { return $this->having; }
    public function getOrderBy(): array { return $this->orderBy; }
    public function getLimit(): ?int { return $this->limit; }
    public function getOffset(): ?int { return $this->offset; }

    // Setters for the builder
    public function setSelect(array $select): void { $this->select = $select; }
    public function setFrom(array $from): void { $this->from = $from; }
    public function setWhere(array $where): void { $this->where = $where; }
    public function setJoin(array $join): void { $this->join = $join; }
    public function setGroupBy(array $groupBy): void { $this->groupBy = $groupBy; }
    public function setHaving(array $having): void { $this->having = $having; }
    public function setOrderBy(array $orderBy): void { $this->orderBy = $orderBy; }
    public function setLimit(?int $limit): void { $this->limit = $limit; }
    public function setOffset(?int $offset): void { $this->offset = $offset; }
}

class QueryBuilder {
    private SQLQuery $query;

    public function __construct() {
        $this->query = new SQLQuery();
    }

    public function select(...$columns): self {
        $this->query->setSelect($columns);
        return $this;
    }

    public function from(string $table, ?string $alias = null): self {
        $from = $alias ? "{$table} AS {$alias}" : $table;
        $this->query->setFrom([$from]);
        return $this;
    }

    public function join(string $table, string $on, string $type = 'INNER'): self {
        $joins = $this->query->getJoin();
        $joins[] = "{$type} JOIN {$table} ON {$on}";
        $this->query->setJoin($joins);
        return $this;
    }

    public function leftJoin(string $table, string $on): self {
        return $this->join($table, $on, 'LEFT');
    }

    public function rightJoin(string $table, string $on): self {
        return $this->join($table, $on, 'RIGHT');
    }

    public function where(string $column, string $operator, $value): self {
        $where = $this->query->getWhere();
        $value = is_string($value) ? "'{$value}'" : $value;
        $where[] = "{$column} {$operator} {$value}";
        $this->query->setWhere($where);
        return $this;
    }

    public function whereIn(string $column, array $values): self {
        $where = $this->query->getWhere();
        $values = array_map(function($v) {
            return is_string($v) ? "'{$v}'" : $v;
        }, $values);
        $where[] = "{$column} IN (" . implode(', ', $values) . ")";
        $this->query->setWhere($where);
        return $this;
    }

    public function whereBetween(string $column, $min, $max): self {
        $where = $this->query->getWhere();
        $where[] = "{$column} BETWEEN {$min} AND {$max}";
        $this->query->setWhere($where);
        return $this;
    }

    public function groupBy(...$columns): self {
        $this->query->setGroupBy($columns);
        return $this;
    }

    public function having(string $column, string $operator, $value): self {
        $having = $this->query->getHaving();
        $value = is_string($value) ? "'{$value}'" : $value;
        $having[] = "{$column} {$operator} {$value}";
        $this->query->setHaving($having);
        return $this;
    }

    public function orderBy(string $column, string $direction = 'ASC'): self {
        $orderBy = $this->query->getOrderBy();
        $orderBy[] = "{$column} {$direction}";
        $this->query->setOrderBy($orderBy);
        return $this;
    }

    public function limit(int $limit): self {
        $this->query->setLimit($limit);
        return $this;
    }

    public function offset(int $offset): self {
        $this->query->setOffset($offset);
        return $this;
    }

    public function build(): SQLQuery {
        return $this->query;
    }

    public function getSQL(): string {
        return (string) $this->query;
    }
}

// Using the query builder
$builder = new QueryBuilder();
$sql = $builder
    ->select('u.id', 'u.name', 'u.email', 'COUNT(o.id) as order_count')
    ->from('users', 'u')
    ->leftJoin('orders o', 'o.user_id = u.id')
    ->where('u.status', '=', 'active')
    ->where('u.created_at', '>', '2024-01-01')
    ->groupBy('u.id', 'u.name', 'u.email')
    ->having('COUNT(o.id)', '>', 5)
    ->orderBy('order_count', 'DESC')
    ->limit(10)
    ->getSQL();

echo "Generated SQL:\n{$sql}\n\n";

// Another builder example - Email builder
class Email {
    private array $to = [];
    private array $cc = [];
    private array $bcc = [];
    private ?string $from = null;
    private ?string $subject = null;
    private ?string $htmlBody = null;
    private ?string $textBody = null;
    private array $attachments = [];
    private array $headers = [];

    public function send(): bool {
        // Validate required fields
        if (empty($this->to)) {
            throw new Exception("No recipients specified");
        }
        if (!$this->from) {
            throw new Exception("No sender specified");
        }
        if (!$this->subject) {
            throw new Exception("No subject specified");
        }
        if (!$this->htmlBody && !$this->textBody) {
            throw new Exception("No body specified");
        }

        echo "Sending email:\n";
        echo "From: {$this->from}\n";
        echo "To: " . implode(', ', $this->to) . "\n";
        if (!empty($this->cc)) {
            echo "CC: " . implode(', ', $this->cc) . "\n";
        }
        if (!empty($this->bcc)) {
            echo "BCC: " . implode(', ', $this->bcc) . "\n";
        }
        echo "Subject: {$this->subject}\n";
        if ($this->htmlBody) {
            echo "HTML Body: " . substr($this->htmlBody, 0, 50) . "...\n";
        }
        if (!empty($this->attachments)) {
            echo "Attachments: " . implode(', ', $this->attachments) . "\n";
        }

        // Actual sending logic would go here
        return true;
    }

    // Setters for builder
    public function setTo(array $to): void { $this->to = $to; }
    public function setCc(array $cc): void { $this->cc = $cc; }
    public function setBcc(array $bcc): void { $this->bcc = $bcc; }
    public function setFrom(string $from): void { $this->from = $from; }
    public function setSubject(string $subject): void { $this->subject = $subject; }
    public function setHtmlBody(string $body): void { $this->htmlBody = $body; }
    public function setTextBody(string $body): void { $this->textBody = $body; }
    public function setAttachments(array $attachments): void { $this->attachments = $attachments; }
    public function addHeader(string $name, string $value): void {
        $this->headers[$name] = $value;
    }
}

class EmailBuilder {
    private Email $email;

    public function __construct() {
        $this->email = new Email();
    }

    public function to(string ...$recipients): self {
        $this->email->setTo($recipients);
        return $this;
    }

    public function cc(string ...$recipients): self {
        $this->email->setCc($recipients);
        return $this;
    }

    public function bcc(string ...$recipients): self {
        $this->email->setBcc($recipients);
        return $this;
    }

    public function from(string $sender): self {
        $this->email->setFrom($sender);
        return $this;
    }

    public function subject(string $subject): self {
        $this->email->setSubject($subject);
        return $this;
    }

    public function htmlBody(string $html): self {
        $this->email->setHtmlBody($html);
        return $this;
    }

    public function textBody(string $text): self {
        $this->email->setTextBody($text);
        return $this;
    }

    public function attach(string $file): self {
        $attachments = $this->email->attachments ?? [];
        $attachments[] = $file;
        $this->email->setAttachments($attachments);
        return $this;
    }

    public function header(string $name, string $value): self {
        $this->email->addHeader($name, $value);
        return $this;
    }

    public function build(): Email {
        return $this->email;
    }

    public function send(): bool {
        return $this->email->send();
    }
}

// Using the email builder
$emailBuilder = new EmailBuilder();
$emailBuilder
    ->from('noreply@example.com')
    ->to('user@example.com', 'admin@example.com')
    ->cc('manager@example.com')
    ->subject('Monthly Report')
    ->htmlBody('<h1>Report</h1><p>Please find attached the monthly report.</p>')
    ->attach('report.pdf')
    ->attach('data.xlsx')
    ->header('X-Priority', '1')
    ->send();
```

## Structural Patterns

Structural patterns deal with object composition, creating relationships between objects to form larger structures.

### Adapter Pattern

The Adapter pattern allows incompatible interfaces to work together. It's like a power adapter for your code.

```php
<?php
// Legacy payment system
class LegacyPaymentSystem {
    public function makePayment($amount, $currency, $cardNumber) {
        echo "Legacy: Processing {$currency}{$amount} from card ending in " .
             substr($cardNumber, -4) . "\n";
        return rand(100000, 999999); // Transaction ID
    }

    public function checkPaymentStatus($transactionId) {
        return rand(0, 1) ? 'completed' : 'pending';
    }
}

// Modern payment interface
interface ModernPaymentInterface {
    public function processPayment(array $paymentData): array;
    public function getTransactionStatus(string $transactionId): string;
}

// Adapter to make legacy system work with modern interface
class PaymentAdapter implements ModernPaymentInterface {
    private LegacyPaymentSystem $legacySystem;

    public function __construct(LegacyPaymentSystem $legacySystem) {
        $this->legacySystem = $legacySystem;
    }

    public function processPayment(array $paymentData): array {
        // Adapt the modern data format to legacy format
        $transactionId = $this->legacySystem->makePayment(
            $paymentData['amount'],
            $paymentData['currency'] ?? 'USD',
            $paymentData['card_number']
        );

        return [
            'success' => true,
            'transaction_id' => $transactionId,
            'amount' => $paymentData['amount'],
            'currency' => $paymentData['currency'] ?? 'USD'
        ];
    }

    public function getTransactionStatus(string $transactionId): string {
        $legacyStatus = $this->legacySystem->checkPaymentStatus($transactionId);

        // Map legacy status to modern status
        $statusMap = [
            'completed' => 'success',
            'pending' => 'processing',
            'failed' => 'error'
        ];

        return $statusMap[$legacyStatus] ?? 'unknown';
    }
}

// Using the adapter
$legacySystem = new LegacyPaymentSystem();
$adapter = new PaymentAdapter($legacySystem);

$paymentData = [
    'amount' => 99.99,
    'currency' => 'USD',
    'card_number' => '4111111111111111',
    'cvv' => '123',
    'expiry' => '12/25'
];

$result = $adapter->processPayment($paymentData);
echo "Payment result: " . json_encode($result) . "\n";

$status = $adapter->getTransactionStatus($result['transaction_id']);
echo "Transaction status: {$status}\n\n";

// Another adapter example - Different logging systems
interface LoggerInterface {
    public function log(string $level, string $message, array $context = []): void;
}

class FileLogger {
    private string $filename;

    public function __construct(string $filename) {
        $this->filename = $filename;
    }

    public function writeLog(string $message, string $severity = 'INFO'): void {
        $timestamp = date('Y-m-d H:i:s');
        $log = "[{$timestamp}] [{$severity}] {$message}\n";
        file_put_contents($this->filename, $log, FILE_APPEND);
        echo "File log: {$log}";
    }
}

class SlackLogger {
    private string $webhookUrl;

    public function __construct(string $webhookUrl) {
        $this->webhookUrl = $webhookUrl;
    }

    public function sendMessage(array $data): void {
        $message = $data['text'] ?? 'No message';
        $channel = $data['channel'] ?? '#general';
        $emoji = $data['icon_emoji'] ?? ':robot_face:';

        echo "Slack message to {$channel}: {$emoji} {$message}\n";
    }
}

// Adapters for different logging systems
class FileLoggerAdapter implements LoggerInterface {
    private FileLogger $fileLogger;

    public function __construct(FileLogger $fileLogger) {
        $this->fileLogger = $fileLogger;
    }

    public function log(string $level, string $message, array $context = []): void {
        $contextStr = empty($context) ? '' : ' ' . json_encode($context);
        $this->fileLogger->writeLog($message . $contextStr, strtoupper($level));
    }
}

class SlackLoggerAdapter implements LoggerInterface {
    private SlackLogger $slackLogger;
    private array $levelEmojis = [
        'error' => ':x:',
        'warning' => ':warning:',
        'info' => ':information_source:',
        'debug' => ':bug:'
    ];

    public function __construct(SlackLogger $slackLogger) {
        $this->slackLogger = $slackLogger;
    }

    public function log(string $level, string $message, array $context = []): void {
        $emoji = $this->levelEmojis[$level] ?? ':speech_balloon:';

        $data = [
            'text' => "[{$level}] {$message}",
            'icon_emoji' => $emoji,
            'channel' => $context['channel'] ?? '#logs'
        ];

        if (!empty($context)) {
            $data['text'] .= "\n```" . json_encode($context, JSON_PRETTY_PRINT) . "```";
        }

        $this->slackLogger->sendMessage($data);
    }
}

// Using multiple loggers through adapters
class MultiLogger implements LoggerInterface {
    private array $loggers = [];

    public function addLogger(LoggerInterface $logger): void {
        $this->loggers[] = $logger;
    }

    public function log(string $level, string $message, array $context = []): void {
        foreach ($this->loggers as $logger) {
            $logger->log($level, $message, $context);
        }
    }
}

$multiLogger = new MultiLogger();
$multiLogger->addLogger(new FileLoggerAdapter(new FileLogger('app.log')));
$multiLogger->addLogger(new SlackLoggerAdapter(new SlackLogger('https://hooks.slack.com/...')));

$multiLogger->log('error', 'Database connection failed', ['server' => 'db1.example.com']);
$multiLogger->log('info', 'User logged in', ['user_id' => 123]);
```

### Decorator Pattern

The Decorator pattern adds new functionality to objects without altering their structure. Think of it as wrapping a gift - each wrapper adds something new.

```php
<?php
// Base component interface
interface Coffee {
    public function getCost(): float;
    public function getDescription(): string;
}

// Concrete component
class SimpleCoffee implements Coffee {
    public function getCost(): float {
        return 2.00;
    }

    public function getDescription(): string {
        return "Simple coffee";
    }
}

// Base decorator
abstract class CoffeeDecorator implements Coffee {
    protected Coffee $coffee;

    public function __construct(Coffee $coffee) {
        $this->coffee = $coffee;
    }

    public function getCost(): float {
        return $this->coffee->getCost();
    }

    public function getDescription(): string {
        return $this->coffee->getDescription();
    }
}

// Concrete decorators
class MilkDecorator extends CoffeeDecorator {
    public function getCost(): float {
        return $this->coffee->getCost() + 0.50;
    }

    public function getDescription(): string {
        return $this->coffee->getDescription() . ", milk";
    }
}

class SugarDecorator extends CoffeeDecorator {
    public function getCost(): float {
        return $this->coffee->getCost() + 0.25;
    }

    public function getDescription(): string {
        return $this->coffee->getDescription() . ", sugar";
    }
}

class WhipCreamDecorator extends CoffeeDecorator {
    public function getCost(): float {
        return $this->coffee->getCost() + 0.75;
    }

    public function getDescription(): string {
        return $this->coffee->getDescription() . ", whip cream";
    }
}

class CaramelDecorator extends CoffeeDecorator {
    public function getCost(): float {
        return $this->coffee->getCost() + 0.60;
    }

    public function getDescription(): string {
        return $this->coffee->getDescription() . ", caramel";
    }
}

// Using the decorator pattern
$coffee = new SimpleCoffee();
echo $coffee->getDescription() . " = $" . number_format($coffee->getCost(), 2) . "\n";

$latte = new MilkDecorator(new SimpleCoffee());
echo $latte->getDescription() . " = $" . number_format($latte->getCost(), 2) . "\n";

$caramelMacchiato = new CaramelDecorator(
    new MilkDecorator(
        new WhipCreamDecorator(
            new SimpleCoffee()
        )
    )
);
echo $caramelMacchiato->getDescription() . " = $" .
     number_format($caramelMacchiato->getCost(), 2) . "\n\n";

// Another decorator example - Text processing
interface TextProcessor {
    public function process(string $text): string;
}

class PlainTextProcessor implements TextProcessor {
    public function process(string $text): string {
        return $text;
    }
}

abstract class TextDecorator implements TextProcessor {
    protected TextProcessor $processor;

    public function __construct(TextProcessor $processor) {
        $this->processor = $processor;
    }

    public function process(string $text): string {
        return $this->processor->process($text);
    }
}

class TrimDecorator extends TextDecorator {
    public function process(string $text): string {
        return trim($this->processor->process($text));
    }
}

class UpperCaseDecorator extends TextDecorator {
    public function process(string $text): string {
        return strtoupper($this->processor->process($text));
    }
}

class CensorDecorator extends TextDecorator {
    private array $badWords;

    public function __construct(TextProcessor $processor, array $badWords = []) {
        parent::__construct($processor);
        $this->badWords = $badWords ?: ['bad', 'evil', 'terrible'];
    }

    public function process(string $text): string {
        $processed = $this->processor->process($text);
        foreach ($this->badWords as $word) {
            $processed = str_ireplace($word, str_repeat('*', strlen($word)), $processed);
        }
        return $processed;
    }
}

class HtmlEscapeDecorator extends TextDecorator {
    public function process(string $text): string {
        return htmlspecialchars($this->processor->process($text), ENT_QUOTES, 'UTF-8');
    }
}

// Using text decorators
$text = "  This is a BAD example with <script>evil code</script>  ";

$processor = new PlainTextProcessor();
echo "Original: '{$processor->process($text)}'\n";

$trimmed = new TrimDecorator(new PlainTextProcessor());
echo "Trimmed: '{$trimmed->process($text)}'\n";

$censored = new CensorDecorator(new TrimDecorator(new PlainTextProcessor()));
echo "Censored: '{$censored->process($text)}'\n";

$safe = new HtmlEscapeDecorator(
    new CensorDecorator(
        new TrimDecorator(
            new PlainTextProcessor()
        )
    )
);
echo "Safe for HTML: '{$safe->process($text)}'\n";
```

### Facade Pattern

The Facade pattern provides a simplified interface to a complex subsystem. It's like a TV remote - one simple interface to control multiple complex components.

```php
<?php
// Complex subsystem components
class VideoConverter {
    public function convertToMp4(string $filename): string {
        echo "Converting {$filename} to MP4...\n";
        return str_replace(pathinfo($filename, PATHINFO_EXTENSION), 'mp4', $filename);
    }

    public function extractAudio(string $filename): string {
        echo "Extracting audio from {$filename}...\n";
        return str_replace(pathinfo($filename, PATHINFO_EXTENSION), 'mp3', $filename);
    }
}

class VideoCompressor {
    public function compress(string $filename, int $quality = 80): string {
        echo "Compressing {$filename} to {$quality}% quality...\n";
        return "compressed_" . $filename;
    }
}

class VideoUploader {
    public function uploadToCloud(string $filename, string $service): bool {
        echo "Uploading {$filename} to {$service}...\n";
        return true;
    }

    public function generateShareLink(string $filename): string {
        return "https://share.example.com/" . base64_encode($filename);
    }
}

class VideoThumbnailGenerator {
    public function generateThumbnail(string $filename, int $timestamp = 0): string {
        echo "Generating thumbnail for {$filename} at {$timestamp}s...\n";
        return "thumb_" . str_replace(
            pathinfo($filename, PATHINFO_EXTENSION),
            'jpg',
            $filename
        );
    }
}

// Facade to simplify video processing
class VideoProcessingFacade {
    private VideoConverter $converter;
    private VideoCompressor $compressor;
    private VideoUploader $uploader;
    private VideoThumbnailGenerator $thumbnailGenerator;

    public function __construct() {
        $this->converter = new VideoConverter();
        $this->compressor = new VideoCompressor();
        $this->uploader = new VideoUploader();
        $this->thumbnailGenerator = new VideoThumbnailGenerator();
    }

    public function processAndShare(string $videoFile, array $options = []): array {
        $results = [];

        // Convert to MP4 if needed
        if (pathinfo($videoFile, PATHINFO_EXTENSION) !== 'mp4') {
            $videoFile = $this->converter->convertToMp4($videoFile);
            $results['converted_file'] = $videoFile;
        }

        // Compress if requested
        if ($options['compress'] ?? true) {
            $quality = $options['quality'] ?? 80;
            $videoFile = $this->compressor->compress($videoFile, $quality);
            $results['compressed_file'] = $videoFile;
        }

        // Generate thumbnail
        $thumbnail = $this->thumbnailGenerator->generateThumbnail($videoFile, 5);
        $results['thumbnail'] = $thumbnail;

        // Upload to cloud
        $service = $options['service'] ?? 'AWS';
        if ($this->uploader->uploadToCloud($videoFile, $service)) {
            $results['share_link'] = $this->uploader->generateShareLink($videoFile);
        }

        return $results;
    }

    public function extractAudioOnly(string $videoFile): string {
        return $this->converter->extractAudio($videoFile);
    }
}

// Using the facade
$facade = new VideoProcessingFacade();

echo "Processing video with default settings:\n";
$result = $facade->processAndShare('my_video.avi');
echo "Result: " . json_encode($result, JSON_PRETTY_PRINT) . "\n\n";

echo "Processing with custom options:\n";
$result = $facade->processAndShare('another_video.mov', [
    'compress' => true,
    'quality' => 60,
    'service' => 'Google Cloud'
]);
echo "Result: " . json_encode($result, JSON_PRETTY_PRINT) . "\n\n";

// Another facade example - Order processing
class InventorySystem {
    private array $stock = [
        'PROD001' => 10,
        'PROD002' => 5,
        'PROD003' => 0
    ];

    public function checkStock(string $productId): int {
        return $this->stock[$productId] ?? 0;
    }

    public function reserveItem(string $productId, int $quantity): bool {
        if ($this->checkStock($productId) >= $quantity) {
            $this->stock[$productId] -= $quantity;
            echo "Reserved {$quantity} of {$productId}\n";
            return true;
        }
        return false;
    }

    public function releaseReservation(string $productId, int $quantity): void {
        $this->stock[$productId] = ($this->stock[$productId] ?? 0) + $quantity;
        echo "Released reservation for {$quantity} of {$productId}\n";
    }
}

class PaymentSystem {
    public function processPayment(float $amount, string $method): string {
        echo "Processing ${$amount} payment via {$method}...\n";
        return 'TXN' . rand(100000, 999999);
    }

    public function refund(string $transactionId, float $amount): bool {
        echo "Refunding ${$amount} for transaction {$transactionId}\n";
        return true;
    }
}

class ShippingSystem {
    public function calculateShipping(array $items, string $address): float {
        $baseRate = 5.00;
        $perItemRate = 2.00;
        $total = $baseRate + (count($items) * $perItemRate);
        echo "Shipping to {$address}: ${$total}\n";
        return $total;
    }

    public function scheduleShipment(array $items, string $address): string {
        echo "Scheduling shipment to {$address}\n";
        return 'SHIP' . rand(100000, 999999);
    }
}

class NotificationSystem {
    public function sendEmail(string $to, string $subject, string $body): void {
        echo "Email to {$to}: {$subject}\n";
    }

    public function sendSMS(string $phone, string $message): void {
        echo "SMS to {$phone}: {$message}\n";
    }
}

// Order facade
class OrderFacade {
    private InventorySystem $inventory;
    private PaymentSystem $payment;
    private ShippingSystem $shipping;
    private NotificationSystem $notification;

    public function __construct() {
        $this->inventory = new InventorySystem();
        $this->payment = new PaymentSystem();
        $this->shipping = new ShippingSystem();
        $this->notification = new NotificationSystem();
    }

    public function placeOrder(array $orderData): array {
        $result = ['success' => false, 'errors' => []];

        // Check inventory
        foreach ($orderData['items'] as $item) {
            if (!$this->inventory->reserveItem($item['id'], $item['quantity'])) {
                $result['errors'][] = "Item {$item['id']} out of stock";
                return $result;
            }
        }

        // Calculate total
        $subtotal = array_reduce($orderData['items'], function($carry, $item) {
            return $carry + ($item['price'] * $item['quantity']);
        }, 0);

        $shipping = $this->shipping->calculateShipping(
            $orderData['items'],
            $orderData['shipping_address']
        );

        $total = $subtotal + $shipping;

        // Process payment
        $transactionId = $this->payment->processPayment(
            $total,
            $orderData['payment_method']
        );

        if (!$transactionId) {
            // Release inventory if payment fails
            foreach ($orderData['items'] as $item) {
                $this->inventory->releaseReservation($item['id'], $item['quantity']);
            }
            $result['errors'][] = "Payment failed";
            return $result;
        }

        // Schedule shipment
        $shipmentId = $this->shipping->scheduleShipment(
            $orderData['items'],
            $orderData['shipping_address']
        );

        // Send notifications
        $this->notification->sendEmail(
            $orderData['email'],
            'Order Confirmation',
            "Your order has been placed. Transaction: {$transactionId}"
        );

        $result['success'] = true;
        $result['transaction_id'] = $transactionId;
        $result['shipment_id'] = $shipmentId;
        $result['total'] = $total;

        return $result;
    }
}

// Using the order facade
$orderFacade = new OrderFacade();

$order = [
    'items' => [
        ['id' => 'PROD001', 'quantity' => 2, 'price' => 29.99],
        ['id' => 'PROD002', 'quantity' => 1, 'price' => 49.99]
    ],
    'shipping_address' => '123 Main St, City, State',
    'payment_method' => 'credit_card',
    'email' => 'customer@example.com'
];

echo "\nPlacing order:\n";
$result = $orderFacade->placeOrder($order);
echo "Order result: " . json_encode($result, JSON_PRETTY_PRINT) . "\n";
```

## Behavioral Patterns

Behavioral patterns focus on communication between objects and the assignment of responsibilities.

### Observer Pattern

The Observer pattern defines a one-to-many dependency between objects. When one object changes state, all its dependents are notified.

```php
<?php
// Subject interface
interface Subject {
    public function attach(Observer $observer): void;
    public function detach(Observer $observer): void;
    public function notify(): void;
}

// Observer interface
interface Observer {
    public function update(Subject $subject): void;
}

// Concrete subject
class StockPrice implements Subject {
    private array $observers = [];
    private string $symbol;
    private float $price;

    public function __construct(string $symbol, float $initialPrice) {
        $this->symbol = $symbol;
        $this->price = $initialPrice;
    }

    public function attach(Observer $observer): void {
        $this->observers[] = $observer;
    }

    public function detach(Observer $observer): void {
        $this->observers = array_filter($this->observers, function($obs) use ($observer) {
            return $obs !== $observer;
        });
    }

    public function notify(): void {
        foreach ($this->observers as $observer) {
            $observer->update($this);
        }
    }

    public function setPrice(float $price): void {
        $oldPrice = $this->price;
        $this->price = $price;

        echo "Stock {$this->symbol} changed from ${$oldPrice} to ${$price}\n";
        $this->notify();
    }

    public function getPrice(): float {
        return $this->price;
    }

    public function getSymbol(): string {
        return $this->symbol;
    }
}

// Concrete observers
class StockDisplay implements Observer {
    private string $name;

    public function __construct(string $name) {
        $this->name = $name;
    }

    public function update(Subject $subject): void {
        if ($subject instanceof StockPrice) {
            echo "[{$this->name}] {$subject->getSymbol()} is now ${$subject->getPrice()}\n";
        }
    }
}

class PriceAlert implements Observer {
    private float $threshold;
    private string $type; // 'above' or 'below'

    public function __construct(float $threshold, string $type = 'above') {
        $this->threshold = $threshold;
        $this->type = $type;
    }

    public function update(Subject $subject): void {
        if ($subject instanceof StockPrice) {
            $price = $subject->getPrice();

            if ($this->type === 'above' && $price > $this->threshold) {
                echo "⚠️ ALERT: {$subject->getSymbol()} is above ${$this->threshold} at ${$price}\n";
            } elseif ($this->type === 'below' && $price < $this->threshold) {
                echo "⚠️ ALERT: {$subject->getSymbol()} is below ${$this->threshold} at ${$price}\n";
            }
        }
    }
}

class TradingBot implements Observer {
    private float $buyThreshold;
    private float $sellThreshold;
    private array $portfolio = [];

    public function __construct(float $buyThreshold, float $sellThreshold) {
        $this->buyThreshold = $buyThreshold;
        $this->sellThreshold = $sellThreshold;
    }

    public function update(Subject $subject): void {
        if ($subject instanceof StockPrice) {
            $symbol = $subject->getSymbol();
            $price = $subject->getPrice();

            if ($price <= $this->buyThreshold) {
                $this->buy($symbol, $price);
            } elseif ($price >= $this->sellThreshold) {
                $this->sell($symbol, $price);
            }
        }
    }

    private function buy(string $symbol, float $price): void {
        $this->portfolio[$symbol] = ($this->portfolio[$symbol] ?? 0) + 10;
        echo "🤖 Bot: Bought 10 shares of {$symbol} at ${$price}\n";
    }

    private function sell(string $symbol, float $price): void {
        if (isset($this->portfolio[$symbol]) && $this->portfolio[$symbol] > 0) {
            $this->portfolio[$symbol] -= 10;
            echo "🤖 Bot: Sold 10 shares of {$symbol} at ${$price}\n";
        }
    }
}

// Using the observer pattern
$appleStock = new StockPrice('AAPL', 150.00);

// Attach observers
$display1 = new StockDisplay('Main Display');
$display2 = new StockDisplay('Mobile App');
$highAlert = new PriceAlert(160, 'above');
$lowAlert = new PriceAlert(140, 'below');
$tradingBot = new TradingBot(145, 155);

$appleStock->attach($display1);
$appleStock->attach($display2);
$appleStock->attach($highAlert);
$appleStock->attach($lowAlert);
$appleStock->attach($tradingBot);

// Simulate price changes
echo "\nSimulating price changes:\n\n";
$appleStock->setPrice(155.00);
echo "\n";
$appleStock->setPrice(162.00);
echo "\n";
$appleStock->setPrice(138.00);
echo "\n";
$appleStock->setPrice(145.00);
```

### Strategy Pattern

The Strategy pattern defines a family of algorithms, encapsulates each one, and makes them interchangeable.

```php
<?php
// Strategy interface
interface PaymentStrategy {
    public function pay(float $amount): bool;
    public function getName(): string;
}

// Concrete strategies
class CreditCardPayment implements PaymentStrategy {
    private string $cardNumber;
    private string $cvv;
    private string $expiryDate;

    public function __construct(string $cardNumber, string $cvv, string $expiryDate) {
        $this->cardNumber = $cardNumber;
        $this->cvv = $cvv;
        $this->expiryDate = $expiryDate;
    }

    public function pay(float $amount): bool {
        echo "Processing ${$amount} payment with credit card ending in " .
             substr($this->cardNumber, -4) . "\n";
        // Validate card details
        if (strlen($this->cvv) !== 3) {
            echo "Invalid CVV\n";
            return false;
        }
        echo "Payment successful!\n";
        return true;
    }

    public function getName(): string {
        return "Credit Card";
    }
}

class PayPalPayment implements PaymentStrategy {
    private string $email;
    private string $password;

    public function __construct(string $email, string $password) {
        $this->email = $email;
        $this->password = $password;
    }

    public function pay(float $amount): bool {
        echo "Logging into PayPal as {$this->email}...\n";
        echo "Processing ${$amount} payment via PayPal\n";
        echo "Payment successful!\n";
        return true;
    }

    public function getName(): string {
        return "PayPal";
    }
}

class CryptocurrencyPayment implements PaymentStrategy {
    private string $walletAddress;
    private string $currency;

    public function __construct(string $walletAddress, string $currency = 'BTC') {
        $this->walletAddress = $walletAddress;
        $this->currency = $currency;
    }

    public function pay(float $amount): bool {
        $cryptoAmount = $this->convertToCrypto($amount);
        echo "Sending {$cryptoAmount} {$this->currency} to wallet {$this->walletAddress}\n";
        echo "Waiting for blockchain confirmation...\n";
        echo "Payment confirmed!\n";
        return true;
    }

    private function convertToCrypto(float $usdAmount): float {
        // Simplified conversion
        $rates = [
            'BTC' => 30000,
            'ETH' => 2000,
            'DOGE' => 0.10
        ];
        return round($usdAmount / ($rates[$this->currency] ?? 1), 8);
    }

    public function getName(): string {
        return "Cryptocurrency ({$this->currency})";
    }
}

// Context class
class ShoppingCart {
    private array $items = [];
    private ?PaymentStrategy $paymentStrategy = null;

    public function addItem(string $name, float $price, int $quantity = 1): void {
        $this->items[] = [
            'name' => $name,
            'price' => $price,
            'quantity' => $quantity
        ];
        echo "Added {$quantity}x {$name} to cart\n";
    }

    public function setPaymentStrategy(PaymentStrategy $strategy): void {
        $this->paymentStrategy = $strategy;
        echo "Payment method set to: {$strategy->getName()}\n";
    }

    public function getTotal(): float {
        return array_reduce($this->items, function($carry, $item) {
            return $carry + ($item['price'] * $item['quantity']);
        }, 0);
    }

    public function checkout(): bool {
        if (empty($this->items)) {
            echo "Cart is empty!\n";
            return false;
        }

        if (!$this->paymentStrategy) {
            echo "No payment method selected!\n";
            return false;
        }

        $total = $this->getTotal();
        echo "\n--- Checkout ---\n";
        echo "Total: ${$total}\n";
        echo "Payment method: {$this->paymentStrategy->getName()}\n\n";

        if ($this->paymentStrategy->pay($total)) {
            $this->items = [];
            return true;
        }

        return false;
    }
}

// Using the strategy pattern
$cart = new ShoppingCart();
$cart->addItem('Laptop', 999.99);
$cart->addItem('Mouse', 29.99, 2);

// Try different payment strategies
echo "\n--- Paying with Credit Card ---\n";
$cart->setPaymentStrategy(new CreditCardPayment('4111111111111111', '123', '12/25'));
$cart->checkout();

// New cart
$cart->addItem('Phone', 799.99);

echo "\n--- Paying with PayPal ---\n";
$cart->setPaymentStrategy(new PayPalPayment('user@example.com', 'password'));
$cart->checkout();

// Another cart
$cart->addItem('Tablet', 499.99);

echo "\n--- Paying with Cryptocurrency ---\n";
$cart->setPaymentStrategy(new CryptocurrencyPayment('1A2B3C4D5E6F', 'BTC'));
$cart->checkout();

// Another strategy example - Sorting algorithms
interface SortingStrategy {
    public function sort(array $data): array;
}

class QuickSort implements SortingStrategy {
    public function sort(array $data): array {
        if (count($data) < 2) {
            return $data;
        }

        $pivot = $data[0];
        $less = array_filter(array_slice($data, 1), fn($x) => $x <= $pivot);
        $greater = array_filter(array_slice($data, 1), fn($x) => $x > $pivot);

        return array_merge(
            $this->sort($less),
            [$pivot],
            $this->sort($greater)
        );
    }
}

class BubbleSort implements SortingStrategy {
    public function sort(array $data): array {
        $n = count($data);
        for ($i = 0; $i < $n - 1; $i++) {
            for ($j = 0; $j < $n - $i - 1; $j++) {
                if ($data[$j] > $data[$j + 1]) {
                    $temp = $data[$j];
                    $data[$j] = $data[$j + 1];
                    $data[$j + 1] = $temp;
                }
            }
        }
        return $data;
    }
}

class MergeSort implements SortingStrategy {
    public function sort(array $data): array {
        if (count($data) <= 1) {
            return $data;
        }

        $mid = floor(count($data) / 2);
        $left = $this->sort(array_slice($data, 0, $mid));
        $right = $this->sort(array_slice($data, $mid));

        return $this->merge($left, $right);
    }

    private function merge(array $left, array $right): array {
        $result = [];
        while (count($left) > 0 && count($right) > 0) {
            if ($left[0] <= $right[0]) {
                $result[] = array_shift($left);
            } else {
                $result[] = array_shift($right);
            }
        }
        return array_merge($result, $left, $right);
    }
}

class DataProcessor {
    private SortingStrategy $sortingStrategy;

    public function __construct(SortingStrategy $strategy) {
        $this->sortingStrategy = $strategy;
    }

    public function setSortingStrategy(SortingStrategy $strategy): void {
        $this->sortingStrategy = $strategy;
    }

    public function processData(array $data): array {
        echo "Sorting " . count($data) . " items using " .
             get_class($this->sortingStrategy) . "\n";

        $start = microtime(true);
        $sorted = $this->sortingStrategy->sort($data);
        $time = round((microtime(true) - $start) * 1000, 3);

        echo "Sorted in {$time}ms\n";
        return $sorted;
    }
}

// Test sorting strategies
$data = array_map(fn() => rand(1, 100), range(1, 20));
echo "\nOriginal data: " . implode(', ', $data) . "\n\n";

$processor = new DataProcessor(new QuickSort());
$sorted = $processor->processData($data);
echo "Result: " . implode(', ', $sorted) . "\n\n";

$processor->setSortingStrategy(new BubbleSort());
$sorted = $processor->processData($data);
echo "Result: " . implode(', ', $sorted) . "\n\n";

$processor->setSortingStrategy(new MergeSort());
$sorted = $processor->processData($data);
echo "Result: " . implode(', ', $sorted) . "\n";
```

### Command Pattern

The Command pattern encapsulates a request as an object, allowing you to parameterize clients with different requests, queue operations, and support undo operations.

```php
<?php
// Command interface
interface Command {
    public function execute(): void;
    public function undo(): void;
}

// Receiver classes
class Light {
    private string $location;
    private bool $isOn = false;
    private int $brightness = 100;

    public function __construct(string $location) {
        $this->location = $location;
    }

    public function turnOn(): void {
        $this->isOn = true;
        echo "{$this->location} light is ON (brightness: {$this->brightness}%)\n";
    }

    public function turnOff(): void {
        $this->isOn = false;
        echo "{$this->location} light is OFF\n";
    }

    public function dim(int $level): void {
        $this->brightness = $level;
        if ($this->isOn) {
            echo "{$this->location} light dimmed to {$level}%\n";
        }
    }

    public function getBrightness(): int {
        return $this->brightness;
    }

    public function isOn(): bool {
        return $this->isOn;
    }
}

class Fan {
    private string $location;
    private int $speed = 0; // 0 = off, 1-3 = speed levels

    public function __construct(string $location) {
        $this->location = $location;
    }

    public function setSpeed(int $speed): void {
        $previousSpeed = $this->speed;
        $this->speed = $speed;

        if ($speed === 0) {
            echo "{$this->location} fan is OFF\n";
        } else {
            echo "{$this->location} fan set to speed {$speed}\n";
        }
    }

    public function getSpeed(): int {
        return $this->speed;
    }
}

// Concrete commands
class LightOnCommand implements Command {
    private Light $light;

    public function __construct(Light $light) {
        $this->light = $light;
    }

    public function execute(): void {
        $this->light->turnOn();
    }

    public function undo(): void {
        $this->light->turnOff();
    }
}

class LightOffCommand implements Command {
    private Light $light;

    public function __construct(Light $light) {
        $this->light = $light;
    }

    public function execute(): void {
        $this->light->turnOff();
    }

    public function undo(): void {
        $this->light->turnOn();
    }
}

class LightDimCommand implements Command {
    private Light $light;
    private int $newLevel;
    private int $previousLevel;

    public function __construct(Light $light, int $level) {
        $this->light = $light;
        $this->newLevel = $level;
        $this->previousLevel = $light->getBrightness();
    }

    public function execute(): void {
        $this->light->dim($this->newLevel);
    }

    public function undo(): void {
        $this->light->dim($this->previousLevel);
    }
}

class FanSpeedCommand implements Command {
    private Fan $fan;
    private int $newSpeed;
    private int $previousSpeed;

    public function __construct(Fan $fan, int $speed) {
        $this->fan = $fan;
        $this->newSpeed = $speed;
        $this->previousSpeed = $fan->getSpeed();
    }

    public function execute(): void {
        $this->fan->setSpeed($this->newSpeed);
    }

    public function undo(): void {
        $this->fan->setSpeed($this->previousSpeed);
    }
}

// Macro command - executes multiple commands
class MacroCommand implements Command {
    private array $commands = [];

    public function addCommand(Command $command): void {
        $this->commands[] = $command;
    }

    public function execute(): void {
        foreach ($this->commands as $command) {
            $command->execute();
        }
    }

    public function undo(): void {
        // Undo in reverse order
        foreach (array_reverse($this->commands) as $command) {
            $command->undo();
        }
    }
}

// Invoker
class RemoteControl {
    private array $commands = [];
    private array $history = [];

    public function setCommand(int $slot, Command $command): void {
        $this->commands[$slot] = $command;
    }

    public function pressButton(int $slot): void {
        if (isset($this->commands[$slot])) {
            echo "\n[Button {$slot} pressed]\n";
            $this->commands[$slot]->execute();
            $this->history[] = $this->commands[$slot];
        } else {
            echo "No command assigned to button {$slot}\n";
        }
    }

    public function pressUndo(): void {
        if (!empty($this->history)) {
            echo "\n[Undo pressed]\n";
            $command = array_pop($this->history);
            $command->undo();
        } else {
            echo "Nothing to undo\n";
        }
    }
}

// Using the command pattern
$livingRoomLight = new Light("Living Room");
$bedroomLight = new Light("Bedroom");
$ceilingFan = new Fan("Living Room");

$remote = new RemoteControl();

// Assign commands to buttons
$remote->setCommand(1, new LightOnCommand($livingRoomLight));
$remote->setCommand(2, new LightOffCommand($livingRoomLight));
$remote->setCommand(3, new LightDimCommand($livingRoomLight, 50));
$remote->setCommand(4, new FanSpeedCommand($ceilingFan, 2));
$remote->setCommand(5, new FanSpeedCommand($ceilingFan, 0));

// Create a "party mode" macro
$partyMode = new MacroCommand();
$partyMode->addCommand(new LightDimCommand($livingRoomLight, 30));
$partyMode->addCommand(new LightDimCommand($bedroomLight, 20));
$partyMode->addCommand(new FanSpeedCommand($ceilingFan, 3));
$remote->setCommand(6, $partyMode);

// Test the remote
$remote->pressButton(1); // Living room light on
$remote->pressButton(4); // Fan speed 2
$remote->pressButton(3); // Dim light to 50%
$remote->pressUndo();    // Undo dimming
$remote->pressButton(2); // Living room light off
$remote->pressUndo();    // Undo turning off

echo "\n[Party Mode!]\n";
$remote->pressButton(6); // Execute party mode
$remote->pressUndo();    // Undo party mode

// Another command example - Text editor
class TextDocument {
    private string $content = '';

    public function write(string $text): void {
        $this->content .= $text;
    }

    public function delete(int $length): string {
        $deleted = substr($this->content, -$length);
        $this->content = substr($this->content, 0, -$length);
        return $deleted;
    }

    public function getContent(): string {
        return $this->content;
    }
}

class WriteCommand implements Command {
    private TextDocument $document;
    private string $text;

    public function __construct(TextDocument $document, string $text) {
        $this->document = $document;
        $this->text = $text;
    }

    public function execute(): void {
        $this->document->write($this->text);
        echo "Wrote: '{$this->text}'\n";
    }

    public function undo(): void {
        $this->document->delete(strlen($this->text));
        echo "Removed: '{$this->text}'\n";
    }
}

class TextEditor {
    private TextDocument $document;
    private array $history = [];
    private int $currentPosition = -1;

    public function __construct() {
        $this->document = new TextDocument();
    }

    public function write(string $text): void {
        $command = new WriteCommand($this->document, $text);
        $command->execute();

        // Remove any commands after current position (for redo functionality)
        $this->history = array_slice($this->history, 0, $this->currentPosition + 1);

        $this->history[] = $command;
        $this->currentPosition++;
    }

    public function undo(): void {
        if ($this->currentPosition >= 0) {
            $this->history[$this->currentPosition]->undo();
            $this->currentPosition--;
        } else {
            echo "Nothing to undo\n";
        }
    }

    public function redo(): void {
        if ($this->currentPosition < count($this->history) - 1) {
            $this->currentPosition++;
            $this->history[$this->currentPosition]->execute();
        } else {
            echo "Nothing to redo\n";
        }
    }

    public function showContent(): void {
        echo "Document: '{$this->document->getContent()}'\n";
    }
}

echo "\n--- Text Editor Demo ---\n";
$editor = new TextEditor();

$editor->write("Hello ");
$editor->showContent();

$editor->write("World");
$editor->showContent();

$editor->write("!");
$editor->showContent();

$editor->undo();
$editor->showContent();

$editor->undo();
$editor->showContent();

$editor->redo();
$editor->showContent();

$editor->write(" from PHP");
$editor->showContent();
```

## Best Practices

1. **Don't force patterns**: Use patterns when they solve actual problems, not just because you can.

2. **Start simple**: Begin with simple implementations and refactor to patterns when complexity grows.

3. **Combine patterns**: Many real-world solutions use multiple patterns together.

4. **Consider maintenance**: Patterns should make code easier to maintain, not harder.

5. **Document your choices**: Explain why you chose a particular pattern for future developers.

## Exercises

1. **Implement a notification system** using the Observer pattern that sends emails, SMS, and push notifications.

2. **Create a file system** using the Composite pattern to handle files and directories uniformly.

3. **Build a cache system** using the Proxy pattern that transparently caches database queries.

4. **Design a game character system** using the State pattern to handle different character states (idle, walking, running, jumping).

5. **Implement a restaurant ordering system** using multiple patterns (Factory for meals, Strategy for payment, Observer for kitchen notifications).

## Summary

Design patterns are powerful tools that help you write better, more maintainable code. They provide tested solutions to common problems and create a shared vocabulary for developers. The key is knowing when and how to apply them.

Key takeaways:
- Creational patterns control object creation
- Structural patterns compose objects into larger structures
- Behavioral patterns define communication between objects
- Patterns are templates, not rigid rules
- Use patterns to solve problems, not to show off
- Many patterns work well together
- Real-world applications often combine multiple patterns

Next, we'll dive into the MVC pattern and start working with CodeIgniter, putting these design patterns into practice in a full framework!