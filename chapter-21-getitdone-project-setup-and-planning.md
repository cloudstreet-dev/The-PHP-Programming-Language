# Chapter 21: GetItDone - Project Setup and Planning

Welcome to the practical section of our journey! Over the next ten chapters, we'll build GetItDone, a full-featured task management application using everything we've learned. This isn't just a toy project - it's a production-ready application with authentication, real-time updates, API endpoints, and all the features users expect from modern web applications.

## Project Overview

GetItDone is a task management system that helps individuals and teams organize their work. Think of it as your own personal Trello or Asana, but built from scratch with PHP and CodeIgniter.

### Core Features

**User Management**
- Registration and login with email verification
- Password reset functionality
- User profiles and avatars
- Role-based access control (Admin, Manager, User)

**Task Management**
- Create, edit, delete tasks
- Assign tasks to users
- Set due dates and priorities
- Add comments and attachments
- Task status workflow (Todo, In Progress, Review, Done)
- Recurring tasks

**Project Organization**
- Create projects to group tasks
- Project templates for common workflows
- Team collaboration
- Project statistics and progress tracking

**Advanced Features**
- Real-time notifications
- Activity timeline
- Search and filtering
- Tags and categories
- Time tracking
- Reports and analytics
- REST API for mobile apps
- Email notifications
- File uploads and attachments
- Export to PDF/CSV

### Technology Stack

- **Backend**: PHP 8.1+ with CodeIgniter 4
- **Database**: MySQL 8.0
- **Frontend**: Bootstrap 5, jQuery, Vue.js for interactive components
- **Real-time**: Pusher or WebSockets for live updates
- **Cache**: Redis for performance
- **Queue**: Database queue for background jobs
- **Search**: MySQL full-text search (upgradeable to Elasticsearch)
- **File Storage**: Local with S3 option
- **Email**: SMTP with queue support
- **Testing**: PHPUnit for unit and integration tests

## Database Design

Let's design our database schema thoughtfully:

```sql
-- Users table
CREATE TABLE users (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    avatar VARCHAR(255),
    bio TEXT,
    phone VARCHAR(20),
    timezone VARCHAR(50) DEFAULT 'UTC',
    language VARCHAR(5) DEFAULT 'en',
    role ENUM('admin', 'manager', 'user') DEFAULT 'user',
    is_active BOOLEAN DEFAULT TRUE,
    email_verified_at TIMESTAMP NULL,
    remember_token VARCHAR(100),
    settings JSON,
    last_login_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    INDEX idx_email (email),
    INDEX idx_role_active (role, is_active),
    INDEX idx_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Projects table
CREATE TABLE projects (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    color VARCHAR(7) DEFAULT '#3498db',
    icon VARCHAR(50),
    user_id INT UNSIGNED NOT NULL,
    team_id INT UNSIGNED,
    status ENUM('active', 'archived', 'completed') DEFAULT 'active',
    visibility ENUM('public', 'private', 'team') DEFAULT 'private',
    start_date DATE,
    end_date DATE,
    budget DECIMAL(10, 2),
    settings JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_slug (slug),
    INDEX idx_user (user_id),
    INDEX idx_status (status),
    INDEX idx_dates (start_date, end_date)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Tasks table
CREATE TABLE tasks (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    project_id INT UNSIGNED NOT NULL,
    assigned_to INT UNSIGNED,
    created_by INT UNSIGNED NOT NULL,
    parent_task_id INT UNSIGNED,
    status ENUM('todo', 'in_progress', 'review', 'done', 'cancelled') DEFAULT 'todo',
    priority ENUM('low', 'normal', 'high', 'urgent') DEFAULT 'normal',
    due_date DATETIME,
    start_date DATETIME,
    completed_at TIMESTAMP NULL,
    estimated_hours DECIMAL(5, 2),
    actual_hours DECIMAL(5, 2),
    progress INT DEFAULT 0,
    position INT DEFAULT 0,
    is_recurring BOOLEAN DEFAULT FALSE,
    recurring_pattern JSON,
    tags JSON,
    attachments JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE,
    FOREIGN KEY (assigned_to) REFERENCES users(id) ON DELETE SET NULL,
    FOREIGN KEY (created_by) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (parent_task_id) REFERENCES tasks(id) ON DELETE CASCADE,
    INDEX idx_project_status (project_id, status),
    INDEX idx_assigned (assigned_to, status),
    INDEX idx_due_date (due_date),
    INDEX idx_priority (priority),
    FULLTEXT idx_search (title, description)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Comments table
CREATE TABLE comments (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    task_id INT UNSIGNED NOT NULL,
    user_id INT UNSIGNED NOT NULL,
    parent_id INT UNSIGNED,
    comment TEXT NOT NULL,
    attachments JSON,
    is_edited BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (task_id) REFERENCES tasks(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (parent_id) REFERENCES comments(id) ON DELETE CASCADE,
    INDEX idx_task (task_id),
    INDEX idx_user (user_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Activity logs table
CREATE TABLE activity_logs (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id INT UNSIGNED NOT NULL,
    type VARCHAR(50) NOT NULL,
    subject_type VARCHAR(50),
    subject_id INT UNSIGNED,
    description TEXT,
    data JSON,
    ip_address VARCHAR(45),
    user_agent VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user (user_id),
    INDEX idx_type (type),
    INDEX idx_subject (subject_type, subject_id),
    INDEX idx_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Notifications table
CREATE TABLE notifications (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id INT UNSIGNED NOT NULL,
    type VARCHAR(50) NOT NULL,
    data JSON NOT NULL,
    read_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_unread (user_id, read_at),
    INDEX idx_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Teams table
CREATE TABLE teams (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    owner_id INT UNSIGNED NOT NULL,
    settings JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (owner_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_slug (slug),
    INDEX idx_owner (owner_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Team members pivot table
CREATE TABLE team_members (
    team_id INT UNSIGNED NOT NULL,
    user_id INT UNSIGNED NOT NULL,
    role ENUM('owner', 'admin', 'member') DEFAULT 'member',
    joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (team_id, user_id),
    FOREIGN KEY (team_id) REFERENCES teams(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user (user_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- File attachments table
CREATE TABLE attachments (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    filename VARCHAR(255) NOT NULL,
    original_name VARCHAR(255) NOT NULL,
    mime_type VARCHAR(100),
    size INT UNSIGNED,
    path VARCHAR(500),
    url VARCHAR(500),
    attachable_type VARCHAR(50),
    attachable_id INT UNSIGNED,
    user_id INT UNSIGNED NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_attachable (attachable_type, attachable_id),
    INDEX idx_user (user_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Tags table
CREATE TABLE tags (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    slug VARCHAR(50) UNIQUE NOT NULL,
    color VARCHAR(7) DEFAULT '#95a5a6',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_slug (slug)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Task tags pivot table
CREATE TABLE task_tags (
    task_id INT UNSIGNED NOT NULL,
    tag_id INT UNSIGNED NOT NULL,
    PRIMARY KEY (task_id, tag_id),
    FOREIGN KEY (task_id) REFERENCES tasks(id) ON DELETE CASCADE,
    FOREIGN KEY (tag_id) REFERENCES tags(id) ON DELETE CASCADE,
    INDEX idx_tag (tag_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Time tracking table
CREATE TABLE time_entries (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    task_id INT UNSIGNED NOT NULL,
    user_id INT UNSIGNED NOT NULL,
    description TEXT,
    hours DECIMAL(5, 2) NOT NULL,
    date DATE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (task_id) REFERENCES tasks(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_task (task_id),
    INDEX idx_user (user_id),
    INDEX idx_date (date)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## Project Setup

### Step 1: Install CodeIgniter

```bash
# Create new project
composer create-project codeigniter4/appstarter getitdone
cd getitdone

# Set permissions
chmod -R 755 writable/

