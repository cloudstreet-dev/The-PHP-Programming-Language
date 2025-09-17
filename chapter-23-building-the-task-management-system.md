# Chapter 23: Building the Task Management System

The heart of GetItDone is its task management system. This chapter builds a comprehensive task system with features that rival commercial applications: task creation, assignment, status tracking, comments, attachments, recurring tasks, and more. We'll implement a smooth user experience with drag-and-drop functionality, real-time updates, and intelligent task organization.

## Task Model and Database Structure

Let's start with a robust task model that handles all our requirements:

```php
<?php
// app/Models/TaskModel.php
namespace App\Models;

use App\Models\BaseModel;

class TaskModel extends BaseModel
{
    protected $table = 'tasks';
    protected $primaryKey = 'id';
    protected $allowedFields = [
        'title', 'description', 'project_id', 'assigned_to', 'created_by',
        'parent_task_id', 'status', 'priority', 'due_date', 'start_date',
        'completed_at', 'estimated_hours', 'actual_hours', 'progress',
        'position', 'is_recurring', 'recurring_pattern', 'tags', 'attachments',
        'checklist', 'dependencies', 'watchers', 'custom_fields'
    ];

    protected $useTimestamps = true;
    protected $useSoftDeletes = true;

    protected $validationRules = [
        'title' => 'required|min_length[3]|max_length[255]',
        'project_id' => 'required|integer|is_not_unique[projects.id]',
        'status' => 'in_list[todo,in_progress,review,done,cancelled]',
        'priority' => 'in_list[low,normal,high,urgent]',
        'due_date' => 'permit_empty|valid_date',
        'start_date' => 'permit_empty|valid_date',
        'estimated_hours' => 'permit_empty|numeric|greater_than[0]',
        'progress' => 'permit_empty|integer|greater_than_equal_to[0]|less_than_equal_to[100]'
    ];

    protected $beforeInsert = ['setDefaults', 'validateDates'];
    protected $beforeUpdate = ['validateDates', 'updateProgress'];
    protected $afterInsert = ['createActivity', 'notifyAssigned'];
    protected $afterUpdate = ['trackChanges', 'notifyWatchers'];

    /**
     * Set default values
     */
    protected function setDefaults(array $data)
    {
        if (empty($data['data']['status'])) {
            $data['data']['status'] = 'todo';
        }

        if (empty($data['data']['priority'])) {
            $data['data']['priority'] = 'normal';
        }

        if (empty($data['data']['position'])) {
            // Get next position
            $maxPosition = $this->selectMax('position')
                                ->where('project_id', $data['data']['project_id'])
                                ->where('status', $data['data']['status'])
                                ->first();

            $data['data']['position'] = ($maxPosition['position'] ?? 0) + 1;
        }

        return $data;
    }

    /**
     * Validate date logic
     */
    protected function validateDates(array $data)
    {
        if (!empty($data['data']['start_date']) && !empty($data['data']['due_date'])) {
            if (strtotime($data['data']['start_date']) > strtotime($data['data']['due_date'])) {
                throw new \Exception('Start date cannot be after due date');
            }
        }

        return $data;
    }

    /**
     * Auto-update progress based on checklist
     */
    protected function updateProgress(array $data)
    {
        if (!empty($data['data']['checklist'])) {
            $checklist = json_decode($data['data']['checklist'], true);
            $total = count($checklist);
            $completed = count(array_filter($checklist, function($item) {
                return $item['completed'] ?? false;
            }));

            if ($total > 0) {
                $data['data']['progress'] = round(($completed / $total) * 100);
            }
        }

        return $data;
    }

    /**
     * Get tasks with related data
     */
    public function getTasksWithDetails($filters = [])
    {
        $builder = $this->builder()
            ->select('tasks.*,
                     projects.name as project_name,
                     projects.color as project_color,
                     u1.username as assigned_username,
                     u1.first_name as assigned_first_name,
                     u1.last_name as assigned_last_name,
                     u1.avatar as assigned_avatar,
                     u2.username as creator_username,
                     u2.first_name as creator_first_name,
                     u2.last_name as creator_last_name')
            ->join('projects', 'projects.id = tasks.project_id')
            ->join('users u1', 'u1.id = tasks.assigned_to', 'left')
            ->join('users u2', 'u2.id = tasks.created_by', 'left');

        // Apply filters
        if (!empty($filters['project_id'])) {
            $builder->where('tasks.project_id', $filters['project_id']);
        }

        if (!empty($filters['assigned_to'])) {
            $builder->where('tasks.assigned_to', $filters['assigned_to']);
        }

        if (!empty($filters['status'])) {
            if (is_array($filters['status'])) {
                $builder->whereIn('tasks.status', $filters['status']);
            } else {
                $builder->where('tasks.status', $filters['status']);
            }
        }

        if (!empty($filters['priority'])) {
            $builder->where('tasks.priority', $filters['priority']);
        }

        if (!empty($filters['search'])) {
            $builder->groupStart()
                    ->like('tasks.title', $filters['search'])
                    ->orLike('tasks.description', $filters['search'])
                    ->groupEnd();
        }

        if (!empty($filters['due_date_from'])) {
            $builder->where('tasks.due_date >=', $filters['due_date_from']);
        }

        if (!empty($filters['due_date_to'])) {
            $builder->where('tasks.due_date <=', $filters['due_date_to']);
        }

        // Overdue filter
        if (!empty($filters['overdue'])) {
            $builder->where('tasks.due_date <', date('Y-m-d'))
                    ->where('tasks.status !=', 'done')
                    ->where('tasks.status !=', 'cancelled');
        }

        // Sort
        $sortField = $filters['sort'] ?? 'position';
        $sortOrder = $filters['order'] ?? 'ASC';
        $builder->orderBy('tasks.' . $sortField, $sortOrder);

        return $builder->findAll();
    }

    /**
     * Get task statistics
     */
    public function getStatistics($projectId = null, $userId = null)
    {
        $builder = $this->builder();

        if ($projectId) {
            $builder->where('project_id', $projectId);
        }

        if ($userId) {
            $builder->where('assigned_to', $userId);
        }

        $stats = [
            'total' => $builder->countAllResults(false),
            'by_status' => [],
            'by_priority' => [],
            'completed_this_week' => 0,
            'overdue' => 0,
            'due_soon' => 0,
            'average_completion_time' => 0
        ];

        // Count by status
        foreach (['todo', 'in_progress', 'review', 'done', 'cancelled'] as $status) {
            $stats['by_status'][$status] = (clone $builder)
                ->where('status', $status)
                ->countAllResults();
        }

        // Count by priority
        foreach (['low', 'normal', 'high', 'urgent'] as $priority) {
            $stats['by_priority'][$priority] = (clone $builder)
                ->where('priority', $priority)
                ->where('status !=', 'done')
                ->where('status !=', 'cancelled')
                ->countAllResults();
        }

        // Completed this week
        $stats['completed_this_week'] = (clone $builder)
            ->where('status', 'done')
            ->where('completed_at >=', date('Y-m-d', strtotime('monday this week')))
            ->countAllResults();

        // Overdue
        $stats['overdue'] = (clone $builder)
            ->where('due_date <', date('Y-m-d'))
            ->where('status !=', 'done')
            ->where('status !=', 'cancelled')
            ->countAllResults();

        // Due soon (next 7 days)
        $stats['due_soon'] = (clone $builder)
            ->where('due_date >=', date('Y-m-d'))
            ->where('due_date <=', date('Y-m-d', strtotime('+7 days')))
            ->where('status !=', 'done')
            ->where('status !=', 'cancelled')
            ->countAllResults();

        // Average completion time
        $completed = (clone $builder)
            ->select('AVG(DATEDIFF(completed_at, created_at)) as avg_days')
            ->where('status', 'done')
            ->where('completed_at IS NOT NULL')
            ->first();

        $stats['average_completion_time'] = round($completed['avg_days'] ?? 0, 1);

        return $stats;
    }

    /**
     * Get subtasks
     */
    public function getSubtasks($parentId)
    {
        return $this->where('parent_task_id', $parentId)
                    ->orderBy('position', 'ASC')
                    ->findAll();
    }

    /**
     * Update task position (for drag and drop)
     */
    public function updatePosition($taskId, $newStatus, $newPosition)
    {
        $task = $this->find($taskId);

        if (!$task) {
            return false;
        }

        $db = \Config\Database::connect();
        $db->transStart();

        // Update positions of other tasks
        if ($task['status'] === $newStatus) {
            // Moving within same column
            if ($newPosition < $task['position']) {
                // Moving up
                $this->where('project_id', $task['project_id'])
                     ->where('status', $newStatus)
                     ->where('position >=', $newPosition)
                     ->where('position <', $task['position'])
                     ->set('position', 'position + 1', false)
                     ->update();
            } else {
                // Moving down
                $this->where('project_id', $task['project_id'])
                     ->where('status', $newStatus)
                     ->where('position >', $task['position'])
                     ->where('position <=', $newPosition)
                     ->set('position', 'position - 1', false)
                     ->update();
            }
        } else {
            // Moving to different column
            // Decrease positions in old column
            $this->where('project_id', $task['project_id'])
                 ->where('status', $task['status'])
                 ->where('position >', $task['position'])
                 ->set('position', 'position - 1', false)
                 ->update();

            // Increase positions in new column
            $this->where('project_id', $task['project_id'])
                 ->where('status', $newStatus)
                 ->where('position >=', $newPosition)
                 ->set('position', 'position + 1', false)
                 ->update();
        }

        // Update the task itself
        $this->update($taskId, [
            'status' => $newStatus,
            'position' => $newPosition,
            'completed_at' => $newStatus === 'done' ? date('Y-m-d H:i:s') : null
        ]);

        $db->transComplete();

        return $db->transStatus();
    }

    /**
     * Create recurring task instance
     */
    public function createRecurringInstance($taskId)
    {
        $task = $this->find($taskId);

        if (!$task || !$task['is_recurring']) {
            return false;
        }

        $pattern = json_decode($task['recurring_pattern'], true);
        $newTask = $task;

        // Remove ID and timestamps
        unset($newTask['id'], $newTask['created_at'], $newTask['updated_at']);

        // Reset status and dates
        $newTask['status'] = 'todo';
        $newTask['completed_at'] = null;
        $newTask['actual_hours'] = null;
        $newTask['progress'] = 0;

        // Calculate next dates based on pattern
        switch ($pattern['frequency']) {
            case 'daily':
                $interval = "+{$pattern['interval']} days";
                break;
            case 'weekly':
                $interval = "+{$pattern['interval']} weeks";
                break;
            case 'monthly':
                $interval = "+{$pattern['interval']} months";
                break;
            default:
                return false;
        }

        if ($task['start_date']) {
            $newTask['start_date'] = date('Y-m-d', strtotime($interval, strtotime($task['start_date'])));
        }

        if ($task['due_date']) {
            $newTask['due_date'] = date('Y-m-d', strtotime($interval, strtotime($task['due_date'])));
        }

        return $this->insert($newTask);
    }
}
```

