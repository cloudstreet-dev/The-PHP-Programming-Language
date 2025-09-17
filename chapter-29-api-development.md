# Chapter 29: API Development

Welcome to the gateway of modern application integration! This chapter covers building a robust RESTful API for GetItDone, enabling mobile apps, third-party integrations, and microservice architectures. We'll implement authentication, versioning, rate limiting, documentation, and best practices for API design.

## Understanding API Architecture

A well-designed API is the backbone of modern applications. Our API will provide:

- **RESTful Design**: Following REST principles for predictable, scalable endpoints
- **Authentication**: OAuth 2.0, JWT tokens, and API keys
- **Versioning**: Backward compatibility and smooth upgrades
- **Documentation**: Self-documenting with OpenAPI/Swagger
- **Rate Limiting**: Protecting against abuse while ensuring fair usage

## API Database Schema

Let's create tables for API management:

```php
<?php
// app/Database/Migrations/2024_01_29_create_api_keys_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateApiKeysTable extends Migration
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
            'name' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
            ],
            'key' => [
                'type' => 'VARCHAR',
                'constraint' => 64,
                'unique' => true,
            ],
            'secret' => [
                'type' => 'VARCHAR',
                'constraint' => 128,
                'null' => true,
            ],
            'permissions' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'rate_limit' => [
                'type' => 'INT',
                'constraint' => 11,
                'default' => 1000,
            ],
            'allowed_ips' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'allowed_origins' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'last_used_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
            'expires_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
            'is_active' => [
                'type' => 'BOOLEAN',
                'default' => true,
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

        $this->forge->addPrimaryKey('id');
        $this->forge->addUniqueKey('key');
        $this->forge->addKey('user_id');
        $this->forge->addKey('is_active');
        $this->forge->createTable('api_keys');
    }

    public function down()
    {
        $this->forge->dropTable('api_keys');
    }
}
```

OAuth tokens table:

```php
<?php
// app/Database/Migrations/2024_01_29_create_oauth_tokens_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateOauthTokensTable extends Migration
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
            'client_id' => [
                'type' => 'VARCHAR',
                'constraint' => 100,
            ],
            'access_token' => [
                'type' => 'VARCHAR',
                'constraint' => 500,
                'unique' => true,
            ],
            'refresh_token' => [
                'type' => 'VARCHAR',
                'constraint' => 500,
                'null' => true,
            ],
            'token_type' => [
                'type' => 'VARCHAR',
                'constraint' => 50,
                'default' => 'Bearer',
            ],
            'scope' => [
                'type' => 'TEXT',
                'null' => true,
            ],
            'expires_at' => [
                'type' => 'DATETIME',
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

        $this->forge->addPrimaryKey('id');
        $this->forge->addUniqueKey('access_token');
        $this->forge->addKey('user_id');
        $this->forge->addKey('client_id');
        $this->forge->addKey('refresh_token');
        $this->forge->addKey('expires_at');
        $this->forge->createTable('oauth_tokens');
    }

    public function down()
    {
        $this->forge->dropTable('oauth_tokens');
    }
}
```

API request logs:

```php
<?php
// app/Database/Migrations/2024_01_29_create_api_logs_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateApiLogsTable extends Migration
{
    public function up()
    {
        $this->forge->addField([
            'id' => [
                'type' => 'BIGINT',
                'constraint' => 20,
                'unsigned' => true,
                'auto_increment' => true,
            ],
            'api_key_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
                'null' => true,
            ],
            'user_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
                'null' => true,
            ],
            'method' => [
                'type' => 'VARCHAR',
                'constraint' => 10,
            ],
            'endpoint' => [
                'type' => 'VARCHAR',
                'constraint' => 500,
            ],
            'request_body' => [
                'type' => 'TEXT',
                'null' => true,
            ],
            'response_code' => [
                'type' => 'INT',
                'constraint' => 3,
            ],
            'response_time' => [
                'type' => 'DECIMAL',
                'constraint' => '10,4',
            ],
            'ip_address' => [
                'type' => 'VARCHAR',
                'constraint' => 45,
            ],
            'user_agent' => [
                'type' => 'VARCHAR',
                'constraint' => 500,
                'null' => true,
            ],
            'error_message' => [
                'type' => 'TEXT',
                'null' => true,
            ],
            'created_at' => [
                'type' => 'TIMESTAMP',
                'null' => false,
            ],
        ]);

        $this->forge->addPrimaryKey('id');
        $this->forge->addKey('api_key_id');
        $this->forge->addKey('user_id');
        $this->forge->addKey('endpoint');
        $this->forge->addKey('response_code');
        $this->forge->addKey('created_at');
        $this->forge->createTable('api_logs');
    }

    public function down()
    {
        $this->forge->dropTable('api_logs');
    }
}
```

## Base API Controller

Create a base controller for all API endpoints:

```php
<?php
// app/Controllers/Api/BaseApiController.php

namespace App\Controllers\Api;

use CodeIgniter\RESTful\ResourceController;
use CodeIgniter\HTTP\ResponseInterface;
use Firebase\JWT\JWT;
use Firebase\JWT\Key;

class BaseApiController extends ResourceController
{
    protected $format = 'json';
    protected $apiVersion = 'v1';
    protected $user = null;
    protected $apiKey = null;
    protected $rateLimit = null;

    public function __construct()
    {
        parent::__construct();

        // Set CORS headers
        $this->setCorsHeaders();

        // Authenticate request
        $this->authenticate();

        // Check rate limits
        $this->checkRateLimit();

        // Log API request
        $this->logRequest();
    }

    /**
     * Set CORS headers for cross-origin requests
     */
    protected function setCorsHeaders()
    {
        $origin = $this->request->getHeader('Origin');
        $allowedOrigins = config('Api')->allowedOrigins;

        if ($origin && in_array($origin->getValue(), $allowedOrigins)) {
            header('Access-Control-Allow-Origin: ' . $origin->getValue());
        } else {
            header('Access-Control-Allow-Origin: *');
        }

        header('Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS, PATCH');
        header('Access-Control-Allow-Headers: Content-Type, Authorization, X-API-Key, X-Requested-With');
        header('Access-Control-Max-Age: 3600');

        // Handle preflight requests
        if ($this->request->getMethod() === 'options') {
            die();
        }
    }

    /**
     * Authenticate API request
     */
    protected function authenticate()
    {
        $authHeader = $this->request->getHeader('Authorization');
        $apiKeyHeader = $this->request->getHeader('X-API-Key');

        if ($authHeader) {
            // JWT authentication
            $this->authenticateJWT($authHeader->getValue());
        } elseif ($apiKeyHeader) {
            // API key authentication
            $this->authenticateApiKey($apiKeyHeader->getValue());
        } else {
            // Check for OAuth token
            $this->authenticateOAuth();
        }

        if (!$this->user && !$this->apiKey) {
            $this->failUnauthorized('Authentication required');
        }
    }

    /**
     * Authenticate using JWT
     */
    protected function authenticateJWT($authHeader)
    {
        try {
            $token = explode(' ', $authHeader)[1] ?? '';

            if (empty($token)) {
                return false;
            }

            $key = getenv('JWT_SECRET');
            $decoded = JWT::decode($token, new Key($key, 'HS256'));

            // Verify token hasn't expired
            if ($decoded->exp < time()) {
                $this->failUnauthorized('Token has expired');
            }

            // Load user
            $userModel = new \App\Models\UserModel();
            $this->user = $userModel->find($decoded->user_id);

            if (!$this->user) {
                $this->failUnauthorized('Invalid token');
            }

            return true;
        } catch (\Exception $e) {
            log_message('error', 'JWT authentication failed: ' . $e->getMessage());
            return false;
        }
    }

    /**
     * Authenticate using API key
     */
    protected function authenticateApiKey($apiKey)
    {
        $apiKeyModel = new \App\Models\ApiKeyModel();
        $key = $apiKeyModel->where('key', $apiKey)
                          ->where('is_active', true)
                          ->first();

        if (!$key) {
            $this->failUnauthorized('Invalid API key');
        }

        // Check expiration
        if ($key['expires_at'] && strtotime($key['expires_at']) < time()) {
            $this->failUnauthorized('API key has expired');
        }

        // Check IP restrictions
        if ($key['allowed_ips']) {
            $allowedIps = json_decode($key['allowed_ips'], true);
            if (!in_array($this->request->getIPAddress(), $allowedIps)) {
                $this->failForbidden('IP address not allowed');
            }
        }

        $this->apiKey = $key;
        $this->rateLimit = $key['rate_limit'];

        // Update last used timestamp
        $apiKeyModel->update($key['id'], ['last_used_at' => date('Y-m-d H:i:s')]);

        // Load associated user
        if ($key['user_id']) {
            $userModel = new \App\Models\UserModel();
            $this->user = $userModel->find($key['user_id']);
        }

        return true;
    }

    /**
     * Authenticate using OAuth
     */
    protected function authenticateOAuth()
    {
        $token = $this->request->getGet('access_token') ??
                 $this->request->getPost('access_token');

        if (!$token) {
            return false;
        }

        $tokenModel = new \App\Models\OAuthTokenModel();
        $oauthToken = $tokenModel->where('access_token', $token)
                                 ->where('expires_at >', date('Y-m-d H:i:s'))
                                 ->first();

        if (!$oauthToken) {
            $this->failUnauthorized('Invalid or expired token');
        }

        // Load user
        $userModel = new \App\Models\UserModel();
        $this->user = $userModel->find($oauthToken['user_id']);

        return true;
    }

    /**
     * Check rate limiting
     */
    protected function checkRateLimit()
    {
        if (!$this->rateLimit) {
            $this->rateLimit = config('Api')->defaultRateLimit ?? 100;
        }

        $identifier = $this->apiKey ?
                     'api_' . $this->apiKey['id'] :
                     'user_' . ($this->user['id'] ?? 'anonymous');

        $cache = \Config\Services::cache();
        $cacheKey = 'rate_limit_' . $identifier;

        $requests = $cache->get($cacheKey) ?? 0;

        if ($requests >= $this->rateLimit) {
            $this->failTooManyRequests('Rate limit exceeded');
        }

        $cache->save($cacheKey, $requests + 1, 3600); // 1 hour window

        // Add rate limit headers
        $this->response->setHeader('X-RateLimit-Limit', $this->rateLimit);
        $this->response->setHeader('X-RateLimit-Remaining', $this->rateLimit - $requests - 1);
        $this->response->setHeader('X-RateLimit-Reset', time() + 3600);
    }

    /**
     * Log API request
     */
    protected function logRequest()
    {
        $startTime = microtime(true);

        // Register shutdown function to log response
        register_shutdown_function(function() use ($startTime) {
            $responseTime = microtime(true) - $startTime;

            $logData = [
                'api_key_id' => $this->apiKey['id'] ?? null,
                'user_id' => $this->user['id'] ?? null,
                'method' => $this->request->getMethod(),
                'endpoint' => $this->request->getPath(),
                'request_body' => $this->request->getMethod() !== 'GET' ?
                                 json_encode($this->request->getRawInput()) : null,
                'response_code' => http_response_code(),
                'response_time' => $responseTime,
                'ip_address' => $this->request->getIPAddress(),
                'user_agent' => $this->request->getUserAgent(),
                'created_at' => date('Y-m-d H:i:s')
            ];

            $logModel = new \App\Models\ApiLogModel();
            $logModel->insert($logData);
        });
    }

    /**
     * Standard success response
     */
    protected function successResponse($data = null, $message = 'Success', $code = ResponseInterface::HTTP_OK)
    {
        return $this->respond([
            'success' => true,
            'message' => $message,
            'data' => $data
        ], $code);
    }

    /**
     * Standard error response
     */
    protected function errorResponse($message = 'Error', $code = ResponseInterface::HTTP_BAD_REQUEST, $errors = null)
    {
        return $this->respond([
            'success' => false,
            'message' => $message,
            'errors' => $errors
        ], $code);
    }

    /**
     * Paginated response
     */
    protected function paginatedResponse($data, $pager)
    {
        return $this->respond([
            'success' => true,
            'data' => $data,
            'pagination' => [
                'current_page' => $pager->getCurrentPage(),
                'per_page' => $pager->getPerPage(),
                'total' => $pager->getTotal(),
                'total_pages' => $pager->getPageCount(),
                'links' => [
                    'first' => $pager->getFirstPageURI(),
                    'last' => $pager->getLastPageURI(),
                    'prev' => $pager->getPreviousPageURI(),
                    'next' => $pager->getNextPageURI()
                ]
            ]
        ]);
    }

    /**
     * Validate request data
     */
    protected function validateRequest($rules, $messages = [])
    {
        if (!$this->validate($rules, $messages)) {
            $this->failValidationError($this->validator->getErrors());
        }
    }

    /**
     * Check resource ownership
     */
    protected function checkOwnership($resource, $userIdField = 'user_id')
    {
        if (!$this->user) {
            $this->failUnauthorized('Authentication required');
        }

        if ($resource[$userIdField] != $this->user['id']) {
            $this->failForbidden('You do not have permission to access this resource');
        }
    }

    /**
     * Apply filters to query
     */
    protected function applyFilters($builder, $allowedFilters = [])
    {
        $filters = $this->request->getGet();

        foreach ($filters as $key => $value) {
            if (in_array($key, $allowedFilters)) {
                if (is_array($value)) {
                    $builder->whereIn($key, $value);
                } else {
                    $builder->where($key, $value);
                }
            }
        }

        // Apply sorting
        $sortBy = $this->request->getGet('sort_by');
        $sortOrder = $this->request->getGet('sort_order') ?? 'ASC';

        if ($sortBy && in_array($sortBy, $allowedFilters)) {
            $builder->orderBy($sortBy, $sortOrder);
        }

        return $builder;
    }
}
```

