# Chapter 37: Code Quality and Standards

Code quality isn't just about making code that works—it's about creating code that's maintainable, readable, and robust enough to evolve with your application's needs. High-quality code reduces bugs, speeds up development, and makes collaboration easier.

This chapter explores comprehensive code quality practices, from coding standards and static analysis to automated quality gates and continuous improvement processes. We'll implement these practices in our GetItDone application to ensure consistent, high-quality code across the entire codebase.

## PHP Coding Standards and PSR

PSR (PHP Standards Recommendations) provides a common set of coding standards that improve code consistency and interoperability.

### Code Standards Enforcement Service

```php
<?php
// app/Services/CodeStandardsService.php

namespace App\Services;

use PhpParser\Parser;
use PhpParser\ParserFactory;
use PhpParser\NodeTraverser;
use PhpParser\PrettyPrinter;

class CodeStandardsService
{
    private Parser $parser;
    private array $violations = [];
    private array $metrics = [];
    private array $config;

    public function __construct()
    {
        $this->parser = (new ParserFactory())->create(ParserFactory::PREFER_PHP7);
        $this->loadConfiguration();
    }

    /**
     * Analyze code for PSR compliance
     */
    public function analyzeCode(string $filePath): array
    {
        $code = file_get_contents($filePath);
        $this->violations = [];
        $this->metrics = [];

        try {
            // Parse PHP code into AST
            $ast = $this->parser->parse($code);

            // Run various checks
            $this->checkPSR1Compliance($ast, $code);
            $this->checkPSR2Compliance($ast, $code);
            $this->checkPSR4Compliance($filePath, $ast);
            $this->checkPSR12Compliance($ast, $code);

            // Additional quality checks
            $this->checkComplexity($ast);
            $this->checkNamingConventions($ast);
            $this->checkDocumentation($ast);
            $this->checkCodeSmells($ast);

            // Calculate code metrics
            $this->calculateMetrics($ast, $code);

        } catch (\Exception $e) {
            $this->addViolation('parse_error', 0, "Failed to parse file: " . $e->getMessage());
        }

        return [
            'file' => $filePath,
            'violations' => $this->violations,
            'metrics' => $this->metrics,
            'score' => $this->calculateQualityScore()
        ];
    }

    /**
     * Check PSR-1 Basic Coding Standard
     */
    private function checkPSR1Compliance($ast, string $code): void
    {
        // Check PHP tags
        if (!str_starts_with($code, '<?php')) {
            $this->addViolation('PSR1', 1, 'Files MUST use only <?php tags');
        }

        // Check for side effects
        $hasDeclarations = false;
        $hasSideEffects = false;

        foreach ($ast as $node) {
            if ($node instanceof \PhpParser\Node\Stmt\Class_ ||
                $node instanceof \PhpParser\Node\Stmt\Function_ ||
                $node instanceof \PhpParser\Node\Stmt\Interface_ ||
                $node instanceof \PhpParser\Node\Stmt\Trait_) {
                $hasDeclarations = true;
            } elseif (!($node instanceof \PhpParser\Node\Stmt\Namespace_) &&
                      !($node instanceof \PhpParser\Node\Stmt\Use_)) {
                $hasSideEffects = true;
            }
        }

        if ($hasDeclarations && $hasSideEffects) {
            $this->addViolation('PSR1', 0, 'Files SHOULD declare symbols OR execute logic, not both');
        }

        // Check class naming
        $this->traverseAst($ast, function($node) {
            if ($node instanceof \PhpParser\Node\Stmt\Class_) {
                if (!preg_match('/^[A-Z][a-zA-Z0-9]*$/', $node->name->toString())) {
                    $this->addViolation('PSR1', $node->getLine(),
                        "Class names MUST be declared in StudlyCaps: {$node->name}");
                }
            }
        });

        // Check method naming
        $this->traverseAst($ast, function($node) {
            if ($node instanceof \PhpParser\Node\Stmt\ClassMethod) {
                if (!preg_match('/^[a-z][a-zA-Z0-9]*$/', $node->name->toString())) {
                    $this->addViolation('PSR1', $node->getLine(),
                        "Method names MUST be declared in camelCase: {$node->name}");
                }
            }
        });
    }

    /**
     * Check PSR-2 Coding Style Guide
     */
    private function checkPSR2Compliance($ast, string $code): void
    {
        $lines = explode("\n", $code);

        // Check line endings
        if (strpos($code, "\r\n") !== false) {
            $this->addViolation('PSR2', 0, 'Files MUST use Unix LF line endings');
        }

        // Check line length
        foreach ($lines as $lineNumber => $line) {
            if (strlen($line) > 120) {
                $this->addViolation('PSR2', $lineNumber + 1,
                    'Lines SHOULD be 80 characters or less; soft limit is 120');
            }
        }

        // Check indentation
        foreach ($lines as $lineNumber => $line) {
            if (preg_match('/^\t/', $line)) {
                $this->addViolation('PSR2', $lineNumber + 1,
                    'Code MUST use 4 spaces for indenting, not tabs');
            }
        }

        // Check blank lines after namespace and use declarations
        $this->checkBlankLineRules($ast, $lines);

        // Check opening braces for classes and methods
        $this->traverseAst($ast, function($node) use ($lines) {
            if ($node instanceof \PhpParser\Node\Stmt\Class_ ||
                $node instanceof \PhpParser\Node\Stmt\ClassMethod) {
                $line = $lines[$node->getLine() - 1] ?? '';
                if (strpos($line, '{') !== false && $node instanceof \PhpParser\Node\Stmt\Class_) {
                    $this->addViolation('PSR2', $node->getLine(),
                        'Opening brace for classes MUST go on the next line');
                }
            }
        });

        // Check control structure formatting
        $this->checkControlStructures($ast, $code);
    }

    /**
     * Check PSR-4 Autoloading Standard
     */
    private function checkPSR4Compliance(string $filePath, $ast): void
    {
        $namespace = null;
        $className = null;

        foreach ($ast as $node) {
            if ($node instanceof \PhpParser\Node\Stmt\Namespace_) {
                $namespace = $node->name->toString();
            } elseif ($node instanceof \PhpParser\Node\Stmt\Class_) {
                $className = $node->name->toString();
            }
        }

        if ($namespace && $className) {
            // Check if file path matches namespace
            $expectedPath = str_replace('\\', '/', $namespace) . '/' . $className . '.php';

            if (!str_ends_with($filePath, $expectedPath)) {
                $this->addViolation('PSR4', 0,
                    "File path doesn't match PSR-4 autoloading standard. Expected: {$expectedPath}");
            }
        }
    }

    /**
     * Check PSR-12 Extended Coding Style
     */
    private function checkPSR12Compliance($ast, string $code): void
    {
        // Check declare statements
        $this->traverseAst($ast, function($node) {
            if ($node instanceof \PhpParser\Node\Stmt\Declare_) {
                $line = $node->getLine();
                // Check formatting of declare statements
                foreach ($node->declares as $declare) {
                    if ($declare->key->name === 'strict_types') {
                        if ($line !== 1 && $line !== 3) { // Allow after <?php or namespace
                            $this->addViolation('PSR12', $line,
                                'declare(strict_types=1) must be at the top of the file');
                        }
                    }
                }
            }
        });

        // Check use statements ordering
        $this->checkUseStatementOrdering($ast);

        // Check visibility modifiers
        $this->traverseAst($ast, function($node) {
            if ($node instanceof \PhpParser\Node\Stmt\ClassMethod) {
                if (!($node->flags & \PhpParser\Node\Stmt\Class_::MODIFIER_PUBLIC) &&
                    !($node->flags & \PhpParser\Node\Stmt\Class_::MODIFIER_PROTECTED) &&
                    !($node->flags & \PhpParser\Node\Stmt\Class_::MODIFIER_PRIVATE)) {
                    $this->addViolation('PSR12', $node->getLine(),
                        "Visibility MUST be declared on all methods: {$node->name}");
                }
            }

            if ($node instanceof \PhpParser\Node\Stmt\Property) {
                if (!($node->flags & \PhpParser\Node\Stmt\Class_::MODIFIER_PUBLIC) &&
                    !($node->flags & \PhpParser\Node\Stmt\Class_::MODIFIER_PROTECTED) &&
                    !($node->flags & \PhpParser\Node\Stmt\Class_::MODIFIER_PRIVATE)) {
                    $this->addViolation('PSR12', $node->getLine(),
                        'Visibility MUST be declared on all properties');
                }
            }
        });
    }

    /**
     * Check code complexity
     */
    private function checkComplexity($ast): void
    {
        $this->traverseAst($ast, function($node) {
            if ($node instanceof \PhpParser\Node\Stmt\ClassMethod) {
                $complexity = $this->calculateCyclomaticComplexity($node);

                if ($complexity > 10) {
                    $this->addViolation('complexity', $node->getLine(),
                        "Method {$node->name} has cyclomatic complexity of {$complexity} (max: 10)");
                }

                $this->metrics['methods'][] = [
                    'name' => $node->name->toString(),
                    'complexity' => $complexity,
                    'lines' => $this->countLines($node)
                ];
            }
        });
    }

    /**
     * Calculate cyclomatic complexity
     */
    private function calculateCyclomaticComplexity($node): int
    {
        $complexity = 1; // Base complexity

        $this->traverseAst([$node], function($subNode) use (&$complexity) {
            // Each decision point increases complexity
            if ($subNode instanceof \PhpParser\Node\Stmt\If_ ||
                $subNode instanceof \PhpParser\Node\Stmt\ElseIf_ ||
                $subNode instanceof \PhpParser\Node\Stmt\For_ ||
                $subNode instanceof \PhpParser\Node\Stmt\Foreach_ ||
                $subNode instanceof \PhpParser\Node\Stmt\While_ ||
                $subNode instanceof \PhpParser\Node\Stmt\Do_ ||
                $subNode instanceof \PhpParser\Node\Stmt\Case_ ||
                $subNode instanceof \PhpParser\Node\Stmt\Catch_ ||
                $subNode instanceof \PhpParser\Node\Expr\BooleanAnd ||
                $subNode instanceof \PhpParser\Node\Expr\BooleanOr ||
                $subNode instanceof \PhpParser\Node\Expr\Ternary) {
                $complexity++;
            }
        });

        return $complexity;
    }

    /**
     * Check naming conventions
     */
    private function checkNamingConventions($ast): void
    {
        // Check constant naming
        $this->traverseAst($ast, function($node) {
            if ($node instanceof \PhpParser\Node\Const_) {
                if (!preg_match('/^[A-Z][A-Z0-9_]*$/', $node->name->toString())) {
                    $this->addViolation('naming', $node->getLine(),
                        "Constants MUST be all uppercase with underscores: {$node->name}");
                }
            }
        });

        // Check variable naming
        $this->traverseAst($ast, function($node) {
            if ($node instanceof \PhpParser\Node\Expr\Variable && is_string($node->name)) {
                if (!preg_match('/^[a-z][a-zA-Z0-9]*$/', $node->name) &&
                    !in_array($node->name, ['_GET', '_POST', '_SESSION', '_COOKIE', '_SERVER'])) {
                    $this->addViolation('naming', $node->getLine(),
                        "Variables SHOULD be in camelCase: {$node->name}");
                }
            }
        });
    }

    /**
     * Check documentation
     */
    private function checkDocumentation($ast): void
    {
        $this->traverseAst($ast, function($node) {
            if ($node instanceof \PhpParser\Node\Stmt\Class_) {
                if (!$node->getDocComment()) {
                    $this->addViolation('documentation', $node->getLine(),
                        "Class {$node->name} is missing documentation");
                }
            }

            if ($node instanceof \PhpParser\Node\Stmt\ClassMethod) {
                if ($node->isPublic() && !$node->getDocComment()) {
                    $this->addViolation('documentation', $node->getLine(),
                        "Public method {$node->name} is missing documentation");
                }
            }
        });
    }

    /**
     * Check for code smells
     */
    private function checkCodeSmells($ast): void
    {
        $this->traverseAst($ast, function($node) {
            // Check for long methods
            if ($node instanceof \PhpParser\Node\Stmt\ClassMethod) {
                $lines = $this->countLines($node);
                if ($lines > 50) {
                    $this->addViolation('code_smell', $node->getLine(),
                        "Method {$node->name} is too long ({$lines} lines, max: 50)");
                }

                // Check for too many parameters
                $paramCount = count($node->params);
                if ($paramCount > 5) {
                    $this->addViolation('code_smell', $node->getLine(),
                        "Method {$node->name} has too many parameters ({$paramCount}, max: 5)");
                }
            }

            // Check for large classes
            if ($node instanceof \PhpParser\Node\Stmt\Class_) {
                $methodCount = 0;
                foreach ($node->stmts as $stmt) {
                    if ($stmt instanceof \PhpParser\Node\Stmt\ClassMethod) {
                        $methodCount++;
                    }
                }

                if ($methodCount > 20) {
                    $this->addViolation('code_smell', $node->getLine(),
                        "Class {$node->name} has too many methods ({$methodCount}, max: 20)");
                }
            }

            // Check for duplicate code (simplified)
            if ($node instanceof \PhpParser\Node\Stmt\If_) {
                $this->checkDuplicateCode($node);
            }

            // Check for dead code
            if ($node instanceof \PhpParser\Node\Stmt\Return_) {
                $this->checkDeadCode($node);
            }
        });
    }

    /**
     * Calculate code metrics
     */
    private function calculateMetrics($ast, string $code): void
    {
        $this->metrics['loc'] = count(explode("\n", $code));
        $this->metrics['lloc'] = $this->countLogicalLines($code);
        $this->metrics['classes'] = 0;
        $this->metrics['methods'] = [];
        $this->metrics['complexity_total'] = 0;

        $this->traverseAst($ast, function($node) {
            if ($node instanceof \PhpParser\Node\Stmt\Class_) {
                $this->metrics['classes']++;
            }
        });

        // Calculate average complexity
        if (!empty($this->metrics['methods'])) {
            $totalComplexity = array_sum(array_column($this->metrics['methods'], 'complexity'));
            $this->metrics['complexity_average'] = $totalComplexity / count($this->metrics['methods']);
            $this->metrics['complexity_total'] = $totalComplexity;
        }

        // Maintainability Index
        $this->metrics['maintainability_index'] = $this->calculateMaintainabilityIndex();
    }

    /**
     * Calculate Maintainability Index
     */
    private function calculateMaintainabilityIndex(): float
    {
        $loc = $this->metrics['loc'] ?? 1;
        $complexity = $this->metrics['complexity_total'] ?? 1;
        $violations = count($this->violations);

        // Simplified MI calculation
        $mi = 171 - 5.2 * log($loc) - 0.23 * $complexity - 16.2 * log($violations + 1);

        return max(0, min(100, $mi));
    }

    /**
     * Auto-fix common issues
     */
    public function autoFix(string $filePath): array
    {
        $code = file_get_contents($filePath);
        $originalCode = $code;
        $fixes = [];

        try {
            $ast = $this->parser->parse($code);

            // Apply fixes
            $ast = $this->fixIndentation($ast);
            $ast = $this->fixLineEndings($ast);
            $ast = $this->fixBracePositions($ast);
            $ast = $this->fixSpacing($ast);
            $ast = $this->fixImportOrder($ast);

            // Generate fixed code
            $prettyPrinter = new PrettyPrinter\Standard();
            $fixedCode = $prettyPrinter->prettyPrintFile($ast);

            if ($fixedCode !== $originalCode) {
                file_put_contents($filePath, $fixedCode);
                $fixes[] = "Fixed code formatting issues";
            }

        } catch (\Exception $e) {
            $fixes[] = "Failed to auto-fix: " . $e->getMessage();
        }

        return [
            'file' => $filePath,
            'fixes' => $fixes,
            'modified' => $fixedCode !== $originalCode
        ];
    }

    // Helper methods

    private function traverseAst($ast, callable $callback): void
    {
        $traverser = new NodeTraverser();
        $traverser->addVisitor(new class($callback) extends \PhpParser\NodeVisitorAbstract {
            private $callback;

            public function __construct($callback) {
                $this->callback = $callback;
            }

            public function enterNode(\PhpParser\Node $node) {
                ($this->callback)($node);
            }
        });
        $traverser->traverse($ast);
    }

    private function addViolation(string $type, int $line, string $message): void
    {
        $this->violations[] = [
            'type' => $type,
            'line' => $line,
            'message' => $message,
            'severity' => $this->getSeverity($type)
        ];
    }

    private function getSeverity(string $type): string
    {
        return match ($type) {
            'parse_error' => 'error',
            'PSR1', 'PSR2', 'PSR4', 'PSR12' => 'warning',
            'complexity' => 'error',
            'code_smell' => 'warning',
            'documentation' => 'info',
            default => 'info'
        };
    }

    private function calculateQualityScore(): int
    {
        $score = 100;

        foreach ($this->violations as $violation) {
            $score -= match ($violation['severity']) {
                'error' => 10,
                'warning' => 5,
                'info' => 2,
                default => 0
            };
        }

        // Factor in metrics
        if (isset($this->metrics['complexity_average']) && $this->metrics['complexity_average'] > 5) {
            $score -= ($this->metrics['complexity_average'] - 5) * 2;
        }

        return max(0, $score);
    }

    private function countLines($node): int
    {
        if (!$node instanceof \PhpParser\Node) {
            return 0;
        }

        return $node->getEndLine() - $node->getStartLine() + 1;
    }

    private function countLogicalLines(string $code): int
    {
        $lines = explode("\n", $code);
        $logicalLines = 0;

        foreach ($lines as $line) {
            $trimmed = trim($line);
            if ($trimmed && !str_starts_with($trimmed, '//') && !str_starts_with($trimmed, '#')) {
                $logicalLines++;
            }
        }

        return $logicalLines;
    }

    private function loadConfiguration(): void
    {
        $this->config = [
            'max_line_length' => 120,
            'max_method_length' => 50,
            'max_complexity' => 10,
            'max_parameters' => 5,
            'max_class_methods' => 20,
            'require_documentation' => true,
            'indent_size' => 4,
            'indent_style' => 'space'
        ];
    }

    private function checkBlankLineRules($ast, array $lines): void
    {
        // Implementation for checking blank line requirements
    }

    private function checkControlStructures($ast, string $code): void
    {
        // Implementation for checking control structure formatting
    }

    private function checkUseStatementOrdering($ast): void
    {
        // Implementation for checking use statement ordering
    }

    private function checkDuplicateCode($node): void
    {
        // Implementation for detecting duplicate code
    }

    private function checkDeadCode($node): void
    {
        // Implementation for detecting dead code
    }

    private function fixIndentation($ast)
    {
        // Implementation for fixing indentation
        return $ast;
    }

    private function fixLineEndings($ast)
    {
        // Implementation for fixing line endings
        return $ast;
    }

    private function fixBracePositions($ast)
    {
        // Implementation for fixing brace positions
        return $ast;
    }

    private function fixSpacing($ast)
    {
        // Implementation for fixing spacing
        return $ast;
    }

    private function fixImportOrder($ast)
    {
        // Implementation for fixing import order
        return $ast;
    }
}
```

