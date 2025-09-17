# Chapter 32: Security Hardening and Best Practices

Security isn't an afterthought—it's a fundamental part of building reliable web applications. As our GetItDone application moves from development to production, we need to implement comprehensive security measures that protect both our users and our infrastructure.

This chapter will cover advanced security techniques that go beyond basic input validation and authentication. We'll explore defense-in-depth strategies, security headers, input sanitization, cryptographic practices, and ongoing security monitoring.

## The Security Mindset

Security is about layers of protection. Each layer provides a safety net for the others, ensuring that if one fails, the others continue to protect your application.

### Core Security Principles

1. **Principle of Least Privilege**: Grant minimum necessary permissions
2. **Defense in Depth**: Multiple layers of security controls
3. **Fail Securely**: Ensure failures don't expose sensitive information
4. **Complete Mediation**: Check permissions for every access
5. **Security by Design**: Build security in from the start

## Input Validation and Sanitization

Proper input handling is your first line of defense against most attacks.

### Advanced Input Validation Service

```php
<?php
// app/Services/InputValidationService.php

namespace App\Services;

use CodeIgniter\HTTP\Files\UploadedFile;
use DOMDocument;

class InputValidationService
{
    private array $allowedFileTypes = [
        'image' => ['jpg', 'jpeg', 'png', 'gif', 'webp'],
        'document' => ['pdf', 'doc', 'docx', 'txt', 'csv'],
        'spreadsheet' => ['xls', 'xlsx', 'csv'],
        'archive' => ['zip', '7z']
    ];

    private array $dangerousPatterns = [
        '/(<script[\s\S]*?<\/script>)/i',
        '/(<iframe[\s\S]*?<\/iframe>)/i',
        '/(<object[\s\S]*?<\/object>)/i',
        '/(<embed[\s\S]*?<\/embed>)/i',
        '/(javascript:)/i',
        '/(vbscript:)/i',
        '/(data:)/i',
        '/(\bon\w+\s*=)/i'
    ];

    /**
     * Sanitize HTML content while preserving safe formatting
     */
    public function sanitizeHtml(string $input, array $allowedTags = []): string
    {
        // Default allowed tags for rich text
        $defaultTags = [
            'p', 'br', 'strong', 'em', 'u', 'ol', 'ul', 'li',
            'h1', 'h2', 'h3', 'h4', 'h5', 'h6', 'blockquote'
        ];

        $allowedTags = array_merge($defaultTags, $allowedTags);
        $allowedTagsString = '<' . implode('><', $allowedTags) . '>';

        // Remove dangerous patterns
        foreach ($this->dangerousPatterns as $pattern) {
            $input = preg_replace($pattern, '', $input);
        }

        // Strip unauthorized tags
        $sanitized = strip_tags($input, $allowedTagsString);

        // Use DOMDocument for additional cleaning
        return $this->cleanWithDom($sanitized, $allowedTags);
    }

    /**
     * Deep clean HTML using DOMDocument
     */
    private function cleanWithDom(string $html, array $allowedTags): string
    {
        $dom = new DOMDocument();
        $dom->loadHTML('<?xml encoding="UTF-8">' . $html, LIBXML_HTML_NOIMPLIED | LIBXML_HTML_NODEFDTD);

        $xpath = new \DOMXPath($dom);

        // Remove dangerous attributes
        $dangerousAttrs = $xpath->query('//@*[starts-with(name(), "on")]');
        foreach ($dangerousAttrs as $attr) {
            $attr->ownerElement->removeAttribute($attr->name);
        }

        // Remove script and style attributes
        $styleAttrs = $xpath->query('//@style | //@script');
        foreach ($styleAttrs as $attr) {
            $attr->ownerElement->removeAttribute($attr->name);
        }

        return $dom->saveHTML();
    }

    /**
     * Validate file uploads with security checks
     */
    public function validateFileUpload(UploadedFile $file, string $category = 'image'): array
    {
        $errors = [];

        if (!$file->isValid()) {
            $errors[] = 'File upload failed';
            return ['valid' => false, 'errors' => $errors];
        }

        // Check file extension
        $extension = strtolower($file->getClientExtension());
        if (!in_array($extension, $this->allowedFileTypes[$category] ?? [])) {
            $errors[] = "File type '{$extension}' not allowed for {$category}";
        }

        // Check MIME type
        $mimeType = $file->getClientMimeType();
        if (!$this->isValidMimeType($mimeType, $category)) {
            $errors[] = "MIME type '{$mimeType}' not allowed";
        }

        // Check file size (configurable limits)
        $maxSize = $this->getMaxFileSize($category);
        if ($file->getSize() > $maxSize) {
            $errors[] = "File size exceeds limit of " . $this->formatBytes($maxSize);
        }

        // Scan for malicious content
        if ($this->containsMaliciousContent($file)) {
            $errors[] = "File contains potentially malicious content";
        }

        return [
            'valid' => empty($errors),
            'errors' => $errors,
            'metadata' => [
                'size' => $file->getSize(),
                'mime_type' => $mimeType,
                'extension' => $extension
            ]
        ];
    }

    /**
     * Check for malicious file content
     */
    private function containsMaliciousContent(UploadedFile $file): bool
    {
        $content = file_get_contents($file->getTempName());

        // Check for embedded scripts in images
        $maliciousPatterns = [
            '/<script/i',
            '/javascript:/i',
            '/vbscript:/i',
            '/<?php/i',
            '/<%/i'
        ];

        foreach ($maliciousPatterns as $pattern) {
            if (preg_match($pattern, $content)) {
                return true;
            }
        }

        return false;
    }

    private function isValidMimeType(string $mimeType, string $category): bool
    {
        $validMimes = [
            'image' => ['image/jpeg', 'image/png', 'image/gif', 'image/webp'],
            'document' => ['application/pdf', 'application/msword', 'text/plain'],
            'spreadsheet' => ['application/vnd.ms-excel', 'text/csv'],
            'archive' => ['application/zip', 'application/x-7z-compressed']
        ];

        return in_array($mimeType, $validMimes[$category] ?? []);
    }

    private function getMaxFileSize(string $category): int
    {
        $limits = [
            'image' => 5 * 1024 * 1024, // 5MB
            'document' => 10 * 1024 * 1024, // 10MB
            'spreadsheet' => 15 * 1024 * 1024, // 15MB
            'archive' => 50 * 1024 * 1024 // 50MB
        ];

        return $limits[$category] ?? 2 * 1024 * 1024; // 2MB default
    }

    private function formatBytes(int $bytes): string
    {
        $units = ['B', 'KB', 'MB', 'GB'];
        $pow = floor(log($bytes) / log(1024));
        return round($bytes / (1024 ** $pow), 2) . ' ' . $units[$pow];
    }

    /**
     * Validate and sanitize database input
     */
    public function sanitizeDbInput(array $data, array $rules): array
    {
        $sanitized = [];

        foreach ($data as $field => $value) {
            if (!isset($rules[$field])) {
                continue; // Skip fields not in rules
            }

            $fieldRules = $rules[$field];

            // Type casting
            if (isset($fieldRules['type'])) {
                $value = $this->castToType($value, $fieldRules['type']);
            }

            // Length limits
            if (isset($fieldRules['max_length'])) {
                $value = substr($value, 0, $fieldRules['max_length']);
            }

            // Sanitization
            if (isset($fieldRules['sanitize'])) {
                $value = $this->applySanitization($value, $fieldRules['sanitize']);
            }

            $sanitized[$field] = $value;
        }

        return $sanitized;
    }

    private function castToType($value, string $type)
    {
        return match ($type) {
            'int' => (int) $value,
            'float' => (float) $value,
            'bool' => (bool) $value,
            'string' => (string) $value,
            'email' => filter_var($value, FILTER_SANITIZE_EMAIL),
            'url' => filter_var($value, FILTER_SANITIZE_URL),
            default => $value
        };
    }

    private function applySanitization($value, array $sanitizers)
    {
        foreach ($sanitizers as $sanitizer) {
            $value = match ($sanitizer) {
                'trim' => trim($value),
                'lower' => strtolower($value),
                'upper' => strtoupper($value),
                'strip_tags' => strip_tags($value),
                'escape_html' => htmlspecialchars($value, ENT_QUOTES, 'UTF-8'),
                default => $value
            };
        }

        return $value;
    }
}
```

