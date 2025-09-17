# Chapter 33: Performance Optimization and Caching

Performance optimization is crucial for delivering exceptional user experiences and managing server resources efficiently. A fast application not only improves user satisfaction but also reduces infrastructure costs and improves search engine rankings.

This chapter explores comprehensive performance optimization strategies, from database query optimization to advanced caching techniques. We'll implement these optimizations in our GetItDone application to handle thousands of concurrent users while maintaining responsiveness.

## Understanding Performance Bottlenecks

Before optimizing, we need to identify where bottlenecks occur and measure their impact.

### Performance Profiling Service

```php
<?php
// app/Services/PerformanceProfiler.php

namespace App\Services;

class PerformanceProfiler
{
    private array $timers = [];
    private array $memorySnapshots = [];
    private array $queryLog = [];
    private bool $enabled;

    public function __construct()
    {
        $this->enabled = ENVIRONMENT !== 'production' || env('ENABLE_PROFILING', false);
    }

    /**
     * Start timing a code section
     */
    public function startTimer(string $name): void
    {
        if (!$this->enabled) return;

        $this->timers[$name] = [
            'start' => microtime(true),
            'memory_start' => memory_get_usage(true),
            'peak_memory_start' => memory_get_peak_usage(true)
        ];
    }

    /**
     * Stop timing and record results
     */
    public function stopTimer(string $name): float
    {
        if (!$this->enabled || !isset($this->timers[$name])) {
            return 0.0;
        }

        $timer = $this->timers[$name];
        $duration = microtime(true) - $timer['start'];

        $this->timers[$name] = array_merge($timer, [
            'duration' => $duration,
            'memory_end' => memory_get_usage(true),
            'memory_peak' => memory_get_peak_usage(true),
            'memory_used' => memory_get_usage(true) - $timer['memory_start']
        ]);

        return $duration;
    }

    /**
     * Log database query performance
     */
    public function logQuery(string $sql, array $bindings, float $duration): void
    {
        if (!$this->enabled) return;

        $this->queryLog[] = [
            'sql' => $sql,
            'bindings' => $bindings,
            'duration' => $duration,
            'memory' => memory_get_usage(true),
            'timestamp' => microtime(true)
        ];
    }

    /**
     * Take memory snapshot
     */
    public function snapshot(string $label): void
    {
        if (!$this->enabled) return;

        $this->memorySnapshots[$label] = [
            'memory' => memory_get_usage(true),
            'peak' => memory_get_peak_usage(true),
            'timestamp' => microtime(true)
        ];
    }

    /**
     * Get performance report
     */
    public function getReport(): array
    {
        if (!$this->enabled) {
            return ['enabled' => false];
        }

        return [
            'enabled' => true,
            'request_time' => $_SERVER['REQUEST_TIME_FLOAT'] ?? 0,
            'total_duration' => microtime(true) - ($_SERVER['REQUEST_TIME_FLOAT'] ?? 0),
            'peak_memory' => memory_get_peak_usage(true),
            'current_memory' => memory_get_usage(true),
            'timers' => $this->timers,
            'queries' => $this->analyzeQueries(),
            'memory_snapshots' => $this->memorySnapshots,
            'recommendations' => $this->generateRecommendations()
        ];
    }

    /**
     * Analyze query performance
     */
    private function analyzeQueries(): array
    {
        $totalQueries = count($this->queryLog);
        $totalTime = array_sum(array_column($this->queryLog, 'duration'));
        $slowQueries = array_filter($this->queryLog, fn($q) => $q['duration'] > 0.1);

        return [
            'total_queries' => $totalQueries,
            'total_time' => $totalTime,
            'average_time' => $totalQueries > 0 ? $totalTime / $totalQueries : 0,
            'slow_queries' => count($slowQueries),
            'slowest_queries' => array_slice(
                array_reverse(array_column($this->queryLog, null, 'duration')),
                0, 5
            )
        ];
    }

    /**
     * Generate performance recommendations
     */
    private function generateRecommendations(): array
    {
        $recommendations = [];
        $queries = $this->analyzeQueries();

        if ($queries['slow_queries'] > 0) {
            $recommendations[] = "Optimize {$queries['slow_queries']} slow queries (>100ms)";
        }

        if ($queries['total_queries'] > 50) {
            $recommendations[] = "Consider query optimization - {$queries['total_queries']} queries executed";
        }

        $peakMemory = memory_get_peak_usage(true);
        if ($peakMemory > 64 * 1024 * 1024) { // 64MB
            $recommendations[] = "High memory usage: " . $this->formatBytes($peakMemory);
        }

        return $recommendations;
    }

    private function formatBytes(int $bytes): string
    {
        $units = ['B', 'KB', 'MB', 'GB'];
        $pow = floor(log($bytes) / log(1024));
        return round($bytes / (1024 ** $pow), 2) . ' ' . $units[$pow];
    }

    /**
     * Output performance debugging info
     */
    public function debugOutput(): void
    {
        if (!$this->enabled || !CI_DEBUG) return;

        $report = $this->getReport();

        echo "<div style='position: fixed; bottom: 0; right: 0; background: #000; color: #fff; padding: 10px; font-family: monospace; font-size: 12px; z-index: 9999;'>";
        echo "<strong>Performance Debug</strong><br>";
        echo "Total Time: " . round($report['total_duration'], 3) . "s<br>";
        echo "Peak Memory: " . $this->formatBytes($report['peak_memory']) . "<br>";
        echo "Queries: {$report['queries']['total_queries']} ({$report['queries']['slow_queries']} slow)<br>";

        if (!empty($report['recommendations'])) {
            echo "<strong>Recommendations:</strong><br>";
            foreach ($report['recommendations'] as $rec) {
                echo "• {$rec}<br>";
            }
        }
        echo "</div>";
    }
}
```

## Database Query Optimization

Database queries are often the biggest performance bottleneck in web applications.

### Query Optimization Service