## Static Analysis and Type Checking

Static analysis tools help catch bugs and improve code quality without running the code.

### Static Analysis Service

```php
<?php
// app/Services/StaticAnalysisService.php

namespace App\Services;

class StaticAnalysisService
{
    private array $analyzers = [];
    private array $results = [];
    private array $config;

    public function __construct()
    {
        $this->initializeAnalyzers();
        $this->loadConfiguration();
    }

    /**
     * Run comprehensive static analysis
     */
    public function analyzeProject(string $projectPath): array
    {
        $this->results = [
            'summary' => [],
            'files' => [],
            'issues' => [],
            'metrics' => []
        ];

        // Discover PHP files
        $files = $this->discoverPhpFiles($projectPath);

        foreach ($files as $file) {
            $this->analyzeFile($file);
        }

        // Generate summary
        $this->generateSummary();

        return $this->results;
    }

    /**
     * Analyze single file
     */
    private function analyzeFile(string $filePath): void
    {
        $fileResults = [
            'file' => $filePath,
            'issues' => [],
            'metrics' => []
        ];

        // Run each analyzer
        foreach ($this->analyzers as $analyzerName => $analyzer) {
            try {
                $analyzerResults = $analyzer->analyze($filePath);
                $fileResults['issues'] = array_merge($fileResults['issues'], $analyzerResults['issues'] ?? []);
                $fileResults['metrics'][$analyzerName] = $analyzerResults['metrics'] ?? [];
            } catch (\Exception $e) {
                $fileResults['issues'][] = [
                    'type' => 'analyzer_error',
                    'analyzer' => $analyzerName,
                    'message' => $e->getMessage(),
                    'severity' => 'error'
                ];
            }
        }

        $this->results['files'][] = $fileResults;
        $this->results['issues'] = array_merge($this->results['issues'], $fileResults['issues']);
    }

    /**
     * Initialize analyzers
     */
    private function initializeAnalyzers(): void
    {
        $this->analyzers = [
            'type_checker' => new TypeChecker(),
            'security_analyzer' => new SecurityAnalyzer(),
            'dependency_analyzer' => new DependencyAnalyzer(),
            'unused_code_detector' => new UnusedCodeDetector(),
            'compatibility_checker' => new CompatibilityChecker()
        ];
    }

    /**
     * Generate analysis summary
     */
    private function generateSummary(): void
    {
        $this->results['summary'] = [
            'total_files' => count($this->results['files']),
            'total_issues' => count($this->results['issues']),
            'issues_by_severity' => $this->groupIssuesBySeverity(),
            'issues_by_type' => $this->groupIssuesByType(),
            'quality_score' => $this->calculateQualityScore(),
            'recommendations' => $this->generateRecommendations()
        ];
    }

    private function groupIssuesBySeverity(): array
    {
        $grouped = [];
        foreach ($this->results['issues'] as $issue) {
            $severity = $issue['severity'] ?? 'info';
            $grouped[$severity] = ($grouped[$severity] ?? 0) + 1;
        }
        return $grouped;
    }

    private function groupIssuesByType(): array
    {
        $grouped = [];
        foreach ($this->results['issues'] as $issue) {
            $type = $issue['type'] ?? 'unknown';
            $grouped[$type] = ($grouped[$type] ?? 0) + 1;
        }
        return $grouped;
    }

    private function calculateQualityScore(): int
    {
        $score = 100;
        $issues = $this->results['summary']['issues_by_severity'] ?? [];

        $score -= ($issues['error'] ?? 0) * 10;
        $score -= ($issues['warning'] ?? 0) * 5;
        $score -= ($issues['info'] ?? 0) * 1;

        return max(0, $score);
    }

    private function generateRecommendations(): array
    {
        $recommendations = [];
        $issues = $this->results['summary']['issues_by_type'] ?? [];

        if (($issues['type_error'] ?? 0) > 5) {
            $recommendations[] = 'Consider using strict types and better type hints';
        }

        if (($issues['security'] ?? 0) > 0) {
            $recommendations[] = 'Address security issues immediately';
        }

        if (($issues['unused_code'] ?? 0) > 10) {
            $recommendations[] = 'Remove unused code to improve maintainability';
        }

        return $recommendations;
    }

    private function discoverPhpFiles(string $path): array
    {
        $files = [];
        $iterator = new \RecursiveIteratorIterator(
            new \RecursiveDirectoryIterator($path)
        );

        foreach ($iterator as $file) {
            if ($file->isFile() && $file->getExtension() === 'php') {
                $files[] = $file->getPathname();
            }
        }

        return $files;
    }

    private function loadConfiguration(): void
    {
        $this->config = [
            'exclude_paths' => ['vendor', 'node_modules', 'tests'],
            'max_issues' => 1000,
            'fail_on_error' => true
        ];
    }
}

/**
 * Type Checker Analyzer
 */
class TypeChecker
{
    public function analyze(string $filePath): array
    {
        $issues = [];
        $code = file_get_contents($filePath);

        // Check for strict types declaration
        if (!str_contains($code, 'declare(strict_types=1)')) {
            $issues[] = [
                'type' => 'strict_types',
                'line' => 1,
                'message' => 'Missing strict types declaration',
                'severity' => 'warning'
            ];
        }

        // Parse and analyze types
        $parser = (new \PhpParser\ParserFactory())->create(\PhpParser\ParserFactory::PREFER_PHP7);

        try {
            $ast = $parser->parse($code);
            $this->analyzeTypes($ast, $issues);
        } catch (\Exception $e) {
            // Parse error
        }

        return ['issues' => $issues];
    }

    private function analyzeTypes($ast, &$issues): void
    {
        $traverser = new \PhpParser\NodeTraverser();
        $traverser->addVisitor(new class(&$issues) extends \PhpParser\NodeVisitorAbstract {
            private $issues;

            public function __construct(&$issues) {
                $this->issues = &$issues;
            }

            public function enterNode(\PhpParser\Node $node) {
                // Check for missing return types
                if ($node instanceof \PhpParser\Node\Stmt\ClassMethod && !$node->returnType) {
                    $this->issues[] = [
                        'type' => 'missing_return_type',
                        'line' => $node->getLine(),
                        'message' => "Method {$node->name} is missing return type",
                        'severity' => 'warning'
                    ];
                }

                // Check for missing parameter types
                if ($node instanceof \PhpParser\Node\Param && !$node->type) {
                    $this->issues[] = [
                        'type' => 'missing_param_type',
                        'line' => $node->getLine(),
                        'message' => "Parameter {$node->var->name} is missing type hint",
                        'severity' => 'warning'
                    ];
                }
            }
        });

        $traverser->traverse($ast);
    }
}

/**
 * Security Analyzer
 */
class SecurityAnalyzer
{
    private array $dangerousFunctions = [
        'eval', 'exec', 'system', 'shell_exec', 'passthru',
        'create_function', 'include', 'require', 'file_get_contents',
        'file_put_contents', 'fopen', 'readfile'
    ];

    public function analyze(string $filePath): array
    {
        $issues = [];
        $code = file_get_contents($filePath);
        $lines = explode("\n", $code);

        // Check for dangerous functions
        foreach ($lines as $lineNum => $line) {
            foreach ($this->dangerousFunctions as $func) {
                if (preg_match("/\b{$func}\s*\(/", $line)) {
                    $issues[] = [
                        'type' => 'security',
                        'line' => $lineNum + 1,
                        'message' => "Potentially dangerous function: {$func}",
                        'severity' => 'warning'
                    ];
                }
            }

            // Check for SQL injection vulnerabilities
            if (preg_match('/\$_(GET|POST|REQUEST|COOKIE)\[.*?\]/', $line) &&
                preg_match('/(SELECT|INSERT|UPDATE|DELETE|FROM|WHERE)/i', $line)) {
                $issues[] = [
                    'type' => 'security',
                    'line' => $lineNum + 1,
                    'message' => 'Potential SQL injection vulnerability',
                    'severity' => 'error'
                ];
            }

            // Check for XSS vulnerabilities
            if (preg_match('/echo\s+\$_(GET|POST|REQUEST|COOKIE)\[/', $line)) {
                $issues[] = [
                    'type' => 'security',
                    'line' => $lineNum + 1,
                    'message' => 'Potential XSS vulnerability - unescaped output',
                    'severity' => 'error'
                ];
            }
        }

        return ['issues' => $issues];
    }
}

/**
 * Dependency Analyzer
 */
class DependencyAnalyzer
{
    public function analyze(string $filePath): array
    {
        $issues = [];
        $metrics = [
            'dependencies' => [],
            'coupling' => 0
        ];

        $parser = (new \PhpParser\ParserFactory())->create(\PhpParser\ParserFactory::PREFER_PHP7);
        $code = file_get_contents($filePath);

        try {
            $ast = $parser->parse($code);
            $this->analyzeDependencies($ast, $issues, $metrics);
        } catch (\Exception $e) {
            // Parse error
        }

        return ['issues' => $issues, 'metrics' => $metrics];
    }

    private function analyzeDependencies($ast, &$issues, &$metrics): void
    {
        $traverser = new \PhpParser\NodeTraverser();
        $traverser->addVisitor(new class(&$issues, &$metrics) extends \PhpParser\NodeVisitorAbstract {
            private $issues;
            private $metrics;
            private $currentClass = null;

            public function __construct(&$issues, &$metrics) {
                $this->issues = &$issues;
                $this->metrics = &$metrics;
            }

            public function enterNode(\PhpParser\Node $node) {
                if ($node instanceof \PhpParser\Node\Stmt\Class_) {
                    $this->currentClass = $node->name->toString();
                }

                // Track use statements
                if ($node instanceof \PhpParser\Node\Stmt\Use_) {
                    foreach ($node->uses as $use) {
                        $this->metrics['dependencies'][] = $use->name->toString();
                    }
                }

                // Check for high coupling
                if ($node instanceof \PhpParser\Node\Stmt\Class_) {
                    $constructorParams = 0;
                    foreach ($node->stmts as $stmt) {
                        if ($stmt instanceof \PhpParser\Node\Stmt\ClassMethod &&
                            $stmt->name->toString() === '__construct') {
                            $constructorParams = count($stmt->params);
                        }
                    }

                    if ($constructorParams > 5) {
                        $this->issues[] = [
                            'type' => 'high_coupling',
                            'line' => $node->getLine(),
                            'message' => "Class {$node->name} has high coupling ({$constructorParams} dependencies)",
                            'severity' => 'warning'
                        ];
                    }
                }
            }
        });

        $traverser->traverse($ast);

        $metrics['coupling'] = count($metrics['dependencies']);
    }
}

/**
 * Unused Code Detector
 */
class UnusedCodeDetector
{
    public function analyze(string $filePath): array
    {
        $issues = [];
        $parser = (new \PhpParser\ParserFactory())->create(\PhpParser\ParserFactory::PREFER_PHP7);
        $code = file_get_contents($filePath);

        try {
            $ast = $parser->parse($code);
            $this->detectUnusedCode($ast, $issues);
        } catch (\Exception $e) {
            // Parse error
        }

        return ['issues' => $issues];
    }

    private function detectUnusedCode($ast, &$issues): void
    {
        $declaredMethods = [];
        $calledMethods = [];
        $declaredVariables = [];
        $usedVariables = [];

        $traverser = new \PhpParser\NodeTraverser();
        $traverser->addVisitor(new class(&$declaredMethods, &$calledMethods, &$declaredVariables, &$usedVariables)
            extends \PhpParser\NodeVisitorAbstract {

            private $declaredMethods;
            private $calledMethods;
            private $declaredVariables;
            private $usedVariables;

            public function __construct(&$dm, &$cm, &$dv, &$uv) {
                $this->declaredMethods = &$dm;
                $this->calledMethods = &$cm;
                $this->declaredVariables = &$dv;
                $this->usedVariables = &$uv;
            }

            public function enterNode(\PhpParser\Node $node) {
                // Track method declarations
                if ($node instanceof \PhpParser\Node\Stmt\ClassMethod) {
                    $this->declaredMethods[$node->name->toString()] = $node->getLine();
                }

                // Track method calls
                if ($node instanceof \PhpParser\Node\Expr\MethodCall &&
                    $node->name instanceof \PhpParser\Node\Identifier) {
                    $this->calledMethods[] = $node->name->toString();
                }

                // Track variable assignments
                if ($node instanceof \PhpParser\Node\Expr\Assign &&
                    $node->var instanceof \PhpParser\Node\Expr\Variable &&
                    is_string($node->var->name)) {
                    $this->declaredVariables[$node->var->name] = $node->getLine();
                }

                // Track variable usage
                if ($node instanceof \PhpParser\Node\Expr\Variable &&
                    is_string($node->name) &&
                    !isset($this->declaredVariables[$node->name])) {
                    $this->usedVariables[] = $node->name;
                }
            }
        });

        $traverser->traverse($ast);

        // Find unused private methods
        foreach ($declaredMethods as $method => $line) {
            if (!in_array($method, $calledMethods) &&
                !in_array($method, ['__construct', '__destruct'])) {
                $issues[] = [
                    'type' => 'unused_code',
                    'line' => $line,
                    'message' => "Potentially unused method: {$method}",
                    'severity' => 'info'
                ];
            }
        }

        // Find unused variables
        foreach ($declaredVariables as $var => $line) {
            if (!in_array($var, $usedVariables)) {
                $issues[] = [
                    'type' => 'unused_code',
                    'line' => $line,
                    'message' => "Unused variable: \${$var}",
                    'severity' => 'info'
                ];
            }
        }
    }
}

/**
 * PHP Compatibility Checker
 */
class CompatibilityChecker
{
    private array $phpVersionFeatures = [
        '7.4' => ['typed_properties', 'arrow_functions', 'null_coalescing_assignment'],
        '8.0' => ['named_arguments', 'attributes', 'match_expression', 'nullsafe_operator'],
        '8.1' => ['enums', 'readonly_properties', 'fibers'],
        '8.2' => ['readonly_classes', 'true_type', 'false_type']
    ];

    public function analyze(string $filePath): array
    {
        $issues = [];
        $code = file_get_contents($filePath);

        // Check PHP version requirements
        $requiredVersion = $this->detectRequiredPhpVersion($code);

        if ($requiredVersion) {
            $issues[] = [
                'type' => 'compatibility',
                'line' => 0,
                'message' => "Requires PHP {$requiredVersion} or higher",
                'severity' => 'info'
            ];
        }

        return ['issues' => $issues];
    }

    private function detectRequiredPhpVersion(string $code): ?string
    {
        $requiredVersion = '7.4'; // Minimum

        // Check for PHP 8.0 features
        if (preg_match('/#\[/', $code)) { // Attributes
            $requiredVersion = '8.0';
        }
        if (preg_match('/\?->/', $code)) { // Nullsafe operator
            $requiredVersion = '8.0';
        }
        if (preg_match('/\bmatch\s*\(/', $code)) { // Match expression
            $requiredVersion = '8.0';
        }

        // Check for PHP 8.1 features
        if (preg_match('/\benum\s+\w+/', $code)) { // Enums
            $requiredVersion = '8.1';
        }
        if (preg_match('/\breadonly\s+(public|protected|private)/', $code)) { // Readonly properties
            $requiredVersion = '8.1';
        }

        // Check for PHP 8.2 features
        if (preg_match('/\breadonly\s+class/', $code)) { // Readonly classes
            $requiredVersion = '8.2';
        }

        return $requiredVersion;
    }
}
```