# Copy env file
cp env .env
```

### Step 2: Configure Environment

Edit `.env`:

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
app.appTimezone = 'UTC'

#--------------------------------------------------------------------
# DATABASE
#--------------------------------------------------------------------

database.default.hostname = localhost
database.default.database = getitdone
database.default.username = root
database.default.password =
database.default.DBDriver = MySQLi
database.default.DBPrefix =
database.default.port = 3306

#--------------------------------------------------------------------
# ENCRYPTION
#--------------------------------------------------------------------

encryption.key =

#--------------------------------------------------------------------
# SESSION
#--------------------------------------------------------------------

session.driver = CodeIgniter\Session\Handlers\DatabaseHandler
session.savePath = sessions

#--------------------------------------------------------------------
# MAIL
#--------------------------------------------------------------------

email.protocol = smtp
email.SMTPHost = smtp.gmail.com
email.SMTPUser = your-email@gmail.com
email.SMTPPass = your-password
email.SMTPPort = 587
email.SMTPCrypto = tls

#--------------------------------------------------------------------
# CUSTOM
#--------------------------------------------------------------------

app.siteName = 'GetItDone'
app.siteEmail = 'noreply@getitdone.com'
app.itemsPerPage = 20
app.maxUploadSize = 10485760
app.allowedFileTypes = 'jpg,jpeg,png,gif,pdf,doc,docx,xls,xlsx,zip'
```

### Step 3: Create Database

```sql
CREATE DATABASE getitdone
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

### Step 4: Directory Structure

```
getitdone/
├── app/
│   ├── Config/
│   ├── Controllers/
│   │   ├── Api/
│   │   ├── Admin/
│   │   └── ...
│   ├── Database/
│   │   ├── Migrations/
│   │   └── Seeds/
│   ├── Entities/
│   ├── Filters/
│   ├── Helpers/
│   ├── Libraries/
│   │   ├── Email/
│   │   ├── Upload/
│   │   └── Notification/
│   ├── Models/
│   ├── Services/
│   ├── Validation/
│   └── Views/
│       ├── layouts/
│       ├── components/
│       ├── auth/
│       ├── dashboard/
│       ├── projects/
│       ├── tasks/
│       └── ...
├── public/
│   ├── assets/
│   │   ├── css/
│   │   ├── js/
│   │   ├── images/
│   │   └── vendor/
│   └── uploads/
│       ├── avatars/
│       ├── attachments/
│       └── temp/
├── tests/
│   ├── Unit/
│   ├── Feature/
│   └── Api/
├── writable/
│   ├── cache/
│   ├── logs/
│   ├── session/
│   └── uploads/
└── ...
```

## Creating Base Classes

### Base Model

```php
<?php
// app/Models/BaseModel.php
namespace App\Models;

use CodeIgniter\Model;

class BaseModel extends Model
{
    protected $returnType = 'array';
    protected $useSoftDeletes = true;
    protected $useTimestamps = true;
    protected $createdField = 'created_at';
    protected $updatedField = 'updated_at';
    protected $deletedField = 'deleted_at';
    protected $dateFormat = 'datetime';
    protected $skipValidation = false;

    /**
     * Get paginated results with filters
     */
    public function getPaginated($filters = [], $perPage = null)
    {
        $perPage = $perPage ?: env('app.itemsPerPage', 20);

        $builder = $this->builder();

        // Apply filters
        $this->applyFilters($builder, $filters);

        return $this->paginate($perPage);
    }

    /**
     * Apply filters to query builder
     */
    protected function applyFilters($builder, $filters)
    {
        foreach ($filters as $field => $value) {
            if (empty($value)) continue;

            if (is_array($value)) {
                $builder->whereIn($field, $value);
            } elseif (strpos($field, 'like:') === 0) {
                $field = str_replace('like:', '', $field);
                $builder->like($field, $value);
            } elseif (strpos($field, '>=') !== false) {
                $field = str_replace('>=', '', $field);
                $builder->where($field . ' >=', $value);
            } elseif (strpos($field, '<=') !== false) {
                $field = str_replace('<=', '', $field);
                $builder->where($field . ' <=', $value);
            } else {
                $builder->where($field, $value);
            }
        }

        return $builder;
    }

    /**
     * Get for dropdown
     */
    public function getForDropdown($labelField = 'name', $valueField = 'id', $where = [])
    {
        $results = $this->where($where)->findAll();

        $options = ['' => '-- Select --'];
        foreach ($results as $row) {
            $options[$row[$valueField]] = $row[$labelField];
        }

        return $options;
    }

    /**
     * Check if record exists
     */
    public function exists($conditions)
    {
        return $this->where($conditions)->countAllResults() > 0;
    }

