# Chapter 26: File Uploads and Media Management

Welcome to the world of file handling in modern web applications! This chapter covers everything you need to know about accepting, processing, storing, and serving files in GetItDone. We'll build a robust file upload system with security measures, image processing, cloud storage integration, and efficient media management.

## Understanding File Uploads in PHP

File uploads are a critical feature in most web applications, but they also present significant security and performance challenges. We'll address:

- **Security Concerns**: Validating file types, preventing malicious uploads
- **Storage Strategies**: Local vs. cloud storage, CDN integration
- **Performance**: Chunked uploads, async processing, thumbnails
- **User Experience**: Progress bars, drag-and-drop, previews
- **Organization**: File categorization, tagging, searching

## Database Schema for File Management

Let's create our file management tables:

```php
<?php
// app/Database/Migrations/2024_01_26_create_files_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateFilesTable extends Migration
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
            'uuid' => [
                'type' => 'VARCHAR',
                'constraint' => 36,
                'unique' => true,
            ],
            'user_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
            ],
            'original_name' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
            ],
            'stored_name' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
            ],
            'file_path' => [
                'type' => 'VARCHAR',
                'constraint' => 500,
            ],
            'mime_type' => [
                'type' => 'VARCHAR',
                'constraint' => 100,
            ],
            'file_size' => [
                'type' => 'BIGINT',
                'constraint' => 20,
            ],
            'extension' => [
                'type' => 'VARCHAR',
                'constraint' => 10,
            ],
            'storage_driver' => [
                'type' => 'ENUM',
                'constraint' => ['local', 's3', 'gcs', 'azure'],
                'default' => 'local',
            ],
            'visibility' => [
                'type' => 'ENUM',
                'constraint' => ['public', 'private'],
                'default' => 'private',
            ],
            'metadata' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'hash' => [
                'type' => 'VARCHAR',
                'constraint' => 64,
                'null' => true,
            ],
            'virus_scanned' => [
                'type' => 'BOOLEAN',
                'default' => false,
            ],
            'virus_scan_result' => [
                'type' => 'VARCHAR',
                'constraint' => 50,
                'null' => true,
            ],
            'downloads' => [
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
            'deleted_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
        ]);

        $this->forge->addPrimaryKey('id');
        $this->forge->addUniqueKey('uuid');
        $this->forge->addKey('user_id');
        $this->forge->addKey('mime_type');
        $this->forge->addKey('extension');
        $this->forge->addKey('hash');
        $this->forge->addKey(['created_at', 'deleted_at']);
        $this->forge->createTable('files');
    }

    public function down()
    {
        $this->forge->dropTable('files');
    }
}
```

File attachments junction table:

```php
<?php
// app/Database/Migrations/2024_01_26_create_attachments_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateAttachmentsTable extends Migration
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
            'file_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
            ],
            'attachable_type' => [
                'type' => 'VARCHAR',
                'constraint' => 50,
            ],
            'attachable_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
            ],
            'field_name' => [
                'type' => 'VARCHAR',
                'constraint' => 50,
                'null' => true,
            ],
            'display_order' => [
                'type' => 'INT',
                'constraint' => 11,
                'default' => 0,
            ],
            'caption' => [
                'type' => 'VARCHAR',
                'constraint' => 500,
                'null' => true,
            ],
            'created_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
        ]);

        $this->forge->addPrimaryKey('id');
        $this->forge->addKey('file_id');
        $this->forge->addKey(['attachable_type', 'attachable_id']);
        $this->forge->addKey('field_name');
        $this->forge->createTable('attachments');
    }

    public function down()
    {
        $this->forge->dropTable('attachments');
    }
}
```

Image variants for thumbnails:

```php
<?php
// app/Database/Migrations/2024_01_26_create_image_variants_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateImageVariantsTable extends Migration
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
            'original_file_id' => [
                'type' => 'INT',
                'constraint' => 11,
                'unsigned' => true,
            ],
            'variant_name' => [
                'type' => 'VARCHAR',
                'constraint' => 50,
            ],
            'file_path' => [
                'type' => 'VARCHAR',
                'constraint' => 500,
            ],
            'width' => [
                'type' => 'INT',
                'constraint' => 11,
            ],
            'height' => [
                'type' => 'INT',
                'constraint' => 11,
            ],
            'file_size' => [
                'type' => 'BIGINT',
                'constraint' => 20,
            ],
            'format' => [
                'type' => 'VARCHAR',
                'constraint' => 10,
            ],
            'quality' => [
                'type' => 'INT',
                'constraint' => 3,
                'default' => 85,
            ],
            'created_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
        ]);

        $this->forge->addPrimaryKey('id');
        $this->forge->addKey('original_file_id');
        $this->forge->addKey('variant_name');
        $this->forge->addUniqueKey(['original_file_id', 'variant_name']);
        $this->forge->createTable('image_variants');
    }

    public function down()
    {
        $this->forge->dropTable('image_variants');
    }
}
```

## File Upload Service

Let's create a comprehensive file upload service:

```php
<?php
// app/Services/FileUploadService.php

namespace App\Services;

use App\Models\FileModel;
use App\Models\ImageVariantModel;
use CodeIgniter\Files\File;
use CodeIgniter\HTTP\Files\UploadedFile;
use Intervention\Image\ImageManagerStatic as Image;
use Aws\S3\S3Client;

class FileUploadService
{
    protected $fileModel;
    protected $imageVariantModel;
    protected $config;
    protected $storageDrivers = [];
    protected $allowedMimeTypes = [
        'image/jpeg', 'image/png', 'image/gif', 'image/webp',
        'application/pdf', 'text/plain', 'text/csv',
        'application/msword', 'application/vnd.openxmlformats-officedocument.wordprocessingml.document',
        'application/vnd.ms-excel', 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet',
        'application/zip', 'application/x-rar-compressed'
    ];

    protected $imageVariants = [
        'thumbnail' => ['width' => 150, 'height' => 150, 'method' => 'fit'],
        'small' => ['width' => 300, 'height' => 300, 'method' => 'resize'],
        'medium' => ['width' => 600, 'height' => 600, 'method' => 'resize'],
        'large' => ['width' => 1200, 'height' => 1200, 'method' => 'resize'],
        'preview' => ['width' => 800, 'height' => 600, 'method' => 'fit']
    ];

    public function __construct()
    {
        $this->fileModel = new FileModel();
        $this->imageVariantModel = new ImageVariantModel();
        $this->config = config('FileUpload');
        $this->initializeStorageDrivers();
    }

    /**
     * Initialize storage drivers
     */
    protected function initializeStorageDrivers()
    {
        // Local storage driver
        $this->storageDrivers['local'] = new LocalStorageDriver($this->config);

        // S3 driver
        if ($this->config->s3Enabled) {
            $this->storageDrivers['s3'] = new S3StorageDriver($this->config);
        }

        // Google Cloud Storage driver
        if ($this->config->gcsEnabled) {
            $this->storageDrivers['gcs'] = new GCSStorageDriver($this->config);
        }
    }

    /**
     * Upload a file
     */
    public function upload(UploadedFile $file, array $options = [])
    {
        // Validate file
        $validation = $this->validateFile($file, $options);
        if (!$validation['valid']) {
            return ['success' => false, 'error' => $validation['error']];
        }

        // Generate unique filename
        $uuid = $this->generateUuid();
        $storedName = $this->generateStoredName($file, $uuid);

        // Determine storage driver
        $storageDriver = $options['storage'] ?? $this->config->defaultStorage;

        // Calculate file hash for duplicate detection
        $hash = hash_file('sha256', $file->getTempName());

        // Check for duplicate
        if ($this->config->preventDuplicates) {
            $duplicate = $this->fileModel->where('hash', $hash)->first();
            if ($duplicate) {
                return [
                    'success' => true,
                    'file' => $duplicate,
                    'duplicate' => true
                ];
            }
        }

        // Store file
        $storagePath = $this->storeFile($file, $storedName, $storageDriver);

        if (!$storagePath) {
            return ['success' => false, 'error' => 'Failed to store file'];
        }

        // Extract metadata
        $metadata = $this->extractMetadata($file);

        // Save to database
        $fileData = [
            'uuid' => $uuid,
            'user_id' => session()->get('user_id'),
            'original_name' => $file->getClientName(),
            'stored_name' => $storedName,
            'file_path' => $storagePath,
            'mime_type' => $file->getClientMimeType(),
            'file_size' => $file->getSize(),
            'extension' => $file->getClientExtension(),
            'storage_driver' => $storageDriver,
            'visibility' => $options['visibility'] ?? 'private',
            'metadata' => json_encode($metadata),
            'hash' => $hash
        ];

        $fileId = $this->fileModel->insert($fileData);

        if (!$fileId) {
            // Rollback file storage
            $this->deleteStoredFile($storagePath, $storageDriver);
            return ['success' => false, 'error' => 'Failed to save file record'];
        }

        $fileData['id'] = $fileId;

        // Process image variants if applicable
        if ($this->isImage($file)) {
            $this->processImageVariants($fileData, $file);
        }

        // Queue virus scan
        if ($this->config->virusScanEnabled) {
            $this->queueVirusScan($fileId);
        }

        // Queue for CDN if enabled
        if ($this->config->cdnEnabled && $fileData['visibility'] === 'public') {
            $this->pushToCdn($fileData);
        }

        return [
            'success' => true,
            'file' => $fileData
        ];
    }

    /**
     * Upload multiple files
     */
    public function uploadMultiple(array $files, array $options = [])
    {
        $results = [];

        foreach ($files as $file) {
            if ($file instanceof UploadedFile) {
                $results[] = $this->upload($file, $options);
            }
        }

        return $results;
    }

    /**
     * Upload from URL
     */
    public function uploadFromUrl($url, array $options = [])
    {
        // Validate URL
        if (!filter_var($url, FILTER_VALIDATE_URL)) {
            return ['success' => false, 'error' => 'Invalid URL'];
        }

        // Download file to temp
        $tempFile = $this->downloadToTemp($url);

        if (!$tempFile) {
            return ['success' => false, 'error' => 'Failed to download file'];
        }

        // Create UploadedFile instance
        $uploadedFile = new \CodeIgniter\HTTP\Files\UploadedFile($tempFile, basename($url));

        // Upload normally
        $result = $this->upload($uploadedFile, $options);

        // Clean up temp file
        unlink($tempFile);

        return $result;
    }

    /**
     * Validate file
     */
    protected function validateFile(UploadedFile $file, array $options = [])
    {
        // Check if file uploaded successfully
        if (!$file->isValid()) {
            return ['valid' => false, 'error' => $file->getErrorString()];
        }

        // Check file size
        $maxSize = $options['max_size'] ?? $this->config->maxFileSize;
        if ($file->getSize() > $maxSize) {
            return [
                'valid' => false,
                'error' => 'File size exceeds limit of ' . $this->formatBytes($maxSize)
            ];
        }

        // Check mime type
        $allowedTypes = $options['allowed_types'] ?? $this->allowedMimeTypes;
        if (!in_array($file->getClientMimeType(), $allowedTypes)) {
            return ['valid' => false, 'error' => 'File type not allowed'];
        }

        // Additional image validation
        if ($this->isImage($file)) {
            $imageValidation = $this->validateImage($file, $options);
            if (!$imageValidation['valid']) {
                return $imageValidation;
            }
        }

        // Check for malicious content
        if ($this->config->scanForMaliciousContent) {
            $scanResult = $this->scanForMaliciousContent($file);
            if (!$scanResult['safe']) {
                return ['valid' => false, 'error' => 'File contains potentially malicious content'];
            }
        }

        return ['valid' => true];
    }

    /**
     * Validate image
     */
    protected function validateImage(UploadedFile $file, array $options = [])
    {
        $imageInfo = getimagesize($file->getTempName());

        if (!$imageInfo) {
            return ['valid' => false, 'error' => 'Invalid image file'];
        }

        // Check dimensions
        if (isset($options['max_width']) && $imageInfo[0] > $options['max_width']) {
            return ['valid' => false, 'error' => 'Image width exceeds limit'];
        }

        if (isset($options['max_height']) && $imageInfo[1] > $options['max_height']) {
            return ['valid' => false, 'error' => 'Image height exceeds limit'];
        }

        if (isset($options['min_width']) && $imageInfo[0] < $options['min_width']) {
            return ['valid' => false, 'error' => 'Image width below minimum'];
        }

        if (isset($options['min_height']) && $imageInfo[1] < $options['min_height']) {
            return ['valid' => false, 'error' => 'Image height below minimum'];
        }

        return ['valid' => true];
    }

    /**
     * Store file using appropriate driver
     */
    protected function storeFile(UploadedFile $file, $storedName, $driver)
    {
        if (!isset($this->storageDrivers[$driver])) {
            return false;
        }

        return $this->storageDrivers[$driver]->store($file, $storedName);
    }

    /**
     * Process image variants
     */
    protected function processImageVariants($fileData, UploadedFile $file)
    {
        foreach ($this->imageVariants as $variantName => $config) {
            $this->createImageVariant($fileData, $file, $variantName, $config);
        }
    }

    /**
     * Create single image variant
     */
    protected function createImageVariant($fileData, UploadedFile $file, $variantName, $config)
    {
        try {
            // Load image
            $image = Image::make($file->getTempName());

            // Apply transformation
            switch ($config['method']) {
                case 'fit':
                    $image->fit($config['width'], $config['height']);
                    break;

                case 'resize':
                    $image->resize($config['width'], $config['height'], function ($constraint) {
                        $constraint->aspectRatio();
                        $constraint->upsize();
                    });
                    break;

                case 'crop':
                    $image->crop($config['width'], $config['height']);
                    break;
            }

            // Generate variant filename
            $variantName = $this->generateVariantName($fileData['stored_name'], $variantName);

            // Save variant
            $tempPath = sys_get_temp_dir() . '/' . $variantName;
            $image->save($tempPath, $config['quality'] ?? 85);

            // Store variant
            $variantPath = $this->storageDrivers[$fileData['storage_driver']]->storeVariant(
                $tempPath,
                $variantName
            );

            // Save variant record
            $this->imageVariantModel->insert([
                'original_file_id' => $fileData['id'],
                'variant_name' => $variantName,
                'file_path' => $variantPath,
                'width' => $image->width(),
                'height' => $image->height(),
                'file_size' => filesize($tempPath),
                'format' => $image->mime(),
                'quality' => $config['quality'] ?? 85
            ]);

            // Clean up temp file
            unlink($tempPath);

            return $variantPath;
        } catch (\Exception $e) {
            log_message('error', 'Failed to create image variant: ' . $e->getMessage());
            return false;
        }
    }

    /**
     * Extract file metadata
     */
    protected function extractMetadata(UploadedFile $file)
    {
        $metadata = [
            'client_name' => $file->getClientName(),
            'client_type' => $file->getClientMimeType()
        ];

        // Extract image metadata
        if ($this->isImage($file)) {
            $imageInfo = getimagesize($file->getTempName());
            $metadata['width'] = $imageInfo[0];
            $metadata['height'] = $imageInfo[1];
            $metadata['bits'] = $imageInfo['bits'] ?? null;

            // Extract EXIF data for JPEGs
            if ($file->getClientMimeType() === 'image/jpeg' && function_exists('exif_read_data')) {
                $exif = @exif_read_data($file->getTempName());
                if ($exif) {
                    $metadata['exif'] = $this->sanitizeExifData($exif);
                }
            }
        }

        // Extract document metadata
        if ($this->isDocument($file)) {
            $metadata['pages'] = $this->getDocumentPageCount($file);
        }

        return $metadata;
    }

    /**
     * Sanitize EXIF data
     */
    protected function sanitizeExifData($exif)
    {
        $allowed = [
            'Make', 'Model', 'DateTime', 'DateTimeOriginal',
            'ExposureTime', 'FNumber', 'ISO', 'FocalLength',
            'GPSLatitude', 'GPSLongitude', 'GPSAltitude'
        ];

        $sanitized = [];
        foreach ($allowed as $key) {
            if (isset($exif[$key])) {
                $sanitized[$key] = $exif[$key];
            }
        }

        return $sanitized;
    }

    /**
     * Scan for malicious content
     */
    protected function scanForMaliciousContent(UploadedFile $file)
    {
        // Check for PHP code in uploads
        $content = file_get_contents($file->getTempName());

        $patterns = [
            '/<\?php/i',
            '/<\?=/i',
            '/<script/i',
            '/eval\s*\(/i',
            '/base64_decode\s*\(/i',
            '/system\s*\(/i',
            '/exec\s*\(/i',
            '/shell_exec\s*\(/i'
        ];

        foreach ($patterns as $pattern) {
            if (preg_match($pattern, $content)) {
                return ['safe' => false, 'threat' => 'Potentially malicious code detected'];
            }
        }

        return ['safe' => true];
    }

    /**
     * Queue virus scan
     */
    protected function queueVirusScan($fileId)
    {
        $db = \Config\Database::connect();
        $db->table('virus_scan_queue')->insert([
            'file_id' => $fileId,
            'status' => 'pending',
            'created_at' => date('Y-m-d H:i:s')
        ]);
    }

    /**
     * Perform virus scan using ClamAV
     */
    public function performVirusScan($fileId)
    {
        $file = $this->fileModel->find($fileId);
        if (!$file) {
            return false;
        }

        // Get file path
        $filePath = $this->getFilePath($file);

        // Scan with ClamAV
        $command = escapeshellcmd("clamscan --no-summary " . escapeshellarg($filePath));
        $output = shell_exec($command);

        $infected = strpos($output, 'FOUND') !== false;

        // Update file record
        $this->fileModel->update($fileId, [
            'virus_scanned' => true,
            'virus_scan_result' => $infected ? 'infected' : 'clean'
        ]);

        // If infected, quarantine or delete
        if ($infected) {
            $this->quarantineFile($file);

            // Notify user
            $notificationService = new NotificationService();
            $notificationService->notify($file['user_id'], 'virus_detected', [
                'file_name' => $file['original_name'],
                'threat' => $this->extractThreatName($output)
            ]);
        }

        return !$infected;
    }

    /**
     * Quarantine infected file
     */
    protected function quarantineFile($file)
    {
        // Move to quarantine storage
        $quarantinePath = WRITEPATH . 'quarantine/' . $file['uuid'];
        $this->storageDrivers[$file['storage_driver']]->move(
            $file['file_path'],
            $quarantinePath
        );

        // Update database
        $this->fileModel->update($file['id'], [
            'file_path' => $quarantinePath,
            'visibility' => 'quarantined'
        ]);
    }

    /**
     * Get file download URL
     */
    public function getDownloadUrl($fileId, $expiration = 3600)
    {
        $file = $this->fileModel->find($fileId);
        if (!$file) {
            return null;
        }

        // Check if user has access
        if (!$this->hasAccess($file)) {
            return null;
        }

        // Generate signed URL for private files
        if ($file['visibility'] === 'private') {
            return $this->generateSignedUrl($file, $expiration);
        }

        // Return CDN URL for public files
        if ($this->config->cdnEnabled && $file['visibility'] === 'public') {
            return $this->getCdnUrl($file);
        }

        // Return direct URL
        return base_url('files/download/' . $file['uuid']);
    }

    /**
     * Generate signed URL
     */
    protected function generateSignedUrl($file, $expiration)
    {
        $expires = time() + $expiration;
        $signature = hash_hmac(
            'sha256',
            $file['uuid'] . $expires,
            $this->config->signingKey
        );

        return base_url('files/download/' . $file['uuid'] . '?expires=' . $expires . '&signature=' . $signature);
    }

    /**
     * Verify signed URL
     */
    public function verifySignedUrl($uuid, $expires, $signature)
    {
        if (time() > $expires) {
            return false;
        }

        $expectedSignature = hash_hmac(
            'sha256',
            $uuid . $expires,
            $this->config->signingKey
        );

        return hash_equals($expectedSignature, $signature);
    }

    /**
     * Stream file download
     */
    public function streamDownload($fileId)
    {
        $file = $this->fileModel->find($fileId);
        if (!$file) {
            return false;
        }

        // Check access
        if (!$this->hasAccess($file)) {
            return false;
        }

        // Increment download counter
        $this->fileModel->increment('downloads', 1, ['id' => $fileId]);

        // Get file content
        $content = $this->storageDrivers[$file['storage_driver']]->get($file['file_path']);

        // Set headers
        header('Content-Type: ' . $file['mime_type']);
        header('Content-Disposition: attachment; filename="' . $file['original_name'] . '"');
        header('Content-Length: ' . $file['file_size']);
        header('Cache-Control: private, max-age=3600');

        // Stream content
        echo $content;
        exit;
    }

    /**
     * Delete file
     */
    public function delete($fileId, $permanent = false)
    {
        $file = $this->fileModel->find($fileId);
        if (!$file) {
            return false;
        }

        // Check ownership
        if ($file['user_id'] != session()->get('user_id')) {
            return false;
        }

        if ($permanent) {
            // Delete from storage
            $this->storageDrivers[$file['storage_driver']]->delete($file['file_path']);

            // Delete variants
            $variants = $this->imageVariantModel->where('original_file_id', $fileId)->findAll();
            foreach ($variants as $variant) {
                $this->storageDrivers[$file['storage_driver']]->delete($variant['file_path']);
                $this->imageVariantModel->delete($variant['id']);
            }

            // Delete from database
            return $this->fileModel->delete($fileId, true);
        } else {
            // Soft delete
            return $this->fileModel->delete($fileId);
        }
    }

    /**
     * Check if user has access to file
     */
    protected function hasAccess($file)
    {
        $userId = session()->get('user_id');

        // Owner always has access
        if ($file['user_id'] == $userId) {
            return true;
        }

        // Public files are accessible to all
        if ($file['visibility'] === 'public') {
            return true;
        }

        // Check attachments for access
        $db = \Config\Database::connect();
        $attachments = $db->table('attachments')
            ->where('file_id', $file['id'])
            ->get()
            ->getResultArray();

        foreach ($attachments as $attachment) {
            if ($this->hasAttachmentAccess($attachment, $userId)) {
                return true;
            }
        }

        return false;
    }

    /**
     * Check attachment access
     */
    protected function hasAttachmentAccess($attachment, $userId)
    {
        switch ($attachment['attachable_type']) {
            case 'task':
                $taskModel = new \App\Models\TaskModel();
                return $taskModel->hasAccess($attachment['attachable_id'], $userId);

            case 'project':
                $projectModel = new \App\Models\ProjectModel();
                return $projectModel->hasAccess($attachment['attachable_id'], $userId);

            case 'comment':
                // Comments are accessible if parent entity is accessible
                $commentModel = new \App\Models\CommentModel();
                $comment = $commentModel->find($attachment['attachable_id']);
                if ($comment) {
                    return $this->hasEntityAccess($comment['entity_type'], $comment['entity_id'], $userId);
                }
                return false;

            default:
                return false;
        }
    }

    /**
     * Generate UUID
     */
    protected function generateUuid()
    {
        return sprintf(
            '%04x%04x-%04x-%04x-%04x-%04x%04x%04x',
            mt_rand(0, 0xffff), mt_rand(0, 0xffff),
            mt_rand(0, 0xffff),
            mt_rand(0, 0x0fff) | 0x4000,
            mt_rand(0, 0x3fff) | 0x8000,
            mt_rand(0, 0xffff), mt_rand(0, 0xffff), mt_rand(0, 0xffff)
        );
    }

    /**
     * Generate stored filename
     */
    protected function generateStoredName(UploadedFile $file, $uuid)
    {
        $extension = $file->getClientExtension();
        return $uuid . '.' . $extension;
    }

    /**
     * Generate variant name
     */
    protected function generateVariantName($originalName, $variantName)
    {
        $parts = pathinfo($originalName);
        return $parts['filename'] . '_' . $variantName . '.' . $parts['extension'];
    }

    /**
     * Check if file is image
     */
    protected function isImage(UploadedFile $file)
    {
        return strpos($file->getClientMimeType(), 'image/') === 0;
    }

    /**
     * Check if file is document
     */
    protected function isDocument(UploadedFile $file)
    {
        $documentTypes = [
            'application/pdf',
            'application/msword',
            'application/vnd.openxmlformats-officedocument.wordprocessingml.document'
        ];
        return in_array($file->getClientMimeType(), $documentTypes);
    }

    /**
     * Format bytes to human readable
     */
    protected function formatBytes($bytes, $precision = 2)
    {
        $units = ['B', 'KB', 'MB', 'GB', 'TB'];

        for ($i = 0; $bytes > 1024 && $i < count($units) - 1; $i++) {
            $bytes /= 1024;
        }

        return round($bytes, $precision) . ' ' . $units[$i];
    }

    /**
     * Get document page count
     */
    protected function getDocumentPageCount(UploadedFile $file)
    {
        if ($file->getClientMimeType() === 'application/pdf') {
            $pdf = new \Imagick($file->getTempName());
            return $pdf->getNumberImages();
        }
        return null;
    }

    /**
     * Download file to temp
     */
    protected function downloadToTemp($url)
    {
        $tempFile = sys_get_temp_dir() . '/' . uniqid('download_');

        $ch = curl_init($url);
        $fp = fopen($tempFile, 'wb');

        curl_setopt($ch, CURLOPT_FILE, $fp);
        curl_setopt($ch, CURLOPT_HEADER, 0);
        curl_setopt($ch, CURLOPT_FOLLOWLOCATION, true);
        curl_setopt($ch, CURLOPT_TIMEOUT, 30);

        $success = curl_exec($ch);
        curl_close($ch);
        fclose($fp);

        if (!$success) {
            unlink($tempFile);
            return false;
        }

        return $tempFile;
    }

    /**
     * Push file to CDN
     */
    protected function pushToCdn($file)
    {
        // Queue CDN sync job
        $db = \Config\Database::connect();
        $db->table('cdn_sync_queue')->insert([
            'file_id' => $file['id'],
            'status' => 'pending',
            'created_at' => date('Y-m-d H:i:s')
        ]);
    }

    /**
     * Get CDN URL
     */
    protected function getCdnUrl($file)
    {
        return $this->config->cdnUrl . '/' . $file['file_path'];
    }
}
```