```php
<?php
// app/Services/QueryOptimizer.php

namespace App\Services;

use CodeIgniter\Database\BaseConnection;

class QueryOptimizer
{
    private $db;
    private $profiler;
    private $cache;

    public function __construct()
    {
        $this->db = \Config\Database::connect();
        $this->profiler = new PerformanceProfiler();
        $this->cache = \Config\Services::cache();
    }

    /**
     * Execute optimized query with caching
     */
    public function executeOptimized(string $sql, array $bindings = [], int $cacheTTL = 0): \CodeIgniter\Database\BaseResult
    {
        $cacheKey = $this->generateCacheKey($sql, $bindings);

        // Try cache first if TTL is set
        if ($cacheTTL > 0) {
            $cached = $this->cache->get($cacheKey);
            if ($cached !== null) {
                return $this->createResultFromCache($cached);
            }
        }

        // Profile the query
        $this->profiler->startTimer("query:{$cacheKey}");

        $result = $this->db->query($sql, $bindings);
        $duration = $this->profiler->stopTimer("query:{$cacheKey}");

        $this->profiler->logQuery($sql, $bindings, $duration);

        // Cache result if TTL is set
        if ($cacheTTL > 0) {
            $this->cache->save($cacheKey, $result->getResultArray(), $cacheTTL);
        }

        // Log slow queries
        if ($duration > 0.1) {
            $this->logSlowQuery($sql, $bindings, $duration);
        }

        return $result;
    }

    /**
     * Optimize SELECT queries with automatic indexing suggestions
     */
    public function optimizeSelect(string $table, array $conditions = [], array $options = []): array
    {
        $builder = $this->db->table($table);

        // Apply conditions
        foreach ($conditions as $field => $value) {
            if (is_array($value)) {
                $builder->whereIn($field, $value);
            } else {
                $builder->where($field, $value);
            }
        }

        // Apply options
        if (isset($options['limit'])) {
            $builder->limit($options['limit']);
        }

        if (isset($options['offset'])) {
            $builder->offset($options['offset']);
        }

        if (isset($options['order'])) {
            foreach ($options['order'] as $field => $direction) {
                $builder->orderBy($field, $direction);
            }
        }

        if (isset($options['select'])) {
            $builder->select($options['select']);
        }

        // Get query and analyze
        $sql = $builder->getCompiledSelect(false);
        $this->analyzeQueryPerformance($sql);

        return $builder->get()->getResultArray();
    }

    /**
     * Batch insert optimization
     */
    public function optimizedBatchInsert(string $table, array $data, int $batchSize = 1000): bool
    {
        if (empty($data)) return true;

        $this->profiler->startTimer('batch_insert');

        // Process in batches to avoid memory issues
        $chunks = array_chunk($data, $batchSize);
        $success = true;

        $this->db->transBegin();

        try {
            foreach ($chunks as $chunk) {
                $result = $this->db->table($table)->insertBatch($chunk);
                if (!$result) {
                    $success = false;
                    break;
                }
            }

            if ($success) {
                $this->db->transCommit();
            } else {
                $this->db->transRollback();
            }

        } catch (\Exception $e) {
            $this->db->transRollback();
            $success = false;
            log_message('error', 'Batch insert failed: ' . $e->getMessage());
        }

        $this->profiler->stopTimer('batch_insert');

        return $success;
    }

    /**
     * Optimize joins with proper indexing
     */
    public function optimizedJoin(array $joinConfig): array
    {
        $mainTable = $joinConfig['main_table'];
        $builder = $this->db->table($mainTable);

        // Apply joins
        foreach ($joinConfig['joins'] as $join) {
            $type = $join['type'] ?? 'LEFT';
            $builder->join($join['table'], $join['condition'], strtolower($type));
        }

        // Apply conditions
        if (isset($joinConfig['conditions'])) {
            foreach ($joinConfig['conditions'] as $condition) {
                $builder->where($condition);
            }
        }

        // Select specific fields to reduce data transfer
        if (isset($joinConfig['select'])) {
            $builder->select($joinConfig['select']);
        }

        $sql = $builder->getCompiledSelect(false);

        // Analyze join performance
        $this->analyzeJoinPerformance($sql, $joinConfig);

        return $builder->get()->getResultArray();
    }

    /**
     * Analyze query performance using EXPLAIN
     */
    private function analyzeQueryPerformance(string $sql): void
    {
        try {
            $explainResult = $this->db->query("EXPLAIN " . $sql)->getResultArray();

            foreach ($explainResult as $row) {
                // Check for potential issues
                if ($row['type'] === 'ALL') {
                    $this->suggestIndex($row['table'], 'Full table scan detected');
                }

                if (isset($row['Extra']) && strpos($row['Extra'], 'Using filesort') !== false) {
                    $this->suggestIndex($row['table'], 'Filesort detected - consider ORDER BY index');
                }

                if (isset($row['rows']) && $row['rows'] > 10000) {
                    $this->suggestOptimization($sql, "Query examines {$row['rows']} rows");
                }
            }

        } catch (\Exception $e) {
            // MySQL might not support EXPLAIN for this query type
            log_message('debug', 'Could not analyze query: ' . $e->getMessage());
        }
    }

    /**
     * Analyze join performance
     */
    private function analyzeJoinPerformance(string $sql, array $joinConfig): void
    {
        $this->analyzeQueryPerformance($sql);

        // Additional join-specific analysis
        if (count($joinConfig['joins']) > 3) {
            $this->suggestOptimization($sql, 'Consider reducing number of joins or using subqueries');
        }
    }

    /**
     * Suggest database indexes
     */
    private function suggestIndex(string $table, string $reason): void
    {
        $suggestion = [
            'type' => 'index_suggestion',
            'table' => $table,
            'reason' => $reason,
            'timestamp' => date('Y-m-d H:i:s')
        ];

        log_message('info', 'Index suggestion: ' . json_encode($suggestion));

        // Store suggestion for analysis
        $this->cache->save("index_suggestion:{$table}:" . time(), $suggestion, 3600);
    }

    /**
     * Suggest query optimization
     */
    private function suggestOptimization(string $sql, string $suggestion): void
    {
        $data = [
            'type' => 'query_optimization',
            'sql' => substr($sql, 0, 200) . '...',
            'suggestion' => $suggestion,
            'timestamp' => date('Y-m-d H:i:s')
        ];

        log_message('info', 'Query optimization suggestion: ' . json_encode($data));
    }

    /**
     * Generate cache key for query
     */
    private function generateCacheKey(string $sql, array $bindings): string
    {
        return 'query:' . md5($sql . serialize($bindings));
    }

    /**
     * Create result from cached data
     */
    private function createResultFromCache(array $data): \CodeIgniter\Database\BaseResult
    {
        // This is a simplified implementation
        // In practice, you'd need to create a proper result object
        return new class($data) {
            private $data;

            public function __construct($data) {
                $this->data = $data;
            }

            public function getResultArray() {
                return $this->data;
            }
        };
    }

    /**
     * Log slow queries for analysis
     */
    private function logSlowQuery(string $sql, array $bindings, float $duration): void
    {
        $logData = [
            'sql' => $sql,
            'bindings' => $bindings,
            'duration' => $duration,
            'memory' => memory_get_usage(true),
            'timestamp' => date('Y-m-d H:i:s')
        ];

        log_message('warning', 'Slow query detected: ' . json_encode($logData));

        // Store in database for analysis
        try {
            $this->db->table('slow_query_log')->insert($logData);
        } catch (\Exception $e) {
            // Table might not exist in development
        }
    }

    /**
     * Get query optimization report
     */
    public function getOptimizationReport(): array
    {
        $cacheKeys = $this->cache->getCacheInfo();
        $suggestions = [];

        foreach ($cacheKeys as $key => $info) {
            if (strpos($key, 'index_suggestion:') === 0) {
                $suggestions[] = $this->cache->get($key);
            }
        }

        return [
            'index_suggestions' => $suggestions,
            'cache_hit_rate' => $this->calculateCacheHitRate(),
            'query_performance' => $this->getQueryPerformanceStats()
        ];
    }

    private function calculateCacheHitRate(): float
    {
        // Implementation would track hits/misses
        return 0.85; // Placeholder
    }

    private function getQueryPerformanceStats(): array
    {
        // Implementation would analyze query logs
        return [
            'average_query_time' => 0.025,
            'slow_queries_count' => 5,
            'total_queries' => 1250
        ];
    }
}
```

