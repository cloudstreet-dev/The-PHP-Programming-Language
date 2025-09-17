# Chapter 10: Working with Databases (MySQL/PDO) - Where Data Lives Forever

## Databases: The Long-Term Memory

Variables forget everything when your script ends. Files can store data, but searching through them is like looking for a specific grain of sand on a beach. Databases are different—they're designed to store, organize, and retrieve data efficiently. If your application is a brain, the database is its long-term memory.

You can count on one hand the number of real web applications that don't need a database. Even the simplest blog needs somewhere to store posts. MySQL and PHP grew up together on the web, and PDO (PHP Data Objects) is now the professional way to talk to databases. Let's learn how to do it right.

## Setting Up MySQL

Before we can talk to a database, we need one to talk to:

```sql
-- Create a database
CREATE DATABASE IF NOT EXISTS myapp
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;

-- Create a user (never use root in your app!)
CREATE USER 'myapp_user'@'localhost' IDENTIFIED BY 'SecurePassword123!';

-- Grant permissions
GRANT ALL PRIVILEGES ON myapp.* TO 'myapp_user'@'localhost';
FLUSH PRIVILEGES;

-- Use the database
USE myapp;

-- Create a users table
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    INDEX idx_email (email),
    INDEX idx_username (username),
    INDEX idx_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Create a posts table
CREATE TABLE posts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    title VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    content TEXT,
    status ENUM('draft', 'published', 'archived') DEFAULT 'draft',
    view_count INT DEFAULT 0,
    published_at DATETIME,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user (user_id),
    INDEX idx_status (status),
    INDEX idx_published (published_at),
    FULLTEXT idx_search (title, content)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Create a comments table
CREATE TABLE comments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    post_id INT NOT NULL,
    user_id INT NOT NULL,
    parent_id INT DEFAULT NULL,
    content TEXT NOT NULL,
    is_approved BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (parent_id) REFERENCES comments(id) ON DELETE CASCADE,
    INDEX idx_post (post_id),
    INDEX idx_user (user_id),
    INDEX idx_approved (is_approved)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Create a categories table
CREATE TABLE categories (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    parent_id INT DEFAULT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (parent_id) REFERENCES categories(id) ON DELETE CASCADE,
    INDEX idx_slug (slug),
    INDEX idx_parent (parent_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Create a many-to-many relationship table
CREATE TABLE post_categories (
    post_id INT NOT NULL,
    category_id INT NOT NULL,
    PRIMARY KEY (post_id, category_id),
    FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE,
    FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## PDO: The Modern Way

PDO (PHP Data Objects) is the recommended way to interact with databases in PHP. It supports multiple database systems and provides protection against SQL injection.

### Connecting to the Database

```php
<?php
class Database {
    private static $instance = null;
    private $pdo;
    private $config = [
        'host' => 'localhost',
        'database' => 'myapp',
        'username' => 'myapp_user',
        'password' => 'SecurePassword123!',
        'charset' => 'utf8mb4'
    ];

    private function __construct() {
        $this->connect();
    }

    private function connect() {
        try {
            $dsn = "mysql:host={$this->config['host']};dbname={$this->config['database']};charset={$this->config['charset']}";

            $options = [
                PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
                PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                PDO::ATTR_EMULATE_PREPARES   => false,
                PDO::ATTR_PERSISTENT         => false,
                PDO::MYSQL_ATTR_INIT_COMMAND => "SET NAMES utf8mb4 COLLATE utf8mb4_unicode_ci"
            ];

            $this->pdo = new PDO($dsn, $this->config['username'], $this->config['password'], $options);

        } catch (PDOException $e) {
            // In production, log this error and show a generic message
            if ($this->isDevelopment()) {
                die("Connection failed: " . $e->getMessage());
            } else {
                error_log("Database connection failed: " . $e->getMessage());
                die("Database connection error. Please try again later.");
            }
        }
    }

    public static function getInstance() {
        if (self::$instance === null) {
            self::$instance = new self();
        }
        return self::$instance;
    }

    public function getConnection() {
        return $this->pdo;
    }

    private function isDevelopment() {
        return $_ENV['APP_ENV'] ?? 'production' === 'development';
    }

    // Prevent cloning
    private function __clone() {}

    // Prevent unserialization
    public function __wakeup() {
        throw new Exception("Cannot unserialize singleton");
    }
}

// Usage
$db = Database::getInstance()->getConnection();
?>
```

## CRUD Operations: Create, Read, Update, Delete

### CREATE - Inserting Data

```php
<?php
class UserRepository {
    private $db;

