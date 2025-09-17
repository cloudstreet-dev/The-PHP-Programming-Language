# Chapter 34: Scaling PHP Applications

Scaling web applications is about handling increased load while maintaining performance and reliability. As your GetItDone application grows in popularity, you'll need to implement strategies that allow it to serve thousands or even millions of users efficiently.

This chapter explores comprehensive scaling strategies, from vertical and horizontal scaling to microservices architecture. We'll implement load balancing, database clustering, and distributed caching to ensure your application can grow with your user base.

## Understanding Scaling Strategies

There are two fundamental approaches to scaling: vertical (scaling up) and horizontal (scaling out).

### Scaling Assessment Service

```php
<?php
// app/Services/ScalingAssessment.php

namespace App\Services;

class ScalingAssessment
{
    private $metrics;
    private $thresholds;

    public function __construct()
    {
        $this->metrics = new MetricsCollector();
        $this->thresholds = [
            'cpu_usage' => 70, // Percentage
            'memory_usage' => 80, // Percentage
            'response_time' => 500, // Milliseconds
            'error_rate' => 1, // Percentage
            'concurrent_users' => 1000,
            'database_connections' => 80 // Percentage of max
        ];
    }

    /**
     * Assess current scaling needs
     */
    public function assessScalingNeeds(): array
    {
        $currentMetrics = $this->collectCurrentMetrics();
        $recommendations = $this->generateScalingRecommendations($currentMetrics);

        return [
            'current_metrics' => $currentMetrics,
            'thresholds' => $this->thresholds,
            'scaling_required' => $this->isScalingRequired($currentMetrics),
            'recommendations' => $recommendations,
            'priority_actions' => $this->prioritizeActions($recommendations),
            'estimated_capacity' => $this->estimateCapacity($currentMetrics)
        ];
    }

    /**
     * Collect current system metrics
     */
    private function collectCurrentMetrics(): array
    {
        return [
            'cpu_usage' => $this->getCPUUsage(),
            'memory_usage' => $this->getMemoryUsage(),
            'disk_usage' => $this->getDiskUsage(),
            'response_time' => $this->getAverageResponseTime(),
            'error_rate' => $this->getErrorRate(),
            'concurrent_users' => $this->getConcurrentUsers(),
            'database_connections' => $this->getDatabaseConnectionUsage(),
            'cache_hit_ratio' => $this->getCacheHitRatio(),
            'throughput' => $this->getRequestThroughput(),
            'timestamp' => time()
        ];
    }

    /**
     * Generate scaling recommendations
     */
    private function generateScalingRecommendations(array $metrics): array
    {
        $recommendations = [];

        // CPU scaling recommendations
        if ($metrics['cpu_usage'] > $this->thresholds['cpu_usage']) {
            $recommendations[] = [
                'type' => 'horizontal_scaling',
                'component' => 'web_servers',
                'priority' => 'high',
                'description' => 'Add more web server instances to distribute CPU load',
                'action' => 'scale_out_web_tier'
            ];
        }

        // Memory scaling recommendations
        if ($metrics['memory_usage'] > $this->thresholds['memory_usage']) {
            $recommendations[] = [
                'type' => 'vertical_scaling',
                'component' => 'web_servers',
                'priority' => 'high',
                'description' => 'Increase memory allocation for web servers',
                'action' => 'increase_memory'
            ];

            $recommendations[] = [
                'type' => 'optimization',
                'component' => 'caching',
                'priority' => 'medium',
                'description' => 'Implement additional caching layers to reduce memory pressure',
                'action' => 'enhance_caching'
            ];
        }

        // Database scaling recommendations
        if ($metrics['database_connections'] > $this->thresholds['database_connections']) {
            $recommendations[] = [
                'type' => 'database_scaling',
                'component' => 'database',
                'priority' => 'high',
                'description' => 'Implement database connection pooling and read replicas',
                'action' => 'scale_database'
            ];
        }

        // Response time recommendations
        if ($metrics['response_time'] > $this->thresholds['response_time']) {
            $recommendations[] = [
                'type' => 'performance_optimization',
                'component' => 'application',
                'priority' => 'high',
                'description' => 'Optimize application performance and add caching',
                'action' => 'optimize_performance'
            ];
        }

        // Cache optimization recommendations
        if ($metrics['cache_hit_ratio'] < 0.85) {
            $recommendations[] = [
                'type' => 'caching_optimization',
                'component' => 'cache',
                'priority' => 'medium',
                'description' => 'Improve cache strategies and increase cache TTL',
                'action' => 'optimize_cache'
            ];
        }

        return $recommendations;
    }

    /**
     * Check if scaling is required
     */
    private function isScalingRequired(array $metrics): bool
    {
        $criticalMetrics = ['cpu_usage', 'memory_usage', 'response_time', 'database_connections'];

        foreach ($criticalMetrics as $metric) {
            if ($metrics[$metric] > $this->thresholds[$metric]) {
                return true;
            }
        }

        return false;
    }

    /**
     * Prioritize scaling actions
     */
    private function prioritizeActions(array $recommendations): array
    {
        usort($recommendations, function($a, $b) {
            $priorityOrder = ['high' => 1, 'medium' => 2, 'low' => 3];
            return $priorityOrder[$a['priority']] <=> $priorityOrder[$b['priority']];
        });

        return array_slice($recommendations, 0, 3); // Top 3 priorities
    }

    /**
     * Estimate current capacity
     */
    private function estimateCapacity(array $metrics): array
    {
        $cpuCapacity = 100 - $metrics['cpu_usage'];
        $memoryCapacity = 100 - $metrics['memory_usage'];
        $responseCapacity = max(0, 100 - ($metrics['response_time'] / 10));

        $overallCapacity = min($cpuCapacity, $memoryCapacity, $responseCapacity);

        return [
            'cpu_capacity_remaining' => $cpuCapacity,
            'memory_capacity_remaining' => $memoryCapacity,
            'response_capacity_remaining' => $responseCapacity,
            'overall_capacity_remaining' => $overallCapacity,
            'estimated_max_users' => $this->estimateMaxUsers($overallCapacity, $metrics['concurrent_users'])
        ];
    }

    private function estimateMaxUsers(float $capacityRemaining, int $currentUsers): int
    {
        if ($capacityRemaining <= 0) {
            return $currentUsers;
        }

        $usagePercentage = 100 - $capacityRemaining;
        $usersPerPercent = $currentUsers / max($usagePercentage, 1);

        return (int)($usersPerPercent * 90); // 90% utilization target
    }

    // Metric collection methods
    private function getCPUUsage(): float
    {
        if (function_exists('sys_getloadavg')) {
            $load = sys_getloadavg();
            return $load[0] * 100 / $this->getCPUCores();
        }
        return 0.0;
    }

    private function getCPUCores(): int
    {
        return (int)shell_exec('nproc') ?: 1;
    }

    private function getMemoryUsage(): float
    {
        $memTotal = $this->getSystemMemory('MemTotal');
        $memAvailable = $this->getSystemMemory('MemAvailable');

        if ($memTotal > 0) {
            return (($memTotal - $memAvailable) / $memTotal) * 100;
        }

        return 0.0;
    }

    private function getSystemMemory(string $field): int
    {
        $meminfo = file_get_contents('/proc/meminfo');
        if (preg_match("/{$field}:\s+(\d+) kB/", $meminfo, $matches)) {
            return (int)$matches[1] * 1024; // Convert to bytes
        }
        return 0;
    }

    private function getDiskUsage(): float
    {
        $total = disk_total_space('.');
        $free = disk_free_space('.');

        if ($total > 0) {
            return (($total - $free) / $total) * 100;
        }

        return 0.0;
    }

    private function getAverageResponseTime(): float
    {
        // This would integrate with your monitoring system
        // For now, return a simulated value
        return rand(50, 300);
    }

    private function getErrorRate(): float
    {
        // This would integrate with your error tracking
        return rand(0, 5) / 10;
    }

    private function getConcurrentUsers(): int
    {
        // This would integrate with your session tracking
        return rand(100, 2000);
    }

    private function getDatabaseConnectionUsage(): float
    {
        try {
            $db = \Config\Database::connect();
            $result = $db->query("SHOW STATUS LIKE 'Threads_connected'");
            $connected = $result->getRowArray()['Value'] ?? 0;

            $result = $db->query("SHOW VARIABLES LIKE 'max_connections'");
            $maxConnections = $result->getRowArray()['Value'] ?? 100;

            return ($connected / $maxConnections) * 100;
        } catch (\Exception $e) {
            return 0.0;
        }
    }

    private function getCacheHitRatio(): float
    {
        // This would integrate with your cache monitoring
        return rand(75, 95) / 100;
    }

    private function getRequestThroughput(): float
    {
        // This would integrate with your web server logs
        return rand(50, 500); // Requests per second
    }
}
```