    /**
     * Bulk insert with validation
     */
    public function insertBatch(array $data, ?int $batchSize = null, bool $testing = false)
    {
        $validData = [];

        foreach ($data as $row) {
            if ($this->validate($row)) {
                $validData[] = $row;
            }
        }

        if (!empty($validData)) {
            return parent::insertBatch($validData, $batchSize, $testing);
        }

        return false;
    }

    /**
     * Activity logging
     */
    protected function logActivity($type, $description, $data = [])
    {
        $activityModel = new ActivityLogModel();

        $activityModel->insert([
            'user_id' => session()->get('user_id'),
            'type' => $type,
            'subject_type' => $this->table,
            'subject_id' => $data['id'] ?? null,
            'description' => $description,
            'data' => json_encode($data),
            'ip_address' => service('request')->getIPAddress(),
            'user_agent' => service('request')->getUserAgent()->getAgentString()
        ]);
    }

    /**
     * Get with relationships (simple eager loading)
     */
    public function with($relations)
    {
        $results = $this->findAll();

        foreach ($relations as $relation) {
            $this->loadRelation($results, $relation);
        }

        return $results;
    }

    /**
     * Load relation data
     */
    protected function loadRelation(&$results, $relation)
    {
        // Override in child models
    }
}
```

### Base Controller

```php
<?php
// app/Controllers/BaseController.php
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
     * An array of helpers to be loaded automatically
     */
    protected $helpers = ['auth', 'form', 'url', 'text', 'app'];

    /**
     * Current user
     */
    protected $currentUser;

    /**
     * View data
     */
    protected $data = [];

    /**
     * Constructor.
     */
    public function initController(RequestInterface $request, ResponseInterface $response, LoggerInterface $logger)
    {
        // Do Not Edit This Line
        parent::initController($request, $response, $logger);

        // Load services
        $this->session = \Config\Services::session();
        $this->validation = \Config\Services::validation();

        // Check authentication
        $this->checkAuth();

        // Set default view data
        $this->data['siteName'] = env('app.siteName', 'GetItDone');
        $this->data['currentUser'] = $this->currentUser;
        $this->data['notifications'] = $this->getUnreadNotifications();
    }

    /**
     * Check if user is authenticated
     */
    protected function checkAuth()
    {
        $userId = $this->session->get('user_id');

        if ($userId) {
            $userModel = new \App\Models\UserModel();
            $this->currentUser = $userModel->find($userId);

            if (!$this->currentUser || !$this->currentUser['is_active']) {
                $this->session->destroy();
                return redirect()->to('/login')->with('error', 'Your session has expired.');
            }
        }
    }

    /**
     * Require authentication
     */
    protected function requireAuth()
    {
        if (!$this->currentUser) {
            if ($this->request->isAJAX()) {
                return $this->response->setJSON([
                    'success' => false,
                    'message' => 'Authentication required'
                ])->setStatusCode(401);
            }

            return redirect()->to('/login')
                           ->with('error', 'Please login to continue');
        }
    }

    /**
     * Require specific role
     */
    protected function requireRole($roles)
    {
        $this->requireAuth();

        if (!is_array($roles)) {
            $roles = [$roles];
        }

        if (!in_array($this->currentUser['role'], $roles)) {
            if ($this->request->isAJAX()) {
                return $this->response->setJSON([
                    'success' => false,
                    'message' => 'Insufficient permissions'
                ])->setStatusCode(403);
            }

            return redirect()->back()
                           ->with('error', 'You do not have permission to access this page');
        }
    }

    /**
     * Get unread notifications
     */
    protected function getUnreadNotifications()
    {
        if (!$this->currentUser) {
            return [];
        }

        $notificationModel = new \App\Models\NotificationModel();
        return $notificationModel->where('user_id', $this->currentUser['id'])
                                 ->where('read_at', null)
                                 ->orderBy('created_at', 'DESC')
                                 ->findAll(5);
    }

    /**
     * Send JSON response
     */
    protected function jsonResponse($data, $status = 200)
    {
        return $this->response->setJSON($data)->setStatusCode($status);
    }

    /**
     * Success JSON response
     */
    protected function successResponse($data = null, $message = 'Success', $status = 200)
    {
        return $this->jsonResponse([
            'success' => true,
            'message' => $message,
            'data' => $data
        ], $status);
    }

    /**
     * Error JSON response
     */
    protected function errorResponse($message = 'Error', $errors = null, $status = 400)
    {
        return $this->jsonResponse([
            'success' => false,
            'message' => $message,
            'errors' => $errors
        ], $status);
    }

    /**
     * Render view with layout
     */
    protected function render($view, $data = [])
    {
        $this->data = array_merge($this->data, $data);
        return view($view, $this->data);
    }

    /**
     * Log activity
     */
    protected function logActivity($type, $description, $data = [])
    {
        $activityModel = new \App\Models\ActivityLogModel();

        $activityModel->insert([
            'user_id' => $this->currentUser['id'] ?? 0,
            'type' => $type,
            'description' => $description,
            'data' => json_encode($data),
            'ip_address' => $this->request->getIPAddress(),
            'user_agent' => $this->request->getUserAgent()->getAgentString()
        ]);
    }

    /**
     * Handle file upload
     */
    protected function handleFileUpload($field, $path = 'uploads/')
    {
        $file = $this->request->getFile($field);

        if (!$file || !$file->isValid()) {
            return false;
        }

        $newName = $file->getRandomName();
        $file->move(FCPATH . $path, $newName);

        return $path . $newName;
    }
}
```

### Application Helpers

```php
<?php
// app/Helpers/app_helper.php