## Task Controller

Build the main task controller with all CRUD operations:

```php
<?php
// app/Controllers/TaskController.php
namespace App\Controllers;

use App\Controllers\BaseController;
use App\Models\TaskModel;
use App\Models\ProjectModel;
use App\Models\CommentModel;
use App\Services\TaskService;
use App\Services\NotificationService;

class TaskController extends BaseController
{
    protected $taskModel;
    protected $projectModel;
    protected $commentModel;
    protected $taskService;
    protected $notificationService;

    public function __construct()
    {
        $this->taskModel = new TaskModel();
        $this->projectModel = new ProjectModel();
        $this->commentModel = new CommentModel();
        $this->taskService = new TaskService();
        $this->notificationService = new NotificationService();
    }

    /**
     * Task list / Kanban board
     */
    public function index()
    {
        $this->requireAuth();

        $projectId = $this->request->getGet('project_id');
        $view = $this->request->getGet('view') ?? 'kanban';

        // Get filters
        $filters = [
            'project_id' => $projectId,
            'status' => $this->request->getGet('status'),
            'priority' => $this->request->getGet('priority'),
            'assigned_to' => $this->request->getGet('assigned_to'),
            'search' => $this->request->getGet('search')
        ];

        // Get tasks
        $tasks = $this->taskModel->getTasksWithDetails($filters);

        // Group tasks by status for kanban view
        if ($view === 'kanban') {
            $tasksByStatus = [
                'todo' => [],
                'in_progress' => [],
                'review' => [],
                'done' => []
            ];

            foreach ($tasks as $task) {
                if (isset($tasksByStatus[$task['status']])) {
                    $tasksByStatus[$task['status']][] = $task;
                }
            }

            $tasks = $tasksByStatus;
        }

        // Get projects for filter
        $projects = $this->projectModel->getAccessibleProjects($this->currentUser['id']);

        return $this->render('tasks/index', [
            'tasks' => $tasks,
            'projects' => $projects,
            'filters' => $filters,
            'view' => $view,
            'statistics' => $this->taskModel->getStatistics($projectId, $this->currentUser['id'])
        ]);
    }

    /**
     * Show task details
     */
    public function show($id)
    {
        $this->requireAuth();

        $task = $this->taskModel->getTasksWithDetails(['id' => $id])[0] ?? null;

        if (!$task) {
            throw new \CodeIgniter\Exceptions\PageNotFoundException();
        }

        // Check access
        if (!$this->taskService->canViewTask($task, $this->currentUser)) {
            return redirect()->back()->with('error', 'You do not have permission to view this task');
        }

        // Get comments
        $comments = $this->commentModel->getTaskComments($id);

        // Get subtasks
        $subtasks = $this->taskModel->getSubtasks($id);

        // Get activity log
        $activities = $this->taskService->getTaskActivities($id);

        return $this->render('tasks/show', [
            'task' => $task,
            'comments' => $comments,
            'subtasks' => $subtasks,
            'activities' => $activities
        ]);
    }

    /**
     * Create task form
     */
    public function create()
    {
        $this->requireAuth();

        $projectId = $this->request->getGet('project_id');

        // Get projects user can create tasks in
        $projects = $this->projectModel->getAccessibleProjects($this->currentUser['id']);

        if (empty($projects)) {
            return redirect()->to('/projects/create')
                           ->with('info', 'Please create a project first');
        }

        // Get team members for assignment
        $teamMembers = $projectId
            ? $this->projectModel->getProjectMembers($projectId)
            : [];

        return $this->render('tasks/create', [
            'projects' => $projects,
            'projectId' => $projectId,
            'teamMembers' => $teamMembers
        ]);
    }

    /**
     * Store new task
     */
    public function store()
    {
        $this->requireAuth();

        $rules = [
            'title' => 'required|min_length[3]|max_length[255]',
            'project_id' => 'required|integer',
            'description' => 'permit_empty|string',
            'priority' => 'required|in_list[low,normal,high,urgent]',
            'assigned_to' => 'permit_empty|integer',
            'due_date' => 'permit_empty|valid_date',
            'start_date' => 'permit_empty|valid_date',
            'estimated_hours' => 'permit_empty|numeric|greater_than[0]'
        ];

        if (!$this->validate($rules)) {
            return redirect()->back()
                           ->withInput()
                           ->with('errors', $this->validator->getErrors());
        }

        $data = $this->request->getPost();
        $data['created_by'] = $this->currentUser['id'];

        // Handle tags
        if (!empty($data['tags'])) {
            $tags = array_map('trim', explode(',', $data['tags']));
            $data['tags'] = json_encode($tags);
        }

        // Handle checklist
        if (!empty($data['checklist'])) {
            $checklist = array_map(function($item) {
                return ['text' => trim($item), 'completed' => false];
            }, array_filter(explode("\n", $data['checklist'])));
            $data['checklist'] = json_encode($checklist);
        }

        // Handle recurring task
        if (!empty($data['is_recurring'])) {
            $data['recurring_pattern'] = json_encode([
                'frequency' => $data['recurring_frequency'],
                'interval' => $data['recurring_interval'] ?? 1,
                'end_date' => $data['recurring_end_date'] ?? null
            ]);
        }

        $taskId = $this->taskModel->insert($data);

        if (!$taskId) {
            return redirect()->back()
                           ->withInput()
                           ->with('error', 'Failed to create task');
        }

        // Send notification to assigned user
        if (!empty($data['assigned_to']) && $data['assigned_to'] != $this->currentUser['id']) {
            $this->notificationService->notify(
                $data['assigned_to'],
                'task_assigned',
                [
                    'task_id' => $taskId,
                    'task_title' => $data['title'],
                    'project_id' => $data['project_id']
                ]
            );
        }

        $this->logActivity('task_created', 'Created task: ' . $data['title'], [
            'task_id' => $taskId,
            'project_id' => $data['project_id']
        ]);

        return redirect()->to('/tasks/' . $taskId)
                       ->with('success', 'Task created successfully');
    }

    /**
     * Edit task form
     */
    public function edit($id)
    {
        $this->requireAuth();

        $task = $this->taskModel->find($id);

        if (!$task) {
            throw new \CodeIgniter\Exceptions\PageNotFoundException();
        }

        // Check permission
        if (!$this->taskService->canEditTask($task, $this->currentUser)) {
            return redirect()->back()->with('error', 'You do not have permission to edit this task');
        }

        $projects = $this->projectModel->getAccessibleProjects($this->currentUser['id']);
        $teamMembers = $this->projectModel->getProjectMembers($task['project_id']);

        // Parse JSON fields
        if ($task['tags']) {
            $task['tags'] = implode(', ', json_decode($task['tags'], true));
        }

        if ($task['checklist']) {
            $checklist = json_decode($task['checklist'], true);
            $task['checklist'] = implode("\n", array_column($checklist, 'text'));
        }

        return $this->render('tasks/edit', [
            'task' => $task,
            'projects' => $projects,
            'teamMembers' => $teamMembers
        ]);
    }

    /**
     * Update task
     */
    public function update($id)
    {
        $this->requireAuth();

        $task = $this->taskModel->find($id);

        if (!$task) {
            throw new \CodeIgniter\Exceptions\PageNotFoundException();
        }

        // Check permission
        if (!$this->taskService->canEditTask($task, $this->currentUser)) {
            return redirect()->back()->with('error', 'You do not have permission to edit this task');
        }

        $rules = [
            'title' => 'required|min_length[3]|max_length[255]',
            'project_id' => 'required|integer',
            'description' => 'permit_empty|string',
            'priority' => 'required|in_list[low,normal,high,urgent]',
            'status' => 'required|in_list[todo,in_progress,review,done,cancelled]',
            'assigned_to' => 'permit_empty|integer',
            'due_date' => 'permit_empty|valid_date',
            'start_date' => 'permit_empty|valid_date',
            'estimated_hours' => 'permit_empty|numeric|greater_than[0]',
            'progress' => 'permit_empty|integer|greater_than_equal_to[0]|less_than_equal_to[100]'
        ];

        if (!$this->validate($rules)) {
            return redirect()->back()
                           ->withInput()
                           ->with('errors', $this->validator->getErrors());
        }

        $data = $this->request->getPost();

        // Track changes for notifications
        $changes = [];
        if ($task['assigned_to'] != $data['assigned_to']) {
            $changes['assigned_to'] = [
                'old' => $task['assigned_to'],
                'new' => $data['assigned_to']
            ];
        }
        if ($task['status'] != $data['status']) {
            $changes['status'] = [
                'old' => $task['status'],
                'new' => $data['status']
            ];
        }

        // Handle tags
        if (isset($data['tags'])) {
            $tags = array_map('trim', explode(',', $data['tags']));
            $data['tags'] = json_encode($tags);
        }

        // Handle checklist
        if (isset($data['checklist'])) {
            $oldChecklist = json_decode($task['checklist'], true) ?: [];
            $newItems = array_filter(explode("\n", $data['checklist']));

            $checklist = [];
            foreach ($newItems as $item) {
                $text = trim($item);
                $completed = false;

                // Check if item existed before and was completed
                foreach ($oldChecklist as $oldItem) {
                    if ($oldItem['text'] === $text) {
                        $completed = $oldItem['completed'];
                        break;
                    }
                }

                $checklist[] = ['text' => $text, 'completed' => $completed];
            }

            $data['checklist'] = json_encode($checklist);
        }

        // Update completed_at if status changed to done
        if ($data['status'] === 'done' && $task['status'] !== 'done') {
            $data['completed_at'] = date('Y-m-d H:i:s');
        } elseif ($data['status'] !== 'done' && $task['status'] === 'done') {
            $data['completed_at'] = null;
        }

        $this->taskModel->update($id, $data);

        // Send notifications for changes
        if (!empty($changes)) {
            $this->taskService->notifyTaskChanges($task, $changes, $this->currentUser);
        }

        $this->logActivity('task_updated', 'Updated task: ' . $task['title'], [
            'task_id' => $id,
            'changes' => $changes
        ]);

        return redirect()->to('/tasks/' . $id)
                       ->with('success', 'Task updated successfully');
    }

    /**
     * Delete task
     */
    public function delete($id)
    {
        $this->requireAuth();

        $task = $this->taskModel->find($id);

        if (!$task) {
            throw new \CodeIgniter\Exceptions\PageNotFoundException();
        }

        // Check permission
        if (!$this->taskService->canDeleteTask($task, $this->currentUser)) {
            return redirect()->back()->with('error', 'You do not have permission to delete this task');
        }

        $this->taskModel->delete($id);

        $this->logActivity('task_deleted', 'Deleted task: ' . $task['title'], [
            'task_id' => $id,
            'project_id' => $task['project_id']
        ]);

        return redirect()->to('/tasks')
                       ->with('success', 'Task deleted successfully');
    }

    /**
     * Update task status (AJAX)
     */
    public function updateStatus($id)
    {
        $this->requireAuth();

        if (!$this->request->isAJAX()) {
            return $this->response->setStatusCode(403);
        }

        $task = $this->taskModel->find($id);

        if (!$task) {
            return $this->errorResponse('Task not found', null, 404);
        }

        // Check permission
        if (!$this->taskService->canEditTask($task, $this->currentUser)) {
            return $this->errorResponse('Permission denied', null, 403);
        }

        $status = $this->request->getJSON()->status;

        if (!in_array($status, ['todo', 'in_progress', 'review', 'done', 'cancelled'])) {
            return $this->errorResponse('Invalid status');
        }

        $data = ['status' => $status];

        if ($status === 'done') {
            $data['completed_at'] = date('Y-m-d H:i:s');
            $data['progress'] = 100;
        } elseif ($task['status'] === 'done' && $status !== 'done') {
            $data['completed_at'] = null;
        }

        $this->taskModel->update($id, $data);

        // Create recurring instance if task is recurring and completed
        if ($status === 'done' && $task['is_recurring']) {
            $this->taskModel->createRecurringInstance($id);
        }

        $this->logActivity('task_status_changed', 'Changed task status', [
            'task_id' => $id,
            'old_status' => $task['status'],
            'new_status' => $status
        ]);

        return $this->successResponse(['status' => $status], 'Status updated');
    }

    /**
     * Update task position (drag and drop)
     */
    public function updatePosition($id)
    {
        $this->requireAuth();

        if (!$this->request->isAJAX()) {
            return $this->response->setStatusCode(403);
        }

        $task = $this->taskModel->find($id);

        if (!$task) {
            return $this->errorResponse('Task not found', null, 404);
        }

        // Check permission
        if (!$this->taskService->canEditTask($task, $this->currentUser)) {
            return $this->errorResponse('Permission denied', null, 403);
        }

        $data = $this->request->getJSON();
        $newStatus = $data->status;
        $newPosition = $data->position;

        $result = $this->taskModel->updatePosition($id, $newStatus, $newPosition);

        if ($result) {
            return $this->successResponse(null, 'Position updated');
        }

        return $this->errorResponse('Failed to update position');
    }

    /**
     * Toggle checklist item
     */
    public function toggleChecklistItem($id)
    {
        $this->requireAuth();

        if (!$this->request->isAJAX()) {
            return $this->response->setStatusCode(403);
        }

        $task = $this->taskModel->find($id);

        if (!$task) {
            return $this->errorResponse('Task not found', null, 404);
        }

        // Check permission
        if (!$this->taskService->canEditTask($task, $this->currentUser)) {
            return $this->errorResponse('Permission denied', null, 403);
        }

        $index = $this->request->getJSON()->index;
        $checklist = json_decode($task['checklist'], true) ?: [];

        if (isset($checklist[$index])) {
            $checklist[$index]['completed'] = !$checklist[$index]['completed'];

            $this->taskModel->update($id, [
                'checklist' => json_encode($checklist)
            ]);

            return $this->successResponse([
                'checklist' => $checklist,
                'progress' => $this->taskService->calculateProgress($checklist)
            ]);
        }

        return $this->errorResponse('Invalid checklist item');
    }

    /**
     * Add comment to task
     */
    public function addComment($id)
    {
        $this->requireAuth();

        $task = $this->taskModel->find($id);

        if (!$task) {
            if ($this->request->isAJAX()) {
                return $this->errorResponse('Task not found', null, 404);
            }
            throw new \CodeIgniter\Exceptions\PageNotFoundException();
        }

        // Check permission
        if (!$this->taskService->canViewTask($task, $this->currentUser)) {
            if ($this->request->isAJAX()) {
                return $this->errorResponse('Permission denied', null, 403);
            }
            return redirect()->back()->with('error', 'Permission denied');
        }

        $rules = [
            'comment' => 'required|min_length[1]'
        ];

        if (!$this->validate($rules)) {
            if ($this->request->isAJAX()) {
                return $this->errorResponse('Invalid comment', $this->validator->getErrors());
            }
            return redirect()->back()->with('error', 'Comment is required');
        }

        $commentData = [
            'task_id' => $id,
            'user_id' => $this->currentUser['id'],
            'comment' => $this->request->getPost('comment')
        ];

        $commentId = $this->commentModel->insert($commentData);

        if (!$commentId) {
            if ($this->request->isAJAX()) {
                return $this->errorResponse('Failed to add comment');
            }
            return redirect()->back()->with('error', 'Failed to add comment');
        }

        // Notify task participants
        $this->taskService->notifyComment($task, $commentData, $this->currentUser);

        if ($this->request->isAJAX()) {
            $comment = $this->commentModel->find($commentId);
            return $this->successResponse(['comment' => $comment], 'Comment added');
        }

        return redirect()->back()->with('success', 'Comment added');
    }

    /**
     * My tasks view
     */
    public function myTasks()
    {
        $this->requireAuth();

        $filters = [
            'assigned_to' => $this->currentUser['id'],
            'status' => $this->request->getGet('status'),
            'priority' => $this->request->getGet('priority'),
            'overdue' => $this->request->getGet('overdue')
        ];

        $tasks = $this->taskModel->getTasksWithDetails($filters);

        // Group by due date
        $taskGroups = [
            'overdue' => [],
            'today' => [],
            'tomorrow' => [],
            'this_week' => [],
            'next_week' => [],
            'later' => [],
            'no_date' => []
        ];

        $today = date('Y-m-d');
        $tomorrow = date('Y-m-d', strtotime('+1 day'));
        $thisWeekEnd = date('Y-m-d', strtotime('sunday this week'));
        $nextWeekEnd = date('Y-m-d', strtotime('sunday next week'));

        foreach ($tasks as $task) {
            if ($task['status'] === 'done' || $task['status'] === 'cancelled') {
                continue;
            }

            if (!$task['due_date']) {
                $taskGroups['no_date'][] = $task;
            } elseif ($task['due_date'] < $today) {
                $taskGroups['overdue'][] = $task;
            } elseif ($task['due_date'] === $today) {
                $taskGroups['today'][] = $task;
            } elseif ($task['due_date'] === $tomorrow) {
                $taskGroups['tomorrow'][] = $task;
            } elseif ($task['due_date'] <= $thisWeekEnd) {
                $taskGroups['this_week'][] = $task;
            } elseif ($task['due_date'] <= $nextWeekEnd) {
                $taskGroups['next_week'][] = $task;
            } else {
                $taskGroups['later'][] = $task;
            }
        }

        return $this->render('tasks/my-tasks', [
            'taskGroups' => $taskGroups,
            'statistics' => $this->taskModel->getStatistics(null, $this->currentUser['id'])
        ]);
    }
}
```

