# Chapter 24: Project and Team Collaboration

Welcome to the heart of collaborative work in GetItDone! This chapter transforms our task management system into a full-featured project collaboration platform. We'll build comprehensive project management, team formation, role-based permissions, and collaboration features that enable teams to work together effectively.

## Understanding Project-Based Work

In real-world applications, tasks rarely exist in isolation. They're organized into projects, assigned to team members, and tracked through various stages. Our system needs to support:

- **Project Organization**: Grouping related tasks
- **Team Management**: Inviting members and assigning roles
- **Access Control**: Ensuring users see only what they should
- **Collaboration Tools**: Comments, mentions, and activity tracking
- **Project Templates**: Reusable project structures

## Database Schema for Projects and Teams

Let's start with our database migrations:

```php
<?php
// app/Database/Migrations/2024_01_24_create_projects_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateProjectsTable extends Migration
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
            'name' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
            ],
            'slug' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
            ],
            'description' => [
                'type' => 'TEXT',
                'null' => true,
            ],
            'owner_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
            ],
            'team_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
                'null' => true,
            ],
            'status' => [
                'type' => 'ENUM',
                'constraint' => ['planning', 'active', 'on_hold', 'completed', 'archived'],
                'default' => 'planning',
            ],
            'visibility' => [
                'type' => 'ENUM',
                'constraint' => ['private', 'team', 'public'],
                'default' => 'private',
            ],
            'start_date' => [
                'type' => 'DATE',
                'null' => true,
            ],
            'end_date' => [
                'type' => 'DATE',
                'null' => true,
            ],
            'budget' => [
                'type' => 'DECIMAL',
                'constraint' => '10,2',
                'null' => true,
            ],
            'settings' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'metadata' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'created_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
            'updated_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
            'deleted_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
        ]);

        $this->forge->addPrimaryKey('id');
        $this->forge->addUniqueKey('slug');
        $this->forge->addKey('owner_id');
        $this->forge->addKey('team_id');
        $this->forge->addKey('status');
        $this->forge->addKey('visibility');
        $this->forge->addKey(['start_date', 'end_date']);
        $this->forge->createTable('projects');
    }

    public function down()
    {
        $this->forge->dropTable('projects');
    }
}
```

Now for teams:

```php
<?php
// app/Database/Migrations/2024_01_24_create_teams_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateTeamsTable extends Migration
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
            'name' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
            ],
            'slug' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
            ],
            'description' => [
                'type' => 'TEXT',
                'null' => true,
            ],
            'owner_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
            ],
            'avatar_url' => [
                'type' => 'VARCHAR',
                'constraint' => 500,
                'null' => true,
            ],
            'settings' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'billing_info' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'subscription_status' => [
                'type' => 'ENUM',
                'constraint' => ['free', 'basic', 'pro', 'enterprise'],
                'default' => 'free',
            ],
            'max_members' => [
                'type' => 'INT',
                'constraint' => 11,
                'default' => 5,
            ],
            'created_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
            'updated_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
            'deleted_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
        ]);

        $this->forge->addPrimaryKey('id');
        $this->forge->addUniqueKey('slug');
        $this->forge->addKey('owner_id');
        $this->forge->createTable('teams');
    }

    public function down()
    {
        $this->forge->dropTable('teams');
    }
}
```

Team members junction table:

```php
<?php
// app/Database/Migrations/2024_01_24_create_team_members_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateTeamMembersTable extends Migration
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
            'team_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
            ],
            'user_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
            ],
            'role' => [
                'type' => 'ENUM',
                'constraint' => ['owner', 'admin', 'member', 'viewer'],
                'default' => 'member',
            ],
            'permissions' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'joined_at' => [
                'type' => 'DATETIME',
            ],
            'invited_by' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
                'null' => true,
            ],
            'invite_token' => [
                'type' => 'VARCHAR',
                'constraint' => 100,
                'null' => true,
            ],
            'invite_accepted' => [
                'type' => 'BOOLEAN',
                'default' => false,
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
        $this->forge->addUniqueKey(['team_id', 'user_id']);
        $this->forge->addKey('user_id');
        $this->forge->addKey('role');
        $this->forge->addKey('invite_token');
        $this->forge->createTable('team_members');
    }

    public function down()
    {
        $this->forge->dropTable('team_members');
    }
}
```

Project members for project-specific permissions:

```php
<?php
// app/Database/Migrations/2024_01_24_create_project_members_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateProjectMembersTable extends Migration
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
            'project_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
            ],
            'user_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
            ],
            'role' => [
                'type' => 'ENUM',
                'constraint' => ['manager', 'developer', 'designer', 'tester', 'viewer'],
                'default' => 'developer',
            ],
            'permissions' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'hourly_rate' => [
                'type' => 'DECIMAL',
                'constraint' => '8,2',
                'null' => true,
            ],
            'hours_allocated' => [
                'type' => 'DECIMAL',
                'constraint' => '8,2',
                'null' => true,
            ],
            'joined_at' => [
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
        $this->forge->addUniqueKey(['project_id', 'user_id']);
        $this->forge->addKey('user_id');
        $this->forge->addKey('role');
        $this->forge->createTable('project_members');
    }

    public function down()
    {
        $this->forge->dropTable('project_members');
    }
}
```

Project templates:

```php
<?php
// app/Database/Migrations/2024_01_24_create_project_templates_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateProjectTemplatesTable extends Migration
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
            'name' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
            ],
            'slug' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
            ],
            'description' => [
                'type' => 'TEXT',
                'null' => true,
            ],
            'category' => [
                'type' => 'VARCHAR',
                'constraint' => 100,
            ],
            'icon' => [
                'type' => 'VARCHAR',
                'constraint' => 100,
                'null' => true,
            ],
            'structure' => [
                'type' => 'JSON',
            ],
            'default_settings' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'is_public' => [
                'type' => 'BOOLEAN',
                'default' => false,
            ],
            'created_by' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
            ],
            'usage_count' => [
                'type' => 'INT',
                'constraint' => 11,
                'default' => 0,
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
        $this->forge->addUniqueKey('slug');
        $this->forge->addKey('category');
        $this->forge->addKey('is_public');
        $this->forge->addKey('created_by');
        $this->forge->createTable('project_templates');
    }

    public function down()
    {
        $this->forge->dropTable('project_templates');
    }
}
```

## Project Model

Let's create a comprehensive project model:

