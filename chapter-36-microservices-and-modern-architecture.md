# Chapter 36: Microservices and Modern Architecture

Microservices architecture represents a paradigm shift from monolithic applications to a collection of small, independently deployable services. As your GetItDone application grows in complexity and team size, transitioning to microservices can provide better scalability, maintainability, and team autonomy.

This chapter explores the principles of microservices architecture, service decomposition strategies, inter-service communication patterns, and the infrastructure needed to support a distributed system effectively.

## Understanding Microservices Architecture

Microservices architecture breaks down a monolithic application into smaller, focused services that communicate over well-defined APIs.

### Service Discovery and Registry

```php
<?php
// app/Services/ServiceDiscovery.php

namespace App\Services;

class ServiceDiscovery
{
    private $registry;
    private $cache;
    private array $services = [];
    private string $currentServiceId;

    public function __construct()
    {
        $this->registry = \Config\Database::connect('service_registry');
        $this->cache = \Config\Services::cache();
        $this->currentServiceId = $this->generateServiceId();
    }

    /**
     * Register a service instance
     */
    public function registerService(array $serviceConfig): string
    {
        $serviceId = $this->generateServiceId();

        $registration = [
            'service_id' => $serviceId,
            'service_name' => $serviceConfig['name'],
            'version' => $serviceConfig['version'],
            'host' => $serviceConfig['host'],
            'port' => $serviceConfig['port'],
            'protocol' => $serviceConfig['protocol'] ?? 'http',
            'health_check_url' => $serviceConfig['health_check_url'],
            'metadata' => json_encode($serviceConfig['metadata'] ?? []),
            'status' => 'healthy',
            'registered_at' => date('Y-m-d H:i:s'),
            'last_heartbeat' => date('Y-m-d H:i:s')
        ];

        try {
            $this->registry->table('service_instances')->insert($registration);

            // Cache service for quick access
            $this->cacheService($registration);

            // Schedule health checks
            $this->scheduleHealthChecks($serviceId);

            log_message('info', "Service {$serviceConfig['name']} registered with ID: {$serviceId}");

            return $serviceId;

        } catch (\Exception $e) {
            log_message('error', 'Service registration failed: ' . $e->getMessage());
            throw $e;
        }
    }

    /**
     * Discover available instances of a service
     */
    public function discoverService(string $serviceName, array $criteria = []): array
    {
        $cacheKey = "service_discovery:{$serviceName}:" . md5(serialize($criteria));

        // Try cache first
        $cached = $this->cache->get($cacheKey);
        if ($cached) {
            return $cached;
        }

        $builder = $this->registry->table('service_instances')
            ->where('service_name', $serviceName)
            ->where('status', 'healthy');

        // Apply discovery criteria
        if (isset($criteria['version'])) {
            $builder->where('version', $criteria['version']);
        }

        if (isset($criteria['metadata'])) {
            foreach ($criteria['metadata'] as $key => $value) {
                $builder->where("JSON_EXTRACT(metadata, '$.{$key}')", $value);
            }
        }

        $instances = $builder->get()->getResultArray();

        // Enhance with load balancing information
        $enhancedInstances = array_map([$this, 'enhanceInstanceInfo'], $instances);

        // Cache results for 30 seconds
        $this->cache->save($cacheKey, $enhancedInstances, 30);

        return $enhancedInstances;
    }

    /**
     * Get specific service instance with load balancing
     */
    public function getServiceInstance(string $serviceName, string $strategy = 'round_robin'): ?array
    {
        $instances = $this->discoverService($serviceName);

        if (empty($instances)) {
            return null;
        }

        return match ($strategy) {
            'round_robin' => $this->roundRobinSelection($instances),
            'least_connections' => $this->leastConnectionsSelection($instances),
            'random' => $this->randomSelection($instances),
            'health_weighted' => $this->healthWeightedSelection($instances),
            default => $instances[0]
        };
    }

    /**
     * Health check for registered services
     */
    public function performHealthChecks(): array
    {
        $services = $this->registry->table('service_instances')
            ->where('status !=', 'deregistered')
            ->get()
            ->getResultArray();

        $results = [];

        foreach ($services as $service) {
            $healthResult = $this->checkServiceHealth($service);
            $results[$service['service_id']] = $healthResult;

            // Update service status
            $this->updateServiceHealth($service['service_id'], $healthResult);
        }

        return $results;
    }

    /**
     * Deregister a service instance
     */
    public function deregisterService(string $serviceId): bool
    {
        try {
            $this->registry->table('service_instances')
                ->where('service_id', $serviceId)
                ->update([
                    'status' => 'deregistered',
                    'deregistered_at' => date('Y-m-d H:i:s')
                ]);

            // Remove from cache
            $this->removeServiceFromCache($serviceId);

            log_message('info', "Service {$serviceId} deregistered");

            return true;

        } catch (\Exception $e) {
            log_message('error', "Service deregistration failed: " . $e->getMessage());
            return false;
        }
    }

    /**
     * Send heartbeat to maintain service registration
     */
    public function sendHeartbeat(string $serviceId, array $metrics = []): bool
    {
        try {
            $this->registry->table('service_instances')
                ->where('service_id', $serviceId)
                ->update([
                    'last_heartbeat' => date('Y-m-d H:i:s'),
                    'metrics' => json_encode($metrics)
                ]);

            return true;

        } catch (\Exception $e) {
            log_message('error', "Heartbeat failed for service {$serviceId}: " . $e->getMessage());
            return false;
        }
    }

    /**
     * Get service topology and dependencies
     */
    public function getServiceTopology(): array
    {
        $services = $this->registry->table('service_instances')
            ->where('status', 'healthy')
            ->get()
            ->getResultArray();

        $topology = [
            'services' => [],
            'dependencies' => [],
            'health_summary' => []
        ];

        foreach ($services as $service) {
            $serviceName = $service['service_name'];

            if (!isset($topology['services'][$serviceName])) {
                $topology['services'][$serviceName] = [];
            }

            $topology['services'][$serviceName][] = [
                'id' => $service['service_id'],
                'host' => $service['host'],
                'port' => $service['port'],
                'version' => $service['version'],
                'status' => $service['status']
            ];

            // Extract dependencies from metadata
            $metadata = json_decode($service['metadata'], true);
            if (isset($metadata['dependencies'])) {
                foreach ($metadata['dependencies'] as $dependency) {
                    $topology['dependencies'][] = [
                        'from' => $serviceName,
                        'to' => $dependency,
                        'type' => 'sync' // or 'async', 'event', etc.
                    ];
                }
            }
        }

        return $topology;
    }

    // Private methods for load balancing strategies

    private function roundRobinSelection(array $instances): array
    {
        static $counters = [];
        $serviceName = $instances[0]['service_name'];

        if (!isset($counters[$serviceName])) {
            $counters[$serviceName] = 0;
        }

        $index = $counters[$serviceName] % count($instances);
        $counters[$serviceName]++;

        return $instances[$index];
    }

    private function leastConnectionsSelection(array $instances): array
    {
        // Sort by current connections (lowest first)
        usort($instances, fn($a, $b) => ($a['current_connections'] ?? 0) <=> ($b['current_connections'] ?? 0));
        return $instances[0];
    }

    private function randomSelection(array $instances): array
    {
        return $instances[array_rand($instances)];
    }

    private function healthWeightedSelection(array $instances): array
    {
        // Weight selection based on health score
        $weights = [];
        foreach ($instances as $instance) {
            $weights[] = $instance['health_score'] ?? 100;
        }

        $totalWeight = array_sum($weights);
        $random = mt_rand(0, $totalWeight - 1);

        $currentWeight = 0;
        foreach ($instances as $index => $instance) {
            $currentWeight += $weights[$index];
            if ($random < $currentWeight) {
                return $instance;
            }
        }

        return $instances[0];
    }

    private function checkServiceHealth(array $service): array
    {
        $healthUrl = $service['health_check_url'];
        $startTime = microtime(true);

        try {
            $context = stream_context_create([
                'http' => [
                    'timeout' => 5,
                    'method' => 'GET'
                ]
            ]);

            $response = file_get_contents($healthUrl, false, $context);
            $responseTime = (microtime(true) - $startTime) * 1000;

            if ($response !== false) {
                $healthData = json_decode($response, true);

                return [
                    'status' => $healthData['status'] ?? 'healthy',
                    'response_time' => $responseTime,
                    'checks' => $healthData['checks'] ?? [],
                    'last_checked' => date('Y-m-d H:i:s')
                ];
            }

        } catch (\Exception $e) {
            // Health check failed
        }

        return [
            'status' => 'unhealthy',
            'response_time' => 5000,
            'error' => 'Health check failed',
            'last_checked' => date('Y-m-d H:i:s')
        ];
    }

    private function updateServiceHealth(string $serviceId, array $healthResult): void
    {
        $this->registry->table('service_instances')
            ->where('service_id', $serviceId)
            ->update([
                'status' => $healthResult['status'],
                'last_health_check' => $healthResult['last_checked'],
                'health_data' => json_encode($healthResult)
            ]);
    }

    private function enhanceInstanceInfo(array $instance): array
    {
        $instance['endpoint'] = "{$instance['protocol']}://{$instance['host']}:{$instance['port']}";
        $instance['current_connections'] = $this->getCurrentConnections($instance['service_id']);
        $instance['health_score'] = $this->calculateHealthScore($instance);

        return $instance;
    }

    private function getCurrentConnections(string $serviceId): int
    {
        // This would track active connections to the service
        return $this->cache->get("connections:{$serviceId}", 0);
    }

    private function calculateHealthScore(array $instance): int
    {
        $healthData = json_decode($instance['health_data'] ?? '{}', true);
        $responseTime = $healthData['response_time'] ?? 1000;

        // Calculate score based on response time and status
        $score = 100;

        if ($instance['status'] !== 'healthy') {
            $score -= 50;
        }

        if ($responseTime > 500) {
            $score -= 25;
        } elseif ($responseTime > 200) {
            $score -= 10;
        }

        return max(0, $score);
    }

    private function cacheService(array $service): void
    {
        $key = "service:{$service['service_name']}:{$service['service_id']}";
        $this->cache->save($key, $service, 300);
    }

    private function removeServiceFromCache(string $serviceId): void
    {
        // Remove from relevant cache keys
        $cacheKeys = $this->cache->getCacheInfo();
        foreach ($cacheKeys as $key => $info) {
            if (strpos($key, $serviceId) !== false) {
                $this->cache->delete($key);
            }
        }
    }

    private function generateServiceId(): string
    {
        return uniqid('svc_', true);
    }

    private function scheduleHealthChecks(string $serviceId): void
    {
        // In a real implementation, this would schedule periodic health checks
        // For now, we'll rely on manual health check calls
    }
}
```

