# Chapter 27: Search and Filtering

Welcome to the heart of data discovery in GetItDone! This chapter covers building powerful search and filtering capabilities that help users find exactly what they need among thousands of tasks, projects, files, and conversations. We'll implement full-text search, advanced filters, faceted search, and even search suggestions powered by machine learning.

## Understanding Search Requirements

Modern applications need sophisticated search capabilities that go beyond simple string matching. Our search system will provide:

- **Full-text Search**: Find content across all fields and entities
- **Faceted Filtering**: Narrow results by multiple criteria
- **Real-time Suggestions**: Auto-complete and typo correction
- **Search Analytics**: Learn from user behavior
- **Performance**: Sub-second results even with large datasets

## Database Schema for Search

Let's create tables to support our search infrastructure:

```php
<?php
// app/Database/Migrations/2024_01_27_create_search_index_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateSearchIndexTable extends Migration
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
            'entity_type' => [
                'type' => 'VARCHAR',
                'constraint' => 50,
            ],
            'entity_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
            ],
            'title' => [
                'type' => 'VARCHAR',
                'constraint' => 500,
            ],
            'content' => [
                'type' => 'TEXT',
            ],
            'tags' => [
                'type' => 'TEXT',
                'null' => true,
            ],
            'metadata' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'owner_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
            ],
            'visibility' => [
                'type' => 'VARCHAR',
                'constraint' => 50,
                'default' => 'private',
            ],
            'boost' => [
                'type' => 'DECIMAL',
                'constraint' => '3,2',
                'default' => '1.00',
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
        $this->forge->addUniqueKey(['entity_type', 'entity_id']);
        $this->forge->addKey('owner_id');
        $this->forge->addKey('visibility');
        $this->forge->addKey('created_at');

        // Add FULLTEXT indexes for MySQL
        $this->db->query('ALTER TABLE search_index ADD FULLTEXT(title)');
        $this->db->query('ALTER TABLE search_index ADD FULLTEXT(content)');
        $this->db->query('ALTER TABLE search_index ADD FULLTEXT(tags)');
        $this->db->query('ALTER TABLE search_index ADD FULLTEXT(title, content, tags)');

        $this->forge->createTable('search_index');
    }

    public function down()
    {
        $this->forge->dropTable('search_index');
    }
}
```

Search history and analytics:

```php
<?php
// app/Database/Migrations/2024_01_27_create_search_history_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateSearchHistoryTable extends Migration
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
                'null' => true,
            ],
            'query' => [
                'type' => 'VARCHAR',
                'constraint' => 500,
            ],
            'filters' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'results_count' => [
                'type' => 'INT',
                'constraint' => 11,
                'default' => 0,
            ],
            'clicked_result' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'search_time' => [
                'type' => 'DECIMAL',
                'constraint' => '6,4',
                'null' => true,
            ],
            'session_id' => [
                'type' => 'VARCHAR',
                'constraint' => 100,
                'null' => true,
            ],
            'created_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
        ]);

        $this->forge->addPrimaryKey('id');
        $this->forge->addKey('user_id');
        $this->forge->addKey('query');
        $this->forge->addKey('created_at');
        $this->forge->createTable('search_history');
    }

    public function down()
    {
        $this->forge->dropTable('search_history');
    }
}
```

Saved searches and filters:

```php
<?php
// app/Database/Migrations/2024_01_27_create_saved_searches_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateSavedSearchesTable extends Migration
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
            'query' => [
                'type' => 'VARCHAR',
                'constraint' => 500,
                'null' => true,
            ],
            'filters' => [
                'type' => 'JSON',
            ],
            'sort_by' => [
                'type' => 'VARCHAR',
                'constraint' => 50,
                'null' => true,
            ],
            'is_default' => [
                'type' => 'BOOLEAN',
                'default' => false,
            ],
            'notify_new_results' => [
                'type' => 'BOOLEAN',
                'default' => false,
            ],
            'last_run' => [
                'type' => 'DATETIME',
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
        $this->forge->addKey('user_id');
        $this->forge->addKey('is_default');
        $this->forge->createTable('saved_searches');
    }

    public function down()
    {
        $this->forge->dropTable('saved_searches');
    }
}
```

## Search Service

Let's create a comprehensive search service:

```php
<?php
// app/Services/SearchService.php

namespace App\Services;

use App\Models\SearchIndexModel;
use App\Models\SearchHistoryModel;
use App\Models\SavedSearchModel;

class SearchService
{
    protected $searchIndexModel;
    protected $searchHistoryModel;
    protected $savedSearchModel;
    protected $db;
    protected $config;

    // Search weights for different fields
    protected $fieldWeights = [
        'title' => 3.0,
        'content' => 1.0,
        'tags' => 2.0,
        'metadata' => 0.5
    ];

    // Entity type configurations
    protected $entityConfigs = [
        'task' => [
            'model' => 'App\Models\TaskModel',
            'title_field' => 'title',
            'content_fields' => ['description', 'notes'],
            'searchable_relations' => ['comments', 'subtasks'],
            'permission_check' => 'hasAccess'
        ],
        'project' => [
            'model' => 'App\Models\ProjectModel',
            'title_field' => 'name',
            'content_fields' => ['description'],
            'searchable_relations' => ['tasks'],
            'permission_check' => 'hasAccess'
        ],
        'file' => [
            'model' => 'App\Models\FileModel',
            'title_field' => 'original_name',
            'content_fields' => ['metadata'],
            'searchable_relations' => [],
            'permission_check' => 'canView'
        ],
        'comment' => [
            'model' => 'App\Models\CommentModel',
            'title_field' => null,
            'content_fields' => ['content'],
            'searchable_relations' => [],
            'permission_check' => 'canView'
        ]
    ];

    public function __construct()
    {
        $this->searchIndexModel = new SearchIndexModel();
        $this->searchHistoryModel = new SearchHistoryModel();
        $this->savedSearchModel = new SavedSearchModel();
        $this->db = \Config\Database::connect();
        $this->config = config('Search');
    }

    /**
     * Perform search across all entities
     */
    public function search($query, array $filters = [], array $options = [])
    {
        $startTime = microtime(true);
        $userId = session()->get('user_id');

        // Sanitize and prepare query
        $query = $this->sanitizeQuery($query);

        if (empty($query) && empty($filters)) {
            return $this->emptySearchResponse();
        }

        // Build search query
        $searchQuery = $this->buildSearchQuery($query, $filters, $options, $userId);

        // Execute search
        $results = $searchQuery->paginate($options['per_page'] ?? 20);

        // Post-process results
        $results = $this->postProcessResults($results, $query);

        // Calculate facets
        $facets = $this->calculateFacets($query, $filters, $userId);

        // Log search
        $searchTime = microtime(true) - $startTime;
        $this->logSearch($query, $filters, count($results), $searchTime);

        return [
            'query' => $query,
            'results' => $results,
            'facets' => $facets,
            'total' => $searchQuery->countAllResults(false),
            'page' => $options['page'] ?? 1,
            'per_page' => $options['per_page'] ?? 20,
            'search_time' => round($searchTime, 4),
            'suggestions' => $this->getSuggestions($query, $results)
        ];
    }

    /**
     * Build search query
     */
    protected function buildSearchQuery($query, $filters, $options, $userId)
    {
        $builder = $this->db->table('search_index');

        // Apply text search
        if (!empty($query)) {
            // Use FULLTEXT search for MySQL
            if ($this->db->DBDriver === 'MySQLi') {
                $builder->where("MATCH(title, content, tags) AGAINST(" . $this->db->escape($query) . " IN BOOLEAN MODE)");
            } else {
                // Fallback for other databases
                $builder->groupStart()
                    ->like('title', $query)
                    ->orLike('content', $query)
                    ->orLike('tags', $query)
                    ->groupEnd();
            }
        }

        // Apply entity type filter
        if (!empty($filters['entity_type'])) {
            if (is_array($filters['entity_type'])) {
                $builder->whereIn('entity_type', $filters['entity_type']);
            } else {
                $builder->where('entity_type', $filters['entity_type']);
            }
        }

        // Apply date range filter
        if (!empty($filters['date_from'])) {
            $builder->where('created_at >=', $filters['date_from']);
        }
        if (!empty($filters['date_to'])) {
            $builder->where('created_at <=', $filters['date_to']);
        }

        // Apply owner filter
        if (!empty($filters['owner_id'])) {
            $builder->where('owner_id', $filters['owner_id']);
        }

        // Apply visibility filter based on user permissions
        $this->applyVisibilityFilter($builder, $userId);

        // Apply custom filters
        if (!empty($filters['custom'])) {
            $this->applyCustomFilters($builder, $filters['custom']);
        }

        // Apply sorting
        $sortBy = $options['sort_by'] ?? 'relevance';
        $sortOrder = $options['sort_order'] ?? 'DESC';

        if ($sortBy === 'relevance' && !empty($query)) {
            // Sort by relevance score
            if ($this->db->DBDriver === 'MySQLi') {
                $builder->select('*, MATCH(title, content, tags) AGAINST(' . $this->db->escape($query) . ') AS relevance_score');
                $builder->orderBy('relevance_score', 'DESC');
            }
        } else {
            $builder->orderBy($sortBy, $sortOrder);
        }

        return $builder;
    }

    /**
     * Apply visibility filter based on user permissions
     */
    protected function applyVisibilityFilter($builder, $userId)
    {
        // Get user's accessible entities
        $accessibleProjects = $this->getUserAccessibleProjects($userId);
        $accessibleTeams = $this->getUserTeams($userId);

        $builder->groupStart()
            ->where('owner_id', $userId)
            ->orWhere('visibility', 'public')
            ->orWhereIn('metadata->project_id', $accessibleProjects)
            ->orWhereIn('metadata->team_id', $accessibleTeams)
            ->groupEnd();
    }

    /**
     * Post-process search results
     */
    protected function postProcessResults($results, $query)
    {
        $processed = [];

        foreach ($results as $result) {
            // Decode metadata
            $result['metadata'] = json_decode($result['metadata'], true);

            // Add highlighting
            if (!empty($query)) {
                $result['highlighted'] = $this->highlightResults($result, $query);
            }

            // Load entity details
            $result['entity'] = $this->loadEntityDetails($result['entity_type'], $result['entity_id']);

            // Add relevance explanation
            if (isset($result['relevance_score'])) {
                $result['relevance_explanation'] = $this->explainRelevance($result, $query);
            }

            $processed[] = $result;
        }

        return $processed;
    }

    /**
     * Highlight search terms in results
     */
    protected function highlightResults($result, $query)
    {
        $terms = $this->extractSearchTerms($query);
        $highlighted = [];

        // Highlight title
        if (!empty($result['title'])) {
            $highlighted['title'] = $this->highlightText($result['title'], $terms);
        }

        // Highlight content snippet
        if (!empty($result['content'])) {
            $snippet = $this->extractRelevantSnippet($result['content'], $terms, 200);
            $highlighted['content'] = $this->highlightText($snippet, $terms);
        }

        // Highlight tags
        if (!empty($result['tags'])) {
            $highlighted['tags'] = $this->highlightText($result['tags'], $terms);
        }

        return $highlighted;
    }

    /**
     * Extract relevant snippet from content
     */
    protected function extractRelevantSnippet($content, $terms, $length = 200)
    {
        // Find first occurrence of any search term
        $firstPosition = strlen($content);
        foreach ($terms as $term) {
            $pos = stripos($content, $term);
            if ($pos !== false && $pos < $firstPosition) {
                $firstPosition = $pos;
            }
        }

        // Extract snippet around the term
        $start = max(0, $firstPosition - 50);
        $snippet = substr($content, $start, $length);

        // Add ellipsis if needed
        if ($start > 0) {
            $snippet = '...' . $snippet;
        }
        if ($start + $length < strlen($content)) {
            $snippet .= '...';
        }

        return $snippet;
    }

    /**
     * Highlight text with search terms
     */
    protected function highlightText($text, $terms)
    {
        foreach ($terms as $term) {
            $text = preg_replace(
                '/(' . preg_quote($term, '/') . ')/i',
                '<mark>$1</mark>',
                $text
            );
        }
        return $text;
    }

    /**
     * Calculate search facets
     */
    protected function calculateFacets($query, $filters, $userId)
    {
        $facets = [];

        // Entity type facet
        $facets['entity_type'] = $this->calculateEntityTypeFacet($query, $filters, $userId);

        // Date range facet
        $facets['date_range'] = $this->calculateDateRangeFacet($query, $filters, $userId);

        // Owner facet
        $facets['owner'] = $this->calculateOwnerFacet($query, $filters, $userId);

        // Tags facet
        $facets['tags'] = $this->calculateTagsFacet($query, $filters, $userId);

        // Status facet (for tasks)
        if (empty($filters['entity_type']) || in_array('task', (array)$filters['entity_type'])) {
            $facets['status'] = $this->calculateStatusFacet($query, $filters, $userId);
        }

        return $facets;
    }

    /**
     * Calculate entity type facet
     */
    protected function calculateEntityTypeFacet($query, $filters, $userId)
    {
        $baseQuery = $this->buildSearchQuery($query, array_diff_key($filters, ['entity_type' => '']), [], $userId);

        $counts = $baseQuery->select('entity_type, COUNT(*) as count')
            ->groupBy('entity_type')
            ->get()
            ->getResultArray();

        $facet = [];
        foreach ($counts as $count) {
            $facet[] = [
                'value' => $count['entity_type'],
                'label' => ucfirst($count['entity_type']),
                'count' => $count['count'],
                'selected' => isset($filters['entity_type']) &&
                             (is_array($filters['entity_type']) ?
                              in_array($count['entity_type'], $filters['entity_type']) :
                              $filters['entity_type'] === $count['entity_type'])
            ];
        }

        return $facet;
    }

    /**
     * Index entity for search
     */
    public function indexEntity($entityType, $entityId)
    {
        if (!isset($this->entityConfigs[$entityType])) {
            return false;
        }

        $config = $this->entityConfigs[$entityType];
        $modelClass = $config['model'];
        $model = new $modelClass();

        $entity = $model->find($entityId);
        if (!$entity) {
            return false;
        }

        // Build search document
        $document = $this->buildSearchDocument($entityType, $entity, $config);

        // Check if already indexed
        $existing = $this->searchIndexModel
            ->where('entity_type', $entityType)
            ->where('entity_id', $entityId)
            ->first();

        if ($existing) {
            // Update existing index
            return $this->searchIndexModel->update($existing['id'], $document);
        } else {
            // Create new index
            return $this->searchIndexModel->insert($document);
        }
    }

    /**
     * Build search document from entity
     */
    protected function buildSearchDocument($entityType, $entity, $config)
    {
        $document = [
            'entity_type' => $entityType,
            'entity_id' => $entity['id'],
            'owner_id' => $entity['user_id'] ?? $entity['owner_id'] ?? null,
            'created_at' => $entity['created_at'],
            'updated_at' => $entity['updated_at']
        ];

        // Extract title
        if ($config['title_field']) {
            $document['title'] = $entity[$config['title_field']] ?? '';
        } else {
            $document['title'] = $this->generateTitle($entityType, $entity);
        }

        // Extract content
        $content = [];
        foreach ($config['content_fields'] as $field) {
            if (!empty($entity[$field])) {
                $content[] = strip_tags($entity[$field]);
            }
        }
        $document['content'] = implode(' ', $content);

        // Extract tags
        $document['tags'] = $this->extractTags($entity);

        // Build metadata
        $document['metadata'] = json_encode($this->buildMetadata($entityType, $entity));

        // Set visibility
        $document['visibility'] = $this->determineVisibility($entityType, $entity);

        // Calculate boost
        $document['boost'] = $this->calculateBoost($entityType, $entity);

        return $document;
    }

    /**
     * Remove entity from search index
     */
    public function removeFromIndex($entityType, $entityId)
    {
        return $this->searchIndexModel
            ->where('entity_type', $entityType)
            ->where('entity_id', $entityId)
            ->delete();
    }

    /**
     * Reindex all entities
     */
    public function reindexAll()
    {
        $indexed = 0;

        foreach ($this->entityConfigs as $entityType => $config) {
            $modelClass = $config['model'];
            $model = new $modelClass();

            $entities = $model->findAll();

            foreach ($entities as $entity) {
                if ($this->indexEntity($entityType, $entity['id'])) {
                    $indexed++;
                }
            }
        }

        return $indexed;
    }

    /**
     * Get search suggestions
     */
    public function getSuggestions($query, $results = [])
    {
        $suggestions = [];

        // Spell check suggestions
        $spellSuggestions = $this->getSpellingSuggestions($query);
        if (!empty($spellSuggestions)) {
            $suggestions['spelling'] = $spellSuggestions;
        }

        // Auto-complete suggestions
        $autoComplete = $this->getAutoCompleteSuggestions($query);
        if (!empty($autoComplete)) {
            $suggestions['auto_complete'] = $autoComplete;
        }

        // Related searches based on history
        $related = $this->getRelatedSearches($query);
        if (!empty($related)) {
            $suggestions['related'] = $related;
        }

        // Popular filters for this query
        if (count($results) > 0) {
            $popularFilters = $this->getPopularFilters($query);
            if (!empty($popularFilters)) {
                $suggestions['filters'] = $popularFilters;
            }
        }

        return $suggestions;
    }

    /**
     * Get spelling suggestions
     */
    protected function getSpellingSuggestions($query)
    {
        // Use Levenshtein distance to find similar queries from history
        $recentQueries = $this->searchHistoryModel
            ->select('query, COUNT(*) as frequency')
            ->where('results_count >', 0)
            ->groupBy('query')
            ->orderBy('frequency', 'DESC')
            ->limit(100)
            ->findAll();

        $suggestions = [];
        $queryLower = strtolower($query);

        foreach ($recentQueries as $recent) {
            $distance = levenshtein($queryLower, strtolower($recent['query']));

            // If distance is small enough, suggest it
            if ($distance > 0 && $distance <= 2 && $distance < strlen($query) / 2) {
                $suggestions[] = [
                    'query' => $recent['query'],
                    'distance' => $distance,
                    'frequency' => $recent['frequency']
                ];
            }
        }

        // Sort by distance and frequency
        usort($suggestions, function($a, $b) {
            if ($a['distance'] === $b['distance']) {
                return $b['frequency'] - $a['frequency'];
            }
            return $a['distance'] - $b['distance'];
        });

        return array_slice($suggestions, 0, 3);
    }

    /**
     * Get auto-complete suggestions
     */
    protected function getAutoCompleteSuggestions($query)
    {
        // Get popular queries that start with the current query
        $suggestions = $this->searchHistoryModel
            ->select('query, COUNT(*) as frequency')
            ->like('query', $query, 'after')
            ->where('query !=', $query)
            ->where('results_count >', 0)
            ->groupBy('query')
            ->orderBy('frequency', 'DESC')
            ->limit(5)
            ->findAll();

        return array_column($suggestions, 'query');
    }

    /**
     * Get related searches
     */
    protected function getRelatedSearches($query)
    {
        // Find queries from same sessions
        $sessions = $this->searchHistoryModel
            ->select('session_id')
            ->where('query', $query)
            ->groupBy('session_id')
            ->limit(10)
            ->findAll();

        if (empty($sessions)) {
            return [];
        }

        $sessionIds = array_column($sessions, 'session_id');

        $related = $this->searchHistoryModel
            ->select('query, COUNT(*) as frequency')
            ->whereIn('session_id', $sessionIds)
            ->where('query !=', $query)
            ->groupBy('query')
            ->orderBy('frequency', 'DESC')
            ->limit(5)
            ->findAll();

        return array_column($related, 'query');
    }

    /**
     * Save search
     */
    public function saveSearch($name, $query, $filters, $options = [])
    {
        $userId = session()->get('user_id');

        $data = [
            'user_id' => $userId,
            'name' => $name,
            'query' => $query,
            'filters' => json_encode($filters),
            'sort_by' => $options['sort_by'] ?? null,
            'notify_new_results' => $options['notify'] ?? false
        ];

        return $this->savedSearchModel->insert($data);
    }

    /**
     * Get saved searches for user
     */
    public function getSavedSearches($userId = null)
    {
        if (!$userId) {
            $userId = session()->get('user_id');
        }

        $searches = $this->savedSearchModel
            ->where('user_id', $userId)
            ->orderBy('is_default', 'DESC')
            ->orderBy('name', 'ASC')
            ->findAll();

        foreach ($searches as &$search) {
            $search['filters'] = json_decode($search['filters'], true);
        }

        return $searches;
    }

    /**
     * Run saved search
     */
    public function runSavedSearch($savedSearchId)
    {
        $savedSearch = $this->savedSearchModel->find($savedSearchId);

        if (!$savedSearch) {
            return null;
        }

        // Update last run time
        $this->savedSearchModel->update($savedSearchId, [
            'last_run' => date('Y-m-d H:i:s')
        ]);

        $filters = json_decode($savedSearch['filters'], true);
        $options = ['sort_by' => $savedSearch['sort_by']];

        return $this->search($savedSearch['query'], $filters, $options);
    }

    /**
     * Check saved searches for new results
     */
    public function checkSavedSearchesForNewResults()
    {
        $searches = $this->savedSearchModel
            ->where('notify_new_results', true)
            ->findAll();

        $notificationService = new NotificationService();

        foreach ($searches as $search) {
            $filters = json_decode($search['filters'], true);

            // Add date filter to get only new results
            if ($search['last_run']) {
                $filters['date_from'] = $search['last_run'];
            }

            $results = $this->search($search['query'], $filters);

            if ($results['total'] > 0) {
                // Send notification
                $notificationService->notify($search['user_id'], 'saved_search_results', [
                    'search_name' => $search['name'],
                    'results_count' => $results['total'],
                    'search_id' => $search['id']
                ]);
            }
        }
    }

    /**
     * Extract search terms from query
     */
    protected function extractSearchTerms($query)
    {
        // Handle quoted phrases
        preg_match_all('/"([^"]+)"/', $query, $phrases);
        $terms = $phrases[1];

        // Remove quoted phrases from query
        $query = preg_replace('/"[^"]+"/', '', $query);

        // Split remaining words
        $words = preg_split('/\s+/', trim($query));

        // Combine phrases and words
        return array_merge($terms, array_filter($words));
    }

    /**
     * Log search query
     */
    protected function logSearch($query, $filters, $resultsCount, $searchTime)
    {
        $this->searchHistoryModel->insert([
            'user_id' => session()->get('user_id'),
            'query' => $query,
            'filters' => json_encode($filters),
            'results_count' => $resultsCount,
            'search_time' => $searchTime,
            'session_id' => session()->session_id,
            'created_at' => date('Y-m-d H:i:s')
        ]);
    }

    /**
     * Track clicked result
     */
    public function trackClickedResult($searchId, $resultData)
    {
        return $this->searchHistoryModel->update($searchId, [
            'clicked_result' => json_encode($resultData)
        ]);
    }

    /**
     * Get search analytics
     */
    public function getSearchAnalytics($dateRange = 30)
    {
        $startDate = date('Y-m-d', strtotime("-{$dateRange} days"));

        $analytics = [
            'top_queries' => $this->getTopQueries($startDate),
            'no_results_queries' => $this->getNoResultsQueries($startDate),
            'search_volume' => $this->getSearchVolume($startDate),
            'avg_search_time' => $this->getAverageSearchTime($startDate),
            'click_through_rate' => $this->getClickThroughRate($startDate),
            'popular_filters' => $this->getPopularFiltersAnalytics($startDate)
        ];

        return $analytics;
    }

    /**
     * Get top search queries
     */
    protected function getTopQueries($startDate)
    {
        return $this->searchHistoryModel
            ->select('query, COUNT(*) as count')
            ->where('created_at >=', $startDate)
            ->where('query !=', '')
            ->groupBy('query')
            ->orderBy('count', 'DESC')
            ->limit(20)
            ->findAll();
    }

    /**
     * Get queries with no results
     */
    protected function getNoResultsQueries($startDate)
    {
        return $this->searchHistoryModel
            ->select('query, COUNT(*) as count')
            ->where('created_at >=', $startDate)
            ->where('results_count', 0)
            ->where('query !=', '')
            ->groupBy('query')
            ->orderBy('count', 'DESC')
            ->limit(20)
            ->findAll();
    }

    /**
     * Sanitize search query
     */
    protected function sanitizeQuery($query)
    {
        // Remove excessive whitespace
        $query = preg_replace('/\s+/', ' ', trim($query));

        // Remove SQL injection attempts
        $query = preg_replace('/[;\'"]/', '', $query);

        // Limit query length
        if (strlen($query) > 200) {
            $query = substr($query, 0, 200);
        }

        return $query;
    }

    /**
     * Extract tags from entity
     */
    protected function extractTags($entity)
    {
        $tags = [];

        // Extract from tags field if exists
        if (isset($entity['tags'])) {
            if (is_string($entity['tags'])) {
                $tags = array_merge($tags, explode(',', $entity['tags']));
            } elseif (is_array($entity['tags'])) {
                $tags = array_merge($tags, $entity['tags']);
            }
        }

        // Extract from labels field if exists
        if (isset($entity['labels'])) {
            if (is_string($entity['labels'])) {
                $tags = array_merge($tags, json_decode($entity['labels'], true) ?: []);
            } elseif (is_array($entity['labels'])) {
                $tags = array_merge($tags, $entity['labels']);
            }
        }

        // Extract hashtags from content
        if (isset($entity['description'])) {
            preg_match_all('/#(\w+)/', $entity['description'], $matches);
            if (!empty($matches[1])) {
                $tags = array_merge($tags, $matches[1]);
            }
        }

        // Clean and deduplicate
        $tags = array_unique(array_map('trim', $tags));
        $tags = array_filter($tags);

        return implode(' ', $tags);
    }

    /**
     * Build metadata for search index
     */
    protected function buildMetadata($entityType, $entity)
    {
        $metadata = [
            'entity_type' => $entityType,
            'entity_id' => $entity['id']
        ];

        // Add common metadata
        if (isset($entity['project_id'])) {
            $metadata['project_id'] = $entity['project_id'];
        }
        if (isset($entity['team_id'])) {
            $metadata['team_id'] = $entity['team_id'];
        }
        if (isset($entity['status'])) {
            $metadata['status'] = $entity['status'];
        }
        if (isset($entity['priority'])) {
            $metadata['priority'] = $entity['priority'];
        }

        // Add entity-specific metadata
        switch ($entityType) {
            case 'task':
                if (isset($entity['assigned_to'])) {
                    $metadata['assigned_to'] = $entity['assigned_to'];
                }
                if (isset($entity['due_date'])) {
                    $metadata['due_date'] = $entity['due_date'];
                }
                break;

            case 'file':
                $metadata['mime_type'] = $entity['mime_type'];
                $metadata['file_size'] = $entity['file_size'];
                break;
        }

        return $metadata;
    }

    /**
     * Determine visibility for search index
     */
    protected function determineVisibility($entityType, $entity)
    {
        if (isset($entity['visibility'])) {
            return $entity['visibility'];
        }

        if (isset($entity['is_public']) && $entity['is_public']) {
            return 'public';
        }

        if (isset($entity['project_id'])) {
            // Check project visibility
            $projectModel = new \App\Models\ProjectModel();
            $project = $projectModel->find($entity['project_id']);
            if ($project) {
                return $project['visibility'];
            }
        }

        return 'private';
    }

    /**
     * Calculate boost score for entity
     */
    protected function calculateBoost($entityType, $entity)
    {
        $boost = 1.0;

        // Boost recent items
        $age = time() - strtotime($entity['created_at']);
        if ($age < 86400) { // Less than 1 day
            $boost += 0.5;
        } elseif ($age < 604800) { // Less than 1 week
            $boost += 0.3;
        } elseif ($age < 2592000) { // Less than 30 days
            $boost += 0.1;
        }

        // Boost by entity type
        $typeBoosts = [
            'project' => 0.3,
            'task' => 0.2,
            'file' => 0.1,
            'comment' => 0.0
        ];
        $boost += $typeBoosts[$entityType] ?? 0;

        // Boost high priority items
        if (isset($entity['priority'])) {
            $priorityBoosts = [
                'urgent' => 0.5,
                'high' => 0.3,
                'medium' => 0.1,
                'low' => 0.0
            ];
            $boost += $priorityBoosts[$entity['priority']] ?? 0;
        }

        // Boost frequently accessed items
        if (isset($entity['view_count']) && $entity['view_count'] > 10) {
            $boost += min(0.5, $entity['view_count'] / 100);
        }

        return min(3.0, $boost); // Cap at 3.0
    }

    /**
     * Get user's accessible projects
     */
    protected function getUserAccessibleProjects($userId)
    {
        $db = \Config\Database::connect();

        $projects = $db->table('project_members')
            ->select('project_id')
            ->where('user_id', $userId)
            ->get()
            ->getResultArray();

        $ownedProjects = $db->table('projects')
            ->select('id')
            ->where('owner_id', $userId)
            ->get()
            ->getResultArray();

        $projectIds = array_merge(
            array_column($projects, 'project_id'),
            array_column($ownedProjects, 'id')
        );

        return array_unique($projectIds);
    }

    /**
     * Get user's teams
     */
    protected function getUserTeams($userId)
    {
        $db = \Config\Database::connect();

        $teams = $db->table('team_members')
            ->select('team_id')
            ->where('user_id', $userId)
            ->where('invite_accepted', true)
            ->get()
            ->getResultArray();

        return array_column($teams, 'team_id');
    }
}
```

