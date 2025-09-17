# Chapter 16: Introduction to MVC and CodeIgniter

Welcome to the world of MVC architecture and CodeIgniter! If building PHP applications so far has felt like cooking without a recipe, MVC is your cookbook and CodeIgniter is your fully equipped kitchen. This chapter introduces you to the Model-View-Controller pattern and shows why CodeIgniter is an excellent framework for building robust PHP applications.

## Understanding MVC Architecture

MVC (Model-View-Controller) is a design pattern that separates your application into three interconnected components. Think of it like a restaurant: the Model is your kitchen and storage (data), the View is the dining room presentation (what users see), and the Controller is the waiter coordinating between them.

### The Three Components

**Model**: Handles data and business logic. It knows how to retrieve, store, and process information. Models don't care how data is displayed or where requests come from.

**View**: Manages presentation and user interface. Views display data to users and collect input. They don't know where data comes from or how it's processed.

**Controller**: Acts as the intermediary, processing requests, calling models for data, and selecting views for presentation. Controllers are the traffic directors of your application.

### Why MVC Matters

Before MVC, PHP applications often mixed database queries, HTML, and business logic in single files. Here's what that looked like:

```php
<?php
// Old way - everything mixed together (DON'T DO THIS!)
mysql_connect('localhost', 'root', 'password');
mysql_select_db('myapp');

if ($_POST['action'] == 'save') {
    $name = mysql_real_escape_string($_POST['name']);
    $email = mysql_real_escape_string($_POST['email']);
    mysql_query("INSERT INTO users (name, email) VALUES ('$name', '$email')");
}

$result = mysql_query("SELECT * FROM users ORDER BY name");
?>
<!DOCTYPE html>
<html>
<head><title>Users</title></head>
<body>
    <h1>User List</h1>
    <form method="post">
        <input type="hidden" name="action" value="save">
        <input type="text" name="name" placeholder="Name">
        <input type="email" name="email" placeholder="Email">
        <button type="submit">Add User</button>
    </form>
    <ul>
        <?php while($row = mysql_fetch_assoc($result)): ?>
            <li><?php echo htmlspecialchars($row['name']); ?> -
                <?php echo htmlspecialchars($row['email']); ?></li>
        <?php endwhile; ?>
    </ul>
</body>
</html>
```

This approach creates several problems:
- Hard to maintain and debug
- Difficult to reuse code
- Security vulnerabilities are easy to introduce
- Testing is nearly impossible
- Designers and developers can't work independently

Now let's see how MVC separates these concerns:

```php
<?php
// Model (User_model.php)
class User_model {
    private $db;

    public function __construct($database) {
        $this->db = $database;
    }

    public function get_all_users() {
        $query = $this->db->prepare("SELECT * FROM users ORDER BY name");
        $query->execute();
        return $query->fetchAll(PDO::FETCH_ASSOC);
    }

    public function create_user($name, $email) {
        $query = $this->db->prepare("INSERT INTO users (name, email) VALUES (:name, :email)");
        return $query->execute(['name' => $name, 'email' => $email]);
    }

    public function validate_user($data) {
        $errors = [];

        if (empty($data['name'])) {
            $errors[] = 'Name is required';
        }

        if (!filter_var($data['email'], FILTER_VALIDATE_EMAIL)) {
            $errors[] = 'Valid email is required';
        }

        return $errors;
    }
}

// Controller (UserController.php)
class UserController {
    private $model;
    private $view;

    public function __construct($model, $view) {
        $this->model = $model;
        $this->view = $view;
    }

    public function index() {
        $users = $this->model->get_all_users();
        $this->view->render('user_list', ['users' => $users]);
    }

    public function create() {
        if ($_SERVER['REQUEST_METHOD'] === 'POST') {
            $errors = $this->model->validate_user($_POST);

            if (empty($errors)) {
                $this->model->create_user($_POST['name'], $_POST['email']);
                header('Location: /users');
                exit;
            }

            $this->view->render('user_form', [
                'errors' => $errors,
                'data' => $_POST
            ]);
        } else {
            $this->view->render('user_form');
        }
    }
}

// View (views/user_list.php)
?>
<!DOCTYPE html>
<html>
<head><title>Users</title></head>
<body>
    <h1>User List</h1>
    <a href="/users/create">Add New User</a>
    <ul>
        <?php foreach ($users as $user): ?>
            <li>
                <?= htmlspecialchars($user['name']) ?> -
                <?= htmlspecialchars($user['email']) ?>
            </li>
        <?php endforeach; ?>
    </ul>
</body>
</html>

<?php
// View (views/user_form.php)
?>
<!DOCTYPE html>
<html>
<head><title>Add User</title></head>
<body>
    <h1>Add User</h1>

    <?php if (!empty($errors)): ?>
        <ul class="errors">
            <?php foreach ($errors as $error): ?>
                <li><?= htmlspecialchars($error) ?></li>
            <?php endforeach; ?>
        </ul>
    <?php endif; ?>

    <form method="post" action="/users/create">
        <input type="text" name="name" placeholder="Name"
               value="<?= htmlspecialchars($data['name'] ?? '') ?>">
        <input type="email" name="email" placeholder="Email"
               value="<?= htmlspecialchars($data['email'] ?? '') ?>">
        <button type="submit">Add User</button>
    </form>
</body>
</html>
```

