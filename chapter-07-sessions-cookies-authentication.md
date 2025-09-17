# Chapter 7: Sessions, Cookies, and Authentication - Remembering Your Users

## The Stateless Web Problem

HTTP is stateless. Each request to your server is like meeting someone with amnesia—they have no memory of your previous interactions. You log in, click a link, and the server says, "Who are you again?" This is where sessions and cookies come in. They're the Post-it notes of the web, helping servers remember who you are between page loads.

Authentication is where many developers make their biggest security mistakes. Get this wrong, and you're not just letting users down—you're potentially exposing their data to the world. But get it right, and you've built the foundation for every feature that requires "knowing" your user.

## Cookies: The Client-Side Memory

Cookies are small pieces of data stored on the user's computer. Think of them as name tags that users wear when visiting your site.

### Setting Cookies

```php
<?php
// Basic cookie
setcookie('username', 'john_doe', time() + 3600); // Expires in 1 hour

// Cookie with all parameters
setcookie(
    'preferences',                  // Name
    json_encode(['theme' => 'dark']), // Value (string only!)
    time() + (86400 * 30),          // Expires in 30 days
    '/',                            // Path (available to entire domain)
    'example.com',                  // Domain
    true,                           // Secure (HTTPS only)
    true                            // HttpOnly (not accessible via JavaScript)
);

// IMPORTANT: Cookies must be set before ANY output
// This won't work:
echo "Hello!";
setcookie('test', 'value'); // Warning: Cannot modify header information

// This will work:
setcookie('test', 'value');
echo "Hello!";
?>
```

### Reading Cookies

```php
<?php
// Check if cookie exists
if (isset($_COOKIE['username'])) {
    echo "Welcome back, " . $_COOKIE['username'];
} else {
    echo "Welcome, new visitor!";
}

// With default value
$theme = $_COOKIE['theme'] ?? 'light';

// Decode JSON cookie
$preferences = isset($_COOKIE['preferences'])
    ? json_decode($_COOKIE['preferences'], true)
    : [];
?>
```

### Deleting Cookies

```php
<?php
// To delete a cookie, set it with past expiration
setcookie('username', '', time() - 3600);

// Or unset from $_COOKIE array (current request only)
unset($_COOKIE['username']);

// Best practice: do both
setcookie('username', '', time() - 3600);
unset($_COOKIE['username']);
?>
```

### Cookie Security Considerations

```php
<?php
// Secure cookie class
class SecureCookie {
    private $secret_key;

    public function __construct($secret_key) {
        $this->secret_key = $secret_key;
    }

    public function set($name, $value, $expires = 0) {
        // Sign the cookie value
        $data = base64_encode(json_encode($value));
        $signature = hash_hmac('sha256', $data, $this->secret_key);
        $signed_value = $signature . '.' . $data;

        return setcookie(
            $name,
            $signed_value,
            $expires,
            '/',
            '',
            isset($_SERVER['HTTPS']), // Secure if using HTTPS
            true  // HttpOnly
        );
    }

    public function get($name) {
        if (!isset($_COOKIE[$name])) {
            return null;
        }

        $parts = explode('.', $_COOKIE[$name], 2);
        if (count($parts) !== 2) {
            return null; // Invalid format
        }

        [$signature, $data] = $parts;

        // Verify signature
        $expected_signature = hash_hmac('sha256', $data, $this->secret_key);
        if (!hash_equals($expected_signature, $signature)) {
            return null; // Tampered cookie
        }

        return json_decode(base64_decode($data), true);
    }

    public function delete($name) {
        setcookie($name, '', time() - 3600, '/');
        unset($_COOKIE[$name]);
    }
}

// Usage
$cookie = new SecureCookie('your-secret-key-here');
$cookie->set('user_prefs', ['theme' => 'dark', 'language' => 'en'], time() + 86400);
$prefs = $cookie->get('user_prefs');
?>
```

## Sessions: Server-Side State Management

Sessions store data on the server, with only a session ID stored in a cookie on the client. This is more secure than cookies for sensitive data.

### Basic Session Usage

