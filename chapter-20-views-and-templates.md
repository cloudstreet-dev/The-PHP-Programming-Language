# Chapter 20: Views and Templates

Views are where your application comes to life visually. They're the presentation layer that transforms data into HTML, JSON, or any other format users consume. This chapter explores CodeIgniter's view system, template strategies, and advanced techniques for creating dynamic, maintainable user interfaces.

## Understanding Views in CodeIgniter

Views in CodeIgniter are PHP files that generate output. They receive data from controllers and transform it into the final response sent to users. While views can contain PHP code, they should focus on presentation logic rather than business logic.

### Basic View Creation and Loading

```php
<!-- app/Views/welcome.php -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><?= esc($title) ?></title>
</head>
<body>
    <h1>Welcome, <?= esc($username) ?>!</h1>
    <p>Current time: <?= date('Y-m-d H:i:s') ?></p>
</body>
</html>

<?php
// In your controller
namespace App\Controllers;

class HomeController extends BaseController
{
    public function index()
    {
        $data = [
            'title' => 'Welcome Page',
            'username' => 'John Doe',
        ];

        return view('welcome', $data);
    }

    // Loading multiple views
    public function dashboard()
    {
        $data = ['user' => $this->getCurrentUser()];

        $output = view('layouts/header', $data);
        $output .= view('dashboard/main', $data);
        $output .= view('layouts/footer');

        return $output;
    }

    // Using view as string
    public function email()
    {
        $data = ['user' => $this->getCurrentUser()];

        $htmlContent = view('emails/welcome', $data);

        // Send email with $htmlContent
        $this->sendEmail($htmlContent);
    }
}
```

### View Data and Escaping

Always escape output to prevent XSS attacks:

```php
<!-- app/Views/user/profile.php -->
<div class="user-profile">
    <!-- Always escape user input -->
    <h1><?= esc($user['name']) ?></h1>

    <!-- Escape with specific context -->
    <div data-id="<?= esc($user['id'], 'attr') ?>">
        Email: <?= esc($user['email'], 'html') ?>
    </div>

    <!-- JavaScript context -->
    <script>
        var userName = '<?= esc($user['name'], 'js') ?>';
    </script>

    <!-- CSS context -->
    <style>
        .user-<?= esc($user['id'], 'css') ?> {
            color: <?= esc($user['color'], 'css') ?>;
        }
    </style>

    <!-- URL context -->
    <a href="<?= esc($user['website'], 'url') ?>">Website</a>

    <!-- Raw output (dangerous - only for trusted content!) -->
    <div class="bio">
        <?= $user['bio_html'] ?>
    </div>
</div>
```

### View Layouts and Templates

Create reusable layouts for consistent design:

```php
<!-- app/Views/layouts/main.php -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><?= esc($title ?? 'My App') ?></title>

    <!-- CSS -->
    <link rel="stylesheet" href="<?= base_url('assets/css/bootstrap.min.css') ?>">
    <link rel="stylesheet" href="<?= base_url('assets/css/style.css') ?>">

    <!-- Section for additional CSS -->
    <?= $this->renderSection('css') ?>
</head>
<body>
    <!-- Navigation -->
    <?= view('partials/navigation') ?>

    <!-- Flash Messages -->
    <?= view('partials/flash_messages') ?>

    <!-- Main Content -->
    <main class="container mt-4">
        <?= $this->renderSection('content') ?>
    </main>

    <!-- Footer -->
    <?= view('partials/footer') ?>

    <!-- Scripts -->
    <script src="<?= base_url('assets/js/jquery.min.js') ?>"></script>
    <script src="<?= base_url('assets/js/bootstrap.bundle.min.js') ?>"></script>

    <!-- Section for additional JavaScript -->
    <?= $this->renderSection('javascript') ?>
</body>
</html>

<!-- app/Views/products/index.php -->
<?= $this->extend('layouts/main') ?>

<?= $this->section('css') ?>
<link rel="stylesheet" href="<?= base_url('assets/css/products.css') ?>">
<?= $this->endSection() ?>

<?= $this->section('content') ?>
<div class="row">
    <div class="col-md-12">
        <h1>Products</h1>

        <div class="mb-3">
            <a href="<?= site_url('products/create') ?>" class="btn btn-primary">
                Add New Product
            </a>
        </div>

        <div class="row">
            <?php foreach ($products as $product): ?>
                <div class="col-md-4 mb-4">
                    <?= view('products/_product_card', ['product' => $product]) ?>
                </div>
            <?php endforeach; ?>
        </div>

        <?= $pager->links() ?>
    </div>
</div>
<?= $this->endSection() ?>

<?= $this->section('javascript') ?>
<script>
$(document).ready(function() {
    // Product-specific JavaScript
    $('.add-to-cart').on('click', function() {
        var productId = $(this).data('product-id');
        addToCart(productId);
    });
});
</script>
<?= $this->endSection() ?>
```

