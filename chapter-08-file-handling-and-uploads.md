# Chapter 8: File Handling and Uploads - Working with the File System

## Files: The Permanent Memory

Databases are great, but sometimes you just need to work with files. Configuration files, logs, uploads, exports, caches—files are everywhere in web development. PHP started as a tool for managing files on web servers, and it shows. The language has more file-handling functions than a Swiss Army knife has tools.

But here's the thing about files: they're deceptively dangerous. A mishandled file upload can compromise your entire server. A poorly written file operation can expose sensitive data. A surprising number of security vulnerabilities involve files in some way. So let's learn to do this right from the start.

## Reading Files: Multiple Ways to Rome

PHP offers numerous ways to read files, each with its own use case:

```php
<?php
// Method 1: file_get_contents() - Read entire file into string
$content = file_get_contents('data.txt');
echo $content;

// With context options
$opts = [
    'http' => [
        'method' => 'GET',
        'header' => "Accept: text/plain\r\n"
    ]
];
$context = stream_context_create($opts);
$content = file_get_contents('http://example.com/api', false, $context);

// Method 2: file() - Read file into array (each line is an element)
$lines = file('data.txt');
foreach ($lines as $line_number => $line) {
    echo "Line $line_number: $line";
}

// Remove newlines
$lines = file('data.txt', FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES);

// Method 3: fopen() and fgets() - Read line by line
$handle = fopen('data.txt', 'r');
if ($handle) {
    while (($line = fgets($handle)) !== false) {
        echo $line;
    }
    fclose($handle);
} else {
    echo "Error opening file";
}

// Method 4: fread() - Read specific number of bytes
$handle = fopen('data.txt', 'r');
$chunk = fread($handle, 1024); // Read 1KB
fclose($handle);

// Method 5: readfile() - Output file directly
readfile('data.txt'); // Outputs content and returns bytes read

// Method 6: SplFileObject - Object-oriented approach
$file = new SplFileObject('data.txt');
while (!$file->eof()) {
    echo $file->fgets();
}
?>
```

## Writing Files: Creating and Modifying

```php
<?php
// Method 1: file_put_contents() - Simple write
file_put_contents('output.txt', 'Hello World');

// Append to file
file_put_contents('output.txt', "\nNew line", FILE_APPEND);

// With locking
file_put_contents('output.txt', 'Data', LOCK_EX);

// Method 2: fopen() and fwrite()
$handle = fopen('output.txt', 'w'); // 'w' overwrites, 'a' appends
if ($handle) {
    fwrite($handle, "Line 1\n");
    fwrite($handle, "Line 2\n");
    fclose($handle);
}

// Method 3: Using file locking for concurrent access
$handle = fopen('counter.txt', 'c+'); // Open for reading and writing
if (flock($handle, LOCK_EX)) { // Exclusive lock
    $counter = (int)fread($handle, filesize('counter.txt'));
    $counter++;
    ftruncate($handle, 0); // Clear file
    rewind($handle); // Go to beginning
    fwrite($handle, $counter);
    flock($handle, LOCK_UN); // Release lock
}
fclose($handle);
?>
```

## File Modes: Understanding fopen() Options

```php
<?php
// Read modes
$handle = fopen('file.txt', 'r');   // Read only, pointer at beginning
$handle = fopen('file.txt', 'r+');  // Read/write, pointer at beginning

// Write modes
$handle = fopen('file.txt', 'w');   // Write only, truncates file
$handle = fopen('file.txt', 'w+');  // Read/write, truncates file

// Append modes
$handle = fopen('file.txt', 'a');   // Write only, pointer at end
$handle = fopen('file.txt', 'a+');  // Read/write, pointer at end

// Create modes
$handle = fopen('file.txt', 'x');   // Write only, fails if exists
$handle = fopen('file.txt', 'x+');  // Read/write, fails if exists

// Create or open modes
$handle = fopen('file.txt', 'c');   // Write only, doesn't truncate
$handle = fopen('file.txt', 'c+');  // Read/write, doesn't truncate

// Binary mode (important for Windows)
$handle = fopen('image.jpg', 'rb'); // Read binary
$handle = fopen('file.pdf', 'wb');  // Write binary
?>
```

## File System Operations

```php
<?php
// Check if file exists
if (file_exists('data.txt')) {
    echo "File exists";
}

// Check if readable/writable
if (is_readable('data.txt')) {
    echo "File is readable";
}

if (is_writable('data.txt')) {
    echo "File is writable";
}

// File information
echo filesize('data.txt') . " bytes\n";
echo "Last modified: " . date('Y-m-d H:i:s', filemtime('data.txt')) . "\n";
echo "Last accessed: " . date('Y-m-d H:i:s', fileatime('data.txt')) . "\n";
echo "Created: " . date('Y-m-d H:i:s', filectime('data.txt')) . "\n";

// File type
if (is_file('data.txt')) {
    echo "It's a regular file";
}

if (is_dir('uploads')) {
    echo "It's a directory";
}

if (is_link('shortcut')) {
    echo "It's a symbolic link";
}

// File permissions
echo substr(sprintf('%o', fileperms('data.txt')), -4); // e.g., 0644
chmod('data.txt', 0755); // Change permissions

// Copy, rename, delete
copy('source.txt', 'destination.txt');
rename('oldname.txt', 'newname.txt'); // Also moves files
unlink('file.txt'); // Delete file

// Touch file (create or update timestamp)
touch('file.txt'); // Current time
touch('file.txt', time() - 3600); // One hour ago

// Get file extension
$ext = pathinfo('document.pdf', PATHINFO_EXTENSION); // 'pdf'

// Get file info
$info = pathinfo('/path/to/file.txt');
// $info['dirname']   = '/path/to'
// $info['basename']  = 'file.txt'
// $info['extension'] = 'txt'
// $info['filename']  = 'file'

// Real path (resolves symlinks and ..)
$real_path = realpath('../uploads/file.txt');
?>
```