## Task Views

Create the task management views:

```php
<!-- app/Views/tasks/index.php -->
<?= $this->extend('layouts/main') ?>

<?= $this->section('content') ?>
<div class="container-fluid">
    <div class="row mb-4">
        <div class="col-md-6">
            <h1>Tasks</h1>
        </div>
        <div class="col-md-6 text-end">
            <div class="btn-group">
                <a href="<?= site_url('tasks/create') ?>" class="btn btn-primary">
                    <i class="fas fa-plus"></i> New Task
                </a>
                <button type="button" class="btn btn-outline-primary dropdown-toggle" data-bs-toggle="dropdown">
                    <i class="fas fa-eye"></i> View
                </button>
                <ul class="dropdown-menu">
                    <li><a class="dropdown-item" href="?view=kanban">Kanban Board</a></li>
                    <li><a class="dropdown-item" href="?view=list">List View</a></li>
                    <li><a class="dropdown-item" href="?view=calendar">Calendar</a></li>
                </ul>
            </div>
        </div>
    </div>

    <!-- Filters -->
    <div class="card mb-4">
        <div class="card-body">
            <form method="GET" action="<?= site_url('tasks') ?>" class="row g-3">
                <input type="hidden" name="view" value="<?= $view ?>">

                <div class="col-md-3">
                    <select name="project_id" class="form-select" onchange="this.form.submit()">
                        <option value="">All Projects</option>
                        <?php foreach ($projects as $project): ?>
                            <option value="<?= $project['id'] ?>"
                                    <?= $filters['project_id'] == $project['id'] ? 'selected' : '' ?>>
                                <?= esc($project['name']) ?>
                            </option>
                        <?php endforeach; ?>
                    </select>
                </div>

                <div class="col-md-2">
                    <select name="status" class="form-select" onchange="this.form.submit()">
                        <option value="">All Status</option>
                        <option value="todo" <?= $filters['status'] === 'todo' ? 'selected' : '' ?>>To Do</option>
                        <option value="in_progress" <?= $filters['status'] === 'in_progress' ? 'selected' : '' ?>>In Progress</option>
                        <option value="review" <?= $filters['status'] === 'review' ? 'selected' : '' ?>>Review</option>
                        <option value="done" <?= $filters['status'] === 'done' ? 'selected' : '' ?>>Done</option>
                    </select>
                </div>

                <div class="col-md-2">
                    <select name="priority" class="form-select" onchange="this.form.submit()">
                        <option value="">All Priority</option>
                        <option value="urgent" <?= $filters['priority'] === 'urgent' ? 'selected' : '' ?>>Urgent</option>
                        <option value="high" <?= $filters['priority'] === 'high' ? 'selected' : '' ?>>High</option>
                        <option value="normal" <?= $filters['priority'] === 'normal' ? 'selected' : '' ?>>Normal</option>
                        <option value="low" <?= $filters['priority'] === 'low' ? 'selected' : '' ?>>Low</option>
                    </select>
                </div>

                <div class="col-md-3">
                    <input type="text" name="search" class="form-control"
                           placeholder="Search tasks..."
                           value="<?= esc($filters['search'] ?? '') ?>">
                </div>

                <div class="col-md-2">
                    <button type="submit" class="btn btn-primary">
                        <i class="fas fa-search"></i> Search
                    </button>
                    <a href="<?= site_url('tasks') ?>" class="btn btn-outline-secondary">
                        <i class="fas fa-times"></i>
                    </a>
                </div>
            </form>
        </div>
    </div>

    <!-- Statistics -->
    <div class="row mb-4">
        <div class="col-md-2">
            <div class="card text-center">
                <div class="card-body">
                    <h3><?= $statistics['total'] ?></h3>
                    <small class="text-muted">Total Tasks</small>
                </div>
            </div>
        </div>
        <div class="col-md-2">
            <div class="card text-center">
                <div class="card-body">
                    <h3 class="text-primary"><?= $statistics['by_status']['in_progress'] ?? 0 ?></h3>
                    <small class="text-muted">In Progress</small>
                </div>
            </div>
        </div>
        <div class="col-md-2">
            <div class="card text-center">
                <div class="card-body">
                    <h3 class="text-danger"><?= $statistics['overdue'] ?></h3>
                    <small class="text-muted">Overdue</small>
                </div>
            </div>
        </div>
        <div class="col-md-2">
            <div class="card text-center">
                <div class="card-body">
                    <h3 class="text-warning"><?= $statistics['due_soon'] ?></h3>
                    <small class="text-muted">Due Soon</small>
                </div>
            </div>
        </div>
        <div class="col-md-2">
            <div class="card text-center">
                <div class="card-body">
                    <h3 class="text-success"><?= $statistics['completed_this_week'] ?></h3>
                    <small class="text-muted">Completed This Week</small>
                </div>
            </div>
        </div>
        <div class="col-md-2">
            <div class="card text-center">
                <div class="card-body">
                    <h3><?= $statistics['average_completion_time'] ?></h3>
                    <small class="text-muted">Avg Days to Complete</small>
                </div>
            </div>
        </div>
    </div>

    <?php if ($view === 'kanban'): ?>
        <!-- Kanban Board -->
        <div class="kanban-board">
            <div class="row">
                <?php foreach (['todo' => 'To Do', 'in_progress' => 'In Progress', 'review' => 'Review', 'done' => 'Done'] as $status => $label): ?>
                    <div class="col-md-3">
                        <div class="kanban-column" data-status="<?= $status ?>">
                            <div class="kanban-header">
                                <h5><?= $label ?></h5>
                                <span class="badge bg-secondary"><?= count($tasks[$status] ?? []) ?></span>
                            </div>
                            <div class="kanban-body" id="column-<?= $status ?>">
                                <?php foreach ($tasks[$status] ?? [] as $task): ?>
                                    <?= view('tasks/_task_card', ['task' => $task]) ?>
                                <?php endforeach; ?>
                            </div>
                        </div>
                    </div>
                <?php endforeach; ?>
            </div>
        </div>
    <?php else: ?>
        <!-- List View -->
        <div class="card">
            <div class="table-responsive">
                <table class="table table-hover">
                    <thead>
                        <tr>
                            <th width="30">
                                <input type="checkbox" class="form-check-input" id="selectAll">
                            </th>
                            <th>Title</th>
                            <th>Project</th>
                            <th>Assigned To</th>
                            <th>Priority</th>
                            <th>Status</th>
                            <th>Due Date</th>
                            <th>Progress</th>
                            <th width="100">Actions</th>
                        </tr>
                    </thead>
                    <tbody>
                        <?php foreach ($tasks as $task): ?>
                            <tr>
                                <td>
                                    <input type="checkbox" class="form-check-input task-select"
                                           value="<?= $task['id'] ?>">
                                </td>
                                <td>
                                    <a href="<?= site_url('tasks/' . $task['id']) ?>">
                                        <?= esc($task['title']) ?>
                                    </a>
                                    <?php if ($task['description']): ?>
                                        <br>
                                        <small class="text-muted">
                                            <?= character_limiter(esc($task['description']), 50) ?>
                                        </small>
                                    <?php endif; ?>
                                </td>
                                <td>
                                    <span class="badge" style="background-color: <?= $task['project_color'] ?>">
                                        <?= esc($task['project_name']) ?>
                                    </span>
                                </td>
                                <td>
                                    <?php if ($task['assigned_to']): ?>
                                        <div class="d-flex align-items-center">
                                            <img src="<?= avatar_url($task) ?>"
                                                 class="rounded-circle me-2"
                                                 width="25" height="25">
                                            <?= esc($task['assigned_first_name'] . ' ' . $task['assigned_last_name']) ?>
                                        </div>
                                    <?php else: ?>
                                        <span class="text-muted">Unassigned</span>
                                    <?php endif; ?>
                                </td>
                                <td><?= priority_badge($task['priority']) ?></td>
                                <td><?= status_badge($task['status']) ?></td>
                                <td>
                                    <?php if ($task['due_date']): ?>
                                        <?php
                                        $dueDate = strtotime($task['due_date']);
                                        $today = strtotime(date('Y-m-d'));
                                        $daysDiff = ($dueDate - $today) / 86400;
                                        ?>
                                        <span class="<?= $daysDiff < 0 ? 'text-danger' : ($daysDiff <= 3 ? 'text-warning' : '') ?>">
                                            <?= format_date($task['due_date']) ?>
                                            <?php if ($daysDiff < 0): ?>
                                                <br><small>(<?= abs($daysDiff) ?> days overdue)</small>
                                            <?php elseif ($daysDiff <= 3): ?>
                                                <br><small>(<?= $daysDiff ?> days left)</small>
                                            <?php endif; ?>
                                        </span>
                                    <?php endif; ?>
                                </td>
                                <td>
                                    <div class="progress" style="height: 20px;">
                                        <div class="progress-bar"
                                             style="width: <?= $task['progress'] ?>%">
                                            <?= $task['progress'] ?>%
                                        </div>
                                    </div>
                                </td>
                                <td>
                                    <div class="btn-group btn-group-sm">
                                        <a href="<?= site_url('tasks/' . $task['id']) ?>"
                                           class="btn btn-outline-primary"
                                           title="View">
                                            <i class="fas fa-eye"></i>
                                        </a>
                                        <a href="<?= site_url('tasks/' . $task['id'] . '/edit') ?>"
                                           class="btn btn-outline-primary"
                                           title="Edit">
                                            <i class="fas fa-edit"></i>
                                        </a>
                                    </div>
                                </td>
                            </tr>
                        <?php endforeach; ?>
                    </tbody>
                </table>
            </div>
        </div>
    <?php endif; ?>
</div>

<!-- Task Card Template -->
<?= view('tasks/_task_card_template') ?>

<style>
.kanban-board {
    overflow-x: auto;
}

.kanban-column {
    background: #f8f9fa;
    border-radius: 8px;
    padding: 10px;
    min-height: 500px;
}

.kanban-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 15px;
    padding: 10px;
    background: white;
    border-radius: 5px;
}

.kanban-body {
    min-height: 400px;
}

.task-card {
    background: white;
    border-radius: 5px;
    padding: 12px;
    margin-bottom: 10px;
    cursor: move;
    transition: all 0.3s;
    border-left: 4px solid transparent;
}

.task-card:hover {
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    transform: translateY(-2px);
}

.task-card.priority-urgent {
    border-left-color: #dc3545;
}

.task-card.priority-high {
    border-left-color: #fd7e14;
}

.task-card.priority-normal {
    border-left-color: #6c757d;
}

.task-card.priority-low {
    border-left-color: #17a2b8;
}

.task-card.dragging {
    opacity: 0.5;
}

.kanban-column.drag-over {
    background-color: #e9ecef;
}
</style>

<script>
// Drag and drop functionality
document.addEventListener('DOMContentLoaded', function() {
    if (document.querySelector('.kanban-board')) {
        initKanbanDragDrop();
    }
});

function initKanbanDragDrop() {
    const tasks = document.querySelectorAll('.task-card');
    const columns = document.querySelectorAll('.kanban-body');

    tasks.forEach(task => {
        task.addEventListener('dragstart', handleDragStart);
        task.addEventListener('dragend', handleDragEnd);
    });

    columns.forEach(column => {
        column.addEventListener('dragover', handleDragOver);
        column.addEventListener('drop', handleDrop);
        column.addEventListener('dragleave', handleDragLeave);
    });
}

let draggedElement = null;

function handleDragStart(e) {
    draggedElement = this;
    this.classList.add('dragging');
    e.dataTransfer.effectAllowed = 'move';
}

function handleDragEnd(e) {
    this.classList.remove('dragging');

    // Remove drag-over class from all columns
    document.querySelectorAll('.kanban-column').forEach(col => {
        col.classList.remove('drag-over');
    });
}

function handleDragOver(e) {
    if (e.preventDefault) {
        e.preventDefault();
    }

    e.dataTransfer.dropEffect = 'move';

    const column = this.closest('.kanban-column');
    column.classList.add('drag-over');

    const afterElement = getDragAfterElement(this, e.clientY);
    if (afterElement == null) {
        this.appendChild(draggedElement);
    } else {
        this.insertBefore(draggedElement, afterElement);
    }

    return false;
}

function handleDrop(e) {
    if (e.stopPropagation) {
        e.stopPropagation();
    }

    const column = this.closest('.kanban-column');
    const newStatus = column.dataset.status;
    const taskId = draggedElement.dataset.taskId;
    const position = [...this.children].indexOf(draggedElement);

    // Update task position via AJAX
    fetch(`/tasks/${taskId}/position`, {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'X-Requested-With': 'XMLHttpRequest',
            'X-CSRF-TOKEN': document.querySelector('[name="csrf_token"]').value
        },
        body: JSON.stringify({
            status: newStatus,
            position: position
        })
    })
    .then(response => response.json())
    .then(data => {
        if (data.success) {
            // Update card status indicator if needed
            updateCardStatus(draggedElement, newStatus);
        }
    })
    .catch(error => {
        console.error('Error:', error);
        location.reload(); // Reload on error to restore correct state
    });

    return false;
}

function handleDragLeave(e) {
    const column = this.closest('.kanban-column');
    column.classList.remove('drag-over');
}

function getDragAfterElement(container, y) {
    const draggableElements = [...container.querySelectorAll('.task-card:not(.dragging)')];

    return draggableElements.reduce((closest, child) => {
        const box = child.getBoundingClientRect();
        const offset = y - box.top - box.height / 2;

        if (offset < 0 && offset > closest.offset) {
            return { offset: offset, element: child };
        } else {
            return closest;
        }
    }, { offset: Number.NEGATIVE_INFINITY }).element;
}

function updateCardStatus(card, status) {
    // Update visual indicators based on new status
    if (status === 'done') {
        card.style.opacity = '0.7';
    } else {
        card.style.opacity = '1';
    }
}

// Bulk actions
document.getElementById('selectAll')?.addEventListener('change', function() {
    document.querySelectorAll('.task-select').forEach(checkbox => {
        checkbox.checked = this.checked;
    });
});

// Quick status update
function quickUpdateStatus(taskId, status) {
    fetch(`/tasks/${taskId}/status`, {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'X-Requested-With': 'XMLHttpRequest',
            'X-CSRF-TOKEN': document.querySelector('[name="csrf_token"]').value
        },
        body: JSON.stringify({ status: status })
    })
    .then(response => response.json())
    .then(data => {
        if (data.success) {
            location.reload();
        }
    });
}
</script>
<?= $this->endSection() ?>

<!-- app/Views/tasks/_task_card.php -->
<div class="task-card priority-<?= $task['priority'] ?>"
     data-task-id="<?= $task['id'] ?>"
     draggable="true">

    <div class="d-flex justify-content-between align-items-start mb-2">
        <h6 class="mb-0">
            <a href="<?= site_url('tasks/' . $task['id']) ?>"
               class="text-decoration-none text-dark">
                <?= esc($task['title']) ?>
            </a>
        </h6>
        <div class="dropdown">
            <button class="btn btn-sm" data-bs-toggle="dropdown">
                <i class="fas fa-ellipsis-v"></i>
            </button>
            <ul class="dropdown-menu">
                <li><a class="dropdown-item" href="<?= site_url('tasks/' . $task['id'] . '/edit') ?>">
                    <i class="fas fa-edit"></i> Edit
                </a></li>
                <li><a class="dropdown-item" href="#" onclick="quickUpdateStatus(<?= $task['id'] ?>, 'done')">
                    <i class="fas fa-check"></i> Mark as Done
                </a></li>
                <li><hr class="dropdown-divider"></li>
                <li><a class="dropdown-item text-danger" href="#" onclick="deleteTask(<?= $task['id'] ?>)">
                    <i class="fas fa-trash"></i> Delete
                </a></li>
            </ul>
        </div>
    </div>

    <?php if ($task['description']): ?>
        <p class="small text-muted mb-2">
            <?= character_limiter(esc($task['description']), 100) ?>
        </p>
    <?php endif; ?>

    <div class="task-meta">
        <!-- Project badge -->
        <span class="badge badge-sm" style="background-color: <?= $task['project_color'] ?>">
            <?= esc($task['project_name']) ?>
        </span>

        <!-- Priority -->
        <?= priority_badge($task['priority']) ?>

        <!-- Due date -->
        <?php if ($task['due_date']): ?>
            <?php
            $dueDate = strtotime($task['due_date']);
            $today = strtotime(date('Y-m-d'));
            $daysDiff = ($dueDate - $today) / 86400;
            ?>
            <span class="badge <?= $daysDiff < 0 ? 'bg-danger' : ($daysDiff <= 3 ? 'bg-warning' : 'bg-secondary') ?>">
                <i class="far fa-calendar"></i>
                <?= format_date($task['due_date'], 'M d') ?>
            </span>
        <?php endif; ?>

        <!-- Checklist progress -->
        <?php if ($task['checklist']): ?>
            <?php
            $checklist = json_decode($task['checklist'], true);
            $completed = count(array_filter($checklist, fn($item) => $item['completed']));
            $total = count($checklist);
            ?>
            <span class="badge bg-info">
                <i class="fas fa-check-square"></i>
                <?= $completed ?>/<?= $total ?>
            </span>
        <?php endif; ?>

        <!-- Comments count -->
        <?php if ($task['comment_count'] > 0): ?>
            <span class="badge bg-secondary">
                <i class="far fa-comment"></i>
                <?= $task['comment_count'] ?>
            </span>
        <?php endif; ?>

        <!-- Attachments -->
        <?php if ($task['attachments']): ?>
            <span class="badge bg-secondary">
                <i class="fas fa-paperclip"></i>
            </span>
        <?php endif; ?>
    </div>

    <!-- Assigned user -->
    <?php if ($task['assigned_to']): ?>
        <div class="mt-2 pt-2 border-top">
            <div class="d-flex align-items-center">
                <img src="<?= avatar_url($task) ?>"
                     class="rounded-circle me-2"
                     width="20" height="20"
                     title="<?= esc($task['assigned_first_name'] . ' ' . $task['assigned_last_name']) ?>">
                <small class="text-muted">
                    <?= esc($task['assigned_first_name'] . ' ' . $task['assigned_last_name']) ?>
                </small>
            </div>
        </div>
    <?php endif; ?>

    <!-- Progress bar -->
    <?php if ($task['progress'] > 0): ?>
        <div class="progress mt-2" style="height: 5px;">
            <div class="progress-bar" style="width: <?= $task['progress'] ?>%"></div>
        </div>
    <?php endif; ?>
</div>
```