## Inter-Service Communication

Effective communication between microservices is crucial for maintaining system reliability and performance.

### Service Communication Manager

```php
<?php
// app/Services/ServiceCommunication.php

namespace App\Services;

class ServiceCommunication
{
    private $serviceDiscovery;
    private $circuitBreaker;
    private $cache;
    private array $clients = [];

    public function __construct()
    {
        $this->serviceDiscovery = new ServiceDiscovery();
        $this->circuitBreaker = new CircuitBreaker();
        $this->cache = \Config\Services::cache();
    }

    /**
     * Make synchronous HTTP call to another service
     */
    public function callService(string $serviceName, string $method, string $path, array $data = [], array $options = []): array
    {
        $instance = $this->serviceDiscovery->getServiceInstance($serviceName);

        if (!$instance) {
            throw new ServiceUnavailableException("Service {$serviceName} not available");
        }

        $url = $instance['endpoint'] . $path;
        $timeout = $options['timeout'] ?? 30;
        $retries = $options['retries'] ?? 3;

        // Check circuit breaker
        if (!$this->circuitBreaker->canExecute($serviceName)) {
            throw new CircuitBreakerOpenException("Circuit breaker open for {$serviceName}");
        }

        return $this->makeHttpRequest($url, $method, $data, $timeout, $retries, $serviceName);
    }

    /**
     * Make asynchronous call using message queue
     */
    public function callServiceAsync(string $serviceName, string $action, array $data, array $options = []): string
    {
        $message = [
            'id' => uniqid('msg_', true),
            'service' => $serviceName,
            'action' => $action,
            'data' => $data,
            'created_at' => time(),
            'correlation_id' => $options['correlation_id'] ?? uniqid('corr_', true),
            'reply_to' => $options['reply_to'] ?? null,
            'timeout' => $options['timeout'] ?? 300
        ];

        // Publish to message queue
        $this->publishMessage($serviceName, $message);

        return $message['id'];
    }

    /**
     * Publish event to event bus
     */
    public function publishEvent(string $eventType, array $eventData, array $metadata = []): void
    {
        $event = [
            'id' => uniqid('evt_', true),
            'type' => $eventType,
            'data' => $eventData,
            'metadata' => array_merge($metadata, [
                'source_service' => env('SERVICE_NAME', 'unknown'),
                'published_at' => date('c'),
                'version' => '1.0'
            ])
        ];

        // Publish to all subscribers
        $this->broadcastEvent($event);

        // Store event for replay/audit
        $this->storeEvent($event);
    }

    /**
     * Subscribe to events from other services
     */
    public function subscribeToEvent(string $eventType, callable $handler): string
    {
        $subscriptionId = uniqid('sub_', true);

        $subscription = [
            'id' => $subscriptionId,
            'service' => env('SERVICE_NAME'),
            'event_type' => $eventType,
            'handler' => $handler,
            'created_at' => time()
        ];

        // Register subscription
        $this->registerSubscription($subscription);

        return $subscriptionId;
    }

    /**
     * Implement request/response pattern with correlation IDs
     */
    public function requestResponse(string $serviceName, string $action, array $data, int $timeout = 30): array
    {
        $correlationId = uniqid('req_', true);

        // Set up response listener
        $this->setupResponseListener($correlationId, $timeout);

        // Send request
        $this->callServiceAsync($serviceName, $action, $data, [
            'correlation_id' => $correlationId,
            'reply_to' => env('SERVICE_NAME')
        ]);

        // Wait for response
        return $this->waitForResponse($correlationId, $timeout);
    }

    /**
     * Implement saga pattern for distributed transactions
     */
    public function startSaga(string $sagaType, array $steps, array $data): string
    {
        $sagaId = uniqid('saga_', true);

        $saga = [
            'id' => $sagaId,
            'type' => $sagaType,
            'steps' => $steps,
            'data' => $data,
            'current_step' => 0,
            'status' => 'started',
            'created_at' => time(),
            'compensation_steps' => []
        ];

        // Store saga state
        $this->storeSagaState($saga);

        // Execute first step
        $this->executeSagaStep($saga);

        return $sagaId;
    }

    /**
     * Handle saga step completion
     */
    public function handleSagaStepComplete(string $sagaId, array $result): void
    {
        $saga = $this->getSagaState($sagaId);

        if (!$saga) {
            throw new SagaNotFoundException("Saga {$sagaId} not found");
        }

        if ($result['success']) {
            $saga['current_step']++;
            $saga['data'] = array_merge($saga['data'], $result['data'] ?? []);

            if ($saga['current_step'] >= count($saga['steps'])) {
                // Saga completed successfully
                $saga['status'] = 'completed';
                $saga['completed_at'] = time();
            } else {
                // Execute next step
                $this->executeSagaStep($saga);
            }
        } else {
            // Step failed, start compensation
            $saga['status'] = 'compensating';
            $saga['error'] = $result['error'] ?? 'Unknown error';
            $this->startSagaCompensation($saga);
        }

        $this->storeSagaState($saga);
    }

    /**
     * Implement API Gateway pattern
     */
    public function routeRequest(string $path, string $method, array $data, array $headers): array
    {
        $route = $this->resolveRoute($path, $method);

        if (!$route) {
            throw new RouteNotFoundException("Route not found: {$method} {$path}");
        }

        // Apply middleware
        $this->applyMiddleware($route, $headers);

        // Route to appropriate service
        return $this->forwardToService($route, $data, $headers);
    }

    // Private implementation methods

    private function makeHttpRequest(string $url, string $method, array $data, int $timeout, int $retries, string $serviceName): array
    {
        $attempt = 0;
        $lastError = null;

        while ($attempt < $retries) {
            try {
                $startTime = microtime(true);

                $client = $this->getHttpClient($timeout);
                $response = $client->request($method, $url, [
                    'json' => $data,
                    'headers' => [
                        'X-Service-Name' => env('SERVICE_NAME'),
                        'X-Request-ID' => uniqid('req_'),
                        'Content-Type' => 'application/json'
                    ]
                ]);

                $duration = microtime(true) - $startTime;

                // Record success
                $this->circuitBreaker->recordSuccess($serviceName);
                $this->recordServiceCall($serviceName, $duration, true);

                return json_decode($response->getBody(), true);

            } catch (\Exception $e) {
                $lastError = $e;
                $attempt++;

                // Record failure
                $this->circuitBreaker->recordFailure($serviceName);
                $this->recordServiceCall($serviceName, 0, false);

                if ($attempt < $retries) {
                    // Exponential backoff
                    usleep(pow(2, $attempt) * 100000); // 0.1s, 0.2s, 0.4s, etc.
                }
            }
        }

        throw new ServiceCallException("Service call failed after {$retries} attempts: " . $lastError->getMessage());
    }

    private function publishMessage(string $serviceName, array $message): void
    {
        // This would integrate with your message queue (RabbitMQ, Apache Kafka, etc.)
        $queue = "service.{$serviceName}";

        try {
            $this->getMessageQueue()->publish($queue, json_encode($message));
        } catch (\Exception $e) {
            log_message('error', "Failed to publish message to {$queue}: " . $e->getMessage());
            throw $e;
        }
    }

    private function broadcastEvent(array $event): void
    {
        // Get all subscribers for this event type
        $subscribers = $this->getEventSubscribers($event['type']);

        foreach ($subscribers as $subscriber) {
            try {
                $this->deliverEvent($subscriber, $event);
            } catch (\Exception $e) {
                log_message('error', "Failed to deliver event to {$subscriber['service']}: " . $e->getMessage());
            }
        }
    }

    private function deliverEvent(array $subscriber, array $event): void
    {
        if ($subscriber['delivery_method'] === 'webhook') {
            // HTTP webhook delivery
            $this->deliverEventViaWebhook($subscriber, $event);
        } else {
            // Message queue delivery
            $this->deliverEventViaQueue($subscriber, $event);
        }
    }

    private function deliverEventViaWebhook(array $subscriber, array $event): void
    {
        $url = $subscriber['webhook_url'];

        $client = $this->getHttpClient(30);
        $client->post($url, [
            'json' => $event,
            'headers' => [
                'X-Event-Type' => $event['type'],
                'X-Event-ID' => $event['id'],
                'Content-Type' => 'application/json'
            ]
        ]);
    }

    private function deliverEventViaQueue(array $subscriber, array $event): void
    {
        $queue = "events.{$subscriber['service']}";
        $this->getMessageQueue()->publish($queue, json_encode($event));
    }

    private function storeEvent(array $event): void
    {
        $db = \Config\Database::connect('events');
        $db->table('published_events')->insert([
            'event_id' => $event['id'],
            'event_type' => $event['type'],
            'event_data' => json_encode($event['data']),
            'metadata' => json_encode($event['metadata']),
            'published_at' => date('Y-m-d H:i:s')
        ]);
    }

    private function registerSubscription(array $subscription): void
    {
        $db = \Config\Database::connect('service_registry');
        $db->table('event_subscriptions')->insert([
            'subscription_id' => $subscription['id'],
            'service_name' => $subscription['service'],
            'event_type' => $subscription['event_type'],
            'created_at' => date('Y-m-d H:i:s')
        ]);

        // Cache for quick access
        $this->cache->save("subscription:{$subscription['id']}", $subscription, 3600);
    }

    private function getEventSubscribers(string $eventType): array
    {
        $cacheKey = "event_subscribers:{$eventType}";
        $cached = $this->cache->get($cacheKey);

        if ($cached) {
            return $cached;
        }

        $db = \Config\Database::connect('service_registry');
        $subscribers = $db->table('event_subscriptions')
            ->where('event_type', $eventType)
            ->get()
            ->getResultArray();

        $this->cache->save($cacheKey, $subscribers, 300);

        return $subscribers;
    }

    private function setupResponseListener(string $correlationId, int $timeout): void
    {
        // Set up temporary response queue/listener
        $this->cache->save("response_listener:{$correlationId}", [
            'waiting' => true,
            'timeout_at' => time() + $timeout
        ], $timeout + 60);
    }

    private function waitForResponse(string $correlationId, int $timeout): array
    {
        $startTime = time();

        while (time() - $startTime < $timeout) {
            $response = $this->cache->get("response:{$correlationId}");

            if ($response) {
                $this->cache->delete("response:{$correlationId}");
                $this->cache->delete("response_listener:{$correlationId}");
                return $response;
            }

            usleep(100000); // 0.1 second
        }

        throw new TimeoutException("Request timed out after {$timeout} seconds");
    }

    private function storeSagaState(array $saga): void
    {
        $db = \Config\Database::connect('sagas');

        $data = [
            'saga_id' => $saga['id'],
            'saga_type' => $saga['type'],
            'current_step' => $saga['current_step'],
            'status' => $saga['status'],
            'data' => json_encode($saga['data']),
            'steps' => json_encode($saga['steps']),
            'updated_at' => date('Y-m-d H:i:s')
        ];

        if (isset($saga['created_at'])) {
            $db->table('sagas')->where('saga_id', $saga['id'])->update($data);
        } else {
            $data['created_at'] = date('Y-m-d H:i:s');
            $db->table('sagas')->insert($data);
        }
    }

    private function getSagaState(string $sagaId): ?array
    {
        $db = \Config\Database::connect('sagas');
        $result = $db->table('sagas')->where('saga_id', $sagaId)->get()->getRowArray();

        if ($result) {
            $result['data'] = json_decode($result['data'], true);
            $result['steps'] = json_decode($result['steps'], true);
            return $result;
        }

        return null;
    }

    private function executeSagaStep(array $saga): void
    {
        $step = $saga['steps'][$saga['current_step']];

        $this->callServiceAsync($step['service'], $step['action'], array_merge($saga['data'], $step['data'] ?? []), [
            'correlation_id' => "saga_{$saga['id']}_step_{$saga['current_step']}",
            'saga_id' => $saga['id']
        ]);
    }

    private function startSagaCompensation(array $saga): void
    {
        // Execute compensation steps in reverse order
        for ($i = $saga['current_step'] - 1; $i >= 0; $i--) {
            $step = $saga['steps'][$i];

            if (isset($step['compensation'])) {
                $this->callServiceAsync(
                    $step['compensation']['service'],
                    $step['compensation']['action'],
                    array_merge($saga['data'], $step['compensation']['data'] ?? [])
                );
            }
        }
    }

    private function resolveRoute(string $path, string $method): ?array
    {
        // Load routing rules from configuration
        $routes = config('ApiGateway')->routes ?? [];

        foreach ($routes as $route) {
            if ($this->matchesRoute($path, $method, $route)) {
                return $route;
            }
        }

        return null;
    }

    private function matchesRoute(string $path, string $method, array $route): bool
    {
        return $route['method'] === $method &&
               preg_match($route['pattern'], $path);
    }

    private function applyMiddleware(array $route, array $headers): void
    {
        $middleware = $route['middleware'] ?? [];

        foreach ($middleware as $middlewareName) {
            $this->executeMiddleware($middlewareName, $headers);
        }
    }

    private function executeMiddleware(string $middlewareName, array $headers): void
    {
        // Implement authentication, rate limiting, etc.
        switch ($middlewareName) {
            case 'auth':
                $this->validateAuthentication($headers);
                break;
            case 'rate_limit':
                $this->checkRateLimit($headers);
                break;
        }
    }

    private function forwardToService(array $route, array $data, array $headers): array
    {
        return $this->callService(
            $route['service'],
            $route['target_method'] ?? 'POST',
            $route['target_path'],
            $data,
            ['headers' => $headers]
        );
    }

    private function getHttpClient(int $timeout): \GuzzleHttp\Client
    {
        return new \GuzzleHttp\Client([
            'timeout' => $timeout,
            'connect_timeout' => 5,
            'http_errors' => false
        ]);
    }

    private function getMessageQueue(): MessageQueueInterface
    {
        // Return configured message queue implementation
        return new RabbitMQAdapter();
    }

    private function recordServiceCall(string $serviceName, float $duration, bool $success): void
    {
        $metrics = [
            'service' => $serviceName,
            'duration' => $duration,
            'success' => $success,
            'timestamp' => time()
        ];

        // Store metrics for monitoring
        $this->cache->save("metrics:service_call:" . uniqid(), $metrics, 3600);
    }

    private function validateAuthentication(array $headers): void
    {
        if (!isset($headers['Authorization'])) {
            throw new UnauthorizedException('Missing authorization header');
        }

        // Validate JWT token or API key
        // Implementation depends on your auth strategy
    }

    private function checkRateLimit(array $headers): void
    {
        $clientId = $this->extractClientId($headers);
        $key = "rate_limit:{$clientId}";

        $current = $this->cache->get($key, 0);
        if ($current >= 1000) { // 1000 requests per hour
            throw new RateLimitExceededException('Rate limit exceeded');
        }

        $this->cache->save($key, $current + 1, 3600);
    }

    private function extractClientId(array $headers): string
    {
        // Extract client ID from headers or token
        return $headers['X-Client-ID'] ?? 'anonymous';
    }
}
```