    public function __construct(PDO $db) {
        $this->db = $db;
    }

    public function create($data) {
        // Basic insert
        $sql = "INSERT INTO users (username, email, password_hash, first_name, last_name)
                VALUES (:username, :email, :password_hash, :first_name, :last_name)";

        try {
            $stmt = $this->db->prepare($sql);
            $stmt->execute([
                ':username' => $data['username'],
                ':email' => $data['email'],
                ':password_hash' => password_hash($data['password'], PASSWORD_DEFAULT),
                ':first_name' => $data['first_name'] ?? null,
                ':last_name' => $data['last_name'] ?? null
            ]);

            return $this->db->lastInsertId();

        } catch (PDOException $e) {
            if ($e->getCode() == 23000) { // Duplicate entry
                throw new Exception("Username or email already exists");
            }
            throw $e;
        }
    }

    public function createBatch($users) {
        // Batch insert for better performance
        $sql = "INSERT INTO users (username, email, password_hash) VALUES ";
        $placeholders = [];
        $values = [];

        foreach ($users as $i => $user) {
            $placeholders[] = "(?, ?, ?)";
            $values[] = $user['username'];
            $values[] = $user['email'];
            $values[] = password_hash($user['password'], PASSWORD_DEFAULT);
        }

        $sql .= implode(', ', $placeholders);

        $stmt = $this->db->prepare($sql);
        return $stmt->execute($values);
    }

    public function createWithTransaction($userData, $profileData) {
        $this->db->beginTransaction();

        try {
            // Insert user
            $userId = $this->create($userData);

            // Insert related profile
            $sql = "INSERT INTO profiles (user_id, bio, avatar) VALUES (?, ?, ?)";
            $stmt = $this->db->prepare($sql);
            $stmt->execute([$userId, $profileData['bio'], $profileData['avatar']]);

            $this->db->commit();
            return $userId;

        } catch (Exception $e) {
            $this->db->rollBack();
            throw $e;
        }
    }
}
?>
```

### READ - Selecting Data

```php
<?php
class PostRepository {
    private $db;

    public function __construct(PDO $db) {
        $this->db = $db;
    }

    // Get single record
    public function find($id) {
        $sql = "SELECT * FROM posts WHERE id = :id AND status = 'published'";
        $stmt = $this->db->prepare($sql);
        $stmt->execute(['id' => $id]);
        return $stmt->fetch();
    }

    // Get all records with filtering
    public function findAll($filters = []) {
        $sql = "SELECT p.*, u.username, u.email,
                COUNT(DISTINCT c.id) as comment_count
                FROM posts p
                LEFT JOIN users u ON p.user_id = u.id
                LEFT JOIN comments c ON p.id = c.post_id
                WHERE 1=1";

        $params = [];

        if (isset($filters['status'])) {
            $sql .= " AND p.status = :status";
            $params['status'] = $filters['status'];
        }

        if (isset($filters['user_id'])) {
            $sql .= " AND p.user_id = :user_id";
            $params['user_id'] = $filters['user_id'];
        }

        if (isset($filters['search'])) {
            $sql .= " AND (p.title LIKE :search OR p.content LIKE :search2)";
            $params['search'] = '%' . $filters['search'] . '%';
            $params['search2'] = '%' . $filters['search'] . '%';
        }

        if (isset($filters['date_from'])) {
            $sql .= " AND p.created_at >= :date_from";
            $params['date_from'] = $filters['date_from'];
        }

        $sql .= " GROUP BY p.id";

        // Sorting
        $allowedSorts = ['created_at', 'title', 'view_count'];
        $sort = in_array($filters['sort'] ?? '', $allowedSorts) ? $filters['sort'] : 'created_at';
        $order = ($filters['order'] ?? 'DESC') === 'ASC' ? 'ASC' : 'DESC';
        $sql .= " ORDER BY p.$sort $order";

        // Pagination
        if (isset($filters['limit'])) {
            $sql .= " LIMIT :limit OFFSET :offset";
        }

        $stmt = $this->db->prepare($sql);

        // Bind pagination parameters separately (PDO quirk with LIMIT)
        if (isset($filters['limit'])) {
            $stmt->bindValue(':limit', (int)$filters['limit'], PDO::PARAM_INT);
            $stmt->bindValue(':offset', (int)($filters['offset'] ?? 0), PDO::PARAM_INT);
            unset($params['limit'], $params['offset']);
        }

        foreach ($params as $key => $value) {
            $stmt->bindValue($key, $value);
        }

        $stmt->execute();
        return $stmt->fetchAll();
    }