```php
<?php
// Start session (must be before any output)
session_start();

// Set session variables
$_SESSION['user_id'] = 123;
$_SESSION['username'] = 'john_doe';
$_SESSION['logged_in'] = true;

// Read session variables
if (isset($_SESSION['logged_in']) && $_SESSION['logged_in'] === true) {
    echo "Welcome, " . $_SESSION['username'];
}

// Remove specific session variable
unset($_SESSION['username']);

// Destroy entire session
session_destroy();

// Note: session_destroy() doesn't unset $_SESSION
// For complete cleanup:
session_start();
$_SESSION = array(); // Clear session array
session_destroy();    // Destroy session file
setcookie(session_name(), '', time() - 3600, '/'); // Delete session cookie
?>
```

### Session Configuration

```php
<?php
// Configure before session_start()
ini_set('session.cookie_lifetime', 0);    // Session cookie (expires on browser close)
ini_set('session.gc_maxlifetime', 3600);  // Server-side session lifetime
ini_set('session.use_only_cookies', 1);   // Don't use URL parameters
ini_set('session.use_strict_mode', 1);    // Reject uninitialized session IDs
ini_set('session.cookie_httponly', 1);    // Not accessible via JavaScript
ini_set('session.cookie_secure', 1);      // HTTPS only
ini_set('session.cookie_samesite', 'Strict'); // CSRF protection

// Custom session save path
ini_set('session.save_path', '/tmp/sessions');

// Or use session_set_cookie_params()
session_set_cookie_params([
    'lifetime' => 0,
    'path' => '/',
    'domain' => '.example.com',
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Strict'
]);

session_start();
?>
```

### Session Security

```php
<?php
// Session hijacking prevention
class SecureSession {
    public static function start() {
        // Set secure session parameters
        session_set_cookie_params([
            'lifetime' => 0,
            'path' => '/',
            'secure' => isset($_SERVER['HTTPS']),
            'httponly' => true,
            'samesite' => 'Strict'
        ]);

        session_start();

        // Regenerate session ID periodically
        if (!isset($_SESSION['last_regeneration'])) {
            self::regenerate();
        } elseif (time() - $_SESSION['last_regeneration'] > 300) { // 5 minutes
            self::regenerate();
        }

        // Check for session hijacking
        if (isset($_SESSION['user_agent'])) {
            if ($_SESSION['user_agent'] !== $_SERVER['HTTP_USER_AGENT']) {
                // Possible hijacking attempt
                self::destroy();
                throw new Exception('Session security violation');
            }
        } else {
            $_SESSION['user_agent'] = $_SERVER['HTTP_USER_AGENT'];
        }

        // Store IP address (optional, can cause issues with mobile users)
        if (isset($_SESSION['ip_address'])) {
            if ($_SESSION['ip_address'] !== $_SERVER['REMOTE_ADDR']) {
                // IP changed - could be legitimate or hijacking
                // You might want to re-authenticate instead of destroying
            }
        } else {
            $_SESSION['ip_address'] = $_SERVER['REMOTE_ADDR'];
        }
    }

    public static function regenerate() {
        session_regenerate_id(true); // Delete old session file
        $_SESSION['last_regeneration'] = time();
    }

    public static function destroy() {
        $_SESSION = array();

        if (ini_get("session.use_cookies")) {
            $params = session_get_cookie_params();
            setcookie(session_name(), '', time() - 42000,
                $params["path"], $params["domain"],
                $params["secure"], $params["httponly"]
            );
        }

        session_destroy();
    }
}

// Usage
SecureSession::start();
?>
```

## Building a Complete Authentication System

Let's build a production-ready authentication system:

### Database Schema

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    email_verified BOOLEAN DEFAULT FALSE,
    verification_token VARCHAR(64),
    reset_token VARCHAR(64),
    reset_token_expires DATETIME,
    failed_attempts INT DEFAULT 0,
    locked_until DATETIME,
    two_factor_secret VARCHAR(32),
    remember_token VARCHAR(64),
    last_login DATETIME,
    INDEX idx_email (email),
    INDEX idx_username (username),
    INDEX idx_verification_token (verification_token),
    INDEX idx_reset_token (reset_token),
    INDEX idx_remember_token (remember_token)
);

CREATE TABLE login_attempts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255),
    ip_address VARCHAR(45),
    attempted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    success BOOLEAN DEFAULT FALSE,
    INDEX idx_email_ip (email, ip_address),
    INDEX idx_attempted_at (attempted_at)
);