## Security Headers and Middleware

HTTP security headers provide crucial protection against various attacks.

### Security Headers Middleware

```php
<?php
// app/Filters/SecurityHeadersFilter.php

namespace App\Filters;

use CodeIgniter\Filters\FilterInterface;
use CodeIgniter\HTTP\RequestInterface;
use CodeIgniter\HTTP\ResponseInterface;

class SecurityHeadersFilter implements FilterInterface
{
    public function before(RequestInterface $request, $arguments = null)
    {
        // This filter only works on responses
    }

    public function after(RequestInterface $request, ResponseInterface $response, $arguments = null)
    {
        // Content Security Policy
        $csp = $this->buildContentSecurityPolicy();
        $response->setHeader('Content-Security-Policy', $csp);

        // XSS Protection
        $response->setHeader('X-XSS-Protection', '1; mode=block');

        // Prevent MIME type sniffing
        $response->setHeader('X-Content-Type-Options', 'nosniff');

        // Frame protection
        $response->setHeader('X-Frame-Options', 'DENY');

        // Referrer Policy
        $response->setHeader('Referrer-Policy', 'strict-origin-when-cross-origin');

        // Permissions Policy
        $response->setHeader('Permissions-Policy', $this->buildPermissionsPolicy());

        // HSTS (HTTP Strict Transport Security)
        if ($request->isSecure()) {
            $response->setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains; preload');
        }

        // Remove server information
        $response->removeHeader('Server');
        $response->removeHeader('X-Powered-By');

        return $response;
    }

    private function buildContentSecurityPolicy(): string
    {
        $directives = [
            "default-src 'self'",
            "script-src 'self' 'unsafe-inline' https://cdn.jsdelivr.net https://cdnjs.cloudflare.com",
            "style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://cdn.jsdelivr.net",
            "font-src 'self' https://fonts.gstatic.com",
            "img-src 'self' data: https:",
            "connect-src 'self' wss: ws:",
            "media-src 'self'",
            "object-src 'none'",
            "frame-ancestors 'none'",
            "base-uri 'self'",
            "form-action 'self'"
        ];

        return implode('; ', $directives);
    }

    private function buildPermissionsPolicy(): string
    {
        $policies = [
            'geolocation=()',
            'microphone=()',
            'camera=()',
            'magnetometer=()',
            'gyroscope=()',
            'speaker=()',
            'vibrate=()',
            'fullscreen=(self)',
            'payment=()'
        ];

        return implode(', ', $policies);
    }
}
```

### Rate Limiting and DDoS Protection

```php
<?php
// app/Filters/RateLimitFilter.php

namespace App\Filters;

use CodeIgniter\Filters\FilterInterface;
use CodeIgniter\HTTP\RequestInterface;
use CodeIgniter\HTTP\ResponseInterface;

class RateLimitFilter implements FilterInterface
{
    private $cache;
    private $limits = [
        'api' => ['requests' => 1000, 'window' => 3600], // 1000 per hour
        'auth' => ['requests' => 5, 'window' => 300],    // 5 per 5 minutes
        'upload' => ['requests' => 10, 'window' => 3600], // 10 per hour
        'default' => ['requests' => 100, 'window' => 3600] // 100 per hour
    ];

    public function __construct()
    {
        $this->cache = \Config\Services::cache();
    }

    public function before(RequestInterface $request, $arguments = null)
    {
        $identifier = $this->getIdentifier($request);
        $category = $arguments[0] ?? 'default';

        if ($this->isRateLimited($identifier, $category)) {
            return service('response')
                ->setStatusCode(429)
                ->setJSON([
                    'error' => 'Rate limit exceeded',
                    'retry_after' => $this->getRetryAfter($identifier, $category)
                ]);
        }

        $this->recordRequest($identifier, $category);
    }

    public function after(RequestInterface $request, ResponseInterface $response, $arguments = null)
    {
        // Add rate limit headers
        $identifier = $this->getIdentifier($request);
        $category = $arguments[0] ?? 'default';

        $limit = $this->limits[$category];
        $remaining = $this->getRemainingRequests($identifier, $category);

        $response->setHeader('X-RateLimit-Limit', $limit['requests']);
        $response->setHeader('X-RateLimit-Remaining', max(0, $remaining));
        $response->setHeader('X-RateLimit-Reset', time() + $limit['window']);

        return $response;
    }

    private function getIdentifier(RequestInterface $request): string
    {
        // Use authenticated user ID if available, otherwise IP
        if ($userId = auth()->id()) {
            return "user:{$userId}";
        }

        return "ip:" . $request->getIPAddress();
    }

    private function isRateLimited(string $identifier, string $category): bool
    {
        $key = "rate_limit:{$category}:{$identifier}";
        $current = $this->cache->get($key, 0);
        $limit = $this->limits[$category]['requests'];

        return $current >= $limit;
    }

    private function recordRequest(string $identifier, string $category): void
    {
        $key = "rate_limit:{$category}:{$identifier}";
        $window = $this->limits[$category]['window'];

        $current = $this->cache->get($key, 0);
        $this->cache->save($key, $current + 1, $window);
    }

    private function getRemainingRequests(string $identifier, string $category): int
    {
        $key = "rate_limit:{$category}:{$identifier}";
        $current = $this->cache->get($key, 0);
        $limit = $this->limits[$category]['requests'];

        return $limit - $current;
    }

    private function getRetryAfter(string $identifier, string $category): int
    {
        return $this->limits[$category]['window'];
    }
}
```