    // Get with relationships
    public function findWithComments($id) {
        // First get the post
        $post = $this->find($id);
        if (!$post) {
            return null;
        }

        // Then get comments
        $sql = "SELECT c.*, u.username
                FROM comments c
                LEFT JOIN users u ON c.user_id = u.id
                WHERE c.post_id = :post_id AND c.is_approved = 1
                ORDER BY c.created_at ASC";

        $stmt = $this->db->prepare($sql);
        $stmt->execute(['post_id' => $id]);

        $post['comments'] = $stmt->fetchAll();
        return $post;
    }

    // Aggregate queries
    public function getStatistics($userId = null) {
        $sql = "SELECT
                COUNT(*) as total_posts,
                COUNT(CASE WHEN status = 'published' THEN 1 END) as published_posts,
                COUNT(CASE WHEN status = 'draft' THEN 1 END) as draft_posts,
                SUM(view_count) as total_views,
                AVG(view_count) as avg_views
                FROM posts";

        $params = [];
        if ($userId) {
            $sql .= " WHERE user_id = :user_id";
            $params['user_id'] = $userId;
        }

        $stmt = $this->db->prepare($sql);
        $stmt->execute($params);
        return $stmt->fetch();
    }

    // Full-text search
    public function search($query) {
        $sql = "SELECT *, MATCH(title, content) AGAINST(:query) as relevance
                FROM posts
                WHERE MATCH(title, content) AGAINST(:query IN BOOLEAN MODE)
                ORDER BY relevance DESC
                LIMIT 20";

        $stmt = $this->db->prepare($sql);
        $stmt->execute(['query' => $query]);
        return $stmt->fetchAll();
    }
}
?>
```

### UPDATE - Modifying Data

```php
<?php
class UpdateOperations {
    private $db;

    public function __construct(PDO $db) {
        $this->db = $db;
    }

    // Simple update
    public function updateUser($id, $data) {
        $sql = "UPDATE users
                SET email = :email,
                    first_name = :first_name,
                    last_name = :last_name,
                    updated_at = NOW()
                WHERE id = :id";

        $stmt = $this->db->prepare($sql);
        return $stmt->execute([
            'id' => $id,
            'email' => $data['email'],
            'first_name' => $data['first_name'],
            'last_name' => $data['last_name']
        ]);
    }

    // Dynamic update - only update provided fields
    public function updateDynamic($table, $id, $data) {
        $fields = [];
        $params = ['id' => $id];

        foreach ($data as $key => $value) {
            // Skip dangerous fields
            if (in_array($key, ['id', 'created_at'])) {
                continue;
            }

            $fields[] = "$key = :$key";
            $params[$key] = $value;
        }

        if (empty($fields)) {
            return false;
        }

        $sql = "UPDATE $table SET " . implode(', ', $fields) . " WHERE id = :id";
        $stmt = $this->db->prepare($sql);
        return $stmt->execute($params);
    }

    // Increment/Decrement
    public function incrementViewCount($postId) {
        $sql = "UPDATE posts SET view_count = view_count + 1 WHERE id = ?";
        $stmt = $this->db->prepare($sql);
        return $stmt->execute([$postId]);
    }

    // Conditional update
    public function publishPost($postId, $userId) {
        $sql = "UPDATE posts
                SET status = 'published',
                    published_at = NOW()
                WHERE id = :post_id
                AND user_id = :user_id
                AND status = 'draft'";

        $stmt = $this->db->prepare($sql);
        $stmt->execute(['post_id' => $postId, 'user_id' => $userId]);

        return $stmt->rowCount() > 0; // Returns true if a row was updated
    }

    // Batch update
    public function deactivateOldUsers($days = 365) {
        $sql = "UPDATE users
                SET is_active = FALSE
                WHERE last_login < DATE_SUB(NOW(), INTERVAL :days DAY)
                AND is_active = TRUE";

        $stmt = $this->db->prepare($sql);
        $stmt->execute(['days' => $days]);

        return $stmt->rowCount(); // Number of affected rows
    }

    // Update with JOIN
    public function updatePostCategories($postId, $categoryIds) {
        $this->db->beginTransaction();

        try {
            // Delete existing categories
            $sql = "DELETE FROM post_categories WHERE post_id = ?";
            $stmt = $this->db->prepare($sql);
            $stmt->execute([$postId]);

            // Insert new categories
            if (!empty($categoryIds)) {
                $sql = "INSERT INTO post_categories (post_id, category_id) VALUES ";
                $placeholders = array_fill(0, count($categoryIds), "(?, ?)");
                $sql .= implode(', ', $placeholders);

                $params = [];
                foreach ($categoryIds as $categoryId) {
                    $params[] = $postId;
                    $params[] = $categoryId;
                }

                $stmt = $this->db->prepare($sql);
                $stmt->execute($params);
            }

            $this->db->commit();
            return true;

        } catch (Exception $e) {
            $this->db->rollBack();
            throw $e;
        }
    }
}
?>
```

### DELETE - Removing Data

```php
<?php
class DeleteOperations {
    private $db;