## Working with Directories

```php
<?php
// Create directory
mkdir('uploads'); // Basic
mkdir('path/to/directory', 0755, true); // Recursive with permissions

// Remove directory
rmdir('uploads'); // Must be empty

// Remove directory recursively
function deleteDirectory($dir) {
    if (!file_exists($dir)) {
        return true;
    }

    if (!is_dir($dir)) {
        return unlink($dir);
    }

    foreach (scandir($dir) as $item) {
        if ($item == '.' || $item == '..') {
            continue;
        }

        if (!deleteDirectory($dir . DIRECTORY_SEPARATOR . $item)) {
            return false;
        }
    }

    return rmdir($dir);
}

// List directory contents
$files = scandir('uploads');
foreach ($files as $file) {
    if ($file != '.' && $file != '..') {
        echo $file . "\n";
    }
}

// Using glob for pattern matching
$images = glob('uploads/*.{jpg,jpeg,png,gif}', GLOB_BRACE);
$all_files = glob('uploads/*');
$php_files = glob('src/**/*.php'); // Recursive in some systems

// DirectoryIterator
$dir = new DirectoryIterator('uploads');
foreach ($dir as $fileinfo) {
    if (!$fileinfo->isDot()) {
        echo $fileinfo->getFilename() . "\n";
        echo "Size: " . $fileinfo->getSize() . "\n";
        echo "Modified: " . date('Y-m-d', $fileinfo->getMTime()) . "\n";
    }
}

// RecursiveDirectoryIterator for nested directories
$iterator = new RecursiveIteratorIterator(
    new RecursiveDirectoryIterator('src')
);

foreach ($iterator as $file) {
    if ($file->isFile()) {
        echo $file->getPathname() . "\n";
    }
}
?>
```

## File Uploads: The Danger Zone

File uploads are where things get serious. One mistake and you've given attackers a foothold on your server.

### Basic File Upload Form

```html
<!DOCTYPE html>
<html>
<head>
    <title>File Upload</title>
</head>
<body>
    <form action="upload.php" method="POST" enctype="multipart/form-data">
        <!-- Single file -->
        <input type="file" name="upload" accept="image/*">

        <!-- Multiple files -->
        <input type="file" name="uploads[]" multiple accept=".jpg,.jpeg,.png,.gif">

        <!-- Max file size hint (not enforced by browser) -->
        <input type="hidden" name="MAX_FILE_SIZE" value="5242880">

        <input type="submit" value="Upload">
    </form>
</body>
</html>
```

### Secure File Upload Handler

