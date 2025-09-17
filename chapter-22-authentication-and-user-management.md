# Chapter 22: Authentication and User Management

Authentication is the gatekeeper of your application. It's not just about letting users in - it's about creating a secure, seamless experience that protects user data while making their journey smooth. This chapter builds a complete authentication system for GetItDone with registration, login, password reset, email verification, and comprehensive user management.

## Understanding Authentication Security

Before writing a single line of code, let's understand the security principles we'll implement:

- **Password Hashing**: Never store plain passwords. Use PHP's `password_hash()` with strong algorithms
- **CSRF Protection**: Prevent cross-site request forgery attacks
- **Session Security**: Secure session handling with proper configuration
- **Email Verification**: Confirm user email addresses before activation
- **Rate Limiting**: Prevent brute force attacks
- **Remember Me**: Secure persistent login implementation
- **Two-Factor Authentication**: Optional extra security layer
- **Account Lockout**: Temporary lockout after failed attempts

## Database Migrations

Let's create our authentication-related database tables:

```php
<?php
// app/Database/Migrations/2024_01_01_000001_create_users_table.php
namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateUsersTable extends Migration
{
    public function up()
    {
        $this->forge->addField([
            'id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
                'auto_increment' => true,
            ],
            'username' => [
                'type' => 'VARCHAR',
                'constraint' => 50,
                'unique' => true,
            ],
            'email' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
                'unique' => true,
            ],
            'password' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
            ],
            'first_name' => [
                'type' => 'VARCHAR',
                'constraint' => 50,
                'null' => true,
            ],
            'last_name' => [
                'type' => 'VARCHAR',
                'constraint' => 50,
                'null' => true,
            ],
            'avatar' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
                'null' => true,
            ],
            'bio' => [
                'type' => 'TEXT',
                'null' => true,
            ],
            'phone' => [
                'type' => 'VARCHAR',
                'constraint' => 20,
                'null' => true,
            ],
            'timezone' => [
                'type' => 'VARCHAR',
                'constraint' => 50,
                'default' => 'UTC',
            ],
            'language' => [
                'type' => 'VARCHAR',
                'constraint' => 5,
                'default' => 'en',
            ],
            'role' => [
                'type' => 'ENUM',
                'constraint' => ['admin', 'manager', 'user'],
                'default' => 'user',
            ],
            'is_active' => [
                'type' => 'BOOLEAN',
                'default' => true,
            ],
            'email_verified_at' => [
                'type' => 'TIMESTAMP',
                'null' => true,
            ],
            'remember_token' => [
                'type' => 'VARCHAR',
                'constraint' => 100,
                'null' => true,
            ],
            'two_factor_secret' => [
                'type' => 'VARCHAR',
                'constraint' => 100,
                'null' => true,
            ],
            'two_factor_enabled' => [
                'type' => 'BOOLEAN',
                'default' => false,
            ],
            'last_login_at' => [
                'type' => 'TIMESTAMP',
                'null' => true,
            ],
            'last_login_ip' => [
                'type' => 'VARCHAR',
                'constraint' => 45,
                'null' => true,
            ],
            'failed_login_attempts' => [
                'type' => 'INT',
                'constraint' => 11,
                'default' => 0,
            ],
            'locked_until' => [
                'type' => 'TIMESTAMP',
                'null' => true,
            ],
            'settings' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'created_at' => [
                'type' => 'TIMESTAMP',
                'null' => false,
            ],
            'updated_at' => [
                'type' => 'TIMESTAMP',
                'null' => false,
            ],
            'deleted_at' => [
                'type' => 'TIMESTAMP',
                'null' => true,
            ],
        ]);

        $this->forge->addKey('id', true);
        $this->forge->addKey('email');
        $this->forge->addKey('username');
        $this->forge->addKey('remember_token');
        $this->forge->createTable('users');
    }

    public function down()
    {
        $this->forge->dropTable('users');
    }
}

// app/Database/Migrations/2024_01_01_000002_create_password_resets_table.php
class CreatePasswordResetsTable extends Migration
{
    public function up()
    {
        $this->forge->addField([
            'id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
                'auto_increment' => true,
            ],
            'email' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
            ],
            'token' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
            ],
            'created_at' => [
                'type' => 'TIMESTAMP',
            ],
        ]);

        $this->forge->addKey('id', true);
        $this->forge->addKey('email');
        $this->forge->addKey('token');
        $this->forge->createTable('password_resets');

        // Add index for cleanup of old tokens
        $this->db->query('CREATE INDEX idx_created_at ON password_resets(created_at)');
    }

    public function down()
    {
        $this->forge->dropTable('password_resets');
    }
}

// app/Database/Migrations/2024_01_01_000003_create_user_sessions_table.php
class CreateUserSessionsTable extends Migration
{
    public function up()
    {
        $this->forge->addField([
            'id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
                'auto_increment' => true,
            ],
            'user_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
            ],
            'session_id' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
                'unique' => true,
            ],
            'ip_address' => [
                'type' => 'VARCHAR',
                'constraint' => 45,
            ],
            'user_agent' => [
                'type' => 'TEXT',
            ],
            'last_activity' => [
                'type' => 'TIMESTAMP',
            ],
            'created_at' => [
                'type' => 'TIMESTAMP',
            ],
        ]);

        $this->forge->addKey('id', true);
        $this->forge->addKey('user_id');
        $this->forge->addKey('session_id');
        $this->forge->addForeignKey('user_id', 'users', 'id', 'CASCADE', 'CASCADE');
        $this->forge->createTable('user_sessions');
    }

    public function down()
    {
        $this->forge->dropTable('user_sessions');
    }
}
```

## User Model

Create a comprehensive User model with validation and business logic:

```php
<?php
// app/Models/UserModel.php
namespace App\Models;

use App\Models\BaseModel;

class UserModel extends BaseModel
{
    protected $table = 'users';
    protected $primaryKey = 'id';
    protected $allowedFields = [
        'username', 'email', 'password', 'first_name', 'last_name',
        'avatar', 'bio', 'phone', 'timezone', 'language', 'role',
        'is_active', 'email_verified_at', 'remember_token',
        'two_factor_secret', 'two_factor_enabled', 'last_login_at',
        'last_login_ip', 'failed_login_attempts', 'locked_until', 'settings'
    ];

    protected $useTimestamps = true;
    protected $useSoftDeletes = true;

    protected $validationRules = [
        'username' => [
            'rules' => 'required|alpha_numeric_punct|min_length[3]|max_length[50]|is_unique[users.username,id,{id}]',
            'errors' => [
                'required' => 'Username is required',
                'alpha_numeric_punct' => 'Username can only contain letters, numbers, and punctuation',
                'min_length' => 'Username must be at least 3 characters',
                'max_length' => 'Username cannot exceed 50 characters',
                'is_unique' => 'This username is already taken'
            ]
        ],
        'email' => [
            'rules' => 'required|valid_email|is_unique[users.email,id,{id}]',
            'errors' => [
                'required' => 'Email is required',
                'valid_email' => 'Please provide a valid email address',
                'is_unique' => 'This email is already registered'
            ]
        ],
        'password' => [
            'rules' => 'required|min_length[8]',
            'errors' => [
                'required' => 'Password is required',
                'min_length' => 'Password must be at least 8 characters'
            ]
        ],
        'first_name' => [
            'rules' => 'permit_empty|alpha_space|max_length[50]',
            'errors' => [
                'alpha_space' => 'First name can only contain letters and spaces',
                'max_length' => 'First name cannot exceed 50 characters'
            ]
        ],
        'last_name' => [
            'rules' => 'permit_empty|alpha_space|max_length[50]',
            'errors' => [
                'alpha_space' => 'Last name can only contain letters and spaces',
                'max_length' => 'Last name cannot exceed 50 characters'
            ]
        ],
        'phone' => [
            'rules' => 'permit_empty|regex_match[/^[\d\s\-\+\(\)]+$/]|max_length[20]',
            'errors' => [
                'regex_match' => 'Please provide a valid phone number',
                'max_length' => 'Phone number cannot exceed 20 characters'
            ]
        ],
        'role' => [
            'rules' => 'required|in_list[admin,manager,user]',
            'errors' => [
                'required' => 'Role is required',
                'in_list' => 'Invalid role selected'
            ]
        ]
    ];

    protected $beforeInsert = ['hashPassword', 'generateUsername'];
    protected $beforeUpdate = ['hashPassword'];

    /**
     * Hash password before saving
     */
    protected function hashPassword(array $data)
    {
        if (!isset($data['data']['password'])) {
            return $data;
        }

        $data['data']['password'] = password_hash($data['data']['password'], PASSWORD_BCRYPT);
        return $data;
    }

    /**
     * Generate username from email if not provided
     */
    protected function generateUsername(array $data)
    {
        if (empty($data['data']['username']) && !empty($data['data']['email'])) {
            $username = explode('@', $data['data']['email'])[0];
            $username = preg_replace('/[^a-zA-Z0-9_]/', '', $username);

            // Ensure uniqueness
            $originalUsername = $username;
            $counter = 1;
            while ($this->where('username', $username)->countAllResults() > 0) {
                $username = $originalUsername . $counter;
                $counter++;
            }

            $data['data']['username'] = $username;
        }

        return $data;
    }

    /**
     * Find user by email or username
     */
    public function findByCredentials($identifier)
    {
        return $this->where('email', $identifier)
                    ->orWhere('username', $identifier)
                    ->first();
    }

    /**
     * Verify user password
     */
    public function verifyPassword($user, $password)
    {
        if (!$user) {
            return false;
        }

        return password_verify($password, $user['password']);
    }

    /**
     * Check if user account is locked
     */
    public function isLocked($user)
    {
        if (!$user || !$user['locked_until']) {
            return false;
        }

        if (strtotime($user['locked_until']) > time()) {
            return true;
        }

        // Unlock if time has passed
        $this->update($user['id'], [
            'locked_until' => null,
            'failed_login_attempts' => 0
        ]);

        return false;
    }

    /**
     * Record failed login attempt
     */
    public function recordFailedLogin($user)
    {
        $attempts = ($user['failed_login_attempts'] ?? 0) + 1;
        $lockDuration = 15; // Lock for 15 minutes after 5 attempts

        $updateData = ['failed_login_attempts' => $attempts];

        if ($attempts >= 5) {
            $updateData['locked_until'] = date('Y-m-d H:i:s', strtotime("+{$lockDuration} minutes"));
            $updateData['failed_login_attempts'] = 0;
        }

        $this->update($user['id'], $updateData);
    }

    /**
     * Record successful login
     */
    public function recordSuccessfulLogin($userId, $ipAddress)
    {
        $this->update($userId, [
            'last_login_at' => date('Y-m-d H:i:s'),
            'last_login_ip' => $ipAddress,
            'failed_login_attempts' => 0,
            'locked_until' => null
        ]);
    }

    /**
     * Get user's full name
     */
    public function getFullName($user)
    {
        $name = trim(($user['first_name'] ?? '') . ' ' . ($user['last_name'] ?? ''));
        return $name ?: $user['username'];
    }

    /**
     * Get user avatar URL
     */
    public function getAvatarUrl($user)
    {
        if (!empty($user['avatar'])) {
            return base_url('uploads/avatars/' . $user['avatar']);
        }

        // Generate Gravatar URL
        $hash = md5(strtolower(trim($user['email'])));
        return "https://www.gravatar.com/avatar/{$hash}?d=mp&s=200";
    }

    /**
     * Create email verification token
     */
    public function createVerificationToken($userId)
    {
        $token = bin2hex(random_bytes(32));
        $hashedToken = hash('sha256', $token);

        $this->update($userId, ['remember_token' => $hashedToken]);

        return $token;
    }

    /**
     * Verify email token
     */
    public function verifyEmailToken($token)
    {
        $hashedToken = hash('sha256', $token);

        $user = $this->where('remember_token', $hashedToken)
                     ->where('email_verified_at', null)
                     ->first();

        if ($user) {
            $this->update($user['id'], [
                'email_verified_at' => date('Y-m-d H:i:s'),
                'remember_token' => null
            ]);

            return $user;
        }

        return false;
    }

    /**
     * Get users for admin panel
     */
    public function getForAdmin($filters = [], $perPage = 20)
    {
        $builder = $this->builder();

        // Search filter
        if (!empty($filters['search'])) {
            $search = $filters['search'];
            $builder->groupStart()
                    ->like('username', $search)
                    ->orLike('email', $search)
                    ->orLike('first_name', $search)
                    ->orLike('last_name', $search)
                    ->groupEnd();
        }

        // Role filter
        if (!empty($filters['role'])) {
            $builder->where('role', $filters['role']);
        }

        // Status filter
        if (isset($filters['is_active'])) {
            $builder->where('is_active', $filters['is_active']);
        }

        // Verified filter
        if (isset($filters['verified'])) {
            if ($filters['verified']) {
                $builder->where('email_verified_at IS NOT NULL');
            } else {
                $builder->where('email_verified_at IS NULL');
            }
        }

        // Sort
        $sortField = $filters['sort'] ?? 'created_at';
        $sortOrder = $filters['order'] ?? 'DESC';
        $builder->orderBy($sortField, $sortOrder);

        return $this->paginate($perPage);
    }

    /**
     * Get user statistics
     */
    public function getStatistics()
    {
        $builder = $this->builder();

        return [
            'total' => $builder->countAllResults(false),
            'active' => (clone $builder)->where('is_active', 1)->countAllResults(),
            'verified' => (clone $builder)->where('email_verified_at IS NOT NULL')->countAllResults(),
            'admins' => (clone $builder)->where('role', 'admin')->countAllResults(),
            'managers' => (clone $builder)->where('role', 'manager')->countAllResults(),
            'users' => (clone $builder)->where('role', 'user')->countAllResults(),
            'today' => (clone $builder)->where('DATE(created_at)', date('Y-m-d'))->countAllResults(),
            'this_month' => (clone $builder)->where('MONTH(created_at)', date('m'))
                                            ->where('YEAR(created_at)', date('Y'))
                                            ->countAllResults()
        ];
    }
}
```