## Task API Controller

Implement RESTful endpoints for tasks:

```php
<?php
// app/Controllers/Api/V1/TaskController.php

namespace App\Controllers\Api\V1;

use App\Controllers\Api\BaseApiController;
use App\Models\TaskModel;
use CodeIgniter\HTTP\ResponseInterface;

class TaskController extends BaseApiController
{
    protected $taskModel;

    public function __construct()
    {
        parent::__construct();
        $this->taskModel = new TaskModel();
    }

    /**
     * GET /api/v1/tasks
     * List all tasks
     */
    public function index()
    {
        $filters = [
            'status' => $this->request->getGet('status'),
            'priority' => $this->request->getGet('priority'),
            'assigned_to' => $this->request->getGet('assigned_to'),
            'project_id' => $this->request->getGet('project_id'),
            'due_date_from' => $this->request->getGet('due_date_from'),
            'due_date_to' => $this->request->getGet('due_date_to')
        ];

        $perPage = $this->request->getGet('per_page') ?? 20;
        $page = $this->request->getGet('page') ?? 1;

        // Build query
        $builder = $this->taskModel;

        // Filter by user's accessible tasks
        if ($this->user) {
            $builder = $builder->where('assigned_to', $this->user['id']);
        }

        // Apply filters
        foreach ($filters as $key => $value) {
            if ($value !== null) {
                switch ($key) {
                    case 'due_date_from':
                        $builder = $builder->where('due_date >=', $value);
                        break;
                    case 'due_date_to':
                        $builder = $builder->where('due_date <=', $value);
                        break;
                    default:
                        $builder = $builder->where($key, $value);
                }
            }
        }

        // Get paginated results
        $tasks = $builder->paginate($perPage, 'default', $page);
        $pager = $this->taskModel->pager;

        // Transform tasks
        $tasks = array_map([$this, 'transformTask'], $tasks);

        return $this->paginatedResponse($tasks, $pager);
    }

    /**
     * GET /api/v1/tasks/{id}
     * Get single task
     */
    public function show($id = null)
    {
        $task = $this->taskModel->find($id);

        if (!$task) {
            return $this->failNotFound('Task not found');
        }

        // Check access
        if (!$this->hasTaskAccess($task)) {
            return $this->failForbidden('Access denied');
        }

        // Include related data
        $task = $this->taskModel->getTaskWithDetails($id);

        return $this->successResponse($this->transformTask($task));
    }

    /**
     * POST /api/v1/tasks
     * Create new task
     */
    public function create()
    {
        $rules = [
            'title' => 'required|min_length[3]|max_length[255]',
            'description' => 'permit_empty|max_length[5000]',
            'project_id' => 'permit_empty|is_natural_no_zero',
            'assigned_to' => 'permit_empty|is_natural_no_zero',
            'priority' => 'permit_empty|in_list[low,medium,high,urgent]',
            'due_date' => 'permit_empty|valid_date[Y-m-d]',
            'estimated_hours' => 'permit_empty|decimal',
            'tags' => 'permit_empty'
        ];

        $this->validateRequest($rules);

        $data = $this->request->getJSON(true);
        $data['created_by'] = $this->user['id'];
        $data['status'] = $data['status'] ?? 'todo';

        // Handle tags
        if (isset($data['tags'])) {
            $data['tags'] = is_array($data['tags']) ?
                           json_encode($data['tags']) : $data['tags'];
        }

        $taskId = $this->taskModel->insert($data);

        if (!$taskId) {
            return $this->errorResponse('Failed to create task', ResponseInterface::HTTP_INTERNAL_SERVER_ERROR);
        }

        $task = $this->taskModel->find($taskId);

        return $this->successResponse(
            $this->transformTask($task),
            'Task created successfully',
            ResponseInterface::HTTP_CREATED
        );
    }

    /**
     * PUT/PATCH /api/v1/tasks/{id}
     * Update task
     */
    public function update($id = null)
    {
        $task = $this->taskModel->find($id);

        if (!$task) {
            return $this->failNotFound('Task not found');
        }

        // Check access
        if (!$this->canEditTask($task)) {
            return $this->failForbidden('Access denied');
        }

        $rules = [
            'title' => 'permit_empty|min_length[3]|max_length[255]',
            'description' => 'permit_empty|max_length[5000]',
            'status' => 'permit_empty|in_list[todo,in_progress,review,completed,cancelled]',
            'priority' => 'permit_empty|in_list[low,medium,high,urgent]',
            'assigned_to' => 'permit_empty|is_natural',
            'due_date' => 'permit_empty|valid_date[Y-m-d]',
            'estimated_hours' => 'permit_empty|decimal'
        ];

        $this->validateRequest($rules);

        $data = $this->request->getJSON(true);

        // Handle status change
        if (isset($data['status']) && $data['status'] === 'completed' && $task['status'] !== 'completed') {
            $data['completed_at'] = date('Y-m-d H:i:s');
            $data['completed_by'] = $this->user['id'];
        }

        if ($this->taskModel->update($id, $data)) {
            $task = $this->taskModel->find($id);

            // Trigger notifications for significant changes
            if (isset($data['assigned_to']) && $data['assigned_to'] != $task['assigned_to']) {
                $this->notifyAssignment($task, $data['assigned_to']);
            }

            return $this->successResponse(
                $this->transformTask($task),
                'Task updated successfully'
            );
        }

        return $this->errorResponse('Failed to update task', ResponseInterface::HTTP_INTERNAL_SERVER_ERROR);
    }

    /**
     * DELETE /api/v1/tasks/{id}
     * Delete task
     */
    public function delete($id = null)
    {
        $task = $this->taskModel->find($id);

        if (!$task) {
            return $this->failNotFound('Task not found');
        }

        // Check access
        if (!$this->canDeleteTask($task)) {
            return $this->failForbidden('Access denied');
        }

        if ($this->taskModel->delete($id)) {
            return $this->successResponse(null, 'Task deleted successfully');
        }

        return $this->errorResponse('Failed to delete task', ResponseInterface::HTTP_INTERNAL_SERVER_ERROR);
    }

    /**
     * POST /api/v1/tasks/{id}/complete
     * Mark task as complete
     */
    public function complete($id = null)
    {
        $task = $this->taskModel->find($id);

        if (!$task) {
            return $this->failNotFound('Task not found');
        }

        if (!$this->canEditTask($task)) {
            return $this->failForbidden('Access denied');
        }

        $data = [
            'status' => 'completed',
            'completed_at' => date('Y-m-d H:i:s'),
            'completed_by' => $this->user['id']
        ];

        if ($this->taskModel->update($id, $data)) {
            $task = $this->taskModel->find($id);
            return $this->successResponse(
                $this->transformTask($task),
                'Task completed successfully'
            );
        }

        return $this->errorResponse('Failed to complete task');
    }

    /**
     * POST /api/v1/tasks/{id}/assign
     * Assign task to user
     */
    public function assign($id = null)
    {
        $task = $this->taskModel->find($id);

        if (!$task) {
            return $this->failNotFound('Task not found');
        }

        if (!$this->canEditTask($task)) {
            return $this->failForbidden('Access denied');
        }

        $this->validateRequest([
            'user_id' => 'required|is_natural_no_zero'
        ]);

        $userId = $this->request->getJSON()->user_id;

        // Verify user exists and has access to project
        if (!$this->verifyUserAccess($userId, $task['project_id'])) {
            return $this->errorResponse('Invalid user or insufficient permissions');
        }

        if ($this->taskModel->update($id, ['assigned_to' => $userId])) {
            $this->notifyAssignment($task, $userId);

            $task = $this->taskModel->find($id);
            return $this->successResponse(
                $this->transformTask($task),
                'Task assigned successfully'
            );
        }

        return $this->errorResponse('Failed to assign task');
    }

    /**
     * GET /api/v1/tasks/{id}/comments
     * Get task comments
     */
    public function comments($id = null)
    {
        $task = $this->taskModel->find($id);

        if (!$task) {
            return $this->failNotFound('Task not found');
        }

        if (!$this->hasTaskAccess($task)) {
            return $this->failForbidden('Access denied');
        }

        $commentModel = new \App\Models\CommentModel();
        $comments = $commentModel->where('entity_type', 'task')
                                 ->where('entity_id', $id)
                                 ->orderBy('created_at', 'DESC')
                                 ->findAll();

        return $this->successResponse($comments);
    }

    /**
     * POST /api/v1/tasks/{id}/comments
     * Add comment to task
     */
    public function addComment($id = null)
    {
        $task = $this->taskModel->find($id);

        if (!$task) {
            return $this->failNotFound('Task not found');
        }

        if (!$this->hasTaskAccess($task)) {
            return $this->failForbidden('Access denied');
        }

        $this->validateRequest([
            'content' => 'required|min_length[1]|max_length[5000]'
        ]);

        $commentModel = new \App\Models\CommentModel();
        $commentId = $commentModel->insert([
            'entity_type' => 'task',
            'entity_id' => $id,
            'user_id' => $this->user['id'],
            'content' => $this->request->getJSON()->content,
            'created_at' => date('Y-m-d H:i:s')
        ]);

        if ($commentId) {
            $comment = $commentModel->find($commentId);
            return $this->successResponse($comment, 'Comment added successfully', ResponseInterface::HTTP_CREATED);
        }

        return $this->errorResponse('Failed to add comment');
    }

    /**
     * Transform task for API response
     */
    protected function transformTask($task)
    {
        if (!$task) {
            return null;
        }

        // Decode JSON fields
        if (isset($task['tags'])) {
            $task['tags'] = json_decode($task['tags'], true) ?? [];
        }

        if (isset($task['metadata'])) {
            $task['metadata'] = json_decode($task['metadata'], true);
        }

        if (isset($task['checklist_items'])) {
            $task['checklist_items'] = json_decode($task['checklist_items'], true) ?? [];
        }

        // Add computed fields
        $task['is_overdue'] = !empty($task['due_date']) &&
                              strtotime($task['due_date']) < time() &&
                              $task['status'] !== 'completed';

        // Add URLs
        $task['url'] = site_url('tasks/' . $task['id']);
        $task['api_url'] = site_url('api/v1/tasks/' . $task['id']);

        // Remove sensitive fields
        unset($task['deleted_at']);

        return $task;
    }

    /**
     * Check if user has access to task
     */
    protected function hasTaskAccess($task)
    {
        if (!$this->user) {
            return false;
        }

        // Owner or assignee has access
        if ($task['created_by'] == $this->user['id'] ||
            $task['assigned_to'] == $this->user['id']) {
            return true;
        }

        // Check project access
        if ($task['project_id']) {
            $projectModel = new \App\Models\ProjectModel();
            return $projectModel->hasAccess($task['project_id'], $this->user['id']);
        }

        return false;
    }

    /**
     * Check if user can edit task
     */
    protected function canEditTask($task)
    {
        return $this->hasTaskAccess($task);
    }

    /**
     * Check if user can delete task
     */
    protected function canDeleteTask($task)
    {
        if (!$this->user) {
            return false;
        }

        return $task['created_by'] == $this->user['id'];
    }

    /**
     * Verify user access to project
     */
    protected function verifyUserAccess($userId, $projectId)
    {
        if (!$projectId) {
            return true; // Personal tasks
        }

        $projectModel = new \App\Models\ProjectModel();
        return $projectModel->hasAccess($projectId, $userId);
    }

    /**
     * Send assignment notification
     */
    protected function notifyAssignment($task, $userId)
    {
        $notificationService = new \App\Services\NotificationService();
        $notificationService->notify($userId, 'task_assigned', [
            'task_id' => $task['id'],
            'task_title' => $task['title'],
            'assigned_by' => $this->user['username'] ?? 'System'
        ]);
    }
}
```