## Code Review Automation

Automated code review helps maintain quality standards consistently across the team.

### Code Review Service

```php
<?php
// app/Services/CodeReviewService.php

namespace App\Services;

class CodeReviewService
{
    private $gitService;
    private $analysisService;
    private $standardsService;
    private array $reviewers = [];
    private array $rules = [];

    public function __construct()
    {
        $this->gitService = new GitService();
        $this->analysisService = new StaticAnalysisService();
        $this->standardsService = new CodeStandardsService();
        $this->loadReviewRules();
    }

    /**
     * Review pull request
     */
    public function reviewPullRequest(string $prNumber): array
    {
        $pr = $this->gitService->getPullRequest($prNumber);
        $changes = $this->gitService->getPullRequestChanges($prNumber);

        $review = [
            'pull_request' => $prNumber,
            'title' => $pr['title'],
            'author' => $pr['author'],
            'timestamp' => date('c'),
            'status' => 'pending',
            'comments' => [],
            'metrics' => [],
            'approval_status' => 'pending'
        ];

        // Review each changed file
        foreach ($changes['files'] as $file) {
            $this->reviewFile($file, $review);
        }

        // Calculate overall metrics
        $review['metrics'] = $this->calculateReviewMetrics($review);

        // Determine approval status
        $review['approval_status'] = $this->determineApprovalStatus($review);

        // Generate review summary
        $review['summary'] = $this->generateReviewSummary($review);

        // Post review comments
        if (!empty($review['comments'])) {
            $this->postReviewComments($prNumber, $review);
        }

        return $review;
    }

    /**
     * Review individual file
     */
    private function reviewFile(array $file, array &$review): void
    {
        $filePath = $file['path'];
        $patch = $file['patch'] ?? '';

        // Skip non-PHP files
        if (!str_ends_with($filePath, '.php')) {
            return;
        }

        // Analyze code standards
        $standardsResults = $this->standardsService->analyzeCode($filePath);
        foreach ($standardsResults['violations'] as $violation) {
            $review['comments'][] = $this->createComment(
                $filePath,
                $violation['line'],
                $violation['message'],
                $violation['severity']
            );
        }

        // Run static analysis
        $analysisResults = $this->analysisService->analyzeFile($filePath);
        foreach ($analysisResults['issues'] as $issue) {
            $review['comments'][] = $this->createComment(
                $filePath,
                $issue['line'] ?? 0,
                $issue['message'],
                $issue['severity']
            );
        }

        // Check specific patterns
        $this->checkPatterns($filePath, $patch, $review);

        // Review complexity
        $this->reviewComplexity($filePath, $review);

        // Check test coverage
        $this->checkTestCoverage($filePath, $review);
    }

    /**
     * Check for specific patterns and anti-patterns
     */
    private function checkPatterns(string $filePath, string $patch, array &$review): void
    {
        $lines = explode("\n", $patch);

        foreach ($lines as $lineNum => $line) {
            // Only check added lines
            if (!str_starts_with($line, '+')) {
                continue;
            }

            $line = substr($line, 1); // Remove '+' prefix

            // Check for hardcoded values
            if (preg_match('/["\'](?:localhost|127\.0\.0\.1|root|password)["\']/', $line)) {
                $review['comments'][] = $this->createComment(
                    $filePath,
                    $lineNum,
                    'Avoid hardcoding values - use environment variables',
                    'warning'
                );
            }

            // Check for debug code
            if (preg_match('/\b(var_dump|print_r|dd|dump|console\.log)\s*\(/', $line)) {
                $review['comments'][] = $this->createComment(
                    $filePath,
                    $lineNum,
                    'Remove debug code before merging',
                    'error'
                );
            }

            // Check for TODO comments
            if (preg_match('/\b(TODO|FIXME|HACK)\b/', $line)) {
                $review['comments'][] = $this->createComment(
                    $filePath,
                    $lineNum,
                    'Address TODO/FIXME comments before merging',
                    'warning'
                );
            }

            // Check for sensitive data
            if (preg_match('/(api[_-]?key|secret|token|password)\s*=\s*["\'][^"\']+["\']/', $line, $matches)) {
                $review['comments'][] = $this->createComment(
                    $filePath,
                    $lineNum,
                    'Potential sensitive data exposure: ' . $matches[1],
                    'error'
                );
            }

            // Check for SQL queries
            if (preg_match('/(SELECT|INSERT|UPDATE|DELETE).+FROM/i', $line)) {
                $review['comments'][] = $this->createComment(
                    $filePath,
                    $lineNum,
                    'Review SQL query for injection vulnerabilities and optimization',
                    'info'
                );
            }
        }
    }

    /**
     * Review code complexity
     */
    private function reviewComplexity(string $filePath, array &$review): void
    {
        $metrics = $this->calculateComplexityMetrics($filePath);

        if ($metrics['cyclomatic_complexity'] > 10) {
            $review['comments'][] = $this->createComment(
                $filePath,
                0,
                "High cyclomatic complexity: {$metrics['cyclomatic_complexity']}. Consider refactoring.",
                'warning'
            );
        }

        if ($metrics['cognitive_complexity'] > 15) {
            $review['comments'][] = $this->createComment(
                $filePath,
                0,
                "High cognitive complexity: {$metrics['cognitive_complexity']}. Code may be hard to understand.",
                'warning'
            );
        }
    }

    /**
     * Check test coverage
     */
    private function checkTestCoverage(string $filePath, array &$review): void
    {
        // Check if this is a source file
        if (strpos($filePath, '/src/') === false) {
            return;
        }

        // Check for corresponding test file
        $testFile = str_replace('/src/', '/tests/', $filePath);
        $testFile = str_replace('.php', 'Test.php', $testFile);

        if (!file_exists($testFile)) {
            $review['comments'][] = $this->createComment(
                $filePath,
                0,
                'Missing test file. Please add tests for this code.',
                'warning'
            );
        } else {
            // Check test coverage percentage
            $coverage = $this->getCodeCoverage($filePath);

            if ($coverage < 80) {
                $review['comments'][] = $this->createComment(
                    $filePath,
                    0,
                    "Low test coverage: {$coverage}%. Target is 80%.",
                    'warning'
                );
            }
        }
    }

    /**
     * Calculate review metrics
     */
    private function calculateReviewMetrics(array $review): array
    {
        $metrics = [
            'total_comments' => count($review['comments']),
            'errors' => 0,
            'warnings' => 0,
            'info' => 0
        ];

        foreach ($review['comments'] as $comment) {
            $metrics[$comment['severity']]++;
        }

        return $metrics;
    }

    /**
     * Determine approval status based on review
     */
    private function determineApprovalStatus(array $review): string
    {
        $metrics = $review['metrics'];

        if ($metrics['errors'] > 0) {
            return 'changes_requested';
        }

        if ($metrics['warnings'] > 5) {
            return 'changes_suggested';
        }

        return 'approved';
    }

    /**
     * Generate review summary
     */
    private function generateReviewSummary(array $review): string
    {
        $summary = "## Automated Code Review\n\n";

        $status = match($review['approval_status']) {
            'approved' => '✅ Approved',
            'changes_suggested' => '⚠️ Changes Suggested',
            'changes_requested' => '❌ Changes Required',
            default => '🔍 Review Pending'
        };

        $summary .= "**Status:** {$status}\n\n";

        $summary .= "### Metrics\n";
        $summary .= "- Errors: {$review['metrics']['errors']}\n";
        $summary .= "- Warnings: {$review['metrics']['warnings']}\n";
        $summary .= "- Info: {$review['metrics']['info']}\n\n";

        if (!empty($review['comments'])) {
            $summary .= "### Issues Found\n";
            foreach (array_slice($review['comments'], 0, 10) as $comment) {
                $icon = match($comment['severity']) {
                    'error' => '🔴',
                    'warning' => '🟡',
                    'info' => '🔵',
                    default => '⚪'
                };
                $summary .= "{$icon} **{$comment['file']}:{$comment['line']}** - {$comment['message']}\n";
            }

            if (count($review['comments']) > 10) {
                $remaining = count($review['comments']) - 10;
                $summary .= "\n_And {$remaining} more issues..._\n";
            }
        }

        return $summary;
    }

    /**
     * Post review comments to pull request
     */
    private function postReviewComments(string $prNumber, array $review): void
    {
        $this->gitService->postPullRequestReview($prNumber, [
            'body' => $review['summary'],
            'event' => match($review['approval_status']) {
                'approved' => 'APPROVE',
                'changes_requested' => 'REQUEST_CHANGES',
                default => 'COMMENT'
            },
            'comments' => $review['comments']
        ]);
    }

    /**
     * Create review comment
     */
    private function createComment(string $file, int $line, string $message, string $severity): array
    {
        return [
            'file' => $file,
            'line' => $line,
            'message' => $message,
            'severity' => $severity
        ];
    }

    /**
     * Calculate complexity metrics
     */
    private function calculateComplexityMetrics(string $filePath): array
    {
        // Simplified implementation
        return [
            'cyclomatic_complexity' => 5,
            'cognitive_complexity' => 8
        ];
    }

    /**
     * Get code coverage for file
     */
    private function getCodeCoverage(string $filePath): float
    {
        // This would integrate with your coverage tool
        return 85.0;
    }

    /**
     * Load review rules
     */
    private function loadReviewRules(): void
    {
        $this->rules = [
            'require_tests' => true,
            'min_coverage' => 80,
            'max_complexity' => 10,
            'require_documentation' => true,
            'block_debug_code' => true
        ];
    }
}

/**
 * Git Service for integration
 */
class GitService
{
    public function getPullRequest(string $prNumber): array
    {
        // Implementation would integrate with GitHub/GitLab API
        return [
            'title' => 'Sample PR',
            'author' => 'developer',
            'description' => 'Description'
        ];
    }

    public function getPullRequestChanges(string $prNumber): array
    {
        // Implementation would get actual PR changes
        return [
            'files' => []
        ];
    }

    public function postPullRequestReview(string $prNumber, array $review): void
    {
        // Implementation would post to GitHub/GitLab
    }
}
```