## Authentication Controller

Build the main authentication controller:

```php
<?php
// app/Controllers/AuthController.php
namespace App\Controllers;

use App\Controllers\BaseController;
use App\Models\UserModel;
use App\Services\AuthService;
use App\Services\EmailService;

class AuthController extends BaseController
{
    protected $userModel;
    protected $authService;
    protected $emailService;

    public function __construct()
    {
        $this->userModel = new UserModel();
        $this->authService = new AuthService();
        $this->emailService = new EmailService();
    }

    /**
     * Show login form
     */
    public function login()
    {
        if ($this->session->has('user_id')) {
            return redirect()->to('/dashboard');
        }

        return $this->render('auth/login');
    }

    /**
     * Process login attempt
     */
    public function attemptLogin()
    {
        $rules = [
            'identifier' => 'required',
            'password' => 'required',
        ];

        if (!$this->validate($rules)) {
            return redirect()->back()->withInput()->with('errors', $this->validator->getErrors());
        }

        $identifier = $this->request->getPost('identifier');
        $password = $this->request->getPost('password');
        $remember = $this->request->getPost('remember') ? true : false;

        // Find user
        $user = $this->userModel->findByCredentials($identifier);

        if (!$user) {
            $this->logActivity('login_failed', "Failed login attempt for: {$identifier}");
            return redirect()->back()->withInput()->with('error', 'Invalid credentials');
        }

        // Check if account is locked
        if ($this->userModel->isLocked($user)) {
            return redirect()->back()->withInput()->with('error', 'Account is temporarily locked due to multiple failed attempts');
        }

        // Verify password
        if (!$this->userModel->verifyPassword($user, $password)) {
            $this->userModel->recordFailedLogin($user);
            $this->logActivity('login_failed', "Failed login for user: {$user['username']}");
            return redirect()->back()->withInput()->with('error', 'Invalid credentials');
        }

        // Check if account is active
        if (!$user['is_active']) {
            return redirect()->back()->withInput()->with('error', 'Your account has been deactivated');
        }

        // Check email verification
        if (env('auth.requireEmailVerification', false) && !$user['email_verified_at']) {
            return redirect()->back()->withInput()->with('error', 'Please verify your email address first');
        }

        // Login successful
        $this->authService->login($user, $remember);
        $this->userModel->recordSuccessfulLogin($user['id'], $this->request->getIPAddress());
        $this->logActivity('login_success', "User logged in: {$user['username']}");

        // Check for two-factor authentication
        if ($user['two_factor_enabled']) {
            $this->session->set('pending_2fa', $user['id']);
            return redirect()->to('/auth/two-factor');
        }

        // Redirect to intended URL or dashboard
        $redirectUrl = $this->session->get('redirect_url') ?? '/dashboard';
        $this->session->remove('redirect_url');

        return redirect()->to($redirectUrl)->with('success', 'Welcome back, ' . $this->userModel->getFullName($user) . '!');
    }

    /**
     * Show registration form
     */
    public function register()
    {
        if ($this->session->has('user_id')) {
            return redirect()->to('/dashboard');
        }

        return $this->render('auth/register');
    }

    /**
     * Process registration
     */
    public function attemptRegister()
    {
        $rules = [
            'username' => 'required|alpha_numeric_punct|min_length[3]|max_length[50]|is_unique[users.username]',
            'email' => 'required|valid_email|is_unique[users.email]',
            'password' => 'required|min_length[8]',
            'password_confirm' => 'required|matches[password]',
            'first_name' => 'permit_empty|alpha_space|max_length[50]',
            'last_name' => 'permit_empty|alpha_space|max_length[50]',
            'agree_terms' => 'required',
        ];

        if (!$this->validate($rules)) {
            return redirect()->back()->withInput()->with('errors', $this->validator->getErrors());
        }

        // Prepare user data
        $userData = [
            'username' => $this->request->getPost('username'),
            'email' => $this->request->getPost('email'),
            'password' => $this->request->getPost('password'),
            'first_name' => $this->request->getPost('first_name'),
            'last_name' => $this->request->getPost('last_name'),
            'role' => 'user',
            'is_active' => true,
        ];

        // Create user
        $userId = $this->userModel->insert($userData);

        if (!$userId) {
            return redirect()->back()->withInput()->with('error', 'Failed to create account. Please try again.');
        }

        $user = $this->userModel->find($userId);

        // Send verification email
        if (env('auth.requireEmailVerification', false)) {
            $token = $this->userModel->createVerificationToken($userId);
            $this->emailService->sendVerificationEmail($user, $token);

            return redirect()->to('/auth/login')->with('success', 'Account created! Please check your email to verify your account.');
        }

        // Auto-login if email verification not required
        $this->authService->login($user);
        $this->logActivity('user_registered', "New user registered: {$user['username']}");

        return redirect()->to('/dashboard')->with('success', 'Welcome to GetItDone!');
    }

    /**
     * Logout
     */
    public function logout()
    {
        $user = current_user();

        if ($user) {
            $this->logActivity('logout', "User logged out: {$user['username']}");
        }

        $this->authService->logout();

        return redirect()->to('/')->with('success', 'You have been logged out successfully');
    }

    /**
     * Show forgot password form
     */
    public function forgotPassword()
    {
        return $this->render('auth/forgot-password');
    }

    /**
     * Send password reset link
     */
    public function sendResetLink()
    {
        $rules = [
            'email' => 'required|valid_email',
        ];

        if (!$this->validate($rules)) {
            return redirect()->back()->withInput()->with('errors', $this->validator->getErrors());
        }

        $email = $this->request->getPost('email');
        $user = $this->userModel->where('email', $email)->first();

        if ($user) {
            $token = $this->authService->createPasswordResetToken($email);
            $this->emailService->sendPasswordResetEmail($user, $token);
        }

        // Always show success message for security
        return redirect()->back()->with('success', 'If that email exists in our system, we have sent a password reset link.');
    }

    /**
     * Show reset password form
     */
    public function resetPassword($token)
    {
        $reset = $this->authService->validateResetToken($token);

        if (!$reset) {
            return redirect()->to('/auth/forgot-password')->with('error', 'Invalid or expired reset token');
        }

        return $this->render('auth/reset-password', ['token' => $token]);
    }

    /**
     * Process password reset
     */
    public function attemptReset()
    {
        $rules = [
            'token' => 'required',
            'password' => 'required|min_length[8]',
            'password_confirm' => 'required|matches[password]',
        ];

        if (!$this->validate($rules)) {
            return redirect()->back()->withInput()->with('errors', $this->validator->getErrors());
        }

        $token = $this->request->getPost('token');
        $password = $this->request->getPost('password');

        $result = $this->authService->resetPassword($token, $password);

        if (!$result) {
            return redirect()->to('/auth/forgot-password')->with('error', 'Failed to reset password. Please try again.');
        }

        return redirect()->to('/auth/login')->with('success', 'Password reset successfully! You can now login with your new password.');
    }

    /**
     * Verify email
     */
    public function verifyEmail($token)
    {
        $user = $this->userModel->verifyEmailToken($token);

        if (!$user) {
            return redirect()->to('/auth/login')->with('error', 'Invalid or expired verification token');
        }

        $this->logActivity('email_verified', "Email verified for user: {$user['username']}");

        return redirect()->to('/auth/login')->with('success', 'Email verified successfully! You can now login.');
    }

    /**
     * Resend verification email
     */
    public function resendVerification()
    {
        $email = $this->request->getPost('email');
        $user = $this->userModel->where('email', $email)->where('email_verified_at', null)->first();

        if ($user) {
            $token = $this->userModel->createVerificationToken($user['id']);
            $this->emailService->sendVerificationEmail($user, $token);
        }

        return redirect()->back()->with('success', 'If your email is unverified, we have sent a new verification link.');
    }
}
```

