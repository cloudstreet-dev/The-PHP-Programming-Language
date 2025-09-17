# Chapter 5: Arrays and Array Functions - PHP's Data Workhorses

## Arrays: More Than Just Lists

If variables are boxes that hold single values, arrays are warehouses with organized shelving. They're arguably PHP's most powerful feature, more flexible than arrays in most other languages. In PHP, an array can be a simple list, a hash table, a dictionary, a queue, a stack, or even a tree structure. You'll constantly discover new ways to use arrays—they're that versatile.

Here's the thing: PHP arrays aren't really arrays in the traditional computer science sense. They're ordered maps—a type that maps values to keys. This makes them incredibly versatile but occasionally surprising if you're coming from other languages.

## Creating Arrays: Multiple Flavors

```php
<?php
// Modern syntax (PHP 5.4+)
$fruits = ['apple', 'banana', 'cherry'];

// Old syntax (still works)
$old_style = array('apple', 'banana', 'cherry');

// Associative array (key-value pairs)
$person = [
    'name' => 'Alice',
    'age' => 30,
    'email' => 'alice@example.com'
];

// Mixed keys (PHP doesn't judge)
$mixed = [
    'name' => 'Bob',
    0 => 'first',
    'age' => 25,
    1 => 'second',
    'active' => true
];

// Empty arrays
$empty = [];
$tasks = array();

// Arrays can hold anything
$everything = [
    42,                          // Integer
    'hello',                     // String
    3.14,                        // Float
    true,                        // Boolean
    null,                        // Null
    ['nested', 'array'],         // Array
    new DateTime(),              // Object
    function() { return 'Hi'; }  // Closure
];
?>
```

## Accessing Array Elements

```php
<?php
$colors = ['red', 'green', 'blue'];

// Indexed access
echo $colors[0];  // 'red'
echo $colors[2];  // 'blue'

// Negative indexes don't work like Python
// echo $colors[-1];  // Doesn't give you last element!

// Associative access
$user = [
    'username' => 'johndoe',
    'email' => 'john@example.com',
    'age' => 25
];

echo $user['username'];  // 'johndoe'
echo $user['email'];     // 'john@example.com'

// Checking if key exists
if (isset($user['phone'])) {
    echo $user['phone'];
} else {
    echo 'No phone number';
}

// Null coalescing for default values
$phone = $user['phone'] ?? 'Not provided';

// Array destructuring (PHP 7.1+)
[$first, $second, $third] = $colors;
echo $first;  // 'red'

// Skip elements
[$first, , $third] = $colors;  // Skip green

// With associative arrays
['username' => $name, 'age' => $userAge] = $user;
echo $name;  // 'johndoe'

// List() function (old way, still works)
list($r, $g, $b) = $colors;
?>
```

## Adding and Removing Elements

```php
<?php
$stack = [];

// Adding to the end
$stack[] = 'first';
$stack[] = 'second';
array_push($stack, 'third', 'fourth');  // Can add multiple

// Adding to the beginning
array_unshift($stack, 'zero');

// Adding with specific keys
$stack['key'] = 'value';
$stack[10] = 'ten';

// Removing from the end
$last = array_pop($stack);

// Removing from the beginning
$first = array_shift($stack);

// Remove by key
unset($stack['key']);
unset($stack[0]);

// Remove by value (finds first occurrence)
$fruits = ['apple', 'banana', 'apple', 'cherry'];
if (($key = array_search('apple', $fruits)) !== false) {
    unset($fruits[$key]);
}

// Remove all occurrences
$fruits = array_diff($fruits, ['apple']);

// Reindex after removal
$fruits = array_values($fruits);  // [0 => 'banana', 1 => 'cherry']
?>
```

## Array Operators

```php
<?php
$array1 = [1, 2, 3];
$array2 = [4, 5, 6];
$array3 = [1, 2, 3];

// Union (+ operator) - keeps original keys
$union = $array1 + $array2;  // [1, 2, 3]
// Why? Because keys 0, 1, 2 already exist

$assoc1 = ['a' => 1, 'b' => 2];
$assoc2 = ['b' => 3, 'c' => 4];
$union = $assoc1 + $assoc2;  // ['a' => 1, 'b' => 2, 'c' => 4]
// First array's values win for duplicate keys

// Equality (==) - same key/value pairs
var_dump($array1 == $array3);  // true
var_dump($array1 == $array2);  // false

// Identity (===) - same key/value pairs in same order
$array4 = [1 => 2, 0 => 1, 2 => 3];
var_dump($array1 == $array4);   // true (same pairs)
var_dump($array1 === $array4);  // false (different order)

// Inequality
var_dump($array1 != $array2);   // true
var_dump($array1 !== $array3);  // false
?>
```