CREATE TABLE sessions (
    id VARCHAR(128) PRIMARY KEY,
    user_id INT,
    ip_address VARCHAR(45),
    user_agent TEXT,
    payload TEXT,
    last_activity INT,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_id (user_id),
    INDEX idx_last_activity (last_activity)
);
```

### The Authentication Class

```php
<?php
class Authentication {
    private $db;
    private $max_attempts = 5;
    private $lockout_time = 900; // 15 minutes

    public function __construct(PDO $db) {
        $this->db = $db;
    }

    public function register($username, $email, $password) {
        // Validate input
        $errors = [];

        if (strlen($username) < 3 || strlen($username) > 50) {
            $errors[] = 'Username must be between 3 and 50 characters';
        }

        if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
            $errors[] = 'Invalid email address';
        }

        if (strlen($password) < 8) {
            $errors[] = 'Password must be at least 8 characters';
        }

        if (!empty($errors)) {
            return ['success' => false, 'errors' => $errors];
        }

        // Check if user exists
        $stmt = $this->db->prepare('SELECT id FROM users WHERE username = ? OR email = ?');
        $stmt->execute([$username, $email]);

        if ($stmt->fetch()) {
            return ['success' => false, 'errors' => ['Username or email already exists']];
        }

        // Create user
        $password_hash = password_hash($password, PASSWORD_DEFAULT);
        $verification_token = bin2hex(random_bytes(32));

        $stmt = $this->db->prepare('
            INSERT INTO users (username, email, password_hash, verification_token)
            VALUES (?, ?, ?, ?)
        ');

        try {
            $stmt->execute([$username, $email, $password_hash, $verification_token]);
            $user_id = $this->db->lastInsertId();

            // Send verification email
            $this->sendVerificationEmail($email, $verification_token);

            return [
                'success' => true,
                'user_id' => $user_id,
                'message' => 'Registration successful. Please check your email to verify your account.'
            ];
        } catch (PDOException $e) {
            return ['success' => false, 'errors' => ['Registration failed']];
        }
    }