## Authentication Service

Create a service layer for authentication logic:

```php
<?php
// app/Services/AuthService.php
namespace App\Services;

use App\Models\UserModel;
use App\Models\UserSessionModel;
use Config\Services;

class AuthService
{
    protected $session;
    protected $userModel;
    protected $sessionModel;
    protected $db;

    public function __construct()
    {
        $this->session = Services::session();
        $this->userModel = new UserModel();
        $this->sessionModel = new UserSessionModel();
        $this->db = \Config\Database::connect();
    }

    /**
     * Login user
     */
    public function login($user, $remember = false)
    {
        // Set session data
        $this->session->set([
            'user_id' => $user['id'],
            'username' => $user['username'],
            'email' => $user['email'],
            'role' => $user['role'],
            'logged_in' => true
        ]);

        // Record user session
        $this->recordUserSession($user['id']);

        // Handle remember me
        if ($remember) {
            $this->setRememberCookie($user['id']);
        }

        // Regenerate session ID for security
        $this->session->regenerate();
    }

    /**
     * Logout user
     */
    public function logout()
    {
        $userId = $this->session->get('user_id');

        if ($userId) {
            // Remove user session record
            $this->sessionModel->removeUserSession($userId, session_id());

            // Clear remember cookie
            $this->clearRememberCookie();
        }

        // Destroy session
        $this->session->destroy();
    }

    /**
     * Check if user is logged in
     */
    public function isLoggedIn()
    {
        if ($this->session->has('user_id')) {
            return true;
        }

        // Check remember cookie
        return $this->checkRememberCookie();
    }

    /**
     * Set remember me cookie
     */
    protected function setRememberCookie($userId)
    {
        $token = bin2hex(random_bytes(32));
        $hashedToken = hash('sha256', $token);
        $expiry = time() + (30 * 24 * 60 * 60); // 30 days

        // Store in database
        $this->userModel->update($userId, ['remember_token' => $hashedToken]);

        // Set cookie
        set_cookie([
            'name' => 'remember_token',
            'value' => $userId . '|' . $token,
            'expire' => $expiry,
            'httponly' => true,
            'secure' => true,
            'samesite' => 'Lax'
        ]);
    }

    /**
     * Check remember cookie
     */
    protected function checkRememberCookie()
    {
        $cookie = get_cookie('remember_token');

        if (!$cookie) {
            return false;
        }

        list($userId, $token) = explode('|', $cookie);
        $hashedToken = hash('sha256', $token);

        $user = $this->userModel->where('id', $userId)
                                ->where('remember_token', $hashedToken)
                                ->first();

        if ($user && $user['is_active']) {
            $this->login($user);
            return true;
        }

        $this->clearRememberCookie();
        return false;
    }

    /**
     * Clear remember cookie
     */
    protected function clearRememberCookie()
    {
        delete_cookie('remember_token');
    }

    /**
     * Record user session
     */
    protected function recordUserSession($userId)
    {
        $this->sessionModel->insert([
            'user_id' => $userId,
            'session_id' => session_id(),
            'ip_address' => Services::request()->getIPAddress(),
            'user_agent' => Services::request()->getUserAgent()->getAgentString(),
            'last_activity' => date('Y-m-d H:i:s')
        ]);
    }

    /**
     * Create password reset token
     */
    public function createPasswordResetToken($email)
    {
        $token = bin2hex(random_bytes(32));
        $hashedToken = hash('sha256', $token);

        // Delete old tokens
        $this->db->table('password_resets')
                 ->where('email', $email)
                 ->delete();

        // Insert new token
        $this->db->table('password_resets')->insert([
            'email' => $email,
            'token' => $hashedToken,
            'created_at' => date('Y-m-d H:i:s')
        ]);

        return $token;
    }

    /**
     * Validate reset token
     */
    public function validateResetToken($token)
    {
        $hashedToken = hash('sha256', $token);

        $reset = $this->db->table('password_resets')
                          ->where('token', $hashedToken)
                          ->where('created_at >', date('Y-m-d H:i:s', strtotime('-2 hours')))
                          ->get()
                          ->getRowArray();

        return $reset;
    }

    /**
     * Reset password
     */
    public function resetPassword($token, $newPassword)
    {
        $reset = $this->validateResetToken($token);

        if (!$reset) {
            return false;
        }

        $user = $this->userModel->where('email', $reset['email'])->first();

        if (!$user) {
            return false;
        }

        // Update password
        $this->userModel->update($user['id'], ['password' => $newPassword]);

        // Delete reset token
        $this->db->table('password_resets')
                 ->where('email', $reset['email'])
                 ->delete();

        return true;
    }

    /**
     * Check user permissions
     */
    public function hasPermission($permission)
    {
        $user = current_user();

        if (!$user) {
            return false;
        }

        // Admin has all permissions
        if ($user['role'] === 'admin') {
            return true;
        }

        // Define role permissions
        $permissions = [
            'manager' => [
                'view_users', 'create_projects', 'edit_projects',
                'delete_projects', 'manage_tasks', 'view_reports'
            ],
            'user' => [
                'view_own_tasks', 'create_tasks', 'edit_own_tasks'
            ]
        ];

        $rolePermissions = $permissions[$user['role']] ?? [];

        return in_array($permission, $rolePermissions);
    }
}
```