## Iterating Over Arrays

```php
<?php
$fruits = ['apple', 'banana', 'cherry'];

// Simple foreach
foreach ($fruits as $fruit) {
    echo $fruit . "\n";
}

// With index
foreach ($fruits as $index => $fruit) {
    echo "$index: $fruit\n";
}

// Modifying values (use reference)
foreach ($fruits as &$fruit) {
    $fruit = strtoupper($fruit);
}
unset($fruit);  // Important! Break the reference

// Associative arrays
$person = ['name' => 'Alice', 'age' => 30];
foreach ($person as $key => $value) {
    echo "$key: $value\n";
}

// While with each() (deprecated in PHP 7.2)
// Don't use this anymore!

// Using array pointer functions
reset($fruits);  // Move pointer to first element
echo current($fruits);  // Get current element
echo key($fruits);       // Get current key
next($fruits);           // Move to next
echo current($fruits);
prev($fruits);           // Move to previous
end($fruits);            // Move to last

// For loop with count
for ($i = 0; $i < count($fruits); $i++) {
    echo $fruits[$i] . "\n";
}

// Array_walk for applying function to each element
array_walk($fruits, function(&$value, $key) {
    $value = "Fruit $key: $value";
});
?>
```

## Sorting Arrays: Order from Chaos

PHP offers numerous sorting functions, each with its purpose:

```php
<?php
// Sort values, reset keys
$numbers = [3, 1, 4, 1, 5, 9, 2, 6];
sort($numbers);  // [1, 1, 2, 3, 4, 5, 6, 9]
rsort($numbers); // Reverse: [9, 6, 5, 4, 3, 2, 1, 1]

// Sort values, preserve keys
$scores = ['Alice' => 95, 'Bob' => 87, 'Charlie' => 92];
asort($scores);   // ['Bob' => 87, 'Charlie' => 92, 'Alice' => 95]
arsort($scores);  // Reverse

// Sort by keys
ksort($scores);   // ['Alice' => 95, 'Bob' => 87, 'Charlie' => 92]
krsort($scores);  // Reverse

// Natural sorting (handles numbers in strings)
$files = ['img1.png', 'img10.png', 'img2.png', 'img20.png'];
sort($files);     // ['img1.png', 'img10.png', 'img2.png', 'img20.png']
natsort($files);  // ['img1.png', 'img2.png', 'img10.png', 'img20.png']

// Case-insensitive natural sort
$items = ['Item 1', 'item 10', 'ITEM 2', 'item 20'];
natcasesort($items);

// Custom sorting with callback
$people = [
    ['name' => 'Alice', 'age' => 30],
    ['name' => 'Bob', 'age' => 25],
    ['name' => 'Charlie', 'age' => 35]
];

// Sort by age
usort($people, function($a, $b) {
    return $a['age'] <=> $b['age'];  // Spaceship operator (PHP 7+)
});

// Multi-criteria sort
usort($people, function($a, $b) {
    // First by age, then by name
    if ($a['age'] == $b['age']) {
        return strcmp($a['name'], $b['name']);
    }
    return $a['age'] <=> $b['age'];
});

// Maintain key association
uasort($array, 'callback');  // Sort by value, keep keys
uksort($array, 'callback');  // Sort by keys

// Shuffle array
$deck = range(1, 52);
shuffle($deck);  // Randomize order

// Reverse array
$reversed = array_reverse($fruits);
$reversed_preserve_keys = array_reverse($fruits, true);
?>
```

## Array Functions: The Swiss Army Knife Collection

### Searching and Filtering