## Cryptographic Security

Proper cryptography protects sensitive data both in transit and at rest.

### Enhanced Encryption Service

```php
<?php
// app/Services/EncryptionService.php

namespace App\Services;

use CodeIgniter\Encryption\Encryption;
use CodeIgniter\Encryption\Exceptions\EncryptionException;

class EncryptionService
{
    private $encryption;
    private $keyDerivationRounds = 10000;

    public function __construct()
    {
        $this->encryption = \Config\Services::encrypter();
    }

    /**
     * Encrypt sensitive data with additional authentication
     */
    public function encryptSensitive(string $data, string $context = ''): string
    {
        // Add context to prevent data swapping attacks
        $payload = json_encode([
            'data' => $data,
            'context' => $context,
            'timestamp' => time()
        ]);

        return $this->encryption->encrypt($payload);
    }

    /**
     * Decrypt and verify sensitive data
     */
    public function decryptSensitive(string $encryptedData, string $expectedContext = ''): ?string
    {
        try {
            $decrypted = $this->encryption->decrypt($encryptedData);
            $payload = json_decode($decrypted, true);

            if (!$payload || !isset($payload['data'], $payload['context'])) {
                return null;
            }

            // Verify context matches
            if ($payload['context'] !== $expectedContext) {
                return null;
            }

            // Check age (optional expiry)
            if (isset($payload['timestamp'])) {
                $age = time() - $payload['timestamp'];
                $maxAge = 86400 * 30; // 30 days

                if ($age > $maxAge) {
                    return null; // Expired
                }
            }

            return $payload['data'];

        } catch (EncryptionException $e) {
            log_message('error', 'Decryption failed: ' . $e->getMessage());
            return null;
        }
    }

    /**
     * Generate secure random tokens
     */
    public function generateSecureToken(int $length = 32): string
    {
        return bin2hex(random_bytes($length));
    }

    /**
     * Create time-limited tokens for password resets, etc.
     */
    public function createTimedToken(string $userId, int $expiryMinutes = 60): string
    {
        $payload = [
            'user_id' => $userId,
            'expires' => time() + ($expiryMinutes * 60),
            'nonce' => $this->generateSecureToken(16)
        ];

        return $this->encryptSensitive(json_encode($payload), 'timed_token');
    }

    /**
     * Verify and extract data from timed token
     */
    public function verifyTimedToken(string $token): ?array
    {
        $decrypted = $this->decryptSensitive($token, 'timed_token');

        if (!$decrypted) {
            return null;
        }

        $payload = json_decode($decrypted, true);

        if (!$payload || !isset($payload['expires'], $payload['user_id'])) {
            return null;
        }

        if (time() > $payload['expires']) {
            return null; // Expired
        }

        return $payload;
    }

    /**
     * Hash passwords with salt and stretching
     */
    public function hashPassword(string $password): string
    {
        $options = [
            'cost' => 12, // Increase for stronger security
            'memory_cost' => 65536, // 64 MB for Argon2
            'time_cost' => 4, // 4 iterations for Argon2
            'threads' => 3 // 3 threads for Argon2
        ];

        // Use Argon2ID if available, otherwise bcrypt
        if (defined('PASSWORD_ARGON2ID')) {
            return password_hash($password, PASSWORD_ARGON2ID, $options);
        }

        return password_hash($password, PASSWORD_BCRYPT, ['cost' => $options['cost']]);
    }

    /**
     * Verify password with timing attack protection
     */
    public function verifyPassword(string $password, string $hash): bool
    {
        $start = microtime(true);
        $valid = password_verify($password, $hash);

        // Constant time delay to prevent timing attacks
        $elapsed = microtime(true) - $start;
        $targetTime = 0.1; // 100ms

        if ($elapsed < $targetTime) {
            usleep(($targetTime - $elapsed) * 1000000);
        }

        return $valid;
    }

    /**
     * Derive encryption key from password
     */
    public function deriveKey(string $password, string $salt): string
    {
        return hash_pbkdf2('sha256', $password, $salt, $this->keyDerivationRounds, 32, true);
    }

    /**
     * Secure comparison function
     */
    public function secureCompare(string $known, string $provided): bool
    {
        if (strlen($known) !== strlen($provided)) {
            return false;
        }

        return hash_equals($known, $provided);
    }
}
```

## Session Security

Secure session management prevents session hijacking and fixation attacks.

### Enhanced Session Security

