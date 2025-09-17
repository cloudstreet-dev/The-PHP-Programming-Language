# Chapter 35: Advanced Database Techniques

Advanced database techniques are essential for building high-performance, scalable applications. As your GetItDone application grows, you'll need sophisticated data management strategies that go beyond basic CRUD operations.

This chapter explores advanced database concepts including complex query optimization, data warehousing, event sourcing, CQRS (Command Query Responsibility Segregation), and database design patterns that enable your application to handle complex business logic efficiently.

## Advanced Query Optimization and Analysis

Understanding how your database executes queries is crucial for performance optimization.

### Query Analysis and Optimization Service

```php
<?php
// app/Services/QueryAnalysisService.php

namespace App\Services;

class QueryAnalysisService
{
    private $db;
    private $cache;
    private array $queryPlans = [];
    private array $indexSuggestions = [];

    public function __construct()
    {
        $this->db = \Config\Database::connect();
        $this->cache = \Config\Services::cache();
    }

    /**
     * Analyze query execution plan
     */
    public function analyzeQuery(string $sql, array $bindings = []): array
    {
        $queryHash = md5($sql . serialize($bindings));

        // Check cache first
        $cached = $this->cache->get("query_analysis:{$queryHash}");
        if ($cached) {
            return $cached;
        }

        $analysis = [
            'query' => $sql,
            'bindings' => $bindings,
            'execution_plan' => $this->getExecutionPlan($sql, $bindings),
            'performance_metrics' => $this->measureQueryPerformance($sql, $bindings),
            'optimization_suggestions' => [],
            'index_recommendations' => []
        ];

        // Analyze execution plan
        $analysis['optimization_suggestions'] = $this->analyzeExecutionPlan($analysis['execution_plan']);
        $analysis['index_recommendations'] = $this->generateIndexRecommendations($analysis['execution_plan']);

        // Cache analysis for 1 hour
        $this->cache->save("query_analysis:{$queryHash}", $analysis, 3600);

        return $analysis;
    }

    /**
     * Get detailed execution plan
     */
    private function getExecutionPlan(string $sql, array $bindings): array
    {
        try {
            // Get EXPLAIN output
            $explainQuery = "EXPLAIN FORMAT=JSON " . $sql;
            $result = $this->db->query($explainQuery, $bindings);
            $explainData = $result->getRowArray();

            // Parse JSON explain output
            $plan = json_decode($explainData['EXPLAIN'], true);

            // Get additional statistics
            $stats = $this->getQueryStatistics($sql, $bindings);

            return [
                'plan' => $plan,
                'statistics' => $stats,
                'cost_analysis' => $this->analyzeCosts($plan)
            ];

        } catch (\Exception $e) {
            return [
                'error' => $e->getMessage(),
                'plan' => null,
                'statistics' => []
            ];
        }
    }

    /**
     * Measure query performance metrics
     */
    private function measureQueryPerformance(string $sql, array $bindings): array
    {
        $iterations = 5;
        $times = [];
        $memoryUsage = [];

        for ($i = 0; $i < $iterations; $i++) {
            $memBefore = memory_get_usage();
            $startTime = microtime(true);

            try {
                $this->db->query($sql, $bindings);
                $executionTime = (microtime(true) - $startTime) * 1000; // milliseconds
                $memAfter = memory_get_usage();

                $times[] = $executionTime;
                $memoryUsage[] = $memAfter - $memBefore;

            } catch (\Exception $e) {
                $times[] = 5000; // 5 second timeout
                $memoryUsage[] = 0;
            }
        }

        return [
            'average_time' => array_sum($times) / count($times),
            'min_time' => min($times),
            'max_time' => max($times),
            'median_time' => $this->median($times),
            'average_memory' => array_sum($memoryUsage) / count($memoryUsage),
            'consistency_score' => $this->calculateConsistency($times)
        ];
    }

    /**
     * Analyze execution plan for optimization opportunities
     */
    private function analyzeExecutionPlan(array $planData): array
    {
        $suggestions = [];

        if (!isset($planData['plan'])) {
            return $suggestions;
        }

        $plan = $planData['plan'];

        // Check for table scans
        $this->checkForTableScans($plan, $suggestions);

        // Check for filesort operations
        $this->checkForFilesort($plan, $suggestions);

        // Check for temporary tables
        $this->checkForTempTables($plan, $suggestions);

        // Check join efficiency
        $this->checkJoinEfficiency($plan, $suggestions);

        // Check for subquery optimization
        $this->checkSubqueryOptimization($plan, $suggestions);

        return $suggestions;
    }

    /**
     * Check for full table scans
     */
    private function checkForTableScans(array $plan, array &$suggestions): void
    {
        $this->traversePlan($plan, function($node) use (&$suggestions) {
            if (isset($node['access_type']) && $node['access_type'] === 'ALL') {
                $table = $node['table_name'] ?? 'unknown';
                $rows = $node['rows_examined'] ?? 0;

                $suggestions[] = [
                    'type' => 'table_scan',
                    'severity' => $rows > 1000 ? 'high' : 'medium',
                    'table' => $table,
                    'description' => "Full table scan on '{$table}' examining {$rows} rows",
                    'recommendation' => "Add appropriate index to avoid full table scan",
                    'estimated_impact' => $this->estimateImpact($rows, 'table_scan')
                ];
            }
        });
    }

    /**
     * Check for filesort operations
     */
    private function checkForFilesort(array $plan, array &$suggestions): void
    {
        $this->traversePlan($plan, function($node) use (&$suggestions) {
            if (isset($node['using_filesort']) && $node['using_filesort']) {
                $table = $node['table_name'] ?? 'unknown';

                $suggestions[] = [
                    'type' => 'filesort',
                    'severity' => 'medium',
                    'table' => $table,
                    'description' => "Using filesort for ORDER BY operation",
                    'recommendation' => "Create composite index including ORDER BY columns",
                    'estimated_impact' => 'medium'
                ];
            }
        });
    }

    /**
     * Generate index recommendations
     */
    private function generateIndexRecommendations(array $planData): array
    {
        $recommendations = [];

        if (!isset($planData['plan'])) {
            return $recommendations;
        }

        // Analyze WHERE clauses
        $whereColumns = $this->extractWhereColumns($planData['plan']);

        // Analyze JOIN conditions
        $joinColumns = $this->extractJoinColumns($planData['plan']);

        // Analyze ORDER BY columns
        $orderByColumns = $this->extractOrderByColumns($planData['plan']);

        // Generate composite index suggestions
        foreach ($whereColumns as $table => $columns) {
            if (count($columns) > 1) {
                $recommendations[] = [
                    'type' => 'composite_index',
                    'table' => $table,
                    'columns' => $columns,
                    'sql' => "CREATE INDEX idx_{$table}_" . implode('_', $columns) . " ON {$table} (" . implode(', ', $columns) . ")",
                    'benefit' => 'Optimize WHERE clause filtering'
                ];
            }
        }

        // Generate covering index suggestions
        $this->generateCoveringIndexes($planData['plan'], $recommendations);

        return $recommendations;
    }

    /**
     * Generate covering index recommendations
     */
    private function generateCoveringIndexes(array $plan, array &$recommendations): void
    {
        $this->traversePlan($plan, function($node) use (&$recommendations) {
            if (isset($node['table_name']) && isset($node['used_columns'])) {
                $table = $node['table_name'];
                $usedColumns = $node['used_columns'];
                $whereColumns = $node['where_columns'] ?? [];

                if (count($usedColumns) <= 5 && count($whereColumns) > 0) {
                    $indexColumns = array_unique(array_merge($whereColumns, $usedColumns));

                    $recommendations[] = [
                        'type' => 'covering_index',
                        'table' => $table,
                        'columns' => $indexColumns,
                        'sql' => "CREATE INDEX idx_{$table}_covering ON {$table} (" . implode(', ', $indexColumns) . ")",
                        'benefit' => 'Eliminate table lookups with covering index'
                    ];
                }
            }
        });
    }

    /**
     * Optimize complex queries with query rewriting
     */
    public function optimizeQuery(string $sql, array $bindings = []): array
    {
        $originalAnalysis = $this->analyzeQuery($sql, $bindings);
        $optimizations = [];

        // Try different optimization strategies
        $strategies = [
            'rewrite_subqueries' => $this->rewriteSubqueries($sql),
            'optimize_joins' => $this->optimizeJoins($sql),
            'add_query_hints' => $this->addQueryHints($sql),
            'partition_aware' => $this->makePartitionAware($sql)
        ];

        foreach ($strategies as $strategyName => $optimizedSql) {
            if ($optimizedSql && $optimizedSql !== $sql) {
                $optimizedAnalysis = $this->analyzeQuery($optimizedSql, $bindings);

                $improvement = $this->calculateImprovement(
                    $originalAnalysis['performance_metrics'],
                    $optimizedAnalysis['performance_metrics']
                );

                if ($improvement > 0) {
                    $optimizations[] = [
                        'strategy' => $strategyName,
                        'original_sql' => $sql,
                        'optimized_sql' => $optimizedSql,
                        'improvement_percentage' => $improvement,
                        'original_metrics' => $originalAnalysis['performance_metrics'],
                        'optimized_metrics' => $optimizedAnalysis['performance_metrics']
                    ];
                }
            }
        }

        // Sort by improvement percentage
        usort($optimizations, fn($a, $b) => $b['improvement_percentage'] <=> $a['improvement_percentage']);

        return [
            'original_analysis' => $originalAnalysis,
            'optimizations' => $optimizations,
            'best_optimization' => $optimizations[0] ?? null
        ];
    }

    /**
     * Rewrite subqueries to JOINs where beneficial
     */
    private function rewriteSubqueries(string $sql): ?string
    {
        // Simple pattern matching for EXISTS subqueries
        $pattern = '/WHERE\s+EXISTS\s*\(\s*SELECT\s+[^)]+FROM\s+(\w+)\s+WHERE\s+([^)]+)\)/i';

        if (preg_match($pattern, $sql, $matches)) {
            $subqueryTable = $matches[1];
            $condition = $matches[2];

            // Convert to INNER JOIN
            $rewritten = preg_replace(
                $pattern,
                "INNER JOIN {$subqueryTable} ON {$condition}",
                $sql
            );

            return $rewritten;
        }

        return null;
    }

    /**
     * Optimize JOIN order and types
     */
    private function optimizeJoins(string $sql): ?string
    {
        // Analyze JOIN patterns and suggest optimizations
        // This is a simplified version - real implementation would be more complex

        if (preg_match_all('/LEFT\s+JOIN\s+(\w+)/i', $sql, $matches)) {
            // Check if LEFT JOINs can be converted to INNER JOINs
            foreach ($matches[1] as $table) {
                if (strpos($sql, "WHERE {$table}.") !== false) {
                    // LEFT JOIN with WHERE condition can often be INNER JOIN
                    $sql = preg_replace("/LEFT\s+JOIN\s+{$table}/i", "INNER JOIN {$table}", $sql);
                }
            }
            return $sql;
        }

        return null;
    }

    /**
     * Add query hints for optimization
     */
    private function addQueryHints(string $sql): ?string
    {
        // Add USE INDEX hints where beneficial
        if (preg_match('/FROM\s+(\w+)/i', $sql, $matches)) {
            $table = $matches[1];

            // Check if we have index recommendations for this table
            $indexes = $this->getRecommendedIndexes($table);

            if (!empty($indexes)) {
                $hint = "USE INDEX (" . implode(', ', $indexes) . ")";
                $sql = preg_replace("/FROM\s+{$table}/i", "FROM {$table} {$hint}", $sql);
                return $sql;
            }
        }

        return null;
    }

    /**
     * Make queries partition-aware
     */
    private function makePartitionAware(string $sql): ?string
    {
        // Add partition pruning conditions where possible
        if (preg_match('/WHERE\s+(.+)/i', $sql, $matches)) {
            $whereClause = $matches[1];

            // Check if we can add date-based partition pruning
            if (!preg_match('/created_at|updated_at/i', $whereClause)) {
                // Add recent date filter for partition pruning
                $sql = preg_replace(
                    '/WHERE\s+/i',
                    "WHERE created_at >= DATE_SUB(NOW(), INTERVAL 1 YEAR) AND ",
                    $sql
                );
                return $sql;
            }
        }

        return null;
    }

    /**
     * Calculate performance improvement between two metrics
     */
    private function calculateImprovement(array $original, array $optimized): float
    {
        if ($original['average_time'] <= 0) {
            return 0;
        }

        $timeDiff = $original['average_time'] - $optimized['average_time'];
        return ($timeDiff / $original['average_time']) * 100;
    }

    /**
     * Utility methods
     */
    private function median(array $values): float
    {
        sort($values);
        $count = count($values);
        $middle = floor($count / 2);

        if ($count % 2 === 0) {
            return ($values[$middle - 1] + $values[$middle]) / 2;
        }

        return $values[$middle];
    }

    private function calculateConsistency(array $times): float
    {
        $mean = array_sum($times) / count($times);
        $variance = array_sum(array_map(fn($t) => pow($t - $mean, 2), $times)) / count($times);
        $stdDev = sqrt($variance);

        // Return consistency score (0-100, higher is more consistent)
        return max(0, 100 - ($stdDev / $mean * 100));
    }

    private function traversePlan(array $plan, callable $callback): void
    {
        if (isset($plan['query_block'])) {
            $this->traverseNode($plan['query_block'], $callback);
        }
    }

    private function traverseNode(array $node, callable $callback): void
    {
        $callback($node);

        if (isset($node['nested_loop'])) {
            foreach ($node['nested_loop'] as $child) {
                $this->traverseNode($child, $callback);
            }
        }

        if (isset($node['table'])) {
            $callback($node['table']);
        }
    }

    private function estimateImpact(int $rows, string $type): string
    {
        return match (true) {
            $rows > 10000 => 'high',
            $rows > 1000 => 'medium',
            default => 'low'
        };
    }

    private function extractWhereColumns(array $plan): array
    {
        $columns = [];
        // Implementation would parse the plan to extract WHERE clause columns
        return $columns;
    }

    private function extractJoinColumns(array $plan): array
    {
        $columns = [];
        // Implementation would parse the plan to extract JOIN columns
        return $columns;
    }

    private function extractOrderByColumns(array $plan): array
    {
        $columns = [];
        // Implementation would parse the plan to extract ORDER BY columns
        return $columns;
    }

    private function getRecommendedIndexes(string $table): array
    {
        // Return cached index recommendations for the table
        return $this->cache->get("recommended_indexes:{$table}", []);
    }

    private function getQueryStatistics(string $sql, array $bindings): array
    {
        // Get additional query statistics from SHOW PROFILE or similar
        return [
            'rows_examined' => 0,
            'rows_sent' => 0,
            'tmp_tables' => 0,
            'sort_rows' => 0
        ];
    }

    private function analyzeCosts(array $plan): array
    {
        // Analyze cost information from the execution plan
        return [
            'total_cost' => 0,
            'io_cost' => 0,
            'cpu_cost' => 0
        ];
    }
}
```