```php
<?php
$fruits = ['apple', 'banana', 'cherry', 'date', 'elderberry'];

// Search for value
$key = array_search('cherry', $fruits);  // 2
$exists = in_array('banana', $fruits);   // true

// Filter array
$long_names = array_filter($fruits, function($fruit) {
    return strlen($fruit) > 5;
});  // ['banana', 'cherry', 'elderberry']

// Filter with key access
$numbers = [1, 2, 3, 4, 5, 6];
$even_positions = array_filter($numbers, function($value, $key) {
    return $key % 2 == 0;
}, ARRAY_FILTER_USE_BOTH);

// Filter by key only
$data = ['name' => 'Alice', 'age' => 30, 'email' => 'alice@example.com'];
$contact_info = array_filter($data, function($key) {
    return in_array($key, ['email', 'phone']);
}, ARRAY_FILTER_USE_KEY);

// Get unique values
$numbers = [1, 2, 2, 3, 3, 3, 4];
$unique = array_unique($numbers);  // [1, 2, 3, 4]

// Count occurrences
$counts = array_count_values($numbers);  // [1 => 1, 2 => 2, 3 => 3, 4 => 1]
?>
```

### Transforming Arrays

```php
<?php
// Map - transform each element
$numbers = [1, 2, 3, 4, 5];
$squared = array_map(function($n) {
    return $n * $n;
}, $numbers);  // [1, 4, 9, 16, 25]

// Map with multiple arrays
$first = ['a', 'b', 'c'];
$second = [1, 2, 3];
$combined = array_map(function($a, $b) {
    return "$a-$b";
}, $first, $second);  // ['a-1', 'b-2', 'c-3']

// Map to modify keys (create new array)
$original = ['name' => 'Alice', 'age' => 30];
$prefixed = array_map(function($value) {
    return $value;
}, array_combine(
    array_map(function($key) {
        return 'user_' . $key;
    }, array_keys($original)),
    $original
));

// Reduce - aggregate to single value
$sum = array_reduce($numbers, function($carry, $item) {
    return $carry + $item;
}, 0);  // 15

// Build string from array
$words = ['Hello', 'World', 'from', 'PHP'];
$sentence = array_reduce($words, function($carry, $word) {
    return $carry . ' ' . $word;
});  // ' Hello World from PHP'

// Walk - modify array in place
$data = ['apple', 'banana', 'cherry'];
array_walk($data, function(&$value, $key) {
    $value = strtoupper($value);
});  // $data is now ['APPLE', 'BANANA', 'CHERRY']

// Recursive walk for nested arrays
$nested = [
    'fruits' => ['apple', 'banana'],
    'veggies' => ['carrot', 'lettuce']
];
array_walk_recursive($nested, function(&$value) {
    $value = strtoupper($value);
});
?>
```

### Combining and Splitting Arrays

```php
<?php
// Merge arrays
$arr1 = [1, 2, 3];
$arr2 = [4, 5, 6];
$merged = array_merge($arr1, $arr2);  // [1, 2, 3, 4, 5, 6]

// Merge reindexes numeric keys
$arr1 = [0 => 'a', 2 => 'b'];
$arr2 = [1 => 'c', 3 => 'd'];
$merged = array_merge($arr1, $arr2);  // [0 => 'a', 1 => 'b', 2 => 'c', 3 => 'd']

// Merge with associative arrays
$defaults = ['color' => 'blue', 'size' => 'medium'];
$custom = ['color' => 'red', 'weight' => 'light'];
$settings = array_merge($defaults, $custom);
// ['color' => 'red', 'size' => 'medium', 'weight' => 'light']

// Recursive merge
$arr1 = ['user' => ['name' => 'Alice', 'age' => 30]];
$arr2 = ['user' => ['email' => 'alice@example.com']];
$merged = array_merge_recursive($arr1, $arr2);
// ['user' => ['name' => 'Alice', 'age' => 30, 'email' => 'alice@example.com']]

// Combine arrays (one for keys, one for values)
$keys = ['name', 'age', 'city'];
$values = ['Alice', 30, 'NYC'];
$combined = array_combine($keys, $values);
// ['name' => 'Alice', 'age' => 30, 'city' => 'NYC']

// Split array into chunks
$numbers = range(1, 10);
$chunks = array_chunk($numbers, 3);
// [[1, 2, 3], [4, 5, 6], [7, 8, 9], [10]]

$chunks_preserve_keys = array_chunk($numbers, 3, true);

// Slice array (extract portion)
$slice = array_slice($numbers, 2, 4);  // [3, 4, 5, 6]
$from_end = array_slice($numbers, -3);  // [8, 9, 10]

// Splice array (remove and replace)
$colors = ['red', 'green', 'blue', 'yellow'];
$removed = array_splice($colors, 1, 2, ['orange', 'purple']);
// $colors is now ['red', 'orange', 'purple', 'yellow']
// $removed is ['green', 'blue']
?>
```