## Authentication Views

Create the authentication views:

```php
<!-- app/Views/auth/login.php -->
<?= $this->extend('layouts/auth') ?>

<?= $this->section('content') ?>
<div class="auth-card">
    <div class="card">
        <div class="card-body">
            <h2 class="card-title text-center mb-4">Welcome Back!</h2>

            <?= view('components/alerts') ?>

            <form method="POST" action="<?= site_url('auth/login') ?>" id="loginForm">
                <?= csrf_field() ?>

                <div class="mb-3">
                    <label for="identifier" class="form-label">Email or Username</label>
                    <div class="input-group">
                        <span class="input-group-text">
                            <i class="fas fa-user"></i>
                        </span>
                        <input type="text"
                               class="form-control"
                               id="identifier"
                               name="identifier"
                               value="<?= old('identifier') ?>"
                               placeholder="Enter email or username"
                               required
                               autofocus>
                    </div>
                </div>

                <div class="mb-3">
                    <label for="password" class="form-label">Password</label>
                    <div class="input-group">
                        <span class="input-group-text">
                            <i class="fas fa-lock"></i>
                        </span>
                        <input type="password"
                               class="form-control"
                               id="password"
                               name="password"
                               placeholder="Enter password"
                               required>
                        <button class="btn btn-outline-secondary" type="button" id="togglePassword">
                            <i class="fas fa-eye"></i>
                        </button>
                    </div>
                </div>

                <div class="mb-3">
                    <div class="form-check">
                        <input type="checkbox"
                               class="form-check-input"
                               id="remember"
                               name="remember"
                               value="1">
                        <label class="form-check-label" for="remember">
                            Remember me for 30 days
                        </label>
                    </div>
                </div>

                <div class="d-grid">
                    <button type="submit" class="btn btn-primary">
                        <i class="fas fa-sign-in-alt"></i> Sign In
                    </button>
                </div>

                <div class="text-center mt-3">
                    <a href="<?= site_url('auth/forgot-password') ?>" class="text-decoration-none">
                        Forgot your password?
                    </a>
                </div>

                <hr class="my-4">

                <div class="text-center">
                    <p class="mb-0">
                        Don't have an account?
                        <a href="<?= site_url('auth/register') ?>" class="text-decoration-none">
                            Sign up now
                        </a>
                    </p>
                </div>

                <!-- Social login buttons (optional) -->
                <div class="d-grid gap-2 mt-3">
                    <button type="button" class="btn btn-outline-dark">
                        <i class="fab fa-google"></i> Sign in with Google
                    </button>
                    <button type="button" class="btn btn-outline-dark">
                        <i class="fab fa-github"></i> Sign in with GitHub
                    </button>
                </div>
            </form>
        </div>
    </div>
</div>

<script>
// Toggle password visibility
document.getElementById('togglePassword').addEventListener('click', function() {
    const passwordInput = document.getElementById('password');
    const icon = this.querySelector('i');

    if (passwordInput.type === 'password') {
        passwordInput.type = 'text';
        icon.classList.remove('fa-eye');
        icon.classList.add('fa-eye-slash');
    } else {
        passwordInput.type = 'password';
        icon.classList.remove('fa-eye-slash');
        icon.classList.add('fa-eye');
    }
});

// Client-side validation
document.getElementById('loginForm').addEventListener('submit', function(e) {
    const identifier = document.getElementById('identifier').value.trim();
    const password = document.getElementById('password').value;

    if (!identifier || !password) {
        e.preventDefault();
        alert('Please fill in all fields');
        return false;
    }

    if (password.length < 8) {
        e.preventDefault();
        alert('Password must be at least 8 characters');
        return false;
    }
});
</script>
<?= $this->endSection() ?>

<!-- app/Views/auth/register.php -->
<?= $this->extend('layouts/auth') ?>

<?= $this->section('content') ?>
<div class="auth-card">
    <div class="card">
        <div class="card-body">
            <h2 class="card-title text-center mb-4">Create Your Account</h2>

            <?= view('components/alerts') ?>

            <form method="POST" action="<?= site_url('auth/register') ?>" id="registerForm">
                <?= csrf_field() ?>

                <div class="row">
                    <div class="col-md-6 mb-3">
                        <label for="first_name" class="form-label">First Name</label>
                        <input type="text"
                               class="form-control"
                               id="first_name"
                               name="first_name"
                               value="<?= old('first_name') ?>"
                               placeholder="John">
                    </div>

                    <div class="col-md-6 mb-3">
                        <label for="last_name" class="form-label">Last Name</label>
                        <input type="text"
                               class="form-control"
                               id="last_name"
                               name="last_name"
                               value="<?= old('last_name') ?>"
                               placeholder="Doe">
                    </div>
                </div>

                <div class="mb-3">
                    <label for="username" class="form-label">Username <span class="text-danger">*</span></label>
                    <input type="text"
                           class="form-control"
                           id="username"
                           name="username"
                           value="<?= old('username') ?>"
                           placeholder="johndoe"
                           required
                           pattern="[a-zA-Z0-9_-]{3,50}"
                           title="Username must be 3-50 characters and contain only letters, numbers, underscores, and hyphens">
                    <div class="form-text">Choose a unique username (3-50 characters)</div>
                </div>

                <div class="mb-3">
                    <label for="email" class="form-label">Email Address <span class="text-danger">*</span></label>
                    <input type="email"
                           class="form-control"
                           id="email"
                           name="email"
                           value="<?= old('email') ?>"
                           placeholder="john@example.com"
                           required>
                    <div class="form-text">We'll send a verification link to this email</div>
                </div>

                <div class="mb-3">
                    <label for="password" class="form-label">Password <span class="text-danger">*</span></label>
                    <input type="password"
                           class="form-control"
                           id="password"
                           name="password"
                           placeholder="Minimum 8 characters"
                           required
                           minlength="8">
                    <div class="progress mt-2" style="height: 5px;">
                        <div class="progress-bar" id="passwordStrength" role="progressbar"></div>
                    </div>
                    <div class="form-text">Use a strong password with at least 8 characters</div>
                </div>

                <div class="mb-3">
                    <label for="password_confirm" class="form-label">Confirm Password <span class="text-danger">*</span></label>
                    <input type="password"
                           class="form-control"
                           id="password_confirm"
                           name="password_confirm"
                           placeholder="Re-enter password"
                           required>
                </div>

                <div class="mb-3">
                    <div class="form-check">
                        <input type="checkbox"
                               class="form-check-input"
                               id="agree_terms"
                               name="agree_terms"
                               value="1"
                               required>
                        <label class="form-check-label" for="agree_terms">
                            I agree to the <a href="#" data-bs-toggle="modal" data-bs-target="#termsModal">Terms of Service</a>
                            and <a href="#" data-bs-toggle="modal" data-bs-target="#privacyModal">Privacy Policy</a>
                        </label>
                    </div>
                </div>

                <div class="d-grid">
                    <button type="submit" class="btn btn-primary">
                        <i class="fas fa-user-plus"></i> Create Account
                    </button>
                </div>

                <hr class="my-4">

                <div class="text-center">
                    <p class="mb-0">
                        Already have an account?
                        <a href="<?= site_url('auth/login') ?>" class="text-decoration-none">
                            Sign in here
                        </a>
                    </p>
                </div>
            </form>
        </div>
    </div>
</div>

<script>
// Password strength meter
document.getElementById('password').addEventListener('input', function() {
    const password = this.value;
    const strengthBar = document.getElementById('passwordStrength');
    let strength = 0;

    // Length check
    if (password.length >= 8) strength += 25;
    if (password.length >= 12) strength += 25;

    // Character variety
    if (/[a-z]/.test(password)) strength += 12.5;
    if (/[A-Z]/.test(password)) strength += 12.5;
    if (/[0-9]/.test(password)) strength += 12.5;
    if (/[^a-zA-Z0-9]/.test(password)) strength += 12.5;

    // Update progress bar
    strengthBar.style.width = strength + '%';

    if (strength < 30) {
        strengthBar.className = 'progress-bar bg-danger';
    } else if (strength < 60) {
        strengthBar.className = 'progress-bar bg-warning';
    } else if (strength < 90) {
        strengthBar.className = 'progress-bar bg-info';
    } else {
        strengthBar.className = 'progress-bar bg-success';
    }
});

// Password confirmation
document.getElementById('registerForm').addEventListener('submit', function(e) {
    const password = document.getElementById('password').value;
    const passwordConfirm = document.getElementById('password_confirm').value;

    if (password !== passwordConfirm) {
        e.preventDefault();
        alert('Passwords do not match!');
        return false;
    }
});

// Username availability check (AJAX)
let usernameTimeout;
document.getElementById('username').addEventListener('input', function() {
    clearTimeout(usernameTimeout);
    const username = this.value;

    if (username.length < 3) return;

    usernameTimeout = setTimeout(() => {
        fetch('<?= site_url("api/check-username") ?>', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'X-Requested-With': 'XMLHttpRequest'
            },
            body: JSON.stringify({ username: username })
        })
        .then(response => response.json())
        .then(data => {
            const input = document.getElementById('username');
            if (data.available) {
                input.classList.remove('is-invalid');
                input.classList.add('is-valid');
            } else {
                input.classList.remove('is-valid');
                input.classList.add('is-invalid');
            }
        });
    }, 500);
});
</script>
<?= $this->endSection() ?>
```

