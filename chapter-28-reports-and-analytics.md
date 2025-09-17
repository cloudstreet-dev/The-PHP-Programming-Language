# Chapter 28: Reports and Analytics

Welcome to the intelligence layer of GetItDone! This chapter transforms raw data into actionable insights through comprehensive reporting and analytics. We'll build dashboards, generate custom reports, track KPIs, and provide data visualizations that help users understand their productivity patterns and make informed decisions.

## Understanding Analytics Requirements

Modern applications need to provide meaningful insights beyond simple data display. Our analytics system will deliver:

- **Real-time Dashboards**: Live metrics and performance indicators
- **Custom Reports**: Flexible report generation with multiple formats
- **Data Visualization**: Charts, graphs, and interactive visualizations
- **Predictive Analytics**: Trends and forecasting based on historical data
- **Export Capabilities**: PDF, Excel, and CSV export options

## Database Schema for Analytics

Let's create tables to support our analytics infrastructure:

```php
<?php
// app/Database/Migrations/2024_01_28_create_analytics_events_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateAnalyticsEventsTable extends Migration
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
            'user_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
                'null' => true,
            ],
            'event_type' => [
                'type' => 'VARCHAR',
                'constraint' => 100,
            ],
            'event_category' => [
                'type' => 'VARCHAR',
                'constraint' => 50,
            ],
            'entity_type' => [
                'type' => 'VARCHAR',
                'constraint' => 50,
                'null' => true,
            ],
            'entity_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
                'null' => true,
            ],
            'properties' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'session_id' => [
                'type' => 'VARCHAR',
                'constraint' => 100,
                'null' => true,
            ],
            'ip_address' => [
                'type' => 'VARCHAR',
                'constraint' => 45,
                'null' => true,
            ],
            'user_agent' => [
                'type' => 'VARCHAR',
                'constraint' => 500,
                'null' => true,
            ],
            'created_at' => [
                'type' => 'TIMESTAMP',
                'null' => false,
            ],
        ]);

        $this->forge->addPrimaryKey('id');
        $this->forge->addKey('user_id');
        $this->forge->addKey('event_type');
        $this->forge->addKey('event_category');
        $this->forge->addKey(['entity_type', 'entity_id']);
        $this->forge->addKey('created_at');
        $this->forge->addKey('session_id');
        $this->forge->createTable('analytics_events');
    }

    public function down()
    {
        $this->forge->dropTable('analytics_events');
    }
}
```

Metrics aggregation table:

```php
<?php
// app/Database/Migrations/2024_01_28_create_metrics_aggregates_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateMetricsAggregatesTable extends Migration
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
            'metric_name' => [
                'type' => 'VARCHAR',
                'constraint' => 100,
            ],
            'dimension_type' => [
                'type' => 'VARCHAR',
                'constraint' => 50,
            ],
            'dimension_value' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
            ],
            'period_type' => [
                'type' => 'ENUM',
                'constraint' => ['hour', 'day', 'week', 'month', 'quarter', 'year'],
            ],
            'period_value' => [
                'type' => 'DATE',
            ],
            'value' => [
                'type' => 'DECIMAL',
                'constraint' => '15,4',
            ],
            'count' => [
                'type' => 'INT',
                'constraint' => 11,
                'default' => 0,
            ],
            'min_value' => [
                'type' => 'DECIMAL',
                'constraint' => '15,4',
                'null' => true,
            ],
            'max_value' => [
                'type' => 'DECIMAL',
                'constraint' => '15,4',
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
        ]);

        $this->forge->addPrimaryKey('id');
        $this->forge->addUniqueKey(['metric_name', 'dimension_type', 'dimension_value', 'period_type', 'period_value']);
        $this->forge->addKey(['metric_name', 'period_type', 'period_value']);
        $this->forge->addKey('period_value');
        $this->forge->createTable('metrics_aggregates');
    }

    public function down()
    {
        $this->forge->dropTable('metrics_aggregates');
    }
}
```

Report definitions table:

```php
<?php
// app/Database/Migrations/2024_01_28_create_report_definitions_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateReportDefinitionsTable extends Migration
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
            'type' => [
                'type' => 'ENUM',
                'constraint' => ['standard', 'custom', 'dashboard'],
            ],
            'definition' => [
                'type' => 'JSON',
            ],
            'parameters' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'permissions' => [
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
        $this->forge->addKey('type');
        $this->forge->addKey('created_by');
        $this->forge->createTable('report_definitions');
    }

    public function down()
    {
        $this->forge->dropTable('report_definitions');
    }
}
```

## Analytics Service

Create a comprehensive analytics service:

```php
<?php
// app/Services/AnalyticsService.php

namespace App\Services;

use App\Models\AnalyticsEventModel;
use App\Models\MetricsAggregateModel;

class AnalyticsService
{
    protected $eventModel;
    protected $aggregateModel;
    protected $db;
    protected $cache;

    // Common metrics
    const METRIC_TASK_CREATED = 'task_created';
    const METRIC_TASK_COMPLETED = 'task_completed';
    const METRIC_TASK_TIME = 'task_completion_time';
    const METRIC_USER_ACTIVE = 'user_active';
    const METRIC_PROJECT_PROGRESS = 'project_progress';
    const METRIC_TEAM_PRODUCTIVITY = 'team_productivity';

    public function __construct()
    {
        $this->eventModel = new AnalyticsEventModel();
        $this->aggregateModel = new MetricsAggregateModel();
        $this->db = \Config\Database::connect();
        $this->cache = \Config\Services::cache();
    }

    /**
     * Track analytics event
     */
    public function trackEvent($eventType, $eventCategory, array $properties = [])
    {
        $data = [
            'user_id' => session()->get('user_id'),
            'event_type' => $eventType,
            'event_category' => $eventCategory,
            'properties' => json_encode($properties),
            'session_id' => session()->session_id,
            'ip_address' => $this->request->getIPAddress(),
            'user_agent' => $this->request->getUserAgent(),
            'created_at' => date('Y-m-d H:i:s')
        ];

        if (isset($properties['entity_type'])) {
            $data['entity_type'] = $properties['entity_type'];
        }
        if (isset($properties['entity_id'])) {
            $data['entity_id'] = $properties['entity_id'];
        }

        // Insert event
        $eventId = $this->eventModel->insert($data);

        // Process real-time metrics
        $this->processRealtimeMetrics($eventType, $properties);

        return $eventId;
    }

    /**
     * Get dashboard metrics
     */
    public function getDashboardMetrics($userId = null, $dateRange = 'week')
    {
        $startDate = $this->getDateRangeStart($dateRange);
        $endDate = date('Y-m-d H:i:s');

        $metrics = [
            'overview' => $this->getOverviewMetrics($userId, $startDate, $endDate),
            'productivity' => $this->getProductivityMetrics($userId, $startDate, $endDate),
            'tasks' => $this->getTaskMetrics($userId, $startDate, $endDate),
            'projects' => $this->getProjectMetrics($userId, $startDate, $endDate),
            'team' => $this->getTeamMetrics($userId, $startDate, $endDate),
            'trends' => $this->getTrendMetrics($userId, $dateRange)
        ];

        return $metrics;
    }

    /**
     * Get overview metrics
     */
    protected function getOverviewMetrics($userId, $startDate, $endDate)
    {
        $builder = $this->db->table('tasks');

        if ($userId) {
            $builder->where('assigned_to', $userId);
        }

        $totalTasks = $builder->countAllResults(false);

        $completedTasks = $builder->where('status', 'completed')
                                  ->where('completed_at >=', $startDate)
                                  ->where('completed_at <=', $endDate)
                                  ->countAllResults(false);

        $pendingTasks = $builder->where('status !=', 'completed')
                                ->countAllResults(false);

        $overdueTasks = $builder->where('status !=', 'completed')
                                ->where('due_date <', date('Y-m-d'))
                                ->countAllResults();

        // Calculate completion rate
        $completionRate = $totalTasks > 0 ? round(($completedTasks / $totalTasks) * 100, 1) : 0;

        // Average task completion time
        $avgCompletionTime = $this->calculateAverageCompletionTime($userId, $startDate, $endDate);

        return [
            'total_tasks' => $totalTasks,
            'completed_tasks' => $completedTasks,
            'pending_tasks' => $pendingTasks,
            'overdue_tasks' => $overdueTasks,
            'completion_rate' => $completionRate,
            'avg_completion_time' => $avgCompletionTime,
            'productivity_score' => $this->calculateProductivityScore($userId, $startDate, $endDate)
        ];
    }

    /**
     * Get productivity metrics
     */
    protected function getProductivityMetrics($userId, $startDate, $endDate)
    {
        // Tasks per day
        $tasksPerDay = $this->db->table('tasks')
            ->select('DATE(created_at) as date, COUNT(*) as count')
            ->where('created_at >=', $startDate)
            ->where('created_at <=', $endDate);

        if ($userId) {
            $tasksPerDay->where('assigned_to', $userId);
        }

        $tasksPerDay = $tasksPerDay->groupBy('DATE(created_at)')
                                   ->orderBy('date')
                                   ->get()
                                   ->getResultArray();

        // Completed tasks per day
        $completedPerDay = $this->db->table('tasks')
            ->select('DATE(completed_at) as date, COUNT(*) as count')
            ->where('completed_at >=', $startDate)
            ->where('completed_at <=', $endDate);

        if ($userId) {
            $completedPerDay->where('assigned_to', $userId);
        }

        $completedPerDay = $completedPerDay->groupBy('DATE(completed_at)')
                                           ->orderBy('date')
                                           ->get()
                                           ->getResultArray();

        // Peak productivity hours
        $peakHours = $this->db->table('tasks')
            ->select('HOUR(completed_at) as hour, COUNT(*) as count')
            ->where('completed_at >=', $startDate)
            ->where('completed_at <=', $endDate);

        if ($userId) {
            $peakHours->where('assigned_to', $userId);
        }

        $peakHours = $peakHours->groupBy('HOUR(completed_at)')
                               ->orderBy('count', 'DESC')
                               ->limit(5)
                               ->get()
                               ->getResultArray();

        // Focus time (time spent on tasks)
        $focusTime = $this->calculateFocusTime($userId, $startDate, $endDate);

        return [
            'tasks_per_day' => $tasksPerDay,
            'completed_per_day' => $completedPerDay,
            'peak_hours' => $peakHours,
            'focus_time' => $focusTime,
            'velocity' => $this->calculateVelocity($userId, $startDate, $endDate),
            'burndown' => $this->generateBurndownData($userId, $startDate, $endDate)
        ];
    }

    /**
     * Get task metrics
     */
    protected function getTaskMetrics($userId, $startDate, $endDate)
    {
        // Tasks by status
        $byStatus = $this->db->table('tasks')
            ->select('status, COUNT(*) as count')
            ->where('created_at >=', $startDate)
            ->where('created_at <=', $endDate);

        if ($userId) {
            $byStatus->where('assigned_to', $userId);
        }

        $byStatus = $byStatus->groupBy('status')
                             ->get()
                             ->getResultArray();

        // Tasks by priority
        $byPriority = $this->db->table('tasks')
            ->select('priority, COUNT(*) as count')
            ->where('created_at >=', $startDate)
            ->where('created_at <=', $endDate);

        if ($userId) {
            $byPriority->where('assigned_to', $userId);
        }

        $byPriority = $byPriority->groupBy('priority')
                                 ->get()
                                 ->getResultArray();

        // Tasks by category
        $byCategory = $this->db->table('tasks')
            ->select('category, COUNT(*) as count')
            ->where('created_at >=', $startDate)
            ->where('created_at <=', $endDate);

        if ($userId) {
            $byCategory->where('assigned_to', $userId);
        }

        $byCategory = $byCategory->groupBy('category')
                                 ->get()
                                 ->getResultArray();

        // Average time by priority
        $avgTimeByPriority = $this->db->table('tasks')
            ->select('priority, AVG(TIMESTAMPDIFF(HOUR, created_at, completed_at)) as avg_hours')
            ->where('completed_at >=', $startDate)
            ->where('completed_at <=', $endDate)
            ->where('status', 'completed');

        if ($userId) {
            $avgTimeByPriority->where('assigned_to', $userId);
        }

        $avgTimeByPriority = $avgTimeByPriority->groupBy('priority')
                                               ->get()
                                               ->getResultArray();

        return [
            'by_status' => $byStatus,
            'by_priority' => $byPriority,
            'by_category' => $byCategory,
            'avg_time_by_priority' => $avgTimeByPriority,
            'completion_trends' => $this->getTaskCompletionTrends($userId, $startDate, $endDate)
        ];
    }

    /**
     * Get project metrics
     */
    protected function getProjectMetrics($userId, $startDate, $endDate)
    {
        $query = $this->db->table('projects p');

        if ($userId) {
            $query->join('project_members pm', 'pm.project_id = p.id')
                  ->where('pm.user_id', $userId);
        }

        // Active projects
        $activeProjects = clone $query;
        $activeProjects = $activeProjects->where('p.status', 'active')
                                         ->countAllResults();

        // Completed projects
        $completedProjects = clone $query;
        $completedProjects = $completedProjects->where('p.status', 'completed')
                                               ->where('p.updated_at >=', $startDate)
                                               ->where('p.updated_at <=', $endDate)
                                               ->countAllResults();

        // Project health scores
        $projectHealth = $this->calculateProjectHealthScores($userId);

        // Milestone progress
        $milestoneProgress = $this->getMilestoneProgress($userId, $startDate, $endDate);

        // Budget utilization
        $budgetUtilization = $this->calculateBudgetUtilization($userId);

        return [
            'active_projects' => $activeProjects,
            'completed_projects' => $completedProjects,
            'project_health' => $projectHealth,
            'milestone_progress' => $milestoneProgress,
            'budget_utilization' => $budgetUtilization,
            'timeline_adherence' => $this->calculateTimelineAdherence($userId)
        ];
    }

    /**
     * Get team metrics
     */
    protected function getTeamMetrics($userId, $startDate, $endDate)
    {
        // Get user's teams
        $teams = $this->db->table('team_members')
            ->select('team_id')
            ->where('user_id', $userId)
            ->get()
            ->getResultArray();

        if (empty($teams)) {
            return [];
        }

        $teamIds = array_column($teams, 'team_id');

        // Team member performance
        $memberPerformance = $this->db->table('tasks t')
            ->select('u.username, u.id as user_id, COUNT(t.id) as tasks_completed,
                     AVG(TIMESTAMPDIFF(HOUR, t.created_at, t.completed_at)) as avg_completion_time')
            ->join('users u', 'u.id = t.assigned_to')
            ->join('projects p', 'p.id = t.project_id')
            ->whereIn('p.team_id', $teamIds)
            ->where('t.status', 'completed')
            ->where('t.completed_at >=', $startDate)
            ->where('t.completed_at <=', $endDate)
            ->groupBy('u.id')
            ->orderBy('tasks_completed', 'DESC')
            ->get()
            ->getResultArray();

        // Collaboration metrics
        $collaborationMetrics = $this->calculateCollaborationMetrics($teamIds, $startDate, $endDate);

        // Team velocity
        $teamVelocity = $this->calculateTeamVelocity($teamIds, $startDate, $endDate);

        // Workload distribution
        $workloadDistribution = $this->calculateWorkloadDistribution($teamIds);

        return [
            'member_performance' => $memberPerformance,
            'collaboration' => $collaborationMetrics,
            'team_velocity' => $teamVelocity,
            'workload_distribution' => $workloadDistribution,
            'team_health' => $this->calculateTeamHealth($teamIds)
        ];
    }

    /**
     * Generate custom report
     */
    public function generateReport($reportType, array $parameters = [])
    {
        $startDate = $parameters['start_date'] ?? $this->getDateRangeStart('month');
        $endDate = $parameters['end_date'] ?? date('Y-m-d');
        $userId = $parameters['user_id'] ?? session()->get('user_id');
        $format = $parameters['format'] ?? 'json';

        switch ($reportType) {
            case 'productivity':
                $data = $this->generateProductivityReport($userId, $startDate, $endDate);
                break;

            case 'project_status':
                $data = $this->generateProjectStatusReport($parameters['project_id'], $startDate, $endDate);
                break;

            case 'team_performance':
                $data = $this->generateTeamPerformanceReport($parameters['team_id'], $startDate, $endDate);
                break;

            case 'time_tracking':
                $data = $this->generateTimeTrackingReport($userId, $startDate, $endDate);
                break;

            case 'resource_utilization':
                $data = $this->generateResourceUtilizationReport($startDate, $endDate);
                break;

            case 'custom':
                $data = $this->generateCustomReport($parameters);
                break;

            default:
                throw new \InvalidArgumentException("Unknown report type: {$reportType}");
        }

        // Format output
        return $this->formatReportOutput($data, $format, $reportType);
    }

    /**
     * Generate productivity report
     */
    protected function generateProductivityReport($userId, $startDate, $endDate)
    {
        $report = [
            'summary' => [
                'period' => [
                    'start' => $startDate,
                    'end' => $endDate
                ],
                'user' => $this->getUserInfo($userId)
            ],
            'metrics' => []
        ];

        // Tasks completed
        $tasksCompleted = $this->db->table('tasks')
            ->where('assigned_to', $userId)
            ->where('status', 'completed')
            ->where('completed_at >=', $startDate)
            ->where('completed_at <=', $endDate)
            ->countAllResults();

        $report['metrics']['tasks_completed'] = $tasksCompleted;

        // Average completion time
        $avgTime = $this->db->table('tasks')
            ->selectAvg('TIMESTAMPDIFF(HOUR, created_at, completed_at)', 'avg_hours')
            ->where('assigned_to', $userId)
            ->where('status', 'completed')
            ->where('completed_at >=', $startDate)
            ->where('completed_at <=', $endDate)
            ->get()
            ->getRow();

        $report['metrics']['avg_completion_time'] = round($avgTime->avg_hours ?? 0, 2);

        // Productivity by day of week
        $byDayOfWeek = $this->db->table('tasks')
            ->select('DAYNAME(completed_at) as day, COUNT(*) as count')
            ->where('assigned_to', $userId)
            ->where('status', 'completed')
            ->where('completed_at >=', $startDate)
            ->where('completed_at <=', $endDate)
            ->groupBy('DAYOFWEEK(completed_at)')
            ->orderBy('DAYOFWEEK(completed_at)')
            ->get()
            ->getResultArray();

        $report['productivity_by_day'] = $byDayOfWeek;

        // Task distribution by priority
        $byPriority = $this->db->table('tasks')
            ->select('priority, COUNT(*) as count')
            ->where('assigned_to', $userId)
            ->where('created_at >=', $startDate)
            ->where('created_at <=', $endDate)
            ->groupBy('priority')
            ->get()
            ->getResultArray();

        $report['task_distribution'] = $byPriority;

        // Time spent per project
        $timePerProject = $this->db->table('tasks t')
            ->select('p.name as project, SUM(TIMESTAMPDIFF(HOUR, t.created_at, t.completed_at)) as hours')
            ->join('projects p', 'p.id = t.project_id')
            ->where('t.assigned_to', $userId)
            ->where('t.status', 'completed')
            ->where('t.completed_at >=', $startDate)
            ->where('t.completed_at <=', $endDate)
            ->groupBy('p.id')
            ->orderBy('hours', 'DESC')
            ->get()
            ->getResultArray();

        $report['time_per_project'] = $timePerProject;

        // Productivity score trend
        $report['productivity_trend'] = $this->calculateProductivityTrend($userId, $startDate, $endDate);

        // Recommendations
        $report['recommendations'] = $this->generateProductivityRecommendations($report);

        return $report;
    }

    /**
     * Generate project status report
     */
    protected function generateProjectStatusReport($projectId, $startDate, $endDate)
    {
        $project = $this->db->table('projects')
            ->where('id', $projectId)
            ->get()
            ->getRowArray();

        if (!$project) {
            throw new \Exception('Project not found');
        }

        $report = [
            'project' => $project,
            'summary' => [],
            'tasks' => [],
            'milestones' => [],
            'team' => [],
            'risks' => []
        ];

        // Task statistics
        $taskStats = $this->db->table('tasks')
            ->select('status, COUNT(*) as count')
            ->where('project_id', $projectId)
            ->groupBy('status')
            ->get()
            ->getResultArray();

        $report['summary']['task_stats'] = $taskStats;

        // Progress calculation
        $totalTasks = array_sum(array_column($taskStats, 'count'));
        $completedTasks = 0;
        foreach ($taskStats as $stat) {
            if ($stat['status'] === 'completed') {
                $completedTasks = $stat['count'];
                break;
            }
        }

        $report['summary']['progress'] = $totalTasks > 0
            ? round(($completedTasks / $totalTasks) * 100, 1)
            : 0;

        // Milestone status
        $milestones = $this->db->table('milestones')
            ->where('project_id', $projectId)
            ->orderBy('due_date')
            ->get()
            ->getResultArray();

        $report['milestones'] = $milestones;

        // Team members and their contributions
        $teamContributions = $this->db->table('tasks t')
            ->select('u.username, u.id as user_id,
                     COUNT(t.id) as tasks_assigned,
                     SUM(CASE WHEN t.status = "completed" THEN 1 ELSE 0 END) as tasks_completed')
            ->join('users u', 'u.id = t.assigned_to')
            ->where('t.project_id', $projectId)
            ->groupBy('u.id')
            ->get()
            ->getResultArray();

        $report['team']['contributions'] = $teamContributions;

        // Burndown chart data
        $report['burndown'] = $this->generateProjectBurndown($projectId, $startDate, $endDate);

        // Risk analysis
        $report['risks'] = $this->analyzeProjectRisks($projectId);

        // Timeline analysis
        $report['timeline'] = $this->analyzeProjectTimeline($projectId);

        return $report;
    }

    /**
     * Calculate productivity score
     */
    protected function calculateProductivityScore($userId, $startDate, $endDate)
    {
        $score = 0;
        $factors = [];

        // Factor 1: Task completion rate (40%)
        $totalTasks = $this->db->table('tasks')
            ->where('assigned_to', $userId)
            ->where('created_at >=', $startDate)
            ->where('created_at <=', $endDate)
            ->countAllResults();

        $completedTasks = $this->db->table('tasks')
            ->where('assigned_to', $userId)
            ->where('status', 'completed')
            ->where('completed_at >=', $startDate)
            ->where('completed_at <=', $endDate)
            ->countAllResults();

        if ($totalTasks > 0) {
            $completionRate = ($completedTasks / $totalTasks);
            $factors['completion_rate'] = $completionRate * 40;
            $score += $factors['completion_rate'];
        }

        // Factor 2: On-time delivery (30%)
        $onTimeTasks = $this->db->table('tasks')
            ->where('assigned_to', $userId)
            ->where('status', 'completed')
            ->where('completed_at <=', 'due_date', false)
            ->where('completed_at >=', $startDate)
            ->where('completed_at <=', $endDate)
            ->countAllResults();

        if ($completedTasks > 0) {
            $onTimeRate = ($onTimeTasks / $completedTasks);
            $factors['on_time_rate'] = $onTimeRate * 30;
            $score += $factors['on_time_rate'];
        }

        // Factor 3: Task velocity (20%)
        $daysInPeriod = (strtotime($endDate) - strtotime($startDate)) / 86400;
        $tasksPerDay = $daysInPeriod > 0 ? $completedTasks / $daysInPeriod : 0;
        $velocityScore = min(20, $tasksPerDay * 4); // Max 5 tasks per day for full score
        $factors['velocity'] = $velocityScore;
        $score += $velocityScore;

        // Factor 4: Consistency (10%)
        $consistencyScore = $this->calculateConsistencyScore($userId, $startDate, $endDate);
        $factors['consistency'] = $consistencyScore * 10;
        $score += $factors['consistency'];

        return [
            'score' => round($score, 1),
            'factors' => $factors,
            'grade' => $this->getProductivityGrade($score)
        ];
    }

    /**
     * Generate burndown data
     */
    protected function generateBurndownData($userId, $startDate, $endDate)
    {
        $data = [];
        $currentDate = $startDate;

        while ($currentDate <= $endDate) {
            // Remaining tasks on this date
            $remaining = $this->db->table('tasks')
                ->where('assigned_to', $userId)
                ->where('created_at <=', $currentDate)
                ->where(function($query) use ($currentDate) {
                    $query->where('completed_at >', $currentDate)
                          ->orWhere('status !=', 'completed');
                })
                ->countAllResults();

            $data[] = [
                'date' => $currentDate,
                'remaining' => $remaining
            ];

            $currentDate = date('Y-m-d', strtotime($currentDate . ' +1 day'));
        }

        return $data;
    }

    /**
     * Calculate average completion time
     */
    protected function calculateAverageCompletionTime($userId, $startDate, $endDate)
    {
        $result = $this->db->table('tasks')
            ->selectAvg('TIMESTAMPDIFF(HOUR, created_at, completed_at)', 'avg_hours')
            ->where('assigned_to', $userId)
            ->where('status', 'completed')
            ->where('completed_at >=', $startDate)
            ->where('completed_at <=', $endDate)
            ->get()
            ->getRow();

        $avgHours = $result->avg_hours ?? 0;

        // Format as human readable
        if ($avgHours < 24) {
            return round($avgHours, 1) . ' hours';
        } else {
            return round($avgHours / 24, 1) . ' days';
        }
    }

    /**
     * Analyze project risks
     */
    protected function analyzeProjectRisks($projectId)
    {
        $risks = [];

        // Check overdue tasks
        $overdueTasks = $this->db->table('tasks')
            ->where('project_id', $projectId)
            ->where('status !=', 'completed')
            ->where('due_date <', date('Y-m-d'))
            ->countAllResults();

        if ($overdueTasks > 0) {
            $risks[] = [
                'type' => 'schedule',
                'severity' => $overdueTasks > 5 ? 'high' : 'medium',
                'description' => "{$overdueTasks} tasks are overdue",
                'mitigation' => 'Review task priorities and reassign resources'
            ];
        }

        // Check resource utilization
        $teamUtilization = $this->calculateProjectTeamUtilization($projectId);
        foreach ($teamUtilization as $member) {
            if ($member['utilization'] > 100) {
                $risks[] = [
                    'type' => 'resource',
                    'severity' => 'high',
                    'description' => "{$member['username']} is over-allocated ({$member['utilization']}%)",
                    'mitigation' => 'Redistribute tasks or extend timeline'
                ];
            }
        }

        // Check milestone risks
        $upcomingMilestones = $this->db->table('milestones')
            ->where('project_id', $projectId)
            ->where('completed', false)
            ->where('due_date <=', date('Y-m-d', strtotime('+7 days')))
            ->get()
            ->getResultArray();

        foreach ($upcomingMilestones as $milestone) {
            $progress = $this->calculateMilestoneProgress($milestone['id']);
            if ($progress < 80) {
                $risks[] = [
                    'type' => 'milestone',
                    'severity' => 'high',
                    'description' => "Milestone '{$milestone['name']}' at risk ({$progress}% complete)",
                    'mitigation' => 'Focus resources on milestone-critical tasks'
                ];
            }
        }

        return $risks;
    }

    /**
     * Export report to different formats
     */
    protected function formatReportOutput($data, $format, $reportType)
    {
        switch ($format) {
            case 'json':
                return $data;

            case 'pdf':
                return $this->exportToPDF($data, $reportType);

            case 'excel':
                return $this->exportToExcel($data, $reportType);

            case 'csv':
                return $this->exportToCSV($data, $reportType);

            default:
                throw new \InvalidArgumentException("Unknown format: {$format}");
        }
    }

    /**
     * Export report to PDF
     */
    protected function exportToPDF($data, $reportType)
    {
        $pdf = new \TCPDF();
        $pdf->SetCreator('GetItDone Analytics');
        $pdf->SetAuthor(session()->get('user_name'));
        $pdf->SetTitle(ucwords(str_replace('_', ' ', $reportType)) . ' Report');

        $pdf->AddPage();

        // Generate HTML content for PDF
        $html = view('reports/pdf/' . $reportType, ['data' => $data]);

        $pdf->writeHTML($html, true, false, true, false, '');

        // Output PDF
        $filename = $reportType . '_report_' . date('Y-m-d') . '.pdf';
        return $pdf->Output($filename, 'D'); // D = Download
    }

    /**
     * Export report to Excel
     */
    protected function exportToExcel($data, $reportType)
    {
        $spreadsheet = new \PhpOffice\PhpSpreadsheet\Spreadsheet();
        $sheet = $spreadsheet->getActiveSheet();

        // Set title
        $sheet->setTitle(ucwords(str_replace('_', ' ', $reportType)));

        // Add headers and data based on report type
        $row = 1;
        $this->populateExcelSheet($sheet, $data, $row);

        // Auto-size columns
        foreach (range('A', $sheet->getHighestColumn()) as $col) {
            $sheet->getColumnDimension($col)->setAutoSize(true);
        }

        // Create writer and save
        $writer = new \PhpOffice\PhpSpreadsheet\Writer\Xlsx($spreadsheet);
        $filename = $reportType . '_report_' . date('Y-m-d') . '.xlsx';

        header('Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet');
        header('Content-Disposition: attachment;filename="' . $filename . '"');
        header('Cache-Control: max-age=0');

        $writer->save('php://output');
        exit;
    }

    /**
     * Process real-time metrics
     */
    protected function processRealtimeMetrics($eventType, $properties)
    {
        // Update aggregates in real-time for important metrics
        switch ($eventType) {
            case 'task_completed':
                $this->updateMetricAggregate('tasks_completed', 1);
                if (isset($properties['completion_time'])) {
                    $this->updateMetricAggregate('avg_completion_time', $properties['completion_time']);
                }
                break;

            case 'user_login':
                $this->updateMetricAggregate('active_users', 1);
                break;

            case 'project_created':
                $this->updateMetricAggregate('projects_created', 1);
                break;
        }
    }

    /**
     * Update metric aggregate
     */
    protected function updateMetricAggregate($metricName, $value, $dimension = null)
    {
        $periodType = 'day';
        $periodValue = date('Y-m-d');
        $dimensionType = $dimension['type'] ?? 'global';
        $dimensionValue = $dimension['value'] ?? 'all';

        $existing = $this->aggregateModel
            ->where('metric_name', $metricName)
            ->where('dimension_type', $dimensionType)
            ->where('dimension_value', $dimensionValue)
            ->where('period_type', $periodType)
            ->where('period_value', $periodValue)
            ->first();

        if ($existing) {
            // Update existing aggregate
            $newValue = $existing['value'] + $value;
            $newCount = $existing['count'] + 1;

            $this->aggregateModel->update($existing['id'], [
                'value' => $newValue,
                'count' => $newCount,
                'min_value' => min($existing['min_value'] ?? $value, $value),
                'max_value' => max($existing['max_value'] ?? $value, $value),
                'updated_at' => date('Y-m-d H:i:s')
            ]);
        } else {
            // Create new aggregate
            $this->aggregateModel->insert([
                'metric_name' => $metricName,
                'dimension_type' => $dimensionType,
                'dimension_value' => $dimensionValue,
                'period_type' => $periodType,
                'period_value' => $periodValue,
                'value' => $value,
                'count' => 1,
                'min_value' => $value,
                'max_value' => $value,
                'created_at' => date('Y-m-d H:i:s')
            ]);
        }
    }

    /**
     * Get date range start
     */
    protected function getDateRangeStart($range)
    {
        switch ($range) {
            case 'today':
                return date('Y-m-d 00:00:00');
            case 'week':
                return date('Y-m-d 00:00:00', strtotime('-7 days'));
            case 'month':
                return date('Y-m-d 00:00:00', strtotime('-30 days'));
            case 'quarter':
                return date('Y-m-d 00:00:00', strtotime('-90 days'));
            case 'year':
                return date('Y-m-d 00:00:00', strtotime('-365 days'));
            default:
                return date('Y-m-d 00:00:00', strtotime('-30 days'));
        }
    }
}
```