## Circuit Breaker Pattern

Circuit breakers prevent cascading failures by temporarily blocking calls to failing services.

### Circuit Breaker Implementation

```php
<?php
// app/Services/CircuitBreaker.php

namespace App\Services;

class CircuitBreaker
{
    private $cache;
    private array $config;

    public function __construct()
    {
        $this->cache = \Config\Services::cache();
        $this->config = [
            'failure_threshold' => 5,    // Failures before opening
            'success_threshold' => 3,    // Successes to close
            'timeout' => 60,            // Seconds before retry
            'monitoring_window' => 300   // 5 minutes
        ];
    }

    /**
     * Check if service calls are allowed
     */
    public function canExecute(string $serviceName): bool
    {
        $state = $this->getCircuitState($serviceName);

        return match ($state['status']) {
            'closed' => true,
            'open' => $this->shouldAttemptReset($state),
            'half_open' => $this->canAttemptInHalfOpen($state),
            default => true
        };
    }

    /**
     * Record successful service call
     */
    public function recordSuccess(string $serviceName): void
    {
        $state = $this->getCircuitState($serviceName);

        if ($state['status'] === 'half_open') {
            $state['consecutive_successes']++;

            if ($state['consecutive_successes'] >= $this->config['success_threshold']) {
                // Close the circuit
                $this->closeCircuit($serviceName);
            } else {
                $this->updateCircuitState($serviceName, $state);
            }
        } elseif ($state['status'] === 'closed') {
            // Reset failure count on success
            if ($state['consecutive_failures'] > 0) {
                $state['consecutive_failures'] = 0;
                $this->updateCircuitState($serviceName, $state);
            }
        }

        $this->recordMetric($serviceName, 'success');
    }

    /**
     * Record failed service call
     */
    public function recordFailure(string $serviceName): void
    {
        $state = $this->getCircuitState($serviceName);

        $state['consecutive_failures']++;
        $state['consecutive_successes'] = 0;
        $state['last_failure_time'] = time();

        if ($state['status'] === 'closed' &&
            $state['consecutive_failures'] >= $this->config['failure_threshold']) {
            // Open the circuit
            $this->openCircuit($serviceName, $state);
        } elseif ($state['status'] === 'half_open') {
            // Back to open state
            $this->openCircuit($serviceName, $state);
        } else {
            $this->updateCircuitState($serviceName, $state);
        }

        $this->recordMetric($serviceName, 'failure');
    }

    /**
     * Get current circuit breaker statistics
     */
    public function getStatistics(string $serviceName): array
    {
        $state = $this->getCircuitState($serviceName);
        $metrics = $this->getServiceMetrics($serviceName);

        return [
            'service' => $serviceName,
            'status' => $state['status'],
            'consecutive_failures' => $state['consecutive_failures'],
            'consecutive_successes' => $state['consecutive_successes'],
            'failure_rate' => $this->calculateFailureRate($metrics),
            'last_failure_time' => $state['last_failure_time'],
            'opened_at' => $state['opened_at'] ?? null,
            'next_retry_time' => $this->getNextRetryTime($state),
            'total_requests' => $metrics['total_requests'] ?? 0,
            'total_failures' => $metrics['total_failures'] ?? 0
        ];
    }

    /**
     * Manually reset circuit breaker
     */
    public function reset(string $serviceName): void
    {
        $this->closeCircuit($serviceName);
        $this->clearMetrics($serviceName);
    }

    /**
     * Get all circuit breaker states
     */
    public function getAllCircuitStates(): array
    {
        $cacheKeys = $this->cache->getCacheInfo();
        $circuits = [];

        foreach ($cacheKeys as $key => $info) {
            if (strpos($key, 'circuit_breaker:') === 0) {
                $serviceName = str_replace('circuit_breaker:', '', $key);
                $circuits[$serviceName] = $this->getStatistics($serviceName);
            }
        }

        return $circuits;
    }

    // Private implementation methods

    private function getCircuitState(string $serviceName): array
    {
        $defaultState = [
            'status' => 'closed',
            'consecutive_failures' => 0,
            'consecutive_successes' => 0,
            'last_failure_time' => null,
            'opened_at' => null,
            'half_open_attempts' => 0
        ];

        $state = $this->cache->get("circuit_breaker:{$serviceName}", $defaultState);
        return array_merge($defaultState, $state);
    }

    private function updateCircuitState(string $serviceName, array $state): void
    {
        $this->cache->save("circuit_breaker:{$serviceName}", $state, 3600);
    }

    private function openCircuit(string $serviceName, array $state): void
    {
        $state['status'] = 'open';
        $state['opened_at'] = time();
        $state['half_open_attempts'] = 0;

        $this->updateCircuitState($serviceName, $state);

        log_message('warning', "Circuit breaker opened for service: {$serviceName}");

        // Trigger alert
        $this->triggerCircuitBreakerAlert($serviceName, 'opened');
    }

    private function closeCircuit(string $serviceName): void
    {
        $state = [
            'status' => 'closed',
            'consecutive_failures' => 0,
            'consecutive_successes' => 0,
            'last_failure_time' => null,
            'opened_at' => null,
            'half_open_attempts' => 0
        ];

        $this->updateCircuitState($serviceName, $state);

        log_message('info', "Circuit breaker closed for service: {$serviceName}");

        // Trigger alert
        $this->triggerCircuitBreakerAlert($serviceName, 'closed');
    }

    private function shouldAttemptReset(array $state): bool
    {
        if (!$state['opened_at']) {
            return false;
        }

        $timeElapsed = time() - $state['opened_at'];
        return $timeElapsed >= $this->config['timeout'];
    }

    private function canAttemptInHalfOpen(array $state): bool
    {
        // Limit concurrent attempts in half-open state
        return $state['half_open_attempts'] < 3;
    }

    private function setHalfOpen(string $serviceName): void
    {
        $state = $this->getCircuitState($serviceName);
        $state['status'] = 'half_open';
        $state['half_open_attempts']++;

        $this->updateCircuitState($serviceName, $state);

        log_message('info', "Circuit breaker half-open for service: {$serviceName}");
    }

    private function recordMetric(string $serviceName, string $type): void
    {
        $metricsKey = "circuit_metrics:{$serviceName}";
        $metrics = $this->cache->get($metricsKey, [
            'total_requests' => 0,
            'total_failures' => 0,
            'window_requests' => [],
            'window_failures' => []
        ]);

        $now = time();
        $windowStart = $now - $this->config['monitoring_window'];

        // Update totals
        $metrics['total_requests']++;
        if ($type === 'failure') {
            $metrics['total_failures']++;
        }

        // Update sliding window
        $metrics['window_requests'][] = $now;
        if ($type === 'failure') {
            $metrics['window_failures'][] = $now;
        }

        // Clean old entries from window
        $metrics['window_requests'] = array_filter($metrics['window_requests'], fn($t) => $t >= $windowStart);
        $metrics['window_failures'] = array_filter($metrics['window_failures'], fn($t) => $t >= $windowStart);

        $this->cache->save($metricsKey, $metrics, 3600);
    }

    private function getServiceMetrics(string $serviceName): array
    {
        return $this->cache->get("circuit_metrics:{$serviceName}", [
            'total_requests' => 0,
            'total_failures' => 0,
            'window_requests' => [],
            'window_failures' => []
        ]);
    }

    private function calculateFailureRate(array $metrics): float
    {
        $windowRequests = count($metrics['window_requests'] ?? []);
        $windowFailures = count($metrics['window_failures'] ?? []);

        if ($windowRequests === 0) {
            return 0.0;
        }

        return ($windowFailures / $windowRequests) * 100;
    }

    private function getNextRetryTime(array $state): ?int
    {
        if ($state['status'] !== 'open' || !$state['opened_at']) {
            return null;
        }

        return $state['opened_at'] + $this->config['timeout'];
    }

    private function clearMetrics(string $serviceName): void
    {
        $this->cache->delete("circuit_metrics:{$serviceName}");
    }

    private function triggerCircuitBreakerAlert(string $serviceName, string $action): void
    {
        // Send alert to monitoring system
        $alert = [
            'type' => 'circuit_breaker',
            'service' => $serviceName,
            'action' => $action,
            'timestamp' => time(),
            'severity' => $action === 'opened' ? 'high' : 'info'
        ];

        // Log alert
        log_message('info', "Circuit breaker alert: " . json_encode($alert));

        // Send to monitoring system (implement based on your monitoring setup)
        $this->sendToMonitoring($alert);
    }

    private function sendToMonitoring(array $alert): void
    {
        // Send to your monitoring/alerting system
        // This could be Prometheus, DataDog, New Relic, etc.
    }
}

// Custom exceptions for circuit breaker
class CircuitBreakerOpenException extends \Exception {}
class ServiceUnavailableException extends \Exception {}
class ServiceCallException extends \Exception {}
class SagaNotFoundException extends \Exception {}
class RouteNotFoundException extends \Exception {}
class TimeoutException extends \Exception {}
class UnauthorizedException extends \Exception {}
class RateLimitExceededException extends \Exception {}
```