### Array Information Functions

```php
<?php
$array = ['a' => 1, 'b' => 2, 'c' => 3];

// Basic info
echo count($array);          // 3
echo sizeof($array);         // 3 (alias of count)

// Check if array
is_array($array);            // true

// Get keys and values
$keys = array_keys($array);      // ['a', 'b', 'c']
$values = array_values($array);  // [1, 2, 3]

// Get keys for specific value
$fruits = ['a' => 'apple', 'b' => 'banana', 'c' => 'apple'];
$apple_keys = array_keys($fruits, 'apple');  // ['a', 'c']

// Check if key exists
array_key_exists('a', $array);  // true
isset($array['a']);             // true (but false if value is null)

// First and last key (PHP 7.3+)
$first_key = array_key_first($array);  // 'a'
$last_key = array_key_last($array);    // 'c'

// Column extraction from 2D array
$users = [
    ['id' => 1, 'name' => 'Alice', 'age' => 30],
    ['id' => 2, 'name' => 'Bob', 'age' => 25],
    ['id' => 3, 'name' => 'Charlie', 'age' => 35]
];

$names = array_column($users, 'name');  // ['Alice', 'Bob', 'Charlie']
$names_by_id = array_column($users, 'name', 'id');
// [1 => 'Alice', 2 => 'Bob', 3 => 'Charlie']

// Mathematical functions
$numbers = [1, 2, 3, 4, 5];
echo array_sum($numbers);      // 15
echo array_product($numbers);  // 120

// Random elements
$random = array_rand($fruits);      // Random key
$random_value = $fruits[$random];   // Random value
$multiple = array_rand($fruits, 2); // Two random keys
?>
```

### Set Operations

```php
<?php
$set1 = [1, 2, 3, 4, 5];
$set2 = [4, 5, 6, 7, 8];

// Difference (in first but not in second)
$diff = array_diff($set1, $set2);  // [1, 2, 3]

// Intersection (in both)
$intersect = array_intersect($set1, $set2);  // [4, 5]

// Check keys instead of values
$arr1 = ['a' => 1, 'b' => 2, 'c' => 3];
$arr2 = ['b' => 4, 'c' => 5, 'd' => 6];
$diff_key = array_diff_key($arr1, $arr2);  // ['a' => 1]
$intersect_key = array_intersect_key($arr1, $arr2);  // ['b' => 2, 'c' => 3]

// Both keys and values
$diff_assoc = array_diff_assoc($arr1, $arr2);  // All of $arr1 (different values)

// Custom comparison
$diff_uassoc = array_diff_uassoc($arr1, $arr2, function($a, $b) {
    return strcasecmp($a, $b);
});
?>
```

## Multidimensional Arrays

```php
<?php
// 2D array (matrix)
$matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

echo $matrix[1][2];  // 6

// Nested associative arrays
$company = [
    'name' => 'TechCorp',
    'employees' => [
        [
            'name' => 'Alice',
            'department' => 'Engineering',
            'skills' => ['PHP', 'JavaScript', 'Python']
        ],
        [
            'name' => 'Bob',
            'department' => 'Marketing',
            'skills' => ['SEO', 'Content', 'Analytics']
        ]
    ],
    'locations' => [
        'headquarters' => [
            'city' => 'San Francisco',
            'country' => 'USA'
        ],
        'branch' => [
            'city' => 'London',
            'country' => 'UK'
        ]
    ]
];

// Accessing nested data
echo $company['employees'][0]['name'];  // Alice
echo $company['locations']['headquarters']['city'];  // San Francisco

// Adding to nested arrays
$company['employees'][] = [
    'name' => 'Charlie',
    'department' => 'Sales',
    'skills' => ['Negotiation', 'CRM']
];

// Flattening nested arrays
function flatten($array) {
    $result = [];
    array_walk_recursive($array, function($value) use (&$result) {
        $result[] = $value;
    });
    return $result;
}

$nested = [1, [2, 3], [4, [5, 6]], 7];
$flat = flatten($nested);  // [1, 2, 3, 4, 5, 6, 7]

// Building tree structures
$categories = [
    ['id' => 1, 'name' => 'Electronics', 'parent_id' => null],
    ['id' => 2, 'name' => 'Computers', 'parent_id' => 1],
    ['id' => 3, 'name' => 'Laptops', 'parent_id' => 2],
    ['id' => 4, 'name' => 'Desktops', 'parent_id' => 2],
    ['id' => 5, 'name' => 'Clothing', 'parent_id' => null]
];

function buildTree($elements, $parentId = null) {
    $branch = [];
    foreach ($elements as $element) {
        if ($element['parent_id'] == $parentId) {
            $children = buildTree($elements, $element['id']);
            if ($children) {
                $element['children'] = $children;
            }
            $branch[] = $element;
        }
    }
    return $branch;
}

$tree = buildTree($categories);
?>
```