## Multi-Level Caching Strategy

Effective caching dramatically improves application performance by reducing database load and computation time.

### Advanced Caching Service

```php
<?php
// app/Services/CacheManager.php

namespace App\Services;

use CodeIgniter\Cache\CacheInterface;

class CacheManager
{
    private array $stores;
    private array $tags = [];
    private string $defaultStore = 'redis';

    public function __construct()
    {
        // Initialize cache stores
        $this->stores = [
            'memory' => new MemoryCache(),
            'redis' => \Config\Services::cache(),
            'file' => \Config\Services::cache('file')
        ];
    }

    /**
     * Multi-level cache retrieval
     */
    public function remember(string $key, \Closure $callback, int $ttl = 3600, array $tags = []): mixed
    {
        // Try memory cache first (fastest)
        if ($value = $this->stores['memory']->get($key)) {
            return $value;
        }

        // Try Redis cache (fast, persistent)
        if ($value = $this->stores['redis']->get($key)) {
            // Store in memory for next access
            $this->stores['memory']->save($key, $value, min($ttl, 300));
            return $value;
        }

        // Generate value using callback
        $value = $callback();

        // Store in all cache levels
        $this->stores['memory']->save($key, $value, min($ttl, 300));
        $this->stores['redis']->save($key, $value, $ttl);

        // Handle tags for cache invalidation
        if (!empty($tags)) {
            $this->tagCache($key, $tags);
        }

        return $value;
    }

    /**
     * Cache with automatic serialization
     */
    public function cacheComplex(string $key, mixed $data, int $ttl = 3600): bool
    {
        $serialized = [
            'data' => $data,
            'type' => gettype($data),
            'timestamp' => time(),
            'checksum' => md5(serialize($data))
        ];

        return $this->stores[$this->defaultStore]->save($key, $serialized, $ttl);
    }

    /**
     * Retrieve complex cached data with validation
     */
    public function getComplex(string $key): mixed
    {
        $cached = $this->stores[$this->defaultStore]->get($key);

        if (!$cached || !is_array($cached)) {
            return null;
        }

        // Validate data integrity
        if (!isset($cached['data'], $cached['checksum'])) {
            return null;
        }

        $currentChecksum = md5(serialize($cached['data']));
        if ($currentChecksum !== $cached['checksum']) {
            // Data corruption detected
            $this->delete($key);
            return null;
        }

        return $cached['data'];
    }

    /**
     * Cache with automatic refresh
     */
    public function cacheWithRefresh(string $key, \Closure $callback, int $ttl = 3600, int $refreshBuffer = 300): mixed
    {
        $cacheData = $this->stores[$this->defaultStore]->get($key);

        if ($cacheData && is_array($cacheData)) {
            $expiresAt = $cacheData['expires_at'] ?? 0;
            $shouldRefresh = time() > ($expiresAt - $refreshBuffer);

            if (!$shouldRefresh) {
                return $cacheData['value'];
            }

            // Refresh in background if possible
            if (function_exists('fastcgi_finish_request')) {
                $oldValue = $cacheData['value'];

                register_shutdown_function(function() use ($key, $callback, $ttl) {
                    try {
                        $newValue = $callback();
                        $this->cacheWithExpiry($key, $newValue, $ttl);
                    } catch (\Exception $e) {
                        log_message('error', 'Background cache refresh failed: ' . $e->getMessage());
                    }
                });

                return $oldValue;
            }
        }

        // Cache miss or synchronous refresh
        $value = $callback();
        $this->cacheWithExpiry($key, $value, $ttl);

        return $value;
    }

    /**
     * Cache with explicit expiry tracking
     */
    private function cacheWithExpiry(string $key, mixed $value, int $ttl): bool
    {
        $data = [
            'value' => $value,
            'expires_at' => time() + $ttl,
            'created_at' => time()
        ];

        return $this->stores[$this->defaultStore]->save($key, $data, $ttl);
    }

    /**
     * Tag-based cache invalidation
     */
    public function tagCache(string $key, array $tags): void
    {
        foreach ($tags as $tag) {
            $tagKey = "tag:{$tag}";
            $taggedKeys = $this->stores[$this->defaultStore]->get($tagKey, []);
            $taggedKeys[] = $key;
            $this->stores[$this->defaultStore]->save($tagKey, array_unique($taggedKeys), 86400);
        }
    }

    /**
     * Invalidate cache by tags
     */
    public function invalidateByTag(string $tag): int
    {
        $tagKey = "tag:{$tag}";
        $taggedKeys = $this->stores[$this->defaultStore]->get($tagKey, []);

        $deleted = 0;
        foreach ($taggedKeys as $key) {
            if ($this->delete($key)) {
                $deleted++;
            }
        }

        // Clear the tag itself
        $this->stores[$this->defaultStore]->delete($tagKey);

        return $deleted;
    }

    /**
     * Delete from all cache stores
     */
    public function delete(string $key): bool
    {
        $success = true;
        foreach ($this->stores as $store) {
            $success = $store->delete($key) && $success;
        }
        return $success;
    }

    /**
     * Cache warming for critical data
     */
    public function warmCache(array $warmupConfig): void
    {
        foreach ($warmupConfig as $config) {
            try {
                $key = $config['key'];
                $callback = $config['callback'];
                $ttl = $config['ttl'] ?? 3600;

                // Check if cache needs warming
                if (!$this->stores[$this->defaultStore]->get($key)) {
                    $value = $callback();
                    $this->stores[$this->defaultStore]->save($key, $value, $ttl);

                    log_message('info', "Cache warmed for key: {$key}");
                }

            } catch (\Exception $e) {
                log_message('error', "Cache warming failed for {$config['key']}: " . $e->getMessage());
            }
        }
    }

    /**
     * Get cache statistics
     */
    public function getStats(): array
    {
        $stats = [];

        foreach ($this->stores as $name => $store) {
            try {
                if (method_exists($store, 'getCacheInfo')) {
                    $stats[$name] = $store->getCacheInfo();
                } else {
                    $stats[$name] = ['status' => 'available'];
                }
            } catch (\Exception $e) {
                $stats[$name] = ['status' => 'error', 'message' => $e->getMessage()];
            }
        }

        return $stats;
    }

    /**
     * Preload critical cache data
     */
    public function preloadCriticalData(): void
    {
        $criticalCacheConfig = [
            [
                'key' => 'app:settings',
                'callback' => fn() => $this->loadAppSettings(),
                'ttl' => 3600
            ],
            [
                'key' => 'user:permissions',
                'callback' => fn() => $this->loadUserPermissions(),
                'ttl' => 1800
            ],
            [
                'key' => 'system:status',
                'callback' => fn() => $this->getSystemStatus(),
                'ttl' => 300
            ]
        ];

        $this->warmCache($criticalCacheConfig);
    }

    private function loadAppSettings(): array
    {
        $db = \Config\Database::connect();
        return $db->table('settings')->get()->getResultArray();
    }

    private function loadUserPermissions(): array
    {
        $db = \Config\Database::connect();
        return $db->table('user_permissions')
                 ->join('users', 'users.id = user_permissions.user_id')
                 ->get()->getResultArray();
    }

    private function getSystemStatus(): array
    {
        return [
            'database' => $this->checkDatabaseHealth(),
            'cache' => $this->checkCacheHealth(),
            'disk_space' => disk_free_space('.'),
            'memory_usage' => memory_get_usage(true)
        ];
    }

    private function checkDatabaseHealth(): bool
    {
        try {
            $db = \Config\Database::connect();
            $db->query('SELECT 1');
            return true;
        } catch (\Exception $e) {
            return false;
        }
    }

    private function checkCacheHealth(): array
    {
        $health = [];
        foreach ($this->stores as $name => $store) {
            try {
                $testKey = "health_check_" . time();
                $store->save($testKey, 'test', 60);
                $health[$name] = $store->get($testKey) === 'test';
                $store->delete($testKey);
            } catch (\Exception $e) {
                $health[$name] = false;
            }
        }
        return $health;
    }
}

/**
 * Simple in-memory cache for ultra-fast access
 */
class MemoryCache
{
    private array $cache = [];
    private array $expiry = [];

    public function get(string $key): mixed
    {
        if (!isset($this->cache[$key])) {
            return null;
        }

        if (isset($this->expiry[$key]) && time() > $this->expiry[$key]) {
            unset($this->cache[$key], $this->expiry[$key]);
            return null;
        }

        return $this->cache[$key];
    }

    public function save(string $key, mixed $value, int $ttl): bool
    {
        $this->cache[$key] = $value;
        if ($ttl > 0) {
            $this->expiry[$key] = time() + $ttl;
        }
        return true;
    }

    public function delete(string $key): bool
    {
        unset($this->cache[$key], $this->expiry[$key]);
        return true;
    }

    public function clear(): bool
    {
        $this->cache = [];
        $this->expiry = [];
        return true;
    }
}
```