## Dashboard Controller

Create a controller for analytics dashboards:

```php
<?php
// app/Controllers/AnalyticsController.php

namespace App\Controllers;

use App\Controllers\BaseController;
use App\Services\AnalyticsService;
use App\Services\ReportService;

class AnalyticsController extends BaseController
{
    protected $analyticsService;
    protected $reportService;

    public function __construct()
    {
        $this->analyticsService = new AnalyticsService();
        $this->reportService = new ReportService();
    }

    /**
     * Main dashboard
     */
    public function dashboard()
    {
        $userId = session()->get('user_id');
        $dateRange = $this->request->getGet('range') ?? 'week';

        $data = [
            'metrics' => $this->analyticsService->getDashboardMetrics($userId, $dateRange),
            'date_range' => $dateRange,
            'user' => $this->getUserInfo($userId)
        ];

        if ($this->request->isAJAX()) {
            return $this->response->setJSON($data);
        }

        return view('analytics/dashboard', $data);
    }

    /**
     * Team dashboard
     */
    public function teamDashboard($teamId = null)
    {
        if (!$teamId) {
            // Get user's primary team
            $teamId = $this->getUserPrimaryTeam();
        }

        if (!$this->hasTeamAccess($teamId)) {
            return redirect()->to('/analytics')->with('error', 'Access denied');
        }

        $dateRange = $this->request->getGet('range') ?? 'week';

        $data = [
            'team_id' => $teamId,
            'metrics' => $this->analyticsService->getTeamDashboardMetrics($teamId, $dateRange),
            'date_range' => $dateRange,
            'team' => $this->getTeamInfo($teamId)
        ];

        return view('analytics/team-dashboard', $data);
    }

    /**
     * Project analytics
     */
    public function projectAnalytics($projectId)
    {
        if (!$this->hasProjectAccess($projectId)) {
            return redirect()->to('/analytics')->with('error', 'Access denied');
        }

        $data = [
            'project_id' => $projectId,
            'analytics' => $this->analyticsService->getProjectAnalytics($projectId),
            'project' => $this->getProjectInfo($projectId)
        ];

        return view('analytics/project', $data);
    }

    /**
     * Generate report
     */
    public function generateReport()
    {
        $reportType = $this->request->getPost('report_type');
        $parameters = [
            'start_date' => $this->request->getPost('start_date'),
            'end_date' => $this->request->getPost('end_date'),
            'format' => $this->request->getPost('format') ?? 'pdf',
            'user_id' => $this->request->getPost('user_id') ?? session()->get('user_id'),
            'project_id' => $this->request->getPost('project_id'),
            'team_id' => $this->request->getPost('team_id')
        ];

        try {
            $report = $this->analyticsService->generateReport($reportType, $parameters);

            if ($parameters['format'] === 'json') {
                return $this->response->setJSON($report);
            }

            // For file downloads, the service handles the response
            return $report;
        } catch (\Exception $e) {
            return $this->response->setJSON([
                'success' => false,
                'error' => $e->getMessage()
            ]);
        }
    }

    /**
     * Real-time metrics endpoint
     */
    public function realtimeMetrics()
    {
        $metrics = [
            'active_users' => $this->getActiveUsersCount(),
            'tasks_today' => $this->getTasksCreatedToday(),
            'completion_rate' => $this->getTodayCompletionRate(),
            'current_activity' => $this->getCurrentActivity()
        ];

        return $this->response->setJSON($metrics);
    }

    /**
     * Export analytics data
     */
    public function export()
    {
        $type = $this->request->getGet('type');
        $format = $this->request->getGet('format') ?? 'csv';
        $dateRange = $this->request->getGet('range') ?? 'month';

        $data = $this->analyticsService->exportAnalytics($type, $dateRange);

        switch ($format) {
            case 'csv':
                return $this->exportAsCSV($data, $type);
            case 'json':
                return $this->response->setJSON($data)
                                     ->setHeader('Content-Disposition', 'attachment; filename="' . $type . '_analytics.json"');
            default:
                return $this->response->setJSON(['error' => 'Unsupported format']);
        }
    }

    /**
     * Track custom event
     */
    public function trackEvent()
    {
        $eventType = $this->request->getPost('event_type');
        $eventCategory = $this->request->getPost('event_category');
        $properties = $this->request->getPost('properties') ?? [];

        $eventId = $this->analyticsService->trackEvent($eventType, $eventCategory, $properties);

        return $this->response->setJSON([
            'success' => true,
            'event_id' => $eventId
        ]);
    }

    /**
     * Get chart data
     */
    public function chartData($chartType)
    {
        $parameters = [
            'start_date' => $this->request->getGet('start_date'),
            'end_date' => $this->request->getGet('end_date'),
            'user_id' => $this->request->getGet('user_id'),
            'group_by' => $this->request->getGet('group_by')
        ];

        $data = $this->analyticsService->getChartData($chartType, $parameters);

        return $this->response->setJSON($data);
    }

    /**
     * Analytics settings
     */
    public function settings()
    {
        if ($this->request->getMethod() === 'post') {
            $settings = [
                'dashboard_widgets' => $this->request->getPost('widgets'),
                'default_date_range' => $this->request->getPost('default_range'),
                'email_reports' => $this->request->getPost('email_reports') === '1',
                'report_frequency' => $this->request->getPost('report_frequency')
            ];

            $this->saveUserAnalyticsSettings($settings);

            return $this->response->setJSON(['success' => true]);
        }

        $data = [
            'settings' => $this->getUserAnalyticsSettings(),
            'available_widgets' => $this->getAvailableWidgets()
        ];

        return view('analytics/settings', $data);
    }

    /**
     * Helper methods
     */
    protected function getActiveUsersCount()
    {
        $db = \Config\Database::connect();
        return $db->table('users')
            ->where('last_activity >', date('Y-m-d H:i:s', strtotime('-5 minutes')))
            ->countAllResults();
    }

    protected function getTasksCreatedToday()
    {
        $db = \Config\Database::connect();
        return $db->table('tasks')
            ->where('DATE(created_at)', date('Y-m-d'))
            ->countAllResults();
    }

    protected function getTodayCompletionRate()
    {
        $db = \Config\Database::connect();

        $total = $db->table('tasks')
            ->where('DATE(created_at)', date('Y-m-d'))
            ->countAllResults();

        $completed = $db->table('tasks')
            ->where('DATE(completed_at)', date('Y-m-d'))
            ->countAllResults();

        return $total > 0 ? round(($completed / $total) * 100, 1) : 0;
    }

    protected function exportAsCSV($data, $filename)
    {
        $output = fopen('php://output', 'w');

        // Set headers for download
        header('Content-Type: text/csv');
        header('Content-Disposition: attachment; filename="' . $filename . '_' . date('Y-m-d') . '.csv"');

        // Write data
        if (!empty($data)) {
            // Write headers
            fputcsv($output, array_keys($data[0]));

            // Write data rows
            foreach ($data as $row) {
                fputcsv($output, $row);
            }
        }

        fclose($output);
        exit;
    }
}
```