### View Partials and Components

Break views into reusable components:

```php
<!-- app/Views/partials/navigation.php -->
<nav class="navbar navbar-expand-lg navbar-dark bg-primary">
    <div class="container">
        <a class="navbar-brand" href="<?= site_url() ?>">
            <?= esc($siteName ?? 'MyApp') ?>
        </a>

        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
            <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="navbarNav">
            <ul class="navbar-nav ms-auto">
                <?php if (session()->has('user_id')): ?>
                    <li class="nav-item dropdown">
                        <a class="nav-link dropdown-toggle" href="#" data-bs-toggle="dropdown">
                            <?= esc(session('user_name')) ?>
                        </a>
                        <ul class="dropdown-menu">
                            <li><a class="dropdown-item" href="<?= site_url('profile') ?>">Profile</a></li>
                            <li><a class="dropdown-item" href="<?= site_url('settings') ?>">Settings</a></li>
                            <li><hr class="dropdown-divider"></li>
                            <li><a class="dropdown-item" href="<?= site_url('logout') ?>">Logout</a></li>
                        </ul>
                    </li>
                <?php else: ?>
                    <li class="nav-item">
                        <a class="nav-link" href="<?= site_url('login') ?>">Login</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="<?= site_url('register') ?>">Register</a>
                    </li>
                <?php endif; ?>
            </ul>
        </div>
    </div>
</nav>

<!-- app/Views/partials/flash_messages.php -->
<?php if (session()->getFlashdata('success')): ?>
    <div class="alert alert-success alert-dismissible fade show" role="alert">
        <?= esc(session()->getFlashdata('success')) ?>
        <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
    </div>
<?php endif; ?>

<?php if (session()->getFlashdata('error')): ?>
    <div class="alert alert-danger alert-dismissible fade show" role="alert">
        <?= esc(session()->getFlashdata('error')) ?>
        <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
    </div>
<?php endif; ?>

<?php if (session()->getFlashdata('warning')): ?>
    <div class="alert alert-warning alert-dismissible fade show" role="alert">
        <?= esc(session()->getFlashdata('warning')) ?>
        <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
    </div>
<?php endif; ?>

<!-- app/Views/products/_product_card.php -->
<div class="card h-100">
    <?php if ($product['image']): ?>
        <img src="<?= base_url('uploads/products/' . $product['image']) ?>"
             class="card-img-top"
             alt="<?= esc($product['name']) ?>">
    <?php else: ?>
        <img src="<?= base_url('assets/images/no-image.png') ?>"
             class="card-img-top"
             alt="No image">
    <?php endif; ?>

    <div class="card-body">
        <h5 class="card-title"><?= esc($product['name']) ?></h5>

        <p class="card-text">
            <?= character_limiter(esc($product['description']), 100) ?>
        </p>

        <div class="d-flex justify-content-between align-items-center">
            <span class="h5 mb-0">$<?= number_format($product['price'], 2) ?></span>

            <?php if ($product['stock'] > 0): ?>
                <span class="badge bg-success">In Stock</span>
            <?php else: ?>
                <span class="badge bg-danger">Out of Stock</span>
            <?php endif; ?>
        </div>
    </div>

    <div class="card-footer">
        <div class="btn-group w-100" role="group">
            <a href="<?= site_url('products/' . $product['id']) ?>"
               class="btn btn-outline-primary">View</a>

            <?php if ($product['stock'] > 0): ?>
                <button class="btn btn-primary add-to-cart"
                        data-product-id="<?= $product['id'] ?>">
                    Add to Cart
                </button>
            <?php endif; ?>
        </div>
    </div>
</div>
```

## Advanced View Techniques

### View Cells

View Cells are like mini-controllers for view components:

```php
<?php
// app/Cells/RecentProducts.php
namespace App\Cells;

class RecentProducts
{
    public function render($limit = 5)
    {
        $productModel = new \App\Models\ProductModel();

        $data = [
            'products' => $productModel->orderBy('created_at', 'DESC')
                                      ->limit($limit)
                                      ->find(),
            'title' => 'Recent Products'
        ];

        return view('cells/recent_products', $data);
    }
}

// app/Views/cells/recent_products.php
?>
<div class="recent-products">
    <h3><?= esc($title) ?></h3>
    <div class="list-group">
        <?php foreach ($products as $product): ?>
            <a href="<?= site_url('products/' . $product['id']) ?>"
               class="list-group-item list-group-item-action">
                <div class="d-flex justify-content-between">
                    <span><?= esc($product['name']) ?></span>
                    <span class="text-muted">$<?= number_format($product['price'], 2) ?></span>
                </div>
            </a>
        <?php endforeach; ?>
    </div>
</div>

<?php
// Using the cell in a view
echo view_cell('App\Cells\RecentProducts::render', ['limit' => 10]);

// Or with simpler syntax
echo view_cell('RecentProducts::render', ['limit' => 10]);
```

### View Caching

Cache views for better performance:

```php
<?php
// In your controller
public function index()
{
    // Cache the view for 60 minutes
    $this->cachePage(3600);

    $data = [
        'products' => $this->productModel->findAll()
    ];

    return view('products/index', $data);
}

// Manual view caching
public function cachedView()
{
    $cache = \Config\Services::cache();
    $cacheKey = 'view_products_list';

    // Try to get from cache
    if (! $output = $cache->get($cacheKey)) {
        $data = [
            'products' => $this->productModel->findAll()
        ];

        $output = view('products/list', $data);

        // Cache for 1 hour
        $cache->save($cacheKey, $output, 3600);
    }

    return $output;
}

// Conditional caching
public function conditionalCache()
{
    $lastModified = $this->productModel->getLastModified();

    // Check if client has valid cache
    $this->response->setCache([
        'etag' => md5($lastModified),
        'last-modified' => $lastModified,
        'max-age' => 0,
        's-maxage' => 3600,
    ]);

    if ($this->response->isNotModified($this->request)) {
        return $this->response;
    }

    // Generate fresh content
    return view('products/index', $this->getData());
}
```

### View Parser

Use the Parser class for template-like syntax:

```php
<!-- app/Views/templates/email_template.php -->
<h1>Hello {name}!</h1>
<p>Welcome to {site_name}.</p>

<h2>Your Recent Orders:</h2>
<ul>
    {orders}
        <li>
            Order #{order_id} - ${amount}
            <small>({status})</small>
        </li>
    {/orders}
</ul>

{if logged_in}
    <p>You are currently logged in.</p>
{else}
    <p>Please log in to continue.</p>
{endif}

<footer>
    {include footer.php}
</footer>

<?php
// In your controller
public function parseTemplate()
{
    $parser = \Config\Services::parser();

    $data = [
        'name' => 'John Doe',
        'site_name' => 'MyApp',
        'orders' => [
            ['order_id' => 1001, 'amount' => 99.99, 'status' => 'Shipped'],
            ['order_id' => 1002, 'amount' => 149.99, 'status' => 'Processing'],
            ['order_id' => 1003, 'amount' => 79.99, 'status' => 'Delivered'],
        ],
        'logged_in' => true
    ];

    return $parser->setData($data)
                  ->render('templates/email_template');
}

// Advanced parser with filters
$parser->setData($data, 'raw')        // Don't escape
       ->setData($safeData, 'html')   // HTML escape
       ->setData($jsData, 'js');      // JavaScript escape
```

### View Decorators

Create decorators for consistent formatting:

```php
<?php
// app/Libraries/ViewDecorators.php
namespace App\Libraries;

class ViewDecorators
{
    public static function formatCurrency($amount, $currency = 'USD')
    {
        $symbols = [
            'USD' => '$',
            'EUR' => '€',
            'GBP' => '£',
            'JPY' => '¥'
        ];

        $symbol = $symbols[$currency] ?? $currency;

        if ($currency === 'JPY') {
            return $symbol . number_format($amount, 0);
        }

        return $symbol . number_format($amount, 2);
    }

    public static function formatDate($date, $format = 'M d, Y')
    {
        if (!$date) {
            return '';
        }

        if (is_string($date)) {
            $date = strtotime($date);
        }

        return date($format, $date);
    }

    public static function timeAgo($datetime)
    {
        $time = is_string($datetime) ? strtotime($datetime) : $datetime;
        $timeDiff = time() - $time;

        if ($timeDiff < 60) {
            return 'just now';
        } elseif ($timeDiff < 3600) {
            return floor($timeDiff / 60) . ' minutes ago';
        } elseif ($timeDiff < 86400) {
            return floor($timeDiff / 3600) . ' hours ago';
        } elseif ($timeDiff < 604800) {
            return floor($timeDiff / 86400) . ' days ago';
        } else {
            return date('M d, Y', $time);
        }
    }

    public static function statusBadge($status)
    {
        $classes = [
            'active' => 'success',
            'pending' => 'warning',
            'completed' => 'info',
            'cancelled' => 'danger',
            'draft' => 'secondary'
        ];

        $class = $classes[strtolower($status)] ?? 'primary';

        return '<span class="badge bg-' . $class . '">' .
               esc(ucfirst($status)) . '</span>';
    }

    public static function thumbnail($image, $size = 'medium', $class = '')
    {
        if (!$image) {
            $image = 'no-image.png';
        }

        $sizes = [
            'small' => '150x150',
            'medium' => '300x300',
            'large' => '600x600'
        ];

        $dimension = $sizes[$size] ?? '300x300';

        return '<img src="' . base_url('uploads/thumbs/' . $dimension . '/' . $image) . '"
                     class="img-thumbnail ' . $class . '"
                     alt="' . esc($image) . '">';
    }

    public static function pagination($pager, $group = 'default')
    {
        if (!$pager->hasMore($group)) {
            return '';
        }

        return $pager->links($group, 'bootstrap_pagination');
    }
}

// Usage in views
use App\Libraries\ViewDecorators as VD;

echo VD::formatCurrency($product['price']);
echo VD::formatDate($order['created_at']);
echo VD::timeAgo($comment['posted_at']);
echo VD::statusBadge($order['status']);
echo VD::thumbnail($product['image'], 'small');
```

## Forms in Views

### Form Helper

CodeIgniter's Form Helper simplifies form creation:

```php
<!-- app/Views/products/create.php -->
<?= $this->extend('layouts/main') ?>

<?= $this->section('content') ?>
<div class="row">
    <div class="col-md-8 mx-auto">
        <div class="card">
            <div class="card-header">
                <h4>Add New Product</h4>
            </div>
            <div class="card-body">
                <?= form_open_multipart('products/store', ['id' => 'productForm']) ?>

                <?= csrf_field() ?>

                <div class="mb-3">
                    <?= form_label('Product Name', 'name', ['class' => 'form-label']) ?>
                    <?= form_input([
                        'name' => 'name',
                        'id' => 'name',
                        'class' => 'form-control' . (isset($errors['name']) ? ' is-invalid' : ''),
                        'value' => old('name'),
                        'placeholder' => 'Enter product name',
                        'required' => true
                    ]) ?>
                    <?php if (isset($errors['name'])): ?>
                        <div class="invalid-feedback">
                            <?= esc($errors['name']) ?>
                        </div>
                    <?php endif; ?>
                </div>

                <div class="mb-3">
                    <?= form_label('Category', 'category_id', ['class' => 'form-label']) ?>
                    <?= form_dropdown('category_id', $categories, old('category_id'), [
                        'class' => 'form-select',
                        'id' => 'category_id'
                    ]) ?>
                </div>

                <div class="row">
                    <div class="col-md-6 mb-3">
                        <?= form_label('Price', 'price', ['class' => 'form-label']) ?>
                        <div class="input-group">
                            <span class="input-group-text">$</span>
                            <?= form_input([
                                'name' => 'price',
                                'id' => 'price',
                                'type' => 'number',
                                'step' => '0.01',
                                'class' => 'form-control',
                                'value' => old('price', 0),
                                'min' => 0
                            ]) ?>
                        </div>
                    </div>

                    <div class="col-md-6 mb-3">
                        <?= form_label('Stock Quantity', 'stock', ['class' => 'form-label']) ?>
                        <?= form_input([
                            'name' => 'stock',
                            'id' => 'stock',
                            'type' => 'number',
                            'class' => 'form-control',
                            'value' => old('stock', 0),
                            'min' => 0
                        ]) ?>
                    </div>
                </div>

                <div class="mb-3">
                    <?= form_label('Description', 'description', ['class' => 'form-label']) ?>
                    <?= form_textarea([
                        'name' => 'description',
                        'id' => 'description',
                        'class' => 'form-control',
                        'rows' => 4,
                        'value' => old('description')
                    ]) ?>
                </div>

                <div class="mb-3">
                    <?= form_label('Product Image', 'image', ['class' => 'form-label']) ?>
                    <?= form_upload([
                        'name' => 'image',
                        'id' => 'image',
                        'class' => 'form-control',
                        'accept' => 'image/*'
                    ]) ?>
                    <div class="form-text">
                        Accepted formats: JPG, PNG, GIF. Max size: 2MB
                    </div>
                </div>

                <div class="mb-3">
                    <div class="form-check">
                        <?= form_checkbox([
                            'name' => 'is_featured',
                            'id' => 'is_featured',
                            'value' => '1',
                            'checked' => old('is_featured'),
                            'class' => 'form-check-input'
                        ]) ?>
                        <?= form_label('Feature this product', 'is_featured', [
                            'class' => 'form-check-label'
                        ]) ?>
                    </div>

                    <div class="form-check">
                        <?= form_checkbox([
                            'name' => 'is_active',
                            'id' => 'is_active',
                            'value' => '1',
                            'checked' => old('is_active', true),
                            'class' => 'form-check-input'
                        ]) ?>
                        <?= form_label('Active', 'is_active', [
                            'class' => 'form-check-label'
                        ]) ?>
                    </div>
                </div>

                <div class="d-grid gap-2 d-md-flex justify-content-md-end">
                    <a href="<?= site_url('products') ?>" class="btn btn-secondary">Cancel</a>
                    <?= form_submit('submit', 'Save Product', ['class' => 'btn btn-primary']) ?>
                </div>

                <?= form_close() ?>
            </div>
        </div>
    </div>
</div>
<?= $this->endSection() ?>

<?= $this->section('javascript') ?>
<script>
$(document).ready(function() {
    $('#productForm').on('submit', function(e) {
        // Client-side validation
        var price = parseFloat($('#price').val());
        if (price <= 0) {
            e.preventDefault();
            alert('Price must be greater than 0');
            return false;
        }
    });

    // Image preview
    $('#image').on('change', function() {
        var file = this.files[0];
        if (file) {
            var reader = new FileReader();
            reader.onload = function(e) {
                $('#imagePreview').attr('src', e.target.result).show();
            }
            reader.readAsDataURL(file);
        }
    });
});
</script>
<?= $this->endSection() ?>
```