## View and Template Optimization

Optimizing template rendering and view layer improves perceived performance significantly.

### Template Optimization Service

```php
<?php
// app/Services/ViewOptimizer.php

namespace App\Services;

class ViewOptimizer
{
    private $cache;
    private array $compiledTemplates = [];
    private array $assetManifest = [];

    public function __construct()
    {
        $this->cache = \Config\Services::cache();
        $this->loadAssetManifest();
    }

    /**
     * Render optimized view with caching
     */
    public function renderOptimized(string $view, array $data = [], array $options = []): string
    {
        $cacheKey = $this->generateViewCacheKey($view, $data, $options);

        // Check for cached version
        if ($options['cache'] ?? false) {
            $cached = $this->cache->get($cacheKey);
            if ($cached) {
                return $cached;
            }
        }

        // Optimize data before rendering
        $optimizedData = $this->optimizeViewData($data);

        // Add performance helpers
        $optimizedData['_view_optimizer'] = $this;
        $optimizedData['_asset_version'] = $this->getAssetVersion();

        // Render view
        $content = view($view, $optimizedData, $options);

        // Post-process content
        $content = $this->postProcessContent($content, $options);

        // Cache if enabled
        if ($options['cache'] ?? false) {
            $ttl = $options['cache_ttl'] ?? 3600;
            $this->cache->save($cacheKey, $content, $ttl);
        }

        return $content;
    }

    /**
     * Optimize view data for performance
     */
    private function optimizeViewData(array $data): array
    {
        foreach ($data as $key => $value) {
            // Lazy load large datasets
            if (is_array($value) && count($value) > 100) {
                $data[$key] = $this->createLazyCollection($value);
            }

            // Convert heavy objects to arrays
            if (is_object($value) && !$value instanceof \Closure) {
                if (method_exists($value, 'toArray')) {
                    $data[$key] = $value->toArray();
                }
            }
        }

        return $data;
    }

    /**
     * Create lazy collection for large datasets
     */
    private function createLazyCollection(array $data): \Generator
    {
        foreach ($data as $item) {
            yield $item;
        }
    }

    /**
     * Post-process rendered content
     */
    private function postProcessContent(string $content, array $options): string
    {
        // Minify HTML in production
        if (ENVIRONMENT === 'production' && ($options['minify'] ?? true)) {
            $content = $this->minifyHTML($content);
        }

        // Optimize images
        if ($options['optimize_images'] ?? true) {
            $content = $this->optimizeImages($content);
        }

        // Add cache headers
        if ($options['add_cache_headers'] ?? false) {
            $content = $this->addCacheHeaders($content);
        }

        return $content;
    }

    /**
     * Minify HTML content
     */
    private function minifyHTML(string $html): string
    {
        // Remove comments (except IE conditionals)
        $html = preg_replace('/<!--(?!\s*(?:\[if [^\]]+]|<!|>))(?:(?!-->).)*-->/s', '', $html);

        // Remove extra whitespace
        $html = preg_replace('/\s+/', ' ', $html);

        // Remove whitespace around block elements
        $html = preg_replace('/\s*(<\/?(div|p|h[1-6]|article|section|header|footer|nav)[^>]*>)\s*/', '$1', $html);

        return trim($html);
    }

    /**
     * Optimize image tags with lazy loading and WebP
     */
    private function optimizeImages(string $content): string
    {
        return preg_replace_callback(
            '/<img([^>]+)>/i',
            function($matches) {
                $img = $matches[1];

                // Add lazy loading
                if (strpos($img, 'loading=') === false) {
                    $img .= ' loading="lazy"';
                }

                // Add WebP support
                if (preg_match('/src="([^"]+)"/', $img, $srcMatches)) {
                    $src = $srcMatches[1];
                    $webpSrc = $this->getWebPVersion($src);

                    if ($webpSrc) {
                        // Create picture element with WebP fallback
                        return '<picture>' .
                               '<source srcset="' . $webpSrc . '" type="image/webp">' .
                               '<img' . $img . '>' .
                               '</picture>';
                    }
                }

                return '<img' . $img . '>';
            },
            $content
        );
    }

    /**
     * Get WebP version of image
     */
    private function getWebPVersion(string $src): ?string
    {
        if (strpos($src, 'http') === 0) {
            return null; // External image
        }

        $imagePath = FCPATH . ltrim($src, '/');
        $webpPath = preg_replace('/\.(jpg|jpeg|png)$/i', '.webp', $imagePath);

        if (file_exists($webpPath)) {
            return preg_replace('/\.(jpg|jpeg|png)$/i', '.webp', $src);
        }

        return null;
    }

    /**
     * Add cache control headers to content
     */
    private function addCacheHeaders(string $content): string
    {
        $response = \Config\Services::response();

        // Set cache headers for static assets
        $response->setHeader('Cache-Control', 'public, max-age=31536000'); // 1 year
        $response->setHeader('Expires', gmdate('D, d M Y H:i:s', time() + 31536000) . ' GMT');

        return $content;
    }

    /**
     * Generate view cache key
     */
    private function generateViewCacheKey(string $view, array $data, array $options): string
    {
        $keyData = [
            'view' => $view,
            'data_hash' => md5(serialize($data)),
            'options_hash' => md5(serialize($options)),
            'user_id' => auth()->id() ?? 'guest'
        ];

        return 'view:' . md5(serialize($keyData));
    }

    /**
     * Load asset manifest for versioning
     */
    private function loadAssetManifest(): void
    {
        $manifestPath = FCPATH . 'assets/manifest.json';

        if (file_exists($manifestPath)) {
            $this->assetManifest = json_decode(file_get_contents($manifestPath), true) ?: [];
        }
    }

    /**
     * Get versioned asset URL
     */
    public function asset(string $path): string
    {
        // Check manifest for versioned file
        if (isset($this->assetManifest[$path])) {
            return base_url($this->assetManifest[$path]);
        }

        // Fallback to file modification time
        $fullPath = FCPATH . ltrim($path, '/');
        if (file_exists($fullPath)) {
            $version = filemtime($fullPath);
            return base_url($path . '?v=' . $version);
        }

        return base_url($path);
    }

    /**
     * Get current asset version
     */
    private function getAssetVersion(): string
    {
        return $this->assetManifest['version'] ?? '1.0.0';
    }

    /**
     * Inline critical CSS
     */
    public function inlineCriticalCSS(string $cssPath): string
    {
        $fullPath = FCPATH . ltrim($cssPath, '/');

        if (file_exists($fullPath)) {
            $css = file_get_contents($fullPath);
            return '<style>' . $this->minifyCSS($css) . '</style>';
        }

        return '';
    }

    /**
     * Minify CSS content
     */
    private function minifyCSS(string $css): string
    {
        // Remove comments
        $css = preg_replace('!/\*[^*]*\*+([^/][^*]*\*+)*/!', '', $css);

        // Remove extra whitespace
        $css = preg_replace('/\s+/', ' ', $css);

        // Remove whitespace around special characters
        $css = preg_replace('/\s*([{}:;,>+~])\s*/', '$1', $css);

        return trim($css);
    }

    /**
     * Generate performance-optimized meta tags
     */
    public function performanceMeta(): string
    {
        $meta = [];

        // DNS prefetch for external domains
        $meta[] = '<link rel="dns-prefetch" href="//fonts.googleapis.com">';
        $meta[] = '<link rel="dns-prefetch" href="//cdnjs.cloudflare.com">';

        // Preconnect to critical origins
        $meta[] = '<link rel="preconnect" href="//fonts.gstatic.com" crossorigin>';

        // Preload critical resources
        $meta[] = '<link rel="preload" href="' . $this->asset('css/critical.css') . '" as="style">';
        $meta[] = '<link rel="preload" href="' . $this->asset('js/critical.js') . '" as="script">';

        return implode("\n", $meta);
    }
}
```