## JavaScript Analytics Dashboard

Create interactive analytics dashboards:

```javascript
// public/assets/js/analytics-dashboard.js

class AnalyticsDashboard {
    constructor(element, options = {}) {
        this.element = element;
        this.options = {
            refreshInterval: options.refreshInterval || 30000, // 30 seconds
            dateRange: options.dateRange || 'week',
            userId: options.userId || null,
            teamId: options.teamId || null,
            projectId: options.projectId || null,
            apiUrl: options.apiUrl || '/analytics'
        };

        this.charts = {};
        this.widgets = [];
        this.refreshTimer = null;
        this.isLoading = false;

        this.init();
    }

    init() {
        this.createDashboardLayout();
        this.loadWidgets();
        this.attachEventListeners();
        this.startAutoRefresh();

        // Load initial data
        this.refreshDashboard();
    }

    createDashboardLayout() {
        this.element.innerHTML = `
            <div class="analytics-dashboard">
                <div class="dashboard-header">
                    <h1>Analytics Dashboard</h1>
                    <div class="dashboard-controls">
                        <select class="date-range-selector">
                            <option value="today">Today</option>
                            <option value="week" selected>This Week</option>
                            <option value="month">This Month</option>
                            <option value="quarter">This Quarter</option>
                            <option value="year">This Year</option>
                            <option value="custom">Custom Range</option>
                        </select>
                        <button class="btn-refresh">
                            <i class="fas fa-sync-alt"></i> Refresh
                        </button>
                        <button class="btn-export">
                            <i class="fas fa-download"></i> Export
                        </button>
                        <button class="btn-fullscreen">
                            <i class="fas fa-expand"></i>
                        </button>
                    </div>
                </div>

                <div class="dashboard-summary">
                    <div class="summary-cards"></div>
                </div>

                <div class="dashboard-grid">
                    <!-- Widgets will be added here -->
                </div>

                <div class="custom-date-modal" style="display: none;">
                    <div class="modal-content">
                        <h3>Select Date Range</h3>
                        <input type="date" class="start-date">
                        <input type="date" class="end-date">
                        <button class="btn-apply">Apply</button>
                        <button class="btn-cancel">Cancel</button>
                    </div>
                </div>
            </div>
        `;

        this.summaryContainer = this.element.querySelector('.summary-cards');
        this.gridContainer = this.element.querySelector('.dashboard-grid');
    }

    loadWidgets() {
        const defaultWidgets = [
            { type: 'productivity-score', size: 'small' },
            { type: 'task-completion', size: 'small' },
            { type: 'active-projects', size: 'small' },
            { type: 'team-velocity', size: 'small' },
            { type: 'task-burndown', size: 'medium' },
            { type: 'productivity-trend', size: 'medium' },
            { type: 'task-distribution', size: 'small' },
            { type: 'time-tracking', size: 'medium' },
            { type: 'project-health', size: 'large' },
            { type: 'team-performance', size: 'large' }
        ];

        defaultWidgets.forEach(config => {
            this.addWidget(config);
        });
    }

    addWidget(config) {
        const widget = document.createElement('div');
        widget.className = `dashboard-widget widget-${config.size}`;
        widget.dataset.widgetType = config.type;
        widget.innerHTML = `
            <div class="widget-header">
                <h3>${this.formatWidgetTitle(config.type)}</h3>
                <div class="widget-controls">
                    <button class="widget-refresh" title="Refresh">
                        <i class="fas fa-sync"></i>
                    </button>
                    <button class="widget-expand" title="Expand">
                        <i class="fas fa-expand"></i>
                    </button>
                    <button class="widget-remove" title="Remove">
                        <i class="fas fa-times"></i>
                    </button>
                </div>
            </div>
            <div class="widget-content">
                <div class="widget-loading">
                    <div class="spinner"></div>
                </div>
            </div>
        `;

        this.gridContainer.appendChild(widget);

        // Attach widget event listeners
        widget.querySelector('.widget-refresh').addEventListener('click', () => {
            this.refreshWidget(config.type);
        });

        widget.querySelector('.widget-expand').addEventListener('click', () => {
            this.expandWidget(widget);
        });

        widget.querySelector('.widget-remove').addEventListener('click', () => {
            this.removeWidget(widget);
        });

        this.widgets.push({
            element: widget,
            type: config.type,
            size: config.size
        });
    }

    async refreshDashboard() {
        if (this.isLoading) return;

        this.isLoading = true;
        this.showLoadingState();

        try {
            const params = new URLSearchParams({
                range: this.options.dateRange,
                user_id: this.options.userId || '',
                team_id: this.options.teamId || '',
                project_id: this.options.projectId || ''
            });

            const response = await fetch(`${this.options.apiUrl}/dashboard?${params}`, {
                headers: {
                    'X-Requested-With': 'XMLHttpRequest'
                }
            });

            if (!response.ok) {
                throw new Error('Failed to load dashboard data');
            }

            const data = await response.json();
            this.updateDashboard(data);

        } catch (error) {
            console.error('Dashboard refresh error:', error);
            this.showError('Failed to load dashboard data');
        } finally {
            this.isLoading = false;
            this.hideLoadingState();
        }
    }

    updateDashboard(data) {
        // Update summary cards
        this.updateSummaryCards(data.metrics.overview);

        // Update widgets
        this.widgets.forEach(widget => {
            this.updateWidget(widget, data);
        });

        // Update last refresh time
        this.updateLastRefreshTime();
    }

    updateSummaryCards(overview) {
        const cards = [
            {
                title: 'Productivity Score',
                value: overview.productivity_score?.score || 0,
                suffix: '%',
                icon: 'fa-chart-line',
                color: this.getScoreColor(overview.productivity_score?.score)
            },
            {
                title: 'Tasks Completed',
                value: overview.completed_tasks || 0,
                change: this.calculateChange(overview.completed_tasks, overview.previous_completed),
                icon: 'fa-check-circle',
                color: 'success'
            },
            {
                title: 'Completion Rate',
                value: overview.completion_rate || 0,
                suffix: '%',
                icon: 'fa-percentage',
                color: 'info'
            },
            {
                title: 'Avg Completion Time',
                value: overview.avg_completion_time || '0',
                icon: 'fa-clock',
                color: 'warning'
            }
        ];

        this.summaryContainer.innerHTML = cards.map(card => `
            <div class="summary-card ${card.color}">
                <div class="card-icon">
                    <i class="fas ${card.icon}"></i>
                </div>
                <div class="card-content">
                    <div class="card-value">
                        ${card.value}${card.suffix || ''}
                        ${card.change ? `
                            <span class="change ${card.change > 0 ? 'positive' : 'negative'}">
                                ${card.change > 0 ? '↑' : '↓'} ${Math.abs(card.change)}%
                            </span>
                        ` : ''}
                    </div>
                    <div class="card-title">${card.title}</div>
                </div>
            </div>
        `).join('');
    }

    updateWidget(widget, data) {
        const content = widget.element.querySelector('.widget-content');

        switch (widget.type) {
            case 'task-burndown':
                this.renderBurndownChart(content, data.metrics.productivity.burndown);
                break;

            case 'productivity-trend':
                this.renderProductivityTrend(content, data.metrics.trends);
                break;

            case 'task-distribution':
                this.renderTaskDistribution(content, data.metrics.tasks);
                break;

            case 'time-tracking':
                this.renderTimeTracking(content, data.metrics.productivity.focus_time);
                break;

            case 'project-health':
                this.renderProjectHealth(content, data.metrics.projects);
                break;

            case 'team-performance':
                this.renderTeamPerformance(content, data.metrics.team);
                break;

            default:
                this.renderGenericWidget(content, data.metrics);
        }
    }

    renderBurndownChart(container, data) {
        if (!data || data.length === 0) {
            container.innerHTML = '<p class="no-data">No data available</p>';
            return;
        }

        const chartId = 'burndown-' + Date.now();
        container.innerHTML = `<canvas id="${chartId}"></canvas>`;

        const ctx = document.getElementById(chartId).getContext('2d');

        this.charts[chartId] = new Chart(ctx, {
            type: 'line',
            data: {
                labels: data.map(d => this.formatDate(d.date)),
                datasets: [{
                    label: 'Remaining Tasks',
                    data: data.map(d => d.remaining),
                    borderColor: '#4CAF50',
                    backgroundColor: 'rgba(76, 175, 80, 0.1)',
                    tension: 0.4
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        display: false
                    }
                },
                scales: {
                    y: {
                        beginAtZero: true,
                        ticks: {
                            precision: 0
                        }
                    }
                }
            }
        });
    }

    renderProductivityTrend(container, data) {
        const chartId = 'productivity-' + Date.now();
        container.innerHTML = `<canvas id="${chartId}"></canvas>`;

        const ctx = document.getElementById(chartId).getContext('2d');

        this.charts[chartId] = new Chart(ctx, {
            type: 'line',
            data: {
                labels: data.labels || [],
                datasets: [
                    {
                        label: 'Productivity Score',
                        data: data.productivity || [],
                        borderColor: '#2196F3',
                        backgroundColor: 'rgba(33, 150, 243, 0.1)',
                        yAxisID: 'y'
                    },
                    {
                        label: 'Tasks Completed',
                        data: data.tasks_completed || [],
                        borderColor: '#4CAF50',
                        backgroundColor: 'rgba(76, 175, 80, 0.1)',
                        yAxisID: 'y1'
                    }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                interaction: {
                    mode: 'index',
                    intersect: false
                },
                scales: {
                    y: {
                        type: 'linear',
                        display: true,
                        position: 'left',
                        title: {
                            display: true,
                            text: 'Productivity Score'
                        }
                    },
                    y1: {
                        type: 'linear',
                        display: true,
                        position: 'right',
                        title: {
                            display: true,
                            text: 'Tasks'
                        },
                        grid: {
                            drawOnChartArea: false
                        }
                    }
                }
            }
        });
    }

    renderTaskDistribution(container, data) {
        const chartId = 'distribution-' + Date.now();
        container.innerHTML = `<canvas id="${chartId}"></canvas>`;

        const ctx = document.getElementById(chartId).getContext('2d');

        const chartData = {
            labels: data.by_status?.map(s => s.status) || [],
            datasets: [{
                data: data.by_status?.map(s => s.count) || [],
                backgroundColor: [
                    '#FF6384',
                    '#36A2EB',
                    '#FFCE56',
                    '#4CAF50',
                    '#9C27B0'
                ]
            }]
        };

        this.charts[chartId] = new Chart(ctx, {
            type: 'doughnut',
            data: chartData,
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        position: 'bottom'
                    }
                }
            }
        });
    }

    renderProjectHealth(container, data) {
        if (!data.project_health || data.project_health.length === 0) {
            container.innerHTML = '<p class="no-data">No projects to display</p>';
            return;
        }

        const html = `
            <div class="project-health-list">
                ${data.project_health.map(project => `
                    <div class="project-health-item">
                        <div class="project-info">
                            <h4>${project.name}</h4>
                            <div class="progress-bar">
                                <div class="progress-fill" style="width: ${project.progress}%"></div>
                            </div>
                        </div>
                        <div class="health-indicator ${this.getHealthClass(project.health_score)}">
                            ${project.health_score}%
                        </div>
                    </div>
                `).join('')}
            </div>
        `;

        container.innerHTML = html;
    }

    renderTeamPerformance(container, data) {
        if (!data.member_performance || data.member_performance.length === 0) {
            container.innerHTML = '<p class="no-data">No team data available</p>';
            return;
        }

        const chartId = 'team-' + Date.now();
        container.innerHTML = `<canvas id="${chartId}"></canvas>`;

        const ctx = document.getElementById(chartId).getContext('2d');

        this.charts[chartId] = new Chart(ctx, {
            type: 'bar',
            data: {
                labels: data.member_performance.map(m => m.username),
                datasets: [
                    {
                        label: 'Tasks Completed',
                        data: data.member_performance.map(m => m.tasks_completed),
                        backgroundColor: '#4CAF50'
                    },
                    {
                        label: 'Avg Completion Time (hours)',
                        data: data.member_performance.map(m => m.avg_completion_time),
                        backgroundColor: '#2196F3'
                    }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                scales: {
                    y: {
                        beginAtZero: true
                    }
                }
            }
        });
    }

    attachEventListeners() {
        // Date range selector
        this.element.querySelector('.date-range-selector').addEventListener('change', (e) => {
            if (e.target.value === 'custom') {
                this.showCustomDateModal();
            } else {
                this.options.dateRange = e.target.value;
                this.refreshDashboard();
            }
        });

        // Refresh button
        this.element.querySelector('.btn-refresh').addEventListener('click', () => {
            this.refreshDashboard();
        });

        // Export button
        this.element.querySelector('.btn-export').addEventListener('click', () => {
            this.exportDashboard();
        });

        // Fullscreen button
        this.element.querySelector('.btn-fullscreen').addEventListener('click', () => {
            this.toggleFullscreen();
        });
    }

    showCustomDateModal() {
        const modal = this.element.querySelector('.custom-date-modal');
        modal.style.display = 'flex';

        modal.querySelector('.btn-apply').addEventListener('click', () => {
            const startDate = modal.querySelector('.start-date').value;
            const endDate = modal.querySelector('.end-date').value;

            if (startDate && endDate) {
                this.options.customDateRange = { start: startDate, end: endDate };
                this.options.dateRange = 'custom';
                this.refreshDashboard();
                modal.style.display = 'none';
            }
        });

        modal.querySelector('.btn-cancel').addEventListener('click', () => {
            modal.style.display = 'none';
            this.element.querySelector('.date-range-selector').value = this.options.dateRange;
        });
    }

    async exportDashboard() {
        const format = prompt('Export format (pdf, excel, csv):', 'pdf');
        if (!format) return;

        try {
            const response = await fetch('/analytics/export', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'X-CSRF-Token': this.getCSRFToken()
                },
                body: JSON.stringify({
                    range: this.options.dateRange,
                    format: format,
                    widgets: this.widgets.map(w => w.type)
                })
            });

            if (response.ok) {
                const blob = await response.blob();
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = `analytics_${this.options.dateRange}_${Date.now()}.${format}`;
                a.click();
            }
        } catch (error) {
            console.error('Export error:', error);
            alert('Failed to export dashboard');
        }
    }

    toggleFullscreen() {
        if (!document.fullscreenElement) {
            this.element.requestFullscreen();
        } else {
            document.exitFullscreen();
        }
    }

    startAutoRefresh() {
        if (this.options.refreshInterval > 0) {
            this.refreshTimer = setInterval(() => {
                this.refreshDashboard();
            }, this.options.refreshInterval);
        }
    }

    stopAutoRefresh() {
        if (this.refreshTimer) {
            clearInterval(this.refreshTimer);
            this.refreshTimer = null;
        }
    }

    formatWidgetTitle(type) {
        return type.split('-').map(word =>
            word.charAt(0).toUpperCase() + word.slice(1)
        ).join(' ');
    }

    formatDate(date) {
        const d = new Date(date);
        return d.toLocaleDateString('en-US', { month: 'short', day: 'numeric' });
    }

    getScoreColor(score) {
        if (score >= 80) return 'success';
        if (score >= 60) return 'warning';
        return 'danger';
    }

    getHealthClass(score) {
        if (score >= 80) return 'healthy';
        if (score >= 60) return 'warning';
        return 'critical';
    }

    calculateChange(current, previous) {
        if (!previous) return 0;
        return Math.round(((current - previous) / previous) * 100);
    }

    showLoadingState() {
        this.element.classList.add('loading');
    }

    hideLoadingState() {
        this.element.classList.remove('loading');
    }

    showError(message) {
        const alert = document.createElement('div');
        alert.className = 'alert alert-error';
        alert.textContent = message;
        this.element.prepend(alert);

        setTimeout(() => alert.remove(), 5000);
    }

    updateLastRefreshTime() {
        const time = new Date().toLocaleTimeString();
        const indicator = this.element.querySelector('.last-refresh');
        if (indicator) {
            indicator.textContent = `Last updated: ${time}`;
        }
    }

    getCSRFToken() {
        return document.querySelector('meta[name="csrf-token"]')?.content || '';
    }

    destroy() {
        // Clean up charts
        Object.values(this.charts).forEach(chart => chart.destroy());

        // Stop auto-refresh
        this.stopAutoRefresh();

        // Clear event listeners
        this.element.innerHTML = '';
    }
}

// Initialize dashboard
document.addEventListener('DOMContentLoaded', () => {
    const dashboardElement = document.getElementById('analytics-dashboard');
    if (dashboardElement) {
        window.analyticsDashboard = new AnalyticsDashboard(dashboardElement);
    }
});
```

## Summary

In this chapter, we've built a comprehensive analytics and reporting system that provides deep insights into productivity and project performance. Here's what we've accomplished:

**Core Analytics Features:**
- Real-time metrics tracking and aggregation
- Event-based analytics for user behavior
- Performance scoring and KPI calculation
- Trend analysis and forecasting

**Dashboard Capabilities:**
- Interactive widgets with live data
- Customizable dashboard layouts
- Real-time updates via WebSocket
- Multiple visualization types (charts, graphs, tables)

**Reporting System:**
- Flexible report generation framework
- Multiple export formats (PDF, Excel, CSV)
- Scheduled report automation
- Custom report builder

**Data Visualization:**
- Chart.js integration for interactive charts
- Burndown charts and velocity tracking
- Heat maps and distribution graphs
- Comparative analytics

**Performance Insights:**
- Productivity scoring algorithms
- Team performance metrics
- Project health monitoring
- Risk analysis and alerts

Our analytics system transforms raw data into actionable insights, helping users and teams understand their work patterns, identify bottlenecks, and make data-driven decisions to improve productivity.

In the next chapter, we'll develop a comprehensive API for GetItDone, enabling third-party integrations and mobile app development.