/**
 * Get current user
 */
function current_user()
{
    $session = session();
    $userId = $session->get('user_id');

    if ($userId) {
        $userModel = new \App\Models\UserModel();
        return $userModel->find($userId);
    }

    return null;
}

/**
 * Check if user is logged in
 */
function is_logged_in()
{
    return session()->has('user_id');
}

/**
 * Check if user has role
 */
function has_role($roles)
{
    $user = current_user();

    if (!$user) {
        return false;
    }

    if (!is_array($roles)) {
        $roles = [$roles];
    }

    return in_array($user['role'], $roles);
}

/**
 * Format date
 */
function format_date($date, $format = 'M d, Y')
{
    if (empty($date)) {
        return '';
    }

    return date($format, strtotime($date));
}

/**
 * Time ago
 */
function time_ago($datetime)
{
    $time = strtotime($datetime);
    $now = time();
    $diff = $now - $time;

    if ($diff < 60) {
        return 'just now';
    } elseif ($diff < 3600) {
        $minutes = floor($diff / 60);
        return $minutes . ' ' . ($minutes == 1 ? 'minute' : 'minutes') . ' ago';
    } elseif ($diff < 86400) {
        $hours = floor($diff / 3600);
        return $hours . ' ' . ($hours == 1 ? 'hour' : 'hours') . ' ago';
    } elseif ($diff < 604800) {
        $days = floor($diff / 86400);
        return $days . ' ' . ($days == 1 ? 'day' : 'days') . ' ago';
    } else {
        return format_date($datetime);
    }
}

/**
 * Get status badge
 */
function status_badge($status)
{
    $classes = [
        'todo' => 'secondary',
        'in_progress' => 'primary',
        'review' => 'warning',
        'done' => 'success',
        'cancelled' => 'danger'
    ];

    $class = $classes[$status] ?? 'secondary';

    return '<span class="badge bg-' . $class . '">' .
           ucfirst(str_replace('_', ' ', $status)) . '</span>';
}

/**
 * Get priority badge
 */
function priority_badge($priority)
{
    $classes = [
        'low' => 'info',
        'normal' => 'secondary',
        'high' => 'warning',
        'urgent' => 'danger'
    ];

    $class = $classes[$priority] ?? 'secondary';

    return '<span class="badge bg-' . $class . '">' .
           ucfirst($priority) . '</span>';
}

/**
 * Get avatar URL
 */
function avatar_url($user)
{
    if (!empty($user['avatar'])) {
        return base_url('uploads/avatars/' . $user['avatar']);
    }

    // Generate gravatar
    $hash = md5(strtolower(trim($user['email'])));
    return "https://www.gravatar.com/avatar/{$hash}?d=mp&s=200";
}