## Load Balancing and High Availability

Load balancing distributes traffic across multiple servers to prevent any single server from becoming a bottleneck.

### Load Balancer Configuration Service

```php
<?php
// app/Services/LoadBalancerManager.php

namespace App\Services;

class LoadBalancerManager
{
    private array $servers = [];
    private string $algorithm = 'round_robin';
    private array $healthChecks = [];

    public function __construct()
    {
        $this->loadServerConfiguration();
    }

    /**
     * Register application servers
     */
    public function registerServers(array $servers): void
    {
        foreach ($servers as $server) {
            $this->servers[$server['id']] = [
                'id' => $server['id'],
                'host' => $server['host'],
                'port' => $server['port'],
                'weight' => $server['weight'] ?? 1,
                'status' => 'healthy',
                'current_connections' => 0,
                'total_requests' => 0,
                'last_health_check' => time(),
                'response_time_avg' => 0
            ];
        }
    }

    /**
     * Get next server based on load balancing algorithm
     */
    public function getNextServer(): ?array
    {
        $healthyServers = $this->getHealthyServers();

        if (empty($healthyServers)) {
            return null;
        }

        return match ($this->algorithm) {
            'round_robin' => $this->roundRobinSelection($healthyServers),
            'least_connections' => $this->leastConnectionsSelection($healthyServers),
            'weighted_round_robin' => $this->weightedRoundRobinSelection($healthyServers),
            'least_response_time' => $this->leastResponseTimeSelection($healthyServers),
            'ip_hash' => $this->ipHashSelection($healthyServers),
            default => $this->roundRobinSelection($healthyServers)
        };
    }

    /**
     * Round-robin server selection
     */
    private function roundRobinSelection(array $servers): array
    {
        static $index = 0;
        $serverIds = array_keys($servers);
        $serverId = $serverIds[$index % count($serverIds)];
        $index++;

        return $servers[$serverId];
    }

    /**
     * Least connections server selection
     */
    private function leastConnectionsSelection(array $servers): array
    {
        $minConnections = min(array_column($servers, 'current_connections'));

        foreach ($servers as $server) {
            if ($server['current_connections'] === $minConnections) {
                return $server;
            }
        }

        return reset($servers);
    }

    /**
     * Weighted round-robin selection
     */
    private function weightedRoundRobinSelection(array $servers): array
    {
        static $weights = [];
        static $currentWeights = [];

        // Initialize weights
        foreach ($servers as $id => $server) {
            if (!isset($weights[$id])) {
                $weights[$id] = $server['weight'];
                $currentWeights[$id] = 0;
            }
        }

        // Find server with highest current weight
        $selectedId = null;
        $maxWeight = -1;

        foreach ($servers as $id => $server) {
            $currentWeights[$id] += $weights[$id];

            if ($currentWeights[$id] > $maxWeight) {
                $maxWeight = $currentWeights[$id];
                $selectedId = $id;
            }
        }

        // Reduce selected server's current weight
        $totalWeight = array_sum($weights);
        $currentWeights[$selectedId] -= $totalWeight;

        return $servers[$selectedId];
    }

    /**
     * Least response time selection
     */
    private function leastResponseTimeSelection(array $servers): array
    {
        $minResponseTime = min(array_column($servers, 'response_time_avg'));

        foreach ($servers as $server) {
            if ($server['response_time_avg'] === $minResponseTime) {
                return $server;
            }
        }

        return reset($servers);
    }

    /**
     * IP hash-based selection for session affinity
     */
    private function ipHashSelection(array $servers): array
    {
        $clientIP = $_SERVER['REMOTE_ADDR'] ?? '127.0.0.1';
        $hash = crc32($clientIP);
        $serverIds = array_keys($servers);
        $index = $hash % count($serverIds);

        return $servers[$serverIds[$index]];
    }

    /**
     * Health check all servers
     */
    public function performHealthChecks(): array
    {
        $results = [];

        foreach ($this->servers as $id => $server) {
            $healthResult = $this->checkServerHealth($server);
            $this->servers[$id]['status'] = $healthResult['status'];
            $this->servers[$id]['last_health_check'] = time();
            $this->servers[$id]['response_time_avg'] = $healthResult['response_time'];

            $results[$id] = $healthResult;
        }

        return $results;
    }

    /**
     * Check individual server health
     */
    private function checkServerHealth(array $server): array
    {
        $startTime = microtime(true);
        $url = "http://{$server['host']}:{$server['port']}/health";

        try {
            $context = stream_context_create([
                'http' => [
                    'timeout' => 5,
                    'method' => 'GET'
                ]
            ]);

            $response = file_get_contents($url, false, $context);
            $responseTime = (microtime(true) - $startTime) * 1000;

            if ($response !== false) {
                $healthData = json_decode($response, true);

                return [
                    'status' => $healthData['status'] === 'healthy' ? 'healthy' : 'unhealthy',
                    'response_time' => $responseTime,
                    'details' => $healthData
                ];
            }

        } catch (\Exception $e) {
            $responseTime = (microtime(true) - $startTime) * 1000;
        }

        return [
            'status' => 'unhealthy',
            'response_time' => $responseTime ?? 5000,
            'details' => ['error' => 'Health check failed']
        ];
    }

    /**
     * Get healthy servers only
     */
    private function getHealthyServers(): array
    {
        return array_filter($this->servers, fn($server) => $server['status'] === 'healthy');
    }

    /**
     * Update server statistics
     */
    public function updateServerStats(string $serverId, array $stats): void
    {
        if (isset($this->servers[$serverId])) {
            $this->servers[$serverId] = array_merge($this->servers[$serverId], $stats);
        }
    }

    /**
     * Get load balancing statistics
     */
    public function getStatistics(): array
    {
        $totalServers = count($this->servers);
        $healthyServers = count($this->getHealthyServers());
        $totalRequests = array_sum(array_column($this->servers, 'total_requests'));
        $avgResponseTime = array_sum(array_column($this->servers, 'response_time_avg')) / max($totalServers, 1);

        return [
            'total_servers' => $totalServers,
            'healthy_servers' => $healthyServers,
            'unhealthy_servers' => $totalServers - $healthyServers,
            'total_requests' => $totalRequests,
            'average_response_time' => $avgResponseTime,
            'algorithm' => $this->algorithm,
            'servers' => $this->servers
        ];
    }

    /**
     * Configure failover behavior
     */
    public function configureFailover(array $config): void
    {
        $this->failoverConfig = array_merge([
            'max_retries' => 3,
            'retry_delay' => 1000, // milliseconds
            'circuit_breaker_threshold' => 5,
            'circuit_breaker_timeout' => 30000 // milliseconds
        ], $config);
    }

    /**
     * Handle server failover
     */
    public function handleFailover(string $failedServerId): ?array
    {
        // Mark server as unhealthy
        if (isset($this->servers[$failedServerId])) {
            $this->servers[$failedServerId]['status'] = 'unhealthy';
        }

        // Get alternative server
        $healthyServers = $this->getHealthyServers();

        if (empty($healthyServers)) {
            // All servers down - activate emergency mode
            return $this->activateEmergencyMode();
        }

        // Select backup server
        return $this->getNextServer();
    }

    /**
     * Activate emergency mode when all servers are down
     */
    private function activateEmergencyMode(): ?array
    {
        // Return a maintenance page server or cached responses
        return [
            'id' => 'emergency',
            'host' => 'localhost',
            'port' => 8080,
            'status' => 'emergency',
            'message' => 'Service temporarily unavailable'
        ];
    }

    /**
     * Load server configuration
     */
    private function loadServerConfiguration(): void
    {
        $config = config('LoadBalancer');

        $this->algorithm = $config->algorithm ?? 'round_robin';
        $this->registerServers($config->servers ?? []);
    }
}
```

