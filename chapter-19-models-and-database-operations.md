# Chapter 19: Models and Database Operations

Models are where your data lives and breathes in CodeIgniter. They handle all database interactions, business logic, and data validation. This chapter dives deep into CodeIgniter's powerful model system, Query Builder, database migrations, and advanced database operations that will make you a data manipulation master.

## Understanding CodeIgniter Models

Models in CodeIgniter 4 extend the `Model` class, providing a wealth of built-in functionality for database operations. They follow the Active Record pattern, making database interactions intuitive and secure.

### Creating Your First Model

```php
<?php
namespace App\Models;

use CodeIgniter\Model;

class UserModel extends Model
{
    // Table configuration
    protected $table            = 'users';
    protected $primaryKey       = 'id';
    protected $useAutoIncrement = true;
    protected $returnType       = 'array';  // or 'object' or 'App\Entities\User'
    protected $useSoftDeletes   = true;
    protected $protectFields    = true;

    // Fields that can be set during insert/update
    protected $allowedFields = [
        'username', 'email', 'password', 'first_name', 'last_name',
        'phone', 'address', 'city', 'country', 'postal_code',
        'avatar', 'bio', 'website', 'is_active', 'role'
    ];

    // Dates
    protected $useTimestamps = true;
    protected $dateFormat    = 'datetime';
    protected $createdField  = 'created_at';
    protected $updatedField  = 'updated_at';
    protected $deletedField  = 'deleted_at';

    // Validation
    protected $validationRules = [
        'username'   => 'required|alpha_numeric_space|min_length[3]|max_length[30]|is_unique[users.username,id,{id}]',
        'email'      => 'required|valid_email|is_unique[users.email,id,{id}]',
        'password'   => 'required|min_length[8]',
        'first_name' => 'required|alpha_space|max_length[50]',
        'last_name'  => 'required|alpha_space|max_length[50]',
        'phone'      => 'permit_empty|regex_match[/^[0-9\-\(\)\/\+\s]*$/]',
        'website'    => 'permit_empty|valid_url',
        'role'       => 'required|in_list[admin,moderator,user]'
    ];

    protected $validationMessages = [
        'username' => [
            'required'    => 'Username is required',
            'min_length'  => 'Username must be at least 3 characters',
            'is_unique'   => 'This username is already taken'
        ],
        'email' => [
            'required'    => 'Email address is required',
            'valid_email' => 'Please provide a valid email address',
            'is_unique'   => 'This email is already registered'
        ]
    ];

    protected $skipValidation       = false;
    protected $cleanValidationRules = true;

    // Callbacks
    protected $allowCallbacks = true;
    protected $beforeInsert   = ['hashPassword'];
    protected $afterInsert    = ['logUserCreation'];
    protected $beforeUpdate   = ['hashPassword'];
    protected $afterUpdate    = [];
    protected $beforeFind     = [];
    protected $afterFind      = ['hidePassword'];
    protected $beforeDelete   = ['checkCanDelete'];
    protected $afterDelete    = ['cleanupUserData'];

    // Callback methods
    protected function hashPassword(array $data)
    {
        if (isset($data['data']['password'])) {
            $data['data']['password'] = password_hash($data['data']['password'], PASSWORD_DEFAULT);
        }
        return $data;
    }

    protected function hidePassword(array $data)
    {
        // Hide password from results
        if (isset($data['data'])) {
            foreach ($data['data'] as &$row) {
                if (is_array($row)) {
                    unset($row['password']);
                } elseif (is_object($row)) {
                    unset($row->password);
                }
            }
        }
        return $data;
    }

    protected function logUserCreation(array $data)
    {
        if ($data['result']) {
            log_message('info', 'New user created with ID: ' . $data['id']);
        }
        return $data;
    }

    protected function checkCanDelete(array $data)
    {
        // Prevent deletion of admin users
        $user = $this->find($data['id'][0]);
        if ($user && $user['role'] === 'admin') {
            throw new \Exception('Cannot delete admin users');
        }
        return $data;
    }

    protected function cleanupUserData(array $data)
    {
        // Clean up related data after user deletion
        if ($data['result']) {
            $db = \Config\Database::connect();
            $userId = $data['id'][0];

            // Delete user's posts
            $db->table('posts')->where('user_id', $userId)->delete();

            // Delete user's comments
            $db->table('comments')->where('user_id', $userId)->delete();

            log_message('info', "Cleaned up data for deleted user: {$userId}");
        }
        return $data;
    }
}
```

### Basic CRUD Operations

CodeIgniter models provide simple methods for all CRUD operations:

```php
<?php
// In your controller
$userModel = new \App\Models\UserModel();

// CREATE - Insert a new record
$userData = [
    'username'   => 'johndoe',
    'email'      => 'john@example.com',
    'password'   => 'secret123',
    'first_name' => 'John',
    'last_name'  => 'Doe',
    'role'       => 'user'
];

$userId = $userModel->insert($userData);

if ($userId === false) {
    $errors = $userModel->errors();
    // Handle validation errors
}

// Alternative with save() method
$userModel->save($userData);

// READ - Find records
// Find by primary key
$user = $userModel->find($userId);

// Find multiple by IDs
$users = $userModel->find([1, 2, 3]);

// Find all records
$allUsers = $userModel->findAll();

// Find with limit and offset
$users = $userModel->findAll(10, 20);

// Find first record
$firstUser = $userModel->first();

// UPDATE - Update existing records
$updateData = [
    'id'         => $userId,
    'first_name' => 'Jonathan',
    'last_name'  => 'Doe'
];

$userModel->save($updateData);

// Or update directly
$userModel->update($userId, [
    'first_name' => 'Jonathan'
]);

// Update multiple records
$userModel->update([1, 2, 3], [
    'is_active' => true
]);

// UPDATE with where conditions
$userModel->where('role', 'user')
          ->set(['is_active' => false])
          ->update();

// DELETE - Delete records
$userModel->delete($userId);

// Delete multiple
$userModel->delete([1, 2, 3]);

// Delete with conditions
$userModel->where('created_at <', '2023-01-01')
          ->delete();

// Soft delete (if enabled)
$userModel->delete($userId); // Marks as deleted, doesn't remove from database

// Restore soft deleted record
$userModel->restore($userId);

// Find including soft deleted
$userModel->withDeleted()->find($userId);

// Find only soft deleted
$userModel->onlyDeleted()->findAll();

// Permanently delete
$userModel->purgeDeleted();
```

### Advanced Model Queries

Models can use the Query Builder for complex queries:

```php
<?php
class ProductModel extends Model
{
    protected $table = 'products';
    protected $allowedFields = ['name', 'price', 'category_id', 'stock', 'description'];

    // Custom query methods
    public function getActiveProducts($limit = 10)
    {
        return $this->where('is_active', 1)
                    ->where('stock >', 0)
                    ->orderBy('created_at', 'DESC')
                    ->findAll($limit);
    }

    public function getProductsByCategory($categoryId, $sortBy = 'name')
    {
        return $this->where('category_id', $categoryId)
                    ->orderBy($sortBy)
                    ->findAll();
    }

    public function searchProducts($keyword, $filters = [])
    {
        $builder = $this->builder();

        // Text search
        $builder->groupStart()
                ->like('name', $keyword)
                ->orLike('description', $keyword)
                ->orLike('sku', $keyword)
                ->groupEnd();

        // Apply filters
        if (!empty($filters['min_price'])) {
            $builder->where('price >=', $filters['min_price']);
        }

        if (!empty($filters['max_price'])) {
            $builder->where('price <=', $filters['max_price']);
        }

        if (!empty($filters['categories'])) {
            $builder->whereIn('category_id', $filters['categories']);
        }

        if (!empty($filters['in_stock'])) {
            $builder->where('stock >', 0);
        }

        // Sort
        $sortField = $filters['sort_by'] ?? 'relevance';
        $sortOrder = $filters['sort_order'] ?? 'DESC';

        switch ($sortField) {
            case 'price_low':
                $builder->orderBy('price', 'ASC');
                break;
            case 'price_high':
                $builder->orderBy('price', 'DESC');
                break;
            case 'newest':
                $builder->orderBy('created_at', 'DESC');
                break;
            default:
                // Relevance - order by match quality
                $builder->orderBy("(CASE
                    WHEN name LIKE '{$keyword}%' THEN 1
                    WHEN name LIKE '%{$keyword}%' THEN 2
                    WHEN description LIKE '%{$keyword}%' THEN 3
                    ELSE 4
                END)", 'ASC');
        }

        return $builder->paginate(20);
    }

    public function getProductWithDetails($productId)
    {
        return $this->select('products.*, categories.name as category_name, brands.name as brand_name')
                    ->join('categories', 'categories.id = products.category_id', 'left')
                    ->join('brands', 'brands.id = products.brand_id', 'left')
                    ->where('products.id', $productId)
                    ->first();
    }

    public function getRelatedProducts($productId, $limit = 5)
    {
        $product = $this->find($productId);

        if (!$product) {
            return [];
        }

        return $this->where('category_id', $product['category_id'])
                    ->where('id !=', $productId)
                    ->where('is_active', 1)
                    ->orderBy('RAND()')
                    ->findAll($limit);
    }

    public function updateStock($productId, $quantity, $operation = 'decrease')
    {
        $builder = $this->builder();

        if ($operation === 'decrease') {
            $builder->set('stock', 'stock - ' . $quantity, false);
        } else {
            $builder->set('stock', 'stock + ' . $quantity, false);
        }

        return $builder->where('id', $productId)
                       ->where('stock >=', $quantity) // Prevent negative stock
                       ->update();
    }

    public function getBestSellers($days = 30, $limit = 10)
    {
        $db = \Config\Database::connect();

        return $db->table('products p')
                  ->select('p.*, COUNT(oi.product_id) as sales_count, SUM(oi.quantity) as total_sold')
                  ->join('order_items oi', 'oi.product_id = p.id')
                  ->join('orders o', 'o.id = oi.order_id')
                  ->where('o.created_at >=', date('Y-m-d', strtotime("-{$days} days")))
                  ->where('o.status', 'completed')
                  ->groupBy('p.id')
                  ->orderBy('total_sold', 'DESC')
                  ->limit($limit)
                  ->get()
                  ->getResultArray();
    }
}
```