```php
<?php
class FileUploadHandler {
    private $upload_dir;
    private $max_size = 5242880; // 5MB
    private $allowed_types = [];
    private $allowed_extensions = [];
    private $errors = [];

    public function __construct($upload_dir = 'uploads/') {
        $this->upload_dir = $upload_dir;
        $this->createUploadDirectory();
    }

    public function setAllowedTypes($types) {
        $this->allowed_types = $types;
        return $this;
    }

    public function setAllowedExtensions($extensions) {
        $this->allowed_extensions = array_map('strtolower', $extensions);
        return $this;
    }

    public function setMaxSize($bytes) {
        $this->max_size = $bytes;
        return $this;
    }

    public function upload($file) {
        $this->errors = [];

        // Check upload errors
        if ($file['error'] !== UPLOAD_ERR_OK) {
            $this->errors[] = $this->getUploadError($file['error']);
            return false;
        }

        // Validate file size
        if ($file['size'] > $this->max_size) {
            $this->errors[] = 'File exceeds maximum size of ' . $this->formatBytes($this->max_size);
            return false;
        }

        // Validate file extension
        $extension = $this->getSecureExtension($file['name']);
        if (!empty($this->allowed_extensions) && !in_array($extension, $this->allowed_extensions)) {
            $this->errors[] = 'File type not allowed. Allowed: ' . implode(', ', $this->allowed_extensions);
            return false;
        }

        // Validate MIME type
        $mime_type = $this->getSecureMimeType($file['tmp_name']);
        if (!empty($this->allowed_types) && !in_array($mime_type, $this->allowed_types)) {
            $this->errors[] = 'Invalid file type';
            return false;
        }

        // Additional validation for images
        if ($this->isImage($mime_type)) {
            if (!$this->validateImage($file['tmp_name'])) {
                $this->errors[] = 'Invalid image file';
                return false;
            }
        }

        // Check for PHP in file content (security check)
        if ($this->containsPHP($file['tmp_name'])) {
            $this->errors[] = 'File contains potentially malicious code';
            return false;
        }

        // Generate secure filename
        $filename = $this->generateSecureFilename($extension);
        $destination = $this->upload_dir . $filename;

        // Move uploaded file
        if (move_uploaded_file($file['tmp_name'], $destination)) {
            // Set secure permissions
            chmod($destination, 0644);

            return [
                'success' => true,
                'filename' => $filename,
                'original_name' => $file['name'],
                'size' => $file['size'],
                'type' => $mime_type,
                'path' => $destination
            ];
        }

        $this->errors[] = 'Failed to move uploaded file';
        return false;
    }

    public function uploadMultiple($files) {
        $results = [];

        // Restructure $_FILES array for multiple uploads
        $file_count = count($files['name']);
        for ($i = 0; $i < $file_count; $i++) {
            $file = [
                'name' => $files['name'][$i],
                'type' => $files['type'][$i],
                'tmp_name' => $files['tmp_name'][$i],
                'error' => $files['error'][$i],
                'size' => $files['size'][$i]
            ];

            $results[] = $this->upload($file);
        }

        return $results;
    }

    private function createUploadDirectory() {
        if (!is_dir($this->upload_dir)) {
            mkdir($this->upload_dir, 0755, true);
        }

        // Protect directory with .htaccess
        $htaccess = $this->upload_dir . '.htaccess';
        if (!file_exists($htaccess)) {
            file_put_contents($htaccess, "Options -Indexes\nOptions -ExecCGI\nAddHandler cgi-script .php .pl .jsp .asp .sh .cgi\n");
        }
    }

    private function getSecureExtension($filename) {
        // Get extension from filename
        $parts = explode('.', $filename);
        $extension = strtolower(end($parts));

        // Remove any non-alphanumeric characters
        $extension = preg_replace('/[^a-z0-9]/', '', $extension);

        // Check for double extensions
        if (count($parts) > 2) {
            // Check for dangerous double extensions like .php.jpg
            $all_extensions = array_slice($parts, -2);
            if (in_array('php', array_map('strtolower', $all_extensions))) {
                return false;
            }
        }

        return $extension;
    }

    private function getSecureMimeType($file_path) {
        // Use multiple methods for better security
        $finfo = finfo_open(FILEINFO_MIME_TYPE);
        $mime_type = finfo_file($finfo, $file_path);
        finfo_close($finfo);

        // Verify with getimagesize for images
        if (strpos($mime_type, 'image/') === 0) {
            $image_info = @getimagesize($file_path);
            if ($image_info === false) {
                return 'application/octet-stream'; // Not really an image
            }
        }

        return $mime_type;
    }

    private function isImage($mime_type) {
        return strpos($mime_type, 'image/') === 0;
    }

    private function validateImage($file_path) {
        $image_info = @getimagesize($file_path);
        if ($image_info === false) {
            return false;
        }

        // Check for reasonable dimensions
        $width = $image_info[0];
        $height = $image_info[1];

        if ($width < 1 || $height < 1 || $width > 10000 || $height > 10000) {
            return false;
        }

        // Try to create image resource (final validation)
        switch ($image_info['mime']) {
            case 'image/jpeg':
                $img = @imagecreatefromjpeg($file_path);
                break;
            case 'image/png':
                $img = @imagecreatefrompng($file_path);
                break;
            case 'image/gif':
                $img = @imagecreatefromgif($file_path);
                break;
            default:
                return false;
        }

        if (!$img) {
            return false;
        }

        imagedestroy($img);
        return true;
    }

    private function containsPHP($file_path) {
        $content = file_get_contents($file_path);

        // Check for PHP tags
        if (preg_match('/<\?php|<\?=/i', $content)) {
            return true;
        }

        // Check for common PHP functions
        $dangerous_functions = [
            'eval', 'exec', 'system', 'shell_exec', 'passthru',
            'file_get_contents', 'file_put_contents', 'fopen'
        ];

        foreach ($dangerous_functions as $func) {
            if (stripos($content, $func) !== false) {
                return true;
            }
        }

        return false;
    }

    private function generateSecureFilename($extension) {
        // Generate unique filename
        $filename = bin2hex(random_bytes(16));
        $filename .= '_' . time();

        if ($extension) {
            $filename .= '.' . $extension;
        }

        // Ensure filename doesn't exist
        while (file_exists($this->upload_dir . $filename)) {
            $filename = bin2hex(random_bytes(16)) . '_' . time() . '.' . $extension;
        }

        return $filename;
    }

    private function formatBytes($bytes, $precision = 2) {
        $units = ['B', 'KB', 'MB', 'GB'];
        $bytes = max($bytes, 0);
        $pow = floor(($bytes ? log($bytes) : 0) / log(1024));
        $pow = min($pow, count($units) - 1);
        return round($bytes / (1024 ** $pow), $precision) . ' ' . $units[$pow];
    }

    private function getUploadError($error_code) {
        $errors = [
            UPLOAD_ERR_INI_SIZE => 'File exceeds upload_max_filesize directive',
            UPLOAD_ERR_FORM_SIZE => 'File exceeds MAX_FILE_SIZE directive',
            UPLOAD_ERR_PARTIAL => 'File was only partially uploaded',
            UPLOAD_ERR_NO_FILE => 'No file was uploaded',
            UPLOAD_ERR_NO_TMP_DIR => 'Missing temporary folder',
            UPLOAD_ERR_CANT_WRITE => 'Failed to write file to disk',
            UPLOAD_ERR_EXTENSION => 'A PHP extension stopped the upload'
        ];

        return $errors[$error_code] ?? 'Unknown upload error';
    }

    public function getErrors() {
        return $this->errors;
    }
}

// Usage
if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_FILES['upload'])) {
    $uploader = new FileUploadHandler('uploads/');
    $uploader->setAllowedExtensions(['jpg', 'jpeg', 'png', 'gif', 'pdf'])
             ->setAllowedTypes(['image/jpeg', 'image/png', 'image/gif', 'application/pdf'])
             ->setMaxSize(5 * 1024 * 1024); // 5MB

    $result = $uploader->upload($_FILES['upload']);

    if ($result) {
        echo "File uploaded successfully: " . $result['filename'];
    } else {
        echo "Upload failed: " . implode(', ', $uploader->getErrors());
    }
}
?>
```