```php
<?php
// app/Config/Session.php

namespace Config;

use CodeIgniter\Config\BaseConfig;

class Session extends BaseConfig
{
    public $driver = 'CodeIgniter\Session\Handlers\DatabaseHandler';
    public $cookieName = 'getitdone_session';
    public $expiration = 7200; // 2 hours
    public $savePath = null;
    public $matchIP = false; // Set to true for enhanced security
    public $timeToUpdate = 300; // 5 minutes
    public $regenerateDestroy = true; // Destroy old session on regenerate

    // Enhanced security settings
    public $cookieDomain = '';
    public $cookiePath = '/';
    public $cookieSecure = true; // Force HTTPS
    public $cookieHTTPOnly = true; // Prevent XSS
    public $cookieSameSite = 'Strict'; // CSRF protection

    // Database settings for session storage
    public $DBGroup = 'default';
    public $table = 'ci_sessions';
}
```

```php
<?php
// app/Services/SessionSecurityService.php

namespace App\Services;

use CodeIgniter\Session\Session;

class SessionSecurityService
{
    private $session;
    private $maxLoginAttempts = 5;
    private $lockoutDuration = 900; // 15 minutes

    public function __construct()
    {
        $this->session = session();
    }

    /**
     * Start secure session with additional checks
     */
    public function startSecureSession(int $userId): void
    {
        // Regenerate session ID to prevent fixation
        $this->session->regenerate(true);

        // Set session data
        $this->session->set([
            'user_id' => $userId,
            'login_time' => time(),
            'ip_address' => request()->getIPAddress(),
            'user_agent' => request()->getUserAgent(),
            'csrf_token' => $this->generateCSRFToken()
        ]);

        // Log successful login
        $this->logSecurityEvent('login_success', [
            'user_id' => $userId,
            'ip_address' => request()->getIPAddress()
        ]);
    }

    /**
     * Validate session integrity
     */
    public function validateSession(): bool
    {
        if (!$this->session->has('user_id')) {
            return false;
        }

        // Check session age
        $loginTime = $this->session->get('login_time');
        if ($loginTime && (time() - $loginTime) > 28800) { // 8 hours
            $this->destroySession();
            return false;
        }

        // Check IP consistency (optional)
        $sessionIP = $this->session->get('ip_address');
        if ($sessionIP && $sessionIP !== request()->getIPAddress()) {
            $this->logSecurityEvent('session_ip_mismatch', [
                'user_id' => $this->session->get('user_id'),
                'session_ip' => $sessionIP,
                'request_ip' => request()->getIPAddress()
            ]);

            // Optionally destroy session on IP mismatch
            // $this->destroySession();
            // return false;
        }

        // Check user agent consistency
        $sessionUA = $this->session->get('user_agent');
        if ($sessionUA && $sessionUA !== request()->getUserAgent()) {
            $this->logSecurityEvent('session_ua_mismatch', [
                'user_id' => $this->session->get('user_id')
            ]);
        }

        return true;
    }

    /**
     * Safely destroy session
     */
    public function destroySession(): void
    {
        $userId = $this->session->get('user_id');

        if ($userId) {
            $this->logSecurityEvent('logout', [
                'user_id' => $userId
            ]);
        }

        $this->session->destroy();
    }

    /**
     * Handle login attempts and lockouts
     */
    public function recordLoginAttempt(string $identifier, bool $success): bool
    {
        $key = "login_attempts:{$identifier}";
        $cache = \Config\Services::cache();

        if ($success) {
            // Clear failed attempts on success
            $cache->delete($key);
            return true;
        }

        // Record failed attempt
        $attempts = $cache->get($key, 0) + 1;
        $cache->save($key, $attempts, $this->lockoutDuration);

        if ($attempts >= $this->maxLoginAttempts) {
            $this->logSecurityEvent('account_lockout', [
                'identifier' => $identifier,
                'attempts' => $attempts
            ]);
            return false;
        }

        return true;
    }

    /**
     * Check if account is locked out
     */
    public function isLockedOut(string $identifier): bool
    {
        $key = "login_attempts:{$identifier}";
        $attempts = \Config\Services::cache()->get($key, 0);

        return $attempts >= $this->maxLoginAttempts;
    }

    /**
     * Generate and validate CSRF tokens
     */
    public function generateCSRFToken(): string
    {
        $token = bin2hex(random_bytes(32));
        $this->session->set('csrf_token', $token);
        return $token;
    }

    public function validateCSRFToken(string $token): bool
    {
        $sessionToken = $this->session->get('csrf_token');
        return $sessionToken && hash_equals($sessionToken, $token);
    }

    /**
     * Log security events
     */
    private function logSecurityEvent(string $event, array $data): void
    {
        $logData = [
            'event' => $event,
            'timestamp' => date('Y-m-d H:i:s'),
            'ip_address' => request()->getIPAddress(),
            'user_agent' => request()->getUserAgent(),
            'data' => $data
        ];

        log_message('info', 'Security Event: ' . json_encode($logData));

        // Optionally store in database for analysis
        $db = \Config\Database::connect();
        $db->table('security_logs')->insert($logData);
    }
}
```

## Database Security

Protecting data at the database level is crucial for comprehensive security.

### Database Security Migration

