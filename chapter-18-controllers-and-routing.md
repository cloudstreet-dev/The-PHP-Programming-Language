# Chapter 18: Controllers and Routing

Controllers are the traffic directors of your CodeIgniter application. They receive requests, coordinate with models and views, and send responses back to users. Combined with routing, they form the backbone of your application's logic flow. This chapter explores everything you need to know about controllers and routing in CodeIgniter.

## Understanding Controllers

Controllers in CodeIgniter are PHP classes that handle HTTP requests. They inherit from `BaseController` and contain methods that correspond to different actions your application can perform.

### Basic Controller Structure

```php
<?php
namespace App\Controllers;

use App\Controllers\BaseController;

class BlogController extends BaseController
{
    // Properties for dependencies
    protected $blogModel;
    protected $validation;

    public function initController($request, $response, $logger)
    {
        parent::initController($request, $response, $logger);

        // Load dependencies
        $this->blogModel = model('BlogModel');
        $this->validation = \Config\Services::validation();

        // Load helpers
        helper(['form', 'url', 'text']);
    }

    public function index()
    {
        $data = [
            'title' => 'Blog Posts',
            'posts' => $this->blogModel->getPaginated(10),
            'pager' => $this->blogModel->pager
        ];

        return view('blog/index', $data);
    }

    public function show($id)
    {
        $post = $this->blogModel->find($id);

        if (!$post) {
            throw \CodeIgniter\Exceptions\PageNotFoundException::forPageNotFound();
        }

        $data = [
            'title' => $post['title'],
            'post' => $post
        ];

        return view('blog/show', $data);
    }
}
```

### The BaseController

CodeIgniter provides a `BaseController` that all your controllers should extend. It's the perfect place for common functionality:

```php
<?php
namespace App\Controllers;

use CodeIgniter\Controller;
use CodeIgniter\HTTP\CLIRequest;
use CodeIgniter\HTTP\IncomingRequest;
use CodeIgniter\HTTP\RequestInterface;
use CodeIgniter\HTTP\ResponseInterface;
use Psr\Log\LoggerInterface;

abstract class BaseController extends Controller
{
    /**
     * Instance of the main Request object.
     *
     * @var CLIRequest|IncomingRequest
     */
    protected $request;

    /**
     * An array of helpers to be loaded automatically.
     */
    protected $helpers = ['url', 'form', 'session'];

    /**
     * User authentication check
     */
    protected $requireAuth = false;

    /**
     * Current user
     */
    protected $currentUser = null;

    /**
     * Constructor.
     */
    public function initController(RequestInterface $request, ResponseInterface $response, LoggerInterface $logger)
    {
        parent::initController($request, $response, $logger);

        // Load session
        $this->session = \Config\Services::session();

        // Check authentication if required
        if ($this->requireAuth) {
            $this->checkAuth();
        }

        // Load current user
        if ($userId = $this->session->get('user_id')) {
            $userModel = model('UserModel');
            $this->currentUser = $userModel->find($userId);
        }

        // Make current user available to all views
        $this->data['currentUser'] = $this->currentUser;
    }

    protected function checkAuth()
    {
        if (!$this->session->has('user_id')) {
            return redirect()->to('/login')->with('error', 'Please login first');
        }
    }

    protected function render($view, $data = [])
    {
        $data = array_merge($this->data, $data);

        echo view('layouts/header', $data);
        echo view($view, $data);
        echo view('layouts/footer', $data);
    }
}
```

### Controller Methods

Controller methods handle different HTTP verbs and actions:

```php
<?php
namespace App\Controllers;

class ProductController extends BaseController
{
    protected $productModel;

    public function __construct()
    {
        $this->productModel = model('ProductModel');
    }

    // GET /products
    public function index()
    {
        $data['products'] = $this->productModel->findAll();
        return view('products/index', $data);
    }

    // GET /products/new
    public function new()
    {
        return view('products/create');
    }

    // POST /products
    public function create()
    {
        $rules = [
            'name' => 'required|min_length[3]|max_length[255]',
            'price' => 'required|numeric|greater_than[0]',
            'description' => 'required|min_length[10]'
        ];

        if (!$this->validate($rules)) {
            return redirect()->back()->withInput()->with('errors', $this->validator->getErrors());
        }

        $this->productModel->save($this->request->getPost());

        return redirect()->to('/products')->with('success', 'Product created!');
    }

    // GET /products/:id
    public function show($id)
    {
        $product = $this->productModel->find($id);

        if (!$product) {
            throw new \CodeIgniter\Exceptions\PageNotFoundException();
        }

        return view('products/show', ['product' => $product]);
    }

    // GET /products/:id/edit
    public function edit($id)
    {
        $product = $this->productModel->find($id);

        if (!$product) {
            throw new \CodeIgniter\Exceptions\PageNotFoundException();
        }

        return view('products/edit', ['product' => $product]);
    }

    // PUT/PATCH /products/:id
    public function update($id)
    {
        $product = $this->productModel->find($id);

        if (!$product) {
            throw new \CodeIgniter\Exceptions\PageNotFoundException();
        }

        $rules = [
            'name' => 'required|min_length[3]|max_length[255]',
            'price' => 'required|numeric|greater_than[0]',
            'description' => 'required|min_length[10]'
        ];

        if (!$this->validate($rules)) {
            return redirect()->back()->withInput()->with('errors', $this->validator->getErrors());
        }

        $this->productModel->update($id, $this->request->getPost());

        return redirect()->to("/products/{$id}")->with('success', 'Product updated!');
    }

    // DELETE /products/:id
    public function delete($id)
    {
        $product = $this->productModel->find($id);

        if (!$product) {
            throw new \CodeIgniter\Exceptions\PageNotFoundException();
        }

        $this->productModel->delete($id);

        return redirect()->to('/products')->with('success', 'Product deleted!');
    }
}
```

### Handling Request Data

CodeIgniter provides multiple ways to access request data:

```php
<?php
namespace App\Controllers;

class FormController extends BaseController
{
    public function processForm()
    {
        // Get all POST data
        $allPost = $this->request->getPost();

        // Get specific POST field
        $username = $this->request->getPost('username');

        // Get with default value
        $age = $this->request->getPost('age', 18);

        // Get multiple fields
        $userData = $this->request->getPost(['username', 'email', 'age']);

        // Get GET parameters
        $page = $this->request->getGet('page', 1);

        // Get from either GET or POST
        $search = $this->request->getVar('search');

        // Get JSON data
        $json = $this->request->getJSON();

        // Get specific JSON field
        $jsonField = $this->request->getJsonVar('field_name');

        // Get raw input
        $raw = $this->request->getRawInput();

        // Get files
        $file = $this->request->getFile('avatar');

        // Get headers
        $contentType = $this->request->getHeader('Content-Type');

        // Get cookies
        $sessionId = $this->request->getCookie('session_id');

        // Get IP address
        $ipAddress = $this->request->getIPAddress();

        // Get User Agent
        $userAgent = $this->request->getUserAgent();

        // Check if AJAX request
        if ($this->request->isAJAX()) {
            return $this->response->setJSON(['status' => 'success']);
        }

        // Check request method
        if ($this->request->getMethod() === 'post') {
            // Handle POST request
        }
    }
}
```

### Response Types

Controllers can return different types of responses:

```php
<?php
namespace App\Controllers;

class ApiController extends BaseController
{
    // HTML response (default)
    public function html()
    {
        return view('page', ['data' => 'value']);
    }

    // JSON response
    public function json()
    {
        $data = [
            'status' => 'success',
            'message' => 'Data retrieved',
            'data' => ['item1', 'item2']
        ];

        return $this->response->setJSON($data);
    }

    // XML response
    public function xml()
    {
        $xml = '<?xml version="1.0"?><response><status>success</status></response>';

        return $this->response->setXML($xml);
    }

    // Download response
    public function download()
    {
        $data = 'CSV data here';
        $name = 'export.csv';

        return $this->response->download($name, $data);
    }

    // File download
    public function downloadFile()
    {
        $filepath = WRITEPATH . 'uploads/document.pdf';

        return $this->response->download($filepath, null)->setFileName('my-document.pdf');
    }

    // Redirect response
    public function redirect()
    {
        return redirect()->to('/new-location');
    }

    // Redirect with data
    public function redirectWithData()
    {
        return redirect()->to('/dashboard')
            ->with('success', 'Operation completed')
            ->withInput()
            ->withCookies();
    }

    // Custom status code
    public function customStatus()
    {
        return $this->response
            ->setStatusCode(201)
            ->setJSON(['created' => true]);
    }

    // Cache response
    public function cached()
    {
        $this->response->setCache(['max-age' => 300, 's-maxage' => 900]);
        return view('cached-page');
    }
}
```

## Routing in CodeIgniter

Routing determines how URLs map to controllers and methods. CodeIgniter's routing system is flexible and powerful.

### Basic Routing

Define routes in `app/Config/Routes.php`:

```php
<?php
namespace Config;

$routes = Services::routes();

// Simple route
$routes->get('/', 'Home::index');
$routes->get('/about', 'Pages::about');
$routes->get('/contact', 'Pages::contact');

// Route with parameter
$routes->get('/product/(:num)', 'Product::show/$1');
$routes->get('/user/(:any)', 'User::profile/$1');

// Multiple parameters
$routes->get('/blog/(:num)/(:any)', 'Blog::post/$1/$2');

// Optional parameters
$routes->get('/archive/(:num)?/(:num)?', 'Blog::archive/$1/$2');

// Named routes
$routes->get('/login', 'Auth::login', ['as' => 'login']);
$routes->post('/login', 'Auth::attemptLogin', ['as' => 'login.attempt']);

// Using named routes
// echo route_to('login'); // outputs: /login
```

### HTTP Verbs

Route different HTTP methods to different controller methods:

```php
// HTTP verb routing
$routes->get('/users', 'UserController::index');
$routes->post('/users', 'UserController::create');
$routes->get('/users/(:num)', 'UserController::show/$1');
$routes->put('/users/(:num)', 'UserController::update/$1');
$routes->patch('/users/(:num)', 'UserController::update/$1');
$routes->delete('/users/(:num)', 'UserController::delete/$1');

// Multiple verbs
$routes->match(['get', 'post'], '/form', 'FormController::process');

// All verbs
$routes->add('/api/endpoint', 'ApiController::handle');
```

### Route Patterns

CodeIgniter provides several placeholder patterns:

```php
// Placeholders
$routes->get('/post/(:any)', 'Blog::show/$1');      // Matches any character except /
$routes->get('/page/(:num)', 'Pages::show/$1');     // Matches integers
$routes->get('/user/(:alpha)', 'User::show/$1');    // Matches alphabetic characters
$routes->get('/item/(:alphanum)', 'Item::show/$1'); // Matches alphanumeric
$routes->get('/path/(:segment)', 'Path::show/$1');  // Matches any character including /

// Regular expressions
$routes->get('/product/([a-z]+)', 'Product::category/$1');
$routes->get('/date/(\d{4})/(\d{2})/(\d{2})', 'Archive::date/$1/$2/$3');

// Custom patterns
$routes->addPlaceholder('uuid', '[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}');
$routes->get('/order/(:uuid)', 'Order::show/$1');
```

### Route Groups

Group related routes together:

```php
// Basic grouping
$routes->group('admin', function($routes) {
    $routes->get('/', 'Admin\Dashboard::index');
    $routes->get('users', 'Admin\Users::index');
    $routes->get('users/(:num)', 'Admin\Users::show/$1');
    $routes->post('users', 'Admin\Users::create');
});

// Group with options
$routes->group('api', ['namespace' => 'App\Controllers\Api', 'filter' => 'api-auth'], function($routes) {
    $routes->resource('users');
    $routes->resource('products');
    $routes->get('stats', 'Statistics::index');
});

// Nested groups
$routes->group('api', function($routes) {
    $routes->group('v1', function($routes) {
        $routes->get('users', 'Api\V1\Users::index');
    });

    $routes->group('v2', function($routes) {
        $routes->get('users', 'Api\V2\Users::index');
    });
});

// Subdomain routing
$routes->group('api', ['subdomain' => 'api'], function($routes) {
    $routes->get('users', 'Api\Users::index');
});

// Multiple subdomains
$routes->group('shop', ['subdomain' => '*.shop'], function($routes) {
    $routes->get('/', 'Shop::index');
});
```