```php
<?php
// app/Models/ProjectModel.php

namespace App\Models;

use CodeIgniter\Model;

class ProjectModel extends Model
{
    protected $table = 'projects';
    protected $primaryKey = 'id';
    protected $returnType = 'array';
    protected $useSoftDeletes = true;

    protected $allowedFields = [
        'name', 'slug', 'description', 'owner_id', 'team_id',
        'status', 'visibility', 'start_date', 'end_date',
        'budget', 'settings', 'metadata'
    ];

    protected $useTimestamps = true;
    protected $createdField = 'created_at';
    protected $updatedField = 'updated_at';
    protected $deletedField = 'deleted_at';

    protected $validationRules = [
        'name' => 'required|min_length[3]|max_length[255]',
        'slug' => 'required|alpha_dash|is_unique[projects.slug,id,{id}]',
        'owner_id' => 'required|is_natural_no_zero',
        'status' => 'in_list[planning,active,on_hold,completed,archived]',
        'visibility' => 'in_list[private,team,public]',
        'start_date' => 'valid_date[Y-m-d]',
        'end_date' => 'valid_date[Y-m-d]|date_greater_than[start_date]',
        'budget' => 'decimal|greater_than_equal_to[0]'
    ];

    protected $validationMessages = [
        'name' => [
            'required' => 'Project name is required',
            'min_length' => 'Project name must be at least 3 characters',
            'max_length' => 'Project name cannot exceed 255 characters'
        ],
        'slug' => [
            'required' => 'Project slug is required',
            'alpha_dash' => 'Slug can only contain letters, numbers, dashes and underscores',
            'is_unique' => 'This slug is already taken'
        ],
        'end_date' => [
            'date_greater_than' => 'End date must be after start date'
        ]
    ];

    protected $beforeInsert = ['generateSlug', 'setDefaultSettings'];
    protected $beforeUpdate = ['updateSlug'];
    protected $afterInsert = ['createProjectStructure', 'logProjectCreation'];
    protected $afterUpdate = ['syncTaskDates', 'notifyTeamOfChanges'];

    /**
     * Generate unique slug for project
     */
    protected function generateSlug(array $data)
    {
        if (!isset($data['data']['slug']) && isset($data['data']['name'])) {
            $slug = url_title($data['data']['name'], '-', true);
            $count = 0;
            $originalSlug = $slug;

            while ($this->where('slug', $slug)->first()) {
                $count++;
                $slug = $originalSlug . '-' . $count;
            }

            $data['data']['slug'] = $slug;
        }

        return $data;
    }

    /**
     * Update slug if name changed
     */
    protected function updateSlug(array $data)
    {
        if (isset($data['data']['name']) && !isset($data['data']['slug'])) {
            $data['data']['slug'] = url_title($data['data']['name'], '-', true);
        }

        return $data;
    }

    /**
     * Set default project settings
     */
    protected function setDefaultSettings(array $data)
    {
        if (!isset($data['data']['settings'])) {
            $data['data']['settings'] = json_encode([
                'task_prefix' => 'TASK',
                'allow_comments' => true,
                'allow_attachments' => true,
                'notification_settings' => [
                    'new_task' => true,
                    'task_completed' => true,
                    'task_assigned' => true,
                    'comment_added' => true,
                    'member_joined' => true
                ],
                'workflow' => [
                    'statuses' => ['todo', 'in_progress', 'review', 'done'],
                    'require_review' => false,
                    'auto_assign' => false
                ],
                'integrations' => []
            ]);
        } elseif (is_array($data['data']['settings'])) {
            $data['data']['settings'] = json_encode($data['data']['settings']);
        }

        if (isset($data['data']['metadata']) && is_array($data['data']['metadata'])) {
            $data['data']['metadata'] = json_encode($data['data']['metadata']);
        }

        return $data;
    }

    /**
     * Create default project structure
     */
    protected function createProjectStructure(array $data)
    {
        if (isset($data['id'])) {
            $projectId = $data['id'];

            // Add owner as first project member
            $projectMemberModel = new ProjectMemberModel();
            $projectMemberModel->insert([
                'project_id' => $projectId,
                'user_id' => $data['data']['owner_id'],
                'role' => 'manager',
                'joined_at' => date('Y-m-d H:i:s')
            ]);

            // Create default milestones if template used
            if (isset($data['data']['template_id'])) {
                $this->createFromTemplate($projectId, $data['data']['template_id']);
            }
        }

        return $data;
    }

    /**
     * Log project creation activity
     */
    protected function logProjectCreation(array $data)
    {
        if (isset($data['id'])) {
            $activityModel = new ActivityModel();
            $activityModel->insert([
                'user_id' => $data['data']['owner_id'],
                'type' => 'project_created',
                'entity_type' => 'project',
                'entity_id' => $data['id'],
                'description' => 'Created project: ' . $data['data']['name'],
                'metadata' => json_encode([
                    'project_name' => $data['data']['name'],
                    'visibility' => $data['data']['visibility'] ?? 'private'
                ])
            ]);
        }

        return $data;
    }

    /**
     * Sync task dates when project dates change
     */
    protected function syncTaskDates(array $data)
    {
        if (isset($data['id'][0]) &&
            (isset($data['data']['start_date']) || isset($data['data']['end_date']))) {

            $projectId = $data['id'][0];
            $project = $this->find($projectId);

            if ($project) {
                $taskModel = new TaskModel();

                // Update tasks that fall outside new project dates
                if (isset($data['data']['start_date'])) {
                    $taskModel->where('project_id', $projectId)
                              ->where('due_date <', $data['data']['start_date'])
                              ->set(['due_date' => $data['data']['start_date']])
                              ->update();
                }

                if (isset($data['data']['end_date'])) {
                    $taskModel->where('project_id', $projectId)
                              ->where('due_date >', $data['data']['end_date'])
                              ->set(['due_date' => $data['data']['end_date']])
                              ->update();
                }
            }
        }

        return $data;
    }

    /**
     * Notify team members of project changes
     */
    protected function notifyTeamOfChanges(array $data)
    {
        if (isset($data['id'][0])) {
            $projectId = $data['id'][0];

            // Check what changed
            $changes = [];
            if (isset($data['data']['status'])) {
                $changes[] = 'status';
            }
            if (isset($data['data']['start_date']) || isset($data['data']['end_date'])) {
                $changes[] = 'dates';
            }
            if (isset($data['data']['name'])) {
                $changes[] = 'name';
            }

            if (!empty($changes)) {
                $notificationService = new \App\Services\NotificationService();
                $members = $this->getProjectMembers($projectId);

                foreach ($members as $member) {
                    $notificationService->notify($member['user_id'], 'project_updated', [
                        'project_id' => $projectId,
                        'changes' => $changes
                    ]);
                }
            }
        }

        return $data;
    }

    /**
     * Get project with all related data
     */
    public function getProjectWithDetails($projectId, $userId = null)
    {
        $project = $this->find($projectId);

        if (!$project) {
            return null;
        }

        // Check access permission
        if ($userId && !$this->hasAccess($projectId, $userId)) {
            return null;
        }

        // Decode JSON fields
        $project['settings'] = json_decode($project['settings'], true);
        $project['metadata'] = json_decode($project['metadata'], true);

        // Get owner info
        $userModel = new UserModel();
        $project['owner'] = $userModel->select('id, username, email, avatar_url')
                                     ->find($project['owner_id']);

        // Get team info
        if ($project['team_id']) {
            $teamModel = new TeamModel();
            $project['team'] = $teamModel->find($project['team_id']);
        }

        // Get members
        $project['members'] = $this->getProjectMembers($projectId);

        // Get statistics
        $project['stats'] = $this->getProjectStats($projectId);

        // Get recent activity
        $activityModel = new ActivityModel();
        $project['recent_activity'] = $activityModel
            ->where('entity_type', 'project')
            ->where('entity_id', $projectId)
            ->orderBy('created_at', 'DESC')
            ->limit(10)
            ->find();

        return $project;
    }

    /**
     * Get project members with details
     */
    public function getProjectMembers($projectId)
    {
        $db = \Config\Database::connect();

        return $db->table('project_members pm')
            ->select('pm.*, u.username, u.email, u.avatar_url, u.full_name')
            ->join('users u', 'u.id = pm.user_id')
            ->where('pm.project_id', $projectId)
            ->get()
            ->getResultArray();
    }

    /**
     * Check if user has access to project
     */
    public function hasAccess($projectId, $userId)
    {
        $project = $this->select('owner_id, team_id, visibility')
                        ->find($projectId);

        if (!$project) {
            return false;
        }

        // Owner always has access
        if ($project['owner_id'] == $userId) {
            return true;
        }

        // Public projects are accessible to all
        if ($project['visibility'] === 'public') {
            return true;
        }

        // Check if user is project member
        $projectMemberModel = new ProjectMemberModel();
        if ($projectMemberModel->where('project_id', $projectId)
                               ->where('user_id', $userId)
                               ->first()) {
            return true;
        }

        // Check if user is team member for team projects
        if ($project['visibility'] === 'team' && $project['team_id']) {
            $teamMemberModel = new TeamMemberModel();
            if ($teamMemberModel->where('team_id', $project['team_id'])
                                ->where('user_id', $userId)
                                ->where('invite_accepted', true)
                                ->first()) {
                return true;
            }
        }

        return false;
    }

    /**
     * Get project statistics
     */
    public function getProjectStats($projectId)
    {
        $taskModel = new TaskModel();
        $db = \Config\Database::connect();

        $stats = [
            'total_tasks' => $taskModel->where('project_id', $projectId)->countAllResults(),
            'completed_tasks' => $taskModel->where('project_id', $projectId)
                                          ->where('status', 'completed')
                                          ->countAllResults(),
            'overdue_tasks' => $taskModel->where('project_id', $projectId)
                                        ->where('status !=', 'completed')
                                        ->where('due_date <', date('Y-m-d'))
                                        ->countAllResults(),
            'members_count' => $db->table('project_members')
                                 ->where('project_id', $projectId)
                                 ->countAllResults(),
            'comments_count' => $db->table('comments')
                                  ->where('entity_type', 'project')
                                  ->where('entity_id', $projectId)
                                  ->countAllResults()
        ];

        // Calculate progress percentage
        $stats['progress'] = $stats['total_tasks'] > 0
            ? round(($stats['completed_tasks'] / $stats['total_tasks']) * 100)
            : 0;

        // Get task distribution by status
        $stats['task_distribution'] = $db->table('tasks')
            ->select('status, COUNT(*) as count')
            ->where('project_id', $projectId)
            ->where('deleted_at', null)
            ->groupBy('status')
            ->get()
            ->getResultArray();

        // Get upcoming milestones
        $stats['upcoming_milestones'] = $db->table('milestones')
            ->where('project_id', $projectId)
            ->where('due_date >=', date('Y-m-d'))
            ->where('completed', false)
            ->orderBy('due_date', 'ASC')
            ->limit(3)
            ->get()
            ->getResultArray();

        return $stats;
    }

    /**
     * Get projects for user
     */
    public function getUserProjects($userId, $filters = [])
    {
        $builder = $this->select('projects.*,
                                 COUNT(DISTINCT t.id) as task_count,
                                 COUNT(DISTINCT pm.user_id) as member_count')
                       ->join('tasks t', 't.project_id = projects.id', 'left')
                       ->join('project_members pm', 'pm.project_id = projects.id', 'left')
                       ->groupBy('projects.id');

        // Get projects where user is owner or member
        $builder->groupStart()
                ->where('projects.owner_id', $userId)
                ->orWhere('pm.user_id', $userId)
                ->groupEnd();

        // Apply filters
        if (!empty($filters['status'])) {
            $builder->where('projects.status', $filters['status']);
        }

        if (!empty($filters['team_id'])) {
            $builder->where('projects.team_id', $filters['team_id']);
        }

        if (!empty($filters['search'])) {
            $builder->groupStart()
                    ->like('projects.name', $filters['search'])
                    ->orLike('projects.description', $filters['search'])
                    ->groupEnd();
        }

        // Sorting
        $sortField = $filters['sort_by'] ?? 'updated_at';
        $sortOrder = $filters['sort_order'] ?? 'DESC';
        $builder->orderBy("projects.$sortField", $sortOrder);

        return $builder->paginate($filters['per_page'] ?? 20);
    }

    /**
     * Create project from template
     */
    public function createFromTemplate($projectId, $templateId)
    {
        $templateModel = new ProjectTemplateModel();
        $template = $templateModel->find($templateId);

        if (!$template) {
            return false;
        }

        $structure = json_decode($template['structure'], true);

        // Create milestones
        if (isset($structure['milestones'])) {
            $milestoneModel = new MilestoneModel();
            foreach ($structure['milestones'] as $milestone) {
                $milestoneModel->insert([
                    'project_id' => $projectId,
                    'name' => $milestone['name'],
                    'description' => $milestone['description'] ?? null,
                    'due_date' => date('Y-m-d', strtotime('+' . $milestone['days_offset'] . ' days'))
                ]);
            }
        }

        // Create default task lists
        if (isset($structure['task_lists'])) {
            $taskListModel = new TaskListModel();
            $taskModel = new TaskModel();

            foreach ($structure['task_lists'] as $list) {
                $listId = $taskListModel->insert([
                    'project_id' => $projectId,
                    'name' => $list['name'],
                    'position' => $list['position'] ?? 0
                ]);

                // Create tasks in list
                if (isset($list['tasks'])) {
                    foreach ($list['tasks'] as $task) {
                        $taskModel->insert([
                            'project_id' => $projectId,
                            'task_list_id' => $listId,
                            'title' => $task['title'],
                            'description' => $task['description'] ?? null,
                            'priority' => $task['priority'] ?? 'medium',
                            'estimated_hours' => $task['estimated_hours'] ?? null
                        ]);
                    }
                }
            }
        }

        // Update template usage count
        $templateModel->increment('usage_count', 1, ['id' => $templateId]);

        return true;
    }

    /**
     * Clone existing project
     */
    public function cloneProject($projectId, $newName, $userId)
    {
        $project = $this->find($projectId);

        if (!$project || !$this->hasAccess($projectId, $userId)) {
            return false;
        }

        // Prepare new project data
        unset($project['id'], $project['created_at'], $project['updated_at'], $project['deleted_at']);
        $project['name'] = $newName;
        $project['slug'] = url_title($newName, '-', true);
        $project['owner_id'] = $userId;
        $project['status'] = 'planning';

        // Create new project
        $newProjectId = $this->insert($project);

        if ($newProjectId) {
            // Clone task lists and tasks
            $db = \Config\Database::connect();
            $taskLists = $db->table('task_lists')
                           ->where('project_id', $projectId)
                           ->get()
                           ->getResultArray();

            foreach ($taskLists as $list) {
                $oldListId = $list['id'];
                unset($list['id'], $list['created_at'], $list['updated_at']);
                $list['project_id'] = $newProjectId;

                $newListId = $db->table('task_lists')->insert($list);

                // Clone tasks in this list
                $tasks = $db->table('tasks')
                           ->where('task_list_id', $oldListId)
                           ->get()
                           ->getResultArray();

                foreach ($tasks as $task) {
                    unset($task['id'], $task['created_at'], $task['updated_at'], $task['deleted_at']);
                    $task['project_id'] = $newProjectId;
                    $task['task_list_id'] = $newListId;
                    $task['status'] = 'todo';
                    $task['assigned_to'] = null;

                    $db->table('tasks')->insert($task);
                }
            }

            return $newProjectId;
        }

        return false;
    }

    /**
     * Archive old projects
     */
    public function archiveOldProjects($daysOld = 90)
    {
        $cutoffDate = date('Y-m-d', strtotime("-$daysOld days"));

        return $this->where('status', 'completed')
                    ->where('updated_at <', $cutoffDate)
                    ->set(['status' => 'archived'])
                    ->update();
    }

    /**
     * Get project timeline
     */
    public function getProjectTimeline($projectId)
    {
        $db = \Config\Database::connect();

        $events = [];

        // Get tasks
        $tasks = $db->table('tasks')
                    ->select('id, title, due_date as date, status, "task" as type')
                    ->where('project_id', $projectId)
                    ->where('due_date IS NOT NULL')
                    ->get()
                    ->getResultArray();

        $events = array_merge($events, $tasks);

        // Get milestones
        $milestones = $db->table('milestones')
                         ->select('id, name as title, due_date as date, completed as status, "milestone" as type')
                         ->where('project_id', $projectId)
                         ->get()
                         ->getResultArray();

        $events = array_merge($events, $milestones);

        // Sort by date
        usort($events, function($a, $b) {
            return strtotime($a['date']) - strtotime($b['date']);
        });

        return $events;
    }
}
```