/**
 * Generate unique slug
 */
function generate_slug($string, $table = null, $field = 'slug')
{
    $slug = url_title($string, '-', true);

    if ($table) {
        $db = \Config\Database::connect();
        $count = 1;
        $originalSlug = $slug;

        while ($db->table($table)->where($field, $slug)->countAllResults() > 0) {
            $slug = $originalSlug . '-' . $count;
            $count++;
        }
    }

    return $slug;
}
```

## Service Layer Architecture

### Task Service

```php
<?php
// app/Services/TaskService.php
namespace App\Services;

use App\Models\TaskModel;
use App\Models\ProjectModel;
use App\Models\NotificationModel;
use App\Models\ActivityLogModel;

class TaskService
{
    protected $taskModel;
    protected $projectModel;
    protected $notificationModel;
    protected $activityModel;

    public function __construct()
    {
        $this->taskModel = new TaskModel();
        $this->projectModel = new ProjectModel();
        $this->notificationModel = new NotificationModel();
        $this->activityModel = new ActivityLogModel();
    }

    /**
     * Create a new task
     */
    public function createTask($data, $userId)
    {
        $db = \Config\Database::connect();
        $db->transStart();

        try {
            // Prepare task data
            $taskData = [
                'title' => $data['title'],
                'description' => $data['description'] ?? '',
                'project_id' => $data['project_id'],
                'assigned_to' => $data['assigned_to'] ?? null,
                'created_by' => $userId,
                'status' => 'todo',
                'priority' => $data['priority'] ?? 'normal',
                'due_date' => $data['due_date'] ?? null,
                'tags' => isset($data['tags']) ? json_encode($data['tags']) : null
            ];

            // Create task
            $taskId = $this->taskModel->insert($taskData);

            if (!$taskId) {
                throw new \Exception('Failed to create task');
            }

            // Send notification to assigned user
            if (!empty($data['assigned_to']) && $data['assigned_to'] != $userId) {
                $this->notificationModel->create(
                    $data['assigned_to'],
                    'task_assigned',
                    [
                        'task_id' => $taskId,
                        'task_title' => $data['title'],
                        'assigned_by' => $userId
                    ]
                );
            }

            // Log activity
            $this->activityModel->log(
                $userId,
                'task_created',
                'tasks',
                $taskId,
                "Created task: {$data['title']}"
            );

            $db->transComplete();

            if ($db->transStatus() === false) {
                throw new \Exception('Transaction failed');
            }

            return $taskId;

        } catch (\Exception $e) {
            $db->transRollback();
            log_message('error', 'Task creation failed: ' . $e->getMessage());
            return false;
        }
    }

    /**
     * Update task status
     */
    public function updateStatus($taskId, $status, $userId)
    {
        $task = $this->taskModel->find($taskId);

        if (!$task) {
            return false;
        }

        $oldStatus = $task['status'];

        // Update task
        $updated = $this->taskModel->update($taskId, [
            'status' => $status,
            'completed_at' => $status === 'done' ? date('Y-m-d H:i:s') : null
        ]);

        if ($updated) {
            // Notify assigned user
            if ($task['assigned_to'] && $task['assigned_to'] != $userId) {
                $this->notificationModel->create(
                    $task['assigned_to'],
                    'task_status_changed',
                    [
                        'task_id' => $taskId,
                        'task_title' => $task['title'],
                        'old_status' => $oldStatus,
                        'new_status' => $status,
                        'changed_by' => $userId
                    ]
                );
            }

            // Log activity
            $this->activityModel->log(
                $userId,
                'task_status_changed',
                'tasks',
                $taskId,
                "Changed task status from {$oldStatus} to {$status}"
            );
        }

        return $updated;
    }