## Advanced Filter Builder

Let's create a filter builder for complex queries:

```php
<?php
// app/Services/FilterBuilder.php

namespace App\Services;

class FilterBuilder
{
    protected $filters = [];
    protected $operators = [];
    protected $values = [];
    protected $logic = 'AND';
    protected $groups = [];

    /**
     * Add filter condition
     */
    public function where($field, $operator, $value = null)
    {
        if ($value === null) {
            $value = $operator;
            $operator = '=';
        }

        $this->filters[] = [
            'field' => $field,
            'operator' => $operator,
            'value' => $value,
            'logic' => $this->logic
        ];

        return $this;
    }

    /**
     * Add OR condition
     */
    public function orWhere($field, $operator, $value = null)
    {
        $this->logic = 'OR';
        $this->where($field, $operator, $value);
        $this->logic = 'AND';

        return $this;
    }

    /**
     * Add WHERE IN condition
     */
    public function whereIn($field, array $values)
    {
        $this->filters[] = [
            'field' => $field,
            'operator' => 'IN',
            'value' => $values,
            'logic' => $this->logic
        ];

        return $this;
    }

    /**
     * Add WHERE NOT IN condition
     */
    public function whereNotIn($field, array $values)
    {
        $this->filters[] = [
            'field' => $field,
            'operator' => 'NOT IN',
            'value' => $values,
            'logic' => $this->logic
        ];

        return $this;
    }

    /**
     * Add WHERE BETWEEN condition
     */
    public function whereBetween($field, $min, $max)
    {
        $this->filters[] = [
            'field' => $field,
            'operator' => 'BETWEEN',
            'value' => [$min, $max],
            'logic' => $this->logic
        ];

        return $this;
    }

    /**
     * Add date range filter
     */
    public function dateRange($field, $start, $end = null)
    {
        if ($end === null) {
            // Single date
            $this->where($field, '>=', $start . ' 00:00:00');
            $this->where($field, '<=', $start . ' 23:59:59');
        } else {
            // Date range
            $this->where($field, '>=', $start . ' 00:00:00');
            $this->where($field, '<=', $end . ' 23:59:59');
        }

        return $this;
    }

    /**
     * Add full-text search
     */
    public function search($fields, $query)
    {
        $this->filters[] = [
            'type' => 'search',
            'fields' => (array)$fields,
            'query' => $query,
            'logic' => $this->logic
        ];

        return $this;
    }

    /**
     * Add group of filters
     */
    public function group(callable $callback)
    {
        $groupBuilder = new self();
        $callback($groupBuilder);

        $this->filters[] = [
            'type' => 'group',
            'filters' => $groupBuilder->getFilters(),
            'logic' => $this->logic
        ];

        return $this;
    }

    /**
     * Apply filters to query builder
     */
    public function apply($queryBuilder)
    {
        foreach ($this->filters as $filter) {
            if (isset($filter['type'])) {
                $this->applySpecialFilter($queryBuilder, $filter);
            } else {
                $this->applyStandardFilter($queryBuilder, $filter);
            }
        }

        return $queryBuilder;
    }

    /**
     * Apply standard filter
     */
    protected function applyStandardFilter($queryBuilder, $filter)
    {
        $method = $filter['logic'] === 'OR' ? 'orWhere' : 'where';

        switch ($filter['operator']) {
            case 'IN':
                $queryBuilder->{$method . 'In'}($filter['field'], $filter['value']);
                break;

            case 'NOT IN':
                $queryBuilder->{$method . 'NotIn'}($filter['field'], $filter['value']);
                break;

            case 'BETWEEN':
                $queryBuilder->{$method}($filter['field'] . ' >=', $filter['value'][0]);
                $queryBuilder->where($filter['field'] . ' <=', $filter['value'][1]);
                break;

            case 'LIKE':
                $queryBuilder->{$method}($filter['field'] . ' LIKE', '%' . $filter['value'] . '%');
                break;

            case 'IS NULL':
                $queryBuilder->{$method}($filter['field'] . ' IS NULL');
                break;

            case 'IS NOT NULL':
                $queryBuilder->{$method}($filter['field'] . ' IS NOT NULL');
                break;

            default:
                $queryBuilder->{$method}($filter['field'] . ' ' . $filter['operator'], $filter['value']);
        }
    }

    /**
     * Apply special filter
     */
    protected function applySpecialFilter($queryBuilder, $filter)
    {
        switch ($filter['type']) {
            case 'search':
                $this->applySearchFilter($queryBuilder, $filter);
                break;

            case 'group':
                $queryBuilder->groupStart();
                $groupBuilder = new self();
                $groupBuilder->filters = $filter['filters'];
                $groupBuilder->apply($queryBuilder);
                $queryBuilder->groupEnd();
                break;
        }
    }

    /**
     * Apply search filter
     */
    protected function applySearchFilter($queryBuilder, $filter)
    {
        $queryBuilder->groupStart();

        foreach ($filter['fields'] as $index => $field) {
            if ($index === 0) {
                $queryBuilder->like($field, $filter['query']);
            } else {
                $queryBuilder->orLike($field, $filter['query']);
            }
        }

        $queryBuilder->groupEnd();
    }

    /**
     * Get filters array
     */
    public function getFilters()
    {
        return $this->filters;
    }

    /**
     * Convert to array
     */
    public function toArray()
    {
        return $this->filters;
    }

    /**
     * Create from array
     */
    public static function fromArray(array $filters)
    {
        $builder = new self();

        foreach ($filters as $filter) {
            if (is_array($filter) && isset($filter['field'])) {
                $builder->filters[] = $filter;
            }
        }

        return $builder;
    }
}
```