## Team Model

Now let's implement the team model:

```php
<?php
// app/Models/TeamModel.php

namespace App\Models;

use CodeIgniter\Model;

class TeamModel extends Model
{
    protected $table = 'teams';
    protected $primaryKey = 'id';
    protected $returnType = 'array';
    protected $useSoftDeletes = true;

    protected $allowedFields = [
        'name', 'slug', 'description', 'owner_id', 'avatar_url',
        'settings', 'billing_info', 'subscription_status', 'max_members'
    ];

    protected $useTimestamps = true;
    protected $createdField = 'created_at';
    protected $updatedField = 'updated_at';
    protected $deletedField = 'deleted_at';

    protected $validationRules = [
        'name' => 'required|min_length[2]|max_length[255]',
        'slug' => 'required|alpha_dash|is_unique[teams.slug,id,{id}]',
        'owner_id' => 'required|is_natural_no_zero',
        'subscription_status' => 'in_list[free,basic,pro,enterprise]',
        'max_members' => 'is_natural|greater_than[0]'
    ];

    protected $beforeInsert = ['generateSlug', 'setDefaultSettings'];
    protected $afterInsert = ['addOwnerAsMember'];

    /**
     * Generate unique slug
     */
    protected function generateSlug(array $data)
    {
        if (!isset($data['data']['slug']) && isset($data['data']['name'])) {
            $slug = url_title($data['data']['name'], '-', true);
            $count = 0;
            $originalSlug = $slug;

            while ($this->where('slug', $slug)->first()) {
                $count++;
                $slug = $originalSlug . '-' . $count;
            }

            $data['data']['slug'] = $slug;
        }

        return $data;
    }

    /**
     * Set default settings
     */
    protected function setDefaultSettings(array $data)
    {
        if (!isset($data['data']['settings'])) {
            $data['data']['settings'] = json_encode([
                'allow_public_projects' => false,
                'default_project_visibility' => 'team',
                'require_2fa' => false,
                'allowed_domains' => [],
                'features' => [
                    'api_access' => false,
                    'custom_fields' => false,
                    'time_tracking' => true,
                    'invoicing' => false
                ]
            ]);
        } elseif (is_array($data['data']['settings'])) {
            $data['data']['settings'] = json_encode($data['data']['settings']);
        }

        if (isset($data['data']['billing_info']) && is_array($data['data']['billing_info'])) {
            $data['data']['billing_info'] = json_encode($data['data']['billing_info']);
        }

        return $data;
    }

    /**
     * Add owner as team member
     */
    protected function addOwnerAsMember(array $data)
    {
        if (isset($data['id'])) {
            $teamMemberModel = new TeamMemberModel();
            $teamMemberModel->insert([
                'team_id' => $data['id'],
                'user_id' => $data['data']['owner_id'],
                'role' => 'owner',
                'joined_at' => date('Y-m-d H:i:s'),
                'invite_accepted' => true
            ]);
        }

        return $data;
    }

    /**
     * Get team with members
     */
    public function getTeamWithMembers($teamId)
    {
        $team = $this->find($teamId);

        if (!$team) {
            return null;
        }

        $team['settings'] = json_decode($team['settings'], true);
        $team['billing_info'] = json_decode($team['billing_info'], true);

        $db = \Config\Database::connect();
        $team['members'] = $db->table('team_members tm')
            ->select('tm.*, u.username, u.email, u.avatar_url, u.full_name')
            ->join('users u', 'u.id = tm.user_id')
            ->where('tm.team_id', $teamId)
            ->where('tm.invite_accepted', true)
            ->get()
            ->getResultArray();

        $team['pending_invites'] = $db->table('team_members tm')
            ->select('tm.*, u.username, u.email')
            ->join('users u', 'u.id = tm.user_id', 'left')
            ->where('tm.team_id', $teamId)
            ->where('tm.invite_accepted', false)
            ->get()
            ->getResultArray();

        return $team;
    }

    /**
     * Check if user is team member
     */
    public function isMember($teamId, $userId)
    {
        $teamMemberModel = new TeamMemberModel();
        return $teamMemberModel->where('team_id', $teamId)
                               ->where('user_id', $userId)
                               ->where('invite_accepted', true)
                               ->first() !== null;
    }

    /**
     * Check if user has role
     */
    public function hasRole($teamId, $userId, $requiredRole)
    {
        $teamMemberModel = new TeamMemberModel();
        $member = $teamMemberModel->where('team_id', $teamId)
                                  ->where('user_id', $userId)
                                  ->where('invite_accepted', true)
                                  ->first();

        if (!$member) {
            return false;
        }

        $roleHierarchy = [
            'viewer' => 1,
            'member' => 2,
            'admin' => 3,
            'owner' => 4
        ];

        return $roleHierarchy[$member['role']] >= $roleHierarchy[$requiredRole];
    }

    /**
     * Invite user to team
     */
    public function inviteUser($teamId, $email, $role, $invitedBy)
    {
        // Check team member limit
        $team = $this->find($teamId);
        if (!$team) {
            return ['success' => false, 'message' => 'Team not found'];
        }

        $db = \Config\Database::connect();
        $currentMembers = $db->table('team_members')
                             ->where('team_id', $teamId)
                             ->countAllResults();

        if ($currentMembers >= $team['max_members']) {
            return ['success' => false, 'message' => 'Team member limit reached'];
        }

        // Check if user exists
        $userModel = new UserModel();
        $user = $userModel->where('email', $email)->first();

        if (!$user) {
            // Create pending user invite
            $inviteToken = bin2hex(random_bytes(32));

            // Store invite in database
            $db->table('team_invites')->insert([
                'team_id' => $teamId,
                'email' => $email,
                'role' => $role,
                'invited_by' => $invitedBy,
                'invite_token' => $inviteToken,
                'created_at' => date('Y-m-d H:i:s')
            ]);

            // Send invite email
            $this->sendInviteEmail($email, $team, $inviteToken);

            return ['success' => true, 'message' => 'Invitation sent to ' . $email];
        }

        // Check if already member
        $teamMemberModel = new TeamMemberModel();
        $existingMember = $teamMemberModel->where('team_id', $teamId)
                                          ->where('user_id', $user['id'])
                                          ->first();

        if ($existingMember) {
            return ['success' => false, 'message' => 'User is already a team member'];
        }

        // Create team member record
        $inviteToken = bin2hex(random_bytes(16));
        $teamMemberModel->insert([
            'team_id' => $teamId,
            'user_id' => $user['id'],
            'role' => $role,
            'invited_by' => $invitedBy,
            'invite_token' => $inviteToken,
            'invite_accepted' => false,
            'joined_at' => date('Y-m-d H:i:s')
        ]);

        // Send notification
        $notificationService = new \App\Services\NotificationService();
        $notificationService->notify($user['id'], 'team_invite', [
            'team_id' => $teamId,
            'team_name' => $team['name'],
            'role' => $role
        ]);

        return ['success' => true, 'message' => 'Invitation sent to ' . $user['username']];
    }

    /**
     * Accept team invite
     */
    public function acceptInvite($inviteToken, $userId)
    {
        $teamMemberModel = new TeamMemberModel();
        $invite = $teamMemberModel->where('invite_token', $inviteToken)
                                  ->where('user_id', $userId)
                                  ->first();

        if (!$invite) {
            return false;
        }

        return $teamMemberModel->update($invite['id'], [
            'invite_accepted' => true,
            'invite_token' => null
        ]);
    }

    /**
     * Remove team member
     */
    public function removeMember($teamId, $userId, $removedBy)
    {
        // Check permissions
        if (!$this->hasRole($teamId, $removedBy, 'admin')) {
            return false;
        }

        // Can't remove owner
        $teamMemberModel = new TeamMemberModel();
        $member = $teamMemberModel->where('team_id', $teamId)
                                  ->where('user_id', $userId)
                                  ->first();

        if (!$member || $member['role'] === 'owner') {
            return false;
        }

        // Remove from all team projects
        $db = \Config\Database::connect();
        $teamProjects = $db->table('projects')
                          ->where('team_id', $teamId)
                          ->get()
                          ->getResultArray();

        foreach ($teamProjects as $project) {
            $db->table('project_members')
               ->where('project_id', $project['id'])
               ->where('user_id', $userId)
               ->delete();
        }

        return $teamMemberModel->delete($member['id']);
    }

    /**
     * Update member role
     */
    public function updateMemberRole($teamId, $userId, $newRole, $updatedBy)
    {
        // Check permissions
        if (!$this->hasRole($teamId, $updatedBy, 'admin')) {
            return false;
        }

        $teamMemberModel = new TeamMemberModel();
        $member = $teamMemberModel->where('team_id', $teamId)
                                  ->where('user_id', $userId)
                                  ->first();

        if (!$member) {
            return false;
        }

        // Can't change owner role
        if ($member['role'] === 'owner') {
            return false;
        }

        return $teamMemberModel->update($member['id'], ['role' => $newRole]);
    }

    /**
     * Get user's teams
     */
    public function getUserTeams($userId)
    {
        $db = \Config\Database::connect();

        return $db->table('teams t')
            ->select('t.*, tm.role, tm.joined_at')
            ->join('team_members tm', 'tm.team_id = t.id')
            ->where('tm.user_id', $userId)
            ->where('tm.invite_accepted', true)
            ->where('t.deleted_at', null)
            ->get()
            ->getResultArray();
    }

    /**
     * Get team statistics
     */
    public function getTeamStats($teamId)
    {
        $db = \Config\Database::connect();

        $stats = [
            'member_count' => $db->table('team_members')
                                ->where('team_id', $teamId)
                                ->where('invite_accepted', true)
                                ->countAllResults(),

            'project_count' => $db->table('projects')
                                 ->where('team_id', $teamId)
                                 ->where('deleted_at', null)
                                 ->countAllResults(),

            'active_tasks' => $db->table('tasks t')
                                ->join('projects p', 'p.id = t.project_id')
                                ->where('p.team_id', $teamId)
                                ->where('t.status !=', 'completed')
                                ->where('t.deleted_at', null)
                                ->countAllResults(),

            'completed_this_week' => $db->table('tasks t')
                                       ->join('projects p', 'p.id = t.project_id')
                                       ->where('p.team_id', $teamId)
                                       ->where('t.status', 'completed')
                                       ->where('t.completed_at >=', date('Y-m-d', strtotime('-7 days')))
                                       ->countAllResults()
        ];

        // Get member activity
        $stats['member_activity'] = $db->table('team_members tm')
            ->select('u.username, u.avatar_url, COUNT(a.id) as activity_count')
            ->join('users u', 'u.id = tm.user_id')
            ->join('activity a', 'a.user_id = tm.user_id', 'left')
            ->where('tm.team_id', $teamId)
            ->where('tm.invite_accepted', true)
            ->where('a.created_at >=', date('Y-m-d H:i:s', strtotime('-30 days')))
            ->groupBy('tm.user_id')
            ->orderBy('activity_count', 'DESC')
            ->limit(5)
            ->get()
            ->getResultArray();

        return $stats;
    }

    /**
     * Send invite email
     */
    private function sendInviteEmail($email, $team, $inviteToken)
    {
        $emailService = \Config\Services::email();

        $emailService->setTo($email);
        $emailService->setSubject("You've been invited to join {$team['name']} on GetItDone");

        $message = view('emails/team_invite', [
            'team_name' => $team['name'],
            'invite_url' => site_url("teams/join/{$inviteToken}"),
            'team_description' => $team['description']
        ]);

        $emailService->setMessage($message);
        $emailService->send();
    }
}
```