### Validation Errors Display

Create a reusable validation errors component:

```php
<!-- app/Views/components/validation_errors.php -->
<?php if (isset($validation) && $validation->hasError($field)): ?>
    <div class="invalid-feedback d-block">
        <?= $validation->getError($field) ?>
    </div>
<?php endif; ?>

<!-- app/Views/components/form_group.php -->
<div class="mb-3">
    <label for="<?= $field ?>" class="form-label">
        <?= $label ?>
        <?php if ($required ?? false): ?>
            <span class="text-danger">*</span>
        <?php endif; ?>
    </label>

    <?php if ($type === 'textarea'): ?>
        <textarea
            name="<?= $field ?>"
            id="<?= $field ?>"
            class="form-control <?= isset($validation) && $validation->hasError($field) ? 'is-invalid' : '' ?>"
            rows="<?= $rows ?? 3 ?>"
            <?= $required ?? false ? 'required' : '' ?>
        ><?= old($field, $value ?? '') ?></textarea>
    <?php elseif ($type === 'select'): ?>
        <select
            name="<?= $field ?>"
            id="<?= $field ?>"
            class="form-select <?= isset($validation) && $validation->hasError($field) ? 'is-invalid' : '' ?>"
            <?= $required ?? false ? 'required' : '' ?>
        >
            <option value="">Select <?= $label ?></option>
            <?php foreach ($options as $key => $option): ?>
                <option value="<?= $key ?>" <?= old($field, $value ?? '') == $key ? 'selected' : '' ?>>
                    <?= $option ?>
                </option>
            <?php endforeach; ?>
        </select>
    <?php else: ?>
        <input
            type="<?= $type ?? 'text' ?>"
            name="<?= $field ?>"
            id="<?= $field ?>"
            class="form-control <?= isset($validation) && $validation->hasError($field) ? 'is-invalid' : '' ?>"
            value="<?= old($field, $value ?? '') ?>"
            <?= $required ?? false ? 'required' : '' ?>
            <?= isset($min) ? 'min="' . $min . '"' : '' ?>
            <?= isset($max) ? 'max="' . $max . '"' : '' ?>
            <?= isset($step) ? 'step="' . $step . '"' : '' ?>
        >
    <?php endif; ?>

    <?php if (isset($help)): ?>
        <div class="form-text"><?= $help ?></div>
    <?php endif; ?>

    <?= view('components/validation_errors', ['field' => $field, 'validation' => $validation ?? null]) ?>
</div>

<!-- Usage -->
<?= view('components/form_group', [
    'field' => 'email',
    'label' => 'Email Address',
    'type' => 'email',
    'required' => true,
    'help' => 'We\'ll never share your email.',
    'validation' => $validation
]) ?>
```

## AJAX Views and JSON Responses

### AJAX Content Loading