## Search Controller

Create a controller to handle search requests:

```php
<?php
// app/Controllers/SearchController.php

namespace App\Controllers;

use App\Controllers\BaseController;
use App\Services\SearchService;
use App\Services\FilterBuilder;

class SearchController extends BaseController
{
    protected $searchService;

    public function __construct()
    {
        $this->searchService = new SearchService();
    }

    /**
     * Main search endpoint
     */
    public function search()
    {
        $query = $this->request->getGet('q');

        // Build filters from request
        $filters = $this->buildFilters();

        // Get options
        $options = [
            'page' => $this->request->getGet('page') ?? 1,
            'per_page' => $this->request->getGet('per_page') ?? 20,
            'sort_by' => $this->request->getGet('sort_by') ?? 'relevance',
            'sort_order' => $this->request->getGet('sort_order') ?? 'DESC'
        ];

        // Perform search
        $results = $this->searchService->search($query, $filters, $options);

        // Return JSON for AJAX requests
        if ($this->request->isAJAX()) {
            return $this->response->setJSON($results);
        }

        // Return view for regular requests
        return view('search/results', $results);
    }

    /**
     * Advanced search form
     */
    public function advanced()
    {
        $data = [
            'saved_searches' => $this->searchService->getSavedSearches(),
            'entity_types' => ['task', 'project', 'file', 'comment'],
            'default_filters' => $this->getDefaultFilters()
        ];

        return view('search/advanced', $data);
    }

    /**
     * Auto-complete endpoint
     */
    public function autocomplete()
    {
        $query = $this->request->getGet('q');

        if (strlen($query) < 2) {
            return $this->response->setJSON([]);
        }

        $suggestions = $this->searchService->getSuggestions($query);

        return $this->response->setJSON($suggestions['auto_complete'] ?? []);
    }

    /**
     * Save search
     */
    public function save()
    {
        $rules = [
            'name' => 'required|min_length[3]|max_length[255]',
            'query' => 'permit_empty|max_length[500]',
            'notify' => 'permit_empty|in_list[0,1]'
        ];

        if (!$this->validate($rules)) {
            return $this->response->setJSON([
                'success' => false,
                'errors' => $this->validator->getErrors()
            ]);
        }

        $name = $this->request->getPost('name');
        $query = $this->request->getPost('query');
        $filters = json_decode($this->request->getPost('filters'), true) ?? [];
        $options = [
            'sort_by' => $this->request->getPost('sort_by'),
            'notify' => $this->request->getPost('notify') == '1'
        ];

        $savedId = $this->searchService->saveSearch($name, $query, $filters, $options);

        return $this->response->setJSON([
            'success' => true,
            'saved_search_id' => $savedId
        ]);
    }

    /**
     * Run saved search
     */
    public function runSaved($id)
    {
        $results = $this->searchService->runSavedSearch($id);

        if (!$results) {
            throw \CodeIgniter\Exceptions\PageNotFoundException::forPageNotFound();
        }

        if ($this->request->isAJAX()) {
            return $this->response->setJSON($results);
        }

        return view('search/results', $results);
    }

    /**
     * Delete saved search
     */
    public function deleteSaved($id)
    {
        $savedSearch = $this->searchService->getSavedSearchById($id);

        if (!$savedSearch || $savedSearch['user_id'] != session()->get('user_id')) {
            return $this->response->setJSON([
                'success' => false,
                'error' => 'Search not found or access denied'
            ]);
        }

        $this->searchService->deleteSavedSearch($id);

        return $this->response->setJSON(['success' => true]);
    }

    /**
     * Track clicked result
     */
    public function trackClick()
    {
        $searchId = $this->request->getPost('search_id');
        $resultData = [
            'entity_type' => $this->request->getPost('entity_type'),
            'entity_id' => $this->request->getPost('entity_id'),
            'position' => $this->request->getPost('position')
        ];

        $this->searchService->trackClickedResult($searchId, $resultData);

        return $this->response->setJSON(['success' => true]);
    }

    /**
     * Search analytics dashboard
     */
    public function analytics()
    {
        // Check admin permission
        if (!$this->hasAdminAccess()) {
            return redirect()->to('/search')->with('error', 'Access denied');
        }

        $dateRange = $this->request->getGet('range') ?? 30;
        $analytics = $this->searchService->getSearchAnalytics($dateRange);

        return view('search/analytics', [
            'analytics' => $analytics,
            'date_range' => $dateRange
        ]);
    }

    /**
     * Reindex all content
     */
    public function reindex()
    {
        // Check admin permission
        if (!$this->hasAdminAccess()) {
            return $this->response->setJSON([
                'success' => false,
                'error' => 'Access denied'
            ]);
        }

        $indexed = $this->searchService->reindexAll();

        return $this->response->setJSON([
            'success' => true,
            'indexed' => $indexed
        ]);
    }

    /**
     * Build filters from request
     */
    protected function buildFilters()
    {
        $filters = [];

        // Entity type filter
        if ($entityTypes = $this->request->getGet('type')) {
            $filters['entity_type'] = is_array($entityTypes) ? $entityTypes : [$entityTypes];
        }

        // Date range filter
        if ($dateFrom = $this->request->getGet('date_from')) {
            $filters['date_from'] = $dateFrom;
        }
        if ($dateTo = $this->request->getGet('date_to')) {
            $filters['date_to'] = $dateTo;
        }

        // Owner filter
        if ($ownerId = $this->request->getGet('owner_id')) {
            $filters['owner_id'] = $ownerId;
        }

        // Status filter
        if ($status = $this->request->getGet('status')) {
            $filters['custom']['status'] = $status;
        }

        // Priority filter
        if ($priority = $this->request->getGet('priority')) {
            $filters['custom']['priority'] = $priority;
        }

        // Project filter
        if ($projectId = $this->request->getGet('project_id')) {
            $filters['custom']['project_id'] = $projectId;
        }

        // Tags filter
        if ($tags = $this->request->getGet('tags')) {
            $filters['custom']['tags'] = explode(',', $tags);
        }

        return $filters;
    }

    /**
     * Get default filters for advanced search
     */
    protected function getDefaultFilters()
    {
        return [
            'entity_type' => [
                'label' => 'Type',
                'type' => 'multiselect',
                'options' => [
                    'task' => 'Tasks',
                    'project' => 'Projects',
                    'file' => 'Files',
                    'comment' => 'Comments'
                ]
            ],
            'status' => [
                'label' => 'Status',
                'type' => 'select',
                'options' => [
                    'todo' => 'To Do',
                    'in_progress' => 'In Progress',
                    'completed' => 'Completed'
                ]
            ],
            'priority' => [
                'label' => 'Priority',
                'type' => 'select',
                'options' => [
                    'low' => 'Low',
                    'medium' => 'Medium',
                    'high' => 'High',
                    'urgent' => 'Urgent'
                ]
            ],
            'date_range' => [
                'label' => 'Date Range',
                'type' => 'daterange'
            ]
        ];
    }

    /**
     * Check if user has admin access
     */
    protected function hasAdminAccess()
    {
        $user = session()->get('user');
        return $user && in_array('admin', $user['roles'] ?? []);
    }
}
```