## Project Controller

Let's create the controller to handle project operations:

```php
<?php
// app/Controllers/ProjectController.php

namespace App\Controllers;

use App\Controllers\BaseController;
use App\Models\ProjectModel;
use App\Models\TeamModel;
use App\Models\ProjectMemberModel;
use App\Models\ProjectTemplateModel;
use App\Services\ProjectService;

class ProjectController extends BaseController
{
    protected $projectModel;
    protected $projectService;

    public function __construct()
    {
        $this->projectModel = new ProjectModel();
        $this->projectService = new ProjectService();
    }

    /**
     * List user's projects
     */
    public function index()
    {
        $userId = session()->get('user_id');

        $filters = [
            'status' => $this->request->getGet('status'),
            'team_id' => $this->request->getGet('team_id'),
            'search' => $this->request->getGet('search'),
            'sort_by' => $this->request->getGet('sort_by'),
            'sort_order' => $this->request->getGet('sort_order'),
            'per_page' => $this->request->getGet('per_page') ?? 20
        ];

        $data = [
            'projects' => $this->projectModel->getUserProjects($userId, $filters),
            'pager' => $this->projectModel->pager,
            'filters' => $filters,
            'teams' => (new TeamModel())->getUserTeams($userId)
        ];

        return view('projects/index', $data);
    }

    /**
     * Show project details
     */
    public function show($slug)
    {
        $project = $this->projectModel->where('slug', $slug)->first();

        if (!$project) {
            throw \CodeIgniter\Exceptions\PageNotFoundException::forPageNotFound();
        }

        $userId = session()->get('user_id');

        if (!$this->projectModel->hasAccess($project['id'], $userId)) {
            return redirect()->to('/projects')->with('error', 'Access denied');
        }

        $data = [
            'project' => $this->projectModel->getProjectWithDetails($project['id'], $userId),
            'canEdit' => $this->canEditProject($project['id'], $userId),
            'canManage' => $this->canManageProject($project['id'], $userId)
        ];

        return view('projects/show', $data);
    }

    /**
     * Create project form
     */
    public function create()
    {
        $userId = session()->get('user_id');

        $data = [
            'teams' => (new TeamModel())->getUserTeams($userId),
            'templates' => (new ProjectTemplateModel())
                ->where('is_public', true)
                ->orWhere('created_by', $userId)
                ->findAll()
        ];

        return view('projects/create', $data);
    }

    /**
     * Store new project
     */
    public function store()
    {
        $userId = session()->get('user_id');

        $rules = [
            'name' => 'required|min_length[3]|max_length[255]',
            'description' => 'permit_empty|max_length[1000]',
            'team_id' => 'permit_empty|is_natural',
            'visibility' => 'required|in_list[private,team,public]',
            'start_date' => 'permit_empty|valid_date[Y-m-d]',
            'end_date' => 'permit_empty|valid_date[Y-m-d]',
            'template_id' => 'permit_empty|is_natural'
        ];

        if (!$this->validate($rules)) {
            return redirect()->back()
                           ->withInput()
                           ->with('errors', $this->validator->getErrors());
        }

        $data = [
            'name' => $this->request->getPost('name'),
            'description' => $this->request->getPost('description'),
            'owner_id' => $userId,
            'team_id' => $this->request->getPost('team_id') ?: null,
            'visibility' => $this->request->getPost('visibility'),
            'start_date' => $this->request->getPost('start_date') ?: null,
            'end_date' => $this->request->getPost('end_date') ?: null,
            'budget' => $this->request->getPost('budget') ?: null,
            'status' => 'planning',
            'template_id' => $this->request->getPost('template_id') ?: null
        ];

        // Verify team access if team project
        if ($data['team_id']) {
            $teamModel = new TeamModel();
            if (!$teamModel->isMember($data['team_id'], $userId)) {
                return redirect()->back()
                               ->withInput()
                               ->with('error', 'You are not a member of this team');
            }
        }

        $projectId = $this->projectModel->insert($data);

        if ($projectId) {
            // Add additional members if specified
            $members = $this->request->getPost('members');
            if ($members) {
                $this->projectService->addMembers($projectId, $members);
            }

            $project = $this->projectModel->find($projectId);
            return redirect()->to("/projects/{$project['slug']}")
                           ->with('success', 'Project created successfully');
        }

        return redirect()->back()
                       ->withInput()
                       ->with('error', 'Failed to create project');
    }

    /**
     * Edit project form
     */
    public function edit($slug)
    {
        $project = $this->projectModel->where('slug', $slug)->first();

        if (!$project) {
            throw \CodeIgniter\Exceptions\PageNotFoundException::forPageNotFound();
        }

        $userId = session()->get('user_id');

        if (!$this->canEditProject($project['id'], $userId)) {
            return redirect()->to("/projects/{$slug}")
                           ->with('error', 'Permission denied');
        }

        $data = [
            'project' => $this->projectModel->getProjectWithDetails($project['id']),
            'teams' => (new TeamModel())->getUserTeams($userId)
        ];

        return view('projects/edit', $data);
    }

    /**
     * Update project
     */
    public function update($id)
    {
        $project = $this->projectModel->find($id);

        if (!$project) {
            return redirect()->to('/projects')->with('error', 'Project not found');
        }

        $userId = session()->get('user_id');

        if (!$this->canEditProject($id, $userId)) {
            return redirect()->to("/projects/{$project['slug']}")
                           ->with('error', 'Permission denied');
        }

        $rules = [
            'name' => 'required|min_length[3]|max_length[255]',
            'description' => 'permit_empty|max_length[1000]',
            'status' => 'required|in_list[planning,active,on_hold,completed,archived]',
            'visibility' => 'required|in_list[private,team,public]',
            'start_date' => 'permit_empty|valid_date[Y-m-d]',
            'end_date' => 'permit_empty|valid_date[Y-m-d]'
        ];

        if (!$this->validate($rules)) {
            return redirect()->back()
                           ->withInput()
                           ->with('errors', $this->validator->getErrors());
        }

        $data = [
            'name' => $this->request->getPost('name'),
            'description' => $this->request->getPost('description'),
            'status' => $this->request->getPost('status'),
            'visibility' => $this->request->getPost('visibility'),
            'start_date' => $this->request->getPost('start_date') ?: null,
            'end_date' => $this->request->getPost('end_date') ?: null,
            'budget' => $this->request->getPost('budget') ?: null
        ];

        // Update settings if provided
        $settings = $this->request->getPost('settings');
        if ($settings) {
            $data['settings'] = json_encode($settings);
        }

        if ($this->projectModel->update($id, $data)) {
            return redirect()->to("/projects/{$project['slug']}")
                           ->with('success', 'Project updated successfully');
        }

        return redirect()->back()
                       ->withInput()
                       ->with('error', 'Failed to update project');
    }

    /**
     * Delete project
     */
    public function delete($id)
    {
        $project = $this->projectModel->find($id);

        if (!$project) {
            return $this->response->setJSON(['success' => false, 'message' => 'Project not found']);
        }

        $userId = session()->get('user_id');

        if ($project['owner_id'] != $userId) {
            return $this->response->setJSON(['success' => false, 'message' => 'Permission denied']);
        }

        if ($this->projectModel->delete($id)) {
            return $this->response->setJSON(['success' => true, 'message' => 'Project deleted']);
        }

        return $this->response->setJSON(['success' => false, 'message' => 'Failed to delete project']);
    }

    /**
     * Project members management
     */
    public function members($slug)
    {
        $project = $this->projectModel->where('slug', $slug)->first();

        if (!$project) {
            throw \CodeIgniter\Exceptions\PageNotFoundException::forPageNotFound();
        }

        $userId = session()->get('user_id');

        if (!$this->canManageProject($project['id'], $userId)) {
            return redirect()->to("/projects/{$slug}")
                           ->with('error', 'Permission denied');
        }

        $data = [
            'project' => $project,
            'members' => $this->projectModel->getProjectMembers($project['id']),
            'availableUsers' => $this->projectService->getAvailableUsers($project['id'])
        ];

        return view('projects/members', $data);
    }

    /**
     * Add project member
     */
    public function addMember($projectId)
    {
        $userId = session()->get('user_id');

        if (!$this->canManageProject($projectId, $userId)) {
            return $this->response->setJSON(['success' => false, 'message' => 'Permission denied']);
        }

        $memberId = $this->request->getPost('user_id');
        $role = $this->request->getPost('role') ?? 'developer';

        $result = $this->projectService->addMember($projectId, $memberId, $role);

        return $this->response->setJSON($result);
    }

    /**
     * Remove project member
     */
    public function removeMember($projectId, $memberId)
    {
        $userId = session()->get('user_id');

        if (!$this->canManageProject($projectId, $userId)) {
            return $this->response->setJSON(['success' => false, 'message' => 'Permission denied']);
        }

        $result = $this->projectService->removeMember($projectId, $memberId);

        return $this->response->setJSON($result);
    }

    /**
     * Update member role
     */
    public function updateMemberRole($projectId, $memberId)
    {
        $userId = session()->get('user_id');

        if (!$this->canManageProject($projectId, $userId)) {
            return $this->response->setJSON(['success' => false, 'message' => 'Permission denied']);
        }

        $role = $this->request->getPost('role');

        $result = $this->projectService->updateMemberRole($projectId, $memberId, $role);

        return $this->response->setJSON($result);
    }

    /**
     * Clone project
     */
    public function cloneProject($slug)
    {
        $project = $this->projectModel->where('slug', $slug)->first();

        if (!$project) {
            return redirect()->to('/projects')->with('error', 'Project not found');
        }

        $userId = session()->get('user_id');
        $newName = $this->request->getPost('name') ?? $project['name'] . ' (Copy)';

        $newProjectId = $this->projectModel->cloneProject($project['id'], $newName, $userId);

        if ($newProjectId) {
            $newProject = $this->projectModel->find($newProjectId);
            return redirect()->to("/projects/{$newProject['slug']}")
                           ->with('success', 'Project cloned successfully');
        }

        return redirect()->back()->with('error', 'Failed to clone project');
    }

    /**
     * Project dashboard
     */
    public function dashboard($slug)
    {
        $project = $this->projectModel->where('slug', $slug)->first();

        if (!$project) {
            throw \CodeIgniter\Exceptions\PageNotFoundException::forPageNotFound();
        }

        $userId = session()->get('user_id');

        if (!$this->projectModel->hasAccess($project['id'], $userId)) {
            return redirect()->to('/projects')->with('error', 'Access denied');
        }

        $data = [
            'project' => $this->projectModel->getProjectWithDetails($project['id']),
            'stats' => $this->projectModel->getProjectStats($project['id']),
            'timeline' => $this->projectModel->getProjectTimeline($project['id']),
            'recentActivity' => $this->projectService->getRecentActivity($project['id'], 20)
        ];

        return view('projects/dashboard', $data);
    }

    /**
     * Check if user can edit project
     */
    private function canEditProject($projectId, $userId)
    {
        $project = $this->projectModel->find($projectId);

        if (!$project) {
            return false;
        }

        // Owner can always edit
        if ($project['owner_id'] == $userId) {
            return true;
        }

        // Check if user is project manager
        $projectMemberModel = new ProjectMemberModel();
        $member = $projectMemberModel->where('project_id', $projectId)
                                     ->where('user_id', $userId)
                                     ->first();

        return $member && $member['role'] === 'manager';
    }

    /**
     * Check if user can manage project members
     */
    private function canManageProject($projectId, $userId)
    {
        return $this->canEditProject($projectId, $userId);
    }
}
```