```php
<!-- app/Views/products/ajax_list.php -->
<?php if ($isAjax): ?>
    <!-- Return only the content for AJAX requests -->
    <?php foreach ($products as $product): ?>
        <div class="col-md-4 mb-4">
            <?= view('products/_product_card', ['product' => $product]) ?>
        </div>
    <?php endforeach; ?>
<?php else: ?>
    <!-- Return full page for regular requests -->
    <?= $this->extend('layouts/main') ?>

    <?= $this->section('content') ?>
    <div id="productList" class="row">
        <?php foreach ($products as $product): ?>
            <div class="col-md-4 mb-4">
                <?= view('products/_product_card', ['product' => $product]) ?>
            </div>
        <?php endforeach; ?>
    </div>

    <button id="loadMore" class="btn btn-primary" data-page="2">
        Load More
    </button>
    <?= $this->endSection() ?>

    <?= $this->section('javascript') ?>
    <script>
    $('#loadMore').on('click', function() {
        var btn = $(this);
        var page = btn.data('page');

        $.ajax({
            url: '<?= site_url("products/ajax-list") ?>',
            type: 'GET',
            data: { page: page },
            beforeSend: function() {
                btn.prop('disabled', true).text('Loading...');
            },
            success: function(response) {
                $('#productList').append(response);
                btn.data('page', page + 1);
                btn.prop('disabled', false).text('Load More');

                if (response.trim() === '') {
                    btn.hide();
                }
            },
            error: function() {
                alert('Error loading products');
                btn.prop('disabled', false).text('Load More');
            }
        });
    });
    </script>
    <?= $this->endSection() ?>
<?php endif; ?>

<?php
// In controller
public function ajaxList()
{
    $page = $this->request->getGet('page') ?? 1;

    $data = [
        'products' => $this->productModel->paginate(9, 'default', $page),
        'isAjax' => $this->request->isAJAX()
    ];

    if ($this->request->isAJAX()) {
        return view('products/ajax_list', $data);
    }

    return view('products/index', $data);
}
```

### JSON API Views

```php
<?php
// app/Views/api/product_response.php
// Can be used for consistent API responses

$response = [
    'success' => $success ?? true,
    'message' => $message ?? null,
    'data' => $data ?? null,
    'errors' => $errors ?? null,
    'meta' => [
        'timestamp' => time(),
        'version' => '1.0'
    ]
];

if (isset($pagination)) {
    $response['pagination'] = [
        'current_page' => $pagination['current_page'],
        'total_pages' => $pagination['total_pages'],
        'per_page' => $pagination['per_page'],
        'total_items' => $pagination['total_items']
    ];
}

header('Content-Type: application/json');
echo json_encode($response, JSON_PRETTY_PRINT);

// In controller
public function apiProducts()
{
    $products = $this->productModel->paginate(20);
    $pager = $this->productModel->pager;

    $data = [
        'success' => true,
        'data' => $products,
        'pagination' => [
            'current_page' => $pager->getCurrentPage(),
            'total_pages' => $pager->getPageCount(),
            'per_page' => 20,
            'total_items' => $pager->getTotal()
        ]
    ];

    return $this->response->setJSON($data);
    // Or use view for consistent formatting
    // return view('api/product_response', $data);
}
```

## Internationalization in Views

### Multi-language Support

```php
<!-- app/Language/en/App.php -->
<?php
return [
    'welcome' => 'Welcome to our application',
    'hello' => 'Hello, {name}!',
    'products' => [
        'title' => 'Products',
        'add_new' => 'Add New Product',
        'edit' => 'Edit Product',
        'delete' => 'Delete Product',
        'confirm_delete' => 'Are you sure you want to delete this product?',
        'no_products' => 'No products found',
        'in_stock' => 'In Stock',
        'out_of_stock' => 'Out of Stock',
    ],
    'buttons' => [
        'save' => 'Save',
        'cancel' => 'Cancel',
        'delete' => 'Delete',
        'edit' => 'Edit',
        'view' => 'View Details',
    ],
    'messages' => [
        'success' => 'Operation completed successfully',
        'error' => 'An error occurred',
        'saved' => 'Data has been saved',
        'deleted' => 'Item has been deleted',
    ]
];

<!-- app/Language/es/App.php -->
<?php
return [
    'welcome' => 'Bienvenido a nuestra aplicación',
    'hello' => '¡Hola, {name}!',
    'products' => [
        'title' => 'Productos',
        'add_new' => 'Agregar Nuevo Producto',
        'edit' => 'Editar Producto',
        'delete' => 'Eliminar Producto',
        'confirm_delete' => '¿Está seguro de que desea eliminar este producto?',
        'no_products' => 'No se encontraron productos',
        'in_stock' => 'En Stock',
        'out_of_stock' => 'Agotado',
    ],
    // ... más traducciones
];

<!-- Using in views -->
<h1><?= lang('App.products.title') ?></h1>
<p><?= lang('App.hello', ['name' => $username]) ?></p>

<button class="btn btn-primary">
    <?= lang('App.buttons.save') ?>
</button>

<?php if ($product['stock'] > 0): ?>
    <span class="badge bg-success">
        <?= lang('App.products.in_stock') ?>
    </span>
<?php else: ?>
    <span class="badge bg-danger">
        <?= lang('App.products.out_of_stock') ?>
    </span>
<?php endif; ?>
```