## Image Manipulation

```php
<?php
class ImageProcessor {
    private $image;
    private $width;
    private $height;
    private $type;

    public function load($file_path) {
        $info = getimagesize($file_path);
        if (!$info) {
            throw new Exception('Invalid image file');
        }

        $this->width = $info[0];
        $this->height = $info[1];
        $this->type = $info[2];

        switch ($this->type) {
            case IMAGETYPE_JPEG:
                $this->image = imagecreatefromjpeg($file_path);
                break;
            case IMAGETYPE_PNG:
                $this->image = imagecreatefrompng($file_path);
                break;
            case IMAGETYPE_GIF:
                $this->image = imagecreatefromgif($file_path);
                break;
            default:
                throw new Exception('Unsupported image type');
        }

        return $this;
    }

    public function resize($width, $height, $maintain_aspect = true) {
        if ($maintain_aspect) {
            $ratio = min($width / $this->width, $height / $this->height);
            $new_width = $this->width * $ratio;
            $new_height = $this->height * $ratio;
        } else {
            $new_width = $width;
            $new_height = $height;
        }

        $new_image = imagecreatetruecolor($new_width, $new_height);

        // Preserve transparency for PNG and GIF
        if ($this->type == IMAGETYPE_PNG || $this->type == IMAGETYPE_GIF) {
            imagecolortransparent($new_image, imagecolorallocatealpha($new_image, 0, 0, 0, 127));
            imagealphablending($new_image, false);
            imagesavealpha($new_image, true);
        }

        imagecopyresampled(
            $new_image, $this->image,
            0, 0, 0, 0,
            $new_width, $new_height,
            $this->width, $this->height
        );

        imagedestroy($this->image);
        $this->image = $new_image;
        $this->width = $new_width;
        $this->height = $new_height;

        return $this;
    }

    public function crop($x, $y, $width, $height) {
        $cropped = imagecreatetruecolor($width, $height);

        // Preserve transparency
        if ($this->type == IMAGETYPE_PNG || $this->type == IMAGETYPE_GIF) {
            imagecolortransparent($cropped, imagecolorallocatealpha($cropped, 0, 0, 0, 127));
            imagealphablending($cropped, false);
            imagesavealpha($cropped, true);
        }

        imagecopy($cropped, $this->image, 0, 0, $x, $y, $width, $height);

        imagedestroy($this->image);
        $this->image = $cropped;
        $this->width = $width;
        $this->height = $height;

        return $this;
    }

    public function rotate($degrees, $bg_color = 0xFFFFFF) {
        $this->image = imagerotate($this->image, $degrees, $bg_color);
        $this->width = imagesx($this->image);
        $this->height = imagesy($this->image);
        return $this;
    }

    public function watermark($watermark_path, $position = 'bottom-right', $opacity = 50) {
        $watermark = imagecreatefrompng($watermark_path);
        $wm_width = imagesx($watermark);
        $wm_height = imagesy($watermark);

        // Calculate position
        switch ($position) {
            case 'top-left':
                $x = 10;
                $y = 10;
                break;
            case 'top-right':
                $x = $this->width - $wm_width - 10;
                $y = 10;
                break;
            case 'bottom-left':
                $x = 10;
                $y = $this->height - $wm_height - 10;
                break;
            case 'bottom-right':
                $x = $this->width - $wm_width - 10;
                $y = $this->height - $wm_height - 10;
                break;
            case 'center':
                $x = ($this->width - $wm_width) / 2;
                $y = ($this->height - $wm_height) / 2;
                break;
        }

        imagecopymerge($this->image, $watermark, $x, $y, 0, 0, $wm_width, $wm_height, $opacity);
        imagedestroy($watermark);

        return $this;
    }

    public function createThumbnail($thumb_width, $thumb_height) {
        $ratio = min($thumb_width / $this->width, $thumb_height / $this->height);
        $new_width = $this->width * $ratio;
        $new_height = $this->height * $ratio;

        $thumb = imagecreatetruecolor($thumb_width, $thumb_height);

        // White background
        $white = imagecolorallocate($thumb, 255, 255, 255);
        imagefill($thumb, 0, 0, $white);

        // Center the resized image
        $x = ($thumb_width - $new_width) / 2;
        $y = ($thumb_height - $new_height) / 2;

        imagecopyresampled(
            $thumb, $this->image,
            $x, $y, 0, 0,
            $new_width, $new_height,
            $this->width, $this->height
        );

        return $thumb;
    }

    public function save($file_path, $quality = 90) {
        $extension = strtolower(pathinfo($file_path, PATHINFO_EXTENSION));

        switch ($extension) {
            case 'jpg':
            case 'jpeg':
                imagejpeg($this->image, $file_path, $quality);
                break;
            case 'png':
                imagepng($this->image, $file_path, floor($quality / 10));
                break;
            case 'gif':
                imagegif($this->image, $file_path);
                break;
            default:
                throw new Exception('Unsupported output format');
        }

        return $this;
    }

    public function output($type = 'jpeg', $quality = 90) {
        switch ($type) {
            case 'jpeg':
            case 'jpg':
                header('Content-Type: image/jpeg');
                imagejpeg($this->image, null, $quality);
                break;
            case 'png':
                header('Content-Type: image/png');
                imagepng($this->image, null, floor($quality / 10));
                break;
            case 'gif':
                header('Content-Type: image/gif');
                imagegif($this->image);
                break;
        }
    }

    public function __destruct() {
        if ($this->image) {
            imagedestroy($this->image);
        }
    }
}

// Usage
try {
    $processor = new ImageProcessor();
    $processor->load('uploads/photo.jpg')
              ->resize(800, 600)
              ->watermark('watermark.png', 'bottom-right', 30)
              ->save('uploads/photo_processed.jpg', 85);

    // Create thumbnail
    $processor->load('uploads/photo.jpg')
              ->resize(200, 200, true)
              ->save('uploads/photo_thumb.jpg', 80);

} catch (Exception $e) {
    echo "Error: " . $e->getMessage();
}
?>
```