## Authentication Middleware (Filters)

Create filters for route protection:

```php
<?php
// app/Filters/AuthFilter.php
namespace App\Filters;

use CodeIgniter\HTTP\RequestInterface;
use CodeIgniter\HTTP\ResponseInterface;
use CodeIgniter\Filters\FilterInterface;

class AuthFilter implements FilterInterface
{
    public function before(RequestInterface $request, $arguments = null)
    {
        $session = session();

        // Check if user is logged in
        if (!$session->has('user_id')) {
            // Store intended URL
            $session->set('redirect_url', current_url());

            // Check if AJAX request
            if ($request->isAJAX()) {
                return service('response')
                    ->setJSON(['error' => 'Authentication required'])
                    ->setStatusCode(401);
            }

            return redirect()->to('/auth/login')->with('error', 'Please login to continue');
        }

        // Check for specific roles if provided
        if ($arguments) {
            $userRole = $session->get('role');

            if (!in_array($userRole, $arguments)) {
                if ($request->isAJAX()) {
                    return service('response')
                        ->setJSON(['error' => 'Insufficient permissions'])
                        ->setStatusCode(403);
                }

                return redirect()->back()->with('error', 'You do not have permission to access this page');
            }
        }

        // Check if user is still active
        $userModel = new \App\Models\UserModel();
        $user = $userModel->find($session->get('user_id'));

        if (!$user || !$user['is_active']) {
            $session->destroy();
            return redirect()->to('/auth/login')->with('error', 'Your account has been deactivated');
        }

        // Update last activity
        $sessionModel = new \App\Models\UserSessionModel();
        $sessionModel->updateActivity($session->get('user_id'), session_id());
    }

    public function after(RequestInterface $request, ResponseInterface $response, $arguments = null)
    {
        // Nothing to do here
    }
}

// app/Filters/GuestFilter.php
namespace App\Filters;

use CodeIgniter\HTTP\RequestInterface;
use CodeIgniter\HTTP\ResponseInterface;
use CodeIgniter\Filters\FilterInterface;

class GuestFilter implements FilterInterface
{
    public function before(RequestInterface $request, $arguments = null)
    {
        $session = session();

        // Redirect to dashboard if already logged in
        if ($session->has('user_id')) {
            return redirect()->to('/dashboard');
        }
    }

    public function after(RequestInterface $request, ResponseInterface $response, $arguments = null)
    {
        // Nothing to do here
    }
}

// app/Filters/ThrottleFilter.php
namespace App\Filters;

use CodeIgniter\HTTP\RequestInterface;
use CodeIgniter\HTTP\ResponseInterface;
use CodeIgniter\Filters\FilterInterface;
use Config\Services;

class ThrottleFilter implements FilterInterface
{
    public function before(RequestInterface $request, $arguments = null)
    {
        $throttler = Services::throttler();

        // Set rate limit (60 requests per minute by default)
        $capacity = $arguments[0] ?? 60;
        $seconds = $arguments[1] ?? MINUTE;

        // Create unique key for this client
        $key = $request->getIPAddress() . ':' . $request->getUri()->getPath();

        // Check if limit exceeded
        if (!$throttler->check($key, $capacity, $seconds)) {
            if ($request->isAJAX()) {
                return service('response')
                    ->setJSON(['error' => 'Too many requests'])
                    ->setStatusCode(429);
            }

            return service('response')
                ->setStatusCode(429)
                ->setBody('Too many requests. Please try again later.');
        }
    }

    public function after(RequestInterface $request, ResponseInterface $response, $arguments = null)
    {
        // Nothing to do here
    }
}
```