## Query Builder

CodeIgniter's Query Builder provides a database-agnostic way to build queries:

### Select Queries

```php
<?php
$db = \Config\Database::connect();
$builder = $db->table('users');

// Basic select
$query = $builder->get();
$results = $query->getResult();

// Select specific columns
$builder->select('id, username, email')
        ->get();

// Select with alias
$builder->select('username as user_name')
        ->get();

// Select with functions
$builder->select('COUNT(*) as user_count')
        ->get();

// Select distinct
$builder->distinct()
        ->select('country')
        ->get();

// Select max/min/avg/sum
$builder->selectMax('price', 'max_price')
        ->selectMin('price', 'min_price')
        ->selectAvg('price', 'avg_price')
        ->selectSum('quantity', 'total_quantity')
        ->get();

// Complex select with CASE
$builder->select("
    id,
    name,
    CASE
        WHEN age < 18 THEN 'Minor'
        WHEN age BETWEEN 18 AND 65 THEN 'Adult'
        ELSE 'Senior'
    END as age_group
")->get();
```

### Where Conditions

```php
<?php
// Simple where
$builder->where('status', 'active');

// Multiple where conditions
$builder->where('status', 'active')
        ->where('role', 'user');

// Where with operators
$builder->where('age >', 18)
        ->where('created_at <=', '2024-01-01');

// Or where
$builder->where('status', 'active')
        ->orWhere('role', 'admin');

// Where in
$builder->whereIn('id', [1, 2, 3, 4, 5]);

// Where not in
$builder->whereNotIn('status', ['deleted', 'suspended']);

// Where null
$builder->where('deleted_at', null);

// Where not null
$builder->where('email !=', null);

// Where between
$builder->where('age >=', 18)
        ->where('age <=', 65);

// Or using between (custom)
$builder->where('created_at BETWEEN "2024-01-01" AND "2024-12-31"');

// Like
$builder->like('name', 'john');           // %john%
$builder->like('name', 'john', 'after');  // john%
$builder->like('name', 'john', 'before'); // %john
$builder->like('name', 'john', 'both');   // %john%

// Or like
$builder->like('name', 'john')
        ->orLike('email', 'john');

// Not like
$builder->notLike('name', 'admin');

// Group where conditions
$builder->groupStart()
            ->where('age >', 18)
            ->where('age <', 65)
        ->groupEnd()
        ->orGroupStart()
            ->where('role', 'admin')
            ->where('is_super', 1)
        ->groupEnd();

// Having (with group by)
$builder->select('country, COUNT(*) as user_count')
        ->groupBy('country')
        ->having('user_count >', 10);

// Complex having
$builder->select('category_id, AVG(price) as avg_price')
        ->groupBy('category_id')
        ->having('avg_price BETWEEN 50 AND 200');
```

### Joins

```php
<?php
// Inner join
$builder->select('users.*, profiles.bio')
        ->join('profiles', 'profiles.user_id = users.id');

// Left join
$builder->select('products.*, categories.name as category_name')
        ->join('categories', 'categories.id = products.category_id', 'left');

// Right join
$builder->join('orders', 'orders.user_id = users.id', 'right');

// Multiple joins
$builder->select('o.*, u.username, p.name as product_name')
        ->from('orders o')
        ->join('users u', 'u.id = o.user_id')
        ->join('order_items oi', 'oi.order_id = o.id')
        ->join('products p', 'p.id = oi.product_id');

// Join with complex conditions
$builder->join('posts', 'posts.user_id = users.id AND posts.status = "published"', 'left');

// Self join
$builder->select('e1.name as employee, e2.name as manager')
        ->from('employees e1')
        ->join('employees e2', 'e1.manager_id = e2.id', 'left');
```