## Service Mesh and Infrastructure

Service mesh provides infrastructure-level communication, security, and observability for microservices.

### Service Mesh Configuration

```php
<?php
// app/Services/ServiceMesh.php

namespace App\Services;

class ServiceMesh
{
    private $config;
    private $metrics;
    private $tracing;

    public function __construct()
    {
        $this->config = config('ServiceMesh');
        $this->metrics = new MetricsCollector();
        $this->tracing = new DistributedTracing();
    }

    /**
     * Configure service mesh for current service
     */
    public function configure(): array
    {
        $serviceName = env('SERVICE_NAME');
        $serviceVersion = env('SERVICE_VERSION', '1.0.0');

        $meshConfig = [
            'service' => [
                'name' => $serviceName,
                'version' => $serviceVersion,
                'namespace' => env('SERVICE_NAMESPACE', 'default'),
                'port' => env('SERVICE_PORT', 8080)
            ],
            'sidecar' => $this->configureSidecar(),
            'policies' => $this->configurePolicies(),
            'telemetry' => $this->configureTelemetry()
        ];

        // Apply configuration
        $this->applyMeshConfiguration($meshConfig);

        return $meshConfig;
    }

    /**
     * Configure sidecar proxy (Envoy)
     */
    private function configureSidecar(): array
    {
        return [
            'image' => 'envoyproxy/envoy:v1.22.0',
            'admin_port' => 9901,
            'listeners' => [
                [
                    'name' => 'http_listener',
                    'address' => '0.0.0.0',
                    'port' => 8080,
                    'filter_chains' => [
                        [
                            'filters' => [
                                [
                                    'name' => 'envoy.filters.network.http_connection_manager',
                                    'config' => [
                                        'stat_prefix' => 'ingress_http',
                                        'route_config' => $this->getRouteConfiguration(),
                                        'http_filters' => $this->getHttpFilters()
                                    ]
                                ]
                            ]
                        ]
                    ]
                ]
            ],
            'clusters' => $this->getClusterConfiguration()
        ];
    }

    /**
     * Configure traffic management policies
     */
    private function configurePolicies(): array
    {
        return [
            'traffic_policy' => [
                'load_balancer' => [
                    'simple' => 'ROUND_ROBIN'
                ],
                'connection_pool' => [
                    'tcp' => [
                        'max_connections' => 100,
                        'connect_timeout' => '10s'
                    ],
                    'http' => [
                        'http1_max_pending_requests' => 10,
                        'http2_max_requests' => 100,
                        'max_requests_per_connection' => 2,
                        'max_retries' => 3
                    ]
                ],
                'circuit_breaker' => [
                    'consecutive_errors' => 5,
                    'interval' => '30s',
                    'base_ejection_time' => '30s',
                    'max_ejection_percent' => 50
                ]
            ],
            'security_policy' => [
                'peer_authentication' => [
                    'mtls' => [
                        'mode' => 'STRICT'
                    ]
                ],
                'authorization_policy' => [
                    'action' => 'ALLOW',
                    'rules' => [
                        [
                            'from' => [
                                'source' => [
                                    'principals' => ['cluster.local/ns/default/sa/api-gateway']
                                ]
                            ]
                        ]
                    ]
                ]
            ],
            'retry_policy' => [
                'attempts' => 3,
                'per_try_timeout' => '5s',
                'retry_on' => '5xx,reset,connect-failure,refused-stream'
            ],
            'timeout_policy' => [
                'request_timeout' => '30s',
                'idle_timeout' => '300s'
            ]
        ];
    }

    /**
     * Configure telemetry and observability
     */
    private function configureTelemetry(): array
    {
        return [
            'metrics' => [
                'providers' => [
                    'prometheus' => [
                        'service' => 'prometheus.istio-system:9090'
                    ]
                ]
            ],
            'tracing' => [
                'providers' => [
                    'jaeger' => [
                        'service' => 'jaeger-collector.istio-system:14268'
                    ]
                ],
                'sampling' => 1.0 // 100% sampling for development
            ],
            'access_logging' => [
                'providers' => [
                    'envoy' => [
                        'service' => 'envoy-access-log-service.istio-system:9000'
                    ]
                ]
            ]
        ];
    }

    /**
     * Implement distributed tracing
     */
    public function startTrace(string $operationName, array $context = []): string
    {
        $traceId = $this->tracing->startTrace($operationName, [
            'service' => env('SERVICE_NAME'),
            'version' => env('SERVICE_VERSION'),
            'span_context' => $context
        ]);

        // Add trace headers for downstream calls
        $this->addTraceHeaders($traceId);

        return $traceId;
    }

    /**
     * Finish trace with results
     */
    public function finishTrace(string $traceId, array $tags = []): void
    {
        $this->tracing->finishTrace($traceId, $tags);
    }

    /**
     * Collect service mesh metrics
     */
    public function collectMetrics(): array
    {
        return [
            'request_metrics' => $this->getRequestMetrics(),
            'connection_metrics' => $this->getConnectionMetrics(),
            'circuit_breaker_metrics' => $this->getCircuitBreakerMetrics(),
            'security_metrics' => $this->getSecurityMetrics()
        ];
    }

    /**
     * Implement canary deployment
     */
    public function deployCanary(string $newVersion, int $trafficPercentage): array
    {
        $canaryConfig = [
            'destination_rule' => [
                'host' => env('SERVICE_NAME'),
                'subsets' => [
                    [
                        'name' => 'stable',
                        'labels' => ['version' => env('SERVICE_VERSION')]
                    ],
                    [
                        'name' => 'canary',
                        'labels' => ['version' => $newVersion]
                    ]
                ]
            ],
            'virtual_service' => [
                'hosts' => [env('SERVICE_NAME')],
                'http' => [
                    [
                        'match' => [
                            ['headers' => ['canary' => ['exact' => 'true']]]
                        ],
                        'route' => [
                            ['destination' => ['host' => env('SERVICE_NAME'), 'subset' => 'canary']]
                        ]
                    ],
                    [
                        'route' => [
                            [
                                'destination' => ['host' => env('SERVICE_NAME'), 'subset' => 'stable'],
                                'weight' => 100 - $trafficPercentage
                            ],
                            [
                                'destination' => ['host' => env('SERVICE_NAME'), 'subset' => 'canary'],
                                'weight' => $trafficPercentage
                            ]
                        ]
                    ]
                ]
            ]
        ];

        // Apply canary configuration
        $this->applyCanaryConfiguration($canaryConfig);

        return [
            'status' => 'deployed',
            'canary_version' => $newVersion,
            'traffic_percentage' => $trafficPercentage,
            'monitoring_url' => $this->getCanaryMonitoringUrl($newVersion)
        ];
    }

    /**
     * Monitor canary deployment
     */
    public function monitorCanary(string $canaryVersion): array
    {
        $metrics = [
            'error_rate' => $this->getCanaryErrorRate($canaryVersion),
            'response_time' => $this->getCanaryResponseTime($canaryVersion),
            'throughput' => $this->getCanaryThroughput($canaryVersion),
            'cpu_usage' => $this->getCanaryCPUUsage($canaryVersion),
            'memory_usage' => $this->getCanaryMemoryUsage($canaryVersion)
        ];

        $healthScore = $this->calculateCanaryHealthScore($metrics);

        return [
            'version' => $canaryVersion,
            'metrics' => $metrics,
            'health_score' => $healthScore,
            'recommendation' => $this->getCanaryRecommendation($healthScore),
            'rollback_ready' => $healthScore < 70
        ];
    }

    /**
     * Rollback canary deployment
     */
    public function rollbackCanary(): array
    {
        // Route all traffic back to stable version
        $rollbackConfig = [
            'virtual_service' => [
                'hosts' => [env('SERVICE_NAME')],
                'http' => [
                    [
                        'route' => [
                            ['destination' => ['host' => env('SERVICE_NAME'), 'subset' => 'stable']]
                        ]
                    ]
                ]
            ]
        ];

        $this->applyCanaryConfiguration($rollbackConfig);

        return [
            'status' => 'rolled_back',
            'timestamp' => date('c'),
            'reason' => 'Automated rollback due to poor canary metrics'
        ];
    }

    // Private implementation methods

    private function getRouteConfiguration(): array
    {
        return [
            'name' => 'local_route',
            'virtual_hosts' => [
                [
                    'name' => 'backend',
                    'domains' => ['*'],
                    'routes' => [
                        [
                            'match' => ['prefix' => '/'],
                            'route' => ['cluster' => 'local_service']
                        ]
                    ]
                ]
            ]
        ];
    }

    private function getHttpFilters(): array
    {
        return [
            ['name' => 'envoy.filters.http.router']
        ];
    }

    private function getClusterConfiguration(): array
    {
        return [
            [
                'name' => 'local_service',
                'connect_timeout' => '0.25s',
                'type' => 'STATIC',
                'lb_policy' => 'ROUND_ROBIN',
                'hosts' => [
                    ['socket_address' => ['address' => '127.0.0.1', 'port_value' => 8081]]
                ]
            ]
        ];
    }

    private function applyMeshConfiguration(array $config): void
    {
        // Apply configuration to service mesh control plane
        // This would integrate with Istio, Linkerd, or other service mesh
        log_message('info', 'Applied service mesh configuration: ' . json_encode($config));
    }

    private function addTraceHeaders(string $traceId): void
    {
        // Add tracing headers to outgoing requests
        $headers = [
            'X-Trace-ID' => $traceId,
            'X-Span-ID' => uniqid('span_'),
            'X-Service-Name' => env('SERVICE_NAME')
        ];

        // Store headers for use in outgoing requests
        $this->tracing->setTraceHeaders($headers);
    }

    private function getRequestMetrics(): array
    {
        return [
            'requests_per_second' => $this->metrics->getRate('http_requests_total'),
            'error_rate' => $this->metrics->getRate('http_requests_errors'),
            'response_time_p99' => $this->metrics->getPercentile('http_request_duration', 99),
            'response_time_avg' => $this->metrics->getAverage('http_request_duration')
        ];
    }

    private function getConnectionMetrics(): array
    {
        return [
            'active_connections' => $this->metrics->getGauge('connections_active'),
            'connection_pool_size' => $this->metrics->getGauge('connection_pool_size'),
            'connection_errors' => $this->metrics->getCounter('connection_errors')
        ];
    }

    private function getCircuitBreakerMetrics(): array
    {
        return [
            'circuit_breaker_state' => $this->metrics->getGauge('circuit_breaker_state'),
            'circuit_breaker_opens' => $this->metrics->getCounter('circuit_breaker_opens'),
            'requests_rejected' => $this->metrics->getCounter('requests_rejected')
        ];
    }

    private function getSecurityMetrics(): array
    {
        return [
            'mtls_enabled' => $this->metrics->getGauge('mtls_enabled'),
            'auth_failures' => $this->metrics->getCounter('auth_failures'),
            'cert_expiry_days' => $this->metrics->getGauge('cert_expiry_days')
        ];
    }

    private function applyCanaryConfiguration(array $config): void
    {
        // Apply canary configuration to service mesh
        log_message('info', 'Applied canary configuration: ' . json_encode($config));
    }

    private function getCanaryMonitoringUrl(string $version): string
    {
        return "https://grafana.example.com/d/canary-dashboard?var-version={$version}";
    }

    private function getCanaryErrorRate(string $version): float
    {
        return $this->metrics->getErrorRate(['version' => $version]);
    }

    private function getCanaryResponseTime(string $version): float
    {
        return $this->metrics->getAverageResponseTime(['version' => $version]);
    }

    private function getCanaryThroughput(string $version): float
    {
        return $this->metrics->getThroughput(['version' => $version]);
    }

    private function getCanaryCPUUsage(string $version): float
    {
        return $this->metrics->getCPUUsage(['version' => $version]);
    }

    private function getCanaryMemoryUsage(string $version): float
    {
        return $this->metrics->getMemoryUsage(['version' => $version]);
    }

    private function calculateCanaryHealthScore(array $metrics): int
    {
        $score = 100;

        // Deduct points for poor metrics
        if ($metrics['error_rate'] > 1) {
            $score -= 30;
        }

        if ($metrics['response_time'] > 500) {
            $score -= 20;
        }

        if ($metrics['cpu_usage'] > 80) {
            $score -= 15;
        }

        if ($metrics['memory_usage'] > 80) {
            $score -= 15;
        }

        return max(0, $score);
    }

    private function getCanaryRecommendation(int $healthScore): string
    {
        return match (true) {
            $healthScore >= 90 => 'Promote canary to production',
            $healthScore >= 70 => 'Continue monitoring canary',
            default => 'Rollback canary deployment'
        };
    }
}
```