### The MVC Request Flow

Here's how a typical request flows through an MVC application:

1. **User makes a request** (clicks link, submits form, etc.)
2. **Router determines** which controller and method to call
3. **Controller processes** the request
4. **Controller asks Model** for data if needed
5. **Model interacts** with database/services
6. **Model returns data** to controller
7. **Controller passes data** to view
8. **View renders** the response
9. **User sees** the result

## Introduction to CodeIgniter

CodeIgniter is a powerful PHP framework that implements the MVC pattern beautifully. It's known for its small footprint, exceptional performance, and gentle learning curve. Think of it as a Swiss Army knife for PHP development - compact, efficient, and incredibly useful.

### Why CodeIgniter?

**Small footprint**: The entire framework is only about 2MB, including documentation. Compare that to some frameworks that are 20MB or more!

**Fast performance**: CodeIgniter consistently benchmarks as one of the fastest PHP frameworks available.

**Simple to learn**: If you know PHP, you can be productive with CodeIgniter in hours, not weeks.

**Excellent documentation**: Clear, thorough documentation with plenty of examples.

**Flexible**: Doesn't force you into rigid patterns - use what you need, ignore what you don't.

**Active community**: Large community means lots of help, tutorials, and third-party libraries.

### CodeIgniter's MVC Implementation

CodeIgniter organizes your application into a clear structure:

```
application/
├── config/         # Configuration files
├── controllers/    # Controller classes
├── models/         # Model classes
├── views/          # View files
├── helpers/        # Helper functions
├── libraries/      # Custom libraries
├── hooks/          # Hook files
├── language/       # Language files
└── third_party/    # Third-party code

system/            # CodeIgniter framework files (don't modify!)
public/            # Public assets (CSS, JS, images)
├── css/
├── js/
└── images/
```

### Core Concepts

Let's explore CodeIgniter's core concepts with practical examples:

#### Controllers in CodeIgniter

```php
<?php
// application/controllers/Welcome.php
defined('BASEPATH') OR exit('No direct script access allowed');

class Welcome extends CI_Controller {

    public function index() {
        // Load a view
        $this->load->view('welcome_message');
    }

    public function hello($name = 'World') {
        // Pass data to view
        $data['name'] = $name;
        $data['time'] = date('H:i:s');
        $this->load->view('hello_view', $data);
    }
}

// application/controllers/Products.php
class Products extends CI_Controller {

    public function __construct() {
        parent::__construct();
        // Load model, library, helper in constructor
        $this->load->model('product_model');
        $this->load->helper('url');
        $this->load->library('session');
    }

    public function index() {
        $data['products'] = $this->product_model->get_all();
        $data['title'] = 'Product Catalog';

        // Load multiple views to create a template
        $this->load->view('templates/header', $data);
        $this->load->view('products/list', $data);
        $this->load->view('templates/footer');
    }

    public function view($id) {
        $product = $this->product_model->get_by_id($id);

        if (empty($product)) {
            show_404();
        }

        $data['product'] = $product;
        $data['title'] = $product['name'];

        $this->load->view('templates/header', $data);
        $this->load->view('products/detail', $data);
        $this->load->view('templates/footer');
    }

    public function create() {
        $this->load->helper('form');
        $this->load->library('form_validation');

        $this->form_validation->set_rules('name', 'Product Name', 'required|min_length[3]');
        $this->form_validation->set_rules('price', 'Price', 'required|numeric|greater_than[0]');
        $this->form_validation->set_rules('description', 'Description', 'required');

        if ($this->form_validation->run() === FALSE) {
            $this->load->view('templates/header');
            $this->load->view('products/create');
            $this->load->view('templates/footer');
        } else {
            $this->product_model->create_product();
            $this->session->set_flashdata('success', 'Product created successfully!');
            redirect('products');
        }
    }
}
```