    /**
     * Get tasks for user dashboard
     */
    public function getUserTasks($userId, $filters = [])
    {
        $builder = $this->taskModel->builder();

        // Base query
        $builder->select('tasks.*, projects.name as project_name, projects.color as project_color')
                ->join('projects', 'projects.id = tasks.project_id')
                ->where('tasks.assigned_to', $userId)
                ->where('tasks.deleted_at', null);

        // Apply filters
        if (!empty($filters['status'])) {
            $builder->where('tasks.status', $filters['status']);
        }

        if (!empty($filters['priority'])) {
            $builder->where('tasks.priority', $filters['priority']);
        }

        if (!empty($filters['project_id'])) {
            $builder->where('tasks.project_id', $filters['project_id']);
        }

        if (!empty($filters['due_soon'])) {
            $builder->where('tasks.due_date <=', date('Y-m-d', strtotime('+7 days')))
                    ->where('tasks.due_date >=', date('Y-m-d'));
        }

        // Sort
        $sortField = $filters['sort'] ?? 'due_date';
        $sortOrder = $filters['order'] ?? 'ASC';
        $builder->orderBy('tasks.' . $sortField, $sortOrder);

        return $builder->get()->getResultArray();
    }

    /**
     * Get task statistics
     */
    public function getStatistics($userId = null, $projectId = null)
    {
        $builder = $this->taskModel->builder();

        if ($userId) {
            $builder->where('assigned_to', $userId);
        }

        if ($projectId) {
            $builder->where('project_id', $projectId);
        }

        $stats = [
            'total' => $builder->countAllResults(false),
            'by_status' => [],
            'by_priority' => [],
            'overdue' => 0,
            'due_today' => 0,
            'due_this_week' => 0
        ];

        // Count by status
        foreach (['todo', 'in_progress', 'review', 'done'] as $status) {
            $stats['by_status'][$status] = (clone $builder)
                ->where('status', $status)
                ->countAllResults();
        }

        // Count by priority
        foreach (['low', 'normal', 'high', 'urgent'] as $priority) {
            $stats['by_priority'][$priority] = (clone $builder)
                ->where('priority', $priority)
                ->where('status !=', 'done')
                ->countAllResults();
        }

        // Overdue tasks
        $stats['overdue'] = (clone $builder)
            ->where('due_date <', date('Y-m-d'))
            ->where('status !=', 'done')
            ->countAllResults();

        // Due today
        $stats['due_today'] = (clone $builder)
            ->where('due_date', date('Y-m-d'))
            ->where('status !=', 'done')
            ->countAllResults();

        // Due this week
        $stats['due_this_week'] = (clone $builder)
            ->where('due_date >=', date('Y-m-d'))
            ->where('due_date <=', date('Y-m-d', strtotime('+7 days')))
            ->where('status !=', 'done')
            ->countAllResults();

        return $stats;
    }
}
```

## Configuration Files

### Routes Configuration

```php
<?php
// app/Config/Routes.php
namespace Config;

$routes = Services::routes();

// Load the system's routing file first
if (file_exists(SYSTEMPATH . 'Config/Routes.php')) {
    require SYSTEMPATH . 'Config/Routes.php';
}

$routes->setDefaultNamespace('App\Controllers');
$routes->setDefaultController('Home');
$routes->setDefaultMethod('index');
$routes->setTranslateURIDashes(false);
$routes->set404Override();
$routes->setAutoRoute(false);

/**
 * Route Definitions
 */

// Public routes
$routes->get('/', 'Home::index', ['as' => 'home']);

// Authentication routes
$routes->group('auth', function($routes) {
    $routes->get('login', 'AuthController::login', ['as' => 'login']);
    $routes->post('login', 'AuthController::attemptLogin');
    $routes->get('register', 'AuthController::register', ['as' => 'register']);
    $routes->post('register', 'AuthController::attemptRegister');
    $routes->get('logout', 'AuthController::logout', ['as' => 'logout']);
    $routes->get('forgot-password', 'AuthController::forgotPassword');
    $routes->post('forgot-password', 'AuthController::sendResetLink');
    $routes->get('reset-password/(:hash)', 'AuthController::resetPassword/$1');
    $routes->post('reset-password', 'AuthController::attemptReset');
    $routes->get('verify-email/(:hash)', 'AuthController::verifyEmail/$1');
});