## View Optimization

### Minifying HTML Output

```php
<?php
// app/Filters/MinifyHtml.php
namespace App\Filters;

use CodeIgniter\HTTP\RequestInterface;
use CodeIgniter\HTTP\ResponseInterface;
use CodeIgniter\Filters\FilterInterface;

class MinifyHtml implements FilterInterface
{
    public function before(RequestInterface $request, $arguments = null)
    {
        // Nothing to do here
    }

    public function after(RequestInterface $request, ResponseInterface $response, $arguments = null)
    {
        if (!ENVIRONMENT === 'production') {
            return;
        }

        $output = $response->getBody();

        // Remove HTML comments
        $output = preg_replace('/<!--(?!<!)[^\[>].*?-->/s', '', $output);

        // Remove unnecessary whitespace
        $output = preg_replace('/\s+/', ' ', $output);

        // Remove whitespace around tags
        $output = preg_replace('/>\s+</', '><', $output);

        $response->setBody($output);
    }
}

// Register in app/Config/Filters.php
public $aliases = [
    'minify' => MinifyHtml::class,
];

public $globals = [
    'after' => [
        'minify'
    ],
];
```

### Asset Management

```php
<!-- app/Views/helpers/assets.php -->
<?php
function asset_url($path, $versioning = true)
{
    $fullPath = FCPATH . 'assets/' . $path;

    if ($versioning && file_exists($fullPath)) {
        $version = filemtime($fullPath);
        return base_url('assets/' . $path . '?v=' . $version);
    }

    return base_url('assets/' . $path);
}

function css($files)
{
    if (!is_array($files)) {
        $files = [$files];
    }

    $output = '';
    foreach ($files as $file) {
        $output .= '<link rel="stylesheet" href="' . asset_url('css/' . $file) . '">' . "\n";
    }

    return $output;
}

function js($files)
{
    if (!is_array($files)) {
        $files = [$files];
    }

    $output = '';
    foreach ($files as $file) {
        $output .= '<script src="' . asset_url('js/' . $file) . '"></script>' . "\n";
    }

    return $output;
}

// Usage in views
<?= css(['bootstrap.min.css', 'style.css']) ?>
<?= js(['jquery.min.js', 'bootstrap.bundle.min.js', 'app.js']) ?>
```

### Lazy Loading Images

```php
<!-- app/Views/components/lazy_image.php -->
<img
    src="<?= base_url('assets/images/placeholder.svg') ?>"
    data-src="<?= $src ?>"
    class="lazy <?= $class ?? '' ?>"
    alt="<?= esc($alt ?? '') ?>"
    <?= isset($width) ? 'width="' . $width . '"' : '' ?>
    <?= isset($height) ? 'height="' . $height . '"' : '' ?>
>

<script>
document.addEventListener("DOMContentLoaded", function() {
    const lazyImages = document.querySelectorAll('img.lazy');

    const imageObserver = new IntersectionObserver((entries, observer) => {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                const img = entry.target;
                img.src = img.dataset.src;
                img.classList.remove('lazy');
                observer.unobserve(img);
            }
        });
    });

    lazyImages.forEach(img => imageObserver.observe(img));
});
</script>

<!-- Usage -->
<?= view('components/lazy_image', [
    'src' => base_url('uploads/products/' . $product['image']),
    'alt' => $product['name'],
    'class' => 'img-fluid'
]) ?>
```

## Custom View Renderers

### Markdown Renderer