## Database Scaling Strategies

Database scaling is crucial for handling increased data load and maintaining query performance.

### Database Scaling Service

```php
<?php
// app/Services/DatabaseScaling.php

namespace App\Services;

class DatabaseScaling
{
    private array $readReplicas = [];
    private array $shards = [];
    private $primaryDB;
    private $cache;

    public function __construct()
    {
        $this->primaryDB = \Config\Database::connect('default');
        $this->cache = \Config\Services::cache();
        $this->initializeReadReplicas();
        $this->initializeSharding();
    }

    /**
     * Execute read query with replica load balancing
     */
    public function executeReadQuery(string $sql, array $params = []): \CodeIgniter\Database\BaseResult
    {
        $replica = $this->selectReadReplica();

        try {
            return $replica->query($sql, $params);
        } catch (\Exception $e) {
            // Failover to primary database
            log_message('warning', 'Read replica failed, using primary: ' . $e->getMessage());
            return $this->primaryDB->query($sql, $params);
        }
    }

    /**
     * Execute write query on primary database
     */
    public function executeWriteQuery(string $sql, array $params = []): \CodeIgniter\Database\BaseResult
    {
        $result = $this->primaryDB->query($sql, $params);

        // Invalidate related cache entries
        $this->invalidateRelatedCache($sql);

        return $result;
    }

    /**
     * Execute sharded query across multiple databases
     */
    public function executeShardedQuery(string $sql, array $params, string $shardKey): array
    {
        if (empty($this->shards)) {
            // No sharding configured, use primary
            return $this->primaryDB->query($sql, $params)->getResultArray();
        }

        $shardId = $this->getShardForKey($shardKey);
        $shard = $this->shards[$shardId];

        try {
            return $shard->query($sql, $params)->getResultArray();
        } catch (\Exception $e) {
            log_message('error', "Shard {$shardId} query failed: " . $e->getMessage());
            throw $e;
        }
    }

    /**
     * Execute query across all shards and aggregate results
     */
    public function executeAggregateQuery(string $sql, array $params = []): array
    {
        if (empty($this->shards)) {
            return $this->primaryDB->query($sql, $params)->getResultArray();
        }

        $results = [];
        $errors = [];

        foreach ($this->shards as $shardId => $shard) {
            try {
                $shardResults = $shard->query($sql, $params)->getResultArray();
                $results = array_merge($results, $shardResults);
            } catch (\Exception $e) {
                $errors[] = "Shard {$shardId}: " . $e->getMessage();
            }
        }

        if (!empty($errors)) {
            log_message('warning', 'Some shards failed: ' . implode(', ', $errors));
        }

        return $results;
    }

    /**
     * Implement read-write splitting
     */
    public function query(string $sql, array $params = [], bool $forceWrite = false): \CodeIgniter\Database\BaseResult
    {
        // Determine if this is a read or write query
        $isWrite = $this->isWriteQuery($sql) || $forceWrite;

        if ($isWrite) {
            return $this->executeWriteQuery($sql, $params);
        } else {
            return $this->executeReadQuery($sql, $params);
        }
    }

    /**
     * Implement database connection pooling
     */
    public function getPooledConnection(string $type = 'read'): \CodeIgniter\Database\BaseConnection
    {
        $poolKey = "db_pool:{$type}";
        $pool = $this->cache->get($poolKey, []);

        // Check for available connections in pool
        foreach ($pool as $index => $connection) {
            if ($this->isConnectionAvailable($connection)) {
                unset($pool[$index]);
                $this->cache->save($poolKey, $pool, 3600);
                return $connection;
            }
        }

        // Create new connection if pool is empty
        return $this->createNewConnection($type);
    }

    /**
     * Return connection to pool
     */
    public function returnToPool(\CodeIgniter\Database\BaseConnection $connection, string $type = 'read'): void
    {
        $poolKey = "db_pool:{$type}";
        $pool = $this->cache->get($poolKey, []);

        // Add connection back to pool (max 10 connections per pool)
        if (count($pool) < 10) {
            $pool[] = $connection;
            $this->cache->save($poolKey, $pool, 3600);
        }
    }

    /**
     * Implement database sharding based on user ID
     */
    public function getShardedData(string $table, array $conditions, string $shardColumn = 'user_id'): array
    {
        if (!isset($conditions[$shardColumn])) {
            // If no shard key, query all shards
            return $this->queryAllShards($table, $conditions);
        }

        $shardKey = $conditions[$shardColumn];
        $shard = $this->getShardForKey($shardKey);

        $builder = $this->shards[$shard]->table($table);
        foreach ($conditions as $field => $value) {
            $builder->where($field, $value);
        }

        return $builder->get()->getResultArray();
    }

    /**
     * Insert data into appropriate shard
     */
    public function insertShardedData(string $table, array $data, string $shardColumn = 'user_id'): bool
    {
        if (!isset($data[$shardColumn])) {
            throw new \InvalidArgumentException("Shard key '{$shardColumn}' not found in data");
        }

        $shardKey = $data[$shardColumn];
        $shard = $this->getShardForKey($shardKey);

        return $this->shards[$shard]->table($table)->insert($data);
    }

    /**
     * Initialize read replicas
     */
    private function initializeReadReplicas(): void
    {
        $replicaConfig = config('Database')->replica ?? [];

        foreach ($replicaConfig as $replica) {
            try {
                $this->readReplicas[] = \Config\Database::connect($replica['group']);
            } catch (\Exception $e) {
                log_message('error', "Failed to connect to read replica: " . $e->getMessage());
            }
        }

        // If no replicas available, use primary for reads
        if (empty($this->readReplicas)) {
            $this->readReplicas[] = $this->primaryDB;
        }
    }

    /**
     * Initialize database sharding
     */
    private function initializeSharding(): void
    {
        $shardConfig = config('Database')->shards ?? [];

        foreach ($shardConfig as $shardId => $config) {
            try {
                $this->shards[$shardId] = \Config\Database::connect($config['group']);
            } catch (\Exception $e) {
                log_message('error', "Failed to connect to shard {$shardId}: " . $e->getMessage());
            }
        }
    }

    /**
     * Select read replica using round-robin
     */
    private function selectReadReplica(): \CodeIgniter\Database\BaseConnection
    {
        static $index = 0;
        $replica = $this->readReplicas[$index % count($this->readReplicas)];
        $index++;
        return $replica;
    }

    /**
     * Determine shard for given key
     */
    private function getShardForKey(string $key): string
    {
        if (empty($this->shards)) {
            return 'default';
        }

        // Use consistent hashing for shard selection
        $hash = crc32($key);
        $shardIds = array_keys($this->shards);
        $shardIndex = $hash % count($shardIds);

        return $shardIds[$shardIndex];
    }

    /**
     * Query all shards and aggregate results
     */
    private function queryAllShards(string $table, array $conditions): array
    {
        $allResults = [];

        foreach ($this->shards as $shardId => $shard) {
            try {
                $builder = $shard->table($table);
                foreach ($conditions as $field => $value) {
                    $builder->where($field, $value);
                }

                $results = $builder->get()->getResultArray();
                $allResults = array_merge($allResults, $results);

            } catch (\Exception $e) {
                log_message('warning', "Query failed on shard {$shardId}: " . $e->getMessage());
            }
        }

        return $allResults;
    }

    /**
     * Check if SQL is a write operation
     */
    private function isWriteQuery(string $sql): bool
    {
        $writeOperations = ['INSERT', 'UPDATE', 'DELETE', 'CREATE', 'ALTER', 'DROP', 'TRUNCATE'];
        $upperSQL = strtoupper(trim($sql));

        foreach ($writeOperations as $operation) {
            if (strpos($upperSQL, $operation) === 0) {
                return true;
            }
        }

        return false;
    }

    /**
     * Check if database connection is available
     */
    private function isConnectionAvailable(\CodeIgniter\Database\BaseConnection $connection): bool
    {
        try {
            $connection->query('SELECT 1');
            return true;
        } catch (\Exception $e) {
            return false;
        }
    }

    /**
     * Create new database connection
     */
    private function createNewConnection(string $type): \CodeIgniter\Database\BaseConnection
    {
        if ($type === 'write') {
            return \Config\Database::connect('default');
        }

        // Return a read replica connection
        return \Config\Database::connect('replica');
    }

    /**
     * Invalidate cache entries related to the query
     */
    private function invalidateRelatedCache(string $sql): void
    {
        // Extract table name from SQL
        if (preg_match('/(?:FROM|INTO|UPDATE|JOIN)\s+`?(\w+)`?/i', $sql, $matches)) {
            $table = $matches[1];

            // Invalidate all cache entries for this table
            $cacheKeys = $this->cache->getCacheInfo();
            foreach ($cacheKeys as $key => $info) {
                if (strpos($key, "table:{$table}") === 0) {
                    $this->cache->delete($key);
                }
            }
        }
    }

    /**
     * Monitor database performance
     */
    public function getPerformanceMetrics(): array
    {
        $metrics = [
            'primary' => $this->getDatabaseMetrics($this->primaryDB),
            'replicas' => [],
            'shards' => []
        ];

        foreach ($this->readReplicas as $index => $replica) {
            $metrics['replicas'][$index] = $this->getDatabaseMetrics($replica);
        }

        foreach ($this->shards as $shardId => $shard) {
            $metrics['shards'][$shardId] = $this->getDatabaseMetrics($shard);
        }

        return $metrics;
    }

    /**
     * Get metrics for a specific database connection
     */
    private function getDatabaseMetrics(\CodeIgniter\Database\BaseConnection $db): array
    {
        try {
            $status = $db->query("SHOW STATUS LIKE '%Threads_connected%'")->getResultArray();
            $variables = $db->query("SHOW VARIABLES LIKE '%max_connections%'")->getResultArray();

            return [
                'connected_threads' => $status[0]['Value'] ?? 0,
                'max_connections' => $variables[0]['Value'] ?? 0,
                'connection_usage' => ($status[0]['Value'] ?? 0) / max($variables[0]['Value'] ?? 1, 1) * 100,
                'status' => 'healthy'
            ];

        } catch (\Exception $e) {
            return [
                'status' => 'unhealthy',
                'error' => $e->getMessage()
            ];
        }
    }
}
```