## Application-Level Optimizations

Optimizing the application architecture and request handling improves overall performance.

### Request Optimization Middleware

```php
<?php
// app/Filters/PerformanceFilter.php

namespace App\Filters;

use CodeIgniter\Filters\FilterInterface;
use CodeIgniter\HTTP\RequestInterface;
use CodeIgniter\HTTP\ResponseInterface;
use App\Services\PerformanceProfiler;
use App\Services\CacheManager;

class PerformanceFilter implements FilterInterface
{
    private $profiler;
    private $cache;

    public function __construct()
    {
        $this->profiler = new PerformanceProfiler();
        $this->cache = new CacheManager();
    }

    public function before(RequestInterface $request, $arguments = null)
    {
        // Start request profiling
        $this->profiler->startTimer('total_request');
        $this->profiler->snapshot('request_start');

        // Check for cached response
        if ($this->shouldUsePageCache($request)) {
            $cacheKey = $this->generatePageCacheKey($request);
            $cached = $this->cache->getComplex($cacheKey);

            if ($cached) {
                return service('response')
                    ->setBody($cached['content'])
                    ->setHeader('X-Cache', 'HIT')
                    ->setHeader('Content-Type', $cached['content_type'] ?? 'text/html');
            }
        }

        // Preload critical data
        $this->preloadCriticalData();
    }

    public function after(RequestInterface $request, ResponseInterface $response, $arguments = null)
    {
        // Stop profiling
        $this->profiler->stopTimer('total_request');
        $this->profiler->snapshot('request_end');

        // Optimize response
        $response = $this->optimizeResponse($response, $request);

        // Cache page if eligible
        if ($this->shouldCacheResponse($request, $response)) {
            $this->cachePageResponse($request, $response);
        }

        // Add performance headers
        $response = $this->addPerformanceHeaders($response);

        // Output debug info in development
        if (ENVIRONMENT !== 'production') {
            $this->profiler->debugOutput();
        }

        return $response;
    }

    /**
     * Check if request should use page cache
     */
    private function shouldUsePageCache(RequestInterface $request): bool
    {
        // Only cache GET requests
        if ($request->getMethod() !== 'GET') {
            return false;
        }

        // Don't cache authenticated user pages
        if (auth()->check()) {
            return false;
        }

        // Check for cache-busting parameters
        if ($request->getGet('nocache') || $request->getGet('refresh')) {
            return false;
        }

        return true;
    }

    /**
     * Generate cache key for page
     */
    private function generatePageCacheKey(RequestInterface $request): string
    {
        $uri = $request->getUri();
        $path = $uri->getPath();
        $query = $uri->getQuery();

        return 'page:' . md5($path . $query);
    }

    /**
     * Preload critical application data
     */
    private function preloadCriticalData(): void
    {
        // Preload in background to avoid blocking request
        register_shutdown_function(function() {
            $this->cache->preloadCriticalData();
        });
    }

    /**
     * Optimize response content and headers
     */
    private function optimizeResponse(ResponseInterface $response, RequestInterface $request): ResponseInterface
    {
        $body = $response->getBody();

        // Compress content if supported
        if ($this->supportsCompression($request)) {
            $compressed = gzencode($body, 6);
            if ($compressed && strlen($compressed) < strlen($body)) {
                $response->setBody($compressed);
                $response->setHeader('Content-Encoding', 'gzip');
                $response->setHeader('Vary', 'Accept-Encoding');
            }
        }

        // Set content length
        $response->setHeader('Content-Length', strlen($response->getBody()));

        return $response;
    }

    /**
     * Check if client supports compression
     */
    private function supportsCompression(RequestInterface $request): bool
    {
        $acceptEncoding = $request->getHeaderLine('Accept-Encoding');
        return strpos($acceptEncoding, 'gzip') !== false;
    }

    /**
     * Check if response should be cached
     */
    private function shouldCacheResponse(RequestInterface $request, ResponseInterface $response): bool
    {
        // Only cache successful responses
        if ($response->getStatusCode() !== 200) {
            return false;
        }

        // Only cache HTML content
        $contentType = $response->getHeaderLine('Content-Type');
        if (strpos($contentType, 'text/html') === false) {
            return false;
        }

        // Check cache control headers
        $cacheControl = $response->getHeaderLine('Cache-Control');
        if (strpos($cacheControl, 'no-cache') !== false || strpos($cacheControl, 'private') !== false) {
            return false;
        }

        return $this->shouldUsePageCache($request);
    }

    /**
     * Cache page response
     */
    private function cachePageResponse(RequestInterface $request, ResponseInterface $response): void
    {
        $cacheKey = $this->generatePageCacheKey($request);

        $cacheData = [
            'content' => $response->getBody(),
            'content_type' => $response->getHeaderLine('Content-Type'),
            'status_code' => $response->getStatusCode(),
            'headers' => $response->getHeaders()
        ];

        $this->cache->cacheComplex($cacheKey, $cacheData, 3600); // 1 hour
    }

    /**
     * Add performance-related headers
     */
    private function addPerformanceHeaders(ResponseInterface $response): ResponseInterface
    {
        $report = $this->profiler->getReport();

        if ($report['enabled']) {
            $response->setHeader('X-Response-Time', round($report['total_duration'], 3) . 's');
            $response->setHeader('X-Memory-Peak', $this->formatBytes($report['peak_memory']));
            $response->setHeader('X-Query-Count', $report['queries']['total_queries']);
        }

        // Security headers for performance
        $response->setHeader('X-Content-Type-Options', 'nosniff');
        $response->setHeader('X-Frame-Options', 'DENY');

        return $response;
    }

    private function formatBytes(int $bytes): string
    {
        $units = ['B', 'KB', 'MB', 'GB'];
        $pow = floor(log($bytes) / log(1024));
        return round($bytes / (1024 ** $pow), 2) . $units[$pow];
    }
}
```