## Storage Drivers

Let's implement storage drivers for different backends:

```php
<?php
// app/Libraries/Storage/LocalStorageDriver.php

namespace App\Libraries\Storage;

use CodeIgniter\HTTP\Files\UploadedFile;

class LocalStorageDriver implements StorageDriverInterface
{
    protected $config;
    protected $basePath;

    public function __construct($config)
    {
        $this->config = $config;
        $this->basePath = WRITEPATH . 'uploads/';
        $this->ensureDirectoryExists($this->basePath);
    }

    public function store(UploadedFile $file, $filename)
    {
        $date = date('Y/m/d');
        $path = $date . '/' . $filename;
        $fullPath = $this->basePath . $path;

        $directory = dirname($fullPath);
        $this->ensureDirectoryExists($directory);

        if ($file->move($directory, $filename)) {
            return $path;
        }

        return false;
    }

    public function storeVariant($tempPath, $filename)
    {
        $date = date('Y/m/d');
        $path = $date . '/variants/' . $filename;
        $fullPath = $this->basePath . $path;

        $directory = dirname($fullPath);
        $this->ensureDirectoryExists($directory);

        if (copy($tempPath, $fullPath)) {
            return $path;
        }

        return false;
    }

    public function get($path)
    {
        $fullPath = $this->basePath . $path;
        if (file_exists($fullPath)) {
            return file_get_contents($fullPath);
        }
        return false;
    }

    public function delete($path)
    {
        $fullPath = $this->basePath . $path;
        if (file_exists($fullPath)) {
            return unlink($fullPath);
        }
        return false;
    }

    public function move($from, $to)
    {
        $fromPath = $this->basePath . $from;
        $toPath = $this->basePath . $to;

        $directory = dirname($toPath);
        $this->ensureDirectoryExists($directory);

        return rename($fromPath, $toPath);
    }

    public function exists($path)
    {
        return file_exists($this->basePath . $path);
    }

    public function size($path)
    {
        $fullPath = $this->basePath . $path;
        if (file_exists($fullPath)) {
            return filesize($fullPath);
        }
        return false;
    }

    public function lastModified($path)
    {
        $fullPath = $this->basePath . $path;
        if (file_exists($fullPath)) {
            return filemtime($fullPath);
        }
        return false;
    }

    public function getUrl($path)
    {
        return base_url('uploads/' . $path);
    }

    protected function ensureDirectoryExists($directory)
    {
        if (!is_dir($directory)) {
            mkdir($directory, 0755, true);
        }
    }
}
```