    public function login($email, $password, $remember = false) {
        // Check if account is locked
        if ($this->isAccountLocked($email)) {
            $this->logLoginAttempt($email, false);
            return ['success' => false, 'error' => 'Account is locked. Please try again later.'];
        }

        // Get user
        $stmt = $this->db->prepare('
            SELECT id, username, password_hash, email_verified, two_factor_secret
            FROM users
            WHERE email = ?
        ');
        $stmt->execute([$email]);
        $user = $stmt->fetch(PDO::FETCH_ASSOC);

        if (!$user || !password_verify($password, $user['password_hash'])) {
            $this->handleFailedLogin($email);
            return ['success' => false, 'error' => 'Invalid email or password'];
        }

        if (!$user['email_verified']) {
            return ['success' => false, 'error' => 'Please verify your email before logging in'];
        }

        // Check if password needs rehashing
        if (password_needs_rehash($user['password_hash'], PASSWORD_DEFAULT)) {
            $new_hash = password_hash($password, PASSWORD_DEFAULT);
            $stmt = $this->db->prepare('UPDATE users SET password_hash = ? WHERE id = ?');
            $stmt->execute([$new_hash, $user['id']]);
        }

        // Handle two-factor authentication
        if ($user['two_factor_secret']) {
            $_SESSION['pending_2fa'] = $user['id'];
            return ['success' => false, 'requires_2fa' => true];
        }

        // Successful login
        $this->createSession($user['id'], $user['username']);

        // Handle remember me
        if ($remember) {
            $this->createRememberToken($user['id']);
        }

        // Update last login
        $stmt = $this->db->prepare('UPDATE users SET last_login = NOW(), failed_attempts = 0 WHERE id = ?');
        $stmt->execute([$user['id']]);

        $this->logLoginAttempt($email, true);

        return ['success' => true, 'user_id' => $user['id']];
    }

    public function logout() {
        // Clear remember token
        if (isset($_COOKIE['remember_token'])) {
            $this->clearRememberToken($_COOKIE['remember_token']);
        }

        // Destroy session
        SecureSession::destroy();

        return true;
    }

    public function verifyEmail($token) {
        $stmt = $this->db->prepare('
            SELECT id FROM users
            WHERE verification_token = ? AND email_verified = 0
        ');
        $stmt->execute([$token]);
        $user = $stmt->fetch();

        if (!$user) {
            return false;
        }

        $stmt = $this->db->prepare('
            UPDATE users
            SET email_verified = 1, verification_token = NULL
            WHERE id = ?
        ');
        $stmt->execute([$user['id']]);

        return true;
    }

    public function requestPasswordReset($email) {
        $stmt = $this->db->prepare('SELECT id FROM users WHERE email = ?');
        $stmt->execute([$email]);
        $user = $stmt->fetch();

        if (!$user) {
            // Don't reveal if email exists
            return true;
        }

        $reset_token = bin2hex(random_bytes(32));
        $expires = date('Y-m-d H:i:s', time() + 3600); // 1 hour

        $stmt = $this->db->prepare('
            UPDATE users
            SET reset_token = ?, reset_token_expires = ?
            WHERE id = ?
        ');
        $stmt->execute([$reset_token, $expires, $user['id']]);

        $this->sendPasswordResetEmail($email, $reset_token);

        return true;
    }

    public function resetPassword($token, $new_password) {
        $stmt = $this->db->prepare('
            SELECT id FROM users
            WHERE reset_token = ? AND reset_token_expires > NOW()
        ');
        $stmt->execute([$token]);
        $user = $stmt->fetch();

        if (!$user) {
            return false;
        }

        $password_hash = password_hash($new_password, PASSWORD_DEFAULT);

        $stmt = $this->db->prepare('
            UPDATE users
            SET password_hash = ?, reset_token = NULL, reset_token_expires = NULL
            WHERE id = ?
        ');
        $stmt->execute([$password_hash, $user['id']]);

        return true;
    }

    private function createSession($user_id, $username) {
        session_regenerate_id(true);

        $_SESSION['user_id'] = $user_id;
        $_SESSION['username'] = $username;
        $_SESSION['logged_in'] = true;
        $_SESSION['login_time'] = time();
        $_SESSION['last_activity'] = time();
        $_SESSION['ip_address'] = $_SERVER['REMOTE_ADDR'];
        $_SESSION['user_agent'] = $_SERVER['HTTP_USER_AGENT'];
    }

    private function createRememberToken($user_id) {
        $token = bin2hex(random_bytes(32));
        $expires = time() + (86400 * 30); // 30 days

        // Store in database
        $stmt = $this->db->prepare('UPDATE users SET remember_token = ? WHERE id = ?');
        $stmt->execute([$token, $user_id]);

        // Set cookie
        setcookie(
            'remember_token',
            $token,
            $expires,
            '/',
            '',
            isset($_SERVER['HTTPS']),
            true
        );
    }

    private function clearRememberToken($token) {
        $stmt = $this->db->prepare('UPDATE users SET remember_token = NULL WHERE remember_token = ?');
        $stmt->execute([$token]);

        setcookie('remember_token', '', time() - 3600, '/');
    }

    private function isAccountLocked($email) {
        $stmt = $this->db->prepare('
            SELECT failed_attempts, locked_until
            FROM users
            WHERE email = ?
        ');
        $stmt->execute([$email]);
        $user = $stmt->fetch();

        if (!$user) {
            return false;
        }

        if ($user['locked_until'] && strtotime($user['locked_until']) > time()) {
            return true;
        }

        return false;
    }

    private function handleFailedLogin($email) {
        // Increment failed attempts
        $stmt = $this->db->prepare('
            UPDATE users
            SET failed_attempts = failed_attempts + 1
            WHERE email = ?
        ');
        $stmt->execute([$email]);

        // Check if should lock account
        $stmt = $this->db->prepare('SELECT failed_attempts FROM users WHERE email = ?');
        $stmt->execute([$email]);
        $user = $stmt->fetch();

        if ($user && $user['failed_attempts'] >= $this->max_attempts) {
            $locked_until = date('Y-m-d H:i:s', time() + $this->lockout_time);
            $stmt = $this->db->prepare('UPDATE users SET locked_until = ? WHERE email = ?');
            $stmt->execute([$locked_until, $email]);
        }

        $this->logLoginAttempt($email, false);
    }

    private function logLoginAttempt($email, $success) {
        $stmt = $this->db->prepare('
            INSERT INTO login_attempts (email, ip_address, success)
            VALUES (?, ?, ?)
        ');
        $stmt->execute([$email, $_SERVER['REMOTE_ADDR'], $success]);
    }

    private function sendVerificationEmail($email, $token) {
        $verify_url = "https://example.com/verify-email?token=$token";
        $subject = "Verify your email address";
        $message = "Click the following link to verify your email: $verify_url";

        // In production, use proper email library
        mail($email, $subject, $message);
    }

    private function sendPasswordResetEmail($email, $token) {
        $reset_url = "https://example.com/reset-password?token=$token";
        $subject = "Password Reset Request";
        $message = "Click the following link to reset your password: $reset_url\n\n";
        $message .= "This link will expire in 1 hour.";

        mail($email, $subject, $message);
    }
}
?>
```

### Session Management Middleware

```php
<?php
class SessionManager {
    private $db;
    private $timeout = 1800; // 30 minutes

    public function __construct(PDO $db) {
        $this->db = $db;
    }

    public function checkSession() {
        if (!isset($_SESSION['logged_in']) || !$_SESSION['logged_in']) {
            return false;
        }

        // Check session timeout
        if (isset($_SESSION['last_activity'])) {
            if (time() - $_SESSION['last_activity'] > $this->timeout) {
                $this->destroySession();
                return false;
            }
        }

        // Update last activity
        $_SESSION['last_activity'] = time();

        // Verify session integrity
        if (!$this->verifySession()) {
            $this->destroySession();
            return false;
        }

        return true;
    }

    public function requireAuth() {
        if (!$this->checkSession()) {
            header('Location: /login');
            exit;
        }
    }

    public function requireGuest() {
        if ($this->checkSession()) {
            header('Location: /dashboard');
            exit;
        }
    }

    private function verifySession() {
        // Check IP address hasn't changed (optional)
        if (isset($_SESSION['ip_address'])) {
            if ($_SESSION['ip_address'] !== $_SERVER['REMOTE_ADDR']) {
                return false;
            }
        }

        // Check user agent hasn't changed
        if (isset($_SESSION['user_agent'])) {
            if ($_SESSION['user_agent'] !== $_SERVER['HTTP_USER_AGENT']) {
                return false;
            }
        }

        return true;
    }

    private function destroySession() {
        $_SESSION = array();
        session_destroy();
    }

    public function refreshSession() {
        // Periodically regenerate session ID
        if (!isset($_SESSION['last_regeneration'])) {
            $_SESSION['last_regeneration'] = time();
        } elseif (time() - $_SESSION['last_regeneration'] > 300) {
            session_regenerate_id(true);
            $_SESSION['last_regeneration'] = time();
        }
    }
}

// Usage
$session = new SessionManager($db);
$session->requireAuth(); // For protected pages
$session->refreshSession(); // Call periodically
?>
```

### Remember Me Functionality

```php
<?php
class RememberMe {
    private $db;
    private $cookie_name = 'remember_token';
    private $expiry_days = 30;

    public function __construct(PDO $db) {
        $this->db = $db;
    }

    public function checkRememberToken() {
        if (!isset($_COOKIE[$this->cookie_name])) {
            return false;
        }

        $token = $_COOKIE[$this->cookie_name];

        // Find user with this token
        $stmt = $this->db->prepare('
            SELECT id, username FROM users
            WHERE remember_token = ?
        ');
        $stmt->execute([$token]);
        $user = $stmt->fetch();

        if (!$user) {
            // Invalid token, clear cookie
            $this->clearCookie();
            return false;
        }

        // Auto-login the user
        $this->autoLogin($user);

        // Refresh the token
        $this->refreshToken($user['id']);

        return true;
    }

    private function autoLogin($user) {
        session_regenerate_id(true);

        $_SESSION['user_id'] = $user['id'];
        $_SESSION['username'] = $user['username'];
        $_SESSION['logged_in'] = true;
        $_SESSION['auto_login'] = true; // Flag for auto-login
        $_SESSION['login_time'] = time();
    }

    private function refreshToken($user_id) {
        $new_token = bin2hex(random_bytes(32));

        // Update in database
        $stmt = $this->db->prepare('UPDATE users SET remember_token = ? WHERE id = ?');
        $stmt->execute([$new_token, $user_id]);

        // Update cookie
        setcookie(
            $this->cookie_name,
            $new_token,
            time() + ($this->expiry_days * 86400),
            '/',
            '',
            isset($_SERVER['HTTPS']),
            true
        );
    }

    private function clearCookie() {
        setcookie($this->cookie_name, '', time() - 3600, '/');
    }
}

// Usage in your application bootstrap
session_start();
if (!isset($_SESSION['logged_in'])) {
    $remember = new RememberMe($db);
    $remember->checkRememberToken();
}
?>
```

## Two-Factor Authentication

```php
<?php
require_once 'vendor/autoload.php'; // Composer autoload

use OTPHP\TOTP;

class TwoFactorAuth {
    private $db;
    private $issuer = 'YourApp';

    public function __construct(PDO $db) {
        $this->db = $db;
    }

    public function enableTwoFactor($user_id) {
        // Generate secret
        $secret = $this->generateSecret();

        // Store in database
        $stmt = $this->db->prepare('UPDATE users SET two_factor_secret = ? WHERE id = ?');
        $stmt->execute([$secret, $user_id]);

        // Generate QR code
        $otp = TOTP::create($secret);
        $otp->setLabel($this->getUserEmail($user_id));
        $otp->setIssuer($this->issuer);

        $qr_code = $otp->getQrCodeUri(
            'https://api.qrserver.com/v1/create-qr-code/?data=[DATA]&size=256x256',
            '[DATA]'
        );

        return [
            'secret' => $secret,
            'qr_code' => $qr_code,
            'manual_entry' => $otp->getProvisioningUri()
        ];
    }

    public function verifyCode($user_id, $code) {
        // Get user's secret
        $stmt = $this->db->prepare('SELECT two_factor_secret FROM users WHERE id = ?');
        $stmt->execute([$user_id]);
        $user = $stmt->fetch();

        if (!$user || !$user['two_factor_secret']) {
            return false;
        }

        $otp = TOTP::create($user['two_factor_secret']);
        return $otp->verify($code);
    }

    public function disableTwoFactor($user_id) {
        $stmt = $this->db->prepare('UPDATE users SET two_factor_secret = NULL WHERE id = ?');
        $stmt->execute([$user_id]);
    }

    private function generateSecret() {
        return \ParagonIE\ConstantTime\Base32::encodeUpper(random_bytes(20));
    }

    private function getUserEmail($user_id) {
        $stmt = $this->db->prepare('SELECT email FROM users WHERE id = ?');
        $stmt->execute([$user_id]);
        $user = $stmt->fetch();
        return $user['email'] ?? 'user@example.com';
    }
}

// Usage
if (isset($_SESSION['pending_2fa'])) {
    $code = $_POST['code'] ?? '';
    $twoFA = new TwoFactorAuth($db);

    if ($twoFA->verifyCode($_SESSION['pending_2fa'], $code)) {
        // Complete login
        $user_id = $_SESSION['pending_2fa'];
        unset($_SESSION['pending_2fa']);

        // Create proper session
        $_SESSION['user_id'] = $user_id;
        $_SESSION['logged_in'] = true;

        header('Location: /dashboard');
    } else {
        $error = 'Invalid authentication code';
    }
}
?>
```

## OAuth Integration Example

```php
<?php
class OAuth2Provider {
    private $providers = [
        'google' => [
            'client_id' => 'YOUR_GOOGLE_CLIENT_ID',
            'client_secret' => 'YOUR_GOOGLE_CLIENT_SECRET',
            'redirect_uri' => 'https://yourapp.com/oauth/google/callback',
            'auth_url' => 'https://accounts.google.com/o/oauth2/v2/auth',
            'token_url' => 'https://oauth2.googleapis.com/token',
            'user_info_url' => 'https://www.googleapis.com/oauth2/v2/userinfo'
        ],
        'github' => [
            'client_id' => 'YOUR_GITHUB_CLIENT_ID',
            'client_secret' => 'YOUR_GITHUB_CLIENT_SECRET',
            'redirect_uri' => 'https://yourapp.com/oauth/github/callback',
            'auth_url' => 'https://github.com/login/oauth/authorize',
            'token_url' => 'https://github.com/login/oauth/access_token',
            'user_info_url' => 'https://api.github.com/user'
        ]
    ];

    private $db;

    public function __construct(PDO $db) {
        $this->db = $db;
    }

    public function getAuthUrl($provider, $scope = '') {
        $config = $this->providers[$provider];
        $state = bin2hex(random_bytes(16));

        $_SESSION['oauth_state'] = $state;
        $_SESSION['oauth_provider'] = $provider;

        $params = [
            'client_id' => $config['client_id'],
            'redirect_uri' => $config['redirect_uri'],
            'response_type' => 'code',
            'state' => $state
        ];

        if ($scope) {
            $params['scope'] = $scope;
        }

        return $config['auth_url'] . '?' . http_build_query($params);
    }

    public function handleCallback($provider, $code, $state) {
        // Verify state
        if (!isset($_SESSION['oauth_state']) || $state !== $_SESSION['oauth_state']) {
            throw new Exception('Invalid state parameter');
        }

        unset($_SESSION['oauth_state']);

        // Exchange code for token
        $config = $this->providers[$provider];
        $token_data = $this->exchangeCodeForToken($config, $code);

        if (!$token_data || !isset($token_data['access_token'])) {
            throw new Exception('Failed to get access token');
        }

        // Get user info
        $user_info = $this->getUserInfo($config, $token_data['access_token']);

        if (!$user_info) {
            throw new Exception('Failed to get user information');
        }

        // Find or create user
        return $this->findOrCreateUser($provider, $user_info);
    }

    private function exchangeCodeForToken($config, $code) {
        $params = [
            'client_id' => $config['client_id'],
            'client_secret' => $config['client_secret'],
            'code' => $code,
            'redirect_uri' => $config['redirect_uri'],
            'grant_type' => 'authorization_code'
        ];

        $ch = curl_init($config['token_url']);
        curl_setopt($ch, CURLOPT_POST, true);
        curl_setopt($ch, CURLOPT_POSTFIELDS, http_build_query($params));
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
        curl_setopt($ch, CURLOPT_HTTPHEADER, ['Accept: application/json']);

        $response = curl_exec($ch);
        curl_close($ch);

        return json_decode($response, true);
    }

    private function getUserInfo($config, $access_token) {
        $ch = curl_init($config['user_info_url']);
        curl_setopt($ch, CURLOPT_HTTPHEADER, [
            "Authorization: Bearer $access_token"
        ]);
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);

        $response = curl_exec($ch);
        curl_close($ch);

        return json_decode($response, true);
    }

    private function findOrCreateUser($provider, $user_info) {
        // Map provider-specific fields
        $email = $user_info['email'] ?? null;
        $name = $user_info['name'] ?? $user_info['login'] ?? 'User';
        $provider_id = $user_info['id'] ?? $user_info['sub'] ?? null;

        if (!$email || !$provider_id) {
            throw new Exception('Required user information not available');
        }

        // Check if user exists
        $stmt = $this->db->prepare('
            SELECT id FROM users WHERE email = ? OR (oauth_provider = ? AND oauth_id = ?)
        ');
        $stmt->execute([$email, $provider, $provider_id]);
        $user = $stmt->fetch();

        if ($user) {
            // Update OAuth info if needed
            $stmt = $this->db->prepare('
                UPDATE users SET oauth_provider = ?, oauth_id = ? WHERE id = ?
            ');
            $stmt->execute([$provider, $provider_id, $user['id']]);

            return $user['id'];
        } else {
            // Create new user
            $stmt = $this->db->prepare('
                INSERT INTO users (username, email, oauth_provider, oauth_id, email_verified)
                VALUES (?, ?, ?, ?, 1)
            ');
            $username = $this->generateUniqueUsername($name);
            $stmt->execute([$username, $email, $provider, $provider_id]);

            return $this->db->lastInsertId();
        }
    }

    private function generateUniqueUsername($base) {
        $username = preg_replace('/[^a-zA-Z0-9]/', '', $base);
        $username = strtolower(substr($username, 0, 20));

        $stmt = $this->db->prepare('SELECT COUNT(*) FROM users WHERE username = ?');
        $stmt->execute([$username]);

        if ($stmt->fetchColumn() == 0) {
            return $username;
        }

        // Add number suffix
        $i = 1;
        while (true) {
            $try = $username . $i;
            $stmt->execute([$try]);
            if ($stmt->fetchColumn() == 0) {
                return $try;
            }
            $i++;
        }
    }
}

// Usage
// Login page
$oauth = new OAuth2Provider($db);
$google_url = $oauth->getAuthUrl('google', 'email profile');
echo "<a href='$google_url'>Login with Google</a>";

// Callback page
try {
    $oauth = new OAuth2Provider($db);
    $user_id = $oauth->handleCallback('google', $_GET['code'], $_GET['state']);

    // Create session
    $_SESSION['user_id'] = $user_id;
    $_SESSION['logged_in'] = true;

    header('Location: /dashboard');
} catch (Exception $e) {
    echo "OAuth login failed: " . $e->getMessage();
}
?>
```

## Security Best Practices Checklist

```php
<?php
// 1. Use HTTPS everywhere
if (!isset($_SERVER['HTTPS']) || $_SERVER['HTTPS'] !== 'on') {
    header('Location: https://' . $_SERVER['HTTP_HOST'] . $_SERVER['REQUEST_URI']);
    exit;
}

// 2. Set secure session parameters
ini_set('session.cookie_secure', '1');
ini_set('session.cookie_httponly', '1');
ini_set('session.cookie_samesite', 'Strict');
ini_set('session.use_only_cookies', '1');
ini_set('session.use_strict_mode', '1');

// 3. Implement CSRF protection
function generateCSRFToken() {
    if (empty($_SESSION['csrf_token'])) {
        $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    }
    return $_SESSION['csrf_token'];
}

function verifyCSRFToken($token) {
    return isset($_SESSION['csrf_token']) && hash_equals($_SESSION['csrf_token'], $token);
}

// 4. Rate limiting
function rateLimit($identifier, $max_attempts = 5, $window = 300) {
    $key = "rate_limit:$identifier";
    $attempts = $_SESSION[$key] ?? [];

    $attempts = array_filter($attempts, function($time) use ($window) {
        return $time > (time() - $window);
    });

    if (count($attempts) >= $max_attempts) {
        return false;
    }

    $attempts[] = time();
    $_SESSION[$key] = $attempts;
    return true;
}

// 5. Session timeout
function enforceSessionTimeout($timeout = 1800) {
    if (isset($_SESSION['LAST_ACTIVITY']) && (time() - $_SESSION['LAST_ACTIVITY'] > $timeout)) {
        session_unset();
        session_destroy();
        return false;
    }
    $_SESSION['LAST_ACTIVITY'] = time();
    return true;
}

// 6. Concurrent session control
function preventConcurrentSessions($user_id) {
    $session_id = session_id();

    // Store current session ID in database
    $stmt = $db->prepare('UPDATE users SET active_session = ? WHERE id = ?');
    $stmt->execute([$session_id, $user_id]);

    // Check on each request
    $stmt = $db->prepare('SELECT active_session FROM users WHERE id = ?');
    $stmt->execute([$user_id]);
    $active = $stmt->fetchColumn();

    if ($active !== $session_id) {
        // Different session is active
        session_destroy();
        return false;
    }
    return true;
}
?>
```

## Exercises

### Exercise 1: Build a Complete Login System
Create a full authentication system with:
- Registration with email verification
- Login with remember me
- Password reset functionality
- Account lockout after failed attempts
- Session management

### Exercise 2: Implement Social Login
Add OAuth login for at least two providers:
- Google
- Facebook or GitHub
- Handle account linking
- Profile data synchronization

### Exercise 3: Create a Session Manager
Build a session management system that:
- Shows active sessions
- Allows terminating specific sessions
- Implements device fingerprinting
- Logs session activity

### Exercise 4: Add Two-Factor Authentication
Implement 2FA with:
- TOTP (Time-based One-Time Passwords)
- Backup codes
- SMS fallback (optional)
- Recovery options

### Exercise 5: Build a Permission System
Create role-based access control:
- Define roles (admin, moderator, user)
- Assign permissions to roles
- Check permissions in code
- Create middleware for route protection

## Summary

Authentication is the gateway to personalized web applications. We've covered:

- **Cookies** for client-side storage
- **Sessions** for server-side state management
- **Complete authentication** systems with security features
- **Password management** with hashing and reset functionality
- **Two-factor authentication** for enhanced security
- **OAuth integration** for social login
- **Security best practices** to protect user accounts

Remember: Authentication is not just about verifying passwords—it's about protecting user data, preventing unauthorized access, and providing a smooth user experience. Every shortcut you take in authentication is a potential security vulnerability.

In Chapter 8, we'll dive into file handling and uploads, learning how to safely work with files, handle user uploads, and manage file systems in PHP.

---

*Pro tip: Never store passwords in plain text. Ever. Not even for testing. Not even temporarily. Use password_hash() and password_verify(). Too many "temporary" plain text passwords have become permanent security disasters. Don't let yours be one of them.*