## Practical Array Examples

### Example 1: Shopping Cart Implementation

```php
<?php
class ShoppingCart {
    private $items = [];
    private $taxRate = 0.08;

    public function addItem($id, $name, $price, $quantity = 1) {
        if (isset($this->items[$id])) {
            $this->items[$id]['quantity'] += $quantity;
        } else {
            $this->items[$id] = [
                'name' => $name,
                'price' => $price,
                'quantity' => $quantity
            ];
        }
    }

    public function removeItem($id) {
        unset($this->items[$id]);
    }

    public function updateQuantity($id, $quantity) {
        if ($quantity <= 0) {
            $this->removeItem($id);
        } elseif (isset($this->items[$id])) {
            $this->items[$id]['quantity'] = $quantity;
        }
    }

    public function getSubtotal() {
        return array_reduce($this->items, function($total, $item) {
            return $total + ($item['price'] * $item['quantity']);
        }, 0);
    }

    public function getTax() {
        return $this->getSubtotal() * $this->taxRate;
    }

    public function getTotal() {
        return $this->getSubtotal() + $this->getTax();
    }

    public function getItemCount() {
        return array_sum(array_column($this->items, 'quantity'));
    }

    public function isEmpty() {
        return empty($this->items);
    }

    public function clear() {
        $this->items = [];
    }

    public function getItems() {
        return $this->items;
    }

    public function toArray() {
        return [
            'items' => $this->items,
            'subtotal' => $this->getSubtotal(),
            'tax' => $this->getTax(),
            'total' => $this->getTotal(),
            'item_count' => $this->getItemCount()
        ];
    }
}

// Usage
$cart = new ShoppingCart();
$cart->addItem('LAPTOP01', 'Dell Laptop', 999.99);
$cart->addItem('MOUSE01', 'Wireless Mouse', 29.99, 2);
$cart->addItem('LAPTOP01', 'Dell Laptop', 999.99);  // Adds to existing

echo "Items in cart: " . $cart->getItemCount() . "\n";
echo "Total: $" . number_format($cart->getTotal(), 2) . "\n";

print_r($cart->toArray());
?>
```

### Example 2: Data Aggregation and Reporting

```php
<?php
// Sales data
$sales = [
    ['date' => '2024-01-15', 'product' => 'Laptop', 'quantity' => 2, 'price' => 999.99],
    ['date' => '2024-01-15', 'product' => 'Mouse', 'quantity' => 5, 'price' => 29.99],
    ['date' => '2024-01-16', 'product' => 'Laptop', 'quantity' => 1, 'price' => 999.99],
    ['date' => '2024-01-16', 'product' => 'Keyboard', 'quantity' => 3, 'price' => 89.99],
    ['date' => '2024-01-17', 'product' => 'Mouse', 'quantity' => 10, 'price' => 29.99],
];

// Group by date
$byDate = [];
foreach ($sales as $sale) {
    $date = $sale['date'];
    if (!isset($byDate[$date])) {
        $byDate[$date] = [];
    }
    $byDate[$date][] = $sale;
}

// Calculate daily totals
$dailyTotals = array_map(function($daySales) {
    return array_reduce($daySales, function($total, $sale) {
        return $total + ($sale['quantity'] * $sale['price']);
    }, 0);
}, $byDate);

// Group by product
$byProduct = [];
foreach ($sales as $sale) {
    $product = $sale['product'];
    if (!isset($byProduct[$product])) {
        $byProduct[$product] = [
            'total_quantity' => 0,
            'total_revenue' => 0,
            'transactions' => 0
        ];
    }
    $byProduct[$product]['total_quantity'] += $sale['quantity'];
    $byProduct[$product]['total_revenue'] += $sale['quantity'] * $sale['price'];
    $byProduct[$product]['transactions']++;
}

// Find best selling product
$bestSeller = array_reduce(array_keys($byProduct), function($best, $product) use ($byProduct) {
    if (!$best || $byProduct[$product]['total_quantity'] > $byProduct[$best]['total_quantity']) {
        return $product;
    }
    return $best;
});

echo "Best selling product: $bestSeller\n";
echo "Daily totals:\n";
foreach ($dailyTotals as $date => $total) {
    echo "$date: $" . number_format($total, 2) . "\n";
}

// Create summary report
$report = [
    'period' => [
        'start' => min(array_column($sales, 'date')),
        'end' => max(array_column($sales, 'date'))
    ],
    'totals' => [
        'transactions' => count($sales),
        'products_sold' => array_sum(array_column($sales, 'quantity')),
        'revenue' => array_sum(array_map(function($sale) {
            return $sale['quantity'] * $sale['price'];
        }, $sales))
    ],
    'by_product' => $byProduct,
    'daily_revenue' => $dailyTotals,
    'best_seller' => $bestSeller
];

print_r($report);
?>
```