S3 storage driver:

```php
<?php
// app/Libraries/Storage/S3StorageDriver.php

namespace App\Libraries\Storage;

use Aws\S3\S3Client;
use Aws\S3\Exception\S3Exception;
use CodeIgniter\HTTP\Files\UploadedFile;

class S3StorageDriver implements StorageDriverInterface
{
    protected $config;
    protected $client;
    protected $bucket;

    public function __construct($config)
    {
        $this->config = $config;
        $this->bucket = $config->s3Bucket;

        $this->client = new S3Client([
            'version' => 'latest',
            'region' => $config->s3Region,
            'credentials' => [
                'key' => $config->s3Key,
                'secret' => $config->s3Secret,
            ]
        ]);
    }

    public function store(UploadedFile $file, $filename)
    {
        $date = date('Y/m/d');
        $key = $date . '/' . $filename;

        try {
            $result = $this->client->putObject([
                'Bucket' => $this->bucket,
                'Key' => $key,
                'Body' => fopen($file->getTempName(), 'rb'),
                'ContentType' => $file->getClientMimeType(),
                'ACL' => 'private',
                'ServerSideEncryption' => 'AES256',
                'Metadata' => [
                    'original_name' => $file->getClientName()
                ]
            ]);

            return $key;
        } catch (S3Exception $e) {
            log_message('error', 'S3 upload failed: ' . $e->getMessage());
            return false;
        }
    }

    public function storeVariant($tempPath, $filename)
    {
        $date = date('Y/m/d');
        $key = $date . '/variants/' . $filename;

        try {
            $result = $this->client->putObject([
                'Bucket' => $this->bucket,
                'Key' => $key,
                'Body' => fopen($tempPath, 'rb'),
                'ACL' => 'private',
                'ServerSideEncryption' => 'AES256'
            ]);

            return $key;
        } catch (S3Exception $e) {
            log_message('error', 'S3 variant upload failed: ' . $e->getMessage());
            return false;
        }
    }

    public function get($key)
    {
        try {
            $result = $this->client->getObject([
                'Bucket' => $this->bucket,
                'Key' => $key
            ]);

            return (string) $result['Body'];
        } catch (S3Exception $e) {
            log_message('error', 'S3 get failed: ' . $e->getMessage());
            return false;
        }
    }

    public function delete($key)
    {
        try {
            $this->client->deleteObject([
                'Bucket' => $this->bucket,
                'Key' => $key
            ]);

            return true;
        } catch (S3Exception $e) {
            log_message('error', 'S3 delete failed: ' . $e->getMessage());
            return false;
        }
    }

    public function move($from, $to)
    {
        try {
            // Copy object
            $this->client->copyObject([
                'Bucket' => $this->bucket,
                'CopySource' => $this->bucket . '/' . $from,
                'Key' => $to
            ]);

            // Delete original
            $this->delete($from);

            return true;
        } catch (S3Exception $e) {
            log_message('error', 'S3 move failed: ' . $e->getMessage());
            return false;
        }
    }

    public function exists($key)
    {
        try {
            $this->client->headObject([
                'Bucket' => $this->bucket,
                'Key' => $key
            ]);
            return true;
        } catch (S3Exception $e) {
            return false;
        }
    }

    public function size($key)
    {
        try {
            $result = $this->client->headObject([
                'Bucket' => $this->bucket,
                'Key' => $key
            ]);

            return $result['ContentLength'];
        } catch (S3Exception $e) {
            return false;
        }
    }

    public function lastModified($key)
    {
        try {
            $result = $this->client->headObject([
                'Bucket' => $this->bucket,
                'Key' => $key
            ]);

            return $result['LastModified']->getTimestamp();
        } catch (S3Exception $e) {
            return false;
        }
    }

    public function getUrl($key, $expiration = '+1 hour')
    {
        $cmd = $this->client->getCommand('GetObject', [
            'Bucket' => $this->bucket,
            'Key' => $key
        ]);

        $request = $this->client->createPresignedRequest($cmd, $expiration);

        return (string) $request->getUri();
    }

    public function getPublicUrl($key)
    {
        return "https://{$this->bucket}.s3.{$this->config->s3Region}.amazonaws.com/{$key}";
    }
}
```