#### Models in CodeIgniter

```php
<?php
// application/models/Product_model.php
class Product_model extends CI_Model {

    public function __construct() {
        $this->load->database();
    }

    public function get_all($limit = null, $offset = 0) {
        if ($limit) {
            $this->db->limit($limit, $offset);
        }

        $this->db->order_by('created_at', 'DESC');
        $query = $this->db->get('products');
        return $query->result_array();
    }

    public function get_by_id($id) {
        $query = $this->db->get_where('products', ['id' => $id]);
        return $query->row_array();
    }

    public function get_by_category($category_id) {
        $this->db->select('products.*, categories.name as category_name');
        $this->db->from('products');
        $this->db->join('categories', 'categories.id = products.category_id');
        $this->db->where('category_id', $category_id);
        $query = $this->db->get();
        return $query->result_array();
    }

    public function create_product() {
        $slug = url_title($this->input->post('name'), 'dash', TRUE);

        $data = [
            'name' => $this->input->post('name'),
            'slug' => $slug,
            'description' => $this->input->post('description'),
            'price' => $this->input->post('price'),
            'stock' => $this->input->post('stock'),
            'category_id' => $this->input->post('category_id'),
            'created_at' => date('Y-m-d H:i:s')
        ];

        return $this->db->insert('products', $data);
    }

    public function update_product($id) {
        $slug = url_title($this->input->post('name'), 'dash', TRUE);

        $data = [
            'name' => $this->input->post('name'),
            'slug' => $slug,
            'description' => $this->input->post('description'),
            'price' => $this->input->post('price'),
            'stock' => $this->input->post('stock'),
            'category_id' => $this->input->post('category_id'),
            'updated_at' => date('Y-m-d H:i:s')
        ];

        $this->db->where('id', $id);
        return $this->db->update('products', $data);
    }

    public function delete_product($id) {
        return $this->db->delete('products', ['id' => $id]);
    }

    public function search($keyword) {
        $this->db->like('name', $keyword);
        $this->db->or_like('description', $keyword);
        $query = $this->db->get('products');
        return $query->result_array();
    }

    public function get_categories() {
        $query = $this->db->get('categories');
        return $query->result_array();
    }
}

// application/models/User_model.php
class User_model extends CI_Model {

    public function register($user_data) {
        // Hash password before storing
        $user_data['password'] = password_hash($user_data['password'], PASSWORD_DEFAULT);
        $user_data['created_at'] = date('Y-m-d H:i:s');

        return $this->db->insert('users', $user_data);
    }

    public function login($username, $password) {
        $this->db->where('username', $username);
        $query = $this->db->get('users');
        $user = $query->row_array();

        if ($user && password_verify($password, $user['password'])) {
            // Update last login
            $this->db->where('id', $user['id']);
            $this->db->update('users', ['last_login' => date('Y-m-d H:i:s')]);

            return $user;
        }

        return false;
    }

    public function get_user($id) {
        $query = $this->db->get_where('users', ['id' => $id]);
        return $query->row_array();
    }

    public function update_profile($id, $data) {
        $this->db->where('id', $id);
        return $this->db->update('users', $data);
    }
}
```

#### Views in CodeIgniter

