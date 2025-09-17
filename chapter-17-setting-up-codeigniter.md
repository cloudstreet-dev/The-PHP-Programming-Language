# Chapter 17: Setting Up CodeIgniter

Ready to transform your development environment into a CodeIgniter powerhouse? This chapter walks you through installing, configuring, and optimizing CodeIgniter for real-world development. By the end, you'll have a fully functional CodeIgniter setup ready for building professional applications.

## System Requirements

Before diving in, let's ensure your system meets CodeIgniter's requirements:

- **PHP version 7.4 or newer** (8.0+ recommended)
- **Database**: MySQL 5.1+, PostgreSQL, SQLite3, or MSSQL
- **Web Server**: Apache with mod_rewrite, Nginx, or built-in PHP server
- **Extensions**: intl, mbstring, mysqlnd (for MySQL)

## Installation Methods

### Method 1: Composer Installation (Recommended)

Composer is the modern way to install CodeIgniter:

```bash
# Create a new project
composer create-project codeigniter4/appstarter myapp

# Navigate to your project
cd myapp

# Install dependencies
composer install

# Set permissions
chmod -R 755 writable/
```

### Method 2: Manual Download

1. Download CodeIgniter from [codeigniter.com](https://codeigniter.com)
2. Extract the archive to your web root
3. Rename the folder to your project name

### Method 3: Git Clone

```bash
# Clone the repository
git clone https://github.com/codeigniter4/CodeIgniter4.git myapp

# Navigate to project
cd myapp

# Install dependencies
composer install
```

## Directory Structure

Understanding CodeIgniter's directory structure is crucial:

```
myapp/
├── app/                    # Your application directory
│   ├── Config/            # Configuration files
│   ├── Controllers/       # Controller classes
│   ├── Database/          # Database migrations and seeds
│   ├── Filters/           # Filters for requests/responses
│   ├── Helpers/           # Helper functions
│   ├── Language/          # Language files
│   ├── Libraries/         # Custom libraries
│   ├── Models/            # Model classes
│   ├── ThirdParty/        # Third-party libraries
│   └── Views/             # View files
├── public/                # Publicly accessible files
│   ├── index.php         # Front controller
│   ├── .htaccess         # Apache configuration
│   ├── favicon.ico       # Favicon
│   ├── robots.txt        # Robots file
│   └── assets/           # CSS, JS, images
├── tests/                 # Test files
├── vendor/                # Composer dependencies
├── writable/              # Writable directory
│   ├── cache/            # Cache files
│   ├── logs/             # Log files
│   ├── session/          # Session files
│   └── uploads/          # Uploaded files
├── .env                   # Environment variables
├── env                    # Example environment file
├── phpunit.xml.dist      # PHPUnit configuration
└── spark                  # CLI tool
```

## Initial Configuration

### Step 1: Environment Setup

Copy `env` to `.env` and configure:

```bash
cp env .env
```

Edit `.env` file:

```ini
#--------------------------------------------------------------------
# ENVIRONMENT
#--------------------------------------------------------------------

CI_ENVIRONMENT = development

#--------------------------------------------------------------------
# APP
#--------------------------------------------------------------------

app.baseURL = 'http://localhost:8080'
app.indexPage = ''
app.appTimezone = 'America/Los_Angeles'

#--------------------------------------------------------------------
# DATABASE
#--------------------------------------------------------------------

database.default.hostname = localhost
database.default.database = myapp_db
database.default.username = root
database.default.password =
database.default.DBDriver = MySQLi
database.default.DBPrefix =
database.default.port = 3306

#--------------------------------------------------------------------
# ENCRYPTION
#--------------------------------------------------------------------

encryption.key = YOUR_32_CHARACTER_KEY_HERE
```

### Step 2: Generate Encryption Key

```bash
php spark key:generate
```

This command automatically generates and sets a secure encryption key in your `.env` file.

### Step 3: Database Configuration

Create your database:

```sql
CREATE DATABASE myapp_db CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
```

Configure database in `app/Config/Database.php`:

```php
<?php
namespace Config;

use CodeIgniter\Database\Config;

class Database extends Config
{
    public $defaultGroup = 'default';

    public $default = [
        'DSN'      => '',
        'hostname' => 'localhost',
        'username' => 'root',
        'password' => '',
        'database' => 'myapp_db',
        'DBDriver' => 'MySQLi',
        'DBPrefix' => '',
        'pConnect' => false,
        'DBDebug'  => (ENVIRONMENT !== 'production'),
        'charset'  => 'utf8mb4',
        'DBCollat' => 'utf8mb4_general_ci',
        'swapPre'  => '',
        'encrypt'  => false,
        'compress' => false,
        'strictOn' => false,
        'failover' => [],
        'port'     => 3306,
    ];

    public $tests = [
        'DSN'      => '',
        'hostname' => '127.0.0.1',
        'username' => '',
        'password' => '',
        'database' => ':memory:',
        'DBDriver' => 'SQLite3',
        'DBPrefix' => 'db_',
        'pConnect' => false,
        'DBDebug'  => true,
        'charset'  => 'utf8',
        'DBCollat' => 'utf8_general_ci',
        'swapPre'  => '',
        'encrypt'  => false,
        'compress' => false,
        'strictOn' => false,
        'failover' => [],
        'port'     => 3306,
    ];
}
```

### Step 4: Configure Routes

Edit `app/Config/Routes.php`:

```php
<?php
namespace Config;

$routes = Services::routes();

// Load the system's routing file first
if (file_exists(SYSTEMPATH . 'Config/Routes.php')) {
    require SYSTEMPATH . 'Config/Routes.php';
}

/**
 * Router Setup
 */
$routes->setDefaultNamespace('App\Controllers');
$routes->setDefaultController('Home');
$routes->setDefaultMethod('index');
$routes->setTranslateURIDashes(false);
$routes->set404Override();
$routes->setAutoRoute(false);

/**
 * Route Definitions
 */

// Default route
$routes->get('/', 'Home::index');

// Authentication routes
$routes->group('auth', function($routes) {
    $routes->get('login', 'AuthController::login');
    $routes->post('login', 'AuthController::attemptLogin');
    $routes->get('register', 'AuthController::register');
    $routes->post('register', 'AuthController::attemptRegister');
    $routes->get('logout', 'AuthController::logout');
    $routes->get('forgot-password', 'AuthController::forgotPassword');
});

// API routes
$routes->group('api', ['namespace' => 'App\Controllers\Api'], function($routes) {
    $routes->resource('users');
    $routes->resource('products');
});

// Admin routes with filter
$routes->group('admin', ['filter' => 'auth'], function($routes) {
    $routes->get('dashboard', 'Admin\DashboardController::index');
    $routes->resource('users', ['controller' => 'Admin\UserController']);
});

/**
 * Additional routing for modules
 */
if (file_exists(APPPATH . 'Config/ModuleRoutes.php')) {
    require APPPATH . 'Config/ModuleRoutes.php';
}
```

### Step 5: Configure App Settings

Edit `app/Config/App.php`:

```php
<?php
namespace Config;

use CodeIgniter\Config\BaseConfig;

class App extends BaseConfig
{
    public $baseURL = 'http://localhost:8080/';
    public $indexPage = '';
    public $uriProtocol = 'REQUEST_URI';
    public $defaultLocale = 'en';
    public $negotiateLocale = false;
    public $supportedLocales = ['en', 'es', 'fr'];
    public $appTimezone = 'America/Los_Angeles';
    public $charset = 'UTF-8';
    public $forceGlobalSecureRequests = false;

    /**
     * Session Configuration
     */
    public $sessionDriver = 'CodeIgniter\Session\Handlers\FileHandler';
    public $sessionCookieName = 'ci_session';
    public $sessionExpiration = 7200;
    public $sessionSavePath = WRITEPATH . 'session';
    public $sessionMatchIP = false;
    public $sessionTimeToUpdate = 300;
    public $sessionRegenerateDestroy = false;

    /**
     * Cookie Configuration
     */
    public $cookiePrefix = '';
    public $cookieDomain = '';
    public $cookiePath = '/';
    public $cookieSecure = false;
    public $cookieHTTPOnly = true;
    public $cookieSameSite = 'Lax';

    /**
     * Security Configuration
     */
    public $CSRFTokenName = 'csrf_token';
    public $CSRFHeaderName = 'X-CSRF-TOKEN';
    public $CSRFCookieName = 'csrf_cookie';
    public $CSRFExpire = 7200;
    public $CSRFRegenerate = true;
    public $CSRFRedirect = true;
    public $CSRFSameSite = 'Lax';

    /**
     * Content Security Policy
     */
    public $CSPEnabled = false;
}
```

## Web Server Configuration

### Apache Configuration

Create or edit `public/.htaccess`:

```apache
# Disable directory browsing
Options -Indexes

# ----------------------------------------------------------------------
# Rewrite engine
# ----------------------------------------------------------------------

<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^(.*)$ index.php/$1 [L]
</IfModule>

<IfModule !mod_rewrite.c>
    ErrorDocument 404 /index.php
</IfModule>

# ----------------------------------------------------------------------
# UTF-8 encoding
# ----------------------------------------------------------------------

AddDefaultCharset utf-8

<IfModule mod_mime.c>
    AddCharset utf-8 .atom .css .js .json .rss .vtt .xml
</IfModule>

# ----------------------------------------------------------------------
# Security Headers
# ----------------------------------------------------------------------

<IfModule mod_headers.c>
    Header set X-Content-Type-Options "nosniff"
    Header set X-Frame-Options "SAMEORIGIN"
    Header set X-XSS-Protection "1; mode=block"
</IfModule>

# ----------------------------------------------------------------------
# Compression
# ----------------------------------------------------------------------

<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/html text/plain text/css text/javascript
    AddOutputFilterByType DEFLATE application/javascript application/x-javascript
    AddOutputFilterByType DEFLATE application/json application/xml text/xml
</IfModule>

# ----------------------------------------------------------------------
# Cache Control
# ----------------------------------------------------------------------

<IfModule mod_expires.c>
    ExpiresActive On
    ExpiresByType image/jpg "access plus 1 year"
    ExpiresByType image/jpeg "access plus 1 year"
    ExpiresByType image/gif "access plus 1 year"
    ExpiresByType image/png "access plus 1 year"
    ExpiresByType text/css "access plus 1 month"
    ExpiresByType application/javascript "access plus 1 month"
</IfModule>
```

### Nginx Configuration

```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/myapp/public;
    index index.php index.html;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header X-Content-Type-Options "nosniff" always;

    # Logging
    access_log /var/log/nginx/myapp.access.log;
    error_log /var/log/nginx/myapp.error.log;

    # Root location
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # PHP processing
    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.0-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    # Deny access to hidden files
    location ~ /\. {
        deny all;
    }

    # Static file caching
    location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
        expires 365d;
        add_header Cache-Control "public, immutable";
    }

    # Deny access to sensitive files
    location ~* \.(env|git|gitignore|gitattributes|log)$ {
        deny all;
    }
}
```

### Built-in PHP Server (Development)

```bash
# Start the development server
php spark serve

# Or specify host and port
php spark serve --host 0.0.0.0 --port 8080
```

## Creating Your First Components

### Create a Controller

```bash
php spark make:controller ProductController
```

This generates:

```php
<?php
namespace App\Controllers;

use App\Controllers\BaseController;

class ProductController extends BaseController
{
    public function index()
    {
        $data = [
            'title' => 'Product List',
            'products' => [
                ['id' => 1, 'name' => 'Laptop', 'price' => 999.99],
                ['id' => 2, 'name' => 'Mouse', 'price' => 29.99],
            ]
        ];

        return view('products/index', $data);
    }

    public function show($id)
    {
        $data = [
            'title' => 'Product Details',
            'product' => [
                'id' => $id,
                'name' => 'Sample Product',
                'price' => 99.99,
                'description' => 'This is a sample product description.'
            ]
        ];

        return view('products/show', $data);
    }

    public function create()
    {
        return view('products/create', ['title' => 'Add Product']);
    }

    public function store()
    {
        $validation = \Config\Services::validation();

        $rules = [
            'name' => 'required|min_length[3]|max_length[255]',
            'price' => 'required|numeric|greater_than[0]',
            'description' => 'required|min_length[10]'
        ];

        if (!$this->validate($rules)) {
            return redirect()->back()->withInput()->with('errors', $validation->getErrors());
        }

        // Process the form data
        $data = $this->request->getPost();

        // Save to database (assuming model exists)
        // $this->productModel->save($data);

        return redirect()->to('/products')->with('success', 'Product created successfully!');
    }
}
```

### Create a Model

```bash
php spark make:model ProductModel
```

This generates:

```php
<?php
namespace App\Models;

use CodeIgniter\Model;

class ProductModel extends Model
{
    protected $DBGroup          = 'default';
    protected $table            = 'products';
    protected $primaryKey       = 'id';
    protected $useAutoIncrement = true;
    protected $insertID         = 0;
    protected $returnType       = 'array';
    protected $useSoftDeletes   = false;
    protected $protectFields    = true;
    protected $allowedFields    = ['name', 'slug', 'description', 'price', 'stock', 'category_id', 'image'];

    // Dates
    protected $useTimestamps = true;
    protected $dateFormat    = 'datetime';
    protected $createdField  = 'created_at';
    protected $updatedField  = 'updated_at';
    protected $deletedField  = 'deleted_at';

    // Validation
    protected $validationRules      = [
        'name' => 'required|min_length[3]|max_length[255]',
        'price' => 'required|decimal|greater_than[0]',
        'stock' => 'required|integer|greater_than_equal_to[0]'
    ];
    protected $validationMessages   = [
        'name' => [
            'required' => 'Product name is required',
            'min_length' => 'Product name must be at least 3 characters'
        ]
    ];
    protected $skipValidation       = false;
    protected $cleanValidationRules = true;

    // Callbacks
    protected $allowCallbacks = true;
    protected $beforeInsert   = ['generateSlug'];
    protected $afterInsert    = [];
    protected $beforeUpdate   = ['generateSlug'];
    protected $afterUpdate    = [];
    protected $beforeFind     = [];
    protected $afterFind      = [];
    protected $beforeDelete   = [];
    protected $afterDelete    = [];

    protected function generateSlug(array $data)
    {
        if (isset($data['data']['name'])) {
            $data['data']['slug'] = url_title($data['data']['name'], '-', true);
        }
        return $data;
    }

    public function getProductsByCategory($categoryId)
    {
        return $this->where('category_id', $categoryId)
                    ->orderBy('name', 'ASC')
                    ->findAll();
    }

    public function searchProducts($keyword)
    {
        return $this->like('name', $keyword)
                    ->orLike('description', $keyword)
                    ->orderBy('name', 'ASC')
                    ->paginate(10);
    }
}
```

### Create a Migration

```bash
php spark make:migration CreateProductsTable
```

This generates:

```php
<?php
namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateProductsTable extends Migration
{
    public function up()
    {
        $this->forge->addField([
            'id' => [
                'type'           => 'INT',
                'constraint'     => 11,
                'unsigned'       => true,
                'auto_increment' => true,
            ],
            'name' => [
                'type'       => 'VARCHAR',
                'constraint' => '255',
            ],
            'slug' => [
                'type'       => 'VARCHAR',
                'constraint' => '255',
                'unique'     => true,
            ],
            'description' => [
                'type' => 'TEXT',
                'null' => true,
            ],
            'price' => [
                'type'       => 'DECIMAL',
                'constraint' => '10,2',
                'default'    => 0.00,
            ],
            'stock' => [
                'type'       => 'INT',
                'constraint' => 11,
                'default'    => 0,
            ],
            'category_id' => [
                'type'       => 'INT',
                'constraint' => 11,
                'unsigned'   => true,
                'null'       => true,
            ],
            'image' => [
                'type'       => 'VARCHAR',
                'constraint' => '255',
                'null'       => true,
            ],
            'is_featured' => [
                'type'       => 'BOOLEAN',
                'default'    => false,
            ],
            'created_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
            'updated_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
        ]);

        $this->forge->addKey('id', true);
        $this->forge->addKey('slug');
        $this->forge->addKey('category_id');
        $this->forge->createTable('products');
    }

    public function down()
    {
        $this->forge->dropTable('products');
    }
}
```

Run the migration:

```bash
php spark migrate
```

### Create a Seeder

```bash
php spark make:seeder ProductSeeder
```

This generates:

```php
<?php
namespace App\Database\Seeds;

use CodeIgniter\Database\Seeder;
use Faker\Factory;

class ProductSeeder extends Seeder
{
    public function run()
    {
        $faker = Factory::create();

        for ($i = 0; $i < 50; $i++) {
            $data = [
                'name' => $faker->words(3, true),
                'slug' => $faker->slug,
                'description' => $faker->paragraph,
                'price' => $faker->randomFloat(2, 10, 1000),
                'stock' => $faker->numberBetween(0, 100),
                'category_id' => $faker->numberBetween(1, 5),
                'is_featured' => $faker->boolean(20),
                'created_at' => $faker->dateTimeBetween('-1 year', 'now')->format('Y-m-d H:i:s'),
                'updated_at' => $faker->dateTimeBetween('-1 month', 'now')->format('Y-m-d H:i:s'),
            ];

            $this->db->table('products')->insert($data);
        }

        echo "Seeded 50 products.\n";
    }
}
```

Run the seeder:

```bash
php spark db:seed ProductSeeder
```

## Development Tools

### Debugging with Kint

CodeIgniter includes Kint for better debugging:

```php
// In your controller or model
d($variable); // Debug variable
dd($variable); // Debug and die
```

### Using the Debug Toolbar

Enable in `.env`:

```ini
CI_ENVIRONMENT = development
```

The toolbar automatically appears at the bottom of your pages in development mode.

### Logging

```php
// Log messages
log_message('error', 'This is an error message');
log_message('debug', 'Debug information here');
log_message('info', 'Informational message');

// Custom log levels
log_message('critical', 'Critical system error!');
```

### CLI Commands

CodeIgniter's Spark CLI tool provides many useful commands:

```bash
# List all commands
php spark

# Database commands
php spark migrate
php spark migrate:rollback
php spark migrate:status
php spark db:seed DatabaseSeeder

# Make commands
php spark make:controller UserController
php spark make:model UserModel
php spark make:migration create_users_table
php spark make:seeder UserSeeder
php spark make:filter AuthFilter
php spark make:validation UserRules
php spark make:command CustomCommand

# Cache commands
php spark cache:clear
php spark cache:info

# Routes
php spark routes

# Serve application
php spark serve
```

## Environment Configuration

### Development Environment

`.env`:

```ini
CI_ENVIRONMENT = development
app.baseURL = 'http://localhost:8080'
database.default.hostname = localhost
database.default.database = myapp_dev
database.default.DBDebug = true
```

### Staging Environment

`.env`:

```ini
CI_ENVIRONMENT = testing
app.baseURL = 'https://staging.example.com'
database.default.hostname = staging-db.example.com
database.default.database = myapp_staging
database.default.DBDebug = false
```

### Production Environment

`.env`:

```ini
CI_ENVIRONMENT = production
app.baseURL = 'https://www.example.com'
database.default.hostname = prod-db.example.com
database.default.database = myapp_prod
database.default.DBDebug = false
```

## Security Configuration

### CSRF Protection

Enable in `app/Config/Filters.php`:

```php
public $globals = [
    'before' => [
        'csrf',
    ],
    'after' => [
        'toolbar',
    ],
];
```

Use in forms:

```php
<?= csrf_field() ?>
<!-- Generates: <input type="hidden" name="csrf_token" value="..."> -->
```

### XSS Protection

Always escape output:

```php
<!-- In views -->
<?= esc($userInput) ?>
<?= esc($data, 'html') ?>
<?= esc($data, 'js') ?>
<?= esc($data, 'css') ?>
<?= esc($data, 'url') ?>
<?= esc($data, 'attr') ?>
```

### Content Security Policy

Configure in `app/Config/ContentSecurityPolicy.php`:

```php
public $defaultSrc = ['self'];
public $scriptSrc = ['self', 'unsafe-inline', 'https://cdn.jsdelivr.net'];
public $styleSrc = ['self', 'unsafe-inline', 'https://fonts.googleapis.com'];
public $imgSrc = ['self', 'data:', 'https:'];
public $fontSrc = ['self', 'https://fonts.gstatic.com'];
```

## Testing Your Installation

Create a test controller `app/Controllers/Test.php`:

```php
<?php
namespace App\Controllers;

class Test extends BaseController
{
    public function index()
    {
        // Test database connection
        $db = \Config\Database::connect();

        try {
            $db->connect();
            $dbStatus = "Connected to database: " . $db->getDatabase();
        } catch (\Exception $e) {
            $dbStatus = "Database connection failed: " . $e->getMessage();
        }

        // Test session
        $session = session();
        $session->set('test', 'Session working!');
        $sessionStatus = $session->get('test');

        // Test helper
        helper('text');
        $helperTest = word_limiter('This is a test of the helper function', 4);

        $data = [
            'title' => 'CodeIgniter Test Page',
            'ci_version' => \CodeIgniter\CodeIgniter::CI_VERSION,
            'php_version' => PHP_VERSION,
            'db_status' => $dbStatus,
            'session_status' => $sessionStatus,
            'helper_test' => $helperTest,
            'environment' => ENVIRONMENT,
            'base_url' => base_url(),
        ];

        return view('test', $data);
    }
}
```

Create view `app/Views/test.php`:

```php
<!DOCTYPE html>
<html>
<head>
    <title><?= esc($title) ?></title>
    <style>
        body { font-family: Arial; margin: 40px; }
        .status { padding: 10px; margin: 10px 0; border-radius: 5px; }
        .success { background: #d4edda; color: #155724; }
        .info { background: #d1ecf1; color: #0c5460; }
        table { width: 100%; border-collapse: collapse; }
        td { padding: 10px; border: 1px solid #ddd; }
    </style>
</head>
<body>
    <h1><?= esc($title) ?></h1>

    <div class="status success">
        <strong>✓ CodeIgniter is properly installed!</strong>
    </div>

    <table>
        <tr>
            <td><strong>CodeIgniter Version:</strong></td>
            <td><?= esc($ci_version) ?></td>
        </tr>
        <tr>
            <td><strong>PHP Version:</strong></td>
            <td><?= esc($php_version) ?></td>
        </tr>
        <tr>
            <td><strong>Environment:</strong></td>
            <td><?= esc($environment) ?></td>
        </tr>
        <tr>
            <td><strong>Base URL:</strong></td>
            <td><?= esc($base_url) ?></td>
        </tr>
        <tr>
            <td><strong>Database:</strong></td>
            <td><?= esc($db_status) ?></td>
        </tr>
        <tr>
            <td><strong>Session:</strong></td>
            <td><?= esc($session_status) ?></td>
        </tr>
        <tr>
            <td><strong>Helper Test:</strong></td>
            <td><?= esc($helper_test) ?></td>
        </tr>
    </table>

    <div class="status info">
        <p>Visit <code>/test</code> to see this page.</p>
        <p>Ready to build something awesome!</p>
    </div>
</body>
</html>
```

Add route in `app/Config/Routes.php`:

```php
$routes->get('/test', 'Test::index');
```

Visit `http://localhost:8080/test` to verify everything works!

## Troubleshooting Common Issues

### Permission Errors

```bash
# Fix writable directory permissions
chmod -R 755 writable/
chown -R www-data:www-data writable/
```

### 404 Errors on Routes

1. Check `.htaccess` exists in `public/` directory
2. Ensure `mod_rewrite` is enabled
3. Verify `AllowOverride All` in Apache config
4. Check route definitions in `Config/Routes.php`

### Database Connection Failed

1. Verify database credentials in `.env`
2. Ensure database server is running
3. Check if database exists
4. Verify PHP database extension is installed

### Session Errors

```bash
# Create session directory if missing
mkdir -p writable/session
chmod 755 writable/session
```

### Blank Page (White Screen of Death)

1. Check PHP error logs
2. Set `CI_ENVIRONMENT = development` in `.env`
3. Check for syntax errors in your code
4. Verify all required PHP extensions are installed

## Best Practices

1. **Always use environment variables** for sensitive configuration
2. **Keep the framework updated**: `composer update`
3. **Use migrations** for database changes
4. **Follow PSR-4** autoloading standards
5. **Implement proper error handling** in production
6. **Use HTTPS** in production
7. **Keep `writable/` directory secure**
8. **Regular backups** of database and uploads
9. **Monitor logs** for errors and security issues
10. **Use version control** (Git) for your code

## Summary

You now have a fully configured CodeIgniter installation ready for development! We've covered installation methods, directory structure, configuration, web server setup, and created our first components. Your environment is optimized for both development and production use.

Key takeaways:
- Multiple installation methods available (Composer recommended)
- Clear directory structure separates concerns
- Environment-based configuration for flexibility
- Built-in CLI tools accelerate development
- Security features enabled by default
- Debugging tools included for development
- Easy database migrations and seeding
- Testing tools integrated

Next, we'll dive deep into controllers and routing to start building dynamic applications!