### Ordering, Grouping, and Limiting

```php
<?php
// Order by
$builder->orderBy('created_at', 'DESC');

// Multiple order by
$builder->orderBy('category', 'ASC')
        ->orderBy('price', 'DESC');

// Random order
$builder->orderBy('RAND()');

// Custom order
$builder->orderBy('FIELD(status, "active", "pending", "inactive")');

// Group by
$builder->select('country, COUNT(*) as count')
        ->groupBy('country');

// Multiple group by
$builder->groupBy(['country', 'city']);

// Limit and offset
$builder->limit(10, 20); // 10 records starting from 20

// Just limit
$builder->limit(10);
```

### Insert, Update, Delete with Query Builder

```php
<?php
// INSERT
$data = [
    'username' => 'johndoe',
    'email'    => 'john@example.com',
    'status'   => 'active'
];

$builder->insert($data);
$insertId = $db->insertID();

// Batch insert
$data = [
    ['username' => 'user1', 'email' => 'user1@example.com'],
    ['username' => 'user2', 'email' => 'user2@example.com'],
    ['username' => 'user3', 'email' => 'user3@example.com']
];

$builder->insertBatch($data);

// INSERT with ON DUPLICATE KEY UPDATE (MySQL)
$builder->set($data)
        ->insert();

// UPDATE
$data = [
    'status' => 'inactive',
    'updated_at' => date('Y-m-d H:i:s')
];

$builder->where('id', 1)
        ->update($data);

// Update with increment
$builder->set('view_count', 'view_count + 1', false)
        ->where('id', 1)
        ->update();

// Batch update
$data = [
    ['id' => 1, 'status' => 'active'],
    ['id' => 2, 'status' => 'inactive'],
    ['id' => 3, 'status' => 'pending']
];

$builder->updateBatch($data, 'id');

// DELETE
$builder->where('id', 1)
        ->delete();

// Delete with multiple conditions
$builder->where('status', 'deleted')
        ->where('created_at <', '2023-01-01')
        ->delete();

// Empty table
$builder->emptyTable(); // DELETE FROM table

// Truncate table
$builder->truncate(); // TRUNCATE table
```

### Raw Queries

Sometimes you need to write raw SQL:

```php
<?php
$db = \Config\Database::connect();

// Raw query
$sql = "SELECT * FROM users WHERE status = ? AND role = ?";
$query = $db->query($sql, ['active', 'admin']);
$results = $query->getResultArray();

// Raw query with named bindings
$sql = "SELECT * FROM users WHERE status = :status: AND role = :role:";
$query = $db->query($sql, [
    'status' => 'active',
    'role'   => 'admin'
]);

// Get single result
$sql = "SELECT COUNT(*) as count FROM users";
$count = $db->query($sql)->getRow()->count;

// Execute query (for non-SELECT statements)
$sql = "UPDATE users SET last_login = NOW() WHERE id = ?";
$db->query($sql, [$userId]);

// Escape values
$name = $db->escape($userInput);
$sql = "SELECT * FROM users WHERE name = {$name}";

// Escape identifiers (table/column names)
$table = $db->escapeIdentifiers($tableName);
$sql = "SELECT * FROM {$table}";
```

## Database Transactions

Handle database transactions for data integrity:

```php
<?php
class OrderModel extends Model
{
    public function createOrder($orderData, $items)
    {
        $db = \Config\Database::connect();

        // Start transaction
        $db->transStart();

        try {
            // Insert order
            $this->insert($orderData);
            $orderId = $this->insertID();

            // Insert order items
            $orderItemModel = new OrderItemModel();
            foreach ($items as $item) {
                $item['order_id'] = $orderId;
                $orderItemModel->insert($item);

                // Update product stock
                $productModel = new ProductModel();
                $productModel->updateStock($item['product_id'], $item['quantity']);
            }

            // Update user points
            $userModel = new UserModel();
            $userModel->addPoints($orderData['user_id'], $orderData['total'] * 0.01);

            // Complete transaction
            $db->transComplete();

            if ($db->transStatus() === false) {
                throw new \Exception('Transaction failed');
            }

            return $orderId;

        } catch (\Exception $e) {
            // Rollback transaction
            $db->transRollback();
            log_message('error', 'Order creation failed: ' . $e->getMessage());
            return false;
        }
    }

    // Manual transaction control
    public function complexOperation()
    {
        $db = \Config\Database::connect();

        // Begin transaction
        $db->transBegin();

        try {
            // Multiple operations
            $db->table('table1')->insert($data1);
            $db->table('table2')->update($data2);
            $db->table('table3')->delete($id);

            // Check if we should commit
            if ($someCondition) {
                $db->transCommit();
                return true;
            } else {
                $db->transRollback();
                return false;
            }

        } catch (\Exception $e) {
            $db->transRollback();
            throw $e;
        }
    }

    // Nested transactions (savepoints)
    public function nestedTransaction()
    {
        $db = \Config\Database::connect();

        $db->transStart();

        // First operation
        $this->doSomething();

        // Create savepoint
        $db->transStart();

        try {
            // Nested operation
            $this->doSomethingElse();

            // Complete nested transaction
            $db->transComplete();

        } catch (\Exception $e) {
            // Rollback to savepoint
            $db->transRollback();
        }

        // Complete main transaction
        $db->transComplete();
    }
}
```