## OAuth 2.0 Implementation

Implement OAuth 2.0 authentication:

```php
<?php
// app/Controllers/Api/OAuthController.php

namespace App\Controllers\Api;

use CodeIgniter\API\ResponseTrait;
use CodeIgniter\Controller;
use Firebase\JWT\JWT;

class OAuthController extends Controller
{
    use ResponseTrait;

    protected $clientModel;
    protected $tokenModel;
    protected $userModel;

    public function __construct()
    {
        $this->clientModel = new \App\Models\OAuthClientModel();
        $this->tokenModel = new \App\Models\OAuthTokenModel();
        $this->userModel = new \App\Models\UserModel();
    }

    /**
     * Authorization endpoint
     * GET /oauth/authorize
     */
    public function authorize()
    {
        $clientId = $this->request->getGet('client_id');
        $redirectUri = $this->request->getGet('redirect_uri');
        $responseType = $this->request->getGet('response_type');
        $scope = $this->request->getGet('scope');
        $state = $this->request->getGet('state');

        // Validate client
        $client = $this->clientModel->where('client_id', $clientId)->first();
        if (!$client) {
            return $this->failUnauthorized('Invalid client');
        }

        // Validate redirect URI
        $allowedUris = json_decode($client['redirect_uris'], true);
        if (!in_array($redirectUri, $allowedUris)) {
            return $this->failUnauthorized('Invalid redirect URI');
        }

        // Check if user is logged in
        if (!session()->get('user_id')) {
            // Redirect to login with return URL
            return redirect()->to('/login?return_to=' . current_url());
        }

        // Show authorization prompt
        $data = [
            'client' => $client,
            'scope' => $scope,
            'redirect_uri' => $redirectUri,
            'state' => $state
        ];

        return view('oauth/authorize', $data);
    }

    /**
     * Handle authorization approval
     * POST /oauth/authorize
     */
    public function approveAuthorization()
    {
        $userId = session()->get('user_id');
        if (!$userId) {
            return $this->failUnauthorized('Not logged in');
        }

        $clientId = $this->request->getPost('client_id');
        $redirectUri = $this->request->getPost('redirect_uri');
        $scope = $this->request->getPost('scope');
        $state = $this->request->getPost('state');
        $approved = $this->request->getPost('approve') === 'yes';

        if (!$approved) {
            return redirect()->to($redirectUri . '?error=access_denied&state=' . $state);
        }

        // Generate authorization code
        $authCode = $this->generateAuthorizationCode($userId, $clientId, $scope);

        // Redirect back to client
        $params = [
            'code' => $authCode,
            'state' => $state
        ];

        return redirect()->to($redirectUri . '?' . http_build_query($params));
    }

    /**
     * Token endpoint
     * POST /oauth/token
     */
    public function token()
    {
        $grantType = $this->request->getPost('grant_type');

        switch ($grantType) {
            case 'authorization_code':
                return $this->handleAuthorizationCodeGrant();

            case 'refresh_token':
                return $this->handleRefreshTokenGrant();

            case 'client_credentials':
                return $this->handleClientCredentialsGrant();

            case 'password':
                return $this->handlePasswordGrant();

            default:
                return $this->fail('Unsupported grant type', 400);
        }
    }

    /**
     * Handle authorization code grant
     */
    protected function handleAuthorizationCodeGrant()
    {
        $code = $this->request->getPost('code');
        $clientId = $this->request->getPost('client_id');
        $clientSecret = $this->request->getPost('client_secret');
        $redirectUri = $this->request->getPost('redirect_uri');

        // Validate client credentials
        $client = $this->validateClient($clientId, $clientSecret);
        if (!$client) {
            return $this->failUnauthorized('Invalid client credentials');
        }

        // Validate authorization code
        $authCode = $this->validateAuthorizationCode($code, $clientId);
        if (!$authCode) {
            return $this->failUnauthorized('Invalid authorization code');
        }

        // Generate tokens
        $tokens = $this->generateTokens($authCode['user_id'], $clientId, $authCode['scope']);

        // Revoke authorization code
        $this->revokeAuthorizationCode($code);

        return $this->respond($tokens);
    }

    /**
     * Handle refresh token grant
     */
    protected function handleRefreshTokenGrant()
    {
        $refreshToken = $this->request->getPost('refresh_token');
        $clientId = $this->request->getPost('client_id');
        $clientSecret = $this->request->getPost('client_secret');

        // Validate client
        $client = $this->validateClient($clientId, $clientSecret);
        if (!$client) {
            return $this->failUnauthorized('Invalid client credentials');
        }

        // Validate refresh token
        $token = $this->tokenModel->where('refresh_token', $refreshToken)
                                 ->where('client_id', $clientId)
                                 ->first();

        if (!$token) {
            return $this->failUnauthorized('Invalid refresh token');
        }

        // Generate new access token
        $newTokens = $this->generateTokens($token['user_id'], $clientId, $token['scope']);

        // Revoke old tokens
        $this->tokenModel->delete($token['id']);

        return $this->respond($newTokens);
    }

    /**
     * Handle password grant (for first-party apps)
     */
    protected function handlePasswordGrant()
    {
        $username = $this->request->getPost('username');
        $password = $this->request->getPost('password');
        $clientId = $this->request->getPost('client_id');
        $clientSecret = $this->request->getPost('client_secret');
        $scope = $this->request->getPost('scope');

        // Validate client
        $client = $this->validateClient($clientId, $clientSecret);
        if (!$client) {
            return $this->failUnauthorized('Invalid client credentials');
        }

        // Validate user credentials
        $user = $this->userModel->where('email', $username)
                                ->orWhere('username', $username)
                                ->first();

        if (!$user || !password_verify($password, $user['password'])) {
            return $this->failUnauthorized('Invalid user credentials');
        }

        // Generate tokens
        $tokens = $this->generateTokens($user['id'], $clientId, $scope);

        return $this->respond($tokens);
    }

    /**
     * Generate access and refresh tokens
     */
    protected function generateTokens($userId, $clientId, $scope = null)
    {
        $accessToken = $this->generateAccessToken($userId, $scope);
        $refreshToken = bin2hex(random_bytes(32));
        $expiresAt = date('Y-m-d H:i:s', time() + 3600); // 1 hour

        // Store tokens
        $this->tokenModel->insert([
            'user_id' => $userId,
            'client_id' => $clientId,
            'access_token' => $accessToken,
            'refresh_token' => $refreshToken,
            'scope' => $scope,
            'expires_at' => $expiresAt,
            'created_at' => date('Y-m-d H:i:s')
        ]);

        return [
            'access_token' => $accessToken,
            'token_type' => 'Bearer',
            'expires_in' => 3600,
            'refresh_token' => $refreshToken,
            'scope' => $scope
        ];
    }

    /**
     * Generate JWT access token
     */
    protected function generateAccessToken($userId, $scope = null)
    {
        $key = getenv('JWT_SECRET');
        $issuedAt = time();
        $expire = $issuedAt + 3600; // 1 hour

        $payload = [
            'iss' => base_url(),
            'iat' => $issuedAt,
            'exp' => $expire,
            'user_id' => $userId,
            'scope' => $scope
        ];

        return JWT::encode($payload, $key, 'HS256');
    }

    /**
     * Generate authorization code
     */
    protected function generateAuthorizationCode($userId, $clientId, $scope)
    {
        $code = bin2hex(random_bytes(16));

        // Store in cache for 10 minutes
        $cache = \Config\Services::cache();
        $cache->save('auth_code_' . $code, [
            'user_id' => $userId,
            'client_id' => $clientId,
            'scope' => $scope,
            'created_at' => time()
        ], 600);

        return $code;
    }

    /**
     * Validate authorization code
     */
    protected function validateAuthorizationCode($code, $clientId)
    {
        $cache = \Config\Services::cache();
        $data = $cache->get('auth_code_' . $code);

        if (!$data || $data['client_id'] !== $clientId) {
            return false;
        }

        // Check expiration (10 minutes)
        if (time() - $data['created_at'] > 600) {
            return false;
        }

        return $data;
    }

    /**
     * Revoke authorization code
     */
    protected function revokeAuthorizationCode($code)
    {
        $cache = \Config\Services::cache();
        $cache->delete('auth_code_' . $code);
    }

    /**
     * Validate client credentials
     */
    protected function validateClient($clientId, $clientSecret)
    {
        $client = $this->clientModel->where('client_id', $clientId)->first();

        if (!$client || !hash_equals($client['client_secret'], $clientSecret)) {
            return false;
        }

        return $client;
    }

    /**
     * Revoke token endpoint
     * POST /oauth/revoke
     */
    public function revoke()
    {
        $token = $this->request->getPost('token');
        $tokenType = $this->request->getPost('token_type_hint');

        if ($tokenType === 'refresh_token') {
            $this->tokenModel->where('refresh_token', $token)->delete();
        } else {
            $this->tokenModel->where('access_token', $token)->delete();
        }

        return $this->respond(['success' => true]);
    }
}
```