// Protected routes
$routes->group('', ['filter' => 'auth'], function($routes) {
    // Dashboard
    $routes->get('dashboard', 'DashboardController::index', ['as' => 'dashboard']);

    // Profile
    $routes->get('profile', 'ProfileController::index');
    $routes->post('profile/update', 'ProfileController::update');
    $routes->post('profile/avatar', 'ProfileController::updateAvatar');
    $routes->post('profile/password', 'ProfileController::changePassword');

    // Projects
    $routes->resource('projects');
    $routes->post('projects/(:num)/archive', 'Projects::archive/$1');
    $routes->post('projects/(:num)/restore', 'Projects::restore/$1');

    // Tasks
    $routes->resource('tasks');
    $routes->post('tasks/(:num)/status', 'Tasks::updateStatus/$1');
    $routes->post('tasks/(:num)/assign', 'Tasks::assign/$1');
    $routes->post('tasks/(:num)/comment', 'Tasks::addComment/$1');
    $routes->get('tasks/(:num)/comments', 'Tasks::getComments/$1');

    // Teams
    $routes->resource('teams');
    $routes->post('teams/(:num)/invite', 'Teams::inviteMember/$1');
    $routes->post('teams/(:num)/remove/(:num)', 'Teams::removeMember/$1/$2');

    // Notifications
    $routes->get('notifications', 'NotificationController::index');
    $routes->post('notifications/(:num)/read', 'NotificationController::markAsRead/$1');
    $routes->post('notifications/read-all', 'NotificationController::markAllAsRead');

    // Search
    $routes->get('search', 'SearchController::index');
});

// Admin routes
$routes->group('admin', ['filter' => 'auth:admin'], function($routes) {
    $routes->get('/', 'Admin\DashboardController::index');
    $routes->resource('users', ['controller' => 'Admin\UserController']);
    $routes->get('settings', 'Admin\SettingsController::index');
    $routes->post('settings', 'Admin\SettingsController::update');
    $routes->get('logs', 'Admin\LogController::index');
});

// API routes
$routes->group('api/v1', ['namespace' => 'App\Controllers\Api', 'filter' => 'api'], function($routes) {
    $routes->post('auth/login', 'AuthController::login');
    $routes->post('auth/refresh', 'AuthController::refresh');
    $routes->post('auth/logout', 'AuthController::logout');

    $routes->resource('projects', ['controller' => 'ProjectController']);
    $routes->resource('tasks', ['controller' => 'TaskController']);
    $routes->get('tasks/user/(:num)', 'TaskController::userTasks/$1');
    $routes->post('tasks/(:num)/status', 'TaskController::updateStatus/$1');

    $routes->get('stats/dashboard', 'StatsController::dashboard');
    $routes->get('stats/project/(:num)', 'StatsController::project/$1');
});

/**
 * Additional routing will go here...
 */

if (file_exists(APPPATH . 'Config/Routes/*.php')) {
    foreach (glob(APPPATH . 'Config/Routes/*.php') as $routeFile) {
        require $routeFile;
    }
}
```

## Testing Setup

```php
<?php
// tests/TestCase.php
namespace Tests;

use CodeIgniter\Test\CIUnitTestCase;
use CodeIgniter\Test\DatabaseTestTrait;

class TestCase extends CIUnitTestCase
{
    use DatabaseTestTrait;

    protected $refresh = true;
    protected $namespace = 'App';

    public function setUp(): void
    {
        parent::setUp();

        // Additional setup
    }

    protected function createUser($data = [])
    {
        $defaults = [
            'username' => 'testuser',
            'email' => 'test@example.com',
            'password' => password_hash('password', PASSWORD_DEFAULT),
            'role' => 'user',
            'is_active' => true
        ];

        $data = array_merge($defaults, $data);

        $userModel = new \App\Models\UserModel();
        return $userModel->insert($data);
    }

    protected function actingAs($user)
    {
        session()->set('user_id', is_array($user) ? $user['id'] : $user);
        return $this;
    }
}
```

## Summary

We've laid the foundation for GetItDone! Our project is well-architected with:

- Comprehensive database schema
- Organized directory structure
- Base classes for models and controllers
- Service layer for business logic
- Helper functions for common tasks
- Routing configuration
- Testing setup

Key decisions made:
- Using service classes to separate business logic
- Implementing soft deletes for data recovery
- JSON columns for flexible data storage
- Full-text search for better user experience
- Activity logging for audit trails
- Notification system for real-time updates

Next, we'll implement authentication and user management to secure our application!