## File Upload Controller

Create a controller to handle file operations:

```php
<?php
// app/Controllers/FileController.php

namespace App\Controllers;

use App\Controllers\BaseController;
use App\Services\FileUploadService;
use App\Models\FileModel;

class FileController extends BaseController
{
    protected $fileUploadService;
    protected $fileModel;

    public function __construct()
    {
        $this->fileUploadService = new FileUploadService();
        $this->fileModel = new FileModel();
    }

    /**
     * Upload file endpoint
     */
    public function upload()
    {
        $rules = [
            'file' => 'uploaded[file]|max_size[file,10240]',
            'entity_type' => 'permit_empty|in_list[task,project,comment]',
            'entity_id' => 'permit_empty|is_natural'
        ];

        if (!$this->validate($rules)) {
            return $this->response->setJSON([
                'success' => false,
                'errors' => $this->validator->getErrors()
            ]);
        }

        $file = $this->request->getFile('file');
        $options = [
            'visibility' => $this->request->getPost('visibility') ?? 'private',
            'storage' => $this->request->getPost('storage') ?? 'local'
        ];

        $result = $this->fileUploadService->upload($file, $options);

        if ($result['success']) {
            // Attach to entity if provided
            if ($this->request->getPost('entity_type') && $this->request->getPost('entity_id')) {
                $this->attachToEntity(
                    $result['file']['id'],
                    $this->request->getPost('entity_type'),
                    $this->request->getPost('entity_id')
                );
            }

            return $this->response->setJSON([
                'success' => true,
                'file' => $this->formatFileResponse($result['file'])
            ]);
        }

        return $this->response->setJSON($result);
    }

    /**
     * Upload multiple files
     */
    public function uploadMultiple()
    {
        $files = $this->request->getFileMultiple('files');

        if (empty($files)) {
            return $this->response->setJSON([
                'success' => false,
                'error' => 'No files provided'
            ]);
        }

        $results = $this->fileUploadService->uploadMultiple($files);

        $successful = array_filter($results, function($r) { return $r['success']; });
        $failed = array_filter($results, function($r) { return !$r['success']; });

        return $this->response->setJSON([
            'success' => count($failed) === 0,
            'uploaded' => array_map([$this, 'formatFileResponse'], array_column($successful, 'file')),
            'failed' => $failed
        ]);
    }

    /**
     * Chunked upload handler
     */
    public function uploadChunk()
    {
        $chunk = $this->request->getFile('chunk');
        $chunkIndex = $this->request->getPost('chunk_index');
        $totalChunks = $this->request->getPost('total_chunks');
        $fileId = $this->request->getPost('file_id');

        // Store chunk
        $chunkPath = WRITEPATH . 'chunks/' . $fileId . '/' . $chunkIndex;
        $chunk->move(dirname($chunkPath), basename($chunkPath));

        // Check if all chunks received
        $receivedChunks = count(glob(WRITEPATH . 'chunks/' . $fileId . '/*'));

        if ($receivedChunks == $totalChunks) {
            // Merge chunks
            $mergedFile = $this->mergeChunks($fileId, $totalChunks);

            // Process as normal upload
            $result = $this->fileUploadService->upload($mergedFile);

            // Clean up chunks
            $this->cleanupChunks($fileId);

            return $this->response->setJSON($result);
        }

        return $this->response->setJSON([
            'success' => true,
            'chunk' => $chunkIndex,
            'progress' => ($receivedChunks / $totalChunks) * 100
        ]);
    }

    /**
     * Download file
     */
    public function download($uuid)
    {
        $file = $this->fileModel->where('uuid', $uuid)->first();

        if (!$file) {
            throw \CodeIgniter\Exceptions\PageNotFoundException::forPageNotFound();
        }

        // Verify signed URL if private
        if ($file['visibility'] === 'private') {
            $expires = $this->request->getGet('expires');
            $signature = $this->request->getGet('signature');

            if (!$expires || !$signature || !$this->fileUploadService->verifySignedUrl($uuid, $expires, $signature)) {
                return $this->response->setStatusCode(403)->setBody('Access denied');
            }
        }

        return $this->fileUploadService->streamDownload($file['id']);
    }

    /**
     * Get file info
     */
    public function info($uuid)
    {
        $file = $this->fileModel->where('uuid', $uuid)->first();

        if (!$file) {
            return $this->response->setJSON(['success' => false, 'error' => 'File not found']);
        }

        // Check access
        if (!$this->hasAccess($file)) {
            return $this->response->setJSON(['success' => false, 'error' => 'Access denied']);
        }

        return $this->response->setJSON([
            'success' => true,
            'file' => $this->formatFileResponse($file)
        ]);
    }

    /**
     * Delete file
     */
    public function delete($uuid)
    {
        $file = $this->fileModel->where('uuid', $uuid)->first();

        if (!$file) {
            return $this->response->setJSON(['success' => false, 'error' => 'File not found']);
        }

        $permanent = $this->request->getGet('permanent') === 'true';

        if ($this->fileUploadService->delete($file['id'], $permanent)) {
            return $this->response->setJSON(['success' => true]);
        }

        return $this->response->setJSON(['success' => false, 'error' => 'Failed to delete file']);
    }

    /**
     * Get user's files
     */
    public function myFiles()
    {
        $userId = session()->get('user_id');

        $filters = [
            'type' => $this->request->getGet('type'),
            'search' => $this->request->getGet('search'),
            'sort_by' => $this->request->getGet('sort_by') ?? 'created_at',
            'sort_order' => $this->request->getGet('sort_order') ?? 'DESC'
        ];

        $files = $this->fileModel->getUserFiles($userId, $filters);

        return $this->response->setJSON([
            'success' => true,
            'files' => array_map([$this, 'formatFileResponse'], $files),
            'total' => count($files)
        ]);
    }

    /**
     * Attach file to entity
     */
    protected function attachToEntity($fileId, $entityType, $entityId)
    {
        $db = \Config\Database::connect();
        $db->table('attachments')->insert([
            'file_id' => $fileId,
            'attachable_type' => $entityType,
            'attachable_id' => $entityId,
            'created_at' => date('Y-m-d H:i:s')
        ]);
    }

    /**
     * Format file response
     */
    protected function formatFileResponse($file)
    {
        $formatted = [
            'id' => $file['id'],
            'uuid' => $file['uuid'],
            'name' => $file['original_name'],
            'size' => $file['file_size'],
            'size_formatted' => $this->formatBytes($file['file_size']),
            'mime_type' => $file['mime_type'],
            'extension' => $file['extension'],
            'url' => $this->fileUploadService->getDownloadUrl($file['id']),
            'created_at' => $file['created_at']
        ];

        // Add image specific data
        if (strpos($file['mime_type'], 'image/') === 0) {
            $metadata = json_decode($file['metadata'], true);
            $formatted['width'] = $metadata['width'] ?? null;
            $formatted['height'] = $metadata['height'] ?? null;
            $formatted['thumbnails'] = $this->getImageVariants($file['id']);
        }

        return $formatted;
    }

    /**
     * Get image variants
     */
    protected function getImageVariants($fileId)
    {
        $db = \Config\Database::connect();
        $variants = $db->table('image_variants')
            ->where('original_file_id', $fileId)
            ->get()
            ->getResultArray();

        $result = [];
        foreach ($variants as $variant) {
            $result[$variant['variant_name']] = [
                'url' => base_url('uploads/' . $variant['file_path']),
                'width' => $variant['width'],
                'height' => $variant['height']
            ];
        }

        return $result;
    }

    /**
     * Merge file chunks
     */
    protected function mergeChunks($fileId, $totalChunks)
    {
        $chunkDir = WRITEPATH . 'chunks/' . $fileId . '/';
        $outputPath = WRITEPATH . 'temp/' . $fileId;

        $output = fopen($outputPath, 'wb');

        for ($i = 0; $i < $totalChunks; $i++) {
            $chunkPath = $chunkDir . $i;
            $chunk = fopen($chunkPath, 'rb');
            stream_copy_to_stream($chunk, $output);
            fclose($chunk);
        }

        fclose($output);

        return new \CodeIgniter\HTTP\Files\UploadedFile($outputPath);
    }

    /**
     * Clean up chunks
     */
    protected function cleanupChunks($fileId)
    {
        $chunkDir = WRITEPATH . 'chunks/' . $fileId . '/';
        array_map('unlink', glob($chunkDir . '*'));
        rmdir($chunkDir);
    }

    /**
     * Format bytes
     */
    protected function formatBytes($bytes, $precision = 2)
    {
        $units = ['B', 'KB', 'MB', 'GB', 'TB'];
        for ($i = 0; $bytes > 1024 && $i < count($units) - 1; $i++) {
            $bytes /= 1024;
        }
        return round($bytes, $precision) . ' ' . $units[$i];
    }

    /**
     * Check file access
     */
    protected function hasAccess($file)
    {
        $userId = session()->get('user_id');
        return $file['user_id'] == $userId || $file['visibility'] === 'public';
    }
}
```