## Distributed Caching and Session Management

Distributed caching ensures consistent performance across multiple application servers.

### Distributed Cache Manager

```php
<?php
// app/Services/DistributedCacheManager.php

namespace App\Services;

class DistributedCacheManager
{
    private array $cacheNodes = [];
    private string $algorithm = 'consistent_hashing';
    private array $hashRing = [];

    public function __construct()
    {
        $this->initializeCacheNodes();
        $this->buildHashRing();
    }

    /**
     * Store data across distributed cache
     */
    public function set(string $key, mixed $value, int $ttl = 3600, int $replicationFactor = 2): bool
    {
        $nodes = $this->selectNodes($key, $replicationFactor);
        $success = 0;

        foreach ($nodes as $node) {
            try {
                if ($this->setOnNode($node, $key, $value, $ttl)) {
                    $success++;
                }
            } catch (\Exception $e) {
                log_message('warning', "Cache set failed on node {$node['id']}: " . $e->getMessage());
            }
        }

        // Consider successful if at least one node succeeded
        return $success > 0;
    }

    /**
     * Retrieve data from distributed cache
     */
    public function get(string $key): mixed
    {
        $nodes = $this->selectNodes($key);

        foreach ($nodes as $node) {
            try {
                $value = $this->getFromNode($node, $key);
                if ($value !== null) {
                    return $value;
                }
            } catch (\Exception $e) {
                log_message('warning', "Cache get failed on node {$node['id']}: " . $e->getMessage());
            }
        }

        return null;
    }

    /**
     * Delete from distributed cache
     */
    public function delete(string $key): bool
    {
        $nodes = $this->selectNodes($key);
        $success = 0;

        foreach ($nodes as $node) {
            try {
                if ($this->deleteFromNode($node, $key)) {
                    $success++;
                }
            } catch (\Exception $e) {
                log_message('warning', "Cache delete failed on node {$node['id']}: " . $e->getMessage());
            }
        }

        return $success > 0;
    }

    /**
     * Implement distributed locking
     */
    public function lock(string $key, int $timeout = 30): ?string
    {
        $lockKey = "lock:{$key}";
        $lockValue = uniqid() . ':' . time();
        $nodes = $this->selectNodes($lockKey);

        $acquiredLocks = 0;
        $requiredLocks = (int)ceil(count($nodes) / 2) + 1; // Majority

        foreach ($nodes as $node) {
            try {
                if ($this->acquireLockOnNode($node, $lockKey, $lockValue, $timeout)) {
                    $acquiredLocks++;
                }
            } catch (\Exception $e) {
                log_message('warning', "Lock acquisition failed on node {$node['id']}: " . $e->getMessage());
            }
        }

        if ($acquiredLocks >= $requiredLocks) {
            return $lockValue;
        }

        // Release partial locks
        $this->releaseLock($lockKey, $lockValue);
        return null;
    }

    /**
     * Release distributed lock
     */
    public function releaseLock(string $key, string $lockValue): bool
    {
        $lockKey = "lock:{$key}";
        $nodes = $this->selectNodes($lockKey);
        $success = 0;

        foreach ($nodes as $node) {
            try {
                if ($this->releaseLockOnNode($node, $lockKey, $lockValue)) {
                    $success++;
                }
            } catch (\Exception $e) {
                log_message('warning', "Lock release failed on node {$node['id']}: " . $e->getMessage());
            }
        }

        return $success > 0;
    }

    /**
     * Implement cache warming across nodes
     */
    public function warmCache(array $warmupData): array
    {
        $results = [];

        foreach ($warmupData as $item) {
            $key = $item['key'];
            $value = $item['value'];
            $ttl = $item['ttl'] ?? 3600;

            $nodes = $this->selectNodes($key);
            $nodeResults = [];

            foreach ($nodes as $node) {
                try {
                    $nodeResults[$node['id']] = $this->setOnNode($node, $key, $value, $ttl);
                } catch (\Exception $e) {
                    $nodeResults[$node['id']] = false;
                    log_message('error', "Cache warm failed on node {$node['id']}: " . $e->getMessage());
                }
            }

            $results[$key] = $nodeResults;
        }

        return $results;
    }

    /**
     * Monitor cache cluster health
     */
    public function getClusterHealth(): array
    {
        $health = [
            'total_nodes' => count($this->cacheNodes),
            'healthy_nodes' => 0,
            'unhealthy_nodes' => 0,
            'nodes' => []
        ];

        foreach ($this->cacheNodes as $node) {
            $nodeHealth = $this->checkNodeHealth($node);
            $health['nodes'][$node['id']] = $nodeHealth;

            if ($nodeHealth['status'] === 'healthy') {
                $health['healthy_nodes']++;
            } else {
                $health['unhealthy_nodes']++;
            }
        }

        $health['cluster_status'] = $health['healthy_nodes'] > 0 ? 'operational' : 'down';

        return $health;
    }

    /**
     * Rebalance cache after node changes
     */
    public function rebalanceCache(): array
    {
        $this->buildHashRing();
        $rebalanceStats = [
            'moved_keys' => 0,
            'failed_moves' => 0,
            'total_time' => 0
        ];

        $startTime = microtime(true);

        // This would involve moving cached data to new nodes
        // Implementation depends on your specific caching backend

        $rebalanceStats['total_time'] = microtime(true) - $startTime;

        return $rebalanceStats;
    }

    /**
     * Initialize cache nodes from configuration
     */
    private function initializeCacheNodes(): void
    {
        $cacheConfig = config('Cache')->distributed ?? [];

        foreach ($cacheConfig['nodes'] as $nodeConfig) {
            $this->cacheNodes[] = [
                'id' => $nodeConfig['id'],
                'host' => $nodeConfig['host'],
                'port' => $nodeConfig['port'],
                'weight' => $nodeConfig['weight'] ?? 1,
                'connection' => $this->createNodeConnection($nodeConfig)
            ];
        }
    }

    /**
     * Build consistent hash ring
     */
    private function buildHashRing(): void
    {
        $this->hashRing = [];

        foreach ($this->cacheNodes as $node) {
            $weight = $node['weight'];

            // Create multiple points for each node based on weight
            for ($i = 0; $i < $weight * 100; $i++) {
                $point = crc32($node['id'] . ':' . $i);
                $this->hashRing[$point] = $node;
            }
        }

        // Sort by hash value
        ksort($this->hashRing);
    }

    /**
     * Select nodes for a given key using consistent hashing
     */
    private function selectNodes(string $key, int $count = 1): array
    {
        if (empty($this->hashRing)) {
            return array_slice($this->cacheNodes, 0, $count);
        }

        $hash = crc32($key);
        $selectedNodes = [];
        $usedNodeIds = [];

        // Find first node after the hash point
        $ringKeys = array_keys($this->hashRing);
        $startIndex = 0;

        foreach ($ringKeys as $index => $ringKey) {
            if ($ringKey >= $hash) {
                $startIndex = $index;
                break;
            }
        }

        // Select nodes starting from the calculated position
        $ringCount = count($ringKeys);
        for ($i = 0; $i < $ringCount && count($selectedNodes) < $count; $i++) {
            $index = ($startIndex + $i) % $ringCount;
            $node = $this->hashRing[$ringKeys[$index]];

            // Avoid selecting the same node multiple times
            if (!in_array($node['id'], $usedNodeIds)) {
                $selectedNodes[] = $node;
                $usedNodeIds[] = $node['id'];
            }
        }

        return $selectedNodes;
    }

    /**
     * Set value on specific node
     */
    private function setOnNode(array $node, string $key, mixed $value, int $ttl): bool
    {
        $connection = $node['connection'];

        // Implementation depends on cache backend (Redis, Memcached, etc.)
        if ($connection instanceof \Redis) {
            return $connection->setex($key, $ttl, serialize($value));
        }

        return false;
    }

    /**
     * Get value from specific node
     */
    private function getFromNode(array $node, string $key): mixed
    {
        $connection = $node['connection'];

        if ($connection instanceof \Redis) {
            $value = $connection->get($key);
            return $value !== false ? unserialize($value) : null;
        }

        return null;
    }

    /**
     * Delete value from specific node
     */
    private function deleteFromNode(array $node, string $key): bool
    {
        $connection = $node['connection'];

        if ($connection instanceof \Redis) {
            return $connection->del($key) > 0;
        }

        return false;
    }

    /**
     * Acquire lock on specific node
     */
    private function acquireLockOnNode(array $node, string $lockKey, string $lockValue, int $timeout): bool
    {
        $connection = $node['connection'];

        if ($connection instanceof \Redis) {
            return $connection->set($lockKey, $lockValue, ['nx', 'ex' => $timeout]);
        }

        return false;
    }

    /**
     * Release lock on specific node
     */
    private function releaseLockOnNode(array $node, string $lockKey, string $lockValue): bool
    {
        $connection = $node['connection'];

        if ($connection instanceof \Redis) {
            $script = "
                if redis.call('get', KEYS[1]) == ARGV[1] then
                    return redis.call('del', KEYS[1])
                else
                    return 0
                end
            ";
            return $connection->eval($script, [$lockKey, $lockValue], 1) > 0;
        }

        return false;
    }

    /**
     * Check health of specific node
     */
    private function checkNodeHealth(array $node): array
    {
        try {
            $connection = $node['connection'];
            $startTime = microtime(true);

            if ($connection instanceof \Redis) {
                $pong = $connection->ping();
                $responseTime = (microtime(true) - $startTime) * 1000;

                return [
                    'status' => $pong === 'PONG' ? 'healthy' : 'unhealthy',
                    'response_time' => $responseTime,
                    'memory_usage' => $connection->info('memory')['used_memory'] ?? 0
                ];
            }

        } catch (\Exception $e) {
            return [
                'status' => 'unhealthy',
                'error' => $e->getMessage(),
                'response_time' => 5000
            ];
        }

        return ['status' => 'unknown'];
    }

    /**
     * Create connection to cache node
     */
    private function createNodeConnection(array $config): mixed
    {
        try {
            $redis = new \Redis();
            $redis->connect($config['host'], $config['port']);

            if (isset($config['auth'])) {
                $redis->auth($config['auth']);
            }

            return $redis;

        } catch (\Exception $e) {
            log_message('error', "Failed to connect to cache node {$config['id']}: " . $e->getMessage());
            return null;
        }
    }
}
```