## Asset Optimization and CDN

Optimizing static assets and using CDNs significantly improves page load times.

### Asset Optimization Service

```php
<?php
// app/Services/AssetOptimizer.php

namespace App\Services;

class AssetOptimizer
{
    private string $assetPath;
    private string $buildPath;
    private array $manifest = [];

    public function __construct()
    {
        $this->assetPath = FCPATH . 'assets/';
        $this->buildPath = FCPATH . 'build/';
        $this->loadManifest();
    }

    /**
     * Build optimized assets
     */
    public function buildAssets(): array
    {
        $results = [
            'css' => $this->optimizeCSS(),
            'js' => $this->optimizeJavaScript(),
            'images' => $this->optimizeImages(),
            'fonts' => $this->optimizeFonts()
        ];

        $this->generateManifest($results);
        return $results;
    }

    /**
     * Optimize CSS files
     */
    private function optimizeCSS(): array
    {
        $cssFiles = glob($this->assetPath . 'css/*.css');
        $optimized = [];

        foreach ($cssFiles as $file) {
            $content = file_get_contents($file);

            // Minify CSS
            $minified = $this->minifyCSS($content);

            // Add autoprefixes
            $prefixed = $this->addAutoprefixes($minified);

            // Generate hash for cache busting
            $hash = substr(md5($prefixed), 0, 8);
            $filename = pathinfo($file, PATHINFO_FILENAME);
            $outputFile = "{$filename}.{$hash}.css";

            // Save optimized file
            file_put_contents($this->buildPath . 'css/' . $outputFile, $prefixed);

            $optimized[$filename] = [
                'original' => basename($file),
                'optimized' => $outputFile,
                'size_reduction' => strlen($content) - strlen($prefixed)
            ];
        }

        return $optimized;
    }

    /**
     * Optimize JavaScript files
     */
    private function optimizeJavaScript(): array
    {
        $jsFiles = glob($this->assetPath . 'js/*.js');
        $optimized = [];

        foreach ($jsFiles as $file) {
            $content = file_get_contents($file);

            // Minify JavaScript
            $minified = $this->minifyJavaScript($content);

            // Generate hash for cache busting
            $hash = substr(md5($minified), 0, 8);
            $filename = pathinfo($file, PATHINFO_FILENAME);
            $outputFile = "{$filename}.{$hash}.js";

            // Save optimized file
            file_put_contents($this->buildPath . 'js/' . $outputFile, $minified);

            $optimized[$filename] = [
                'original' => basename($file),
                'optimized' => $outputFile,
                'size_reduction' => strlen($content) - strlen($minified)
            ];
        }

        return $optimized;
    }

    /**
     * Optimize images
     */
    private function optimizeImages(): array
    {
        $imageExtensions = ['jpg', 'jpeg', 'png', 'gif', 'webp'];
        $optimized = [];

        foreach ($imageExtensions as $ext) {
            $images = glob($this->assetPath . "images/*.{$ext}");

            foreach ($images as $image) {
                $result = $this->processImage($image);
                if ($result) {
                    $optimized[basename($image)] = $result;
                }
            }
        }

        return $optimized;
    }

    /**
     * Process individual image
     */
    private function processImage(string $imagePath): ?array
    {
        $info = getimagesize($imagePath);
        if (!$info) return null;

        $filename = pathinfo($imagePath, PATHINFO_FILENAME);
        $extension = pathinfo($imagePath, PATHINFO_EXTENSION);

        $results = [];

        // Create WebP version
        $webpPath = $this->buildPath . "images/{$filename}.webp";
        if ($this->convertToWebP($imagePath, $webpPath)) {
            $results['webp'] = "{$filename}.webp";
        }

        // Optimize original format
        $optimizedPath = $this->buildPath . "images/{$filename}.{$extension}";
        if ($this->optimizeImageFile($imagePath, $optimizedPath)) {
            $results['optimized'] = "{$filename}.{$extension}";
        }

        // Generate different sizes for responsive images
        $sizes = [480, 768, 1024, 1200];
        foreach ($sizes as $width) {
            if ($info[0] > $width) {
                $resizedPath = $this->buildPath . "images/{$filename}-{$width}w.{$extension}";
                if ($this->resizeImage($imagePath, $resizedPath, $width)) {
                    $results["responsive_{$width}"] = "{$filename}-{$width}w.{$extension}";
                }
            }
        }

        return $results;
    }

    /**
     * Convert image to WebP format
     */
    private function convertToWebP(string $source, string $destination): bool
    {
        $info = getimagesize($source);
        if (!$info) return false;

        $image = null;

        switch ($info['mime']) {
            case 'image/jpeg':
                $image = imagecreatefromjpeg($source);
                break;
            case 'image/png':
                $image = imagecreatefrompng($source);
                break;
            case 'image/gif':
                $image = imagecreatefromgif($source);
                break;
            default:
                return false;
        }

        if (!$image) return false;

        $result = imagewebp($image, $destination, 85); // 85% quality
        imagedestroy($image);

        return $result;
    }

    /**
     * Optimize image file
     */
    private function optimizeImageFile(string $source, string $destination): bool
    {
        $info = getimagesize($source);
        if (!$info) return false;

        $image = null;

        switch ($info['mime']) {
            case 'image/jpeg':
                $image = imagecreatefromjpeg($source);
                $result = imagejpeg($image, $destination, 85);
                break;
            case 'image/png':
                $image = imagecreatefrompng($source);
                imagealphablending($image, false);
                imagesavealpha($image, true);
                $result = imagepng($image, $destination, 6);
                break;
            case 'image/gif':
                $image = imagecreatefromgif($source);
                $result = imagegif($image, $destination);
                break;
            default:
                return copy($source, $destination);
        }

        if ($image) {
            imagedestroy($image);
        }

        return $result ?? false;
    }

    /**
     * Resize image to specific width
     */
    private function resizeImage(string $source, string $destination, int $maxWidth): bool
    {
        $info = getimagesize($source);
        if (!$info || $info[0] <= $maxWidth) return false;

        $ratio = $maxWidth / $info[0];
        $newHeight = (int)($info[1] * $ratio);

        $sourceImage = null;

        switch ($info['mime']) {
            case 'image/jpeg':
                $sourceImage = imagecreatefromjpeg($source);
                break;
            case 'image/png':
                $sourceImage = imagecreatefrompng($source);
                break;
            case 'image/gif':
                $sourceImage = imagecreatefromgif($source);
                break;
            default:
                return false;
        }

        if (!$sourceImage) return false;

        $resizedImage = imagecreatetruecolor($maxWidth, $newHeight);

        // Preserve transparency for PNG
        if ($info['mime'] === 'image/png') {
            imagealphablending($resizedImage, false);
            imagesavealpha($resizedImage, true);
            $transparent = imagecolorallocatealpha($resizedImage, 255, 255, 255, 127);
            imagefilledrectangle($resizedImage, 0, 0, $maxWidth, $newHeight, $transparent);
        }

        imagecopyresampled(
            $resizedImage, $sourceImage,
            0, 0, 0, 0,
            $maxWidth, $newHeight,
            $info[0], $info[1]
        );

        $result = false;
        switch ($info['mime']) {
            case 'image/jpeg':
                $result = imagejpeg($resizedImage, $destination, 85);
                break;
            case 'image/png':
                $result = imagepng($resizedImage, $destination, 6);
                break;
            case 'image/gif':
                $result = imagegif($resizedImage, $destination);
                break;
        }

        imagedestroy($sourceImage);
        imagedestroy($resizedImage);

        return $result;
    }

    /**
     * Optimize fonts
     */
    private function optimizeFonts(): array
    {
        $fontFiles = glob($this->assetPath . 'fonts/*');
        $optimized = [];

        foreach ($fontFiles as $font) {
            $filename = basename($font);
            $destination = $this->buildPath . 'fonts/' . $filename;

            if (copy($font, $destination)) {
                $optimized[$filename] = [
                    'original' => $filename,
                    'optimized' => $filename,
                    'preload' => $this->shouldPreloadFont($filename)
                ];
            }
        }

        return $optimized;
    }

    /**
     * Check if font should be preloaded
     */
    private function shouldPreloadFont(string $filename): bool
    {
        // Preload critical fonts (usually regular weight of primary font)
        $criticalFonts = ['roboto-regular', 'opensans-regular', 'lato-regular'];

        foreach ($criticalFonts as $critical) {
            if (strpos(strtolower($filename), $critical) !== false) {
                return true;
            }
        }

        return false;
    }

    /**
     * Minify CSS content
     */
    private function minifyCSS(string $css): string
    {
        // Remove comments
        $css = preg_replace('!/\*[^*]*\*+([^/][^*]*\*+)*/!', '', $css);

        // Remove extra whitespace
        $css = preg_replace('/\s+/', ' ', $css);

        // Remove whitespace around special characters
        $css = preg_replace('/\s*([{}:;,>+~])\s*/', '$1', $css);

        // Remove trailing semicolons
        $css = preg_replace('/;}/', '}', $css);

        return trim($css);
    }

    /**
     * Add CSS autoprefixes
     */
    private function addAutoprefixes(string $css): string
    {
        $prefixes = [
            'transform' => ['-webkit-transform', '-moz-transform', '-ms-transform'],
            'transition' => ['-webkit-transition', '-moz-transition'],
            'border-radius' => ['-webkit-border-radius', '-moz-border-radius'],
            'box-shadow' => ['-webkit-box-shadow', '-moz-box-shadow'],
            'flex' => ['-webkit-flex', '-ms-flex'],
            'user-select' => ['-webkit-user-select', '-moz-user-select', '-ms-user-select']
        ];

        foreach ($prefixes as $property => $vendorPrefixes) {
            $pattern = "/({$property}\s*:\s*[^;}]+)/i";
            $css = preg_replace_callback($pattern, function($matches) use ($vendorPrefixes) {
                $declaration = $matches[1];
                $prefixed = '';

                foreach ($vendorPrefixes as $prefix) {
                    $prefixed .= str_replace($matches[0], $prefix . substr($declaration, strlen(explode(':', $declaration)[0])), $declaration) . ';';
                }

                return $prefixed . $declaration;
            }, $css);
        }

        return $css;
    }

    /**
     * Minify JavaScript content
     */
    private function minifyJavaScript(string $js): string
    {
        // Remove single-line comments
        $js = preg_replace('/\/\/.*$/m', '', $js);

        // Remove multi-line comments
        $js = preg_replace('/\/\*[\s\S]*?\*\//', '', $js);

        // Remove extra whitespace
        $js = preg_replace('/\s+/', ' ', $js);

        // Remove whitespace around operators
        $js = preg_replace('/\s*([=+\-*\/%;,{}()[\]<>!&|?:])\s*/', '$1', $js);

        // Remove trailing semicolons before }
        $js = preg_replace('/;}/', '}', $js);

        return trim($js);
    }

    /**
     * Generate asset manifest
     */
    private function generateManifest(array $results): void
    {
        $manifest = [
            'version' => time(),
            'build_date' => date('Y-m-d H:i:s'),
            'assets' => []
        ];

        foreach ($results as $type => $assets) {
            $manifest['assets'][$type] = $assets;
        }

        file_put_contents(
            $this->buildPath . 'manifest.json',
            json_encode($manifest, JSON_PRETTY_PRINT)
        );

        $this->manifest = $manifest;
    }

    /**
     * Load existing manifest
     */
    private function loadManifest(): void
    {
        $manifestPath = $this->buildPath . 'manifest.json';

        if (file_exists($manifestPath)) {
            $this->manifest = json_decode(file_get_contents($manifestPath), true) ?: [];
        }
    }

    /**
     * Get optimized asset URL
     */
    public function getAssetUrl(string $type, string $name): string
    {
        if (isset($this->manifest['assets'][$type][$name]['optimized'])) {
            return base_url("build/{$type}/" . $this->manifest['assets'][$type][$name]['optimized']);
        }

        // Fallback to original
        return base_url("assets/{$type}/{$name}");
    }

    /**
     * Generate responsive image srcset
     */
    public function getResponsiveImageSrcset(string $imageName): string
    {
        $filename = pathinfo($imageName, PATHINFO_FILENAME);
        $extension = pathinfo($imageName, PATHINFO_EXTENSION);

        $srcset = [];
        $sizes = [480, 768, 1024, 1200];

        foreach ($sizes as $width) {
            $key = "responsive_{$width}";
            if (isset($this->manifest['assets']['images'][$imageName][$key])) {
                $url = base_url('build/images/' . $this->manifest['assets']['images'][$imageName][$key]);
                $srcset[] = "{$url} {$width}w";
            }
        }

        return implode(', ', $srcset);
    }
}
```