### RESTful Resource Routes

Quickly create RESTful routes:

```php
// Creates standard RESTful routes
$routes->resource('photos');

// This creates:
// GET    /photos           Photos::index
// GET    /photos/new       Photos::new
// POST   /photos           Photos::create
// GET    /photos/(:num)    Photos::show/$1
// GET    /photos/(:num)/edit Photos::edit/$1
// PUT    /photos/(:num)    Photos::update/$1
// PATCH  /photos/(:num)    Photos::update/$1
// DELETE /photos/(:num)    Photos::delete/$1

// Limit routes created
$routes->resource('photos', ['only' => ['index', 'show']]);
$routes->resource('photos', ['except' => ['new', 'edit']]);

// Change controller
$routes->resource('images', ['controller' => 'Gallery']);

// API presenter routes (no new/edit)
$routes->presenter('api/users');

// This creates:
// GET    /api/users        Users::index
// POST   /api/users        Users::create
// GET    /api/users/(:num) Users::show/$1
// PUT    /api/users/(:num) Users::update/$1
// PATCH  /api/users/(:num) Users::update/$1
// DELETE /api/users/(:num) Users::delete/$1
```

### Route Filters

Apply middleware-like filters to routes:

```php
// Global filters
$routes->get('/', 'Home::index', ['filter' => 'auth']);

// Group filters
$routes->group('admin', ['filter' => 'auth:admin,superadmin'], function($routes) {
    $routes->get('dashboard', 'Admin::dashboard');
});

// Multiple filters
$routes->get('/api/users', 'Api\Users::index', ['filter' => ['auth', 'throttle']]);

// Filter with parameters
$routes->get('/premium', 'Premium::index', ['filter' => 'permission:view_premium']);

// Create a filter (app/Filters/AuthFilter.php)
<?php
namespace App\Filters;

use CodeIgniter\HTTP\RequestInterface;
use CodeIgniter\HTTP\ResponseInterface;
use CodeIgniter\Filters\FilterInterface;

class AuthFilter implements FilterInterface
{
    public function before(RequestInterface $request, $arguments = null)
    {
        $session = session();

        if (!$session->has('user_id')) {
            return redirect()->to('/login');
        }

        // Check roles if provided
        if ($arguments) {
            $userRole = $session->get('role');
            if (!in_array($userRole, $arguments)) {
                return redirect()->to('/unauthorized');
            }
        }
    }

    public function after(RequestInterface $request, ResponseInterface $response, $arguments = null)
    {
        // Do something after the controller executes
    }
}

// Register filter in app/Config/Filters.php
public $aliases = [
    'auth' => \App\Filters\AuthFilter::class,
    'throttle' => \App\Filters\ThrottleFilter::class,
];
```

### Advanced Routing

#### Route Priorities

```php
// Set route priority
$routes->get('/([a-z]+)', 'Pages::show/$1', ['priority' => 1]);
$routes->get('/products', 'Products::index', ['priority' => 10]); // Higher priority
```

#### Route Constraints

```php
// Hostname constraint
$routes->get('/users', 'Users::index', ['hostname' => 'accounts.example.com']);

// Subdomain constraint
$routes->get('/', 'Store::index', ['subdomain' => 'shop']);

// Custom constraints
$routes->get('/user/(:num)', 'Users::show/$1', [
    'filter' => function($uri) {
        // Custom logic to determine if route should match
        return $uri->getSegment(2) > 1000;
    }
]);
```

#### Route Closures