```php
<?php
// app/Libraries/MarkdownView.php
namespace App\Libraries;

use Parsedown;

class MarkdownView
{
    protected $parsedown;

    public function __construct()
    {
        $this->parsedown = new Parsedown();
        $this->parsedown->setSafeMode(true);
    }

    public function render($markdown, $data = [])
    {
        // Replace variables in markdown
        foreach ($data as $key => $value) {
            if (is_string($value)) {
                $markdown = str_replace('{{' . $key . '}}', $value, $markdown);
            }
        }

        // Convert to HTML
        $html = $this->parsedown->text($markdown);

        // Wrap in layout if needed
        return view('layouts/markdown', ['content' => $html]);
    }

    public function renderFile($file, $data = [])
    {
        $markdown = file_get_contents(APPPATH . 'Views/markdown/' . $file);
        return $this->render($markdown, $data);
    }
}

// Usage in controller
public function documentation()
{
    $markdown = new MarkdownView();
    return $markdown->renderFile('documentation.md', [
        'version' => '1.0.0',
        'author' => 'John Doe'
    ]);
}
```

### PDF View Renderer

```php
<?php
// app/Libraries/PdfView.php
namespace App\Libraries;

use Dompdf\Dompdf;

class PdfView
{
    protected $dompdf;

    public function __construct()
    {
        $this->dompdf = new Dompdf();
    }

    public function render($view, $data = [], $options = [])
    {
        // Render view to HTML
        $html = view($view, $data);

        // Load HTML
        $this->dompdf->loadHtml($html);

        // Set options
        $this->dompdf->setPaper(
            $options['paper'] ?? 'A4',
            $options['orientation'] ?? 'portrait'
        );

        // Render PDF
        $this->dompdf->render();

        // Output
        if ($options['download'] ?? false) {
            $this->dompdf->stream(
                $options['filename'] ?? 'document.pdf',
                ['Attachment' => true]
            );
        } else {
            $this->dompdf->stream(
                $options['filename'] ?? 'document.pdf',
                ['Attachment' => false]
            );
        }
    }
}

// Usage
public function invoice($id)
{
    $pdf = new PdfView();

    $data = [
        'invoice' => $this->invoiceModel->find($id),
        'items' => $this->invoiceItemModel->where('invoice_id', $id)->find()
    ];

    return $pdf->render('invoices/pdf_template', $data, [
        'download' => true,
        'filename' => 'invoice_' . $id . '.pdf'
    ]);
}
```

## Testing Views

```php
<?php
// tests/Views/ProductViewTest.php
namespace Tests\Views;

use CodeIgniter\Test\CIUnitTestCase;

class ProductViewTest extends CIUnitTestCase
{
    public function testProductListView()
    {
        $data = [
            'products' => [
                ['id' => 1, 'name' => 'Product 1', 'price' => 99.99],
                ['id' => 2, 'name' => 'Product 2', 'price' => 149.99],
            ]
        ];

        $output = view('products/list', $data);

        // Assert view contains expected content
        $this->assertStringContainsString('Product 1', $output);
        $this->assertStringContainsString('$99.99', $output);
        $this->assertStringContainsString('Product 2', $output);
    }

    public function testViewWithEmptyData()
    {
        $output = view('products/list', ['products' => []]);

        $this->assertStringContainsString('No products found', $output);
    }

    public function testViewEscaping()
    {
        $data = [
            'product' => [
                'name' => '<script>alert("XSS")</script>',
                'description' => 'Test product'
            ]
        ];

        $output = view('products/detail', $data);

        // Should be escaped
        $this->assertStringNotContainsString('<script>', $output);
        $this->assertStringContainsString('&lt;script&gt;', $output);
    }
}
```

## View Best Practices

1. **Always escape output** - Use `esc()` for user-generated content
2. **Use layouts** - Create consistent page structures
3. **Break into partials** - Reuse common components
4. **Keep logic minimal** - Views should focus on presentation
5. **Use View Cells** - For self-contained components
6. **Cache when possible** - Cache expensive view operations
7. **Optimize assets** - Minify CSS/JS, compress images
8. **Implement lazy loading** - For images and heavy content
9. **Use semantic HTML** - For accessibility and SEO
10. **Test your views** - Ensure they handle edge cases

## Summary

Views are the face of your application, transforming data into meaningful presentations. CodeIgniter's view system provides flexibility and power while maintaining simplicity. From basic templates to complex components, you have all the tools needed to create dynamic, efficient user interfaces.

Key takeaways:
- Views separate presentation from logic
- Always escape output to prevent XSS attacks
- Use layouts and partials for reusability
- View Cells create self-contained components
- Parser provides template-like syntax
- Form helpers simplify form creation
- Support AJAX with conditional rendering
- Implement internationalization for global apps
- Optimize views with caching and minification
- Test views to ensure reliability

With MVC fundamentals complete, we're ready to build our GetItDone task manager application!