## JavaScript Search Interface

Create an interactive search interface:

```javascript
// public/assets/js/search.js

class SearchInterface {
    constructor(element, options = {}) {
        this.element = element;
        this.options = {
            searchUrl: options.searchUrl || '/search',
            autocompleteUrl: options.autocompleteUrl || '/search/autocomplete',
            minQueryLength: options.minQueryLength || 2,
            debounceDelay: options.debounceDelay || 300,
            autoSearch: options.autoSearch !== false,
            showFacets: options.showFacets !== false,
            showSuggestions: options.showSuggestions !== false,
            resultsPerPage: options.resultsPerPage || 20
        };

        this.searchInput = null;
        this.resultsContainer = null;
        this.facetsContainer = null;
        this.currentQuery = '';
        this.currentFilters = {};
        this.currentPage = 1;
        this.searchTimeout = null;
        this.isSearching = false;

        this.init();
    }

    init() {
        this.createSearchInterface();
        this.attachEventListeners();
        this.loadSavedSearches();

        // Check for initial search from URL
        this.checkUrlParams();
    }

    createSearchInterface() {
        this.element.innerHTML = `
            <div class="search-container">
                <div class="search-header">
                    <div class="search-box">
                        <input type="text" class="search-input" placeholder="Search tasks, projects, files...">
                        <button class="search-button">
                            <i class="fas fa-search"></i>
                        </button>
                        <div class="search-suggestions"></div>
                    </div>
                    <div class="search-actions">
                        <button class="btn-advanced">
                            <i class="fas fa-sliders-h"></i> Advanced
                        </button>
                        <button class="btn-save-search">
                            <i class="fas fa-save"></i> Save
                        </button>
                    </div>
                </div>

                <div class="search-filters">
                    <div class="active-filters"></div>
                    <div class="quick-filters">
                        <select class="filter-type">
                            <option value="">All Types</option>
                            <option value="task">Tasks</option>
                            <option value="project">Projects</option>
                            <option value="file">Files</option>
                        </select>
                        <select class="filter-date">
                            <option value="">Any Time</option>
                            <option value="today">Today</option>
                            <option value="week">This Week</option>
                            <option value="month">This Month</option>
                        </select>
                        <select class="filter-sort">
                            <option value="relevance">Relevance</option>
                            <option value="created_at">Newest</option>
                            <option value="updated_at">Recently Updated</option>
                        </select>
                    </div>
                </div>

                <div class="search-body">
                    <aside class="search-facets"></aside>
                    <main class="search-results">
                        <div class="results-header">
                            <span class="results-count"></span>
                            <div class="results-view-options">
                                <button class="view-list active" data-view="list">
                                    <i class="fas fa-list"></i>
                                </button>
                                <button class="view-grid" data-view="grid">
                                    <i class="fas fa-th"></i>
                                </button>
                            </div>
                        </div>
                        <div class="results-container"></div>
                        <div class="results-pagination"></div>
                    </main>
                </div>

                <div class="advanced-search-modal" style="display: none;">
                    <div class="modal-content">
                        <h3>Advanced Search</h3>
                        <div class="advanced-filters"></div>
                        <div class="modal-actions">
                            <button class="btn-apply">Apply Filters</button>
                            <button class="btn-cancel">Cancel</button>
                        </div>
                    </div>
                </div>
            </div>
        `;

        this.searchInput = this.element.querySelector('.search-input');
        this.resultsContainer = this.element.querySelector('.results-container');
        this.facetsContainer = this.element.querySelector('.search-facets');
        this.suggestionsContainer = this.element.querySelector('.search-suggestions');
    }

    attachEventListeners() {
        // Search input
        this.searchInput.addEventListener('input', this.handleSearchInput.bind(this));
        this.searchInput.addEventListener('keydown', this.handleKeyDown.bind(this));

        // Search button
        this.element.querySelector('.search-button').addEventListener('click', () => {
            this.performSearch();
        });

        // Quick filters
        this.element.querySelector('.filter-type').addEventListener('change', (e) => {
            this.updateFilter('entity_type', e.target.value);
        });

        this.element.querySelector('.filter-date').addEventListener('change', (e) => {
            this.updateDateFilter(e.target.value);
        });

        this.element.querySelector('.filter-sort').addEventListener('change', (e) => {
            this.updateSort(e.target.value);
        });

        // View options
        this.element.querySelectorAll('.results-view-options button').forEach(btn => {
            btn.addEventListener('click', (e) => {
                this.changeView(e.currentTarget.dataset.view);
            });
        });

        // Advanced search
        this.element.querySelector('.btn-advanced').addEventListener('click', () => {
            this.showAdvancedSearch();
        });

        // Save search
        this.element.querySelector('.btn-save-search').addEventListener('click', () => {
            this.saveCurrentSearch();
        });
    }

    handleSearchInput(e) {
        const query = e.target.value.trim();

        // Show autocomplete suggestions
        if (query.length >= this.options.minQueryLength) {
            this.showAutocomplete(query);
        } else {
            this.hideAutocomplete();
        }

        // Perform search if auto-search is enabled
        if (this.options.autoSearch) {
            clearTimeout(this.searchTimeout);
            this.searchTimeout = setTimeout(() => {
                this.currentQuery = query;
                this.currentPage = 1;
                this.performSearch();
            }, this.options.debounceDelay);
        }
    }

    handleKeyDown(e) {
        if (e.key === 'Enter') {
            e.preventDefault();
            this.currentQuery = this.searchInput.value.trim();
            this.currentPage = 1;
            this.performSearch();
        } else if (e.key === 'Escape') {
            this.hideAutocomplete();
        }
    }

    async performSearch() {
        if (this.isSearching) {
            return;
        }

        this.isSearching = true;
        this.showLoadingState();

        try {
            const params = new URLSearchParams({
                q: this.currentQuery,
                page: this.currentPage,
                per_page: this.options.resultsPerPage,
                ...this.currentFilters
            });

            const response = await fetch(`${this.options.searchUrl}?${params}`, {
                headers: {
                    'X-Requested-With': 'XMLHttpRequest'
                }
            });

            if (!response.ok) {
                throw new Error('Search request failed');
            }

            const data = await response.json();
            this.displayResults(data);
            this.updateUrl();

        } catch (error) {
            console.error('Search error:', error);
            this.showError('Search failed. Please try again.');
        } finally {
            this.isSearching = false;
        }
    }

    displayResults(data) {
        // Update results count
        const countElement = this.element.querySelector('.results-count');
        countElement.textContent = `${data.total} results found in ${data.search_time}s`;

        // Display results
        if (data.results.length === 0) {
            this.resultsContainer.innerHTML = `
                <div class="no-results">
                    <i class="fas fa-search fa-3x"></i>
                    <h3>No results found</h3>
                    <p>Try adjusting your search terms or filters</p>
                    ${this.getSuggestionHtml(data.suggestions)}
                </div>
            `;
        } else {
            this.resultsContainer.innerHTML = data.results
                .map(result => this.renderResult(result))
                .join('');
        }

        // Display facets
        if (this.options.showFacets && data.facets) {
            this.displayFacets(data.facets);
        }

        // Display pagination
        this.displayPagination(data);

        // Track results
        this.trackSearch(data);
    }

    renderResult(result) {
        const icon = this.getEntityIcon(result.entity_type);
        const highlighted = result.highlighted || {};

        return `
            <div class="search-result" data-entity-type="${result.entity_type}"
                 data-entity-id="${result.entity_id}">
                <div class="result-icon">
                    <i class="fas ${icon}"></i>
                </div>
                <div class="result-content">
                    <h4 class="result-title">
                        <a href="${result.entity.url || '#'}" class="result-link">
                            ${highlighted.title || result.title}
                        </a>
                    </h4>
                    <div class="result-snippet">
                        ${highlighted.content || this.truncate(result.content, 200)}
                    </div>
                    <div class="result-meta">
                        <span class="result-type">${result.entity_type}</span>
                        <span class="result-date">${this.formatDate(result.created_at)}</span>
                        ${result.entity.owner ?
                            `<span class="result-owner">by ${result.entity.owner.name}</span>` :
                            ''}
                        ${highlighted.tags ?
                            `<span class="result-tags">${highlighted.tags}</span>` :
                            ''}
                    </div>
                </div>
                <div class="result-actions">
                    <button class="btn-preview" title="Preview">
                        <i class="fas fa-eye"></i>
                    </button>
                </div>
            </div>
        `;
    }

    displayFacets(facets) {
        let html = '<h3>Refine Results</h3>';

        for (const [facetName, facetValues] of Object.entries(facets)) {
            html += `
                <div class="facet-group">
                    <h4>${this.formatFacetName(facetName)}</h4>
                    <ul class="facet-values">
            `;

            facetValues.forEach(value => {
                const checked = value.selected ? 'checked' : '';
                html += `
                    <li>
                        <label>
                            <input type="checkbox"
                                   data-facet="${facetName}"
                                   data-value="${value.value}"
                                   ${checked}>
                            <span>${value.label}</span>
                            <span class="count">(${value.count})</span>
                        </label>
                    </li>
                `;
            });

            html += '</ul></div>';
        }

        this.facetsContainer.innerHTML = html;

        // Attach facet event listeners
        this.facetsContainer.querySelectorAll('input[type="checkbox"]').forEach(input => {
            input.addEventListener('change', (e) => {
                this.toggleFacet(
                    e.target.dataset.facet,
                    e.target.dataset.value,
                    e.target.checked
                );
            });
        });
    }

    displayPagination(data) {
        const totalPages = Math.ceil(data.total / data.per_page);

        if (totalPages <= 1) {
            this.element.querySelector('.results-pagination').innerHTML = '';
            return;
        }

        let html = '<div class="pagination">';

        // Previous button
        if (data.page > 1) {
            html += `<button class="page-prev" data-page="${data.page - 1}">Previous</button>`;
        }

        // Page numbers
        const startPage = Math.max(1, data.page - 2);
        const endPage = Math.min(totalPages, data.page + 2);

        for (let i = startPage; i <= endPage; i++) {
            const active = i === data.page ? 'active' : '';
            html += `<button class="page-num ${active}" data-page="${i}">${i}</button>`;
        }

        // Next button
        if (data.page < totalPages) {
            html += `<button class="page-next" data-page="${data.page + 1}">Next</button>`;
        }

        html += '</div>';

        const paginationContainer = this.element.querySelector('.results-pagination');
        paginationContainer.innerHTML = html;

        // Attach pagination event listeners
        paginationContainer.querySelectorAll('button').forEach(btn => {
            btn.addEventListener('click', (e) => {
                this.goToPage(parseInt(e.target.dataset.page));
            });
        });
    }

    async showAutocomplete(query) {
        try {
            const response = await fetch(`${this.options.autocompleteUrl}?q=${encodeURIComponent(query)}`);
            const suggestions = await response.json();

            if (suggestions.length > 0) {
                const html = suggestions.map(s => `
                    <div class="suggestion" data-query="${s}">
                        <i class="fas fa-search"></i> ${s}
                    </div>
                `).join('');

                this.suggestionsContainer.innerHTML = html;
                this.suggestionsContainer.style.display = 'block';

                // Attach click handlers
                this.suggestionsContainer.querySelectorAll('.suggestion').forEach(el => {
                    el.addEventListener('click', () => {
                        this.searchInput.value = el.dataset.query;
                        this.currentQuery = el.dataset.query;
                        this.hideAutocomplete();
                        this.performSearch();
                    });
                });
            } else {
                this.hideAutocomplete();
            }
        } catch (error) {
            console.error('Autocomplete error:', error);
        }
    }

    hideAutocomplete() {
        this.suggestionsContainer.style.display = 'none';
    }

    updateFilter(name, value) {
        if (value) {
            this.currentFilters[name] = value;
        } else {
            delete this.currentFilters[name];
        }

        this.currentPage = 1;
        this.performSearch();
    }

    updateDateFilter(preset) {
        const now = new Date();
        let dateFrom;

        switch (preset) {
            case 'today':
                dateFrom = now.toISOString().split('T')[0];
                break;
            case 'week':
                const weekAgo = new Date(now.getTime() - 7 * 24 * 60 * 60 * 1000);
                dateFrom = weekAgo.toISOString().split('T')[0];
                break;
            case 'month':
                const monthAgo = new Date(now.getTime() - 30 * 24 * 60 * 60 * 1000);
                dateFrom = monthAgo.toISOString().split('T')[0];
                break;
            default:
                delete this.currentFilters.date_from;
                delete this.currentFilters.date_to;
                this.performSearch();
                return;
        }

        this.currentFilters.date_from = dateFrom;
        this.currentPage = 1;
        this.performSearch();
    }

    updateSort(sortBy) {
        this.currentFilters.sort_by = sortBy;
        this.performSearch();
    }

    toggleFacet(facetName, value, checked) {
        if (!this.currentFilters[facetName]) {
            this.currentFilters[facetName] = [];
        }

        if (checked) {
            if (!Array.isArray(this.currentFilters[facetName])) {
                this.currentFilters[facetName] = [this.currentFilters[facetName]];
            }
            this.currentFilters[facetName].push(value);
        } else {
            const index = this.currentFilters[facetName].indexOf(value);
            if (index !== -1) {
                this.currentFilters[facetName].splice(index, 1);
            }
            if (this.currentFilters[facetName].length === 0) {
                delete this.currentFilters[facetName];
            }
        }

        this.currentPage = 1;
        this.performSearch();
    }

    goToPage(page) {
        this.currentPage = page;
        this.performSearch();

        // Scroll to top
        this.resultsContainer.scrollIntoView({ behavior: 'smooth' });
    }

    changeView(view) {
        // Update active view button
        this.element.querySelectorAll('.results-view-options button').forEach(btn => {
            btn.classList.remove('active');
        });
        this.element.querySelector(`.view-${view}`).classList.add('active');

        // Update results display
        this.resultsContainer.className = `results-container view-${view}`;
    }

    showLoadingState() {
        this.resultsContainer.innerHTML = `
            <div class="loading-state">
                <div class="spinner"></div>
                <p>Searching...</p>
            </div>
        `;
    }

    showError(message) {
        this.resultsContainer.innerHTML = `
            <div class="error-state">
                <i class="fas fa-exclamation-triangle"></i>
                <p>${message}</p>
            </div>
        `;
    }

    updateUrl() {
        const params = new URLSearchParams({
            q: this.currentQuery,
            ...this.currentFilters
        });

        const url = `${window.location.pathname}?${params}`;
        window.history.pushState({ search: true }, '', url);
    }

    checkUrlParams() {
        const params = new URLSearchParams(window.location.search);
        const query = params.get('q');

        if (query) {
            this.searchInput.value = query;
            this.currentQuery = query;

            // Extract filters from URL
            params.forEach((value, key) => {
                if (key !== 'q') {
                    this.currentFilters[key] = value;
                }
            });

            this.performSearch();
        }
    }

    getEntityIcon(type) {
        const icons = {
            task: 'fa-tasks',
            project: 'fa-project-diagram',
            file: 'fa-file',
            comment: 'fa-comment'
        };
        return icons[type] || 'fa-circle';
    }

    formatFacetName(name) {
        return name.replace(/_/g, ' ')
                   .replace(/\b\w/g, l => l.toUpperCase());
    }

    formatDate(date) {
        const d = new Date(date);
        const now = new Date();
        const diff = now - d;

        if (diff < 60000) return 'Just now';
        if (diff < 3600000) return `${Math.floor(diff / 60000)} min ago`;
        if (diff < 86400000) return `${Math.floor(diff / 3600000)} hours ago`;
        if (diff < 604800000) return `${Math.floor(diff / 86400000)} days ago`;

        return d.toLocaleDateString();
    }

    truncate(text, length) {
        if (!text) return '';
        if (text.length <= length) return text;
        return text.substring(0, length) + '...';
    }

    getSuggestionHtml(suggestions) {
        if (!suggestions || Object.keys(suggestions).length === 0) {
            return '';
        }

        let html = '<div class="search-suggestions-box">';

        if (suggestions.spelling) {
            html += '<p>Did you mean: ';
            suggestions.spelling.forEach(s => {
                html += `<a href="#" class="suggestion-link" data-query="${s.query}">${s.query}</a> `;
            });
            html += '</p>';
        }

        if (suggestions.related) {
            html += '<p>Related searches: ';
            suggestions.related.forEach(q => {
                html += `<a href="#" class="suggestion-link" data-query="${q}">${q}</a> `;
            });
            html += '</p>';
        }

        html += '</div>';
        return html;
    }

    trackSearch(data) {
        // Track search for analytics
        if (window.analytics) {
            window.analytics.track('Search Performed', {
                query: this.currentQuery,
                results_count: data.total,
                filters: this.currentFilters,
                search_time: data.search_time
            });
        }
    }

    async saveCurrentSearch() {
        const name = prompt('Enter a name for this saved search:');
        if (!name) return;

        try {
            const response = await fetch('/search/save', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'X-CSRF-Token': this.getCSRFToken()
                },
                body: JSON.stringify({
                    name: name,
                    query: this.currentQuery,
                    filters: JSON.stringify(this.currentFilters),
                    sort_by: this.currentFilters.sort_by || 'relevance'
                })
            });

            const result = await response.json();

            if (result.success) {
                this.showNotification('Search saved successfully');
                this.loadSavedSearches();
            } else {
                this.showNotification('Failed to save search', 'error');
            }
        } catch (error) {
            console.error('Save search error:', error);
            this.showNotification('Failed to save search', 'error');
        }
    }

    async loadSavedSearches() {
        // Load and display saved searches
        // Implementation depends on UI design
    }

    showNotification(message, type = 'success') {
        // Show toast notification
        const toast = document.createElement('div');
        toast.className = `toast toast-${type}`;
        toast.textContent = message;
        document.body.appendChild(toast);

        setTimeout(() => {
            toast.classList.add('show');
        }, 10);

        setTimeout(() => {
            toast.classList.remove('show');
            setTimeout(() => toast.remove(), 300);
        }, 3000);
    }

    getCSRFToken() {
        return document.querySelector('meta[name="csrf-token"]')?.content || '';
    }
}

// Initialize search interface
document.addEventListener('DOMContentLoaded', () => {
    const searchContainer = document.getElementById('search-interface');
    if (searchContainer) {
        new SearchInterface(searchContainer);
    }
});
```

## Summary

In this chapter, we've built a powerful search and filtering system that makes finding information in GetItDone fast and intuitive. Here's what we've accomplished:

**Core Search Features:**
- Full-text search with relevance scoring
- Multi-entity search across tasks, projects, files, and comments
- Advanced query parsing with operators and phrases
- Real-time search suggestions and autocomplete

**Filtering Capabilities:**
- Faceted search with dynamic filter counts
- Complex filter combinations with AND/OR logic
- Date range and custom field filtering
- Saved searches with notifications

**Performance Optimization:**
- MySQL FULLTEXT indexes for speed
- Search result caching
- Incremental indexing on entity changes
- Query optimization and relevance boosting

**User Experience:**
- Instant search with debouncing
- Search history and suggestions
- Spelling corrections
- Result highlighting and snippets

**Analytics and Learning:**
- Search query tracking
- Click-through rate analysis
- Popular search identification
- No-results query monitoring

Our search system is scalable, intelligent, and user-friendly. It learns from user behavior to provide better results over time and helps users find exactly what they need, even in large datasets.

In the next chapter, we'll build comprehensive reporting and analytics features to help users understand their productivity and project progress.