## CSV File Handling

```php
<?php
class CSVHandler {
    private $file_path;
    private $delimiter = ',';
    private $enclosure = '"';
    private $escape = '\\';

    public function __construct($file_path) {
        $this->file_path = $file_path;
    }

    public function read($has_header = true) {
        if (!file_exists($this->file_path)) {
            throw new Exception('File not found');
        }

        $data = [];
        $header = null;

        if (($handle = fopen($this->file_path, 'r')) !== false) {
            if ($has_header) {
                $header = fgetcsv($handle, 0, $this->delimiter, $this->enclosure, $this->escape);
            }

            while (($row = fgetcsv($handle, 0, $this->delimiter, $this->enclosure, $this->escape)) !== false) {
                if ($header) {
                    // Combine with header to create associative array
                    $data[] = array_combine($header, $row);
                } else {
                    $data[] = $row;
                }
            }

            fclose($handle);
        }

        return $data;
    }

    public function write($data, $header = null) {
        $handle = fopen($this->file_path, 'w');

        if (!$handle) {
            throw new Exception('Cannot open file for writing');
        }

        // Write header
        if ($header) {
            fputcsv($handle, $header, $this->delimiter, $this->enclosure, $this->escape);
        } elseif (!empty($data) && is_array($data[0]) && $this->isAssoc($data[0])) {
            // Extract header from associative array
            fputcsv($handle, array_keys($data[0]), $this->delimiter, $this->enclosure, $this->escape);
        }

        // Write data
        foreach ($data as $row) {
            fputcsv($handle, $row, $this->delimiter, $this->enclosure, $this->escape);
        }

        fclose($handle);
        return true;
    }

    public function append($row) {
        $handle = fopen($this->file_path, 'a');

        if (!$handle) {
            throw new Exception('Cannot open file for appending');
        }

        fputcsv($handle, $row, $this->delimiter, $this->enclosure, $this->escape);
        fclose($handle);

        return true;
    }

    public function stream($filename = 'export.csv') {
        header('Content-Type: text/csv');
        header('Content-Disposition: attachment; filename="' . $filename . '"');
        header('Pragma: no-cache');
        header('Expires: 0');

        readfile($this->file_path);
    }

    public function generateFromQuery($query_result, $filename = 'export.csv') {
        header('Content-Type: text/csv');
        header('Content-Disposition: attachment; filename="' . $filename . '"');

        $output = fopen('php://output', 'w');

        // Write header
        if (!empty($query_result)) {
            fputcsv($output, array_keys($query_result[0]));
        }

        // Write data
        foreach ($query_result as $row) {
            fputcsv($output, $row);
        }

        fclose($output);
    }

    private function isAssoc($array) {
        return array_keys($array) !== range(0, count($array) - 1);
    }

    public function setDelimiter($delimiter) {
        $this->delimiter = $delimiter;
        return $this;
    }

    public function detectDelimiter() {
        $delimiters = [',', ';', "\t", '|'];
        $counts = [];

        $line = fgets(fopen($this->file_path, 'r'));

        foreach ($delimiters as $delimiter) {
            $counts[$delimiter] = substr_count($line, $delimiter);
        }

        $this->delimiter = array_search(max($counts), $counts);
        return $this->delimiter;
    }
}

// Usage
$csv = new CSVHandler('data.csv');

// Read CSV
$data = $csv->read(true);
print_r($data);

// Write CSV
$new_data = [
    ['name' => 'John', 'age' => 30, 'city' => 'New York'],
    ['name' => 'Jane', 'age' => 25, 'city' => 'Los Angeles']
];
$csv->write($new_data);

// Stream CSV to browser
$csv->stream('download.csv');
?>
```