    public function __construct(PDO $db) {
        $this->db = $db;
    }

    // Simple delete
    public function deleteUser($id) {
        $sql = "DELETE FROM users WHERE id = ?";
        $stmt = $this->db->prepare($sql);
        return $stmt->execute([$id]);
    }

    // Soft delete (marking as deleted instead of removing)
    public function softDelete($table, $id) {
        $sql = "UPDATE $table SET deleted_at = NOW() WHERE id = ? AND deleted_at IS NULL";
        $stmt = $this->db->prepare($sql);
        return $stmt->execute([$id]);
    }

    // Delete with conditions
    public function deleteOldLogs($days = 30) {
        $sql = "DELETE FROM logs WHERE created_at < DATE_SUB(NOW(), INTERVAL ? DAY)";
        $stmt = $this->db->prepare($sql);
        $stmt->execute([$days]);
        return $stmt->rowCount();
    }

    // Cascade delete
    public function deletePostWithComments($postId) {
        $this->db->beginTransaction();

        try {
            // Delete comments first (if no FK constraint)
            $sql = "DELETE FROM comments WHERE post_id = ?";
            $stmt = $this->db->prepare($sql);
            $stmt->execute([$postId]);

            // Delete post
            $sql = "DELETE FROM posts WHERE id = ?";
            $stmt = $this->db->prepare($sql);
            $stmt->execute([$postId]);

            $this->db->commit();
            return true;

        } catch (Exception $e) {
            $this->db->rollBack();
            throw $e;
        }
    }

    // Archive instead of delete
    public function archiveOldPosts($months = 6) {
        $this->db->beginTransaction();

        try {
            // Copy to archive table
            $sql = "INSERT INTO posts_archive
                    SELECT * FROM posts
                    WHERE created_at < DATE_SUB(NOW(), INTERVAL ? MONTH)";
            $stmt = $this->db->prepare($sql);
            $stmt->execute([$months]);

            $archivedCount = $stmt->rowCount();

            // Delete from main table
            $sql = "DELETE FROM posts
                    WHERE created_at < DATE_SUB(NOW(), INTERVAL ? MONTH)";
            $stmt = $this->db->prepare($sql);
            $stmt->execute([$months]);

            $this->db->commit();
            return $archivedCount;

        } catch (Exception $e) {
            $this->db->rollBack();
            throw $e;
        }
    }
}
?>
```

## Advanced Database Techniques

### Query Builder Pattern

```php
<?php
class QueryBuilder {
    private $pdo;
    private $table;
    private $select = '*';
    private $where = [];
    private $joins = [];
    private $orderBy = [];
    private $groupBy = [];
    private $having = [];
    private $limit;
    private $offset;
    private $params = [];

    public function __construct(PDO $pdo) {
        $this->pdo = $pdo;
    }

    public function table($table) {
        $this->table = $table;
        return $this;
    }

    public function select($columns) {
        $this->select = is_array($columns) ? implode(', ', $columns) : $columns;
        return $this;
    }

    public function where($column, $operator = '=', $value = null) {
        if ($value === null) {
            $value = $operator;
            $operator = '=';
        }

        $placeholder = ':where_' . count($this->params);
        $this->where[] = "$column $operator $placeholder";
        $this->params[$placeholder] = $value;

        return $this;
    }

    public function whereIn($column, array $values) {
        $placeholders = [];
        foreach ($values as $value) {
            $placeholder = ':wherein_' . count($this->params);
            $placeholders[] = $placeholder;
            $this->params[$placeholder] = $value;
        }

        $this->where[] = "$column IN (" . implode(', ', $placeholders) . ")";
        return $this;
    }

    public function whereBetween($column, $min, $max) {
        $minPlaceholder = ':between_min_' . count($this->params);
        $maxPlaceholder = ':between_max_' . count($this->params);

        $this->where[] = "$column BETWEEN $minPlaceholder AND $maxPlaceholder";
        $this->params[$minPlaceholder] = $min;
        $this->params[$maxPlaceholder] = $max;

        return $this;
    }