## Project Service Layer

Let's create a service layer for complex project operations:

```php
<?php
// app/Services/ProjectService.php

namespace App\Services;

use App\Models\ProjectModel;
use App\Models\ProjectMemberModel;
use App\Models\TaskModel;
use App\Models\UserModel;
use App\Models\ActivityModel;
use App\Models\NotificationModel;

class ProjectService
{
    protected $projectModel;
    protected $projectMemberModel;
    protected $taskModel;
    protected $userModel;
    protected $activityModel;
    protected $notificationService;

    public function __construct()
    {
        $this->projectModel = new ProjectModel();
        $this->projectMemberModel = new ProjectMemberModel();
        $this->taskModel = new TaskModel();
        $this->userModel = new UserModel();
        $this->activityModel = new ActivityModel();
        $this->notificationService = new NotificationService();
    }

    /**
     * Add multiple members to project
     */
    public function addMembers($projectId, array $members)
    {
        $added = [];
        $failed = [];

        foreach ($members as $member) {
            $result = $this->addMember(
                $projectId,
                $member['user_id'],
                $member['role'] ?? 'developer'
            );

            if ($result['success']) {
                $added[] = $member['user_id'];
            } else {
                $failed[] = $member;
            }
        }

        return [
            'added' => $added,
            'failed' => $failed
        ];
    }

    /**
     * Add single member to project
     */
    public function addMember($projectId, $userId, $role = 'developer')
    {
        // Check if already member
        $existing = $this->projectMemberModel
            ->where('project_id', $projectId)
            ->where('user_id', $userId)
            ->first();

        if ($existing) {
            return ['success' => false, 'message' => 'User is already a project member'];
        }

        // Add member
        $memberId = $this->projectMemberModel->insert([
            'project_id' => $projectId,
            'user_id' => $userId,
            'role' => $role,
            'joined_at' => date('Y-m-d H:i:s')
        ]);

        if ($memberId) {
            // Log activity
            $project = $this->projectModel->find($projectId);
            $user = $this->userModel->find($userId);

            $this->activityModel->insert([
                'user_id' => session()->get('user_id'),
                'type' => 'member_added',
                'entity_type' => 'project',
                'entity_id' => $projectId,
                'description' => "Added {$user['username']} to project",
                'metadata' => json_encode([
                    'member_id' => $userId,
                    'member_name' => $user['username'],
                    'role' => $role
                ])
            ]);

            // Send notification
            $this->notificationService->notify($userId, 'project_added', [
                'project_id' => $projectId,
                'project_name' => $project['name'],
                'role' => $role
            ]);

            return ['success' => true, 'message' => 'Member added successfully'];
        }

        return ['success' => false, 'message' => 'Failed to add member'];
    }

    /**
     * Remove member from project
     */
    public function removeMember($projectId, $userId)
    {
        $member = $this->projectMemberModel
            ->where('project_id', $projectId)
            ->where('user_id', $userId)
            ->first();

        if (!$member) {
            return ['success' => false, 'message' => 'Member not found'];
        }

        // Don't remove project owner
        $project = $this->projectModel->find($projectId);
        if ($project['owner_id'] == $userId) {
            return ['success' => false, 'message' => 'Cannot remove project owner'];
        }

        if ($this->projectMemberModel->delete($member['id'])) {
            // Unassign tasks
            $this->taskModel->where('project_id', $projectId)
                           ->where('assigned_to', $userId)
                           ->set(['assigned_to' => null])
                           ->update();

            // Log activity
            $user = $this->userModel->find($userId);
            $this->activityModel->insert([
                'user_id' => session()->get('user_id'),
                'type' => 'member_removed',
                'entity_type' => 'project',
                'entity_id' => $projectId,
                'description' => "Removed {$user['username']} from project",
                'metadata' => json_encode([
                    'member_id' => $userId,
                    'member_name' => $user['username']
                ])
            ]);

            return ['success' => true, 'message' => 'Member removed successfully'];
        }

        return ['success' => false, 'message' => 'Failed to remove member'];
    }

    /**
     * Update member role
     */
    public function updateMemberRole($projectId, $userId, $newRole)
    {
        $member = $this->projectMemberModel
            ->where('project_id', $projectId)
            ->where('user_id', $userId)
            ->first();

        if (!$member) {
            return ['success' => false, 'message' => 'Member not found'];
        }

        if ($this->projectMemberModel->update($member['id'], ['role' => $newRole])) {
            // Log activity
            $user = $this->userModel->find($userId);
            $this->activityModel->insert([
                'user_id' => session()->get('user_id'),
                'type' => 'role_updated',
                'entity_type' => 'project',
                'entity_id' => $projectId,
                'description' => "Updated {$user['username']}'s role to {$newRole}",
                'metadata' => json_encode([
                    'member_id' => $userId,
                    'old_role' => $member['role'],
                    'new_role' => $newRole
                ])
            ]);

            // Notify user
            $this->notificationService->notify($userId, 'role_updated', [
                'project_id' => $projectId,
                'new_role' => $newRole
            ]);

            return ['success' => true, 'message' => 'Role updated successfully'];
        }

        return ['success' => false, 'message' => 'Failed to update role'];
    }

    /**
     * Get users available to add to project
     */
    public function getAvailableUsers($projectId)
    {
        $project = $this->projectModel->find($projectId);

        if (!$project) {
            return [];
        }

        $db = \Config\Database::connect();
        $builder = $db->table('users u');

        // If team project, get team members
        if ($project['team_id']) {
            $builder->join('team_members tm', 'tm.user_id = u.id')
                    ->where('tm.team_id', $project['team_id'])
                    ->where('tm.invite_accepted', true);
        }

        // Exclude existing project members
        $builder->whereNotIn('u.id', function($subquery) use ($projectId) {
            return $subquery->select('user_id')
                           ->from('project_members')
                           ->where('project_id', $projectId);
        });

        return $builder->select('u.id, u.username, u.email, u.avatar_url')
                      ->get()
                      ->getResultArray();
    }

    /**
     * Get project activity feed
     */
    public function getRecentActivity($projectId, $limit = 20)
    {
        $db = \Config\Database::connect();

        // Get project activities
        $activities = $db->table('activity a')
            ->select('a.*, u.username, u.avatar_url')
            ->join('users u', 'u.id = a.user_id')
            ->where('a.entity_type', 'project')
            ->where('a.entity_id', $projectId)
            ->orderBy('a.created_at', 'DESC')
            ->limit($limit)
            ->get()
            ->getResultArray();

        // Get task activities for this project
        $taskActivities = $db->table('activity a')
            ->select('a.*, u.username, u.avatar_url, t.title as task_title')
            ->join('users u', 'u.id = a.user_id')
            ->join('tasks t', 't.id = a.entity_id')
            ->where('a.entity_type', 'task')
            ->where('t.project_id', $projectId)
            ->orderBy('a.created_at', 'DESC')
            ->limit($limit)
            ->get()
            ->getResultArray();

        // Merge and sort
        $allActivities = array_merge($activities, $taskActivities);
        usort($allActivities, function($a, $b) {
            return strtotime($b['created_at']) - strtotime($a['created_at']);
        });

        return array_slice($allActivities, 0, $limit);
    }

    /**
     * Calculate project health score
     */
    public function calculateHealthScore($projectId)
    {
        $project = $this->projectModel->find($projectId);
        $stats = $this->projectModel->getProjectStats($projectId);

        $score = 100;
        $factors = [];

        // Check if project is behind schedule
        if ($project['end_date'] && strtotime($project['end_date']) < time()) {
            $score -= 20;
            $factors[] = 'Project is past due date';
        }

        // Check overdue tasks ratio
        if ($stats['total_tasks'] > 0) {
            $overdueRatio = $stats['overdue_tasks'] / $stats['total_tasks'];
            if ($overdueRatio > 0.2) {
                $score -= 15;
                $factors[] = 'High number of overdue tasks';
            }
        }

        // Check completion rate
        if ($stats['progress'] < 50 && $project['status'] === 'active') {
            $daysSinceStart = (time() - strtotime($project['created_at'])) / 86400;
            if ($daysSinceStart > 30) {
                $score -= 10;
                $factors[] = 'Low completion rate';
            }
        }

        // Check team engagement (recent activity)
        $recentActivity = count($this->getRecentActivity($projectId, 7));
        if ($recentActivity < 5 && $project['status'] === 'active') {
            $score -= 10;
            $factors[] = 'Low team activity';
        }

        // Budget check
        if ($project['budget']) {
            $spentBudget = $this->calculateSpentBudget($projectId);
            if ($spentBudget > $project['budget']) {
                $score -= 15;
                $factors[] = 'Over budget';
            }
        }

        return [
            'score' => max(0, $score),
            'factors' => $factors,
            'status' => $this->getHealthStatus($score)
        ];
    }

    /**
     * Get health status label
     */
    private function getHealthStatus($score)
    {
        if ($score >= 80) return 'healthy';
        if ($score >= 60) return 'needs_attention';
        if ($score >= 40) return 'at_risk';
        return 'critical';
    }

    /**
     * Calculate spent budget based on tracked hours
     */
    private function calculateSpentBudget($projectId)
    {
        $db = \Config\Database::connect();

        return $db->table('time_entries te')
            ->select('SUM(te.hours * COALESCE(pm.hourly_rate, 0)) as total')
            ->join('project_members pm', 'pm.user_id = te.user_id AND pm.project_id = te.project_id')
            ->where('te.project_id', $projectId)
            ->get()
            ->getRow()
            ->total ?? 0;
    }

    /**
     * Generate project report
     */
    public function generateProjectReport($projectId, $type = 'summary')
    {
        $project = $this->projectModel->getProjectWithDetails($projectId);
        $stats = $this->projectModel->getProjectStats($projectId);
        $health = $this->calculateHealthScore($projectId);

        $report = [
            'project' => $project,
            'stats' => $stats,
            'health' => $health,
            'generated_at' => date('Y-m-d H:i:s'),
            'generated_by' => session()->get('user_id')
        ];

        switch ($type) {
            case 'detailed':
                $report['tasks'] = $this->getProjectTasksDetailed($projectId);
                $report['time_tracking'] = $this->getTimeTrackingReport($projectId);
                $report['activity_log'] = $this->getRecentActivity($projectId, 100);
                break;

            case 'financial':
                $report['budget_analysis'] = $this->getBudgetAnalysis($projectId);
                $report['cost_breakdown'] = $this->getCostBreakdown($projectId);
                break;

            case 'team':
                $report['member_contributions'] = $this->getMemberContributions($projectId);
                $report['workload_distribution'] = $this->getWorkloadDistribution($projectId);
                break;
        }

        return $report;
    }

    /**
     * Get detailed task list for project
     */
    private function getProjectTasksDetailed($projectId)
    {
        return $this->taskModel
            ->select('tasks.*, u.username as assigned_to_name')
            ->join('users u', 'u.id = tasks.assigned_to', 'left')
            ->where('project_id', $projectId)
            ->orderBy('priority', 'DESC')
            ->orderBy('due_date', 'ASC')
            ->findAll();
    }

    /**
     * Get member contributions
     */
    private function getMemberContributions($projectId)
    {
        $db = \Config\Database::connect();

        return $db->table('project_members pm')
            ->select('u.username, u.avatar_url, pm.role,
                     COUNT(DISTINCT t.id) as tasks_completed,
                     COUNT(DISTINCT c.id) as comments_made,
                     COALESCE(SUM(te.hours), 0) as hours_logged')
            ->join('users u', 'u.id = pm.user_id')
            ->join('tasks t', 't.assigned_to = pm.user_id AND t.project_id = pm.project_id AND t.status = "completed"', 'left')
            ->join('comments c', 'c.user_id = pm.user_id AND c.entity_type = "task"', 'left')
            ->join('time_entries te', 'te.user_id = pm.user_id AND te.project_id = pm.project_id', 'left')
            ->where('pm.project_id', $projectId)
            ->groupBy('pm.user_id')
            ->get()
            ->getResultArray();
    }

    /**
     * Archive completed projects
     */
    public function archiveCompletedProjects($daysOld = 30)
    {
        $cutoffDate = date('Y-m-d', strtotime("-{$daysOld} days"));

        $projects = $this->projectModel
            ->where('status', 'completed')
            ->where('updated_at <', $cutoffDate)
            ->findAll();

        $archived = 0;
        foreach ($projects as $project) {
            if ($this->projectModel->update($project['id'], ['status' => 'archived'])) {
                $archived++;

                // Notify owner
                $this->notificationService->notify($project['owner_id'], 'project_archived', [
                    'project_name' => $project['name']
                ]);
            }
        }

        return $archived;
    }
}
```

