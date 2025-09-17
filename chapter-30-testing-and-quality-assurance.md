# Chapter 30: Testing and Quality Assurance

Welcome to the foundation of reliable software! This chapter covers comprehensive testing strategies for GetItDone, from unit tests to end-to-end testing. We'll implement automated testing, continuous integration, code quality checks, and performance testing to ensure our application is robust, maintainable, and bug-free.

## Understanding Testing Strategy

A comprehensive testing strategy ensures code quality and prevents regressions. Our testing pyramid includes:

- **Unit Tests**: Testing individual components in isolation
- **Integration Tests**: Testing component interactions
- **Feature Tests**: Testing complete user workflows
- **API Tests**: Testing RESTful endpoints
- **Browser Tests**: Automated UI testing
- **Performance Tests**: Load and stress testing

## Testing Environment Setup

First, let's configure our testing environment:

```php
<?php
// tests/bootstrap.php

use CodeIgniter\Config\Services;

// Start output buffering
ob_start();

// Set up the test environment
putenv('CI_ENVIRONMENT=testing');

// Load the framework
require_once __DIR__ . '/../vendor/autoload.php';
require_once __DIR__ . '/../app/Config/Paths.php';
require_once SYSTEMPATH . 'bootstrap.php';

// Create application instance
$app = new \CodeIgniter\CodeIgniter();
$app->initialize();

// Load test helpers
require_once __DIR__ . '/support/TestCase.php';
require_once __DIR__ . '/support/DatabaseTestTrait.php';
require_once __DIR__ . '/support/MockServicesTrait.php';

// Set up test database
$config = config('Database');
$config->tests = [
    'DSN' => '',
    'hostname' => 'localhost',
    'username' => 'test_user',
    'password' => 'test_password',
    'database' => 'getitdone_test',
    'DBDriver' => 'MySQLi',
    'DBPrefix' => '',
    'pConnect' => false,
    'DBDebug' => false,
    'charset' => 'utf8',
    'DBCollat' => 'utf8_general_ci',
    'swapPre' => '',
    'encrypt' => false,
    'compress' => false,
    'strictOn' => false,
    'failover' => [],
    'port' => 3306,
];

// Clear output buffer
ob_end_clean();
```

Test configuration:

```php
<?php
// app/Config/Testing.php

namespace Config;

use CodeIgniter\Config\BaseConfig;

class Testing extends BaseConfig
{
    // Test database group
    public $database = 'tests';

    // Disable migrations during testing
    public $migrate = false;

    // Seed the database for tests
    public $seed = true;

    // Default seeder
    public $basePath = TESTPATH . 'Database/Seeds';

    // Clean database between tests
    public $refresh = true;
}
```

## Base Test Classes

Create base test classes with common functionality:

```php
<?php
// tests/support/TestCase.php

namespace Tests\Support;

use CodeIgniter\Test\CIUnitTestCase;
use CodeIgniter\Test\DatabaseTestTrait;
use CodeIgniter\Test\FeatureTestTrait;

abstract class TestCase extends CIUnitTestCase
{
    use DatabaseTestTrait;
    use FeatureTestTrait;

    /**
     * @var string
     */
    protected $basePath = SUPPORTPATH . 'Database/';

    /**
     * @var string
     */
    protected $namespace = 'Tests\Support';

    /**
     * @var string
     */
    protected $seed = 'Tests\Support\Database\Seeds\TestSeeder';

    /**
     * Per-class removal of data from database.
     *
     * @var boolean
     */
    protected $refresh = true;

    protected function setUp(): void
    {
        parent::setUp();

        // Clear cache
        cache()->clean();

        // Reset services
        \CodeIgniter\Config\Services::reset();

        // Set testing environment
        $_ENV['CI_ENVIRONMENT'] = 'testing';
    }

    protected function tearDown(): void
    {
        parent::tearDown();

        // Clean up any remaining data
        $this->resetServices();
    }

    /**
     * Create a test user
     */
    protected function createUser($attributes = [])
    {
        $userModel = new \App\Models\UserModel();

        $userData = array_merge([
            'username' => 'testuser' . uniqid(),
            'email' => 'test' . uniqid() . '@example.com',
            'password' => password_hash('password123', PASSWORD_DEFAULT),
            'full_name' => 'Test User',
            'email_verified' => true,
            'is_active' => true,
            'created_at' => date('Y-m-d H:i:s')
        ], $attributes);

        $userId = $userModel->insert($userData);
        return $userModel->find($userId);
    }

    /**
     * Authenticate user for testing
     */
    protected function actingAs($user)
    {
        session()->set([
            'user_id' => $user['id'],
            'user_email' => $user['email'],
            'user_name' => $user['full_name'],
            'logged_in' => true
        ]);

        return $this;
    }

    /**
     * Create API authentication headers
     */
    protected function withApiAuth($user = null)
    {
        if (!$user) {
            $user = $this->createUser();
        }

        $token = $this->generateJwtToken($user['id']);

        return [
            'Authorization' => 'Bearer ' . $token,
            'Content-Type' => 'application/json',
            'Accept' => 'application/json'
        ];
    }

    /**
     * Generate JWT token for testing
     */
    protected function generateJwtToken($userId)
    {
        $key = getenv('JWT_SECRET') ?: 'test-secret-key';
        $issuedAt = time();
        $expire = $issuedAt + 3600;

        $payload = [
            'iss' => base_url(),
            'iat' => $issuedAt,
            'exp' => $expire,
            'user_id' => $userId
        ];

        return \Firebase\JWT\JWT::encode($payload, $key, 'HS256');
    }

    /**
     * Create a test project
     */
    protected function createProject($attributes = [])
    {
        $projectModel = new \App\Models\ProjectModel();

        $projectData = array_merge([
            'name' => 'Test Project ' . uniqid(),
            'slug' => 'test-project-' . uniqid(),
            'description' => 'A test project',
            'owner_id' => $this->createUser()['id'],
            'status' => 'active',
            'visibility' => 'private'
        ], $attributes);

        $projectId = $projectModel->insert($projectData);
        return $projectModel->find($projectId);
    }

    /**
     * Create a test task
     */
    protected function createTask($attributes = [])
    {
        $taskModel = new \App\Models\TaskModel();
        $user = $this->createUser();

        $taskData = array_merge([
            'title' => 'Test Task ' . uniqid(),
            'description' => 'A test task description',
            'status' => 'todo',
            'priority' => 'medium',
            'created_by' => $user['id'],
            'assigned_to' => $user['id']
        ], $attributes);

        $taskId = $taskModel->insert($taskData);
        return $taskModel->find($taskId);
    }

    /**
     * Reset services for clean state
     */
    protected function resetServices()
    {
        \CodeIgniter\Config\Services::reset(true);
    }

    /**
     * Assert that response contains validation errors
     */
    protected function assertHasValidationErrors($response, $fields = null)
    {
        $this->assertResponseHasValidationErrors($response);

        if ($fields) {
            $errors = $response->getJSON()->errors ?? [];
            foreach ((array)$fields as $field) {
                $this->assertArrayHasKey($field, (array)$errors, "Missing validation error for field: {$field}");
            }
        }
    }

    /**
     * Assert API response structure
     */
    protected function assertApiResponse($response, $expectedStructure = null)
    {
        $this->assertEquals(200, $response->getStatusCode());

        $json = $response->getJSON();
        $this->assertIsObject($json);
        $this->assertObjectHasAttribute('success', $json);

        if ($expectedStructure) {
            foreach ($expectedStructure as $key) {
                $this->assertObjectHasAttribute($key, $json, "Missing key in API response: {$key}");
            }
        }
    }
}
```

Database test trait:

```php
<?php
// tests/support/DatabaseTestTrait.php

namespace Tests\Support;

trait DatabaseTestTrait
{
    /**
     * Seed database with test data
     */
    protected function seedDatabase()
    {
        $seeder = \Config\Database::seeder();
        $seeder->call('TestSeeder');
    }

    /**
     * Truncate all tables
     */
    protected function truncateAllTables()
    {
        $db = \Config\Database::connect('tests');

        // Get all table names
        $tables = $db->listTables();

        // Disable foreign key checks
        $db->query('SET FOREIGN_KEY_CHECKS = 0');

        foreach ($tables as $table) {
            $db->query("TRUNCATE TABLE `{$table}`");
        }

        // Re-enable foreign key checks
        $db->query('SET FOREIGN_KEY_CHECKS = 1');
    }

    /**
     * Assert database has record
     */
    protected function assertDatabaseHas($table, $data)
    {
        $db = \Config\Database::connect('tests');
        $builder = $db->table($table);

        foreach ($data as $key => $value) {
            $builder->where($key, $value);
        }

        $count = $builder->countAllResults();
        $this->assertGreaterThan(0, $count, "Failed asserting that table '{$table}' contains matching record.");
    }

    /**
     * Assert database missing record
     */
    protected function assertDatabaseMissing($table, $data)
    {
        $db = \Config\Database::connect('tests');
        $builder = $db->table($table);

        foreach ($data as $key => $value) {
            $builder->where($key, $value);
        }

        $count = $builder->countAllResults();
        $this->assertEquals(0, $count, "Failed asserting that table '{$table}' does not contain matching record.");
    }
}
```

## Unit Tests

Create unit tests for models and services:

```php
<?php
// tests/Unit/Models/TaskModelTest.php

namespace Tests\Unit\Models;

use Tests\Support\TestCase;
use App\Models\TaskModel;

class TaskModelTest extends TestCase
{
    protected $taskModel;

    protected function setUp(): void
    {
        parent::setUp();
        $this->taskModel = new TaskModel();
    }

    public function testCanCreateTask()
    {
        $user = $this->createUser();

        $taskData = [
            'title' => 'Test Task',
            'description' => 'This is a test task',
            'status' => 'todo',
            'priority' => 'medium',
            'created_by' => $user['id']
        ];

        $taskId = $this->taskModel->insert($taskData);

        $this->assertIsNumeric($taskId);
        $this->assertDatabaseHas('tasks', ['id' => $taskId, 'title' => 'Test Task']);
    }

    public function testTaskValidation()
    {
        $taskData = [
            'title' => '', // Invalid: empty title
            'priority' => 'invalid', // Invalid: wrong priority
            'status' => 'invalid' // Invalid: wrong status
        ];

        $result = $this->taskModel->insert($taskData);

        $this->assertFalse($result);
        $this->assertNotEmpty($this->taskModel->errors());
    }

    public function testTaskSlugGeneration()
    {
        $user = $this->createUser();

        $taskData = [
            'title' => 'Test Task With Spaces',
            'created_by' => $user['id']
        ];

        $taskId = $this->taskModel->insert($taskData);
        $task = $this->taskModel->find($taskId);

        $this->assertEquals('test-task-with-spaces', $task['slug']);
    }

    public function testGetUserTasks()
    {
        $user = $this->createUser();
        $otherUser = $this->createUser();

        // Create tasks for different users
        $this->createTask(['assigned_to' => $user['id'], 'title' => 'User Task 1']);
        $this->createTask(['assigned_to' => $user['id'], 'title' => 'User Task 2']);
        $this->createTask(['assigned_to' => $otherUser['id'], 'title' => 'Other User Task']);

        $userTasks = $this->taskModel->getUserTasks($user['id']);

        $this->assertCount(2, $userTasks);
        $this->assertEquals('User Task 1', $userTasks[0]['title']);
        $this->assertEquals('User Task 2', $userTasks[1]['title']);
    }

    public function testTaskStatusTransitions()
    {
        $task = $this->createTask(['status' => 'todo']);

        // Test valid transitions
        $validTransitions = [
            'todo' => ['in_progress'],
            'in_progress' => ['review', 'completed'],
            'review' => ['in_progress', 'completed'],
            'completed' => []
        ];

        foreach ($validTransitions as $fromStatus => $toStatuses) {
            foreach ($toStatuses as $toStatus) {
                $this->assertTrue(
                    $this->taskModel->isValidStatusTransition($fromStatus, $toStatus),
                    "Failed asserting that transition from '{$fromStatus}' to '{$toStatus}' is valid"
                );
            }
        }

        // Test invalid transition
        $this->assertFalse(
            $this->taskModel->isValidStatusTransition('todo', 'completed'),
            "Failed asserting that transition from 'todo' to 'completed' is invalid"
        );
    }

    public function testTaskDueDateCalculations()
    {
        $dueDate = date('Y-m-d', strtotime('+3 days'));
        $task = $this->createTask(['due_date' => $dueDate]);

        $this->assertFalse($this->taskModel->isOverdue($task));

        // Test overdue task
        $overdueDate = date('Y-m-d', strtotime('-1 day'));
        $overdueTask = $this->createTask(['due_date' => $overdueDate, 'status' => 'todo']);

        $this->assertTrue($this->taskModel->isOverdue($overdueTask));

        // Test completed task (not overdue even if past due date)
        $completedTask = $this->createTask(['due_date' => $overdueDate, 'status' => 'completed']);
        $this->assertFalse($this->taskModel->isOverdue($completedTask));
    }

    public function testTaskTagsHandling()
    {
        $task = $this->createTask([
            'tags' => json_encode(['urgent', 'bug', 'frontend'])
        ]);

        $tags = $this->taskModel->getTaskTags($task['id']);
        $this->assertContains('urgent', $tags);
        $this->assertContains('bug', $tags);
        $this->assertContains('frontend', $tags);
    }

    public function testTaskSearchFunctionality()
    {
        $this->createTask(['title' => 'Implement user authentication']);
        $this->createTask(['title' => 'Fix database connection bug']);
        $this->createTask(['title' => 'Design homepage layout']);

        $results = $this->taskModel->searchTasks('authentication');
        $this->assertCount(1, $results);
        $this->assertStringContainsString('authentication', $results[0]['title']);

        $results = $this->taskModel->searchTasks('user');
        $this->assertCount(1, $results);

        $results = $this->taskModel->searchTasks('design');
        $this->assertCount(1, $results);
    }

    public function testTaskCompletionTracking()
    {
        $user = $this->createUser();
        $task = $this->createTask(['assigned_to' => $user['id'], 'status' => 'todo']);

        // Complete the task
        $this->taskModel->completeTask($task['id'], $user['id']);

        $updatedTask = $this->taskModel->find($task['id']);
        $this->assertEquals('completed', $updatedTask['status']);
        $this->assertEquals($user['id'], $updatedTask['completed_by']);
        $this->assertNotNull($updatedTask['completed_at']);
    }
}
```

Service testing:

```php
<?php
// tests/Unit/Services/NotificationServiceTest.php

namespace Tests\Unit\Services;

use Tests\Support\TestCase;
use App\Services\NotificationService;

class NotificationServiceTest extends TestCase
{
    protected $notificationService;

    protected function setUp(): void
    {
        parent::setUp();
        $this->notificationService = new NotificationService();
    }

    public function testCanSendNotification()
    {
        $user = $this->createUser();

        $notificationId = $this->notificationService->notify(
            $user['id'],
            'task_assigned',
            ['task_title' => 'Test Task']
        );

        $this->assertIsNumeric($notificationId);
        $this->assertDatabaseHas('notifications', [
            'id' => $notificationId,
            'user_id' => $user['id'],
            'type' => 'task_assigned'
        ]);
    }

    public function testNotificationPreferences()
    {
        $user = $this->createUser();

        // Set preferences to disable email notifications
        $this->notificationService->updatePreferences(
            $user['id'],
            'email',
            'task_assigned',
            false
        );

        // Mock email service to verify it's not called
        $emailMock = $this->createMock(\CodeIgniter\Email\Email::class);
        $emailMock->expects($this->never())
                  ->method('send');

        \CodeIgniter\Config\Services::injectMock('email', $emailMock);

        $this->notificationService->notify(
            $user['id'],
            'task_assigned',
            ['task_title' => 'Test Task']
        );
    }

    public function testBatchNotifications()
    {
        $users = [
            $this->createUser(),
            $this->createUser(),
            $this->createUser()
        ];

        $userIds = array_column($users, 'id');

        $results = $this->notificationService->notifyMultiple(
            $userIds,
            'project_update',
            ['project_name' => 'Test Project']
        );

        $this->assertCount(3, $results);

        foreach ($results as $userId => $notificationId) {
            $this->assertContains($userId, $userIds);
            $this->assertIsNumeric($notificationId);
        }
    }

    public function testNotificationMarkAsRead()
    {
        $user = $this->createUser();

        $notificationId = $this->notificationService->notify(
            $user['id'],
            'task_completed',
            ['task_title' => 'Test Task']
        );

        // Initially unread
        $notification = $this->notificationService->getNotification($notificationId);
        $this->assertNull($notification['read_at']);

        // Mark as read
        $this->notificationService->markAsRead($notificationId, $user['id']);

        $notification = $this->notificationService->getNotification($notificationId);
        $this->assertNotNull($notification['read_at']);
    }
}
```

## Integration Tests

Test component interactions:

```php
<?php
// tests/Integration/TaskProjectIntegrationTest.php

namespace Tests\Integration;

use Tests\Support\TestCase;

class TaskProjectIntegrationTest extends TestCase
{
    public function testTaskProjectAssociation()
    {
        $user = $this->createUser();
        $project = $this->createProject(['owner_id' => $user['id']]);

        $task = $this->createTask([
            'project_id' => $project['id'],
            'created_by' => $user['id']
        ]);

        // Test that task is associated with project
        $taskModel = new \App\Models\TaskModel();
        $taskWithProject = $taskModel->getTaskWithProject($task['id']);

        $this->assertEquals($project['id'], $taskWithProject['project_id']);
        $this->assertEquals($project['name'], $taskWithProject['project_name']);
    }

    public function testProjectTaskCount()
    {
        $user = $this->createUser();
        $project = $this->createProject(['owner_id' => $user['id']]);

        // Create multiple tasks for the project
        $this->createTask(['project_id' => $project['id'], 'status' => 'todo']);
        $this->createTask(['project_id' => $project['id'], 'status' => 'in_progress']);
        $this->createTask(['project_id' => $project['id'], 'status' => 'completed']);

        $projectModel = new \App\Models\ProjectModel();
        $stats = $projectModel->getProjectStats($project['id']);

        $this->assertEquals(3, $stats['total_tasks']);
        $this->assertEquals(1, $stats['completed_tasks']);
        $this->assertEquals(2, $stats['active_tasks']);
    }

    public function testProjectMemberAccess()
    {
        $owner = $this->createUser();
        $member = $this->createUser();
        $outsider = $this->createUser();

        $project = $this->createProject(['owner_id' => $owner['id']]);

        // Add member to project
        $projectMemberModel = new \App\Models\ProjectMemberModel();
        $projectMemberModel->insert([
            'project_id' => $project['id'],
            'user_id' => $member['id'],
            'role' => 'developer',
            'joined_at' => date('Y-m-d H:i:s')
        ]);

        $projectModel = new \App\Models\ProjectModel();

        // Test access permissions
        $this->assertTrue($projectModel->hasAccess($project['id'], $owner['id']));
        $this->assertTrue($projectModel->hasAccess($project['id'], $member['id']));
        $this->assertFalse($projectModel->hasAccess($project['id'], $outsider['id']));
    }
}
```

## Feature Tests

Test complete user workflows:

```php
<?php
// tests/Feature/TaskManagementTest.php

namespace Tests\Feature;

use Tests\Support\TestCase;

class TaskManagementTest extends TestCase
{
    public function testUserCanCreateTask()
    {
        $user = $this->createUser();
        $this->actingAs($user);

        $response = $this->post('/tasks', [
            'title' => 'New Feature Task',
            'description' => 'Implement new user dashboard',
            'priority' => 'high',
            'due_date' => date('Y-m-d', strtotime('+1 week'))
        ]);

        $response->assertRedirect();
        $response->assertSessionHas('success');

        $this->assertDatabaseHas('tasks', [
            'title' => 'New Feature Task',
            'created_by' => $user['id']
        ]);
    }

    public function testUserCannotCreateTaskWithInvalidData()
    {
        $user = $this->createUser();
        $this->actingAs($user);

        $response = $this->post('/tasks', [
            'title' => '', // Invalid: empty title
            'priority' => 'invalid', // Invalid: wrong priority
            'due_date' => 'invalid-date' // Invalid: wrong date format
        ]);

        $response->assertRedirect();
        $this->assertHasValidationErrors($response, ['title', 'priority', 'due_date']);
    }

    public function testUserCanViewTaskList()
    {
        $user = $this->createUser();
        $this->actingAs($user);

        // Create some tasks
        $this->createTask(['assigned_to' => $user['id'], 'title' => 'Task 1']);
        $this->createTask(['assigned_to' => $user['id'], 'title' => 'Task 2']);
        $this->createTask(['assigned_to' => $user['id'], 'title' => 'Task 3']);

        $response = $this->get('/tasks');

        $response->assertOK();
        $response->assertSee('Task 1');
        $response->assertSee('Task 2');
        $response->assertSee('Task 3');
    }

    public function testUserCanEditOwnTask()
    {
        $user = $this->createUser();
        $task = $this->createTask(['created_by' => $user['id']]);

        $this->actingAs($user);

        $response = $this->put("/tasks/{$task['id']}", [
            'title' => 'Updated Task Title',
            'description' => 'Updated description',
            'priority' => 'urgent'
        ]);

        $response->assertRedirect();
        $response->assertSessionHas('success');

        $this->assertDatabaseHas('tasks', [
            'id' => $task['id'],
            'title' => 'Updated Task Title',
            'priority' => 'urgent'
        ]);
    }

    public function testUserCannotEditOthersTask()
    {
        $owner = $this->createUser();
        $otherUser = $this->createUser();

        $task = $this->createTask(['created_by' => $owner['id']]);

        $this->actingAs($otherUser);

        $response = $this->put("/tasks/{$task['id']}", [
            'title' => 'Trying to hack'
        ]);

        $response->assertStatus(403);
    }

    public function testUserCanCompleteTask()
    {
        $user = $this->createUser();
        $task = $this->createTask([
            'assigned_to' => $user['id'],
            'status' => 'in_progress'
        ]);

        $this->actingAs($user);

        $response = $this->post("/tasks/{$task['id']}/complete");

        $response->assertRedirect();
        $response->assertSessionHas('success');

        $this->assertDatabaseHas('tasks', [
            'id' => $task['id'],
            'status' => 'completed',
            'completed_by' => $user['id']
        ]);
    }

    public function testKanbanBoardFunctionality()
    {
        $user = $this->createUser();
        $project = $this->createProject(['owner_id' => $user['id']]);

        // Create tasks in different statuses
        $todoTask = $this->createTask([
            'project_id' => $project['id'],
            'status' => 'todo'
        ]);

        $inProgressTask = $this->createTask([
            'project_id' => $project['id'],
            'status' => 'in_progress'
        ]);

        $this->actingAs($user);

        $response = $this->get("/projects/{$project['slug']}/kanban");

        $response->assertOK();
        $response->assertSee('data-status="todo"', false);
        $response->assertSee('data-status="in_progress"', false);
        $response->assertSee($todoTask['title']);
        $response->assertSee($inProgressTask['title']);
    }
}
```

## API Tests

Test RESTful API endpoints:

```php
<?php
// tests/Feature/Api/TaskApiTest.php

namespace Tests\Feature\Api;

use Tests\Support\TestCase;

class TaskApiTest extends TestCase
{
    public function testCanListTasks()
    {
        $user = $this->createUser();
        $headers = $this->withApiAuth($user);

        // Create some tasks
        $this->createTask(['assigned_to' => $user['id']]);
        $this->createTask(['assigned_to' => $user['id']]);

        $response = $this->withHeaders($headers)
                        ->get('/api/v1/tasks');

        $this->assertApiResponse($response, ['success', 'data', 'pagination']);

        $json = $response->getJSON();
        $this->assertTrue($json->success);
        $this->assertCount(2, $json->data);
    }

    public function testCanCreateTaskViaApi()
    {
        $user = $this->createUser();
        $headers = $this->withApiAuth($user);

        $taskData = [
            'title' => 'API Created Task',
            'description' => 'Created via API',
            'priority' => 'high'
        ];

        $response = $this->withHeaders($headers)
                        ->post('/api/v1/tasks', $taskData);

        $response->assertStatus(201);
        $this->assertApiResponse($response, ['success', 'data', 'message']);

        $json = $response->getJSON();
        $this->assertEquals('API Created Task', $json->data->title);

        $this->assertDatabaseHas('tasks', [
            'title' => 'API Created Task',
            'created_by' => $user['id']
        ]);
    }

    public function testApiValidation()
    {
        $user = $this->createUser();
        $headers = $this->withApiAuth($user);

        $invalidData = [
            'title' => '', // Invalid: empty
            'priority' => 'invalid' // Invalid: wrong value
        ];

        $response = $this->withHeaders($headers)
                        ->post('/api/v1/tasks', $invalidData);

        $response->assertStatus(400);

        $json = $response->getJSON();
        $this->assertFalse($json->success);
        $this->assertObjectHasAttribute('errors', $json);
    }

    public function testApiRateLimiting()
    {
        $user = $this->createUser();
        $headers = $this->withApiAuth($user);

        // Make many requests quickly
        for ($i = 0; $i < 10; $i++) {
            $response = $this->withHeaders($headers)->get('/api/v1/tasks');
        }

        // Should still be OK within rate limit
        $response->assertOK();

        // Check rate limit headers
        $this->assertArrayHasKey('X-RateLimit-Limit', $response->getHeaders());
        $this->assertArrayHasKey('X-RateLimit-Remaining', $response->getHeaders());
    }

    public function testUnauthorizedAccess()
    {
        $response = $this->get('/api/v1/tasks');
        $response->assertStatus(401);

        $json = $response->getJSON();
        $this->assertFalse($json->success);
        $this->assertStringContainsString('Authentication required', $json->message);
    }

    public function testApiPagination()
    {
        $user = $this->createUser();
        $headers = $this->withApiAuth($user);

        // Create many tasks
        for ($i = 0; $i < 25; $i++) {
            $this->createTask(['assigned_to' => $user['id']]);
        }

        $response = $this->withHeaders($headers)
                        ->get('/api/v1/tasks?per_page=10&page=1');

        $json = $response->getJSON();
        $this->assertCount(10, $json->data);
        $this->assertEquals(1, $json->pagination->current_page);
        $this->assertEquals(3, $json->pagination->total_pages);
        $this->assertEquals(25, $json->pagination->total);
    }

    public function testApiFiltering()
    {
        $user = $this->createUser();
        $headers = $this->withApiAuth($user);

        // Create tasks with different priorities
        $this->createTask(['assigned_to' => $user['id'], 'priority' => 'low']);
        $this->createTask(['assigned_to' => $user['id'], 'priority' => 'high']);
        $this->createTask(['assigned_to' => $user['id'], 'priority' => 'high']);

        $response = $this->withHeaders($headers)
                        ->get('/api/v1/tasks?priority=high');

        $json = $response->getJSON();
        $this->assertCount(2, $json->data);

        foreach ($json->data as $task) {
            $this->assertEquals('high', $task->priority);
        }
    }
}
```

## Browser Tests (Dusk)

Test UI interactions with Laravel Dusk:

```php
<?php
// tests/Browser/TaskManagementTest.php

namespace Tests\Browser;

use Tests\DuskTestCase;
use Laravel\Dusk\Browser;

class TaskManagementTest extends DuskTestCase
{
    public function testUserCanCreateTaskThroughUI()
    {
        $user = $this->createUser();

        $this->browse(function (Browser $browser) use ($user) {
            $browser->loginAs($user)
                    ->visit('/tasks')
                    ->click('@create-task-button')
                    ->waitFor('@task-form')
                    ->type('@task-title', 'UI Created Task')
                    ->type('@task-description', 'Created through browser test')
                    ->select('@task-priority', 'high')
                    ->click('@submit-button')
                    ->waitForText('Task created successfully')
                    ->assertSee('UI Created Task');
        });

        $this->assertDatabaseHas('tasks', [
            'title' => 'UI Created Task',
            'created_by' => $user['id']
        ]);
    }

    public function testKanbanDragAndDrop()
    {
        $user = $this->createUser();
        $project = $this->createProject(['owner_id' => $user['id']]);
        $task = $this->createTask([
            'project_id' => $project['id'],
            'status' => 'todo'
        ]);

        $this->browse(function (Browser $browser) use ($user, $project, $task) {
            $browser->loginAs($user)
                    ->visit("/projects/{$project['slug']}/kanban")
                    ->dragAndDropTask($task['id'], 'todo', 'in_progress')
                    ->waitForText('Task moved successfully')
                    ->assertSeeIn('@in-progress-column', $task['title']);
        });

        $this->assertDatabaseHas('tasks', [
            'id' => $task['id'],
            'status' => 'in_progress'
        ]);
    }

    public function testRealTimeUpdates()
    {
        $user1 = $this->createUser();
        $user2 = $this->createUser();
        $project = $this->createProject(['owner_id' => $user1['id']]);

        $this->browse(function (Browser $first, Browser $second) use ($user1, $user2, $project) {
            // Both users open the same project
            $first->loginAs($user1)
                  ->visit("/projects/{$project['slug']}/kanban");

            $second->loginAs($user2)
                   ->visit("/projects/{$project['slug']}/kanban");

            // User 1 creates a task
            $first->click('@create-task-button')
                  ->waitFor('@task-form')
                  ->type('@task-title', 'Real-time Task')
                  ->click('@submit-button')
                  ->waitForText('Task created successfully');

            // User 2 should see the new task appear
            $second->waitForText('Real-time Task', 10);
        });
    }
}

// Browser test helper methods
trait BrowserHelpers
{
    public function dragAndDropTask(Browser $browser, $taskId, $fromStatus, $toStatus)
    {
        $browser->script([
            "const task = document.querySelector('[data-task-id=\"{$taskId}\"]');",
            "const target = document.querySelector('[data-status=\"{$toStatus}\"]');",
            "const event = new Event('drop', { bubbles: true });",
            "task.dispatchEvent(event);"
        ]);

        return $browser;
    }
}
```