```php
<?php
// app/Database/Migrations/2024-01-15-150000_CreateSecurityTables.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateSecurityTables extends Migration
{
    public function up()
    {
        // Security logs table
        $this->forge->addField([
            'id' => [
                'type' => 'INT',
                'unsigned' => true,
                'auto_increment' => true
            ],
            'event' => [
                'type' => 'VARCHAR',
                'constraint' => 100,
                'null' => false
            ],
            'user_id' => [
                'type' => 'INT',
                'unsigned' => true,
                'null' => true
            ],
            'ip_address' => [
                'type' => 'VARCHAR',
                'constraint' => 45,
                'null' => true
            ],
            'user_agent' => [
                'type' => 'TEXT',
                'null' => true
            ],
            'data' => [
                'type' => 'JSON',
                'null' => true
            ],
            'created_at' => [
                'type' => 'TIMESTAMP',
                'null' => false,
                'default' => 'CURRENT_TIMESTAMP'
            ]
        ]);

        $this->forge->addKey('id', true);
        $this->forge->addKey(['event', 'created_at']);
        $this->forge->addKey('user_id');
        $this->forge->addKey('ip_address');
        $this->forge->createTable('security_logs');

        // Failed login attempts table
        $this->forge->addField([
            'id' => [
                'type' => 'INT',
                'unsigned' => true,
                'auto_increment' => true
            ],
            'identifier' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
                'null' => false
            ],
            'ip_address' => [
                'type' => 'VARCHAR',
                'constraint' => 45,
                'null' => false
            ],
            'attempts' => [
                'type' => 'INT',
                'unsigned' => true,
                'default' => 1
            ],
            'last_attempt' => [
                'type' => 'TIMESTAMP',
                'null' => false,
                'default' => 'CURRENT_TIMESTAMP'
            ],
            'created_at' => [
                'type' => 'TIMESTAMP',
                'null' => false,
                'default' => 'CURRENT_TIMESTAMP'
            ]
        ]);

        $this->forge->addKey('id', true);
        $this->forge->addKey('identifier');
        $this->forge->addKey(['identifier', 'ip_address']);
        $this->forge->createTable('failed_login_attempts');

        // API access tokens table
        $this->forge->addField([
            'id' => [
                'type' => 'INT',
                'unsigned' => true,
                'auto_increment' => true
            ],
            'user_id' => [
                'type' => 'INT',
                'unsigned' => true,
                'null' => false
            ],
            'token_hash' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
                'null' => false
            ],
            'name' => [
                'type' => 'VARCHAR',
                'constraint' => 100,
                'null' => false
            ],
            'scopes' => [
                'type' => 'JSON',
                'null' => true
            ],
            'last_used' => [
                'type' => 'TIMESTAMP',
                'null' => true
            ],
            'expires_at' => [
                'type' => 'TIMESTAMP',
                'null' => true
            ],
            'created_at' => [
                'type' => 'TIMESTAMP',
                'null' => false,
                'default' => 'CURRENT_TIMESTAMP'
            ]
        ]);

        $this->forge->addKey('id', true);
        $this->forge->addKey('user_id');
        $this->forge->addKey('token_hash');
        $this->forge->addForeignKey('user_id', 'users', 'id', 'CASCADE', 'CASCADE');
        $this->forge->createTable('api_tokens');

        // Add security columns to users table
        $this->forge->addColumn('users', [
            'failed_login_attempts' => [
                'type' => 'INT',
                'unsigned' => true,
                'default' => 0,
                'after' => 'password'
            ],
            'locked_until' => [
                'type' => 'TIMESTAMP',
                'null' => true,
                'after' => 'failed_login_attempts'
            ],
            'password_changed_at' => [
                'type' => 'TIMESTAMP',
                'null' => true,
                'after' => 'locked_until'
            ],
            'require_password_change' => [
                'type' => 'TINYINT',
                'constraint' => 1,
                'default' => 0,
                'after' => 'password_changed_at'
            ]
        ]);
    }

    public function down()
    {
        $this->forge->dropTable('api_tokens');
        $this->forge->dropTable('failed_login_attempts');
        $this->forge->dropTable('security_logs');

        $this->forge->dropColumn('users', [
            'failed_login_attempts',
            'locked_until',
            'password_changed_at',
            'require_password_change'
        ]);
    }
}
```

### Secure Database Access Service