## Task Service Layer

Create a service to handle complex task operations:

```php
<?php
// app/Services/TaskService.php
namespace App\Services;

use App\Models\TaskModel;
use App\Models\NotificationModel;
use App\Models\ActivityLogModel;
use App\Models\CommentModel;

class TaskService
{
    protected $taskModel;
    protected $notificationModel;
    protected $activityModel;
    protected $commentModel;

    public function __construct()
    {
        $this->taskModel = new TaskModel();
        $this->notificationModel = new NotificationModel();
        $this->activityModel = new ActivityLogModel();
        $this->commentModel = new CommentModel();
    }

    /**
     * Check if user can view task
     */
    public function canViewTask($task, $user)
    {
        // Admin can view all
        if ($user['role'] === 'admin') {
            return true;
        }

        // Created by user
        if ($task['created_by'] == $user['id']) {
            return true;
        }

        // Assigned to user
        if ($task['assigned_to'] == $user['id']) {
            return true;
        }

        // User is project member
        $projectModel = new \App\Models\ProjectModel();
        return $projectModel->isProjectMember($task['project_id'], $user['id']);
    }

    /**
     * Check if user can edit task
     */
    public function canEditTask($task, $user)
    {
        // Admin can edit all
        if ($user['role'] === 'admin') {
            return true;
        }

        // Created by user
        if ($task['created_by'] == $user['id']) {
            return true;
        }

        // Assigned to user
        if ($task['assigned_to'] == $user['id']) {
            return true;
        }

        // Manager role in project
        if ($user['role'] === 'manager') {
            $projectModel = new \App\Models\ProjectModel();
            return $projectModel->isProjectMember($task['project_id'], $user['id']);
        }

        return false;
    }

    /**
     * Check if user can delete task
     */
    public function canDeleteTask($task, $user)
    {
        // Admin can delete all
        if ($user['role'] === 'admin') {
            return true;
        }

        // Created by user
        if ($task['created_by'] == $user['id']) {
            return true;
        }

        // Manager role in project
        if ($user['role'] === 'manager') {
            $projectModel = new \App\Models\ProjectModel();
            return $projectModel->isProjectMember($task['project_id'], $user['id']);
        }

        return false;
    }

    /**
     * Create task with dependencies
     */
    public function createTask($data, $userId)
    {
        $db = \Config\Database::connect();
        $db->transStart();

        try {
            // Create main task
            $taskData = [
                'title' => $data['title'],
                'description' => $data['description'] ?? '',
                'project_id' => $data['project_id'],
                'assigned_to' => $data['assigned_to'] ?? null,
                'created_by' => $userId,
                'status' => $data['status'] ?? 'todo',
                'priority' => $data['priority'] ?? 'normal',
                'due_date' => $data['due_date'] ?? null,
                'start_date' => $data['start_date'] ?? null,
                'estimated_hours' => $data['estimated_hours'] ?? null,
                'tags' => isset($data['tags']) ? json_encode($data['tags']) : null
            ];

            $taskId = $this->taskModel->insert($taskData);

            if (!$taskId) {
                throw new \Exception('Failed to create task');
            }

            // Create subtasks if provided
            if (!empty($data['subtasks'])) {
                foreach ($data['subtasks'] as $subtask) {
                    $this->taskModel->insert([
                        'title' => $subtask,
                        'project_id' => $data['project_id'],
                        'parent_task_id' => $taskId,
                        'created_by' => $userId,
                        'status' => 'todo'
                    ]);
                }
            }

            // Add watchers
            if (!empty($data['watchers'])) {
                $this->addWatchers($taskId, $data['watchers']);
            }

            // Send notifications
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
     * Duplicate task
     */
    public function duplicateTask($taskId, $userId)
    {
        $task = $this->taskModel->find($taskId);

        if (!$task) {
            return false;
        }

        // Remove unique fields
        unset($task['id'], $task['created_at'], $task['updated_at'], $task['completed_at']);

        // Reset status and progress
        $task['title'] = 'Copy of ' . $task['title'];
        $task['status'] = 'todo';
        $task['progress'] = 0;
        $task['created_by'] = $userId;

        return $this->taskModel->insert($task);
    }

    /**
     * Bulk update tasks
     */
    public function bulkUpdate($taskIds, $data, $userId)
    {
        $db = \Config\Database::connect();
        $db->transStart();

        $updated = 0;

        foreach ($taskIds as $taskId) {
            $task = $this->taskModel->find($taskId);

            if (!$task || !$this->canEditTask($task, ['id' => $userId])) {
                continue;
            }

            $this->taskModel->update($taskId, $data);
            $updated++;

            // Log activity
            $this->activityModel->log(
                $userId,
                'task_bulk_updated',
                'tasks',
                $taskId,
                "Bulk updated task"
            );
        }

        $db->transComplete();

        return $updated;
    }

    /**
     * Calculate task progress based on checklist
     */
    public function calculateProgress($checklist)
    {
        if (empty($checklist)) {
            return 0;
        }

        $total = count($checklist);
        $completed = count(array_filter($checklist, fn($item) => $item['completed'] ?? false));

        return $total > 0 ? round(($completed / $total) * 100) : 0;
    }

    /**
     * Get task timeline
     */
    public function getTaskTimeline($taskId)
    {
        $timeline = [];

        // Get task activities
        $activities = $this->activityModel
            ->where('subject_type', 'tasks')
            ->where('subject_id', $taskId)
            ->orderBy('created_at', 'DESC')
            ->findAll();

        foreach ($activities as $activity) {
            $timeline[] = [
                'type' => 'activity',
                'data' => $activity,
                'timestamp' => $activity['created_at']
            ];
        }

        // Get comments
        $comments = $this->commentModel
            ->where('task_id', $taskId)
            ->orderBy('created_at', 'DESC')
            ->findAll();

        foreach ($comments as $comment) {
            $timeline[] = [
                'type' => 'comment',
                'data' => $comment,
                'timestamp' => $comment['created_at']
            ];
        }

        // Sort timeline by timestamp
        usort($timeline, function($a, $b) {
            return strtotime($b['timestamp']) - strtotime($a['timestamp']);
        });

        return $timeline;
    }

    /**
     * Process recurring tasks
     */
    public function processRecurringTasks()
    {
        $tasks = $this->taskModel
            ->where('is_recurring', 1)
            ->where('status', 'done')
            ->findAll();

        $created = 0;

        foreach ($tasks as $task) {
            $pattern = json_decode($task['recurring_pattern'], true);

            // Check if it's time to create new instance
            if ($this->shouldCreateRecurringInstance($task, $pattern)) {
                if ($this->taskModel->createRecurringInstance($task['id'])) {
                    $created++;
                }
            }
        }

        return $created;
    }

    /**
     * Check if recurring instance should be created
     */
    protected function shouldCreateRecurringInstance($task, $pattern)
    {
        if (!$task['completed_at']) {
            return false;
        }

        $completedTime = strtotime($task['completed_at']);
        $now = time();

        switch ($pattern['frequency']) {
            case 'daily':
                $nextTime = strtotime("+{$pattern['interval']} days", $completedTime);
                break;
            case 'weekly':
                $nextTime = strtotime("+{$pattern['interval']} weeks", $completedTime);
                break;
            case 'monthly':
                $nextTime = strtotime("+{$pattern['interval']} months", $completedTime);
                break;
            default:
                return false;
        }

        return $now >= $nextTime;
    }

    /**
     * Send task reminders
     */
    public function sendTaskReminders()
    {
        // Get tasks due tomorrow
        $tomorrow = date('Y-m-d', strtotime('+1 day'));

        $tasks = $this->taskModel
            ->where('due_date', $tomorrow)
            ->where('status !=', 'done')
            ->where('status !=', 'cancelled')
            ->where('assigned_to IS NOT NULL')
            ->findAll();

        foreach ($tasks as $task) {
            $this->notificationModel->create(
                $task['assigned_to'],
                'task_due_soon',
                [
                    'task_id' => $task['id'],
                    'task_title' => $task['title'],
                    'due_date' => $task['due_date']
                ]
            );
        }

        return count($tasks);
    }
}
```

## Summary

We've built a comprehensive task management system for GetItDone that includes:

- Complete CRUD operations for tasks
- Kanban board with drag-and-drop functionality
- Task status workflow (Todo, In Progress, Review, Done)
- Priority levels and due date tracking
- Task assignment and notifications
- Subtasks and dependencies
- Checklists with progress tracking
- Comments and activity timeline
- Recurring tasks
- Bulk operations
- Advanced filtering and search
- Multiple view modes (Kanban, List, Calendar)
- Real-time updates with AJAX
- Task statistics and analytics

Key features implemented:
- Intuitive drag-and-drop interface
- Smart task organization
- Comprehensive permission system
- Activity tracking and audit trail
- Automated notifications
- Progress visualization
- Overdue task alerts
- Team collaboration features

The task system is the heart of GetItDone, providing users with powerful tools to manage their work efficiently. Next, we'll add project and team collaboration features!