```php
<!-- application/views/templates/header.php -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><?= $title ?? 'My CodeIgniter App' ?></title>
    <link rel="stylesheet" href="<?= base_url('public/css/style.css') ?>">
</head>
<body>
    <nav class="navbar">
        <div class="container">
            <a href="<?= site_url() ?>" class="logo">MyApp</a>
            <ul class="nav-menu">
                <li><a href="<?= site_url('products') ?>">Products</a></li>
                <li><a href="<?= site_url('about') ?>">About</a></li>
                <li><a href="<?= site_url('contact') ?>">Contact</a></li>
                <?php if ($this->session->userdata('logged_in')): ?>
                    <li><a href="<?= site_url('dashboard') ?>">Dashboard</a></li>
                    <li><a href="<?= site_url('auth/logout') ?>">Logout</a></li>
                <?php else: ?>
                    <li><a href="<?= site_url('auth/login') ?>">Login</a></li>
                    <li><a href="<?= site_url('auth/register') ?>">Register</a></li>
                <?php endif; ?>
            </ul>
        </div>
    </nav>

    <main class="container">
        <?php if ($this->session->flashdata('success')): ?>
            <div class="alert alert-success">
                <?= $this->session->flashdata('success') ?>
            </div>
        <?php endif; ?>

        <?php if ($this->session->flashdata('error')): ?>
            <div class="alert alert-error">
                <?= $this->session->flashdata('error') ?>
            </div>
        <?php endif; ?>

<!-- application/views/products/list.php -->
<h1>Product Catalog</h1>

<div class="actions">
    <a href="<?= site_url('products/create') ?>" class="btn btn-primary">Add New Product</a>
</div>

<div class="product-grid">
    <?php foreach ($products as $product): ?>
        <div class="product-card">
            <img src="<?= base_url('public/images/products/' . $product['image']) ?>"
                 alt="<?= htmlspecialchars($product['name']) ?>"
                 onerror="this.src='<?= base_url('public/images/placeholder.png') ?>'">
            <h3><?= htmlspecialchars($product['name']) ?></h3>
            <p class="price">$<?= number_format($product['price'], 2) ?></p>
            <p class="description">
                <?= character_limiter(htmlspecialchars($product['description']), 100) ?>
            </p>
            <div class="actions">
                <a href="<?= site_url('products/view/' . $product['id']) ?>"
                   class="btn btn-sm">View Details</a>
                <?php if ($this->session->userdata('is_admin')): ?>
                    <a href="<?= site_url('products/edit/' . $product['id']) ?>"
                       class="btn btn-sm">Edit</a>
                <?php endif; ?>
            </div>
        </div>
    <?php endforeach; ?>
</div>

<?php if (empty($products)): ?>
    <p class="no-results">No products found.</p>
<?php endif; ?>

<!-- application/views/products/create.php -->
<h1>Add New Product</h1>

<?= validation_errors('<div class="alert alert-error">', '</div>') ?>

<?= form_open('products/create') ?>
    <div class="form-group">
        <label for="name">Product Name</label>
        <input type="text" name="name" id="name" class="form-control"
               value="<?= set_value('name') ?>">
    </div>

    <div class="form-group">
        <label for="category_id">Category</label>
        <select name="category_id" id="category_id" class="form-control">
            <option value="">Select a category</option>
            <?php foreach ($categories as $category): ?>
                <option value="<?= $category['id'] ?>"
                        <?= set_select('category_id', $category['id']) ?>>
                    <?= htmlspecialchars($category['name']) ?>
                </option>
            <?php endforeach; ?>
        </select>
    </div>

    <div class="form-group">
        <label for="price">Price</label>
        <input type="number" name="price" id="price" class="form-control"
               step="0.01" min="0" value="<?= set_value('price') ?>">
    </div>

    <div class="form-group">
        <label for="stock">Stock Quantity</label>
        <input type="number" name="stock" id="stock" class="form-control"
               min="0" value="<?= set_value('stock', 0) ?>">
    </div>

    <div class="form-group">
        <label for="description">Description</label>
        <textarea name="description" id="description" class="form-control" rows="5"><?= set_value('description') ?></textarea>
    </div>

    <button type="submit" class="btn btn-primary">Create Product</button>
    <a href="<?= site_url('products') ?>" class="btn btn-secondary">Cancel</a>
<?= form_close() ?>

<!-- application/views/templates/footer.php -->
    </main>

    <footer class="footer">
        <div class="container">
            <p>&copy; <?= date('Y') ?> My CodeIgniter App. All rights reserved.</p>
        </div>
    </footer>

    <script src="<?= base_url('public/js/app.js') ?>"></script>
</body>
</html>
```

### CodeIgniter's Special Features

#### Query Builder

CodeIgniter's Query Builder provides a database-agnostic way to build queries:

```php
<?php
// Simple queries
$query = $this->db->get('users');
$users = $query->result_array();

// With conditions
$this->db->where('status', 'active');
$this->db->where('age >', 18);
$query = $this->db->get('users');

// Complex queries
$this->db->select('users.*, COUNT(orders.id) as order_count');
$this->db->from('users');
$this->db->join('orders', 'orders.user_id = users.id', 'left');
$this->db->where('users.created_at >', '2024-01-01');
$this->db->group_by('users.id');
$this->db->having('order_count >', 5);
$this->db->order_by('order_count', 'DESC');
$this->db->limit(10);
$query = $this->db->get();
```