## Summary

Performance optimization requires a systematic approach across multiple layers of your application. The comprehensive optimizations we've implemented include:

1. **Performance Profiling**: Detailed measurement and analysis of bottlenecks
2. **Database Optimization**: Query optimization, indexing, and batch operations
3. **Multi-Level Caching**: Memory, Redis, and file-based caching strategies
4. **View Optimization**: Template caching, HTML minification, and asset optimization
5. **Request Optimization**: Response compression, page caching, and preloading
6. **Asset Optimization**: CSS/JS minification, image optimization, and CDN preparation

These optimizations work together to create a fast, scalable application that can handle high traffic loads while maintaining excellent user experience.

## Key Takeaways

- Performance optimization is an ongoing process requiring continuous monitoring
- Database queries are often the biggest bottleneck in web applications
- Multi-level caching strategies provide significant performance improvements
- Asset optimization reduces bandwidth and improves page load times
- Proper profiling helps identify the most impactful optimizations
- Automated optimization processes ensure consistent performance gains

In the next chapter, we'll explore scaling strategies that allow your optimized application to handle even greater loads through horizontal and vertical scaling techniques.

## Exercises

1. Implement database query result caching for your most expensive queries
2. Set up automated asset optimization in your build process
3. Create performance budgets and monitoring alerts
4. Implement lazy loading for images and heavy content
5. Optimize your application's critical rendering path
6. Set up performance monitoring and real user metrics
7. Create automated performance testing in your CI/CD pipeline
8. Implement progressive web app features for better perceived performance