## File Locking and Concurrent Access

```php
<?php
class FileLock {
    private $file_path;
    private $lock_file;
    private $handle;

    public function __construct($file_path) {
        $this->file_path = $file_path;
        $this->lock_file = $file_path . '.lock';
    }

    public function acquireLock($timeout = 10) {
        $start = time();

        while (time() - $start < $timeout) {
            $this->handle = @fopen($this->lock_file, 'x');
            if ($this->handle !== false) {
                // Got the lock
                fwrite($this->handle, getmypid());
                return true;
            }

            // Check if lock is stale
            if (file_exists($this->lock_file)) {
                $lock_time = filemtime($this->lock_file);
                if (time() - $lock_time > 60) { // Lock older than 60 seconds
                    // Remove stale lock
                    unlink($this->lock_file);
                    continue;
                }
            }

            usleep(100000); // Wait 100ms
        }

        return false;
    }

    public function releaseLock() {
        if ($this->handle) {
            fclose($this->handle);
            if (file_exists($this->lock_file)) {
                unlink($this->lock_file);
            }
        }
    }

    public function readWithLock() {
        if (!$this->acquireLock()) {
            throw new Exception('Could not acquire lock');
        }

        try {
            $content = file_get_contents($this->file_path);
            return $content;
        } finally {
            $this->releaseLock();
        }
    }

    public function writeWithLock($data) {
        if (!$this->acquireLock()) {
            throw new Exception('Could not acquire lock');
        }

        try {
            file_put_contents($this->file_path, $data);
            return true;
        } finally {
            $this->releaseLock();
        }
    }
}

// Alternative using flock
class FileLocker {
    public static function readFile($file_path) {
        $handle = fopen($file_path, 'r');
        if (!$handle) {
            return false;
        }

        if (flock($handle, LOCK_SH)) { // Shared lock for reading
            $content = fread($handle, filesize($file_path));
            flock($handle, LOCK_UN); // Release lock
            fclose($handle);
            return $content;
        }

        fclose($handle);
        return false;
    }

    public static function writeFile($file_path, $data) {
        $handle = fopen($file_path, 'c');
        if (!$handle) {
            return false;
        }

        if (flock($handle, LOCK_EX)) { // Exclusive lock for writing
            ftruncate($handle, 0);
            rewind($handle);
            fwrite($handle, $data);
            fflush($handle); // Flush output before releasing lock
            flock($handle, LOCK_UN);
            fclose($handle);
            return true;
        }

        fclose($handle);
        return false;
    }

    public static function appendFile($file_path, $data) {
        $handle = fopen($file_path, 'a');
        if (!$handle) {
            return false;
        }

        if (flock($handle, LOCK_EX)) {
            fwrite($handle, $data);
            fflush($handle);
            flock($handle, LOCK_UN);
            fclose($handle);
            return true;
        }

        fclose($handle);
        return false;
    }
}
?>
```

## Working with ZIP Archives