## Performance Tests

Test application performance:

```php
<?php
// tests/Performance/LoadTest.php

namespace Tests\Performance;

use Tests\Support\TestCase;

class LoadTest extends TestCase
{
    public function testDatabaseQueryPerformance()
    {
        // Create test data
        $users = [];
        for ($i = 0; $i < 100; $i++) {
            $users[] = $this->createUser();
        }

        $projects = [];
        for ($i = 0; $i < 50; $i++) {
            $projects[] = $this->createProject(['owner_id' => $users[array_rand($users)]['id']]);
        }

        // Create many tasks
        for ($i = 0; $i < 1000; $i++) {
            $this->createTask([
                'assigned_to' => $users[array_rand($users)]['id'],
                'project_id' => $projects[array_rand($projects)]['id']
            ]);
        }

        // Measure query performance
        $startTime = microtime(true);

        $taskModel = new \App\Models\TaskModel();
        $tasks = $taskModel->getUserTasks($users[0]['id']);

        $endTime = microtime(true);
        $executionTime = $endTime - $startTime;

        // Assert query executes within reasonable time (< 100ms)
        $this->assertLessThan(0.1, $executionTime, 'Query took too long to execute');
    }

    public function testApiResponseTime()
    {
        $user = $this->createUser();
        $headers = $this->withApiAuth($user);

        // Create test data
        for ($i = 0; $i < 100; $i++) {
            $this->createTask(['assigned_to' => $user['id']]);
        }

        $startTime = microtime(true);

        $response = $this->withHeaders($headers)
                        ->get('/api/v1/tasks?per_page=50');

        $endTime = microtime(true);
        $responseTime = $endTime - $startTime;

        $response->assertOK();

        // Assert API responds within acceptable time (< 200ms)
        $this->assertLessThan(0.2, $responseTime, 'API response too slow');
    }

    public function testMemoryUsage()
    {
        $initialMemory = memory_get_usage(true);

        // Perform memory-intensive operations
        $taskModel = new \App\Models\TaskModel();

        for ($i = 0; $i < 1000; $i++) {
            $task = $this->createTask();
            $taskModel->getTaskWithDetails($task['id']);
        }

        $finalMemory = memory_get_usage(true);
        $memoryUsed = $finalMemory - $initialMemory;

        // Assert memory usage is reasonable (< 50MB)
        $this->assertLessThan(50 * 1024 * 1024, $memoryUsed, 'Memory usage too high');
    }
}
```

## Continuous Integration

Set up GitHub Actions for CI/CD:

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_ROOT_PASSWORD: password
          MYSQL_DATABASE: getitdone_test
        ports:
          - 3306:3306
        options: --health-cmd="mysqladmin ping" --health-interval=10s --health-timeout=5s --health-retries=3

    steps:
    - uses: actions/checkout@v3

    - name: Setup PHP
      uses: shivammathur/setup-php@v2
      with:
        php-version: '8.1'
        extensions: mbstring, intl, gd, imagick, zip, dom, curl, libxml, mbstring, zip, pcntl, pdo, mysql, pdo_mysql
        coverage: xdebug

    - name: Cache Composer packages
      id: composer-cache
      uses: actions/cache@v3
      with:
        path: vendor
        key: ${{ runner.os }}-php-${{ hashFiles('**/composer.lock') }}
        restore-keys: |
          ${{ runner.os }}-php-

    - name: Install dependencies
      run: composer install --prefer-dist --no-progress

    - name: Copy environment file
      run: cp .env.testing .env

    - name: Generate application key
      run: php spark key:generate

    - name: Run database migrations
      run: php spark migrate --env=testing

    - name: Run PHPUnit tests
      run: vendor/bin/phpunit --coverage-clover=coverage.xml

    - name: Run PHP Code Sniffer
      run: vendor/bin/phpcs

    - name: Run PHPStan static analysis
      run: vendor/bin/phpstan analyse

    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v3
      with:
        file: ./coverage.xml

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
    - uses: actions/checkout@v3

    - name: Deploy to production
      run: |
        # Add deployment script here
        echo "Deploying to production..."