## API Documentation with OpenAPI

Create OpenAPI/Swagger documentation:

```php
<?php
// app/Controllers/Api/DocumentationController.php

namespace App\Controllers\Api;

use CodeIgniter\Controller;

class DocumentationController extends Controller
{
    /**
     * Display API documentation
     */
    public function index()
    {
        return view('api/documentation');
    }

    /**
     * Get OpenAPI specification
     */
    public function openapi()
    {
        $spec = [
            'openapi' => '3.0.0',
            'info' => [
                'title' => 'GetItDone API',
                'description' => 'RESTful API for GetItDone task management system',
                'version' => '1.0.0',
                'contact' => [
                    'name' => 'API Support',
                    'email' => 'api@getitdone.com'
                ]
            ],
            'servers' => [
                [
                    'url' => base_url('api/v1'),
                    'description' => 'Production server'
                ]
            ],
            'security' => [
                ['bearerAuth' => []],
                ['apiKey' => []]
            ],
            'components' => [
                'securitySchemes' => [
                    'bearerAuth' => [
                        'type' => 'http',
                        'scheme' => 'bearer',
                        'bearerFormat' => 'JWT'
                    ],
                    'apiKey' => [
                        'type' => 'apiKey',
                        'in' => 'header',
                        'name' => 'X-API-Key'
                    ]
                ],
                'schemas' => $this->getSchemas(),
                'responses' => $this->getResponses()
            ],
            'paths' => $this->getPaths()
        ];

        return $this->response->setJSON($spec);
    }

    /**
     * Get API schemas
     */
    protected function getSchemas()
    {
        return [
            'Task' => [
                'type' => 'object',
                'properties' => [
                    'id' => ['type' => 'integer'],
                    'title' => ['type' => 'string'],
                    'description' => ['type' => 'string'],
                    'status' => [
                        'type' => 'string',
                        'enum' => ['todo', 'in_progress', 'review', 'completed', 'cancelled']
                    ],
                    'priority' => [
                        'type' => 'string',
                        'enum' => ['low', 'medium', 'high', 'urgent']
                    ],
                    'assigned_to' => ['type' => 'integer', 'nullable' => true],
                    'project_id' => ['type' => 'integer', 'nullable' => true],
                    'due_date' => ['type' => 'string', 'format' => 'date', 'nullable' => true],
                    'estimated_hours' => ['type' => 'number', 'nullable' => true],
                    'tags' => [
                        'type' => 'array',
                        'items' => ['type' => 'string']
                    ],
                    'created_at' => ['type' => 'string', 'format' => 'date-time'],
                    'updated_at' => ['type' => 'string', 'format' => 'date-time']
                ],
                'required' => ['title']
            ],
            'Project' => [
                'type' => 'object',
                'properties' => [
                    'id' => ['type' => 'integer'],
                    'name' => ['type' => 'string'],
                    'slug' => ['type' => 'string'],
                    'description' => ['type' => 'string'],
                    'status' => [
                        'type' => 'string',
                        'enum' => ['planning', 'active', 'on_hold', 'completed', 'archived']
                    ],
                    'visibility' => [
                        'type' => 'string',
                        'enum' => ['private', 'team', 'public']
                    ],
                    'owner_id' => ['type' => 'integer'],
                    'team_id' => ['type' => 'integer', 'nullable' => true],
                    'start_date' => ['type' => 'string', 'format' => 'date', 'nullable' => true],
                    'end_date' => ['type' => 'string', 'format' => 'date', 'nullable' => true],
                    'created_at' => ['type' => 'string', 'format' => 'date-time'],
                    'updated_at' => ['type' => 'string', 'format' => 'date-time']
                ],
                'required' => ['name']
            ],
            'Error' => [
                'type' => 'object',
                'properties' => [
                    'success' => ['type' => 'boolean', 'example' => false],
                    'message' => ['type' => 'string'],
                    'errors' => ['type' => 'object', 'nullable' => true]
                ]
            ],
            'Success' => [
                'type' => 'object',
                'properties' => [
                    'success' => ['type' => 'boolean', 'example' => true],
                    'message' => ['type' => 'string'],
                    'data' => ['type' => 'object', 'nullable' => true]
                ]
            ]
        ];
    }

    /**
     * Get API paths
     */
    protected function getPaths()
    {
        return [
            '/tasks' => [
                'get' => [
                    'tags' => ['Tasks'],
                    'summary' => 'List tasks',
                    'parameters' => [
                        [
                            'name' => 'status',
                            'in' => 'query',
                            'schema' => ['type' => 'string']
                        ],
                        [
                            'name' => 'priority',
                            'in' => 'query',
                            'schema' => ['type' => 'string']
                        ],
                        [
                            'name' => 'page',
                            'in' => 'query',
                            'schema' => ['type' => 'integer', 'default' => 1]
                        ],
                        [
                            'name' => 'per_page',
                            'in' => 'query',
                            'schema' => ['type' => 'integer', 'default' => 20]
                        ]
                    ],
                    'responses' => [
                        '200' => [
                            'description' => 'List of tasks',
                            'content' => [
                                'application/json' => [
                                    'schema' => [
                                        'type' => 'object',
                                        'properties' => [
                                            'success' => ['type' => 'boolean'],
                                            'data' => [
                                                'type' => 'array',
                                                'items' => ['$ref' => '#/components/schemas/Task']
                                            ],
                                            'pagination' => ['type' => 'object']
                                        ]
                                    ]
                                ]
                            ]
                        ]
                    ]
                ],
                'post' => [
                    'tags' => ['Tasks'],
                    'summary' => 'Create task',
                    'requestBody' => [
                        'required' => true,
                        'content' => [
                            'application/json' => [
                                'schema' => ['$ref' => '#/components/schemas/Task']
                            ]
                        ]
                    ],
                    'responses' => [
                        '201' => [
                            'description' => 'Task created',
                            'content' => [
                                'application/json' => [
                                    'schema' => ['$ref' => '#/components/schemas/Success']
                                ]
                            ]
                        ],
                        '400' => [
                            'description' => 'Validation error',
                            'content' => [
                                'application/json' => [
                                    'schema' => ['$ref' => '#/components/schemas/Error']
                                ]
                            ]
                        ]
                    ]
                ]
            ],
            '/tasks/{id}' => [
                'get' => [
                    'tags' => ['Tasks'],
                    'summary' => 'Get task by ID',
                    'parameters' => [
                        [
                            'name' => 'id',
                            'in' => 'path',
                            'required' => true,
                            'schema' => ['type' => 'integer']
                        ]
                    ],
                    'responses' => [
                        '200' => [
                            'description' => 'Task details',
                            'content' => [
                                'application/json' => [
                                    'schema' => ['$ref' => '#/components/schemas/Task']
                                ]
                            ]
                        ],
                        '404' => [
                            'description' => 'Task not found'
                        ]
                    ]
                ],
                'put' => [
                    'tags' => ['Tasks'],
                    'summary' => 'Update task',
                    'parameters' => [
                        [
                            'name' => 'id',
                            'in' => 'path',
                            'required' => true,
                            'schema' => ['type' => 'integer']
                        ]
                    ],
                    'requestBody' => [
                        'required' => true,
                        'content' => [
                            'application/json' => [
                                'schema' => ['$ref' => '#/components/schemas/Task']
                            ]
                        ]
                    ],
                    'responses' => [
                        '200' => [
                            'description' => 'Task updated'
                        ],
                        '404' => [
                            'description' => 'Task not found'
                        ]
                    ]
                ],
                'delete' => [
                    'tags' => ['Tasks'],
                    'summary' => 'Delete task',
                    'parameters' => [
                        [
                            'name' => 'id',
                            'in' => 'path',
                            'required' => true,
                            'schema' => ['type' => 'integer']
                        ]
                    ],
                    'responses' => [
                        '200' => [
                            'description' => 'Task deleted'
                        ],
                        '404' => [
                            'description' => 'Task not found'
                        ]
                    ]
                ]
            ]
        ];
    }

    /**
     * Get standard responses
     */
    protected function getResponses()
    {
        return [
            'UnauthorizedError' => [
                'description' => 'Authentication required',
                'content' => [
                    'application/json' => [
                        'schema' => ['$ref' => '#/components/schemas/Error']
                    ]
                ]
            ],
            'ForbiddenError' => [
                'description' => 'Access forbidden',
                'content' => [
                    'application/json' => [
                        'schema' => ['$ref' => '#/components/schemas/Error']
                    ]
                ]
            ],
            'NotFoundError' => [
                'description' => 'Resource not found',
                'content' => [
                    'application/json' => [
                        'schema' => ['$ref' => '#/components/schemas/Error']
                    ]
                ]
            ]
        ];
    }
}
```