## Database Migrations

Migrations allow you to version control your database schema:

```php
<?php
namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateUsersTable extends Migration
{
    public function up()
    {
        // Add fields
        $this->forge->addField([
            'id' => [
                'type'           => 'INT',
                'constraint'     => 11,
                'unsigned'       => true,
                'auto_increment' => true,
            ],
            'username' => [
                'type'       => 'VARCHAR',
                'constraint' => '100',
                'unique'     => true,
            ],
            'email' => [
                'type'       => 'VARCHAR',
                'constraint' => '255',
                'unique'     => true,
            ],
            'password' => [
                'type'       => 'VARCHAR',
                'constraint' => '255',
            ],
            'first_name' => [
                'type'       => 'VARCHAR',
                'constraint' => '50',
                'null'       => true,
            ],
            'last_name' => [
                'type'       => 'VARCHAR',
                'constraint' => '50',
                'null'       => true,
            ],
            'avatar' => [
                'type'       => 'VARCHAR',
                'constraint' => '255',
                'null'       => true,
            ],
            'role' => [
                'type'       => 'ENUM',
                'constraint' => ['admin', 'moderator', 'user'],
                'default'    => 'user',
            ],
            'is_active' => [
                'type'       => 'BOOLEAN',
                'default'    => true,
            ],
            'last_login' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
            'created_at' => [
                'type' => 'DATETIME',
                'null' => false,
            ],
            'updated_at' => [
                'type' => 'DATETIME',
                'null' => false,
            ],
            'deleted_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
        ]);

        // Add primary key
        $this->forge->addKey('id', true);

        // Add indexes
        $this->forge->addKey('email');
        $this->forge->addKey('username');
        $this->forge->addKey(['role', 'is_active']);
        $this->forge->addKey('created_at');

        // Create table
        $this->forge->createTable('users');

        // Add foreign key (if needed)
        // $this->forge->addForeignKey('role_id', 'roles', 'id', 'CASCADE', 'CASCADE');
    }

    public function down()
    {
        $this->forge->dropTable('users');
    }
}
```

### Advanced Migration Examples