```php
<?php
class ZipManager {
    private $zip;

    public function __construct() {
        $this->zip = new ZipArchive();
    }

    public function create($zip_file, $files) {
        if ($this->zip->open($zip_file, ZipArchive::CREATE) !== true) {
            throw new Exception('Cannot create ZIP file');
        }

        foreach ($files as $file) {
            if (is_array($file)) {
                // Array format: ['path' => 'file.txt', 'name' => 'renamed.txt']
                $this->zip->addFile($file['path'], $file['name']);
            } else {
                // Just file path
                $this->zip->addFile($file, basename($file));
            }
        }

        $this->zip->close();
        return true;
    }

    public function extract($zip_file, $destination) {
        if ($this->zip->open($zip_file) !== true) {
            throw new Exception('Cannot open ZIP file');
        }

        $this->zip->extractTo($destination);
        $this->zip->close();
        return true;
    }

    public function addDirectory($zip_file, $directory) {
        if ($this->zip->open($zip_file, ZipArchive::CREATE) !== true) {
            throw new Exception('Cannot create ZIP file');
        }

        $this->addDirectoryRecursive($directory, basename($directory));
        $this->zip->close();
        return true;
    }

    private function addDirectoryRecursive($directory, $zip_path) {
        $iterator = new RecursiveIteratorIterator(
            new RecursiveDirectoryIterator($directory),
            RecursiveIteratorIterator::LEAVES_ONLY
        );

        foreach ($iterator as $file) {
            if (!$file->isDir()) {
                $file_path = $file->getRealPath();
                $relative_path = $zip_path . '/' . substr($file_path, strlen($directory) + 1);
                $this->zip->addFile($file_path, $relative_path);
            }
        }
    }

    public function listContents($zip_file) {
        if ($this->zip->open($zip_file) !== true) {
            throw new Exception('Cannot open ZIP file');
        }

        $files = [];
        for ($i = 0; $i < $this->zip->numFiles; $i++) {
            $stat = $this->zip->statIndex($i);
            $files[] = [
                'name' => $stat['name'],
                'size' => $stat['size'],
                'compressed_size' => $stat['comp_size'],
                'modified' => date('Y-m-d H:i:s', $stat['mtime'])
            ];
        }

        $this->zip->close();
        return $files;
    }

    public function download($zip_file) {
        if (!file_exists($zip_file)) {
            throw new Exception('ZIP file not found');
        }

        header('Content-Type: application/zip');
        header('Content-Disposition: attachment; filename="' . basename($zip_file) . '"');
        header('Content-Length: ' . filesize($zip_file));
        header('Pragma: no-cache');
        header('Expires: 0');

        readfile($zip_file);
        exit;
    }
}

// Usage
$zip = new ZipManager();

// Create ZIP
$files = [
    'document.pdf',
    ['path' => 'image.jpg', 'name' => 'photo.jpg'],
    'report.docx'
];
$zip->create('archive.zip', $files);

// Add entire directory
$zip->addDirectory('backup.zip', 'uploads/');

// Extract ZIP
$zip->extract('archive.zip', 'extracted/');

// List contents
$contents = $zip->listContents('archive.zip');
print_r($contents);
?>
```

## Log File Management

```php
<?php
class Logger {
    private $log_file;
    private $max_size = 10485760; // 10MB
    private $max_files = 5;

    public function __construct($log_file) {
        $this->log_file = $log_file;
        $this->ensureLogDirectory();
    }

    public function log($message, $level = 'INFO') {
        $this->rotateIfNeeded();

        $timestamp = date('Y-m-d H:i:s');
        $formatted = "[$timestamp] [$level] $message" . PHP_EOL;

        file_put_contents($this->log_file, $formatted, FILE_APPEND | LOCK_EX);
    }

    public function info($message) {
        $this->log($message, 'INFO');
    }

    public function warning($message) {
        $this->log($message, 'WARNING');
    }

    public function error($message) {
        $this->log($message, 'ERROR');
    }

    public function debug($message) {
        $this->log($message, 'DEBUG');
    }

    private function rotateIfNeeded() {
        if (!file_exists($this->log_file)) {
            return;
        }

        if (filesize($this->log_file) >= $this->max_size) {
            $this->rotate();
        }
    }

    private function rotate() {
        // Delete oldest file if at max
        $oldest_file = $this->log_file . '.' . $this->max_files;
        if (file_exists($oldest_file)) {
            unlink($oldest_file);
        }

        // Rotate existing files
        for ($i = $this->max_files - 1; $i >= 1; $i--) {
            $old_file = $this->log_file . '.' . $i;
            $new_file = $this->log_file . '.' . ($i + 1);

            if (file_exists($old_file)) {
                rename($old_file, $new_file);
            }
        }

        // Move current log to .1
        rename($this->log_file, $this->log_file . '.1');
    }

    private function ensureLogDirectory() {
        $dir = dirname($this->log_file);
        if (!is_dir($dir)) {
            mkdir($dir, 0755, true);
        }
    }

    public function tail($lines = 100) {
        if (!file_exists($this->log_file)) {
            return [];
        }

        $file = new SplFileObject($this->log_file);
        $file->seek(PHP_INT_MAX);
        $total_lines = $file->key();

        $start_line = max(0, $total_lines - $lines);
        $result = [];

        $file->seek($start_line);
        while (!$file->eof()) {
            $result[] = trim($file->current());
            $file->next();
        }

        return array_filter($result);
    }

    public function search($pattern, $level = null) {
        if (!file_exists($this->log_file)) {
            return [];
        }

        $results = [];
        $handle = fopen($this->log_file, 'r');

        while (($line = fgets($handle)) !== false) {
            if ($level && strpos($line, "[$level]") === false) {
                continue;
            }

            if (stripos($line, $pattern) !== false) {
                $results[] = trim($line);
            }
        }

        fclose($handle);
        return $results;
    }

    public function clean($days = 30) {
        $pattern = $this->log_file . '*';
        $files = glob($pattern);
        $cutoff = time() - ($days * 86400);

        foreach ($files as $file) {
            if (filemtime($file) < $cutoff) {
                unlink($file);
            }
        }
    }
}

// Usage
$logger = new Logger('logs/app.log');

$logger->info('Application started');
$logger->error('Database connection failed');
$logger->debug('User data: ' . json_encode(['id' => 123, 'name' => 'John']));

// View recent logs
$recent = $logger->tail(50);
foreach ($recent as $line) {
    echo $line . "\n";
}

// Search for errors
$errors = $logger->search('', 'ERROR');
?>
```