## Project Views

Let's create the views for project management:

```php
<!-- app/Views/projects/index.php -->
<?= $this->extend('layouts/main') ?>

<?= $this->section('content') ?>
<div class="projects-page">
    <div class="page-header">
        <h1>Projects</h1>
        <a href="/projects/create" class="btn btn-primary">
            <i class="fas fa-plus"></i> New Project
        </a>
    </div>

    <!-- Filters -->
    <div class="filters-bar">
        <form method="get" class="d-flex gap-3">
            <input type="text" name="search" value="<?= esc($filters['search']) ?>"
                   placeholder="Search projects..." class="form-control">

            <select name="status" class="form-control">
                <option value="">All Status</option>
                <option value="planning" <?= $filters['status'] === 'planning' ? 'selected' : '' ?>>Planning</option>
                <option value="active" <?= $filters['status'] === 'active' ? 'selected' : '' ?>>Active</option>
                <option value="on_hold" <?= $filters['status'] === 'on_hold' ? 'selected' : '' ?>>On Hold</option>
                <option value="completed" <?= $filters['status'] === 'completed' ? 'selected' : '' ?>>Completed</option>
                <option value="archived" <?= $filters['status'] === 'archived' ? 'selected' : '' ?>>Archived</option>
            </select>

            <?php if (!empty($teams)): ?>
            <select name="team_id" class="form-control">
                <option value="">All Teams</option>
                <?php foreach ($teams as $team): ?>
                <option value="<?= $team['id'] ?>" <?= $filters['team_id'] == $team['id'] ? 'selected' : '' ?>>
                    <?= esc($team['name']) ?>
                </option>
                <?php endforeach; ?>
            </select>
            <?php endif; ?>

            <button type="submit" class="btn btn-secondary">Filter</button>
        </form>
    </div>

    <!-- Projects Grid -->
    <div class="projects-grid">
        <?php foreach ($projects as $project): ?>
        <div class="project-card" data-status="<?= $project['status'] ?>">
            <div class="project-header">
                <h3>
                    <a href="/projects/<?= esc($project['slug']) ?>">
                        <?= esc($project['name']) ?>
                    </a>
                </h3>
                <span class="badge badge-<?= $project['status'] ?>">
                    <?= ucfirst($project['status']) ?>
                </span>
            </div>

            <div class="project-description">
                <?= esc(character_limiter($project['description'], 150)) ?>
            </div>

            <div class="project-stats">
                <div class="stat">
                    <i class="fas fa-tasks"></i>
                    <span><?= $project['task_count'] ?> tasks</span>
                </div>
                <div class="stat">
                    <i class="fas fa-users"></i>
                    <span><?= $project['member_count'] ?> members</span>
                </div>
                <?php if ($project['end_date']): ?>
                <div class="stat">
                    <i class="fas fa-calendar"></i>
                    <span><?= date('M d, Y', strtotime($project['end_date'])) ?></span>
                </div>
                <?php endif; ?>
            </div>

            <div class="project-progress">
                <div class="progress">
                    <div class="progress-bar" style="width: <?= $project['progress'] ?? 0 ?>%">
                        <?= $project['progress'] ?? 0 ?>%
                    </div>
                </div>
            </div>

            <div class="project-actions">
                <a href="/projects/<?= esc($project['slug']) ?>/dashboard" class="btn btn-sm btn-outline-primary">
                    Dashboard
                </a>
                <a href="/projects/<?= esc($project['slug']) ?>/tasks" class="btn btn-sm btn-outline-secondary">
                    Tasks
                </a>
                <?php if ($project['owner_id'] == session()->get('user_id')): ?>
                <a href="/projects/<?= esc($project['slug']) ?>/edit" class="btn btn-sm btn-outline-warning">
                    Settings
                </a>
                <?php endif; ?>
            </div>
        </div>
        <?php endforeach; ?>
    </div>

    <?php if (empty($projects)): ?>
    <div class="empty-state">
        <i class="fas fa-folder-open fa-4x"></i>
        <h3>No projects found</h3>
        <p>Create your first project to get started</p>
        <a href="/projects/create" class="btn btn-primary">Create Project</a>
    </div>
    <?php endif; ?>

    <!-- Pagination -->
    <?= $pager->links() ?>
</div>

<style>
.projects-page {
    padding: 2rem;
}

.page-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 2rem;
}

.filters-bar {
    background: #f8f9fa;
    padding: 1.5rem;
    border-radius: 8px;
    margin-bottom: 2rem;
}

.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
    gap: 2rem;
}

.project-card {
    background: white;
    border: 1px solid #dee2e6;
    border-radius: 8px;
    padding: 1.5rem;
    transition: transform 0.2s, box-shadow 0.2s;
}

.project-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.project-header {
    display: flex;
    justify-content: space-between;
    align-items: start;
    margin-bottom: 1rem;
}

.project-header h3 {
    margin: 0;
    font-size: 1.25rem;
}

.project-header a {
    color: inherit;
    text-decoration: none;
}

.project-header a:hover {
    color: #007bff;
}

.badge {
    padding: 0.25rem 0.75rem;
    border-radius: 12px;
    font-size: 0.75rem;
    font-weight: 600;
    text-transform: uppercase;
}

.badge-planning { background: #e3f2fd; color: #1976d2; }
.badge-active { background: #e8f5e9; color: #388e3c; }
.badge-on_hold { background: #fff3e0; color: #f57c00; }
.badge-completed { background: #f3e5f5; color: #7b1fa2; }
.badge-archived { background: #eceff1; color: #455a64; }

.project-description {
    color: #6c757d;
    margin-bottom: 1rem;
    min-height: 3rem;
}

.project-stats {
    display: flex;
    gap: 1.5rem;
    margin-bottom: 1rem;
    color: #6c757d;
    font-size: 0.9rem;
}

.stat {
    display: flex;
    align-items: center;
    gap: 0.5rem;
}

.project-progress {
    margin-bottom: 1rem;
}

.progress {
    height: 8px;
    background: #e9ecef;
    border-radius: 4px;
    overflow: hidden;
}

.progress-bar {
    background: #007bff;
    height: 100%;
    font-size: 0.65rem;
    line-height: 8px;
    text-align: center;
    color: white;
    transition: width 0.3s;
}

.project-actions {
    display: flex;
    gap: 0.5rem;
}

.empty-state {
    text-align: center;
    padding: 4rem 2rem;
    color: #6c757d;
}

.empty-state i {
    color: #dee2e6;
    margin-bottom: 1rem;
}
</style>
<?= $this->endSection() ?>
```

## Summary

In this chapter, we've built a comprehensive project and team collaboration system that transforms GetItDone into a powerful team productivity platform. Here's what we've accomplished:

**Project Management Features:**
- Complete project lifecycle from planning to archival
- Project templates for quick setup
- Member management with role-based permissions
- Project cloning for similar workflows
- Health scoring and progress tracking

**Team Collaboration:**
- Team creation and management
- Invitation system with email notifications
- Role-based access control
- Team member limits based on subscription
- Cross-project team coordination

**Advanced Features:**
- Project statistics and dashboards
- Timeline views and milestones
- Budget tracking and resource allocation
- Activity feeds and audit logs
- Report generation

**Security and Permissions:**
- Multi-level access control (owner, manager, developer, viewer)
- Team-based project visibility
- Secure invitation tokens
- Permission inheritance

Our system now supports real-world team collaboration scenarios, from small teams to enterprise organizations. The flexible permission system ensures that team members see only what they need to, while project managers maintain full control over their projects.

In the next chapter, we'll add real-time features and notifications to make collaboration even more seamless and immediate.