## Continuous Quality Monitoring

Continuous monitoring ensures code quality remains high throughout the development lifecycle.

### Quality Monitoring Dashboard

```php
<?php
// app/Services/QualityMonitoringService.php

namespace App\Services;

class QualityMonitoringService
{
    private $db;
    private $cache;
    private array $metrics = [];

    public function __construct()
    {
        $this->db = \Config\Database::connect();
        $this->cache = \Config\Services::cache();
    }

    /**
     * Collect quality metrics for dashboard
     */
    public function collectMetrics(string $projectPath): array
    {
        $this->metrics = [
            'timestamp' => time(),
            'code_quality' => $this->collectCodeQualityMetrics($projectPath),
            'test_metrics' => $this->collectTestMetrics($projectPath),
            'documentation' => $this->collectDocumentationMetrics($projectPath),
            'dependencies' => $this->collectDependencyMetrics($projectPath),
            'trends' => $this->calculateTrends()
        ];

        // Store metrics for historical tracking
        $this->storeMetrics($this->metrics);

        return $this->metrics;
    }

    /**
     * Generate quality report
     */
    public function generateReport(string $period = 'weekly'): array
    {
        $startDate = $this->getStartDate($period);
        $metrics = $this->getHistoricalMetrics($startDate);

        return [
            'period' => $period,
            'summary' => $this->generateSummary($metrics),
            'improvements' => $this->identifyImprovements($metrics),
            'regressions' => $this->identifyRegressions($metrics),
            'recommendations' => $this->generateRecommendations($metrics),
            'charts' => $this->generateChartData($metrics)
        ];
    }

    /**
     * Set up quality gates
     */
    public function checkQualityGates(array $metrics): array
    {
        $gates = [
            'code_coverage' => ['threshold' => 80, 'current' => $metrics['test_metrics']['coverage'] ?? 0],
            'complexity' => ['threshold' => 10, 'current' => $metrics['code_quality']['avg_complexity'] ?? 0],
            'duplication' => ['threshold' => 5, 'current' => $metrics['code_quality']['duplication_percentage'] ?? 0],
            'documentation' => ['threshold' => 90, 'current' => $metrics['documentation']['coverage'] ?? 0],
            'security_issues' => ['threshold' => 0, 'current' => $metrics['code_quality']['security_issues'] ?? 0]
        ];

        $results = [];
        $passed = true;

        foreach ($gates as $name => $gate) {
            $gateResult = [
                'name' => $name,
                'threshold' => $gate['threshold'],
                'current' => $gate['current'],
                'passed' => false
            ];

            if ($name === 'security_issues' || $name === 'complexity' || $name === 'duplication') {
                $gateResult['passed'] = $gate['current'] <= $gate['threshold'];
            } else {
                $gateResult['passed'] = $gate['current'] >= $gate['threshold'];
            }

            if (!$gateResult['passed']) {
                $passed = false;
            }

            $results[] = $gateResult;
        }

        return [
            'passed' => $passed,
            'gates' => $results
        ];
    }

    private function collectCodeQualityMetrics(string $projectPath): array
    {
        $analyzer = new StaticAnalysisService();
        $results = $analyzer->analyzeProject($projectPath);

        return [
            'quality_score' => $results['summary']['quality_score'] ?? 0,
            'total_issues' => $results['summary']['total_issues'] ?? 0,
            'avg_complexity' => $this->calculateAverageComplexity($projectPath),
            'duplication_percentage' => $this->calculateDuplication($projectPath),
            'security_issues' => $results['summary']['issues_by_type']['security'] ?? 0
        ];
    }

    private function collectTestMetrics(string $projectPath): array
    {
        return [
            'coverage' => $this->getTestCoverage($projectPath),
            'total_tests' => $this->countTests($projectPath),
            'passing_tests' => $this->getPassingTests($projectPath),
            'test_execution_time' => $this->getTestExecutionTime($projectPath)
        ];
    }

    private function collectDocumentationMetrics(string $projectPath): array
    {
        return [
            'coverage' => $this->calculateDocCoverage($projectPath),
            'api_docs_complete' => $this->checkApiDocumentation($projectPath),
            'readme_quality' => $this->assessReadmeQuality($projectPath)
        ];
    }

    private function collectDependencyMetrics(string $projectPath): array
    {
        return [
            'total_dependencies' => $this->countDependencies($projectPath),
            'outdated_dependencies' => $this->countOutdatedDependencies($projectPath),
            'security_vulnerabilities' => $this->checkSecurityVulnerabilities($projectPath)
        ];
    }

    private function calculateTrends(): array
    {
        $historicalData = $this->getHistoricalMetrics('-30 days');

        return [
            'quality_trend' => $this->calculateTrend($historicalData, 'code_quality.quality_score'),
            'coverage_trend' => $this->calculateTrend($historicalData, 'test_metrics.coverage'),
            'issues_trend' => $this->calculateTrend($historicalData, 'code_quality.total_issues')
        ];
    }

    private function storeMetrics(array $metrics): void
    {
        $this->db->table('quality_metrics')->insert([
            'project' => 'getitdone',
            'metrics' => json_encode($metrics),
            'created_at' => date('Y-m-d H:i:s')
        ]);
    }

    private function getHistoricalMetrics(string $startDate): array
    {
        return $this->db->table('quality_metrics')
            ->where('created_at >=', $startDate)
            ->orderBy('created_at', 'ASC')
            ->get()
            ->getResultArray();
    }

    // Additional implementation methods...
    private function calculateAverageComplexity(string $projectPath): float { return 5.2; }
    private function calculateDuplication(string $projectPath): float { return 3.5; }
    private function getTestCoverage(string $projectPath): float { return 85.0; }
    private function countTests(string $projectPath): int { return 250; }
    private function getPassingTests(string $projectPath): int { return 248; }
    private function getTestExecutionTime(string $projectPath): float { return 12.5; }
    private function calculateDocCoverage(string $projectPath): float { return 92.0; }
    private function checkApiDocumentation(string $projectPath): bool { return true; }
    private function assessReadmeQuality(string $projectPath): int { return 85; }
    private function countDependencies(string $projectPath): int { return 45; }
    private function countOutdatedDependencies(string $projectPath): int { return 3; }
    private function checkSecurityVulnerabilities(string $projectPath): int { return 0; }

    private function getStartDate(string $period): string
    {
        return match($period) {
            'daily' => date('Y-m-d', strtotime('-1 day')),
            'weekly' => date('Y-m-d', strtotime('-7 days')),
            'monthly' => date('Y-m-d', strtotime('-30 days')),
            default => date('Y-m-d', strtotime('-7 days'))
        };
    }

    private function generateSummary(array $metrics): array
    {
        return [
            'overall_health' => 'good',
            'key_metrics' => [],
            'period_comparison' => []
        ];
    }

    private function identifyImprovements(array $metrics): array
    {
        return [];
    }

    private function identifyRegressions(array $metrics): array
    {
        return [];
    }

    private function generateRecommendations(array $metrics): array
    {
        return [
            'Increase test coverage in critical modules',
            'Address high complexity methods',
            'Update outdated dependencies'
        ];
    }

    private function generateChartData(array $metrics): array
    {
        return [
            'quality_over_time' => [],
            'coverage_trend' => [],
            'issues_by_type' => []
        ];
    }

    private function calculateTrend(array $data, string $metric): string
    {
        // Simplified trend calculation
        return 'improving';
    }
}
```