```php
<?php
// app/Services/SecureDatabaseService.php

namespace App\Services;

use CodeIgniter\Database\BaseConnection;

class SecureDatabaseService
{
    private $db;
    private $auditLog;

    public function __construct()
    {
        $this->db = \Config\Database::connect();
        $this->auditLog = new AuditLogService();
    }

    /**
     * Execute parameterized query with logging
     */
    public function secureQuery(string $sql, array $params = [], string $operation = 'SELECT'): \CodeIgniter\Database\BaseResult
    {
        // Log the query attempt
        $this->auditLog->logDatabaseAccess([
            'operation' => $operation,
            'table' => $this->extractTableName($sql),
            'user_id' => auth()->id(),
            'ip_address' => request()->getIPAddress()
        ]);

        // Execute with parameters to prevent SQL injection
        return $this->db->query($sql, $params);
    }

    /**
     * Secure data retrieval with field masking
     */
    public function getSecureData(string $table, array $conditions = [], array $sensitiveFields = []): array
    {
        $builder = $this->db->table($table);

        foreach ($conditions as $field => $value) {
            $builder->where($field, $value);
        }

        $results = $builder->get()->getResultArray();

        // Mask sensitive fields based on user permissions
        if (!empty($sensitiveFields) && !$this->hasAccessToSensitiveData()) {
            $results = $this->maskSensitiveData($results, $sensitiveFields);
        }

        return $results;
    }

    /**
     * Secure data insertion with validation
     */
    public function insertSecure(string $table, array $data): bool
    {
        // Validate data before insertion
        $validatedData = $this->validateAndSanitize($data, $table);

        if (!$validatedData) {
            return false;
        }

        // Add audit fields
        $validatedData['created_by'] = auth()->id();
        $validatedData['created_at'] = date('Y-m-d H:i:s');

        $result = $this->db->table($table)->insert($validatedData);

        if ($result) {
            $this->auditLog->logDataChange('INSERT', $table, null, $validatedData);
        }

        return $result;
    }

    /**
     * Secure data update with change tracking
     */
    public function updateSecure(string $table, array $data, array $conditions): bool
    {
        // Get original data for audit trail
        $originalData = $this->getSecureData($table, $conditions);

        // Validate new data
        $validatedData = $this->validateAndSanitize($data, $table);

        if (!$validatedData) {
            return false;
        }

        // Add audit fields
        $validatedData['updated_by'] = auth()->id();
        $validatedData['updated_at'] = date('Y-m-d H:i:s');

        $builder = $this->db->table($table);
        foreach ($conditions as $field => $value) {
            $builder->where($field, $value);
        }

        $result = $builder->update($validatedData);

        if ($result) {
            $this->auditLog->logDataChange('UPDATE', $table, $originalData, $validatedData);
        }

        return $result;
    }

    /**
     * Secure soft delete
     */
    public function deleteSecure(string $table, array $conditions): bool
    {
        // Get data before deletion
        $originalData = $this->getSecureData($table, $conditions);

        if (empty($originalData)) {
            return false;
        }

        // Soft delete if column exists
        if ($this->hasColumn($table, 'deleted_at')) {
            $result = $this->updateSecure($table, [
                'deleted_at' => date('Y-m-d H:i:s'),
                'deleted_by' => auth()->id()
            ], $conditions);
        } else {
            // Hard delete with audit
            $builder = $this->db->table($table);
            foreach ($conditions as $field => $value) {
                $builder->where($field, $value);
            }
            $result = $builder->delete();
        }

        if ($result) {
            $this->auditLog->logDataChange('DELETE', $table, $originalData, null);
        }

        return $result;
    }

    /**
     * Check if user has access to sensitive data
     */
    private function hasAccessToSensitiveData(): bool
    {
        $user = auth()->user();
        return $user && in_array($user->role, ['admin', 'manager']);
    }

    /**
     * Mask sensitive data fields
     */
    private function maskSensitiveData(array $data, array $sensitiveFields): array
    {
        foreach ($data as &$row) {
            foreach ($sensitiveFields as $field) {
                if (isset($row[$field])) {
                    $row[$field] = $this->maskField($row[$field], $field);
                }
            }
        }

        return $data;
    }

    /**
     * Mask individual field based on type
     */
    private function maskField(string $value, string $fieldType): string
    {
        return match ($fieldType) {
            'email' => $this->maskEmail($value),
            'phone' => $this->maskPhone($value),
            'ssn', 'credit_card' => str_repeat('*', strlen($value) - 4) . substr($value, -4),
            default => str_repeat('*', strlen($value))
        };
    }

    private function maskEmail(string $email): string
    {
        $parts = explode('@', $email);
        if (count($parts) !== 2) return $email;

        $username = $parts[0];
        $domain = $parts[1];

        $maskedUsername = substr($username, 0, 2) . str_repeat('*', strlen($username) - 2);
        return $maskedUsername . '@' . $domain;
    }

    private function maskPhone(string $phone): string
    {
        $clean = preg_replace('/[^0-9]/', '', $phone);
        if (strlen($clean) >= 10) {
            return str_repeat('*', strlen($clean) - 4) . substr($clean, -4);
        }
        return str_repeat('*', strlen($phone));
    }

    private function validateAndSanitize(array $data, string $table): ?array
    {
        // Implementation would depend on your validation rules
        // This is a simplified version
        $validationService = new InputValidationService();

        $rules = $this->getValidationRules($table);
        return $validationService->sanitizeDbInput($data, $rules);
    }

    private function getValidationRules(string $table): array
    {
        // Define validation rules per table
        $rules = [
            'users' => [
                'email' => ['type' => 'email', 'max_length' => 255],
                'name' => ['type' => 'string', 'max_length' => 100, 'sanitize' => ['trim', 'escape_html']],
                'password' => ['type' => 'string', 'max_length' => 255]
            ],
            'tasks' => [
                'title' => ['type' => 'string', 'max_length' => 255, 'sanitize' => ['trim', 'escape_html']],
                'description' => ['type' => 'string', 'sanitize' => ['trim']],
                'priority' => ['type' => 'int']
            ]
        ];

        return $rules[$table] ?? [];
    }

    private function hasColumn(string $table, string $column): bool
    {
        $fields = $this->db->getFieldNames($table);
        return in_array($column, $fields);
    }

    private function extractTableName(string $sql): string
    {
        // Simple regex to extract table name - could be improved
        if (preg_match('/(?:FROM|INTO|UPDATE|JOIN)\s+`?(\w+)`?/i', $sql, $matches)) {
            return $matches[1];
        }
        return 'unknown';
    }
}
```

## Security Monitoring and Alerting

Continuous monitoring helps detect and respond to security threats quickly.

### Security Monitoring Service