## Auto-Scaling and Infrastructure

Implementing auto-scaling ensures your application can handle traffic spikes automatically.

### Auto-Scaling Service

```php
<?php
// app/Services/AutoScalingService.php

namespace App\Services;

class AutoScalingService
{
    private array $scalingPolicies = [];
    private array $instances = [];
    private $metricsCollector;

    public function __construct()
    {
        $this->metricsCollector = new MetricsCollector();
        $this->loadScalingPolicies();
    }

    /**
     * Monitor metrics and trigger scaling
     */
    public function monitorAndScale(): array
    {
        $metrics = $this->metricsCollector->collectMetrics();
        $scalingActions = [];

        foreach ($this->scalingPolicies as $policy) {
            $action = $this->evaluateScalingPolicy($policy, $metrics);

            if ($action) {
                $scalingActions[] = $this->executeScalingAction($action);
            }
        }

        return [
            'timestamp' => time(),
            'metrics' => $metrics,
            'actions_taken' => $scalingActions,
            'current_instances' => count($this->instances)
        ];
    }

    /**
     * Scale out (add instances)
     */
    public function scaleOut(int $count = 1, array $options = []): array
    {
        $newInstances = [];

        for ($i = 0; $i < $count; $i++) {
            $instance = $this->launchInstance($options);
            if ($instance) {
                $this->instances[$instance['id']] = $instance;
                $newInstances[] = $instance;
            }
        }

        // Update load balancer configuration
        if (!empty($newInstances)) {
            $this->updateLoadBalancer();
        }

        return [
            'action' => 'scale_out',
            'requested_count' => $count,
            'launched_count' => count($newInstances),
            'new_instances' => $newInstances,
            'total_instances' => count($this->instances)
        ];
    }

    /**
     * Scale in (remove instances)
     */
    public function scaleIn(int $count = 1): array
    {
        $instancesToTerminate = $this->selectInstancesForTermination($count);
        $terminatedInstances = [];

        foreach ($instancesToTerminate as $instance) {
            if ($this->terminateInstance($instance['id'])) {
                unset($this->instances[$instance['id']]);
                $terminatedInstances[] = $instance;
            }
        }

        // Update load balancer configuration
        if (!empty($terminatedInstances)) {
            $this->updateLoadBalancer();
        }

        return [
            'action' => 'scale_in',
            'requested_count' => $count,
            'terminated_count' => count($terminatedInstances),
            'terminated_instances' => $terminatedInstances,
            'total_instances' => count($this->instances)
        ];
    }

    /**
     * Evaluate scaling policy against current metrics
     */
    private function evaluateScalingPolicy(array $policy, array $metrics): ?array
    {
        $triggerConditions = $policy['trigger_conditions'];
        $triggered = true;

        // Check all trigger conditions
        foreach ($triggerConditions as $condition) {
            $metricValue = $metrics[$condition['metric']] ?? 0;
            $threshold = $condition['threshold'];
            $operator = $condition['operator'];

            $conditionMet = match ($operator) {
                '>' => $metricValue > $threshold,
                '<' => $metricValue < $threshold,
                '>=' => $metricValue >= $threshold,
                '<=' => $metricValue <= $threshold,
                '==' => $metricValue == $threshold,
                default => false
            };

            if (!$conditionMet) {
                $triggered = false;
                break;
            }
        }

        if ($triggered && $this->checkCooldown($policy)) {
            return [
                'policy_name' => $policy['name'],
                'action' => $policy['action'],
                'scale_amount' => $policy['scale_amount'],
                'options' => $policy['options'] ?? []
            ];
        }

        return null;
    }

    /**
     * Execute scaling action
     */
    private function executeScalingAction(array $action): array
    {
        $result = [];

        switch ($action['action']) {
            case 'scale_out':
                $result = $this->scaleOut($action['scale_amount'], $action['options']);
                break;

            case 'scale_in':
                $result = $this->scaleIn($action['scale_amount']);
                break;

            case 'scale_up':
                $result = $this->scaleUp($action['options']);
                break;

            case 'scale_down':
                $result = $this->scaleDown($action['options']);
                break;

            default:
                $result = ['error' => 'Unknown scaling action: ' . $action['action']];
        }

        // Record scaling action
        $this->recordScalingAction($action, $result);

        return $result;
    }

    /**
     * Launch new instance
     */
    private function launchInstance(array $options = []): ?array
    {
        $instanceConfig = array_merge([
            'image_id' => 'ami-getitdone-latest',
            'instance_type' => 't3.medium',
            'security_groups' => ['getitdone-web'],
            'user_data' => $this->generateUserData()
        ], $options);

        try {
            // This would integrate with your cloud provider's API
            $instanceId = $this->cloudProvider->launchInstance($instanceConfig);

            $instance = [
                'id' => $instanceId,
                'type' => $instanceConfig['instance_type'],
                'launch_time' => time(),
                'status' => 'launching',
                'config' => $instanceConfig
            ];

            // Wait for instance to be ready
            if ($this->waitForInstanceReady($instanceId)) {
                $instance['status'] = 'running';
                $instance['ip_address'] = $this->getInstanceIP($instanceId);
                return $instance;
            }

        } catch (\Exception $e) {
            log_message('error', 'Failed to launch instance: ' . $e->getMessage());
        }

        return null;
    }

    /**
     * Terminate instance gracefully
     */
    private function terminateInstance(string $instanceId): bool
    {
        try {
            // Drain connections first
            $this->drainInstanceConnections($instanceId);

            // Wait for active requests to complete
            sleep(30);

            // Remove from load balancer
            $this->removeFromLoadBalancer($instanceId);

            // Terminate the instance
            return $this->cloudProvider->terminateInstance($instanceId);

        } catch (\Exception $e) {
            log_message('error', "Failed to terminate instance {$instanceId}: " . $e->getMessage());
            return false;
        }
    }

    /**
     * Select instances for termination (least recently launched)
     */
    private function selectInstancesForTermination(int $count): array
    {
        // Don't terminate the last instance
        if (count($this->instances) <= 1) {
            return [];
        }

        $availableInstances = $this->instances;
        $maxTerminatable = count($availableInstances) - 1;
        $count = min($count, $maxTerminatable);

        // Sort by launch time (oldest first)
        uasort($availableInstances, fn($a, $b) => $a['launch_time'] <=> $b['launch_time']);

        return array_slice($availableInstances, 0, $count, true);
    }

    /**
     * Check cooldown period for scaling policy
     */
    private function checkCooldown(array $policy): bool
    {
        $cooldownKey = "scaling_cooldown:{$policy['name']}";
        $lastExecution = \Config\Services::cache()->get($cooldownKey);

        if ($lastExecution) {
            $cooldownPeriod = $policy['cooldown'] ?? 300; // 5 minutes default
            return (time() - $lastExecution) >= $cooldownPeriod;
        }

        return true;
    }

    /**
     * Record scaling action for audit and cooldown
     */
    private function recordScalingAction(array $action, array $result): void
    {
        $record = [
            'timestamp' => time(),
            'action' => $action,
            'result' => $result
        ];

        // Store in database for audit
        $db = \Config\Database::connect();
        $db->table('scaling_actions')->insert($record);

        // Set cooldown
        $cooldownKey = "scaling_cooldown:{$action['policy_name']}";
        \Config\Services::cache()->save($cooldownKey, time(), 300);

        log_message('info', 'Scaling action executed: ' . json_encode($record));
    }

    /**
     * Update load balancer with current instances
     */
    private function updateLoadBalancer(): void
    {
        $loadBalancer = new LoadBalancerManager();

        $servers = [];
        foreach ($this->instances as $instance) {
            if ($instance['status'] === 'running' && isset($instance['ip_address'])) {
                $servers[] = [
                    'id' => $instance['id'],
                    'host' => $instance['ip_address'],
                    'port' => 80,
                    'weight' => 1
                ];
            }
        }

        $loadBalancer->registerServers($servers);
    }

    /**
     * Generate user data script for new instances
     */
    private function generateUserData(): string
    {
        return base64_encode("#!/bin/bash
            # Update system
            apt-get update -y

            # Install required packages
            apt-get install -y nginx php8.1-fpm php8.1-mysql php8.1-redis

            # Download and deploy application
            cd /var/www
            git clone https://github.com/yourorg/getitdone.git
            cd getitdone
            composer install --no-dev --optimize-autoloader

            # Configure nginx
            cp deploy/nginx.conf /etc/nginx/sites-available/default
            systemctl restart nginx

            # Start services
            systemctl enable php8.1-fpm nginx
            systemctl start php8.1-fpm nginx

            # Register with load balancer
            curl -X POST http://load-balancer:8080/register \\
                -H 'Content-Type: application/json' \\
                -d '{\"instance_id\":\"'$(curl -s http://169.254.169.254/latest/meta-data/instance-id)'\",\"status\":\"ready\"}'
        ");
    }

    /**
     * Load scaling policies from configuration
     */
    private function loadScalingPolicies(): void
    {
        $this->scalingPolicies = [
            [
                'name' => 'high_cpu_scale_out',
                'trigger_conditions' => [
                    ['metric' => 'cpu_usage', 'operator' => '>', 'threshold' => 75]
                ],
                'action' => 'scale_out',
                'scale_amount' => 2,
                'cooldown' => 300
            ],
            [
                'name' => 'low_cpu_scale_in',
                'trigger_conditions' => [
                    ['metric' => 'cpu_usage', 'operator' => '<', 'threshold' => 25],
                    ['metric' => 'instance_count', 'operator' => '>', 'threshold' => 1]
                ],
                'action' => 'scale_in',
                'scale_amount' => 1,
                'cooldown' => 600
            ],
            [
                'name' => 'high_memory_scale_out',
                'trigger_conditions' => [
                    ['metric' => 'memory_usage', 'operator' => '>', 'threshold' => 85]
                ],
                'action' => 'scale_out',
                'scale_amount' => 1,
                'cooldown' => 300
            ],
            [
                'name' => 'response_time_scale_out',
                'trigger_conditions' => [
                    ['metric' => 'response_time', 'operator' => '>', 'threshold' => 1000]
                ],
                'action' => 'scale_out',
                'scale_amount' => 3,
                'cooldown' => 180
            ]
        ];
    }

    /**
     * Get scaling recommendations
     */
    public function getScalingRecommendations(): array
    {
        $metrics = $this->metricsCollector->collectMetrics();
        $recommendations = [];

        // Analyze trends
        $trends = $this->analyzeMetricTrends($metrics);

        if ($trends['cpu_trend'] === 'increasing' && $metrics['cpu_usage'] > 60) {
            $recommendations[] = [
                'type' => 'proactive_scale_out',
                'reason' => 'CPU usage trend indicates upcoming threshold breach',
                'action' => 'Add 1-2 instances before threshold is reached'
            ];
        }

        if ($trends['response_time_trend'] === 'increasing') {
            $recommendations[] = [
                'type' => 'performance_optimization',
                'reason' => 'Response time is increasing',
                'action' => 'Investigate performance bottlenecks or add capacity'
            ];
        }

        return [
            'current_metrics' => $metrics,
            'trends' => $trends,
            'recommendations' => $recommendations,
            'estimated_cost_impact' => $this->estimateCostImpact($recommendations)
        ];
    }

    private function analyzeMetricTrends(array $currentMetrics): array
    {
        // This would analyze historical data
        // For now, return simulated trends
        return [
            'cpu_trend' => 'stable',
            'memory_trend' => 'increasing',
            'response_time_trend' => 'stable',
            'error_rate_trend' => 'decreasing'
        ];
    }

    private function estimateCostImpact(array $recommendations): array
    {
        $hourlyCost = 0.05; // $0.05 per instance per hour
        $estimatedAdditionalInstances = 0;

        foreach ($recommendations as $rec) {
            if ($rec['type'] === 'proactive_scale_out') {
                $estimatedAdditionalInstances += 2;
            }
        }

        return [
            'additional_instances' => $estimatedAdditionalInstances,
            'hourly_cost_increase' => $estimatedAdditionalInstances * $hourlyCost,
            'monthly_cost_increase' => $estimatedAdditionalInstances * $hourlyCost * 24 * 30
        ];
    }
}
```