    public function whereNull($column) {
        $this->where[] = "$column IS NULL";
        return $this;
    }

    public function whereNotNull($column) {
        $this->where[] = "$column IS NOT NULL";
        return $this;
    }

    public function join($table, $first, $operator, $second) {
        $this->joins[] = "JOIN $table ON $first $operator $second";
        return $this;
    }

    public function leftJoin($table, $first, $operator, $second) {
        $this->joins[] = "LEFT JOIN $table ON $first $operator $second";
        return $this;
    }

    public function orderBy($column, $direction = 'ASC') {
        $this->orderBy[] = "$column $direction";
        return $this;
    }

    public function groupBy($columns) {
        $this->groupBy = is_array($columns) ? $columns : [$columns];
        return $this;
    }

    public function having($condition) {
        $this->having[] = $condition;
        return $this;
    }

    public function limit($limit) {
        $this->limit = $limit;
        return $this;
    }

    public function offset($offset) {
        $this->offset = $offset;
        return $this;
    }

    public function get() {
        $sql = $this->buildSelect();
        $stmt = $this->pdo->prepare($sql);
        $stmt->execute($this->params);
        return $stmt->fetchAll();
    }

    public function first() {
        $this->limit = 1;
        $results = $this->get();
        return $results[0] ?? null;
    }

    public function count() {
        $this->select = 'COUNT(*) as count';
        $result = $this->first();
        return $result['count'] ?? 0;
    }

    public function insert($data) {
        $columns = array_keys($data);
        $placeholders = array_map(function($col) { return ':' . $col; }, $columns);

        $sql = "INSERT INTO {$this->table} (" . implode(', ', $columns) . ")
                VALUES (" . implode(', ', $placeholders) . ")";

        $stmt = $this->pdo->prepare($sql);
        foreach ($data as $key => $value) {
            $stmt->bindValue(':' . $key, $value);
        }

        $stmt->execute();
        return $this->pdo->lastInsertId();
    }

    public function update($data) {
        $sets = [];
        foreach ($data as $key => $value) {
            $placeholder = ':update_' . $key;
            $sets[] = "$key = $placeholder";
            $this->params[$placeholder] = $value;
        }

        $sql = "UPDATE {$this->table} SET " . implode(', ', $sets);

        if (!empty($this->where)) {
            $sql .= " WHERE " . implode(' AND ', $this->where);
        }

        $stmt = $this->pdo->prepare($sql);
        $stmt->execute($this->params);
        return $stmt->rowCount();
    }

    public function delete() {
        $sql = "DELETE FROM {$this->table}";

        if (!empty($this->where)) {
            $sql .= " WHERE " . implode(' AND ', $this->where);
        }

        $stmt = $this->pdo->prepare($sql);
        $stmt->execute($this->params);
        return $stmt->rowCount();
    }

    private function buildSelect() {
        $sql = "SELECT {$this->select} FROM {$this->table}";

        if (!empty($this->joins)) {
            $sql .= " " . implode(' ', $this->joins);
        }

        if (!empty($this->where)) {
            $sql .= " WHERE " . implode(' AND ', $this->where);
        }

        if (!empty($this->groupBy)) {
            $sql .= " GROUP BY " . implode(', ', $this->groupBy);
        }

        if (!empty($this->having)) {
            $sql .= " HAVING " . implode(' AND ', $this->having);
        }

        if (!empty($this->orderBy)) {
            $sql .= " ORDER BY " . implode(', ', $this->orderBy);
        }

        if ($this->limit) {
            $sql .= " LIMIT " . $this->limit;
            if ($this->offset) {
                $sql .= " OFFSET " . $this->offset;
            }
        }

        return $sql;
    }
}

// Usage
$db = Database::getInstance()->getConnection();
$query = new QueryBuilder($db);

// Select query
$users = $query->table('users')
    ->select(['id', 'username', 'email'])
    ->where('is_active', true)
    ->where('created_at', '>', '2023-01-01')
    ->orderBy('username')
    ->limit(10)
    ->get();

// Insert
$userId = $query->table('users')->insert([
    'username' => 'johndoe',
    'email' => 'john@example.com',
    'password_hash' => password_hash('password', PASSWORD_DEFAULT)
]);

// Update
$affected = $query->table('posts')
    ->where('user_id', 5)
    ->where('status', 'draft')
    ->update(['status' => 'published']);

// Complex query with joins
$posts = $query->table('posts p')
    ->select(['p.*', 'u.username', 'COUNT(c.id) as comment_count'])
    ->leftJoin('users u', 'p.user_id', '=', 'u.id')
    ->leftJoin('comments c', 'p.id', '=', 'c.post_id')
    ->where('p.status', 'published')
    ->groupBy('p.id')
    ->having('comment_count > 5')
    ->orderBy('p.created_at', 'DESC')
    ->get();