#### Form Validation

Built-in form validation makes input handling secure and simple:

```php
<?php
// Set validation rules
$this->form_validation->set_rules('username', 'Username',
    'required|min_length[5]|max_length[12]|is_unique[users.username]');

$this->form_validation->set_rules('password', 'Password',
    'required|min_length[8]');

$this->form_validation->set_rules('passconf', 'Password Confirmation',
    'required|matches[password]');

$this->form_validation->set_rules('email', 'Email',
    'required|valid_email|is_unique[users.email]');

// Custom validation rules
$this->form_validation->set_rules('age', 'Age',
    'required|numeric|greater_than[17]|less_than[100]');

// Run validation
if ($this->form_validation->run() == FALSE) {
    // Validation failed
    $this->load->view('myform');
} else {
    // Validation passed
    $this->load->view('formsuccess');
}
```

#### Session Management

CodeIgniter makes session handling effortless:

```php
<?php
// Set session data
$newdata = [
    'username'  => 'johndoe',
    'email'     => 'johndoe@example.com',
    'logged_in' => TRUE
];
$this->session->set_userdata($newdata);

// Get session data
$username = $this->session->userdata('username');

// Set flash data (available only for next request)
$this->session->set_flashdata('message', 'Product added to cart!');

// Destroy session
$this->session->sess_destroy();
```

#### Helpers and Libraries

CodeIgniter provides numerous helpers and libraries:

```php
<?php
// URL Helper
echo site_url('controller/method/param');
echo base_url('public/css/style.css');
redirect('products/success');

// Form Helper
echo form_open('email/send');
echo form_input('username', 'johndoe');
echo form_password('password');
echo form_submit('submit', 'Login');
echo form_close();

// Text Helper
$string = "Here is a nice text string consisting of eleven words.";
echo word_limiter($string, 4); // Here is a nice...
echo character_limiter($string, 20); // Here is a nice text...

// File Upload Library
$config['upload_path'] = './uploads/';
$config['allowed_types'] = 'gif|jpg|png|pdf';
$config['max_size'] = 2048; // 2MB
$config['file_name'] = 'custom_name';

$this->load->library('upload', $config);

if (!$this->upload->do_upload('userfile')) {
    $error = $this->upload->display_errors();
} else {
    $data = $this->upload->data();
}
```

## Building Your First CodeIgniter Application

Let's build a simple blog to demonstrate MVC in action:

```php
<?php
// application/controllers/Blog.php
class Blog extends CI_Controller {

    public function __construct() {
        parent::__construct();
        $this->load->model('blog_model');
        $this->load->helper('url');
    }

    public function index() {
        $data['posts'] = $this->blog_model->get_posts();
        $data['title'] = 'Blog Archive';

        $this->load->view('templates/header', $data);
        $this->load->view('blog/index', $data);
        $this->load->view('templates/footer');
    }

    public function view($slug = NULL) {
        $data['post'] = $this->blog_model->get_posts($slug);

        if (empty($data['post'])) {
            show_404();
        }

        $data['title'] = $data['post']['title'];

        $this->load->view('templates/header', $data);
        $this->load->view('blog/view', $data);
        $this->load->view('templates/footer');
    }

    public function create() {
        $this->load->helper('form');
        $this->load->library('form_validation');

        $data['title'] = 'Create a new post';

        $this->form_validation->set_rules('title', 'Title', 'required');
        $this->form_validation->set_rules('text', 'Text', 'required');

        if ($this->form_validation->run() === FALSE) {
            $this->load->view('templates/header', $data);
            $this->load->view('blog/create');
            $this->load->view('templates/footer');
        } else {
            $this->blog_model->create_post();
            redirect('blog');
        }
    }
}

// application/models/Blog_model.php
class Blog_model extends CI_Model {

    public function __construct() {
        $this->load->database();
    }

    public function get_posts($slug = FALSE) {
        if ($slug === FALSE) {
            $this->db->order_by('created_at', 'DESC');
            $query = $this->db->get('posts');
            return $query->result_array();
        }

        $query = $this->db->get_where('posts', array('slug' => $slug));
        return $query->row_array();
    }

    public function create_post() {
        $this->load->helper('url');

        $slug = url_title($this->input->post('title'), 'dash', TRUE);

        $data = array(
            'title' => $this->input->post('title'),
            'slug' => $slug,
            'text' => $this->input->post('text'),
            'created_at' => date('Y-m-d H:i:s')
        );

        return $this->db->insert('posts', $data);
    }
}

// application/views/blog/index.php
?>
<h2><?= $title ?></h2>

<?php foreach ($posts as $post): ?>
    <article class="blog-post">
        <h3><?= htmlspecialchars($post['title']) ?></h3>
        <div class="post-meta">
            Posted on <?= date('F j, Y', strtotime($post['created_at'])) ?>
        </div>
        <div class="post-content">
            <?= character_limiter(htmlspecialchars($post['text']), 200) ?>
        </div>
        <p><a href="<?= site_url('blog/' . $post['slug']) ?>">Read more</a></p>
    </article>
<?php endforeach; ?>

<?php
// application/views/blog/view.php
?>
<article class="blog-post-full">
    <h2><?= htmlspecialchars($post['title']) ?></h2>
    <div class="post-meta">
        Posted on <?= date('F j, Y, g:i a', strtotime($post['created_at'])) ?>
    </div>
    <div class="post-content">
        <?= nl2br(htmlspecialchars($post['text'])) ?>
    </div>
    <p><a href="<?= site_url('blog') ?>">Back to blog</a></p>
</article>

<?php
// application/views/blog/create.php
?>
<h2><?= $title ?></h2>

<?= validation_errors() ?>

<?= form_open('blog/create') ?>
    <div class="form-group">
        <label for="title">Title</label>
        <input type="text" name="title" id="title" class="form-control">
    </div>

    <div class="form-group">
        <label for="text">Text</label>
        <textarea name="text" id="text" class="form-control" rows="10"></textarea>
    </div>

    <button type="submit" class="btn btn-primary">Create Post</button>
</form>
```

## MVC Best Practices

### Keep Controllers Thin

Controllers should be traffic directors, not workers. Move business logic to models:

```php
<?php
// Bad - too much logic in controller
class UserController extends CI_Controller {
    public function register() {
        $username = $this->input->post('username');
        $email = $this->input->post('email');
        $password = $this->input->post('password');

        // Don't do validation in controller
        if (strlen($username) < 3) {
            $errors[] = 'Username too short';
        }
        if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
            $errors[] = 'Invalid email';
        }
        if (strlen($password) < 8) {
            $errors[] = 'Password too short';
        }

        // Don't do database operations in controller
        $this->db->where('username', $username);
        $existing = $this->db->get('users')->row();
        if ($existing) {
            $errors[] = 'Username taken';
        }

        // And so on...
    }
}

// Good - logic in model
class UserController extends CI_Controller {
    public function register() {
        $this->load->model('user_model');

        if ($this->user_model->validate_registration($this->input->post())) {
            if ($this->user_model->create_user($this->input->post())) {
                redirect('welcome');
            }
        }

        $this->load->view('register', ['errors' => $this->user_model->get_errors()]);
    }
}
```

### Keep Views Dumb

Views should only display data, not process it:

```php
<!-- Bad - logic in view -->
<?php
$total = 0;
foreach ($items as $item) {
    $price = $item['price'];
    if ($item['discount'] > 0) {
        $price = $price * (1 - $item['discount'] / 100);
    }
    $total += $price * $item['quantity'];
}
?>
<p>Total: $<?= number_format($total, 2) ?></p>

<!-- Good - data prepared in controller/model -->
<p>Total: $<?= number_format($order_total, 2) ?></p>
```

### Use Models for Data

Models handle all data operations:

```php
<?php
class Product_model extends CI_Model {

    // Good - model handles all product logic
    public function get_featured_products($limit = 6) {
        $this->db->where('is_featured', 1);
        $this->db->where('stock >', 0);
        $this->db->order_by('featured_order', 'ASC');
        $this->db->limit($limit);
        return $this->db->get('products')->result_array();
    }

    public function calculate_discount_price($product) {
        if ($product['discount_percentage'] > 0) {
            return $product['price'] * (1 - $product['discount_percentage'] / 100);
        }
        return $product['price'];
    }

    public function is_in_stock($product_id, $quantity = 1) {
        $product = $this->get_product($product_id);
        return $product && $product['stock'] >= $quantity;
    }
}
```