```php
// Simple closure
$routes->get('/test', function() {
    echo "This is a test route";
});

// Closure with parameters
$routes->get('/hello/(:any)', function($name) {
    echo "Hello, {$name}!";
});

// Closure returning view
$routes->get('/info', function() {
    $data = ['version' => CodeIgniter\CodeIgniter::CI_VERSION];
    return view('info', $data);
});
```

#### Route Redirection

```php
// Simple redirect
$routes->addRedirect('/old-page', '/new-page');

// Redirect with status code
$routes->addRedirect('/moved', '/new-location', 301);

// Pattern redirect
$routes->addRedirect('/blog/([0-9]+)', '/posts/$1', 301);

// Redirect to named route
$routes->addRedirect('/signin', 'login');
```

### Route Caching

For production performance, cache your routes:

```php
// Enable route caching in app/Config/Routes.php
$routes->setAutoRoute(false);

// Cache routes via CLI
php spark routes:cache

// Clear route cache
php spark routes:clear
```

### Custom Route Files

Organize routes in separate files:

```php
// In app/Config/Routes.php
if (file_exists(APPPATH . 'Config/Routes/AdminRoutes.php')) {
    require APPPATH . 'Config/Routes/AdminRoutes.php';
}

if (file_exists(APPPATH . 'Config/Routes/ApiRoutes.php')) {
    require APPPATH . 'Config/Routes/ApiRoutes.php';
}

// app/Config/Routes/ApiRoutes.php
$routes->group('api', ['namespace' => 'App\Controllers\Api'], function($routes) {
    $routes->group('v1', function($routes) {
        $routes->resource('users');
        $routes->resource('products');
        $routes->resource('orders');
    });
});
```

## Controller Best Practices

### Single Responsibility

Keep controllers focused on a single resource or concern:

```php
// Good - focused on one resource
class ArticleController extends BaseController
{
    public function index() { /* list articles */ }
    public function show($id) { /* show one article */ }
    public function create() { /* create article */ }
    public function update($id) { /* update article */ }
    public function delete($id) { /* delete article */ }
}

// Bad - too many responsibilities
class ContentController extends BaseController
{
    public function articles() { }
    public function createArticle() { }
    public function users() { }
    public function createUser() { }
    public function comments() { }
}
```

### Thin Controllers

Keep business logic in models or services:

```php
// Good - thin controller
class OrderController extends BaseController
{
    protected $orderService;

    public function __construct()
    {
        $this->orderService = new OrderService();
    }

    public function create()
    {
        $data = $this->request->getPost();

        if (!$this->validate($this->orderService->getValidationRules())) {
            return redirect()->back()->withInput();
        }

        $result = $this->orderService->createOrder($data);

        if ($result['success']) {
            return redirect()->to('/orders/' . $result['order_id']);
        }

        return redirect()->back()->with('error', $result['message']);
    }
}

// Bad - fat controller
class OrderController extends BaseController
{
    public function create()
    {
        // Too much business logic in controller
        $data = $this->request->getPost();

        // Validation logic
        if (empty($data['customer_id'])) {
            // ...
        }

        // Inventory check
        foreach ($data['items'] as $item) {
            $product = $this->db->query("SELECT * FROM products WHERE id = ?", [$item['id']]);
            // ...
        }

        // Price calculation
        $total = 0;
        foreach ($data['items'] as $item) {
            // ...
        }

        // Create order
        $this->db->query("INSERT INTO orders...");

        // Send email
        $email = \Config\Services::email();
        // ...
    }
}
```

### Use Dependency Injection

```php
class UserController extends BaseController
{
    protected $userModel;
    protected $emailService;
    protected $logger;

    public function __construct(
        UserModel $userModel = null,
        EmailService $emailService = null,
        LoggerInterface $logger = null
    ) {
        $this->userModel = $userModel ?? new UserModel();
        $this->emailService = $emailService ?? new EmailService();
        $this->logger = $logger ?? service('logger');
    }

    public function register()
    {
        $userData = $this->request->getPost();

        $user = $this->userModel->create($userData);
        $this->emailService->sendWelcome($user);
        $this->logger->info('New user registered', ['user_id' => $user->id]);

        return redirect()->to('/welcome');
    }
}
```