## Summary

Microservices architecture provides powerful patterns for building scalable, maintainable applications, but requires sophisticated infrastructure and operational practices. The comprehensive implementation we've covered includes:

1. **Service Discovery**: Automated service registration and discovery with health checks
2. **Inter-Service Communication**: Sync/async patterns with reliability mechanisms
3. **Circuit Breakers**: Preventing cascading failures with automatic recovery
4. **Service Mesh**: Infrastructure-level communication, security, and observability
5. **Deployment Patterns**: Canary deployments with automated monitoring

These patterns enable you to build resilient distributed systems that can scale independently and maintain high availability even when individual services fail.

## Key Takeaways

- Microservices require careful service decomposition and clear boundaries
- Service discovery and communication patterns are critical for reliability
- Circuit breakers prevent cascading failures in distributed systems
- Service mesh provides infrastructure-level capabilities for security and observability
- Canary deployments enable safe rollouts with automated rollback capabilities
- Distributed tracing is essential for debugging complex service interactions

In the next chapter, we'll explore code quality and standards that ensure your microservices remain maintainable as your system grows in complexity.

## Exercises

1. Design service boundaries for your GetItDone application using domain-driven design
2. Implement service discovery for your microservices architecture
3. Set up circuit breakers for external service dependencies
4. Create a service mesh configuration for your application
5. Implement distributed tracing across your service calls
6. Design and implement a canary deployment pipeline
7. Create monitoring dashboards for your microservices health
8. Implement saga patterns for distributed transactions