### Example 3: Array-Based Cache Implementation

```php
<?php
class ArrayCache {
    private $cache = [];
    private $ttl = 3600;  // Default TTL: 1 hour
    private $maxSize = 100;

    public function set($key, $value, $ttl = null) {
        // Remove oldest item if at capacity
        if (count($this->cache) >= $this->maxSize) {
            $this->evictOldest();
        }

        $this->cache[$key] = [
            'value' => $value,
            'expires' => time() + ($ttl ?? $this->ttl),
            'hits' => 0,
            'created' => time()
        ];
    }

    public function get($key, $default = null) {
        if (!isset($this->cache[$key])) {
            return $default;
        }

        $item = &$this->cache[$key];

        // Check expiration
        if ($item['expires'] < time()) {
            unset($this->cache[$key]);
            return $default;
        }

        $item['hits']++;
        return $item['value'];
    }

    public function has($key) {
        if (!isset($this->cache[$key])) {
            return false;
        }

        return $this->cache[$key]['expires'] >= time();
    }

    public function delete($key) {
        unset($this->cache[$key]);
    }

    public function clear() {
        $this->cache = [];
    }

    public function getStats() {
        $valid = array_filter($this->cache, function($item) {
            return $item['expires'] >= time();
        });

        return [
            'total_items' => count($valid),
            'total_hits' => array_sum(array_column($valid, 'hits')),
            'memory_usage' => strlen(serialize($this->cache)),
            'oldest_item' => $this->getOldestKey(),
            'most_accessed' => $this->getMostAccessedKey()
        ];
    }

    private function evictOldest() {
        if (empty($this->cache)) {
            return;
        }

        $oldest = array_reduce(array_keys($this->cache), function($oldest, $key) {
            if (!$oldest || $this->cache[$key]['created'] < $this->cache[$oldest]['created']) {
                return $key;
            }
            return $oldest;
        });

        unset($this->cache[$oldest]);
    }

    private function getOldestKey() {
        if (empty($this->cache)) {
            return null;
        }

        return array_reduce(array_keys($this->cache), function($oldest, $key) {
            if (!$oldest || $this->cache[$key]['created'] < $this->cache[$oldest]['created']) {
                return $key;
            }
            return $oldest;
        });
    }

    private function getMostAccessedKey() {
        if (empty($this->cache)) {
            return null;
        }

        return array_reduce(array_keys($this->cache), function($most, $key) {
            if (!$most || $this->cache[$key]['hits'] > $this->cache[$most]['hits']) {
                return $key;
            }
            return $most;
        });
    }

    public function remember($key, $callback, $ttl = null) {
        if ($this->has($key)) {
            return $this->get($key);
        }

        $value = $callback();
        $this->set($key, $value, $ttl);
        return $value;
    }
}

// Usage
$cache = new ArrayCache();

// Simple caching
$cache->set('user:1', ['name' => 'Alice', 'email' => 'alice@example.com']);
$user = $cache->get('user:1');

// Cache with callback
$data = $cache->remember('expensive:operation', function() {
    // Simulate expensive operation
    sleep(2);
    return 'Computed value';
}, 600);  // Cache for 10 minutes

print_r($cache->getStats());
?>
```

## Array Performance Tips