## Summary

Code quality and standards are fundamental to building maintainable, reliable software. The comprehensive quality practices we've implemented include:

1. **PSR Standards**: Enforcing consistent coding standards across the codebase
2. **Static Analysis**: Catching bugs and issues before runtime
3. **Automated Code Review**: Consistent review process for all code changes
4. **Quality Monitoring**: Continuous tracking of code quality metrics
5. **Quality Gates**: Automated checks to prevent quality degradation

These practices work together to ensure your code remains clean, maintainable, and bug-free as your application grows and evolves.

## Key Takeaways

- Consistent coding standards improve readability and maintainability
- Static analysis catches bugs early in the development process
- Automated code review ensures consistent quality standards
- Quality gates prevent bad code from entering production
- Continuous monitoring helps identify trends and regressions
- Documentation is as important as the code itself

In the next chapter, we'll explore professional development and career growth strategies for PHP developers.

## Exercises

1. Set up PSR-12 coding standards for your project using PHP_CodeSniffer
2. Implement static analysis with PHPStan or Psalm
3. Create automated code review workflows with GitHub Actions
4. Set up quality gates in your CI/CD pipeline
5. Build a quality monitoring dashboard for your team
6. Document your team's coding standards and best practices
7. Implement pre-commit hooks for code quality checks
8. Create custom static analysis rules for your domain-specific requirements