?>
```

### Database Migrations

```php
<?php
class Migration {
    protected $pdo;
    protected $table = 'migrations';

    public function __construct(PDO $pdo) {
        $this->pdo = $pdo;
        $this->createMigrationsTable();
    }

    private function createMigrationsTable() {
        $sql = "CREATE TABLE IF NOT EXISTS {$this->table} (
            id INT AUTO_INCREMENT PRIMARY KEY,
            migration VARCHAR(255) NOT NULL,
            batch INT NOT NULL,
            executed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        )";

        $this->pdo->exec($sql);
    }

    public function run($migrations) {
        $batch = $this->getNextBatch();

        foreach ($migrations as $migration) {
            if ($this->hasRun($migration['name'])) {
                echo "Skipping: {$migration['name']} (already run)\n";
                continue;
            }

            echo "Running: {$migration['name']}\n";

            $this->pdo->beginTransaction();
            try {
                // Run up method
                call_user_func($migration['up'], $this->pdo);

                // Record migration
                $this->recordMigration($migration['name'], $batch);

                $this->pdo->commit();
                echo "Success: {$migration['name']}\n";

            } catch (Exception $e) {
                $this->pdo->rollBack();
                throw new Exception("Migration failed: {$migration['name']} - " . $e->getMessage());
            }
        }
    }

    public function rollback($steps = 1) {
        $migrations = $this->getLastMigrations($steps);

        foreach ($migrations as $migration) {
            echo "Rolling back: {$migration['migration']}\n";

            $this->pdo->beginTransaction();
            try {
                // Find and run down method
                $migrationFile = $this->findMigration($migration['migration']);
                if ($migrationFile && isset($migrationFile['down'])) {
                    call_user_func($migrationFile['down'], $this->pdo);
                }

                // Remove from migrations table
                $sql = "DELETE FROM {$this->table} WHERE id = ?";
                $stmt = $this->pdo->prepare($sql);
                $stmt->execute([$migration['id']]);

                $this->pdo->commit();
                echo "Rolled back: {$migration['migration']}\n";

            } catch (Exception $e) {
                $this->pdo->rollBack();
                throw new Exception("Rollback failed: " . $e->getMessage());
            }
        }
    }

    private function hasRun($name) {
        $sql = "SELECT COUNT(*) FROM {$this->table} WHERE migration = ?";
        $stmt = $this->pdo->prepare($sql);
        $stmt->execute([$name]);
        return $stmt->fetchColumn() > 0;
    }

    private function getNextBatch() {
        $sql = "SELECT MAX(batch) FROM {$this->table}";
        $stmt = $this->pdo->query($sql);
        return ($stmt->fetchColumn() ?: 0) + 1;
    }

    private function recordMigration($name, $batch) {
        $sql = "INSERT INTO {$this->table} (migration, batch) VALUES (?, ?)";
        $stmt = $this->pdo->prepare($sql);
        $stmt->execute([$name, $batch]);
    }

    private function getLastMigrations($steps) {
        $sql = "SELECT * FROM {$this->table} ORDER BY id DESC LIMIT ?";
        $stmt = $this->pdo->prepare($sql);
        $stmt->bindValue(1, $steps, PDO::PARAM_INT);
        $stmt->execute();
        return $stmt->fetchAll();
    }

    private function findMigration($name) {
        // In real implementation, load migration file
        // This is simplified
        return null;
    }
}

// Example migration
$migrations = [
    [
        'name' => '2024_01_01_create_tags_table',
        'up' => function(PDO $pdo) {
            $sql = "CREATE TABLE tags (
                id INT AUTO_INCREMENT PRIMARY KEY,
                name VARCHAR(50) UNIQUE NOT NULL,
                slug VARCHAR(50) UNIQUE NOT NULL,
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )";
            $pdo->exec($sql);
        },
        'down' => function(PDO $pdo) {
            $pdo->exec("DROP TABLE IF EXISTS tags");
        }
    ],
    [
        'name' => '2024_01_02_add_tags_to_posts',
        'up' => function(PDO $pdo) {
            $sql = "CREATE TABLE post_tags (
                post_id INT NOT NULL,
                tag_id INT NOT NULL,
                PRIMARY KEY (post_id, tag_id),
                FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE,
                FOREIGN KEY (tag_id) REFERENCES tags(id) ON DELETE CASCADE
            )";
            $pdo->exec($sql);
        },
        'down' => function(PDO $pdo) {
            $pdo->exec("DROP TABLE IF EXISTS post_tags");
        }
    ]
];