## Data Warehousing and Analytics

For complex analytics and reporting, implementing data warehousing patterns helps separate analytical queries from operational workloads.

### Data Warehouse Service

```php
<?php
// app/Services/DataWarehouseService.php

namespace App\Services;

class DataWarehouseService
{
    private $oltp; // Online Transaction Processing DB
    private $olap; // Online Analytical Processing DB
    private $cache;

    public function __construct()
    {
        $this->oltp = \Config\Database::connect('default');
        $this->olap = \Config\Database::connect('analytics');
        $this->cache = \Config\Services::cache();
    }

    /**
     * Extract, Transform, Load (ETL) process
     */
    public function runETLProcess(string $tableName, array $options = []): array
    {
        $startTime = microtime(true);
        $stats = [
            'extracted_rows' => 0,
            'transformed_rows' => 0,
            'loaded_rows' => 0,
            'failed_rows' => 0,
            'duration' => 0,
            'errors' => []
        ];

        try {
            // Extract data from OLTP
            $extractedData = $this->extractData($tableName, $options);
            $stats['extracted_rows'] = count($extractedData);

            // Transform data for analytics
            $transformedData = $this->transformData($extractedData, $tableName);
            $stats['transformed_rows'] = count($transformedData);

            // Load into OLAP database
            $loadResult = $this->loadData($transformedData, $tableName);
            $stats['loaded_rows'] = $loadResult['success_count'];
            $stats['failed_rows'] = $loadResult['failure_count'];
            $stats['errors'] = $loadResult['errors'];

            // Update metadata
            $this->updateETLMetadata($tableName, $stats);

        } catch (\Exception $e) {
            $stats['errors'][] = $e->getMessage();
            log_message('error', 'ETL process failed: ' . $e->getMessage());
        }

        $stats['duration'] = microtime(true) - $startTime;
        return $stats;
    }

    /**
     * Extract data from operational database
     */
    private function extractData(string $tableName, array $options): array
    {
        $lastETL = $this->getLastETLTimestamp($tableName);
        $batchSize = $options['batch_size'] ?? 10000;

        $builder = $this->oltp->table($tableName);

        // Incremental extraction
        if ($lastETL) {
            $builder->where('updated_at >', $lastETL);
        }

        // Add soft delete filter
        if ($this->hasColumn($tableName, 'deleted_at')) {
            $builder->where('deleted_at IS NULL');
        }

        return $builder->limit($batchSize)->get()->getResultArray();
    }

    /**
     * Transform data for analytical purposes
     */
    private function transformData(array $data, string $tableName): array
    {
        $transformed = [];
        $transformRules = $this->getTransformationRules($tableName);

        foreach ($data as $row) {
            try {
                $transformedRow = $this->applyTransformations($row, $transformRules);

                // Add derived columns
                $transformedRow = $this->addDerivedColumns($transformedRow, $tableName);

                // Add dimension keys
                $transformedRow = $this->addDimensionKeys($transformedRow);

                $transformed[] = $transformedRow;

            } catch (\Exception $e) {
                log_message('warning', "Row transformation failed: " . $e->getMessage());
            }
        }

        return $transformed;
    }

    /**
     * Load transformed data into analytical database
     */
    private function loadData(array $data, string $tableName): array
    {
        $factTableName = "fact_{$tableName}";
        $successCount = 0;
        $failureCount = 0;
        $errors = [];

        // Create fact table if it doesn't exist
        $this->createFactTableIfNotExists($factTableName, $data[0] ?? []);

        // Batch insert for performance
        $batchSize = 1000;
        $batches = array_chunk($data, $batchSize);

        foreach ($batches as $batch) {
            try {
                $result = $this->olap->table($factTableName)->insertBatch($batch);
                $successCount += count($batch);

            } catch (\Exception $e) {
                $failureCount += count($batch);
                $errors[] = $e->getMessage();

                // Try individual inserts for failed batch
                foreach ($batch as $row) {
                    try {
                        $this->olap->table($factTableName)->insert($row);
                        $successCount++;
                        $failureCount--;
                    } catch (\Exception $rowError) {
                        // Log individual row failures
                        log_message('warning', "Row insert failed: " . $rowError->getMessage());
                    }
                }
            }
        }

        return [
            'success_count' => $successCount,
            'failure_count' => $failureCount,
            'errors' => $errors
        ];
    }

    /**
     * Create dimension tables for star schema
     */
    public function createDimensionTables(): array
    {
        $dimensions = [
            'dim_users' => $this->createUserDimension(),
            'dim_projects' => $this->createProjectDimension(),
            'dim_date' => $this->createDateDimension(),
            'dim_geography' => $this->createGeographyDimension()
        ];

        $results = [];
        foreach ($dimensions as $tableName => $structure) {
            $results[$tableName] = $this->createOrUpdateDimension($tableName, $structure);
        }

        return $results;
    }

    /**
     * Create user dimension table
     */
    private function createUserDimension(): array
    {
        return [
            'user_key' => 'INT PRIMARY KEY AUTO_INCREMENT',
            'user_id' => 'INT NOT NULL',
            'username' => 'VARCHAR(100)',
            'email' => 'VARCHAR(255)',
            'user_type' => 'VARCHAR(50)',
            'registration_date' => 'DATE',
            'is_active' => 'BOOLEAN',
            'created_at' => 'TIMESTAMP DEFAULT CURRENT_TIMESTAMP',
            'updated_at' => 'TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP'
        ];
    }

    /**
     * Create date dimension table
     */
    private function createDateDimension(): array
    {
        return [
            'date_key' => 'INT PRIMARY KEY',
            'full_date' => 'DATE NOT NULL',
            'year' => 'INT',
            'quarter' => 'INT',
            'month' => 'INT',
            'week_of_year' => 'INT',
            'day_of_month' => 'INT',
            'day_of_week' => 'INT',
            'day_name' => 'VARCHAR(20)',
            'month_name' => 'VARCHAR(20)',
            'is_weekend' => 'BOOLEAN',
            'is_holiday' => 'BOOLEAN'
        ];
    }

    /**
     * Populate date dimension with date ranges
     */
    public function populateDateDimension(string $startDate = '2020-01-01', string $endDate = '2030-12-31'): int
    {
        $dates = [];
        $current = new \DateTime($startDate);
        $end = new \DateTime($endDate);

        while ($current <= $end) {
            $dateKey = (int)$current->format('Ymd');
            $dates[] = [
                'date_key' => $dateKey,
                'full_date' => $current->format('Y-m-d'),
                'year' => (int)$current->format('Y'),
                'quarter' => (int)ceil($current->format('n') / 3),
                'month' => (int)$current->format('n'),
                'week_of_year' => (int)$current->format('W'),
                'day_of_month' => (int)$current->format('j'),
                'day_of_week' => (int)$current->format('N'),
                'day_name' => $current->format('l'),
                'month_name' => $current->format('F'),
                'is_weekend' => $current->format('N') >= 6,
                'is_holiday' => $this->isHoliday($current)
            ];

            $current->add(new \DateInterval('P1D'));
        }

        // Batch insert dates
        $batchSize = 1000;
        $inserted = 0;

        foreach (array_chunk($dates, $batchSize) as $batch) {
            try {
                $this->olap->table('dim_date')->insertBatch($batch);
                $inserted += count($batch);
            } catch (\Exception $e) {
                log_message('error', 'Date dimension population failed: ' . $e->getMessage());
            }
        }

        return $inserted;
    }

    /**
     * Create analytical views for common queries
     */
    public function createAnalyticalViews(): array
    {
        $views = [
            'task_completion_analysis' => $this->createTaskCompletionView(),
            'user_productivity_metrics' => $this->createUserProductivityView(),
            'project_performance_summary' => $this->createProjectPerformanceView(),
            'monthly_activity_report' => $this->createMonthlyActivityView()
        ];

        $results = [];
        foreach ($views as $viewName => $sql) {
            try {
                $this->olap->query("CREATE OR REPLACE VIEW {$viewName} AS {$sql}");
                $results[$viewName] = 'success';
            } catch (\Exception $e) {
                $results[$viewName] = 'failed: ' . $e->getMessage();
            }
        }

        return $results;
    }

    /**
     * Create task completion analysis view
     */
    private function createTaskCompletionView(): string
    {
        return "
            SELECT
                d.year,
                d.month,
                d.month_name,
                u.username,
                p.name as project_name,
                COUNT(*) as total_tasks,
                SUM(CASE WHEN ft.status = 'completed' THEN 1 ELSE 0 END) as completed_tasks,
                AVG(DATEDIFF(ft.completed_date, ft.created_date)) as avg_completion_days,
                SUM(ft.estimated_hours) as total_estimated_hours,
                SUM(ft.actual_hours) as total_actual_hours
            FROM fact_tasks ft
            JOIN dim_date d ON ft.date_key = d.date_key
            JOIN dim_users u ON ft.user_key = u.user_key
            JOIN dim_projects p ON ft.project_key = p.project_key
            GROUP BY d.year, d.month, u.user_key, p.project_key
        ";
    }

    /**
     * Execute analytical query with caching
     */
    public function executeAnalyticalQuery(string $sql, array $params = [], int $cacheTTL = 3600): array
    {
        $cacheKey = 'analytics:' . md5($sql . serialize($params));

        // Try cache first
        $cached = $this->cache->get($cacheKey);
        if ($cached !== null) {
            return $cached;
        }

        try {
            $result = $this->olap->query($sql, $params)->getResultArray();

            // Cache successful results
            $this->cache->save($cacheKey, $result, $cacheTTL);

            return $result;

        } catch (\Exception $e) {
            log_message('error', 'Analytical query failed: ' . $e->getMessage());
            return [];
        }
    }

    /**
     * Generate cube data for OLAP operations
     */
    public function generateCube(string $factTable, array $dimensions, array $measures): array
    {
        $cubeData = [];

        // Generate all possible combinations of dimensions
        $dimensionCombinations = $this->generateDimensionCombinations($dimensions);

        foreach ($dimensionCombinations as $combination) {
            $groupBy = implode(', ', $combination);
            $select = implode(', ', array_merge($combination, $measures));

            $sql = "
                SELECT {$select}
                FROM {$factTable} ft
                " . $this->buildJoinsForDimensions($combination) . "
                GROUP BY {$groupBy}
            ";

            try {
                $result = $this->olap->query($sql)->getResultArray();
                $cubeData[implode('_', $combination)] = $result;
            } catch (\Exception $e) {
                log_message('warning', "Cube generation failed for combination: " . implode(',', $combination));
            }
        }

        return $cubeData;
    }

    /**
     * Implement slowly changing dimensions (SCD Type 2)
     */
    public function updateSlowlyChangingDimension(string $dimensionTable, array $newData, string $businessKey): bool
    {
        try {
            $this->olap->transBegin();

            foreach ($newData as $record) {
                $existingRecord = $this->olap->table($dimensionTable)
                    ->where($businessKey, $record[$businessKey])
                    ->where('is_current', 1)
                    ->get()
                    ->getRowArray();

                if ($existingRecord) {
                    // Check if data has changed
                    if ($this->hasDataChanged($existingRecord, $record)) {
                        // Close current record
                        $this->olap->table($dimensionTable)
                            ->where('id', $existingRecord['id'])
                            ->update([
                                'is_current' => 0,
                                'end_date' => date('Y-m-d H:i:s')
                            ]);

                        // Insert new record
                        $record['is_current'] = 1;
                        $record['start_date'] = date('Y-m-d H:i:s');
                        $record['end_date'] = null;
                        $this->olap->table($dimensionTable)->insert($record);
                    }
                } else {
                    // New record
                    $record['is_current'] = 1;
                    $record['start_date'] = date('Y-m-d H:i:s');
                    $record['end_date'] = null;
                    $this->olap->table($dimensionTable)->insert($record);
                }
            }

            $this->olap->transCommit();
            return true;

        } catch (\Exception $e) {
            $this->olap->transRollback();
            log_message('error', 'SCD update failed: ' . $e->getMessage());
            return false;
        }
    }

    // Utility methods
    private function getLastETLTimestamp(string $tableName): ?string
    {
        $result = $this->olap->table('etl_metadata')
            ->where('table_name', $tableName)
            ->orderBy('last_run', 'DESC')
            ->limit(1)
            ->get()
            ->getRowArray();

        return $result['last_run'] ?? null;
    }

    private function updateETLMetadata(string $tableName, array $stats): void
    {
        $metadata = [
            'table_name' => $tableName,
            'last_run' => date('Y-m-d H:i:s'),
            'extracted_rows' => $stats['extracted_rows'],
            'loaded_rows' => $stats['loaded_rows'],
            'duration_seconds' => $stats['duration'],
            'status' => empty($stats['errors']) ? 'success' : 'partial_failure'
        ];

        $this->olap->table('etl_metadata')->insert($metadata);
    }

    private function hasColumn(string $tableName, string $columnName): bool
    {
        $fields = $this->oltp->getFieldNames($tableName);
        return in_array($columnName, $fields);
    }

    private function getTransformationRules(string $tableName): array
    {
        // Return transformation rules specific to each table
        return [
            'normalize_dates' => true,
            'hash_sensitive_data' => ['email', 'phone'],
            'derive_metrics' => true
        ];
    }

    private function applyTransformations(array $row, array $rules): array
    {
        // Apply transformation rules to the row
        if ($rules['normalize_dates'] ?? false) {
            foreach ($row as $key => $value) {
                if (str_ends_with($key, '_at') && $value) {
                    $row[$key] = date('Y-m-d H:i:s', strtotime($value));
                }
            }
        }

        if (!empty($rules['hash_sensitive_data'])) {
            foreach ($rules['hash_sensitive_data'] as $field) {
                if (isset($row[$field])) {
                    $row[$field . '_hash'] = hash('sha256', $row[$field]);
                    unset($row[$field]);
                }
            }
        }

        return $row;
    }

    private function addDerivedColumns(array $row, string $tableName): array
    {
        // Add table-specific derived columns
        if ($tableName === 'tasks') {
            $row['completion_score'] = $this->calculateCompletionScore($row);
            $row['urgency_level'] = $this->calculateUrgencyLevel($row);
        }

        return $row;
    }

    private function addDimensionKeys(array $row): array
    {
        // Add foreign keys to dimension tables
        if (isset($row['created_at'])) {
            $date = new \DateTime($row['created_at']);
            $row['date_key'] = (int)$date->format('Ymd');
        }

        return $row;
    }

    private function createFactTableIfNotExists(string $tableName, array $sampleRow): void
    {
        if (!$this->olap->tableExists($tableName)) {
            $fields = $this->generateFactTableFields($sampleRow);
            $this->olap->forge->addField($fields);
            $this->olap->forge->createTable($tableName);
        }
    }

    private function generateFactTableFields(array $sampleRow): array
    {
        $fields = [
            'id' => [
                'type' => 'INT',
                'auto_increment' => true,
                'unsigned' => true
            ]
        ];

        foreach ($sampleRow as $key => $value) {
            $fields[$key] = $this->inferFieldType($value);
        }

        $fields['created_at'] = [
            'type' => 'TIMESTAMP',
            'default' => 'CURRENT_TIMESTAMP'
        ];

        return $fields;
    }

    private function inferFieldType($value): array
    {
        if (is_int($value)) {
            return ['type' => 'INT'];
        } elseif (is_float($value)) {
            return ['type' => 'DECIMAL', 'constraint' => '10,2'];
        } elseif (is_bool($value)) {
            return ['type' => 'TINYINT', 'constraint' => 1];
        } else {
            return ['type' => 'TEXT'];
        }
    }

    private function calculateCompletionScore(array $row): float
    {
        // Calculate completion score based on various factors
        $score = 0.0;

        if ($row['status'] === 'completed') {
            $score += 100;
        } elseif ($row['status'] === 'in_progress') {
            $score += 50;
        }

        return $score;
    }

    private function calculateUrgencyLevel(array $row): string
    {
        // Calculate urgency based on priority and due date
        $priority = $row['priority'] ?? 'medium';
        $dueDate = $row['due_date'] ?? null;

        if ($priority === 'high' || ($dueDate && strtotime($dueDate) < strtotime('+1 day'))) {
            return 'urgent';
        } elseif ($priority === 'medium') {
            return 'normal';
        }

        return 'low';
    }

    private function createOrUpdateDimension(string $tableName, array $structure): string
    {
        try {
            if ($this->olap->tableExists($tableName)) {
                return 'exists';
            }

            $this->olap->forge->addField($structure);
            $this->olap->forge->createTable($tableName);
            return 'created';

        } catch (\Exception $e) {
            return 'failed: ' . $e->getMessage();
        }
    }

    private function isHoliday(\DateTime $date): bool
    {
        // Simple holiday detection - extend with your locale's holidays
        $holidays = [
            '01-01', // New Year's Day
            '07-04', // Independence Day (US)
            '12-25'  // Christmas
        ];

        return in_array($date->format('m-d'), $holidays);
    }

    private function createUserProductivityView(): string
    {
        return "
            SELECT
                u.username,
                d.year,
                d.month,
                COUNT(ft.task_id) as tasks_handled,
                AVG(ft.completion_score) as avg_completion_score,
                SUM(ft.actual_hours) as total_hours_worked
            FROM fact_tasks ft
            JOIN dim_users u ON ft.user_key = u.user_key
            JOIN dim_date d ON ft.date_key = d.date_key
            GROUP BY u.user_key, d.year, d.month
        ";
    }

    private function createProjectPerformanceView(): string
    {
        return "
            SELECT
                p.name as project_name,
                d.year,
                COUNT(ft.task_id) as total_tasks,
                AVG(ft.completion_score) as project_health_score,
                SUM(CASE WHEN ft.status = 'completed' THEN 1 ELSE 0 END) / COUNT(*) * 100 as completion_rate
            FROM fact_tasks ft
            JOIN dim_projects p ON ft.project_key = p.project_key
            JOIN dim_date d ON ft.date_key = d.date_key
            GROUP BY p.project_key, d.year
        ";
    }

    private function createMonthlyActivityView(): string
    {
        return "
            SELECT
                d.year,
                d.month,
                d.month_name,
                COUNT(DISTINCT ft.user_key) as active_users,
                COUNT(ft.task_id) as total_tasks,
                SUM(ft.actual_hours) as total_hours
            FROM fact_tasks ft
            JOIN dim_date d ON ft.date_key = d.date_key
            GROUP BY d.year, d.month
            ORDER BY d.year, d.month
        ";
    }

    private function generateDimensionCombinations(array $dimensions): array
    {
        $combinations = [];
        $count = count($dimensions);

        // Generate all possible combinations (2^n - 1)
        for ($i = 1; $i < (1 << $count); $i++) {
            $combination = [];
            for ($j = 0; $j < $count; $j++) {
                if ($i & (1 << $j)) {
                    $combination[] = $dimensions[$j];
                }
            }
            $combinations[] = $combination;
        }

        return $combinations;
    }

    private function buildJoinsForDimensions(array $dimensions): string
    {
        $joins = [];

        foreach ($dimensions as $dimension) {
            if (str_starts_with($dimension, 'u.')) {
                $joins[] = "JOIN dim_users u ON ft.user_key = u.user_key";
            } elseif (str_starts_with($dimension, 'd.')) {
                $joins[] = "JOIN dim_date d ON ft.date_key = d.date_key";
            } elseif (str_starts_with($dimension, 'p.')) {
                $joins[] = "JOIN dim_projects p ON ft.project_key = p.project_key";
            }
        }

        return implode(' ', array_unique($joins));
    }

    private function hasDataChanged(array $existing, array $new): bool
    {
        $ignoreFields = ['id', 'created_at', 'updated_at', 'is_current', 'start_date', 'end_date'];

        foreach ($new as $key => $value) {
            if (!in_array($key, $ignoreFields) && isset($existing[$key])) {
                if ($existing[$key] !== $value) {
                    return true;
                }
            }
        }

        return false;
    }
}
```