```

PHPUnit configuration:

```xml
<!-- phpunit.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<phpunit bootstrap="tests/bootstrap.php"
         colors="true"
         convertErrorsToExceptions="true"
         convertNoticesToExceptions="true"
         convertWarningsToExceptions="true"
         stopOnFailure="false"
         processIsolation="false"
         backupGlobals="false">

    <testsuites>
        <testsuite name="Unit">
            <directory>tests/Unit</directory>
        </testsuite>
        <testsuite name="Integration">
            <directory>tests/Integration</directory>
        </testsuite>
        <testsuite name="Feature">
            <directory>tests/Feature</directory>
        </testsuite>
    </testsuites>

    <filter>
        <whitelist>
            <directory suffix=".php">app</directory>
            <exclude>
                <directory>app/Views</directory>
                <file>app/Config/Routes.php</file>
            </exclude>
        </whitelist>
    </filter>

    <logging>
        <log type="coverage-html" target="tests/coverage"/>
        <log type="coverage-clover" target="tests/coverage.xml"/>
        <log type="coverage-text" target="php://stdout" showUncoveredFiles="false"/>
    </logging>

    <php>
        <env name="CI_ENVIRONMENT" value="testing"/>
        <env name="database.tests.hostname" value="localhost"/>
        <env name="database.tests.database" value="getitdone_test"/>
        <env name="database.tests.username" value="root"/>
        <env name="database.tests.password" value="password"/>
    </php>
</phpunit>
```

## Quality Assurance Tools

Code quality configuration:

```php
<?php
// phpstan.neon
parameters:
    level: 6
    paths:
        - app
    excludes:
        - app/Views
    ignoreErrors:
        - '#Call to an undefined method CodeIgniter\\Database\\BaseBuilder::#'
```

```xml
<!-- phpcs.xml -->
<?xml version="1.0"?>
<ruleset name="GetItDone">
    <description>GetItDone PHP CodeSniffer Configuration</description>

    <file>app</file>
    <exclude-pattern>app/Views</exclude-pattern>

    <rule ref="PSR12"/>

    <rule ref="Generic.Arrays.DisallowLongArraySyntax"/>
    <rule ref="Generic.Commenting.Todo"/>
    <rule ref="Generic.ControlStructures.InlineControlStructure"/>
    <rule ref="Generic.Files.ByteOrderMark"/>
    <rule ref="Generic.Files.LineEndings"/>
    <rule ref="Generic.Formatting.DisallowMultipleStatements"/>
    <rule ref="Generic.Functions.FunctionCallArgumentSpacing"/>
    <rule ref="Generic.NamingConventions.UpperCaseConstantName"/>
    <rule ref="Generic.PHP.LowerCaseConstant"/>
    <rule ref="Generic.PHP.LowerCaseKeyword"/>
    <rule ref="Generic.WhiteSpace.DisallowTabIndent"/>

    <arg name="colors"/>
    <arg value="sp"/>
</ruleset>
```

## Test Data Management

Create seeders for consistent test data:

```php
<?php
// tests/Database/Seeds/TestSeeder.php

namespace Tests\Support\Database\Seeds;

use CodeIgniter\Database\Seeder;

class TestSeeder extends Seeder
{
    public function run()
    {
        // Create test users
        $this->call('TestUserSeeder');

        // Create test projects
        $this->call('TestProjectSeeder');

        // Create test tasks
        $this->call('TestTaskSeeder');
    }
}

class TestUserSeeder extends Seeder
{
    public function run()
    {
        $data = [
            [
                'username' => 'testuser1',
                'email' => 'test1@example.com',
                'password' => password_hash('password123', PASSWORD_DEFAULT),
                'full_name' => 'Test User One',
                'email_verified' => true,
                'is_active' => true,
                'created_at' => date('Y-m-d H:i:s')
            ],
            [
                'username' => 'testuser2',
                'email' => 'test2@example.com',
                'password' => password_hash('password123', PASSWORD_DEFAULT),
                'full_name' => 'Test User Two',
                'email_verified' => true,
                'is_active' => true,
                'created_at' => date('Y-m-d H:i:s')
            ]
        ];

        $this->db->table('users')->insertBatch($data);
    }
}
```

## Summary

In this chapter, we've implemented a comprehensive testing and quality assurance strategy for GetItDone. Here's what we've accomplished:

**Testing Framework:**
- Complete test environment setup
- Base test classes with common functionality
- Database testing traits
- Mock services and utilities

**Test Coverage:**
- Unit tests for models and services
- Integration tests for component interactions
- Feature tests for complete user workflows
- API tests for RESTful endpoints
- Browser tests for UI interactions

**Quality Assurance:**
- Continuous integration with GitHub Actions
- Code quality tools (PHPStan, PHP CS)
- Performance testing and monitoring
- Test data management and seeding

**Best Practices:**
- Test-driven development (TDD) approach
- Behavior-driven development (BDD) concepts
- Automated testing pipeline
- Code coverage reporting

Our testing strategy ensures that GetItDone is reliable, maintainable, and bug-free. The automated testing pipeline catches issues early and maintains code quality throughout the development lifecycle.

This completes our comprehensive task management application! In the final chapters (31-40), we'll cover advanced topics like deployment, scaling, security hardening, and professional development practices.