```php
<?php
// Migration for products table with foreign keys
class CreateProductsTable extends Migration
{
    public function up()
    {
        // Categories table (referenced by products)
        $this->forge->addField([
            'id' => [
                'type'           => 'INT',
                'constraint'     => 11,
                'unsigned'       => true,
                'auto_increment' => true,
            ],
            'name' => [
                'type'       => 'VARCHAR',
                'constraint' => '100',
            ],
            'slug' => [
                'type'       => 'VARCHAR',
                'constraint' => '100',
                'unique'     => true,
            ],
            'parent_id' => [
                'type'       => 'INT',
                'constraint' => 11,
                'unsigned'   => true,
                'null'       => true,
            ],
        ]);

        $this->forge->addKey('id', true);
        $this->forge->addForeignKey('parent_id', 'categories', 'id', 'SET NULL', 'CASCADE');
        $this->forge->createTable('categories');

        // Products table
        $this->forge->addField([
            'id' => [
                'type'           => 'INT',
                'constraint'     => 11,
                'unsigned'       => true,
                'auto_increment' => true,
            ],
            'sku' => [
                'type'       => 'VARCHAR',
                'constraint' => '50',
                'unique'     => true,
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
            'compare_price' => [
                'type'       => 'DECIMAL',
                'constraint' => '10,2',
                'null'       => true,
            ],
            'cost' => [
                'type'       => 'DECIMAL',
                'constraint' => '10,2',
                'null'       => true,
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
            'brand_id' => [
                'type'       => 'INT',
                'constraint' => 11,
                'unsigned'   => true,
                'null'       => true,
            ],
            'weight' => [
                'type'       => 'DECIMAL',
                'constraint' => '8,3',
                'null'       => true,
            ],
            'dimensions' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'images' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'is_active' => [
                'type'    => 'BOOLEAN',
                'default' => true,
            ],
            'is_featured' => [
                'type'    => 'BOOLEAN',
                'default' => false,
            ],
            'views' => [
                'type'       => 'INT',
                'constraint' => 11,
                'default'    => 0,
            ],
            'meta_title' => [
                'type'       => 'VARCHAR',
                'constraint' => '255',
                'null'       => true,
            ],
            'meta_description' => [
                'type'       => 'VARCHAR',
                'constraint' => '500',
                'null'       => true,
            ],
            'created_at DATETIME NOT NULL',
            'updated_at DATETIME NOT NULL',
            'deleted_at DATETIME NULL',
        ]);

        $this->forge->addKey('id', true);
        $this->forge->addKey('sku');
        $this->forge->addKey('slug');
        $this->forge->addKey(['category_id', 'is_active']);
        $this->forge->addKey('is_featured');
        $this->forge->addKey('created_at');
        $this->forge->addForeignKey('category_id', 'categories', 'id', 'SET NULL', 'CASCADE');

        $this->forge->createTable('products');

        // Add full-text index for search (MySQL)
        $this->db->query('ALTER TABLE products ADD FULLTEXT(name, description)');
    }

    public function down()
    {
        // Drop foreign keys first
        $this->forge->dropForeignKey('products', 'products_category_id_foreign');
        $this->forge->dropTable('products');
        $this->forge->dropTable('categories');
    }
}

// Migration to modify existing table
class AddFieldsToUsers extends Migration
{
    public function up()
    {
        $fields = [
            'phone' => [
                'type'       => 'VARCHAR',
                'constraint' => '20',
                'null'       => true,
                'after'      => 'email', // Position after email column
            ],
            'two_factor_enabled' => [
                'type'    => 'BOOLEAN',
                'default' => false,
            ],
        ];

        $this->forge->addColumn('users', $fields);

        // Modify existing column
        $this->forge->modifyColumn('users', [
            'username' => [
                'type'       => 'VARCHAR',
                'constraint' => '150', // Increased from 100
                'unique'     => true,
            ],
        ]);

        // Rename column
        // $this->forge->renameColumn('users', 'old_name', 'new_name');

        // Drop column
        // $this->forge->dropColumn('users', 'unnecessary_column');
    }

    public function down()
    {
        $this->forge->dropColumn('users', ['phone', 'two_factor_enabled']);

        // Revert column modification
        $this->forge->modifyColumn('users', [
            'username' => [
                'type'       => 'VARCHAR',
                'constraint' => '100',
                'unique'     => true,
            ],
        ]);
    }
}
```

### Running Migrations

```bash
# Run all pending migrations
php spark migrate

# Rollback the last batch of migrations
php spark migrate:rollback

# Rollback all migrations
php spark migrate:rollback -b 0

# Refresh migrations (rollback all and re-run)
php spark migrate:refresh

# Check migration status
php spark migrate:status

# Create a new migration
php spark make:migration create_orders_table
```

## Database Seeding

Seeders populate your database with test data:

```php
<?php
namespace App\Database\Seeds;

use CodeIgniter\Database\Seeder;
use Faker\Factory;

class UserSeeder extends Seeder
{
    public function run()
    {
        $faker = Factory::create();
        $userModel = new \App\Models\UserModel();

        // Create admin user
        $adminData = [
            'username'   => 'admin',
            'email'      => 'admin@example.com',
            'password'   => 'admin123',
            'first_name' => 'Admin',
            'last_name'  => 'User',
            'role'       => 'admin',
            'is_active'  => true,
        ];

        $userModel->skipValidation(true)->insert($adminData);

        // Create test users
        for ($i = 0; $i < 50; $i++) {
            $data = [
                'username'   => $faker->unique()->userName,
                'email'      => $faker->unique()->safeEmail,
                'password'   => 'password123',
                'first_name' => $faker->firstName,
                'last_name'  => $faker->lastName,
                'phone'      => $faker->phoneNumber,
                'address'    => $faker->streetAddress,
                'city'       => $faker->city,
                'country'    => $faker->country,
                'postal_code'=> $faker->postcode,
                'bio'        => $faker->paragraph,
                'website'    => $faker->url,
                'role'       => $faker->randomElement(['user', 'moderator']),
                'is_active'  => $faker->boolean(90), // 90% chance of being active
                'created_at' => $faker->dateTimeBetween('-1 year', 'now')->format('Y-m-d H:i:s'),
            ];

            $userModel->skipValidation(true)->insert($data);
        }

        echo "Seeded 51 users.\n";
    }
}

// Complex seeder with relationships
class DatabaseSeeder extends Seeder
{
    public function run()
    {
        // Disable foreign key checks
        $this->db->query('SET FOREIGN_KEY_CHECKS=0');

        // Truncate tables
        $this->db->table('order_items')->truncate();
        $this->db->table('orders')->truncate();
        $this->db->table('products')->truncate();
        $this->db->table('categories')->truncate();
        $this->db->table('users')->truncate();

        // Re-enable foreign key checks
        $this->db->query('SET FOREIGN_KEY_CHECKS=1');

        // Run seeders in order
        $this->call('UserSeeder');
        $this->call('CategorySeeder');
        $this->call('ProductSeeder');
        $this->call('OrderSeeder');

        echo "Database seeding completed!\n";
    }
}

// Product seeder with relationships
class ProductSeeder extends Seeder
{
    public function run()
    {
        $faker = Factory::create();

        // Get category IDs
        $categories = $this->db->table('categories')->select('id')->get()->getResultArray();
        $categoryIds = array_column($categories, 'id');

        if (empty($categoryIds)) {
            throw new \Exception('No categories found. Run CategorySeeder first.');
        }

        // Generate products
        $products = [];
        for ($i = 1; $i <= 200; $i++) {
            $name = $faker->words(3, true);
            $products[] = [
                'sku'         => 'PRD-' . str_pad($i, 5, '0', STR_PAD_LEFT),
                'name'        => ucwords($name),
                'slug'        => url_title($name, '-', true),
                'description' => $faker->paragraphs(3, true),
                'price'       => $faker->randomFloat(2, 10, 1000),
                'compare_price' => $faker->optional(0.3)->randomFloat(2, 50, 1500),
                'cost'        => $faker->randomFloat(2, 5, 500),
                'stock'       => $faker->numberBetween(0, 100),
                'category_id' => $faker->randomElement($categoryIds),
                'weight'      => $faker->randomFloat(2, 0.1, 50),
                'is_active'   => $faker->boolean(85),
                'is_featured' => $faker->boolean(15),
                'views'       => $faker->numberBetween(0, 10000),
                'created_at'  => $faker->dateTimeBetween('-6 months', 'now')->format('Y-m-d H:i:s'),
                'updated_at'  => $faker->dateTimeBetween('-1 month', 'now')->format('Y-m-d H:i:s'),
            ];
        }

        // Batch insert for performance
        $this->db->table('products')->insertBatch($products);

        echo "Seeded 200 products.\n";
    }
}
```

### Running Seeders

```bash
# Run specific seeder
php spark db:seed UserSeeder

# Run main database seeder
php spark db:seed DatabaseSeeder

# Create new seeder
php spark make:seeder ProductSeeder
```

## Query Optimization

### Using Indexes

```php
<?php
// In your migration
$this->forge->addKey('email');                    // Simple index
$this->forge->addKey(['first_name', 'last_name']); // Composite index
$this->forge->addKey('created_at');               // Index for sorting

// Check query performance
$db = \Config\Database::connect();
$db->query("EXPLAIN SELECT * FROM users WHERE email = 'test@example.com'");
```

### Query Caching

```php
<?php
class ProductModel extends Model
{
    // Enable query caching
    protected $DBGroup = 'default';
    protected $cacheEnabled = true;
    protected $cacheTTL = 3600; // 1 hour

    public function getCachedProducts()
    {
        // Manual cache control
        $cache = \Config\Services::cache();
        $cacheKey = 'products_list';

        if (!$products = $cache->get($cacheKey)) {
            $products = $this->findAll();
            $cache->save($cacheKey, $products, 3600);
        }

        return $products;
    }

    public function clearProductCache()
    {
        $cache = \Config\Services::cache();
        $cache->delete('products_list');
        $cache->deleteMatching('product_*');
    }
}
```

### Eager Loading

```php
<?php
class PostModel extends Model
{
    // Prevent N+1 queries with eager loading
    public function getPostsWithComments($limit = 10)
    {
        $posts = $this->findAll($limit);

        if (empty($posts)) {
            return [];
        }

        // Get all post IDs
        $postIds = array_column($posts, 'id');

        // Load all comments in one query
        $comments = $this->db->table('comments')
                            ->whereIn('post_id', $postIds)
                            ->get()
                            ->getResultArray();

        // Group comments by post
        $commentsByPost = [];
        foreach ($comments as $comment) {
            $commentsByPost[$comment['post_id']][] = $comment;
        }

        // Attach comments to posts
        foreach ($posts as &$post) {
            $post['comments'] = $commentsByPost[$post['id']] ?? [];
        }

        return $posts;
    }
}
```