## Event Sourcing Implementation

Event sourcing captures all changes as a sequence of events, providing a complete audit trail and enabling time-travel queries.

### Event Sourcing Service

```php
<?php
// app/Services/EventSourcingService.php

namespace App\Services;

class EventSourcingService
{
    private $eventStore;
    private $projections = [];
    private $snapshots;

    public function __construct()
    {
        $this->eventStore = \Config\Database::connect('events');
        $this->snapshots = \Config\Services::cache();
    }

    /**
     * Store an event in the event store
     */
    public function storeEvent(string $aggregateId, string $eventType, array $eventData, array $metadata = []): string
    {
        $eventId = $this->generateEventId();
        $version = $this->getNextVersion($aggregateId);

        $event = [
            'event_id' => $eventId,
            'aggregate_id' => $aggregateId,
            'event_type' => $eventType,
            'event_data' => json_encode($eventData),
            'metadata' => json_encode(array_merge($metadata, [
                'user_id' => auth()->id(),
                'ip_address' => request()->getIPAddress(),
                'user_agent' => request()->getUserAgent()
            ])),
            'version' => $version,
            'occurred_at' => date('Y-m-d H:i:s'),
            'created_at' => date('Y-m-d H:i:s')
        ];

        try {
            $this->eventStore->table('events')->insert($event);

            // Update projections asynchronously
            $this->updateProjections($event);

            return $eventId;

        } catch (\Exception $e) {
            log_message('error', 'Failed to store event: ' . $e->getMessage());
            throw $e;
        }
    }

    /**
     * Retrieve events for an aggregate
     */
    public function getEvents(string $aggregateId, int $fromVersion = 0): array
    {
        $events = $this->eventStore->table('events')
            ->where('aggregate_id', $aggregateId)
            ->where('version >', $fromVersion)
            ->orderBy('version', 'ASC')
            ->get()
            ->getResultArray();

        return array_map([$this, 'hydrateEvent'], $events);
    }

    /**
     * Get events by type within a date range
     */
    public function getEventsByType(string $eventType, string $startDate, string $endDate): array
    {
        $events = $this->eventStore->table('events')
            ->where('event_type', $eventType)
            ->where('occurred_at >=', $startDate)
            ->where('occurred_at <=', $endDate)
            ->orderBy('occurred_at', 'ASC')
            ->get()
            ->getResultArray();

        return array_map([$this, 'hydrateEvent'], $events);
    }

    /**
     * Replay events to rebuild aggregate state
     */
    public function replayEvents(string $aggregateId, int $toVersion = null): array
    {
        // Check for snapshot first
        $snapshot = $this->getSnapshot($aggregateId);
        $fromVersion = $snapshot ? $snapshot['version'] : 0;
        $state = $snapshot ? $snapshot['state'] : [];

        // Get events since snapshot
        $events = $this->getEvents($aggregateId, $fromVersion);

        if ($toVersion) {
            $events = array_filter($events, fn($event) => $event['version'] <= $toVersion);
        }

        // Apply events to state
        foreach ($events as $event) {
            $state = $this->applyEvent($state, $event);
        }

        return $state;
    }

    /**
     * Create snapshot for performance optimization
     */
    public function createSnapshot(string $aggregateId, array $state, int $version): void
    {
        $snapshot = [
            'aggregate_id' => $aggregateId,
            'state' => json_encode($state),
            'version' => $version,
            'created_at' => date('Y-m-d H:i:s')
        ];

        // Store in database
        $this->eventStore->table('snapshots')->insert($snapshot);

        // Cache for quick access
        $this->snapshots->save("snapshot:{$aggregateId}", $snapshot, 3600);
    }

    /**
     * Set up event projections for read models
     */
    public function setupProjections(): void
    {
        $this->projections = [
            'task_summary' => new TaskSummaryProjection(),
            'user_activity' => new UserActivityProjection(),
            'project_stats' => new ProjectStatsProjection()
        ];
    }

    /**
     * Update all projections with new event
     */
    private function updateProjections(array $event): void
    {
        foreach ($this->projections as $name => $projection) {
            try {
                if ($projection->handles($event['event_type'])) {
                    $projection->apply($event);
                }
            } catch (\Exception $e) {
                log_message('error', "Projection {$name} failed: " . $e->getMessage());
            }
        }
    }

    /**
     * Rebuild projections from events
     */
    public function rebuildProjections(array $projectionNames = null): array
    {
        $projectionsToRebuild = $projectionNames ?? array_keys($this->projections);
        $results = [];

        foreach ($projectionsToRebuild as $name) {
            if (!isset($this->projections[$name])) {
                continue;
            }

            $projection = $this->projections[$name];
            $results[$name] = $this->rebuildProjection($projection);
        }

        return $results;
    }

    /**
     * Rebuild individual projection
     */
    private function rebuildProjection($projection): array
    {
        $startTime = microtime(true);
        $eventsProcessed = 0;

        try {
            // Clear existing projection data
            $projection->reset();

            // Get all events that this projection handles
            $eventTypes = $projection->getHandledEventTypes();
            $events = $this->eventStore->table('events')
                ->whereIn('event_type', $eventTypes)
                ->orderBy('occurred_at', 'ASC')
                ->get()
                ->getResultArray();

            // Apply each event to rebuild the projection
            foreach ($events as $event) {
                $hydratedEvent = $this->hydrateEvent($event);
                $projection->apply($hydratedEvent);
                $eventsProcessed++;
            }

            return [
                'status' => 'success',
                'events_processed' => $eventsProcessed,
                'duration' => microtime(true) - $startTime
            ];

        } catch (\Exception $e) {
            return [
                'status' => 'failed',
                'error' => $e->getMessage(),
                'events_processed' => $eventsProcessed,
                'duration' => microtime(true) - $startTime
            ];
        }
    }

    /**
     * Query events with complex filters
     */
    public function queryEvents(array $filters): array
    {
        $builder = $this->eventStore->table('events');

        foreach ($filters as $field => $value) {
            if (is_array($value)) {
                $builder->whereIn($field, $value);
            } else {
                $builder->where($field, $value);
            }
        }

        if (isset($filters['date_range'])) {
            $builder->where('occurred_at >=', $filters['date_range']['start']);
            $builder->where('occurred_at <=', $filters['date_range']['end']);
        }

        if (isset($filters['metadata_filter'])) {
            foreach ($filters['metadata_filter'] as $key => $value) {
                $builder->where("JSON_EXTRACT(metadata, '$.{$key}')", $value);
            }
        }

        $events = $builder->orderBy('occurred_at', 'ASC')->get()->getResultArray();
        return array_map([$this, 'hydrateEvent'], $events);
    }

    /**
     * Time-travel query: get aggregate state at specific point in time
     */
    public function getStateAtTime(string $aggregateId, string $timestamp): array
    {
        $events = $this->eventStore->table('events')
            ->where('aggregate_id', $aggregateId)
            ->where('occurred_at <=', $timestamp)
            ->orderBy('version', 'ASC')
            ->get()
            ->getResultArray();

        $state = [];
        foreach ($events as $event) {
            $hydratedEvent = $this->hydrateEvent($event);
            $state = $this->applyEvent($state, $hydratedEvent);
        }

        return $state;
    }

    /**
     * Get aggregate history with state changes
     */
    public function getAggregateHistory(string $aggregateId): array
    {
        $events = $this->getEvents($aggregateId);
        $history = [];
        $state = [];

        foreach ($events as $event) {
            $previousState = $state;
            $state = $this->applyEvent($state, $event);

            $history[] = [
                'event' => $event,
                'state_before' => $previousState,
                'state_after' => $state,
                'changes' => $this->calculateStateChanges($previousState, $state)
            ];
        }

        return $history;
    }

    /**
     * Implement event versioning for schema evolution
     */
    public function migrateEventSchema(string $eventType, int $fromVersion, int $toVersion): array
    {
        $events = $this->eventStore->table('events')
            ->where('event_type', $eventType)
            ->where("JSON_EXTRACT(metadata, '$.schema_version')", $fromVersion)
            ->get()
            ->getResultArray();

        $migrated = 0;
        $failed = 0;

        foreach ($events as $event) {
            try {
                $eventData = json_decode($event['event_data'], true);
                $metadata = json_decode($event['metadata'], true);

                // Apply migration
                $migratedData = $this->applyEventMigration($eventData, $fromVersion, $toVersion);
                $metadata['schema_version'] = $toVersion;
                $metadata['migrated_at'] = date('Y-m-d H:i:s');

                // Update event
                $this->eventStore->table('events')
                    ->where('event_id', $event['event_id'])
                    ->update([
                        'event_data' => json_encode($migratedData),
                        'metadata' => json_encode($metadata)
                    ]);

                $migrated++;

            } catch (\Exception $e) {
                $failed++;
                log_message('error', "Event migration failed for {$event['event_id']}: " . $e->getMessage());
            }
        }

        return [
            'total_events' => count($events),
            'migrated' => $migrated,
            'failed' => $failed
        ];
    }

    // Utility methods

    private function generateEventId(): string
    {
        return uniqid('evt_', true);
    }

    private function getNextVersion(string $aggregateId): int
    {
        $result = $this->eventStore->table('events')
            ->selectMax('version')
            ->where('aggregate_id', $aggregateId)
            ->get()
            ->getRowArray();

        return ($result['version'] ?? 0) + 1;
    }

    private function hydrateEvent(array $eventData): array
    {
        return [
            'event_id' => $eventData['event_id'],
            'aggregate_id' => $eventData['aggregate_id'],
            'event_type' => $eventData['event_type'],
            'event_data' => json_decode($eventData['event_data'], true),
            'metadata' => json_decode($eventData['metadata'], true),
            'version' => $eventData['version'],
            'occurred_at' => $eventData['occurred_at']
        ];
    }

    private function getSnapshot(string $aggregateId): ?array
    {
        // Try cache first
        $cached = $this->snapshots->get("snapshot:{$aggregateId}");
        if ($cached) {
            return $cached;
        }

        // Get from database
        $snapshot = $this->eventStore->table('snapshots')
            ->where('aggregate_id', $aggregateId)
            ->orderBy('version', 'DESC')
            ->limit(1)
            ->get()
            ->getRowArray();

        if ($snapshot) {
            $snapshot['state'] = json_decode($snapshot['state'], true);
            $this->snapshots->save("snapshot:{$aggregateId}", $snapshot, 3600);
            return $snapshot;
        }

        return null;
    }

    private function applyEvent(array $state, array $event): array
    {
        // Apply event to state based on event type
        return match ($event['event_type']) {
            'TaskCreated' => $this->applyTaskCreated($state, $event),
            'TaskUpdated' => $this->applyTaskUpdated($state, $event),
            'TaskCompleted' => $this->applyTaskCompleted($state, $event),
            'TaskDeleted' => $this->applyTaskDeleted($state, $event),
            default => $state
        };
    }

    private function applyTaskCreated(array $state, array $event): array
    {
        $data = $event['event_data'];
        $state['id'] = $data['task_id'];
        $state['title'] = $data['title'];
        $state['description'] = $data['description'];
        $state['status'] = 'pending';
        $state['created_at'] = $event['occurred_at'];
        return $state;
    }

    private function applyTaskUpdated(array $state, array $event): array
    {
        $data = $event['event_data'];
        foreach ($data['changes'] as $field => $value) {
            $state[$field] = $value;
        }
        $state['updated_at'] = $event['occurred_at'];
        return $state;
    }

    private function applyTaskCompleted(array $state, array $event): array
    {
        $state['status'] = 'completed';
        $state['completed_at'] = $event['occurred_at'];
        return $state;
    }

    private function applyTaskDeleted(array $state, array $event): array
    {
        $state['deleted'] = true;
        $state['deleted_at'] = $event['occurred_at'];
        return $state;
    }

    private function calculateStateChanges(array $before, array $after): array
    {
        $changes = [];

        foreach ($after as $key => $value) {
            if (!isset($before[$key]) || $before[$key] !== $value) {
                $changes[$key] = [
                    'from' => $before[$key] ?? null,
                    'to' => $value
                ];
            }
        }

        return $changes;
    }

    private function applyEventMigration(array $eventData, int $fromVersion, int $toVersion): array
    {
        // Apply version-specific migrations
        for ($version = $fromVersion; $version < $toVersion; $version++) {
            $eventData = $this->applyVersionMigration($eventData, $version, $version + 1);
        }

        return $eventData;
    }

    private function applyVersionMigration(array $data, int $from, int $to): array
    {
        // Implement specific migration logic
        if ($from === 1 && $to === 2) {
            // Example: rename field
            if (isset($data['old_field'])) {
                $data['new_field'] = $data['old_field'];
                unset($data['old_field']);
            }
        }

        return $data;
    }
}

/**
 * Base class for event projections
 */
abstract class EventProjection
{
    protected $db;
    protected $tableName;

    public function __construct()
    {
        $this->db = \Config\Database::connect();
    }

    abstract public function handles(string $eventType): bool;
    abstract public function apply(array $event): void;
    abstract public function getHandledEventTypes(): array;

    public function reset(): void
    {
        if ($this->tableName) {
            $this->db->table($this->tableName)->truncate();
        }
    }
}

/**
 * Task Summary Projection
 */
class TaskSummaryProjection extends EventProjection
{
    protected $tableName = 'task_summary_projection';

    public function handles(string $eventType): bool
    {
        return in_array($eventType, $this->getHandledEventTypes());
    }

    public function getHandledEventTypes(): array
    {
        return ['TaskCreated', 'TaskUpdated', 'TaskCompleted', 'TaskDeleted'];
    }

    public function apply(array $event): void
    {
        match ($event['event_type']) {
            'TaskCreated' => $this->handleTaskCreated($event),
            'TaskUpdated' => $this->handleTaskUpdated($event),
            'TaskCompleted' => $this->handleTaskCompleted($event),
            'TaskDeleted' => $this->handleTaskDeleted($event),
            default => null
        };
    }

    private function handleTaskCreated(array $event): void
    {
        $data = $event['event_data'];
        $this->db->table($this->tableName)->insert([
            'task_id' => $data['task_id'],
            'title' => $data['title'],
            'status' => 'pending',
            'user_id' => $data['user_id'],
            'project_id' => $data['project_id'],
            'created_at' => $event['occurred_at'],
            'updated_at' => $event['occurred_at']
        ]);
    }

    private function handleTaskCompleted(array $event): void
    {
        $this->db->table($this->tableName)
            ->where('task_id', $event['event_data']['task_id'])
            ->update([
                'status' => 'completed',
                'completed_at' => $event['occurred_at'],
                'updated_at' => $event['occurred_at']
            ]);
    }

    // Additional handler methods...
}
```