// Run migrations
$migration = new Migration($db);
$migration->run($migrations);
?>
```

### Database Optimization

```php
<?php
class DatabaseOptimizer {
    private $pdo;

    public function __construct(PDO $pdo) {
        $this->pdo = $pdo;
    }

    public function analyzeSlowQueries() {
        // Enable slow query log
        $this->pdo->exec("SET GLOBAL slow_query_log = 'ON'");
        $this->pdo->exec("SET GLOBAL long_query_time = 2");

        // Get slow queries (simplified, usually from log file)
        $sql = "SELECT * FROM mysql.slow_log ORDER BY query_time DESC LIMIT 10";

        try {
            $stmt = $this->pdo->query($sql);
            return $stmt->fetchAll();
        } catch (Exception $e) {
            return [];
        }
    }

    public function explainQuery($sql) {
        $stmt = $this->pdo->query("EXPLAIN $sql");
        $explanation = $stmt->fetchAll();

        $analysis = [];
        foreach ($explanation as $row) {
            $warnings = [];

            // Check for full table scans
            if ($row['type'] === 'ALL') {
                $warnings[] = "Full table scan detected";
            }

            // Check for missing indexes
            if ($row['key'] === null && $row['type'] !== 'system') {
                $warnings[] = "No index used";
            }

            // Check for large number of rows examined
            if ($row['rows'] > 1000) {
                $warnings[] = "Large number of rows examined: {$row['rows']}";
            }

            // Check for filesort
            if (strpos($row['Extra'], 'filesort') !== false) {
                $warnings[] = "Filesort detected (consider adding index)";
            }

            // Check for temporary tables
            if (strpos($row['Extra'], 'temporary') !== false) {
                $warnings[] = "Temporary table created";
            }

            $analysis[] = [
                'table' => $row['table'],
                'type' => $row['type'],
                'possible_keys' => $row['possible_keys'],
                'key_used' => $row['key'],
                'rows_examined' => $row['rows'],
                'warnings' => $warnings
            ];
        }

        return $analysis;
    }

    public function optimizeTables() {
        // Get all tables
        $stmt = $this->pdo->query("SHOW TABLES");
        $tables = $stmt->fetchAll(PDO::FETCH_COLUMN);

        $results = [];
        foreach ($tables as $table) {
            // Analyze table
            $this->pdo->exec("ANALYZE TABLE $table");

            // Optimize table
            $stmt = $this->pdo->query("OPTIMIZE TABLE $table");
            $result = $stmt->fetch();

            $results[$table] = $result['Msg_text'];
        }

        return $results;
    }

    public function getTableStatistics() {
        $sql = "SELECT
                table_name,
                table_rows,
                ROUND(data_length / 1024 / 1024, 2) as data_mb,
                ROUND(index_length / 1024 / 1024, 2) as index_mb,
                ROUND((data_length + index_length) / 1024 / 1024, 2) as total_mb,
                ROUND(index_length / data_length, 2) as index_ratio
                FROM information_schema.tables
                WHERE table_schema = DATABASE()
                ORDER BY data_length DESC";

        $stmt = $this->pdo->query($sql);
        return $stmt->fetchAll();
    }

    public function findMissingIndexes() {
        $suggestions = [];

        // Check foreign keys without indexes
        $sql = "SELECT
                kcu.table_name,
                kcu.column_name,
                kcu.referenced_table_name,
                kcu.referenced_column_name
                FROM information_schema.key_column_usage kcu
                LEFT JOIN information_schema.statistics s
                    ON s.table_schema = kcu.table_schema
                    AND s.table_name = kcu.table_name
                    AND s.column_name = kcu.column_name
                WHERE kcu.table_schema = DATABASE()
                AND kcu.referenced_table_name IS NOT NULL
                AND s.column_name IS NULL";

        $stmt = $this->pdo->query($sql);
        $missingFkIndexes = $stmt->fetchAll();

        foreach ($missingFkIndexes as $fk) {
            $suggestions[] = [
                'type' => 'missing_foreign_key_index',
                'table' => $fk['table_name'],
                'column' => $fk['column_name'],
                'suggestion' => "CREATE INDEX idx_{$fk['column_name']} ON {$fk['table_name']}({$fk['column_name']})"
            ];
        }

        return $suggestions;
    }