### Database Connection Pooling

```php
<?php
// In app/Config/Database.php
public $default = [
    // ... other settings ...
    'pConnect' => true,  // Use persistent connections
    'DBDebug'  => (ENVIRONMENT !== 'production'),
    'compress' => false,
    'strictOn' => false,
    'failover' => [
        [
            'hostname' => 'backup-db.example.com',
            'username' => 'backup_user',
            'password' => 'backup_pass',
            'database' => 'backup_db',
        ]
    ],
];

// Multiple database connections
public $read_replica = [
    'DSN'      => '',
    'hostname' => 'read-replica.example.com',
    // ... other settings ...
];

// Using multiple connections
$db = \Config\Database::connect();           // Default connection
$readDB = \Config\Database::connect('read_replica'); // Read replica

// In your model
class ReportModel extends Model
{
    protected $DBGroup = 'read_replica'; // Use read replica for this model
}
```

## Entity Classes

Use Entity classes for object-oriented data handling:

```php
<?php
namespace App\Entities;

use CodeIgniter\Entity\Entity;

class User extends Entity
{
    protected $datamap = [
        'full_name' => 'name', // Map full_name to name in database
    ];

    protected $dates = ['created_at', 'updated_at', 'deleted_at'];

    protected $casts = [
        'is_active' => 'boolean',
        'settings'  => 'json',
        'age'       => 'integer',
        'balance'   => 'float',
    ];

    // Mutator - runs when setting a value
    public function setPassword(string $password)
    {
        $this->attributes['password'] = password_hash($password, PASSWORD_DEFAULT);
        return $this;
    }

    // Accessor - runs when getting a value
    public function getName()
    {
        return ucwords($this->attributes['first_name'] . ' ' . $this->attributes['last_name']);
    }

    // Virtual property
    public function getAge()
    {
        if (!$this->attributes['birthdate']) {
            return null;
        }

        $birthdate = new \DateTime($this->attributes['birthdate']);
        $now = new \DateTime();
        return $now->diff($birthdate)->y;
    }

    // Custom method
    public function activate()
    {
        $this->is_active = true;
        $this->activated_at = date('Y-m-d H:i:s');
        return $this;
    }

    public function isAdmin()
    {
        return $this->role === 'admin';
    }

    public function hasPermission(string $permission)
    {
        // Check user permissions
        $permissions = $this->permissions ?? [];
        return in_array($permission, $permissions);
    }
}

// Using entities in models
class UserModel extends Model
{
    protected $returnType = \App\Entities\User::class;

    public function getActiveAdmins()
    {
        return $this->where('is_active', 1)
                    ->where('role', 'admin')
                    ->findAll();
    }
}

// Using the entity
$userModel = new UserModel();
$user = $userModel->find(1);

// Entity methods
echo $user->name;           // Calls getName()
echo $user->age;            // Calls getAge()
$user->password = 'new';    // Calls setPassword()
$user->activate();          // Custom method

if ($user->isAdmin()) {
    // Admin logic
}

// Save entity
$userModel->save($user);
```

## Database Performance Best Practices

1. **Use indexes wisely** - Index columns used in WHERE, JOIN, and ORDER BY
2. **Avoid SELECT *** - Only select columns you need
3. **Use pagination** - Don't load thousands of records at once
4. **Cache query results** - Cache expensive queries
5. **Use database transactions** - Ensure data integrity
6. **Batch operations** - Use insertBatch() and updateBatch()
7. **Optimize queries** - Use EXPLAIN to analyze query performance
8. **Use connection pooling** - Reuse database connections
9. **Implement read replicas** - Distribute read load
10. **Monitor slow queries** - Log and optimize slow queries

## Summary

Models and database operations are the foundation of data-driven applications in CodeIgniter. The framework provides powerful tools for database interaction, from the elegant Model class to the flexible Query Builder. Understanding these tools enables you to build efficient, maintainable, and scalable applications.

Key takeaways:
- Models encapsulate database logic and business rules
- Query Builder provides database-agnostic query construction
- Migrations version control your database schema
- Seeders populate databases with test data
- Transactions ensure data integrity
- Entity classes provide object-oriented data handling
- Proper indexing and caching improve performance
- Use validation and callbacks for data integrity
- Batch operations improve performance
- Always escape user input to prevent SQL injection

Next, we'll explore Views and Templates to complete our MVC journey!