```php
<?php
// app/Services/SecurityMonitoringService.php

namespace App\Services;

class SecurityMonitoringService
{
    private $alertThresholds = [
        'failed_logins' => 10, // per hour
        'suspicious_ips' => 5,  // per hour
        'file_uploads' => 100,  // per hour
        'api_errors' => 50      // per hour
    ];

    private $cache;
    private $notificationService;

    public function __construct()
    {
        $this->cache = \Config\Services::cache();
        $this->notificationService = new NotificationService();
    }

    /**
     * Monitor security events in real-time
     */
    public function monitorSecurityEvent(string $event, array $data): void
    {
        // Record the event
        $this->recordEvent($event, $data);

        // Check for suspicious patterns
        $this->checkSuspiciousActivity($event, $data);

        // Update metrics
        $this->updateSecurityMetrics($event, $data);

        // Generate alerts if thresholds exceeded
        $this->checkAlertThresholds($event, $data);
    }

    /**
     * Check for suspicious activity patterns
     */
    private function checkSuspiciousActivity(string $event, array $data): void
    {
        switch ($event) {
            case 'login_failed':
                $this->checkBruteForceAttempt($data);
                break;

            case 'multiple_sessions':
                $this->checkSessionAnomalies($data);
                break;

            case 'unusual_api_access':
                $this->checkAPIAnomalies($data);
                break;

            case 'file_upload':
                $this->checkUploadAnomalies($data);
                break;
        }
    }

    /**
     * Detect brute force attacks
     */
    private function checkBruteForceAttempt(array $data): void
    {
        $ip = $data['ip_address'] ?? '';
        if (empty($ip)) return;

        $key = "failed_logins:{$ip}";
        $failures = $this->cache->get($key, 0) + 1;
        $this->cache->save($key, $failures, 3600); // 1 hour

        if ($failures >= 5) {
            // Temporary IP block
            $this->blockIP($ip, 'Brute force attempt detected');

            // Send alert
            $this->sendSecurityAlert('brute_force_detected', [
                'ip_address' => $ip,
                'failure_count' => $failures,
                'action' => 'IP temporarily blocked'
            ]);
        }
    }

    /**
     * Block suspicious IP addresses
     */
    private function blockIP(string $ip, string $reason): void
    {
        $blockKey = "blocked_ip:{$ip}";
        $blockData = [
            'reason' => $reason,
            'blocked_at' => time(),
            'expires_at' => time() + 3600 // 1 hour block
        ];

        $this->cache->save($blockKey, json_encode($blockData), 3600);

        // Log the block
        log_message('warning', "IP {$ip} blocked: {$reason}");
    }

    /**
     * Check if IP is blocked
     */
    public function isIPBlocked(string $ip): bool
    {
        $blockKey = "blocked_ip:{$ip}";
        $blockData = $this->cache->get($blockKey);

        if (!$blockData) {
            return false;
        }

        $data = json_decode($blockData, true);
        return time() < $data['expires_at'];
    }

    /**
     * Monitor session anomalies
     */
    private function checkSessionAnomalies(array $data): void
    {
        $userId = $data['user_id'] ?? null;
        if (!$userId) return;

        // Check for concurrent sessions from different locations
        $sessionsKey = "user_sessions:{$userId}";
        $sessions = $this->cache->get($sessionsKey, []);

        $currentIP = $data['ip_address'] ?? '';
        $sessions[$currentIP] = time();

        // Clean old sessions
        $sessions = array_filter($sessions, fn($time) => time() - $time < 3600);

        if (count($sessions) > 3) {
            $this->sendSecurityAlert('multiple_concurrent_sessions', [
                'user_id' => $userId,
                'session_count' => count($sessions),
                'ip_addresses' => array_keys($sessions)
            ]);
        }

        $this->cache->save($sessionsKey, $sessions, 3600);
    }

    /**
     * Update security metrics
     */
    private function updateSecurityMetrics(string $event, array $data): void
    {
        $hour = date('Y-m-d-H');
        $metricKey = "security_metrics:{$event}:{$hour}";

        $current = $this->cache->get($metricKey, 0);
        $this->cache->save($metricKey, $current + 1, 3600);
    }

    /**
     * Check alert thresholds
     */
    private function checkAlertThresholds(string $event, array $data): void
    {
        $hour = date('Y-m-d-H');
        $metricKey = "security_metrics:{$event}:{$hour}";
        $count = $this->cache->get($metricKey, 0);

        $threshold = $this->alertThresholds[$event] ?? 100;

        if ($count >= $threshold) {
            $this->sendSecurityAlert('threshold_exceeded', [
                'event' => $event,
                'count' => $count,
                'threshold' => $threshold,
                'hour' => $hour
            ]);
        }
    }

    /**
     * Send security alert
     */
    private function sendSecurityAlert(string $alertType, array $data): void
    {
        $alertData = [
            'type' => $alertType,
            'severity' => $this->getAlertSeverity($alertType),
            'timestamp' => date('Y-m-d H:i:s'),
            'data' => $data
        ];

        // Log the alert
        log_message('error', "Security Alert: " . json_encode($alertData));

        // Send notification to security team
        $this->notificationService->sendSecurityAlert($alertData);

        // Store in database for analysis
        $db = \Config\Database::connect();
        $db->table('security_alerts')->insert($alertData);
    }

    /**
     * Get alert severity level
     */
    private function getAlertSeverity(string $alertType): string
    {
        return match ($alertType) {
            'brute_force_detected' => 'high',
            'sql_injection_attempt' => 'critical',
            'xss_attempt' => 'medium',
            'multiple_concurrent_sessions' => 'medium',
            'threshold_exceeded' => 'low',
            default => 'medium'
        };
    }

    /**
     * Generate security report
     */
    public function generateSecurityReport(int $days = 7): array
    {
        $db = \Config\Database::connect();
        $startDate = date('Y-m-d', strtotime("-{$days} days"));

        // Get security events summary
        $events = $db->query("
            SELECT event, COUNT(*) as count, DATE(created_at) as date
            FROM security_logs
            WHERE created_at >= ?
            GROUP BY event, DATE(created_at)
            ORDER BY date DESC, count DESC
        ", [$startDate])->getResultArray();

        // Get top suspicious IPs
        $suspiciousIPs = $db->query("
            SELECT ip_address, COUNT(*) as incidents
            FROM security_logs
            WHERE created_at >= ?
            AND event IN ('login_failed', 'sql_injection_attempt', 'xss_attempt')
            GROUP BY ip_address
            ORDER BY incidents DESC
            LIMIT 10
        ", [$startDate])->getResultArray();

        // Get alerts summary
        $alerts = $db->query("
            SELECT type, severity, COUNT(*) as count
            FROM security_alerts
            WHERE created_at >= ?
            GROUP BY type, severity
            ORDER BY count DESC
        ", [$startDate])->getResultArray();

        return [
            'period' => "{$days} days",
            'events' => $events,
            'suspicious_ips' => $suspiciousIPs,
            'alerts' => $alerts,
            'recommendations' => $this->generateRecommendations($events, $alerts)
        ];
    }

    /**
     * Generate security recommendations
     */
    private function generateRecommendations(array $events, array $alerts): array
    {
        $recommendations = [];

        // Analyze events for recommendations
        foreach ($events as $event) {
            if ($event['event'] === 'login_failed' && $event['count'] > 50) {
                $recommendations[] = "Consider implementing CAPTCHA after multiple failed login attempts";
            }

            if ($event['event'] === 'sql_injection_attempt' && $event['count'] > 0) {
                $recommendations[] = "Review and audit all database queries for SQL injection vulnerabilities";
            }
        }

        // Add general recommendations
        $recommendations[] = "Regularly update all dependencies and frameworks";
        $recommendations[] = "Enable and review security logs daily";
        $recommendations[] = "Implement Web Application Firewall (WAF) for additional protection";

        return array_unique($recommendations);
    }

    /**
     * Record security event in log
     */
    private function recordEvent(string $event, array $data): void
    {
        $logEntry = [
            'event' => $event,
            'user_id' => auth()->id(),
            'ip_address' => request()->getIPAddress(),
            'user_agent' => request()->getUserAgent(),
            'data' => json_encode($data),
            'created_at' => date('Y-m-d H:i:s')
        ];

        $db = \Config\Database::connect();
        $db->table('security_logs')->insert($logEntry);
    }
}
```

## Security Testing and Validation

Regular security testing ensures your defenses remain effective.

### Security Testing Commands