## API Controllers

Create dedicated API controllers:

```php
<?php
namespace App\Controllers\Api;

use CodeIgniter\RESTful\ResourceController;
use CodeIgniter\API\ResponseTrait;

class UserController extends ResourceController
{
    use ResponseTrait;

    protected $modelName = 'App\Models\UserModel';
    protected $format = 'json';

    // GET /api/users
    public function index()
    {
        $users = $this->model->findAll();

        return $this->respond($users);
    }

    // GET /api/users/:id
    public function show($id = null)
    {
        $user = $this->model->find($id);

        if (!$user) {
            return $this->failNotFound('User not found');
        }

        return $this->respond($user);
    }

    // POST /api/users
    public function create()
    {
        $data = $this->request->getJSON(true);

        if (!$this->validate($this->model->getValidationRules())) {
            return $this->failValidationErrors($this->validator->getErrors());
        }

        $userId = $this->model->insert($data);

        if ($userId === false) {
            return $this->failServerError('Failed to create user');
        }

        $user = $this->model->find($userId);

        return $this->respondCreated($user, 'User created successfully');
    }

    // PUT /api/users/:id
    public function update($id = null)
    {
        $user = $this->model->find($id);

        if (!$user) {
            return $this->failNotFound('User not found');
        }

        $data = $this->request->getJSON(true);

        if (!$this->model->update($id, $data)) {
            return $this->failServerError('Failed to update user');
        }

        return $this->respondUpdated(['id' => $id], 'User updated successfully');
    }

    // DELETE /api/users/:id
    public function delete($id = null)
    {
        $user = $this->model->find($id);

        if (!$user) {
            return $this->failNotFound('User not found');
        }

        if (!$this->model->delete($id)) {
            return $this->failServerError('Failed to delete user');
        }

        return $this->respondDeleted(['id' => $id], 'User deleted successfully');
    }
}
```

## Testing Controllers

```php
<?php
namespace App\Tests\Controllers;

use CodeIgniter\Test\ControllerTestTrait;
use CodeIgniter\Test\CIUnitTestCase;

class UserControllerTest extends CIUnitTestCase
{
    use ControllerTestTrait;

    public function testIndex()
    {
        $result = $this->controller(UserController::class)
            ->execute('index');

        $this->assertTrue($result->isOK());
        $this->assertStringContainsString('Users', $result->getBody());
    }

    public function testShowWithValidId()
    {
        $result = $this->withURI('http://example.com/users/1')
            ->controller(UserController::class)
            ->execute('show', 1);

        $this->assertTrue($result->isOK());
    }

    public function testCreateWithValidData()
    {
        $result = $this->withBody([
            'name' => 'John Doe',
            'email' => 'john@example.com'
        ])->controller(UserController::class)
            ->execute('create');

        $this->assertTrue($result->isRedirect());
        $this->assertEquals('/users', $result->getRedirectURL());
    }

    public function testApiResponse()
    {
        $result = $this->withRequest('GET', '/api/users')
            ->controller(Api\UserController::class)
            ->execute('index');

        $response = json_decode($result->getBody(), true);

        $this->assertIsArray($response);
        $this->assertArrayHasKey('data', $response);
    }
}
```

## Summary

Controllers and routing form the backbone of your CodeIgniter application. Controllers handle requests and coordinate responses, while routes map URLs to controller methods. Together, they provide a clean, organized way to handle application logic.

Key takeaways:
- Controllers handle HTTP requests and return responses
- Extend BaseController for common functionality
- Keep controllers thin, move logic to models/services
- Routes map URLs to controller methods
- Use HTTP verbs for RESTful routing
- Group routes for better organization
- Apply filters for authentication and authorization
- Resource routes speed up RESTful development
- API controllers use ResponseTrait for consistent responses
- Test controllers for reliability

Next, we'll explore models and database operations to complete the MVC trinity!