    public function getConnectionStats() {
        $stats = [];

        // Current connections
        $stmt = $this->pdo->query("SHOW STATUS LIKE 'Threads_connected'");
        $stats['current_connections'] = $stmt->fetch()['Value'];

        // Max connections
        $stmt = $this->pdo->query("SHOW VARIABLES LIKE 'max_connections'");
        $stats['max_connections'] = $stmt->fetch()['Value'];

        // Connection usage
        $stats['connection_usage'] = round(
            ($stats['current_connections'] / $stats['max_connections']) * 100, 2
        ) . '%';

        // Query cache
        $stmt = $this->pdo->query("SHOW STATUS LIKE 'Qcache%'");
        while ($row = $stmt->fetch()) {
            $stats['query_cache'][$row['Variable_name']] = $row['Value'];
        }

        return $stats;
    }
}

// Usage
$optimizer = new DatabaseOptimizer($db);

// Analyze a query
$analysis = $optimizer->explainQuery("SELECT * FROM posts WHERE user_id = 1");
foreach ($analysis as $step) {
    echo "Table: {$step['table']}\n";
    if (!empty($step['warnings'])) {
        echo "Warnings: " . implode(', ', $step['warnings']) . "\n";
    }
}

// Get table statistics
$stats = $optimizer->getTableStatistics();
foreach ($stats as $table) {
    echo "{$table['table_name']}: {$table['total_mb']}MB ({$table['table_rows']} rows)\n";
}
?>
```

## Best Practices and Security

```php
<?php
// 1. Always use prepared statements
// BAD - SQL Injection vulnerable
$username = $_POST['username'];
$sql = "SELECT * FROM users WHERE username = '$username'";

// GOOD - Safe from SQL injection
$sql = "SELECT * FROM users WHERE username = ?";
$stmt = $pdo->prepare($sql);
$stmt->execute([$username]);

// 2. Use transactions for related operations
$pdo->beginTransaction();
try {
    // Multiple related queries
    $pdo->commit();
} catch (Exception $e) {
    $pdo->rollBack();
}

// 3. Set appropriate fetch modes
$pdo->setAttribute(PDO::ATTR_DEFAULT_FETCH_MODE, PDO::FETCH_ASSOC);

// 4. Handle errors properly
$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

// 5. Use appropriate data types
$stmt->bindValue(':id', $id, PDO::PARAM_INT);
$stmt->bindValue(':name', $name, PDO::PARAM_STR);
$stmt->bindValue(':active', $active, PDO::PARAM_BOOL);

// 6. Limit query results
$sql = "SELECT * FROM posts LIMIT 100";

// 7. Use indexes for frequently queried columns
// In your schema: INDEX idx_email (email)

// 8. Close connections when done
$pdo = null;

// 9. Never store passwords in plain text
$hash = password_hash($password, PASSWORD_DEFAULT);

// 10. Validate and sanitize input
$email = filter_var($_POST['email'], FILTER_VALIDATE_EMAIL);
?>
```

## Exercises

### Exercise 1: Build a Blog System
Create a complete blog system with:
- User registration and login
- Post creation with categories
- Comments with moderation
- Search functionality
- Pagination

### Exercise 2: Implement a Shopping Cart
Build a shopping cart that:
- Manages products
- Handles inventory
- Processes orders
- Tracks order history

### Exercise 3: Create a Migration System
Build a migration system that:
- Tracks schema changes
- Supports up/down migrations
- Handles rollbacks
- Manages dependencies

### Exercise 4: Build a Query Logger
Create a query logger that:
- Logs all queries
- Measures execution time
- Identifies slow queries
- Provides optimization suggestions

### Exercise 5: Implement Database Caching
Create a caching layer that:
- Caches query results
- Invalidates on updates
- Supports TTL
- Provides cache statistics

## Summary

Databases are where your application's memory becomes permanent. We've covered:

- **PDO basics** for secure database connections
- **CRUD operations** for manipulating data
- **Query building** for complex database interactions
- **Transactions** for data integrity
- **Migrations** for schema management
- **Optimization** for performance
- **Security best practices** to protect your data

Remember: The database is often the bottleneck in web applications. Write efficient queries, use indexes wisely, and always use prepared statements. Your database will thank you with fast response times and your users will thank you for keeping their data safe.

Next in Chapter 11, we'll dive into Object-Oriented Programming, learning how to structure your code in a more organized, reusable, and maintainable way.

---

*Pro tip: `SELECT *` is like ordering "one of everything" at a restaurant—you'll get more than you need and pay for it in performance. Always specify exactly which columns you need. It's surprising how often even experienced developers use `SELECT *` in production code when they only need a few columns.*