## Common MVC Patterns

### Repository Pattern

Separate data access from business logic:

```php
<?php
// Repository interface
interface UserRepositoryInterface {
    public function find($id);
    public function findByEmail($email);
    public function create(array $data);
    public function update($id, array $data);
    public function delete($id);
}

// Repository implementation
class UserRepository implements UserRepositoryInterface {
    private $db;

    public function __construct() {
        $CI =& get_instance();
        $this->db = $CI->db;
    }

    public function find($id) {
        return $this->db->get_where('users', ['id' => $id])->row_array();
    }

    public function findByEmail($email) {
        return $this->db->get_where('users', ['email' => $email])->row_array();
    }

    public function create(array $data) {
        $this->db->insert('users', $data);
        return $this->db->insert_id();
    }

    public function update($id, array $data) {
        $this->db->where('id', $id);
        return $this->db->update('users', $data);
    }

    public function delete($id) {
        return $this->db->delete('users', ['id' => $id]);
    }
}

// Service layer using repository
class UserService {
    private $repository;

    public function __construct(UserRepositoryInterface $repository) {
        $this->repository = $repository;
    }

    public function registerUser($data) {
        // Business logic here
        $data['password'] = password_hash($data['password'], PASSWORD_DEFAULT);
        $data['created_at'] = date('Y-m-d H:i:s');
        $data['verification_token'] = bin2hex(random_bytes(32));

        $userId = $this->repository->create($data);

        // Send verification email
        $this->sendVerificationEmail($userId);

        return $userId;
    }

    private function sendVerificationEmail($userId) {
        // Email logic
    }
}
```

### Service Layer Pattern

Encapsulate business logic in services:

```php
<?php
class OrderService {
    private $order_model;
    private $product_model;
    private $email_service;

    public function __construct() {
        $CI =& get_instance();
        $CI->load->model('order_model');
        $CI->load->model('product_model');
        $CI->load->library('email_service');

        $this->order_model = $CI->order_model;
        $this->product_model = $CI->product_model;
        $this->email_service = $CI->email_service;
    }

    public function createOrder($userId, $items) {
        // Start transaction
        $this->db->trans_start();

        try {
            // Create order
            $orderId = $this->order_model->create([
                'user_id' => $userId,
                'status' => 'pending',
                'total' => 0
            ]);

            $total = 0;

            // Add items and update stock
            foreach ($items as $item) {
                $product = $this->product_model->find($item['product_id']);

                if (!$product || $product['stock'] < $item['quantity']) {
                    throw new Exception("Insufficient stock for {$product['name']}");
                }

                // Add order item
                $this->order_model->addItem($orderId, [
                    'product_id' => $item['product_id'],
                    'quantity' => $item['quantity'],
                    'price' => $product['price']
                ]);

                // Update stock
                $this->product_model->decreaseStock($item['product_id'], $item['quantity']);

                $total += $product['price'] * $item['quantity'];
            }

            // Update order total
            $this->order_model->updateTotal($orderId, $total);

            // Complete transaction
            $this->db->trans_complete();

            // Send confirmation email
            $this->email_service->sendOrderConfirmation($orderId);

            return $orderId;

        } catch (Exception $e) {
            $this->db->trans_rollback();
            throw $e;
        }
    }
}
```

## Exercises

1. **Create a Task Manager**: Build a simple task management application with categories, priorities, and due dates using MVC.

2. **Build a Contact Form**: Create a contact form that saves messages to a database and sends email notifications.

3. **Implement Authentication**: Add user registration, login, and protected areas to an application.

4. **Create a REST API**: Build RESTful endpoints for a resource using CodeIgniter's MVC structure.

5. **Build a Shopping Cart**: Implement a basic e-commerce cart with products, categories, and orders.

## Summary

MVC architecture transforms chaotic PHP applications into organized, maintainable systems. CodeIgniter implements MVC beautifully, providing the structure and tools you need without overwhelming complexity.

Key takeaways:
- MVC separates concerns into Models, Views, and Controllers
- Models handle data and business logic
- Views present information to users
- Controllers coordinate between models and views
- CodeIgniter provides a lightweight, fast MVC framework
- Keep controllers thin and models fat
- Views should only display, not process
- CodeIgniter's helpers and libraries accelerate development
- Following MVC patterns makes code testable and maintainable

Next, we'll set up CodeIgniter and start building our GetItDone task manager application!