## JavaScript File Upload Component

Let's create a modern drag-and-drop file upload component:

```javascript
// public/assets/js/file-upload.js

class FileUploadComponent {
    constructor(element, options = {}) {
        this.element = element;
        this.options = {
            url: options.url || '/files/upload',
            multiple: options.multiple !== false,
            maxSize: options.maxSize || 10 * 1024 * 1024, // 10MB
            allowedTypes: options.allowedTypes || '*',
            autoUpload: options.autoUpload !== false,
            chunked: options.chunked || false,
            chunkSize: options.chunkSize || 1024 * 1024, // 1MB
            onUploadStart: options.onUploadStart || (() => {}),
            onUploadProgress: options.onUploadProgress || (() => {}),
            onUploadComplete: options.onUploadComplete || (() => {}),
            onUploadError: options.onUploadError || (() => {}),
            onFileAdded: options.onFileAdded || (() => {}),
            onFileRemoved: options.onFileRemoved || (() => {})
        };

        this.files = [];
        this.uploadQueue = [];
        this.uploading = false;

        this.init();
    }

    init() {
        this.createUploadArea();
        this.attachEventListeners();
    }

    createUploadArea() {
        this.element.innerHTML = `
            <div class="upload-area">
                <div class="upload-icon">
                    <i class="fas fa-cloud-upload-alt"></i>
                </div>
                <div class="upload-text">
                    <p>Drag and drop files here</p>
                    <span>or</span>
                    <button class="btn btn-primary select-files">Select Files</button>
                </div>
                <input type="file" class="file-input" hidden
                    ${this.options.multiple ? 'multiple' : ''}>
            </div>
            <div class="file-list"></div>
        `;

        this.uploadArea = this.element.querySelector('.upload-area');
        this.fileInput = this.element.querySelector('.file-input');
        this.fileList = this.element.querySelector('.file-list');
        this.selectButton = this.element.querySelector('.select-files');
    }

    attachEventListeners() {
        // File input change
        this.fileInput.addEventListener('change', (e) => {
            this.handleFileSelect(e.target.files);
        });

        // Select button click
        this.selectButton.addEventListener('click', () => {
            this.fileInput.click();
        });

        // Drag and drop events
        this.uploadArea.addEventListener('dragover', (e) => {
            e.preventDefault();
            this.uploadArea.classList.add('dragover');
        });

        this.uploadArea.addEventListener('dragleave', () => {
            this.uploadArea.classList.remove('dragover');
        });

        this.uploadArea.addEventListener('drop', (e) => {
            e.preventDefault();
            this.uploadArea.classList.remove('dragover');
            this.handleFileSelect(e.dataTransfer.files);
        });

        // Paste event for images
        document.addEventListener('paste', (e) => {
            const items = e.clipboardData.items;
            for (let item of items) {
                if (item.type.indexOf('image') !== -1) {
                    const blob = item.getAsFile();
                    this.handleFileSelect([blob]);
                }
            }
        });
    }

    handleFileSelect(fileList) {
        const files = Array.from(fileList);

        files.forEach(file => {
            if (this.validateFile(file)) {
                this.addFile(file);
            }
        });

        if (this.options.autoUpload && this.files.length > 0) {
            this.uploadAll();
        }
    }

    validateFile(file) {
        // Check file size
        if (file.size > this.options.maxSize) {
            this.showError(`File "${file.name}" exceeds maximum size of ${this.formatBytes(this.options.maxSize)}`);
            return false;
        }

        // Check file type
        if (this.options.allowedTypes !== '*') {
            const allowedTypes = this.options.allowedTypes.split(',');
            const fileType = file.type;
            const fileExtension = file.name.split('.').pop().toLowerCase();

            const isAllowed = allowedTypes.some(type => {
                if (type.includes('*')) {
                    return fileType.startsWith(type.replace('*', ''));
                }
                return fileType === type || fileExtension === type;
            });

            if (!isAllowed) {
                this.showError(`File type "${fileType}" is not allowed`);
                return false;
            }
        }

        return true;
    }

    addFile(file) {
        const fileId = this.generateId();
        const fileObject = {
            id: fileId,
            file: file,
            name: file.name,
            size: file.size,
            type: file.type,
            progress: 0,
            status: 'pending',
            uploadedBytes: 0,
            totalBytes: file.size
        };

        this.files.push(fileObject);
        this.renderFileItem(fileObject);
        this.options.onFileAdded(fileObject);
    }

    renderFileItem(fileObject) {
        const fileItem = document.createElement('div');
        fileItem.className = 'file-item';
        fileItem.dataset.fileId = fileObject.id;

        fileItem.innerHTML = `
            <div class="file-preview">
                ${this.getFilePreview(fileObject)}
            </div>
            <div class="file-details">
                <div class="file-name">${this.escapeHtml(fileObject.name)}</div>
                <div class="file-size">${this.formatBytes(fileObject.size)}</div>
                <div class="file-progress">
                    <div class="progress">
                        <div class="progress-bar" style="width: 0%"></div>
                    </div>
                    <span class="progress-text">0%</span>
                </div>
                <div class="file-status">${fileObject.status}</div>
            </div>
            <div class="file-actions">
                <button class="btn-remove" title="Remove">
                    <i class="fas fa-times"></i>
                </button>
            </div>
        `;

        // Add remove handler
        fileItem.querySelector('.btn-remove').addEventListener('click', () => {
            this.removeFile(fileObject.id);
        });

        this.fileList.appendChild(fileItem);

        // Generate thumbnail for images
        if (fileObject.type.startsWith('image/')) {
            this.generateThumbnail(fileObject, fileItem.querySelector('.file-preview'));
        }
    }

    getFilePreview(fileObject) {
        const iconMap = {
            'application/pdf': 'fa-file-pdf',
            'text/': 'fa-file-alt',
            'image/': 'fa-file-image',
            'video/': 'fa-file-video',
            'audio/': 'fa-file-audio',
            'application/zip': 'fa-file-archive',
            'application/x-rar': 'fa-file-archive'
        };

        let iconClass = 'fa-file';
        for (const [type, icon] of Object.entries(iconMap)) {
            if (fileObject.type.startsWith(type)) {
                iconClass = icon;
                break;
            }
        }

        return `<i class="fas ${iconClass}"></i>`;
    }

    generateThumbnail(fileObject, container) {
        const reader = new FileReader();
        reader.onload = (e) => {
            const img = document.createElement('img');
            img.src = e.target.result;
            img.className = 'file-thumbnail';
            container.innerHTML = '';
            container.appendChild(img);
        };
        reader.readAsDataURL(fileObject.file);
    }

    removeFile(fileId) {
        const index = this.files.findIndex(f => f.id === fileId);
        if (index !== -1) {
            const fileObject = this.files[index];

            // Cancel upload if in progress
            if (fileObject.xhr) {
                fileObject.xhr.abort();
            }

            this.files.splice(index, 1);

            // Remove from DOM
            const fileItem = this.fileList.querySelector(`[data-file-id="${fileId}"]`);
            if (fileItem) {
                fileItem.remove();
            }

            this.options.onFileRemoved(fileObject);
        }
    }

    uploadAll() {
        const pendingFiles = this.files.filter(f => f.status === 'pending');

        if (pendingFiles.length === 0) {
            return;
        }

        this.uploadQueue = [...pendingFiles];
        this.processUploadQueue();
    }

    processUploadQueue() {
        if (this.uploadQueue.length === 0) {
            this.uploading = false;
            return;
        }

        this.uploading = true;
        const fileObject = this.uploadQueue.shift();

        if (this.options.chunked && fileObject.size > this.options.chunkSize) {
            this.uploadChunked(fileObject).then(() => {
                this.processUploadQueue();
            });
        } else {
            this.uploadFile(fileObject).then(() => {
                this.processUploadQueue();
            });
        }
    }

    uploadFile(fileObject) {
        return new Promise((resolve) => {
            const formData = new FormData();
            formData.append('file', fileObject.file);

            // Add additional data if needed
            if (this.options.entityType) {
                formData.append('entity_type', this.options.entityType);
                formData.append('entity_id', this.options.entityId);
            }

            const xhr = new XMLHttpRequest();
            fileObject.xhr = xhr;

            xhr.upload.addEventListener('progress', (e) => {
                if (e.lengthComputable) {
                    const progress = (e.loaded / e.total) * 100;
                    this.updateFileProgress(fileObject, progress);
                }
            });

            xhr.addEventListener('load', () => {
                if (xhr.status === 200) {
                    const response = JSON.parse(xhr.responseText);
                    if (response.success) {
                        this.onFileUploaded(fileObject, response);
                    } else {
                        this.onFileError(fileObject, response.error);
                    }
                } else {
                    this.onFileError(fileObject, 'Upload failed');
                }
                resolve();
            });

            xhr.addEventListener('error', () => {
                this.onFileError(fileObject, 'Network error');
                resolve();
            });

            xhr.addEventListener('abort', () => {
                this.onFileError(fileObject, 'Upload cancelled');
                resolve();
            });

            xhr.open('POST', this.options.url);
            xhr.setRequestHeader('X-Requested-With', 'XMLHttpRequest');
            xhr.setRequestHeader('X-CSRF-Token', this.getCSRFToken());

            fileObject.status = 'uploading';
            this.updateFileStatus(fileObject);
            this.options.onUploadStart(fileObject);

            xhr.send(formData);
        });
    }

    uploadChunked(fileObject) {
        return new Promise((resolve) => {
            const chunks = Math.ceil(fileObject.size / this.options.chunkSize);
            const fileId = this.generateId();
            let currentChunk = 0;

            const uploadNextChunk = () => {
                if (currentChunk >= chunks) {
                    resolve();
                    return;
                }

                const start = currentChunk * this.options.chunkSize;
                const end = Math.min(start + this.options.chunkSize, fileObject.size);
                const chunk = fileObject.file.slice(start, end);

                const formData = new FormData();
                formData.append('chunk', chunk);
                formData.append('chunk_index', currentChunk);
                formData.append('total_chunks', chunks);
                formData.append('file_id', fileId);
                formData.append('file_name', fileObject.name);

                const xhr = new XMLHttpRequest();

                xhr.addEventListener('load', () => {
                    if (xhr.status === 200) {
                        const response = JSON.parse(xhr.responseText);

                        if (response.success) {
                            if (response.file) {
                                // Upload complete
                                this.onFileUploaded(fileObject, response);
                                resolve();
                            } else {
                                // Upload next chunk
                                currentChunk++;
                                const progress = (currentChunk / chunks) * 100;
                                this.updateFileProgress(fileObject, progress);
                                uploadNextChunk();
                            }
                        } else {
                            this.onFileError(fileObject, response.error);
                            resolve();
                        }
                    } else {
                        this.onFileError(fileObject, 'Chunk upload failed');
                        resolve();
                    }
                });

                xhr.addEventListener('error', () => {
                    this.onFileError(fileObject, 'Network error');
                    resolve();
                });

                xhr.open('POST', '/files/upload-chunk');
                xhr.setRequestHeader('X-Requested-With', 'XMLHttpRequest');
                xhr.setRequestHeader('X-CSRF-Token', this.getCSRFToken());
                xhr.send(formData);
            };

            fileObject.status = 'uploading';
            this.updateFileStatus(fileObject);
            this.options.onUploadStart(fileObject);

            uploadNextChunk();
        });
    }

    updateFileProgress(fileObject, progress) {
        fileObject.progress = progress;

        const fileItem = this.fileList.querySelector(`[data-file-id="${fileObject.id}"]`);
        if (fileItem) {
            const progressBar = fileItem.querySelector('.progress-bar');
            const progressText = fileItem.querySelector('.progress-text');

            progressBar.style.width = `${progress}%`;
            progressText.textContent = `${Math.round(progress)}%`;
        }

        this.options.onUploadProgress(fileObject, progress);
    }

    updateFileStatus(fileObject) {
        const fileItem = this.fileList.querySelector(`[data-file-id="${fileObject.id}"]`);
        if (fileItem) {
            const statusElement = fileItem.querySelector('.file-status');
            statusElement.textContent = fileObject.status;
            statusElement.className = `file-status status-${fileObject.status}`;
        }
    }

    onFileUploaded(fileObject, response) {
        fileObject.status = 'completed';
        fileObject.response = response;
        this.updateFileStatus(fileObject);
        this.updateFileProgress(fileObject, 100);
        this.options.onUploadComplete(fileObject, response);
    }

    onFileError(fileObject, error) {
        fileObject.status = 'error';
        fileObject.error = error;
        this.updateFileStatus(fileObject);
        this.options.onUploadError(fileObject, error);
        this.showError(error);
    }

    showError(message) {
        // Create toast notification
        const toast = document.createElement('div');
        toast.className = 'toast toast-error';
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

    generateId() {
        return 'file_' + Date.now() + '_' + Math.random().toString(36).substr(2, 9);
    }

    formatBytes(bytes, precision = 2) {
        const units = ['B', 'KB', 'MB', 'GB', 'TB'];
        for (let i = 0; bytes > 1024 && i < units.length - 1; i++) {
            bytes /= 1024;
        }
        return bytes.toFixed(precision) + ' ' + units[Math.min(units.indexOf('B') + Math.floor(Math.log(bytes) / Math.log(1024)), units.length - 1)];
    }

    escapeHtml(text) {
        const div = document.createElement('div');
        div.textContent = text;
        return div.innerHTML;
    }

    getCSRFToken() {
        return document.querySelector('meta[name="csrf-token"]')?.content || '';
    }

    reset() {
        this.files = [];
        this.uploadQueue = [];
        this.uploading = false;
        this.fileList.innerHTML = '';
    }

    getFiles() {
        return this.files;
    }

    getUploadedFiles() {
        return this.files.filter(f => f.status === 'completed');
    }
}

// Auto-initialize file upload components
document.addEventListener('DOMContentLoaded', () => {
    document.querySelectorAll('[data-file-upload]').forEach(element => {
        new FileUploadComponent(element, {
            url: element.dataset.uploadUrl || '/files/upload',
            multiple: element.dataset.multiple !== 'false',
            allowedTypes: element.dataset.allowedTypes || '*',
            maxSize: parseInt(element.dataset.maxSize) || 10485760
        });
    });
});
```

## Summary

In this chapter, we've built a comprehensive file upload and media management system for GetItDone. Here's what we've accomplished:

**Core Upload Features:**
- Secure file validation and type checking
- Multiple storage backend support (local, S3, GCS)
- Automatic image variant generation
- Virus scanning integration
- Duplicate detection via file hashing

**Advanced Features:**
- Chunked uploads for large files
- Drag-and-drop interface
- Progress tracking
- Clipboard paste support for images
- Signed URLs for secure downloads

**Storage Management:**
- Flexible storage driver architecture
- CDN integration for public files
- Automatic file organization
- Metadata extraction (EXIF, document info)

**Security Measures:**
- MIME type validation
- File size restrictions
- Malicious content scanning
- Quarantine system for infected files
- Access control and permissions

**User Experience:**
- Real-time upload progress
- File previews and thumbnails
- Batch uploads
- Download management
- File organization and search

Our file management system is production-ready, secure, and scalable. It handles everything from simple image uploads to large document management, with proper security measures and excellent user experience.

In the next chapter, we'll implement advanced search and filtering capabilities to help users find information quickly across tasks, projects, and files.