### 1. Use isset() Instead of in_array() When Possible
```php
<?php
// Slow for large arrays
$haystack = range(1, 10000);
if (in_array(5000, $haystack)) {
    // O(n) operation
}

// Fast - use keys
$haystack = array_flip(range(1, 10000));
if (isset($haystack[5000])) {
    // O(1) operation
}
?>
```

### 2. Avoid array_merge() in Loops
```php
<?php
// Bad - creates new array each iteration
$result = [];
for ($i = 0; $i < 1000; $i++) {
    $result = array_merge($result, getData($i));  // Slow!
}

// Good - use array_push or []
$result = [];
for ($i = 0; $i < 1000; $i++) {
    array_push($result, ...getData($i));  // Faster
    // Or: $result[] = getData($i);
}
?>
```

### 3. Use References to Avoid Copies
```php
<?php
// Creates copy (uses memory)
foreach ($bigArray as $item) {
    processItem($item);
}

// No copy (memory efficient)
foreach ($bigArray as &$item) {
    processItem($item);
}
unset($item);  // Clean up reference
?>
```

## Common Array Pitfalls

### 1. The Reference Trap
```php
<?php
$array = [1, 2, 3];
foreach ($array as &$value) {
    $value *= 2;
}
// $value is still a reference to last element!

foreach ($array as $value) {
    echo $value;  // Modifies the array!
}
// Result: [2, 4, 4] instead of [2, 4, 6]

// Always unset references after foreach
unset($value);
?>
```

### 2. Array Keys Are Preserved
```php
<?php
$array = [1, 2, 3, 4, 5];
unset($array[2]);  // Remove middle element
// $array is now [0 => 1, 1 => 2, 3 => 4, 4 => 5]

// Won't work as expected
for ($i = 0; $i < count($array); $i++) {
    echo $array[$i];  // Undefined offset: 2
}

// Reindex after unset
$array = array_values($array);
?>
```

### 3. Array Union vs Merge
```php
<?php
$arr1 = [1, 2, 3];
$arr2 = [4, 5, 6];

// Union keeps original keys
$union = $arr1 + $arr2;  // [1, 2, 3] - Not what you expect!

// Merge reindexes
$merged = array_merge($arr1, $arr2);  // [1, 2, 3, 4, 5, 6]
?>
```

## Exercises

### Exercise 1: Array Statistics
```php
<?php
// Create functions to calculate:
// - mode (most frequent value)
// - median (middle value)
// - variance
// - standard deviation
// - percentiles
?>
```

### Exercise 2: Array Diff with Details
```php
<?php
// Create a function that compares two arrays and returns:
// - Items only in first array
// - Items only in second array
// - Items in both but with different values
// - Items moved to different positions
?>
```

### Exercise 3: Playlist Manager
```php
<?php
// Build a playlist manager that can:
// - Add/remove songs
// - Shuffle playlist
// - Sort by artist, title, duration
// - Create sub-playlists
// - Calculate total duration
// - Find duplicates
?>
```

### Exercise 4: Array Query Builder
```php
<?php
// Create a fluent interface for querying arrays:
// $result = ArrayQuery::from($data)
//     ->where('age', '>', 18)
//     ->orderBy('name')
//     ->limit(10)
//     ->get();
?>
```

### Exercise 5: CSV Processor
```php
<?php
// Build a CSV processor using arrays:
// - Read CSV into array
// - Filter rows by conditions
// - Transform columns
// - Aggregate data
// - Export back to CSV
?>
```

## Summary

Arrays are PHP's most versatile data structure. We've covered:

- **Creating and accessing** arrays with numeric and string keys
- **Manipulating** arrays with add, remove, and modify operations
- **Iterating** through arrays with foreach and other methods
- **Sorting** arrays in numerous ways
- **Transforming** arrays with map, filter, and reduce
- **Working with** multidimensional and nested arrays
- **Performance tips** and common pitfalls

Master arrays and their functions, and you'll be able to handle 90% of data manipulation tasks in PHP. They're the foundation for working with databases, APIs, forms, and pretty much everything else in web development.

Next up in Chapter 6, we'll put arrays to work handling user input through forms—where data validation, security, and arrays all come together to create interactive web applications.

---

*Pro tip: When in doubt about which array function to use, remember PHP probably has one that does exactly what you need. The manual lists over 80 array functions. Yes, 80. Even experienced developers regularly discover functions they haven't used before. The key is knowing they exist, not memorizing them all.*