## Summary

Advanced database techniques enable sophisticated data management that scales with your application's complexity. The comprehensive approaches we've implemented include:

1. **Query Analysis and Optimization**: Automated performance analysis and optimization suggestions
2. **Data Warehousing**: ETL processes and dimensional modeling for analytics
3. **Event Sourcing**: Complete audit trail and time-travel capabilities
4. **Advanced Indexing**: Covering indexes and composite index recommendations
5. **OLAP Operations**: Cube generation and analytical views

These techniques provide the foundation for handling complex business logic, maintaining data integrity, and enabling sophisticated analytics while ensuring optimal performance.

## Key Takeaways

- Query optimization requires systematic analysis of execution plans and performance metrics
- Data warehousing separates analytical workloads from operational systems
- Event sourcing provides complete auditability and enables complex business logic
- Proper indexing strategies can dramatically improve query performance
- Dimensional modeling enables efficient analytical queries and reporting
- Regular performance monitoring and optimization is essential for scalability

In the next chapter, we'll explore microservices architecture and how to decompose monolithic applications into scalable, maintainable services.

## Exercises

1. Implement query optimization for your most expensive database operations
2. Set up an ETL process to populate dimensional tables for analytics
3. Create event sourcing for critical business entities in your application
4. Design and implement covering indexes for your frequent query patterns
5. Build analytical views for business intelligence reporting
6. Implement slowly changing dimensions for historical data tracking
7. Create automated query performance monitoring and alerting
8. Design a data retention strategy for your event store