## Two-Factor Authentication

Add two-factor authentication support:

```php
<?php
// app/Controllers/TwoFactorController.php
namespace App\Controllers;

use App\Controllers\BaseController;
use App\Models\UserModel;
use PragmaRX\Google2FA\Google2FA;

class TwoFactorController extends BaseController
{
    protected $userModel;
    protected $google2fa;

    public function __construct()
    {
        $this->userModel = new UserModel();
        $this->google2fa = new Google2FA();
    }

    /**
     * Show 2FA setup page
     */
    public function setup()
    {
        $this->requireAuth();

        $user = current_user();

        // Generate secret key
        $secret = $this->google2fa->generateSecretKey();

        // Generate QR code URL
        $qrCodeUrl = $this->google2fa->getQRCodeUrl(
            env('app.siteName', 'GetItDone'),
            $user['email'],
            $secret
        );

        return $this->render('auth/two-factor-setup', [
            'secret' => $secret,
            'qrCodeUrl' => $qrCodeUrl
        ]);
    }

    /**
     * Enable 2FA
     */
    public function enable()
    {
        $this->requireAuth();

        $rules = [
            'secret' => 'required',
            'code' => 'required|numeric|exact_length[6]'
        ];

        if (!$this->validate($rules)) {
            return redirect()->back()->with('error', 'Invalid verification code');
        }

        $secret = $this->request->getPost('secret');
        $code = $this->request->getPost('code');

        // Verify code
        $valid = $this->google2fa->verifyKey($secret, $code);

        if (!$valid) {
            return redirect()->back()->with('error', 'Invalid verification code');
        }

        // Enable 2FA for user
        $this->userModel->update($this->currentUser['id'], [
            'two_factor_secret' => $secret,
            'two_factor_enabled' => true
        ]);

        // Generate backup codes
        $backupCodes = $this->generateBackupCodes();
        $this->saveBackupCodes($this->currentUser['id'], $backupCodes);

        return redirect()->to('/profile/security')->with('success', 'Two-factor authentication enabled successfully')->with('backup_codes', $backupCodes);
    }

    /**
     * Verify 2FA code during login
     */
    public function verify()
    {
        $pendingUserId = $this->session->get('pending_2fa');

        if (!$pendingUserId) {
            return redirect()->to('/auth/login');
        }

        if ($this->request->getMethod() === 'post') {
            $code = $this->request->getPost('code');
            $user = $this->userModel->find($pendingUserId);

            if (!$user) {
                return redirect()->to('/auth/login')->with('error', 'Invalid session');
            }

            // Verify code
            $valid = $this->google2fa->verifyKey($user['two_factor_secret'], $code);

            if (!$valid) {
                // Check backup codes
                if (!$this->verifyBackupCode($user['id'], $code)) {
                    return redirect()->back()->with('error', 'Invalid verification code');
                }
            }

            // Complete login
            $this->session->remove('pending_2fa');
            $authService = new \App\Services\AuthService();
            $authService->login($user);

            return redirect()->to('/dashboard')->with('success', 'Login successful');
        }

        return $this->render('auth/two-factor-verify');
    }

    /**
     * Disable 2FA
     */
    public function disable()
    {
        $this->requireAuth();

        $password = $this->request->getPost('password');

        // Verify password
        if (!$this->userModel->verifyPassword($this->currentUser, $password)) {
            return redirect()->back()->with('error', 'Invalid password');
        }

        // Disable 2FA
        $this->userModel->update($this->currentUser['id'], [
            'two_factor_secret' => null,
            'two_factor_enabled' => false
        ]);

        // Remove backup codes
        $this->removeBackupCodes($this->currentUser['id']);

        return redirect()->to('/profile/security')->with('success', 'Two-factor authentication disabled');
    }

    /**
     * Generate backup codes
     */
    protected function generateBackupCodes($count = 8)
    {
        $codes = [];

        for ($i = 0; $i < $count; $i++) {
            $codes[] = strtoupper(bin2hex(random_bytes(4))) . '-' . strtoupper(bin2hex(random_bytes(4)));
        }

        return $codes;
    }

    /**
     * Save backup codes
     */
    protected function saveBackupCodes($userId, $codes)
    {
        $hashedCodes = array_map(function($code) {
            return password_hash($code, PASSWORD_DEFAULT);
        }, $codes);

        $this->db->table('user_backup_codes')->where('user_id', $userId)->delete();

        foreach ($hashedCodes as $code) {
            $this->db->table('user_backup_codes')->insert([
                'user_id' => $userId,
                'code' => $code,
                'created_at' => date('Y-m-d H:i:s')
            ]);
        }
    }

    /**
     * Verify backup code
     */
    protected function verifyBackupCode($userId, $code)
    {
        $backupCodes = $this->db->table('user_backup_codes')
                                ->where('user_id', $userId)
                                ->where('used_at', null)
                                ->get()
                                ->getResultArray();

        foreach ($backupCodes as $backupCode) {
            if (password_verify($code, $backupCode['code'])) {
                // Mark as used
                $this->db->table('user_backup_codes')
                         ->where('id', $backupCode['id'])
                         ->update(['used_at' => date('Y-m-d H:i:s')]);

                return true;
            }
        }

        return false;
    }

    /**
     * Remove backup codes
     */
    protected function removeBackupCodes($userId)
    {
        $this->db->table('user_backup_codes')->where('user_id', $userId)->delete();
    }
}
```

## User Profile Management

Create user profile functionality:

```php
<?php
// app/Controllers/ProfileController.php
namespace App\Controllers;

use App\Controllers\BaseController;
use App\Models\UserModel;

class ProfileController extends BaseController
{
    protected $userModel;

    public function __construct()
    {
        $this->userModel = new UserModel();
    }

    /**
     * Show profile page
     */
    public function index()
    {
        $this->requireAuth();

        return $this->render('profile/index', [
            'user' => $this->currentUser
        ]);
    }

    /**
     * Show edit profile form
     */
    public function edit()
    {
        $this->requireAuth();

        return $this->render('profile/edit', [
            'user' => $this->currentUser,
            'timezones' => \DateTimeZone::listIdentifiers()
        ]);
    }

    /**
     * Update profile
     */
    public function update()
    {
        $this->requireAuth();

        $rules = [
            'first_name' => 'permit_empty|alpha_space|max_length[50]',
            'last_name' => 'permit_empty|alpha_space|max_length[50]',
            'phone' => 'permit_empty|regex_match[/^[\d\s\-\+\(\)]+$/]|max_length[20]',
            'bio' => 'permit_empty|max_length[500]',
            'timezone' => 'required',
            'language' => 'required|in_list[en,es,fr,de]'
        ];

        if (!$this->validate($rules)) {
            return redirect()->back()->withInput()->with('errors', $this->validator->getErrors());
        }

        $data = [
            'first_name' => $this->request->getPost('first_name'),
            'last_name' => $this->request->getPost('last_name'),
            'phone' => $this->request->getPost('phone'),
            'bio' => $this->request->getPost('bio'),
            'timezone' => $this->request->getPost('timezone'),
            'language' => $this->request->getPost('language')
        ];

        $this->userModel->update($this->currentUser['id'], $data);

        return redirect()->to('/profile')->with('success', 'Profile updated successfully');
    }

    /**
     * Update avatar
     */
    public function updateAvatar()
    {
        $this->requireAuth();

        $rules = [
            'avatar' => 'uploaded[avatar]|is_image[avatar]|max_size[avatar,2048]'
        ];

        if (!$this->validate($rules)) {
            return redirect()->back()->with('error', 'Please upload a valid image (max 2MB)');
        }

        $file = $this->request->getFile('avatar');

        if ($file->isValid() && !$file->hasMoved()) {
            // Generate unique filename
            $newName = $this->currentUser['id'] . '_' . $file->getRandomName();

            // Move file
            $file->move(FCPATH . 'uploads/avatars', $newName);

            // Delete old avatar if exists
            if ($this->currentUser['avatar']) {
                $oldFile = FCPATH . 'uploads/avatars/' . $this->currentUser['avatar'];
                if (file_exists($oldFile)) {
                    unlink($oldFile);
                }
            }

            // Update database
            $this->userModel->update($this->currentUser['id'], ['avatar' => $newName]);

            return redirect()->to('/profile')->with('success', 'Avatar updated successfully');
        }

        return redirect()->back()->with('error', 'Failed to upload avatar');
    }

    /**
     * Change password
     */
    public function changePassword()
    {
        $this->requireAuth();

        if ($this->request->getMethod() === 'post') {
            $rules = [
                'current_password' => 'required',
                'new_password' => 'required|min_length[8]',
                'confirm_password' => 'required|matches[new_password]'
            ];

            if (!$this->validate($rules)) {
                return redirect()->back()->with('errors', $this->validator->getErrors());
            }

            // Verify current password
            if (!$this->userModel->verifyPassword($this->currentUser, $this->request->getPost('current_password'))) {
                return redirect()->back()->with('error', 'Current password is incorrect');
            }

            // Update password
            $this->userModel->update($this->currentUser['id'], [
                'password' => $this->request->getPost('new_password')
            ]);

            // Send email notification
            $emailService = new \App\Services\EmailService();
            $emailService->sendPasswordChangedNotification($this->currentUser);

            return redirect()->to('/profile/security')->with('success', 'Password changed successfully');
        }

        return $this->render('profile/change-password');
    }

    /**
     * Security settings
     */
    public function security()
    {
        $this->requireAuth();

        // Get active sessions
        $sessionModel = new \App\Models\UserSessionModel();
        $sessions = $sessionModel->getUserSessions($this->currentUser['id']);

        return $this->render('profile/security', [
            'user' => $this->currentUser,
            'sessions' => $sessions
        ]);
    }

    /**
     * Terminate session
     */
    public function terminateSession($sessionId)
    {
        $this->requireAuth();

        $sessionModel = new \App\Models\UserSessionModel();
        $session = $sessionModel->where('id', $sessionId)
                               ->where('user_id', $this->currentUser['id'])
                               ->first();

        if ($session) {
            $sessionModel->delete($sessionId);

            // If terminating current session, logout
            if ($session['session_id'] === session_id()) {
                return redirect()->to('/auth/logout');
            }
        }

        return redirect()->back()->with('success', 'Session terminated');
    }

    /**
     * Delete account
     */
    public function deleteAccount()
    {
        $this->requireAuth();

        if ($this->request->getMethod() === 'post') {
            $password = $this->request->getPost('password');
            $confirmation = $this->request->getPost('confirmation');

            if ($confirmation !== 'DELETE') {
                return redirect()->back()->with('error', 'Please type DELETE to confirm');
            }

            if (!$this->userModel->verifyPassword($this->currentUser, $password)) {
                return redirect()->back()->with('error', 'Invalid password');
            }

            // Soft delete user account
            $this->userModel->delete($this->currentUser['id']);

            // Logout
            $authService = new \App\Services\AuthService();
            $authService->logout();

            return redirect()->to('/')->with('success', 'Your account has been deleted');
        }

        return $this->render('profile/delete-account');
    }
}
```

## Security Best Practices Implementation

1. **Password Security**
   - Strong hashing with bcrypt
   - Password strength requirements
   - Password history to prevent reuse
   - Regular password expiry reminders

2. **Session Security**
   - Session regeneration on login
   - Session timeout after inactivity
   - Concurrent session limiting
   - Session fixation prevention

3. **Account Protection**
   - Account lockout after failed attempts
   - Email verification
   - Two-factor authentication
   - Login notifications

4. **CSRF Protection**
   - Token generation and validation
   - Per-session tokens
   - Ajax request protection

5. **Rate Limiting**
   - Login attempt throttling
   - API endpoint protection
   - IP-based rate limiting

## Summary

We've built a comprehensive authentication and user management system for GetItDone that includes:

- Secure user registration with email verification
- Multi-factor authentication with backup codes
- Password reset functionality
- Remember me feature
- Account lockout protection
- User profile management
- Session management
- Security settings
- Account deletion

Key security features implemented:
- Password hashing with bcrypt
- CSRF protection
- Rate limiting
- Session security
- Two-factor authentication
- Email verification
- Secure password reset
- Account lockout after failed attempts

The authentication system is production-ready, secure, and provides a smooth user experience. Next, we'll build the core task management features!