## Summary

Scaling PHP applications requires a multi-faceted approach that addresses different layers of your architecture. The comprehensive scaling strategies we've implemented include:

1. **Scaling Assessment**: Automated monitoring and recommendation systems
2. **Load Balancing**: Intelligent traffic distribution across multiple servers
3. **Database Scaling**: Read replicas, sharding, and connection pooling
4. **Distributed Caching**: Consistent hashing and cache clustering
5. **Auto-Scaling**: Automated instance management based on metrics

These scaling techniques work together to create a robust, self-managing infrastructure that can handle varying loads efficiently while maintaining performance and reliability.

## Key Takeaways

- Scaling requires both vertical (scaling up) and horizontal (scaling out) strategies
- Load balancing is essential for distributing traffic across multiple servers
- Database scaling often becomes the bottleneck in high-traffic applications
- Distributed caching ensures consistent performance across server clusters
- Auto-scaling reduces operational overhead and improves cost efficiency
- Monitoring and metrics are crucial for effective scaling decisions

In the next chapter, we'll explore advanced database techniques that complement our scaling strategies and help manage complex data relationships at scale.

## Exercises

1. Implement health checks for your load balancer configuration
2. Set up database read replicas for your GetItDone application
3. Create auto-scaling policies based on your application's specific metrics
4. Implement distributed session storage using Redis clustering
5. Set up monitoring and alerting for your scaled infrastructure
6. Test failover scenarios and document recovery procedures
7. Implement cache warming strategies for new instances
8. Create cost optimization rules for your auto-scaling setup