```php
<?php
// app/Commands/SecurityAudit.php

namespace App\Commands;

use CodeIgniter\CLI\BaseCommand;
use CodeIgniter\CLI\CLI;

class SecurityAudit extends BaseCommand
{
    protected $group = 'Security';
    protected $name = 'security:audit';
    protected $description = 'Run comprehensive security audit';

    public function run(array $params)
    {
        CLI::write('Starting Security Audit...', 'yellow');

        $this->checkFilePermissions();
        $this->checkConfiguration();
        $this->checkDependencies();
        $this->checkDatabase();
        $this->checkLogs();

        CLI::write('Security audit completed.', 'green');
    }

    private function checkFilePermissions(): void
    {
        CLI::write('Checking file permissions...', 'blue');

        $criticalPaths = [
            APPPATH . 'Config/',
            WRITEPATH,
            ROOTPATH . '.env'
        ];

        foreach ($criticalPaths as $path) {
            if (file_exists($path)) {
                $perms = fileperms($path);
                if ($perms & 0x0004) { // World readable
                    CLI::write("WARNING: {$path} is world-readable", 'red');
                } else {
                    CLI::write("OK: {$path} permissions secure", 'green');
                }
            }
        }
    }

    private function checkConfiguration(): void
    {
        CLI::write('Checking configuration security...', 'blue');

        // Check environment
        if (ENVIRONMENT === 'production') {
            CLI::write('OK: Environment set to production', 'green');
        } else {
            CLI::write('WARNING: Environment not set to production', 'red');
        }

        // Check encryption key
        $key = env('encryption.key');
        if (empty($key)) {
            CLI::write('ERROR: Encryption key not set', 'red');
        } else {
            CLI::write('OK: Encryption key configured', 'green');
        }

        // Check database credentials
        if (env('database.default.password') === '') {
            CLI::write('WARNING: Database password is empty', 'red');
        }
    }

    private function checkDependencies(): void
    {
        CLI::write('Checking dependencies...', 'blue');

        if (file_exists(ROOTPATH . 'composer.lock')) {
            $composer = json_decode(file_get_contents(ROOTPATH . 'composer.lock'), true);
            $packages = $composer['packages'] ?? [];

            $vulnerablePackages = $this->checkVulnerabilities($packages);

            if (empty($vulnerablePackages)) {
                CLI::write('OK: No known vulnerabilities in dependencies', 'green');
            } else {
                foreach ($vulnerablePackages as $package) {
                    CLI::write("WARNING: {$package} has known vulnerabilities", 'red');
                }
            }
        }
    }

    private function checkVulnerabilities(array $packages): array
    {
        // This would integrate with vulnerability databases
        // For now, just check for very old versions
        $vulnerable = [];

        foreach ($packages as $package) {
            $name = $package['name'];
            $version = $package['version'];

            // Example: flag packages older than 2 years
            if (isset($package['time'])) {
                $packageTime = strtotime($package['time']);
                $twoYearsAgo = strtotime('-2 years');

                if ($packageTime < $twoYearsAgo) {
                    $vulnerable[] = "{$name}:{$version} (very old)";
                }
            }
        }

        return $vulnerable;
    }

    private function checkDatabase(): void
    {
        CLI::write('Checking database security...', 'blue');

        $db = \Config\Database::connect();

        // Check for default passwords
        try {
            $result = $db->query("SELECT user, host FROM mysql.user WHERE authentication_string = ''");
            if ($result->getNumRows() > 0) {
                CLI::write('WARNING: Database users with empty passwords found', 'red');
            } else {
                CLI::write('OK: No empty password database users', 'green');
            }
        } catch (\Exception $e) {
            CLI::write('INFO: Cannot check database user passwords (insufficient privileges)', 'yellow');
        }

        // Check SSL connection
        try {
            $result = $db->query("SHOW STATUS LIKE 'Ssl_cipher'");
            $ssl = $result->getRowArray();

            if (!empty($ssl['Value'])) {
                CLI::write('OK: Database connection uses SSL', 'green');
            } else {
                CLI::write('WARNING: Database connection not using SSL', 'red');
            }
        } catch (\Exception $e) {
            CLI::write('INFO: Cannot check SSL status', 'yellow');
        }
    }

    private function checkLogs(): void
    {
        CLI::write('Checking security logs...', 'blue');

        $logPath = WRITEPATH . 'logs/';
        if (is_dir($logPath)) {
            $files = scandir($logPath);
            $recentLogs = array_filter($files, function($file) use ($logPath) {
                return is_file($logPath . $file) &&
                       filemtime($logPath . $file) > strtotime('-24 hours');
            });

            if (empty($recentLogs)) {
                CLI::write('WARNING: No recent log files found', 'red');
            } else {
                CLI::write('OK: Recent log files present', 'green');

                // Check for security events
                foreach ($recentLogs as $logFile) {
                    $content = file_get_contents($logPath . $logFile);
                    $securityEvents = substr_count($content, 'Security Event:');

                    if ($securityEvents > 0) {
                        CLI::write("INFO: {$securityEvents} security events in {$logFile}", 'yellow');
                    }
                }
            }
        }
    }
}
```

## Summary

Security hardening is an ongoing process that requires vigilance and continuous improvement. The comprehensive security measures we've implemented include:

1. **Input Validation**: Advanced sanitization and validation services
2. **Security Headers**: Comprehensive HTTP security headers
3. **Rate Limiting**: Protection against DDoS and brute force attacks
4. **Cryptographic Security**: Strong encryption and password hashing
5. **Session Security**: Secure session management with integrity checks
6. **Database Security**: Secure data access with audit trails
7. **Security Monitoring**: Real-time threat detection and alerting
8. **Security Testing**: Automated security audits and vulnerability checks

These security measures work together to create a robust defense-in-depth strategy that protects your application from a wide range of threats.

## Key Takeaways

- Security is a layered approach requiring multiple defensive strategies
- Input validation and sanitization are your first line of defense
- Proper cryptography protects data both in transit and at rest
- Security monitoring enables rapid threat detection and response
- Regular security audits help identify and fix vulnerabilities
- Security headers provide essential browser-level protection
- Database security ensures data integrity and access control

In the next chapter, we'll explore performance optimization techniques that ensure your secure application also performs efficiently under load.

## Exercises

1. Implement additional security headers for your specific use case
2. Create custom validation rules for your application's data types
3. Set up automated security scanning in your CI/CD pipeline
4. Implement two-factor authentication using TOTP
5. Create a security incident response plan
6. Set up intrusion detection using log analysis
7. Implement API rate limiting with user-specific quotas
8. Create automated security testing scripts