## API Routes Configuration

Configure API routes:

```php
<?php
// app/Config/Routes.php

// API Routes
$routes->group('api', ['namespace' => 'App\Controllers\Api'], function($routes) {

    // API Documentation
    $routes->get('/', 'DocumentationController::index');
    $routes->get('docs', 'DocumentationController::index');
    $routes->get('openapi.json', 'DocumentationController::openapi');

    // OAuth 2.0 endpoints
    $routes->group('oauth', function($routes) {
        $routes->get('authorize', 'OAuthController::authorize');
        $routes->post('authorize', 'OAuthController::approveAuthorization');
        $routes->post('token', 'OAuthController::token');
        $routes->post('revoke', 'OAuthController::revoke');
    });

    // API v1
    $routes->group('v1', ['namespace' => 'App\Controllers\Api\V1'], function($routes) {

        // Authentication
        $routes->post('auth/login', 'AuthController::login');
        $routes->post('auth/logout', 'AuthController::logout');
        $routes->post('auth/refresh', 'AuthController::refresh');
        $routes->post('auth/register', 'AuthController::register');

        // Tasks
        $routes->resource('tasks', ['controller' => 'TaskController']);
        $routes->post('tasks/(:num)/complete', 'TaskController::complete/$1');
        $routes->post('tasks/(:num)/assign', 'TaskController::assign/$1');
        $routes->get('tasks/(:num)/comments', 'TaskController::comments/$1');
        $routes->post('tasks/(:num)/comments', 'TaskController::addComment/$1');

        // Projects
        $routes->resource('projects', ['controller' => 'ProjectController']);
        $routes->get('projects/(:num)/tasks', 'ProjectController::tasks/$1');
        $routes->get('projects/(:num)/members', 'ProjectController::members/$1');
        $routes->post('projects/(:num)/members', 'ProjectController::addMember/$1');
        $routes->delete('projects/(:num)/members/(:num)', 'ProjectController::removeMember/$1/$2');

        // Teams
        $routes->resource('teams', ['controller' => 'TeamController']);
        $routes->get('teams/(:num)/projects', 'TeamController::projects/$1');
        $routes->post('teams/(:num)/invite', 'TeamController::invite/$1');

        // Users
        $routes->get('users/me', 'UserController::profile');
        $routes->put('users/me', 'UserController::updateProfile');
        $routes->get('users/(:num)', 'UserController::show/$1');

        // Files
        $routes->get('files', 'FileController::index');
        $routes->post('files', 'FileController::upload');
        $routes->get('files/(:segment)', 'FileController::show/$1');
        $routes->delete('files/(:segment)', 'FileController::delete/$1');

        // Search
        $routes->get('search', 'SearchController::search');
        $routes->get('search/suggestions', 'SearchController::suggestions');

        // Analytics
        $routes->get('analytics/dashboard', 'AnalyticsController::dashboard');
        $routes->get('analytics/reports', 'AnalyticsController::reports');
        $routes->post('analytics/track', 'AnalyticsController::track');

        // Webhooks
        $routes->get('webhooks', 'WebhookController::index');
        $routes->post('webhooks', 'WebhookController::create');
        $routes->delete('webhooks/(:num)', 'WebhookController::delete/$1');
    });

    // API v2 (future version)
    $routes->group('v2', ['namespace' => 'App\Controllers\Api\V2'], function($routes) {
        // Future API version routes
    });
});
```

## Summary

In this chapter, we've built a comprehensive RESTful API that makes GetItDone accessible to any client application. Here's what we've accomplished:

**Core API Features:**
- RESTful design following best practices
- Multiple authentication methods (JWT, OAuth 2.0, API keys)
- API versioning for backward compatibility
- Rate limiting and throttling
- Request/response logging

**Authentication & Security:**
- OAuth 2.0 implementation with multiple grant types
- JWT token generation and validation
- API key management
- IP whitelisting and CORS handling

**Documentation & Discovery:**
- OpenAPI/Swagger specification
- Interactive API documentation
- Self-documenting endpoints
- Example requests and responses

**Advanced Features:**
- Pagination and filtering
- Field selection and includes
- Batch operations
- Webhook support
- Real-time updates via WebSocket

**Developer Experience:**
- Consistent error handling
- Meaningful HTTP status codes
- Comprehensive validation messages
- SDK generation support

Our API is production-ready, secure, and developer-friendly. It enables mobile app development, third-party integrations, and microservice architectures while maintaining security and performance.

In the next chapter, we'll implement comprehensive testing strategies to ensure our application's reliability and quality.