## Security Best Practices

```php
<?php
// 1. Never trust user input for file operations
$file = basename($_GET['file']); // Remove directory traversal
$allowed_dir = '/var/www/uploads/';
$file_path = realpath($allowed_dir . $file);

// Ensure file is within allowed directory
if (strpos($file_path, $allowed_dir) !== 0) {
    die('Access denied');
}

// 2. Validate file uploads thoroughly
function isValidUpload($file) {
    // Check error
    if ($file['error'] !== UPLOAD_ERR_OK) {
        return false;
    }

    // Check is uploaded file
    if (!is_uploaded_file($file['tmp_name'])) {
        return false;
    }

    // Check size
    if ($file['size'] > 5242880) { // 5MB
        return false;
    }

    // Check extension
    $allowed = ['jpg', 'jpeg', 'png', 'gif', 'pdf'];
    $ext = strtolower(pathinfo($file['name'], PATHINFO_EXTENSION));
    if (!in_array($ext, $allowed)) {
        return false;
    }

    // Check MIME type
    $finfo = finfo_open(FILEINFO_MIME_TYPE);
    $mime = finfo_file($finfo, $file['tmp_name']);
    finfo_close($finfo);

    $allowed_mimes = [
        'image/jpeg', 'image/png', 'image/gif', 'application/pdf'
    ];

    if (!in_array($mime, $allowed_mimes)) {
        return false;
    }

    return true;
}

// 3. Set proper permissions
function secureFile($file_path) {
    // Remove execute permissions
    chmod($file_path, 0644);

    // For directories
    if (is_dir($file_path)) {
        chmod($file_path, 0755);
    }
}

// 4. Use safe file naming
function sanitizeFilename($filename) {
    // Remove path components
    $filename = basename($filename);

    // Remove special characters
    $filename = preg_replace('/[^a-zA-Z0-9._-]/', '', $filename);

    // Ensure it doesn't start with a dot
    $filename = ltrim($filename, '.');

    // Add random component to prevent collisions
    $parts = pathinfo($filename);
    $filename = $parts['filename'] . '_' . uniqid() . '.' . $parts['extension'];

    return $filename;
}

// 5. Serve files safely
function serveFile($file_path) {
    // Validate file exists and is readable
    if (!file_exists($file_path) || !is_readable($file_path)) {
        header('HTTP/1.0 404 Not Found');
        exit;
    }

    // Get MIME type
    $finfo = finfo_open(FILEINFO_MIME_TYPE);
    $mime = finfo_file($finfo, $file_path);
    finfo_close($finfo);

    // Set headers
    header('Content-Type: ' . $mime);
    header('Content-Length: ' . filesize($file_path));
    header('Content-Disposition: inline; filename="' . basename($file_path) . '"');

    // Prevent caching of sensitive files
    header('Cache-Control: no-cache, no-store, must-revalidate');
    header('Pragma: no-cache');
    header('Expires: 0');

    // Output file
    readfile($file_path);
    exit;
}
?>
```

## Exercises

### Exercise 1: File Manager
Create a web-based file manager that:
- Lists files and directories
- Allows upload, download, delete
- Shows file information
- Implements proper security

### Exercise 2: Log Analyzer
Build a log file analyzer that:
- Parses various log formats
- Generates statistics
- Finds patterns and anomalies
- Creates visual reports

### Exercise 3: Backup System
Create an automated backup system:
- Backs up specified directories
- Compresses backups
- Rotates old backups
- Supports incremental backups

### Exercise 4: Image Gallery
Build an image gallery that:
- Accepts multiple image uploads
- Creates thumbnails automatically
- Supports different views
- Implements lazy loading

### Exercise 5: Document Converter
Create a document processing system:
- Converts between formats (using libraries)
- Extracts text from documents
- Generates PDFs
- Adds watermarks

## Summary

File handling is fundamental to web applications, but it's also a minefield of security risks. We've covered:

- **Reading and writing** files safely
- **Directory operations** and navigation
- **File uploads** with comprehensive security
- **Image manipulation** and processing
- **CSV handling** for data import/export
- **ZIP archives** for compression
- **Log management** and rotation
- **Security best practices** to prevent vulnerabilities

Remember: Every file operation is a potential security risk. Always validate, sanitize, and verify. Never trust user input for file paths. Always check permissions. And when in doubt, be more restrictive rather than less.

Next in Chapter 9, we'll explore error handling and debugging—essential skills for maintaining robust applications and quickly solving problems when they inevitably occur.

---

*Pro tip: The most dangerous line in any file upload script is `move_uploaded_file($_FILES['upload']['tmp_name'], $_FILES['upload']['name'])`. Never, ever use the original filename directly. This simple mistake has led to countless server compromises. Always sanitize, always rename, always validate.*