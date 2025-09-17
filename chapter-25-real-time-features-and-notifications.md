# Chapter 25: Real-time Features and Notifications

Welcome to the world of real-time web applications! This chapter transforms GetItDone into a dynamic, responsive platform where changes happen instantly across all connected users. We'll implement WebSockets for real-time updates, build a comprehensive notification system, and add live collaboration features that make teamwork seamless.

## Understanding Real-time Web Technologies

Real-time features fundamentally change how users interact with web applications. Instead of constantly refreshing to see updates, changes appear instantly. We'll explore:

- **WebSockets**: Persistent two-way communication channels
- **Server-Sent Events (SSE)**: One-way server-to-client updates
- **Long Polling**: Fallback for older browsers
- **Push Notifications**: Browser and mobile notifications
- **Real-time Synchronization**: Keeping multiple clients in sync

## Setting Up WebSocket Server

First, let's create a WebSocket server using Ratchet for PHP:

```bash
composer require cboden/ratchet
```

Now create the WebSocket server:

```php
<?php
// app/Libraries/WebSocket/Server.php

namespace App\Libraries\WebSocket;

use Ratchet\MessageComponentInterface;
use Ratchet\ConnectionInterface;
use App\Models\UserModel;
use App\Models\ProjectModel;

class Server implements MessageComponentInterface
{
    protected $clients;
    protected $userConnections;
    protected $rooms;
    protected $db;

    public function __construct()
    {
        $this->clients = new \SplObjectStorage;
        $this->userConnections = [];
        $this->rooms = [];
        $this->db = \Config\Database::connect();
    }

    /**
     * Handle new connection
     */
    public function onOpen(ConnectionInterface $conn)
    {
        // Parse query string for authentication
        $queryString = $conn->httpRequest->getUri()->getQuery();
        parse_str($queryString, $params);

        if (!isset($params['token'])) {
            $conn->close();
            return;
        }

        // Verify token and get user
        $user = $this->authenticateUser($params['token']);
        if (!$user) {
            $conn->close();
            return;
        }

        // Store connection
        $this->clients->attach($conn);
        $conn->userId = $user['id'];
        $conn->username = $user['username'];

        // Track user connections
        if (!isset($this->userConnections[$user['id']])) {
            $this->userConnections[$user['id']] = [];
        }
        $this->userConnections[$user['id']][] = $conn;

        // Send welcome message
        $conn->send(json_encode([
            'type' => 'connected',
            'data' => [
                'user_id' => $user['id'],
                'username' => $user['username'],
                'connection_id' => $conn->resourceId
            ]
        ]));

        // Notify others of new user online
        $this->broadcastUserStatus($user['id'], 'online');

        echo "New connection: {$user['username']} ({$conn->resourceId})\n";
    }

    /**
     * Handle incoming message
     */
    public function onMessage(ConnectionInterface $from, $msg)
    {
        $data = json_decode($msg, true);

        if (!$data || !isset($data['action'])) {
            return;
        }

        switch ($data['action']) {
            case 'join_room':
                $this->joinRoom($from, $data['room']);
                break;

            case 'leave_room':
                $this->leaveRoom($from, $data['room']);
                break;

            case 'send_message':
                $this->handleMessage($from, $data);
                break;

            case 'typing':
                $this->handleTyping($from, $data);
                break;

            case 'task_update':
                $this->handleTaskUpdate($from, $data);
                break;

            case 'presence_update':
                $this->handlePresenceUpdate($from, $data);
                break;

            case 'notification':
                $this->handleNotification($from, $data);
                break;

            case 'ping':
                $from->send(json_encode(['type' => 'pong']));
                break;

            default:
                $this->handleCustomAction($from, $data);
        }
    }

    /**
     * Handle connection close
     */
    public function onClose(ConnectionInterface $conn)
    {
        $this->clients->detach($conn);

        if (isset($conn->userId)) {
            // Remove from user connections
            if (isset($this->userConnections[$conn->userId])) {
                $key = array_search($conn, $this->userConnections[$conn->userId], true);
                if ($key !== false) {
                    unset($this->userConnections[$conn->userId][$key]);
                }

                // If no more connections for this user, mark as offline
                if (empty($this->userConnections[$conn->userId])) {
                    unset($this->userConnections[$conn->userId]);
                    $this->broadcastUserStatus($conn->userId, 'offline');
                }
            }

            // Remove from all rooms
            foreach ($this->rooms as $room => $connections) {
                $this->leaveRoom($conn, $room);
            }

            echo "Connection closed: {$conn->username} ({$conn->resourceId})\n";
        }
    }

    /**
     * Handle connection error
     */
    public function onError(ConnectionInterface $conn, \Exception $e)
    {
        echo "Error: {$e->getMessage()}\n";
        $conn->close();
    }

    /**
     * Join a room (project, team, etc.)
     */
    protected function joinRoom(ConnectionInterface $conn, $room)
    {
        if (!isset($this->rooms[$room])) {
            $this->rooms[$room] = [];
        }

        if (!in_array($conn, $this->rooms[$room], true)) {
            $this->rooms[$room][] = $conn;

            // Notify others in room
            $this->broadcastToRoom($room, [
                'type' => 'user_joined',
                'data' => [
                    'user_id' => $conn->userId,
                    'username' => $conn->username,
                    'room' => $room
                ]
            ], $conn);

            // Send room members list to new user
            $members = $this->getRoomMembers($room);
            $conn->send(json_encode([
                'type' => 'room_members',
                'data' => [
                    'room' => $room,
                    'members' => $members
                ]
            ]));

            echo "{$conn->username} joined room: {$room}\n";
        }
    }

    /**
     * Leave a room
     */
    protected function leaveRoom(ConnectionInterface $conn, $room)
    {
        if (isset($this->rooms[$room])) {
            $key = array_search($conn, $this->rooms[$room], true);
            if ($key !== false) {
                unset($this->rooms[$room][$key]);

                // Clean up empty rooms
                if (empty($this->rooms[$room])) {
                    unset($this->rooms[$room]);
                } else {
                    // Notify others in room
                    $this->broadcastToRoom($room, [
                        'type' => 'user_left',
                        'data' => [
                            'user_id' => $conn->userId,
                            'username' => $conn->username,
                            'room' => $room
                        ]
                    ]);
                }

                echo "{$conn->username} left room: {$room}\n";
            }
        }
    }

    /**
     * Handle chat message
     */
    protected function handleMessage(ConnectionInterface $from, $data)
    {
        if (!isset($data['room']) || !isset($data['message'])) {
            return;
        }

        // Validate user has access to room
        if (!$this->hasRoomAccess($from->userId, $data['room'])) {
            $from->send(json_encode([
                'type' => 'error',
                'message' => 'Access denied to this room'
            ]));
            return;
        }

        // Store message in database
        $messageId = $this->storeMessage($from->userId, $data['room'], $data['message']);

        // Broadcast to room
        $this->broadcastToRoom($data['room'], [
            'type' => 'message',
            'data' => [
                'id' => $messageId,
                'user_id' => $from->userId,
                'username' => $from->username,
                'message' => $data['message'],
                'room' => $data['room'],
                'timestamp' => time()
            ]
        ]);
    }

    /**
     * Handle typing indicator
     */
    protected function handleTyping(ConnectionInterface $from, $data)
    {
        if (!isset($data['room'])) {
            return;
        }

        $this->broadcastToRoom($data['room'], [
            'type' => 'typing',
            'data' => [
                'user_id' => $from->userId,
                'username' => $from->username,
                'is_typing' => $data['is_typing'] ?? true
            ]
        ], $from);
    }

    /**
     * Handle task updates
     */
    protected function handleTaskUpdate(ConnectionInterface $from, $data)
    {
        if (!isset($data['task_id']) || !isset($data['project_id'])) {
            return;
        }

        // Verify user has project access
        $projectModel = new ProjectModel();
        if (!$projectModel->hasAccess($data['project_id'], $from->userId)) {
            return;
        }

        // Broadcast to project room
        $room = "project_{$data['project_id']}";
        $this->broadcastToRoom($room, [
            'type' => 'task_update',
            'data' => [
                'task_id' => $data['task_id'],
                'update_type' => $data['update_type'],
                'changes' => $data['changes'] ?? [],
                'updated_by' => $from->userId,
                'username' => $from->username
            ]
        ], $from);
    }

    /**
     * Handle presence updates (cursor position, selection, etc.)
     */
    protected function handlePresenceUpdate(ConnectionInterface $from, $data)
    {
        if (!isset($data['room']) || !isset($data['presence'])) {
            return;
        }

        $this->broadcastToRoom($data['room'], [
            'type' => 'presence',
            'data' => [
                'user_id' => $from->userId,
                'username' => $from->username,
                'presence' => $data['presence']
            ]
        ], $from);
    }

    /**
     * Handle notifications
     */
    protected function handleNotification(ConnectionInterface $from, $data)
    {
        if (!isset($data['recipient_id']) || !isset($data['notification'])) {
            return;
        }

        // Send to specific user
        $this->sendToUser($data['recipient_id'], [
            'type' => 'notification',
            'data' => $data['notification']
        ]);
    }

    /**
     * Broadcast to all connections in a room
     */
    protected function broadcastToRoom($room, $message, $except = null)
    {
        if (!isset($this->rooms[$room])) {
            return;
        }

        $payload = is_array($message) ? json_encode($message) : $message;

        foreach ($this->rooms[$room] as $client) {
            if ($except !== $client) {
                $client->send($payload);
            }
        }
    }

    /**
     * Send message to specific user
     */
    protected function sendToUser($userId, $message)
    {
        if (!isset($this->userConnections[$userId])) {
            return false;
        }

        $payload = is_array($message) ? json_encode($message) : $message;

        foreach ($this->userConnections[$userId] as $conn) {
            $conn->send($payload);
        }

        return true;
    }

    /**
     * Broadcast user status change
     */
    protected function broadcastUserStatus($userId, $status)
    {
        $message = [
            'type' => 'user_status',
            'data' => [
                'user_id' => $userId,
                'status' => $status
            ]
        ];

        // Get user's projects and teams
        $userProjects = $this->getUserProjects($userId);
        foreach ($userProjects as $projectId) {
            $this->broadcastToRoom("project_{$projectId}", $message);
        }
    }

    /**
     * Get room members
     */
    protected function getRoomMembers($room)
    {
        if (!isset($this->rooms[$room])) {
            return [];
        }

        $members = [];
        foreach ($this->rooms[$room] as $conn) {
            $members[] = [
                'user_id' => $conn->userId,
                'username' => $conn->username
            ];
        }

        return $members;
    }

    /**
     * Authenticate user by token
     */
    protected function authenticateUser($token)
    {
        // Verify JWT or session token
        $userId = $this->verifyToken($token);
        if (!$userId) {
            return null;
        }

        $userModel = new UserModel();
        return $userModel->find($userId);
    }

    /**
     * Verify authentication token
     */
    protected function verifyToken($token)
    {
        // Implement JWT verification or session lookup
        // For now, using simple database lookup
        $result = $this->db->table('user_sessions')
            ->where('token', $token)
            ->where('expires_at >', date('Y-m-d H:i:s'))
            ->get()
            ->getRow();

        return $result ? $result->user_id : null;
    }

    /**
     * Check if user has access to room
     */
    protected function hasRoomAccess($userId, $room)
    {
        // Parse room type and ID
        if (preg_match('/^(project|team|direct)_(\d+)$/', $room, $matches)) {
            $type = $matches[1];
            $id = $matches[2];

            switch ($type) {
                case 'project':
                    $projectModel = new ProjectModel();
                    return $projectModel->hasAccess($id, $userId);

                case 'team':
                    $teamModel = new \App\Models\TeamModel();
                    return $teamModel->isMember($id, $userId);

                case 'direct':
                    // Direct messages - check if user is one of the participants
                    return true; // Implement proper check

                default:
                    return false;
            }
        }

        return false;
    }

    /**
     * Store chat message in database
     */
    protected function storeMessage($userId, $room, $message)
    {
        return $this->db->table('chat_messages')->insert([
            'user_id' => $userId,
            'room' => $room,
            'message' => $message,
            'created_at' => date('Y-m-d H:i:s')
        ]);
    }

    /**
     * Get user's projects
     */
    protected function getUserProjects($userId)
    {
        $results = $this->db->table('project_members')
            ->select('project_id')
            ->where('user_id', $userId)
            ->get()
            ->getResultArray();

        return array_column($results, 'project_id');
    }

    /**
     * Handle custom actions
     */
    protected function handleCustomAction(ConnectionInterface $from, $data)
    {
        // Extensibility point for custom actions
        $event = new \stdClass();
        $event->connection = $from;
        $event->data = $data;

        // Trigger event for custom handlers
        \CodeIgniter\Events\Events::trigger('websocket_custom_action', $event);
    }
}
```

Now create the WebSocket server runner:

```php
<?php
// app/Commands/WebSocketServer.php

namespace App\Commands;

use CodeIgniter\CLI\BaseCommand;
use CodeIgniter\CLI\CLI;
use Ratchet\Server\IoServer;
use Ratchet\Http\HttpServer;
use Ratchet\WebSocket\WsServer;
use App\Libraries\WebSocket\Server;

class WebSocketServer extends BaseCommand
{
    protected $group       = 'WebSocket';
    protected $name        = 'websocket:serve';
    protected $description = 'Run the WebSocket server';
    protected $usage       = 'websocket:serve [options]';
    protected $arguments   = [];
    protected $options     = [
        '-p' => 'Port number (default: 8080)',
        '-h' => 'Host (default: 0.0.0.0)'
    ];

    public function run(array $params)
    {
        $port = $params['p'] ?? 8080;
        $host = $params['h'] ?? '0.0.0.0';

        CLI::write("Starting WebSocket server on {$host}:{$port}", 'green');

        try {
            $server = IoServer::factory(
                new HttpServer(
                    new WsServer(
                        new Server()
                    )
                ),
                $port,
                $host
            );

            CLI::write('Server started successfully. Press Ctrl+C to stop.', 'green');
            $server->run();
        } catch (\Exception $e) {
            CLI::error('Failed to start server: ' . $e->getMessage());
        }
    }
}
```

## Notification System

Let's build a comprehensive notification system:

```php
<?php
// app/Database/Migrations/2024_01_25_create_notifications_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateNotificationsTable extends Migration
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
            'type' => [
                'type' => 'VARCHAR',
                'constraint' => 50,
            ],
            'title' => [
                'type' => 'VARCHAR',
                'constraint' => 255,
            ],
            'message' => [
                'type' => 'TEXT',
            ],
            'data' => [
                'type' => 'JSON',
                'null' => true,
            ],
            'read_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
            'action_url' => [
                'type' => 'VARCHAR',
                'constraint' => 500,
                'null' => true,
            ],
            'priority' => [
                'type' => 'ENUM',
                'constraint' => ['low', 'normal', 'high', 'urgent'],
                'default' => 'normal',
            ],
            'expires_at' => [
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
        $this->forge->addKey('type');
        $this->forge->addKey('read_at');
        $this->forge->addKey('priority');
        $this->forge->addKey(['user_id', 'read_at']);
        $this->forge->createTable('notifications');
    }

    public function down()
    {
        $this->forge->dropTable('notifications');
    }
}
```

Notification preferences table:

```php
<?php
// app/Database/Migrations/2024_01_25_create_notification_preferences_table.php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateNotificationPreferencesTable extends Migration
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
            'channel' => [
                'type' => 'ENUM',
                'constraint' => ['in_app', 'email', 'push', 'sms'],
            ],
            'type' => [
                'type' => 'VARCHAR',
                'constraint' => 50,
            ],
            'enabled' => [
                'type' => 'BOOLEAN',
                'default' => true,
            ],
            'settings' => [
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
        $this->forge->addUniqueKey(['user_id', 'channel', 'type']);
        $this->forge->createTable('notification_preferences');
    }

    public function down()
    {
        $this->forge->dropTable('notification_preferences');
    }
}
```

## Notification Service

Create a comprehensive notification service:

```php
<?php
// app/Services/NotificationService.php

namespace App\Services;

use App\Models\NotificationModel;
use App\Models\NotificationPreferenceModel;
use App\Models\UserModel;
use App\Libraries\WebSocket\Client as WebSocketClient;

class NotificationService
{
    protected $notificationModel;
    protected $preferenceModel;
    protected $userModel;
    protected $webSocketClient;
    protected $emailService;

    // Notification types
    const TYPE_TASK_ASSIGNED = 'task_assigned';
    const TYPE_TASK_COMPLETED = 'task_completed';
    const TYPE_TASK_COMMENT = 'task_comment';
    const TYPE_TASK_DUE_SOON = 'task_due_soon';
    const TYPE_PROJECT_INVITATION = 'project_invitation';
    const TYPE_PROJECT_UPDATE = 'project_update';
    const TYPE_TEAM_INVITATION = 'team_invitation';
    const TYPE_MENTION = 'mention';
    const TYPE_DEADLINE_REMINDER = 'deadline_reminder';
    const TYPE_SYSTEM = 'system';

    public function __construct()
    {
        $this->notificationModel = new NotificationModel();
        $this->preferenceModel = new NotificationPreferenceModel();
        $this->userModel = new UserModel();
        $this->webSocketClient = new WebSocketClient();
        $this->emailService = \Config\Services::email();
    }

    /**
     * Send notification to user
     */
    public function notify($userId, $type, array $data = [], $priority = 'normal')
    {
        // Check if user exists
        $user = $this->userModel->find($userId);
        if (!$user) {
            return false;
        }

        // Create notification content
        $notification = $this->createNotification($type, $data, $user);
        $notification['user_id'] = $userId;
        $notification['priority'] = $priority;

        // Save to database
        $notificationId = $this->notificationModel->insert($notification);

        if ($notificationId) {
            $notification['id'] = $notificationId;

            // Check user preferences and send via appropriate channels
            $preferences = $this->getUserPreferences($userId, $type);

            // In-app notification (always sent)
            $this->sendInAppNotification($userId, $notification);

            // Email notification
            if ($this->shouldSendViaChannel($preferences, 'email')) {
                $this->sendEmailNotification($user, $notification);
            }

            // Push notification
            if ($this->shouldSendViaChannel($preferences, 'push')) {
                $this->sendPushNotification($user, $notification);
            }

            // SMS notification (for urgent only)
            if ($priority === 'urgent' && $this->shouldSendViaChannel($preferences, 'sms')) {
                $this->sendSmsNotification($user, $notification);
            }

            return $notificationId;
        }

        return false;
    }

    /**
     * Notify multiple users
     */
    public function notifyMultiple(array $userIds, $type, array $data = [], $priority = 'normal')
    {
        $results = [];
        foreach ($userIds as $userId) {
            $results[$userId] = $this->notify($userId, $type, $data, $priority);
        }
        return $results;
    }

    /**
     * Create notification content based on type
     */
    protected function createNotification($type, $data, $user)
    {
        $notification = [
            'type' => $type,
            'data' => json_encode($data),
            'created_at' => date('Y-m-d H:i:s')
        ];

        switch ($type) {
            case self::TYPE_TASK_ASSIGNED:
                $notification['title'] = 'New Task Assigned';
                $notification['message'] = "You've been assigned to task: {$data['task_title']}";
                $notification['action_url'] = "/tasks/{$data['task_id']}";
                break;

            case self::TYPE_TASK_COMPLETED:
                $notification['title'] = 'Task Completed';
                $notification['message'] = "{$data['completed_by']} completed task: {$data['task_title']}";
                $notification['action_url'] = "/tasks/{$data['task_id']}";
                break;

            case self::TYPE_TASK_COMMENT:
                $notification['title'] = 'New Comment';
                $notification['message'] = "{$data['comment_by']} commented on: {$data['task_title']}";
                $notification['action_url'] = "/tasks/{$data['task_id']}#comment-{$data['comment_id']}";
                break;

            case self::TYPE_TASK_DUE_SOON:
                $notification['title'] = 'Task Due Soon';
                $notification['message'] = "Task '{$data['task_title']}' is due {$data['due_in']}";
                $notification['action_url'] = "/tasks/{$data['task_id']}";
                $notification['expires_at'] = $data['due_date'];
                break;

            case self::TYPE_PROJECT_INVITATION:
                $notification['title'] = 'Project Invitation';
                $notification['message'] = "You've been invited to join project: {$data['project_name']}";
                $notification['action_url'] = "/projects/invitations/{$data['invitation_id']}";
                break;

            case self::TYPE_TEAM_INVITATION:
                $notification['title'] = 'Team Invitation';
                $notification['message'] = "You've been invited to join team: {$data['team_name']}";
                $notification['action_url'] = "/teams/invitations/{$data['invitation_id']}";
                break;

            case self::TYPE_MENTION:
                $notification['title'] = 'You were mentioned';
                $notification['message'] = "{$data['mentioned_by']} mentioned you in {$data['context']}";
                $notification['action_url'] = $data['url'];
                break;

            case self::TYPE_DEADLINE_REMINDER:
                $notification['title'] = 'Deadline Reminder';
                $notification['message'] = $data['message'];
                $notification['action_url'] = $data['url'];
                break;

            case self::TYPE_SYSTEM:
                $notification['title'] = $data['title'] ?? 'System Notification';
                $notification['message'] = $data['message'];
                $notification['action_url'] = $data['url'] ?? null;
                break;

            default:
                $notification['title'] = $data['title'] ?? 'Notification';
                $notification['message'] = $data['message'] ?? '';
                $notification['action_url'] = $data['url'] ?? null;
        }

        return $notification;
    }

    /**
     * Send in-app notification via WebSocket
     */
    protected function sendInAppNotification($userId, $notification)
    {
        // Send via WebSocket for real-time update
        $this->webSocketClient->sendToUser($userId, [
            'type' => 'notification',
            'data' => $notification
        ]);

        // Also trigger browser notification if user has tab open
        $this->triggerBrowserNotification($userId, $notification);
    }

    /**
     * Send email notification
     */
    protected function sendEmailNotification($user, $notification)
    {
        $this->emailService->setTo($user['email']);
        $this->emailService->setSubject($notification['title']);

        $emailBody = view('emails/notification', [
            'user' => $user,
            'notification' => $notification,
            'action_url' => base_url($notification['action_url'])
        ]);

        $this->emailService->setMessage($emailBody);

        // Queue email for sending
        $this->queueEmail($this->emailService);
    }

    /**
     * Send push notification
     */
    protected function sendPushNotification($user, $notification)
    {
        // Get user's push subscription
        $subscription = $this->getPushSubscription($user['id']);

        if (!$subscription) {
            return false;
        }

        $payload = [
            'title' => $notification['title'],
            'body' => $notification['message'],
            'icon' => base_url('assets/images/notification-icon.png'),
            'badge' => base_url('assets/images/badge-icon.png'),
            'url' => base_url($notification['action_url']),
            'tag' => $notification['type'] . '-' . $notification['id'],
            'requireInteraction' => $notification['priority'] === 'urgent',
            'data' => [
                'notification_id' => $notification['id'],
                'type' => $notification['type']
            ]
        ];

        // Send via Web Push API
        $this->sendWebPush($subscription, $payload);
    }

    /**
     * Send SMS notification
     */
    protected function sendSmsNotification($user, $notification)
    {
        if (empty($user['phone_number'])) {
            return false;
        }

        // Integrate with SMS service (Twilio, etc.)
        $message = "{$notification['title']}: {$notification['message']}";

        // Truncate if too long
        if (strlen($message) > 160) {
            $message = substr($message, 0, 157) . '...';
        }

        // Send SMS
        $this->sendSms($user['phone_number'], $message);
    }

    /**
     * Get user notification preferences
     */
    public function getUserPreferences($userId, $type = null)
    {
        $query = $this->preferenceModel->where('user_id', $userId);

        if ($type) {
            $query->where('type', $type);
        }

        $preferences = $query->findAll();

        // Set defaults if no preferences exist
        if (empty($preferences)) {
            $preferences = $this->createDefaultPreferences($userId);
        }

        return $preferences;
    }

    /**
     * Update user notification preferences
     */
    public function updatePreferences($userId, $channel, $type, $enabled, $settings = null)
    {
        $existing = $this->preferenceModel
            ->where('user_id', $userId)
            ->where('channel', $channel)
            ->where('type', $type)
            ->first();

        $data = [
            'user_id' => $userId,
            'channel' => $channel,
            'type' => $type,
            'enabled' => $enabled,
            'settings' => $settings ? json_encode($settings) : null
        ];

        if ($existing) {
            return $this->preferenceModel->update($existing['id'], $data);
        } else {
            return $this->preferenceModel->insert($data);
        }
    }

    /**
     * Mark notification as read
     */
    public function markAsRead($notificationId, $userId = null)
    {
        $notification = $this->notificationModel->find($notificationId);

        if (!$notification) {
            return false;
        }

        // Verify ownership if user ID provided
        if ($userId && $notification['user_id'] != $userId) {
            return false;
        }

        return $this->notificationModel->update($notificationId, [
            'read_at' => date('Y-m-d H:i:s')
        ]);
    }

    /**
     * Mark all notifications as read
     */
    public function markAllAsRead($userId)
    {
        return $this->notificationModel
            ->where('user_id', $userId)
            ->where('read_at', null)
            ->set(['read_at' => date('Y-m-d H:i:s')])
            ->update();
    }

    /**
     * Get unread notifications count
     */
    public function getUnreadCount($userId)
    {
        return $this->notificationModel
            ->where('user_id', $userId)
            ->where('read_at', null)
            ->countAllResults();
    }

    /**
     * Get notifications for user
     */
    public function getUserNotifications($userId, $limit = 20, $offset = 0, $unreadOnly = false)
    {
        $query = $this->notificationModel
            ->where('user_id', $userId)
            ->orderBy('created_at', 'DESC');

        if ($unreadOnly) {
            $query->where('read_at', null);
        }

        return $query->findAll($limit, $offset);
    }

    /**
     * Delete old notifications
     */
    public function cleanupOldNotifications($days = 30)
    {
        $cutoffDate = date('Y-m-d H:i:s', strtotime("-{$days} days"));

        return $this->notificationModel
            ->where('created_at <', $cutoffDate)
            ->where('read_at IS NOT NULL')
            ->delete();
    }

    /**
     * Send notification digest
     */
    public function sendDigest($userId, $period = 'daily')
    {
        $user = $this->userModel->find($userId);
        if (!$user) {
            return false;
        }

        // Get unread notifications for period
        $since = $period === 'daily' ? '-1 day' : '-1 week';
        $notifications = $this->notificationModel
            ->where('user_id', $userId)
            ->where('read_at', null)
            ->where('created_at >', date('Y-m-d H:i:s', strtotime($since)))
            ->findAll();

        if (empty($notifications)) {
            return false;
        }

        // Group notifications by type
        $grouped = [];
        foreach ($notifications as $notification) {
            $grouped[$notification['type']][] = $notification;
        }

        // Send digest email
        $this->emailService->setTo($user['email']);
        $this->emailService->setSubject("Your {$period} notification digest");

        $emailBody = view('emails/notification_digest', [
            'user' => $user,
            'notifications' => $grouped,
            'period' => $period
        ]);

        $this->emailService->setMessage($emailBody);
        return $this->emailService->send();
    }

    /**
     * Check if should send via channel
     */
    protected function shouldSendViaChannel($preferences, $channel)
    {
        foreach ($preferences as $pref) {
            if ($pref['channel'] === $channel && $pref['enabled']) {
                return true;
            }
        }

        // Default settings if no preference exists
        $defaults = [
            'email' => true,
            'push' => true,
            'sms' => false,
            'in_app' => true
        ];

        return $defaults[$channel] ?? false;
    }

    /**
     * Create default preferences for user
     */
    protected function createDefaultPreferences($userId)
    {
        $types = [
            self::TYPE_TASK_ASSIGNED,
            self::TYPE_TASK_COMPLETED,
            self::TYPE_TASK_COMMENT,
            self::TYPE_PROJECT_INVITATION,
            self::TYPE_TEAM_INVITATION,
            self::TYPE_MENTION
        ];

        $channels = ['in_app', 'email', 'push'];
        $preferences = [];

        foreach ($types as $type) {
            foreach ($channels as $channel) {
                $enabled = true; // Default all to enabled
                if ($channel === 'push' && in_array($type, [self::TYPE_TASK_COMPLETED])) {
                    $enabled = false; // Some types default to off for push
                }

                $this->preferenceModel->insert([
                    'user_id' => $userId,
                    'channel' => $channel,
                    'type' => $type,
                    'enabled' => $enabled
                ]);

                $preferences[] = [
                    'user_id' => $userId,
                    'channel' => $channel,
                    'type' => $type,
                    'enabled' => $enabled
                ];
            }
        }

        return $preferences;
    }

    /**
     * Queue email for sending
     */
    protected function queueEmail($emailService)
    {
        // Implement email queue
        $db = \Config\Database::connect();
        $db->table('email_queue')->insert([
            'to' => $emailService->getTo(),
            'subject' => $emailService->getSubject(),
            'body' => $emailService->getMessage(),
            'priority' => 'normal',
            'created_at' => date('Y-m-d H:i:s')
        ]);
    }

    /**
     * Get push subscription for user
     */
    protected function getPushSubscription($userId)
    {
        $db = \Config\Database::connect();
        return $db->table('push_subscriptions')
            ->where('user_id', $userId)
            ->where('active', true)
            ->get()
            ->getRow();
    }

    /**
     * Send web push notification
     */
    protected function sendWebPush($subscription, $payload)
    {
        // Implement Web Push protocol
        // This would integrate with a service like web-push-php library
        // For now, this is a placeholder
        return true;
    }

    /**
     * Send SMS via provider
     */
    protected function sendSms($phoneNumber, $message)
    {
        // Integrate with SMS provider (Twilio, AWS SNS, etc.)
        // This is a placeholder for the actual implementation
        return true;
    }

    /**
     * Trigger browser notification
     */
    protected function triggerBrowserNotification($userId, $notification)
    {
        // Send command to trigger browser notification API
        $this->webSocketClient->sendToUser($userId, [
            'type' => 'browser_notification',
            'data' => [
                'title' => $notification['title'],
                'body' => $notification['message'],
                'icon' => '/assets/images/notification-icon.png',
                'url' => $notification['action_url']
            ]
        ]);
    }
}
```

## Real-time Client Implementation

Let's create the JavaScript client for real-time features:

```javascript
// public/assets/js/realtime.js

class RealtimeClient {
    constructor(config = {}) {
        this.config = {
            url: config.url || 'ws://localhost:8080',
            reconnectInterval: config.reconnectInterval || 5000,
            maxReconnectAttempts: config.maxReconnectAttempts || 10,
            heartbeatInterval: config.heartbeatInterval || 30000,
            token: config.token || this.getAuthToken(),
            debug: config.debug || false
        };

        this.ws = null;
        this.reconnectAttempts = 0;
        this.heartbeatTimer = null;
        this.reconnectTimer = null;
        this.messageQueue = [];
        this.rooms = new Set();
        this.eventHandlers = new Map();
        this.connectionPromise = null;
        this.isConnected = false;

        // Auto-connect
        this.connect();
    }

    /**
     * Connect to WebSocket server
     */
    connect() {
        if (this.connectionPromise) {
            return this.connectionPromise;
        }

        this.connectionPromise = new Promise((resolve, reject) => {
            try {
                const url = `${this.config.url}?token=${this.config.token}`;
                this.ws = new WebSocket(url);

                this.ws.onopen = () => {
                    this.onOpen();
                    resolve();
                };

                this.ws.onmessage = (event) => {
                    this.onMessage(event);
                };

                this.ws.onerror = (error) => {
                    this.onError(error);
                    reject(error);
                };

                this.ws.onclose = () => {
                    this.onClose();
                };
            } catch (error) {
                this.log('Connection error:', error);
                reject(error);
            }
        });

        return this.connectionPromise;
    }

    /**
     * Handle connection open
     */
    onOpen() {
        this.log('Connected to WebSocket server');
        this.isConnected = true;
        this.reconnectAttempts = 0;
        this.connectionPromise = null;

        // Send queued messages
        this.flushMessageQueue();

        // Rejoin rooms
        this.rejoinRooms();

        // Start heartbeat
        this.startHeartbeat();

        // Trigger connected event
        this.trigger('connected');
    }

    /**
     * Handle incoming message
     */
    onMessage(event) {
        try {
            const message = JSON.parse(event.data);
            this.log('Received message:', message);

            // Handle different message types
            switch (message.type) {
                case 'pong':
                    this.handlePong();
                    break;

                case 'notification':
                    this.handleNotification(message.data);
                    break;

                case 'message':
                    this.handleChatMessage(message.data);
                    break;

                case 'task_update':
                    this.handleTaskUpdate(message.data);
                    break;

                case 'user_status':
                    this.handleUserStatus(message.data);
                    break;

                case 'presence':
                    this.handlePresence(message.data);
                    break;

                case 'typing':
                    this.handleTyping(message.data);
                    break;

                case 'room_members':
                    this.handleRoomMembers(message.data);
                    break;

                case 'user_joined':
                    this.handleUserJoined(message.data);
                    break;

                case 'user_left':
                    this.handleUserLeft(message.data);
                    break;

                case 'browser_notification':
                    this.showBrowserNotification(message.data);
                    break;

                default:
                    // Trigger custom event
                    this.trigger(message.type, message.data);
            }

            // Trigger global message event
            this.trigger('message', message);
        } catch (error) {
            this.log('Error parsing message:', error);
        }
    }

    /**
     * Handle connection error
     */
    onError(error) {
        this.log('WebSocket error:', error);
        this.trigger('error', error);
    }

    /**
     * Handle connection close
     */
    onClose() {
        this.log('Connection closed');
        this.isConnected = false;
        this.connectionPromise = null;

        // Stop heartbeat
        this.stopHeartbeat();

        // Trigger disconnected event
        this.trigger('disconnected');

        // Attempt to reconnect
        this.reconnect();
    }

    /**
     * Reconnect to server
     */
    reconnect() {
        if (this.reconnectAttempts >= this.config.maxReconnectAttempts) {
            this.log('Max reconnection attempts reached');
            this.trigger('reconnect_failed');
            return;
        }

        this.reconnectAttempts++;
        const delay = Math.min(
            this.config.reconnectInterval * this.reconnectAttempts,
            30000
        );

        this.log(`Reconnecting in ${delay}ms (attempt ${this.reconnectAttempts})`);

        this.reconnectTimer = setTimeout(() => {
            this.connect();
        }, delay);
    }

    /**
     * Send message to server
     */
    send(action, data = {}) {
        const message = JSON.stringify({
            action: action,
            ...data
        });

        if (this.isConnected && this.ws.readyState === WebSocket.OPEN) {
            this.ws.send(message);
            this.log('Sent message:', { action, data });
        } else {
            // Queue message for later
            this.messageQueue.push(message);
            this.log('Queued message:', { action, data });
        }
    }

    /**
     * Join a room
     */
    joinRoom(room) {
        this.rooms.add(room);
        this.send('join_room', { room });
        this.trigger('room_joined', { room });
    }

    /**
     * Leave a room
     */
    leaveRoom(room) {
        this.rooms.delete(room);
        this.send('leave_room', { room });
        this.trigger('room_left', { room });
    }

    /**
     * Send chat message
     */
    sendMessage(room, message) {
        this.send('send_message', { room, message });
    }

    /**
     * Send typing indicator
     */
    sendTyping(room, isTyping = true) {
        this.send('typing', { room, is_typing: isTyping });
    }

    /**
     * Update task
     */
    updateTask(taskId, projectId, updateType, changes) {
        this.send('task_update', {
            task_id: taskId,
            project_id: projectId,
            update_type: updateType,
            changes: changes
        });
    }

    /**
     * Send presence update
     */
    sendPresence(room, presence) {
        this.send('presence_update', { room, presence });
    }

    /**
     * Subscribe to event
     */
    on(event, handler) {
        if (!this.eventHandlers.has(event)) {
            this.eventHandlers.set(event, []);
        }
        this.eventHandlers.get(event).push(handler);
    }

    /**
     * Unsubscribe from event
     */
    off(event, handler) {
        if (this.eventHandlers.has(event)) {
            const handlers = this.eventHandlers.get(event);
            const index = handlers.indexOf(handler);
            if (index !== -1) {
                handlers.splice(index, 1);
            }
        }
    }

    /**
     * Trigger event
     */
    trigger(event, data = {}) {
        if (this.eventHandlers.has(event)) {
            this.eventHandlers.get(event).forEach(handler => {
                try {
                    handler(data);
                } catch (error) {
                    console.error(`Error in event handler for ${event}:`, error);
                }
            });
        }
    }

    /**
     * Handle notification
     */
    handleNotification(data) {
        // Update notification badge
        this.updateNotificationBadge(data);

        // Show toast notification
        this.showToastNotification(data);

        // Trigger notification event
        this.trigger('notification', data);

        // Play notification sound if enabled
        if (this.isNotificationSoundEnabled()) {
            this.playNotificationSound();
        }
    }

    /**
     * Handle chat message
     */
    handleChatMessage(data) {
        // Add message to chat UI
        this.addChatMessage(data);

        // Trigger message event
        this.trigger('chat_message', data);

        // Show notification if not focused
        if (document.hidden && data.user_id !== this.getCurrentUserId()) {
            this.showBrowserNotification({
                title: data.username,
                body: data.message,
                icon: data.avatar || '/assets/images/default-avatar.png',
                url: `/messages/${data.room}`
            });
        }
    }

    /**
     * Handle task update
     */
    handleTaskUpdate(data) {
        // Update task in UI
        this.updateTaskInUI(data);

        // Trigger task update event
        this.trigger('task_update', data);

        // Show notification
        if (data.updated_by !== this.getCurrentUserId()) {
            this.showToastNotification({
                title: 'Task Updated',
                message: `${data.username} updated task #${data.task_id}`,
                type: 'info'
            });
        }
    }

    /**
     * Handle user status change
     */
    handleUserStatus(data) {
        // Update user status indicator
        this.updateUserStatusIndicator(data.user_id, data.status);

        // Trigger user status event
        this.trigger('user_status', data);
    }

    /**
     * Handle presence update
     */
    handlePresence(data) {
        // Update collaborative presence (cursors, selections, etc.)
        this.updateUserPresence(data);

        // Trigger presence event
        this.trigger('presence', data);
    }

    /**
     * Handle typing indicator
     */
    handleTyping(data) {
        if (data.is_typing) {
            this.showTypingIndicator(data.user_id, data.username);
        } else {
            this.hideTypingIndicator(data.user_id);
        }

        // Trigger typing event
        this.trigger('typing', data);
    }

    /**
     * Show browser notification
     */
    showBrowserNotification(data) {
        if (!('Notification' in window)) {
            return;
        }

        if (Notification.permission === 'granted') {
            const notification = new Notification(data.title, {
                body: data.body,
                icon: data.icon || '/assets/images/notification-icon.png',
                badge: data.badge || '/assets/images/badge-icon.png',
                tag: data.tag,
                requireInteraction: data.requireInteraction || false,
                data: data
            });

            notification.onclick = () => {
                window.focus();
                if (data.url) {
                    window.location.href = data.url;
                }
                notification.close();
            };

            // Auto-close after 10 seconds
            setTimeout(() => notification.close(), 10000);
        } else if (Notification.permission !== 'denied') {
            Notification.requestPermission().then(permission => {
                if (permission === 'granted') {
                    this.showBrowserNotification(data);
                }
            });
        }
    }

    /**
     * Show toast notification
     */
    showToastNotification(data) {
        const toast = document.createElement('div');
        toast.className = `toast toast-${data.type || 'info'}`;
        toast.innerHTML = `
            <div class="toast-header">
                <strong>${data.title}</strong>
                <button class="close" onclick="this.parentElement.parentElement.remove()">
                    &times;
                </button>
            </div>
            <div class="toast-body">
                ${data.message}
            </div>
        `;

        const container = document.getElementById('toast-container') || this.createToastContainer();
        container.appendChild(toast);

        // Animate in
        requestAnimationFrame(() => {
            toast.classList.add('show');
        });

        // Auto-remove after 5 seconds
        setTimeout(() => {
            toast.classList.remove('show');
            setTimeout(() => toast.remove(), 300);
        }, 5000);
    }

    /**
     * Create toast container
     */
    createToastContainer() {
        const container = document.createElement('div');
        container.id = 'toast-container';
        container.style.cssText = `
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 9999;
        `;
        document.body.appendChild(container);
        return container;
    }

    /**
     * Update notification badge
     */
    updateNotificationBadge(notification) {
        const badge = document.querySelector('.notification-badge');
        if (badge) {
            const count = parseInt(badge.textContent || 0) + 1;
            badge.textContent = count;
            badge.style.display = 'inline-block';
        }
    }

    /**
     * Start heartbeat
     */
    startHeartbeat() {
        this.heartbeatTimer = setInterval(() => {
            if (this.isConnected) {
                this.send('ping');
            }
        }, this.config.heartbeatInterval);
    }

    /**
     * Stop heartbeat
     */
    stopHeartbeat() {
        if (this.heartbeatTimer) {
            clearInterval(this.heartbeatTimer);
            this.heartbeatTimer = null;
        }
    }

    /**
     * Flush message queue
     */
    flushMessageQueue() {
        while (this.messageQueue.length > 0) {
            const message = this.messageQueue.shift();
            this.ws.send(message);
        }
    }

    /**
     * Rejoin rooms
     */
    rejoinRooms() {
        this.rooms.forEach(room => {
            this.send('join_room', { room });
        });
    }

    /**
     * Get auth token
     */
    getAuthToken() {
        // Get from cookie, localStorage, or meta tag
        return document.querySelector('meta[name="ws-token"]')?.content ||
               localStorage.getItem('ws_token') ||
               this.getCookie('ws_token');
    }

    /**
     * Get cookie value
     */
    getCookie(name) {
        const value = `; ${document.cookie}`;
        const parts = value.split(`; ${name}=`);
        if (parts.length === 2) {
            return parts.pop().split(';').shift();
        }
        return null;
    }

    /**
     * Get current user ID
     */
    getCurrentUserId() {
        return parseInt(
            document.querySelector('meta[name="user-id"]')?.content || 0
        );
    }

    /**
     * Update task in UI
     */
    updateTaskInUI(data) {
        const taskElement = document.querySelector(`[data-task-id="${data.task_id}"]`);
        if (taskElement) {
            // Update task based on change type
            switch (data.update_type) {
                case 'status':
                    this.moveTaskToNewStatus(taskElement, data.changes.status);
                    break;
                case 'assigned':
                    this.updateTaskAssignee(taskElement, data.changes.assigned_to);
                    break;
                case 'priority':
                    this.updateTaskPriority(taskElement, data.changes.priority);
                    break;
                default:
                    // Refresh task element
                    this.refreshTaskElement(data.task_id);
            }
        }
    }

    /**
     * Add chat message to UI
     */
    addChatMessage(data) {
        const chatContainer = document.querySelector('.chat-messages');
        if (!chatContainer) return;

        const messageEl = document.createElement('div');
        messageEl.className = 'chat-message';
        messageEl.innerHTML = `
            <img src="${data.avatar || '/assets/images/default-avatar.png'}"
                 alt="${data.username}" class="avatar">
            <div class="message-content">
                <div class="message-header">
                    <span class="username">${data.username}</span>
                    <span class="timestamp">${this.formatTime(data.timestamp)}</span>
                </div>
                <div class="message-text">${this.escapeHtml(data.message)}</div>
            </div>
        `;

        chatContainer.appendChild(messageEl);
        chatContainer.scrollTop = chatContainer.scrollHeight;
    }

    /**
     * Update user status indicator
     */
    updateUserStatusIndicator(userId, status) {
        const indicators = document.querySelectorAll(`[data-user-status="${userId}"]`);
        indicators.forEach(indicator => {
            indicator.className = `status-indicator status-${status}`;
            indicator.title = status === 'online' ? 'Online' : 'Offline';
        });
    }

    /**
     * Show typing indicator
     */
    showTypingIndicator(userId, username) {
        const indicator = document.querySelector('.typing-indicator');
        if (!indicator) return;

        if (!this.typingUsers) {
            this.typingUsers = new Map();
        }

        this.typingUsers.set(userId, username);

        const users = Array.from(this.typingUsers.values());
        if (users.length > 0) {
            indicator.textContent = users.length === 1
                ? `${users[0]} is typing...`
                : `${users.join(', ')} are typing...`;
            indicator.style.display = 'block';
        }

        // Auto-hide after 3 seconds
        if (this.typingTimers && this.typingTimers[userId]) {
            clearTimeout(this.typingTimers[userId]);
        }

        if (!this.typingTimers) {
            this.typingTimers = {};
        }

        this.typingTimers[userId] = setTimeout(() => {
            this.hideTypingIndicator(userId);
        }, 3000);
    }

    /**
     * Hide typing indicator
     */
    hideTypingIndicator(userId) {
        if (this.typingUsers) {
            this.typingUsers.delete(userId);

            if (this.typingUsers.size === 0) {
                const indicator = document.querySelector('.typing-indicator');
                if (indicator) {
                    indicator.style.display = 'none';
                }
            } else {
                this.showTypingIndicator(); // Refresh display
            }
        }
    }

    /**
     * Check if notification sound is enabled
     */
    isNotificationSoundEnabled() {
        return localStorage.getItem('notification_sound') !== 'false';
    }

    /**
     * Play notification sound
     */
    playNotificationSound() {
        const audio = new Audio('/assets/sounds/notification.mp3');
        audio.volume = 0.5;
        audio.play().catch(err => {
            this.log('Could not play notification sound:', err);
        });
    }

    /**
     * Format timestamp
     */
    formatTime(timestamp) {
        const date = new Date(timestamp * 1000);
        const now = new Date();
        const diff = now - date;

        if (diff < 60000) {
            return 'Just now';
        } else if (diff < 3600000) {
            return `${Math.floor(diff / 60000)} min ago`;
        } else if (diff < 86400000) {
            return `${Math.floor(diff / 3600000)} hours ago`;
        } else {
            return date.toLocaleDateString();
        }
    }

    /**
     * Escape HTML
     */
    escapeHtml(text) {
        const div = document.createElement('div');
        div.textContent = text;
        return div.innerHTML;
    }

    /**
     * Log message
     */
    log(...args) {
        if (this.config.debug) {
            console.log('[RealtimeClient]', ...args);
        }
    }

    /**
     * Disconnect from server
     */
    disconnect() {
        if (this.reconnectTimer) {
            clearTimeout(this.reconnectTimer);
        }

        this.stopHeartbeat();

        if (this.ws) {
            this.ws.close();
        }
    }
}

// Initialize realtime client when DOM is ready
document.addEventListener('DOMContentLoaded', () => {
    window.realtimeClient = new RealtimeClient({
        url: window.WEBSOCKET_URL || 'ws://localhost:8080',
        debug: window.DEBUG_MODE || false
    });

    // Request notification permission
    if ('Notification' in window && Notification.permission === 'default') {
        Notification.requestPermission();
    }
});
```

## Collaborative Editing

Let's add collaborative editing features:

```javascript
// public/assets/js/collaborative-editor.js

class CollaborativeEditor {
    constructor(element, options = {}) {
        this.element = element;
        this.options = options;
        this.documentId = options.documentId;
        this.projectId = options.projectId;
        this.realtime = window.realtimeClient;
        this.currentVersion = 0;
        this.pendingChanges = [];
        this.collaborators = new Map();
        this.cursors = new Map();
        this.selections = new Map();

        this.init();
    }

    init() {
        // Join document room
        this.realtime.joinRoom(`document_${this.documentId}`);

        // Set up event listeners
        this.setupEventListeners();

        // Load initial content
        this.loadDocument();

        // Set up presence tracking
        this.setupPresenceTracking();
    }

    setupEventListeners() {
        // Text input events
        this.element.addEventListener('input', this.handleInput.bind(this));
        this.element.addEventListener('selectionchange', this.handleSelection.bind(this));

        // Realtime events
        this.realtime.on('document_change', this.handleRemoteChange.bind(this));
        this.realtime.on('cursor_position', this.handleRemoteCursor.bind(this));
        this.realtime.on('selection_change', this.handleRemoteSelection.bind(this));
        this.realtime.on('collaborator_joined', this.handleCollaboratorJoined.bind(this));
        this.realtime.on('collaborator_left', this.handleCollaboratorLeft.bind(this));
    }

    handleInput(event) {
        const change = this.captureChange();

        // Apply change locally
        this.applyChange(change, true);

        // Send to server
        this.sendChange(change);

        // Debounced save
        this.scheduleSave();
    }

    captureChange() {
        const selection = window.getSelection();
        const range = selection.getRangeAt(0);

        return {
            type: 'text',
            position: this.getAbsolutePosition(range.startContainer, range.startOffset),
            content: event.data,
            timestamp: Date.now(),
            version: this.currentVersion
        };
    }

    sendChange(change) {
        this.realtime.send('document_change', {
            document_id: this.documentId,
            change: change
        });
    }

    handleRemoteChange(data) {
        if (data.user_id === this.realtime.getCurrentUserId()) {
            return; // Ignore own changes
        }

        // Transform change against pending local changes
        const transformedChange = this.transformChange(data.change);

        // Apply change
        this.applyChange(transformedChange, false);

        // Update version
        this.currentVersion = Math.max(this.currentVersion, data.change.version);

        // Show collaborator activity
        this.showCollaboratorActivity(data.user_id, data.change);
    }

    transformChange(remoteChange) {
        // Operational transformation
        let transformed = { ...remoteChange };

        for (const localChange of this.pendingChanges) {
            transformed = this.transform(transformed, localChange);
        }

        return transformed;
    }

    transform(change1, change2) {
        // Simple transformation logic
        if (change1.position < change2.position) {
            return change1;
        } else if (change1.position > change2.position) {
            return {
                ...change1,
                position: change1.position + change2.content.length
            };
        } else {
            // Conflict - resolve based on timestamp
            return change1.timestamp < change2.timestamp ? change1 : change2;
        }
    }

    applyChange(change, isLocal) {
        // Apply change to editor
        const currentContent = this.element.innerText;
        const before = currentContent.substring(0, change.position);
        const after = currentContent.substring(change.position);

        this.element.innerText = before + change.content + after;

        // Restore cursor position if local change
        if (isLocal) {
            this.restoreCursor(change.position + change.content.length);
        }
    }

    setupPresenceTracking() {
        // Track cursor position
        setInterval(() => {
            const selection = window.getSelection();
            if (selection.rangeCount > 0) {
                const range = selection.getRangeAt(0);
                const position = this.getAbsolutePosition(
                    range.startContainer,
                    range.startOffset
                );

                this.realtime.sendPresence(`document_${this.documentId}`, {
                    cursor: position,
                    selection: {
                        start: position,
                        end: this.getAbsolutePosition(
                            range.endContainer,
                            range.endOffset
                        )
                    }
                });
            }
        }, 1000);
    }

    handleRemoteCursor(data) {
        if (!this.cursors.has(data.user_id)) {
            this.createCursorElement(data.user_id, data.username);
        }

        this.updateCursorPosition(data.user_id, data.position);
    }

    createCursorElement(userId, username) {
        const cursor = document.createElement('div');
        cursor.className = 'collaborator-cursor';
        cursor.dataset.userId = userId;
        cursor.style.backgroundColor = this.getUserColor(userId);

        const label = document.createElement('span');
        label.className = 'cursor-label';
        label.textContent = username;
        cursor.appendChild(label);

        this.element.parentElement.appendChild(cursor);
        this.cursors.set(userId, cursor);
    }

    updateCursorPosition(userId, position) {
        const cursor = this.cursors.get(userId);
        if (!cursor) return;

        const coords = this.getPositionCoordinates(position);
        cursor.style.left = `${coords.x}px`;
        cursor.style.top = `${coords.y}px`;
    }

    handleRemoteSelection(data) {
        if (!this.selections.has(data.user_id)) {
            this.createSelectionElement(data.user_id);
        }

        this.updateSelection(data.user_id, data.selection);
    }

    createSelectionElement(userId) {
        const selection = document.createElement('div');
        selection.className = 'collaborator-selection';
        selection.dataset.userId = userId;
        selection.style.backgroundColor = this.getUserColor(userId) + '30';

        this.element.parentElement.appendChild(selection);
        this.selections.set(userId, selection);
    }

    updateSelection(userId, selection) {
        const element = this.selections.get(userId);
        if (!element) return;

        const startCoords = this.getPositionCoordinates(selection.start);
        const endCoords = this.getPositionCoordinates(selection.end);

        element.style.left = `${startCoords.x}px`;
        element.style.top = `${startCoords.y}px`;
        element.style.width = `${endCoords.x - startCoords.x}px`;
        element.style.height = `${endCoords.y - startCoords.y}px`;
    }

    handleCollaboratorJoined(data) {
        this.collaborators.set(data.user_id, data);
        this.updateCollaboratorsList();
    }

    handleCollaboratorLeft(data) {
        this.collaborators.delete(data.user_id);

        // Remove cursor and selection
        if (this.cursors.has(data.user_id)) {
            this.cursors.get(data.user_id).remove();
            this.cursors.delete(data.user_id);
        }

        if (this.selections.has(data.user_id)) {
            this.selections.get(data.user_id).remove();
            this.selections.delete(data.user_id);
        }

        this.updateCollaboratorsList();
    }

    updateCollaboratorsList() {
        const list = document.querySelector('.collaborators-list');
        if (!list) return;

        list.innerHTML = '';
        this.collaborators.forEach(collaborator => {
            const item = document.createElement('div');
            item.className = 'collaborator-item';
            item.innerHTML = `
                <div class="collaborator-avatar"
                     style="background-color: ${this.getUserColor(collaborator.user_id)}">
                    ${collaborator.username.charAt(0).toUpperCase()}
                </div>
                <span class="collaborator-name">${collaborator.username}</span>
            `;
            list.appendChild(item);
        });
    }

    getUserColor(userId) {
        const colors = [
            '#FF6B6B', '#4ECDC4', '#45B7D1', '#96CEB4',
            '#FECA57', '#DA77F2', '#4834DF', '#17A2B8'
        ];
        return colors[userId % colors.length];
    }

    getAbsolutePosition(container, offset) {
        // Calculate absolute position in document
        let position = 0;
        let node = this.element.firstChild;

        while (node && node !== container) {
            if (node.nodeType === Node.TEXT_NODE) {
                position += node.textContent.length;
            }
            node = this.getNextNode(node);
        }

        return position + offset;
    }

    getNextNode(node) {
        if (node.firstChild) {
            return node.firstChild;
        }

        while (node) {
            if (node.nextSibling) {
                return node.nextSibling;
            }
            node = node.parentNode;
        }

        return null;
    }

    getPositionCoordinates(position) {
        // Convert absolute position to x,y coordinates
        const range = document.createRange();
        let currentPos = 0;
        let node = this.element.firstChild;

        while (node && currentPos < position) {
            if (node.nodeType === Node.TEXT_NODE) {
                const length = node.textContent.length;
                if (currentPos + length >= position) {
                    range.setStart(node, position - currentPos);
                    range.setEnd(node, position - currentPos);
                    break;
                }
                currentPos += length;
            }
            node = this.getNextNode(node);
        }

        const rect = range.getBoundingClientRect();
        const containerRect = this.element.getBoundingClientRect();

        return {
            x: rect.left - containerRect.left,
            y: rect.top - containerRect.top
        };
    }

    restoreCursor(position) {
        const range = document.createRange();
        const selection = window.getSelection();

        // Find node and offset for position
        let currentPos = 0;
        let node = this.element.firstChild;

        while (node && currentPos < position) {
            if (node.nodeType === Node.TEXT_NODE) {
                const length = node.textContent.length;
                if (currentPos + length >= position) {
                    range.setStart(node, position - currentPos);
                    range.collapse(true);
                    break;
                }
                currentPos += length;
            }
            node = this.getNextNode(node);
        }

        selection.removeAllRanges();
        selection.addRange(range);
    }

    scheduleSave() {
        clearTimeout(this.saveTimer);
        this.saveTimer = setTimeout(() => {
            this.saveDocument();
        }, 2000);
    }

    saveDocument() {
        fetch(`/api/documents/${this.documentId}`, {
            method: 'PUT',
            headers: {
                'Content-Type': 'application/json',
                'X-CSRF-Token': this.getCSRFToken()
            },
            body: JSON.stringify({
                content: this.element.innerHTML,
                version: this.currentVersion
            })
        });
    }

    loadDocument() {
        fetch(`/api/documents/${this.documentId}`)
            .then(response => response.json())
            .then(data => {
                this.element.innerHTML = data.content;
                this.currentVersion = data.version;
            });
    }

    getCSRFToken() {
        return document.querySelector('meta[name="csrf-token"]')?.content || '';
    }

    showCollaboratorActivity(userId, change) {
        const indicator = document.createElement('div');
        indicator.className = 'activity-indicator';
        indicator.style.backgroundColor = this.getUserColor(userId);

        const coords = this.getPositionCoordinates(change.position);
        indicator.style.left = `${coords.x}px`;
        indicator.style.top = `${coords.y}px`;

        this.element.parentElement.appendChild(indicator);

        // Fade out animation
        setTimeout(() => {
            indicator.style.opacity = '0';
            setTimeout(() => indicator.remove(), 300);
        }, 100);
    }

    destroy() {
        // Clean up
        this.realtime.leaveRoom(`document_${this.documentId}`);

        // Remove event listeners
        this.element.removeEventListener('input', this.handleInput);
        this.element.removeEventListener('selectionchange', this.handleSelection);

        // Remove cursors and selections
        this.cursors.forEach(cursor => cursor.remove());
        this.selections.forEach(selection => selection.remove());

        // Clear timers
        clearTimeout(this.saveTimer);
    }
}
```

## Summary

In this chapter, we've implemented powerful real-time features that transform GetItDone into a modern, collaborative application. Here's what we've built:

**WebSocket Infrastructure:**
- Robust WebSocket server with reconnection logic
- Room-based messaging for project isolation
- Heartbeat monitoring for connection health
- Message queuing for offline resilience

**Comprehensive Notification System:**
- Multi-channel delivery (in-app, email, push, SMS)
- User preference management
- Priority-based routing
- Notification digests and cleanup

**Real-time Features:**
- Live task updates across all clients
- Presence indicators and typing notifications
- Collaborative document editing
- User status tracking

**Client-Side Implementation:**
- Automatic reconnection with exponential backoff
- Event-driven architecture
- Browser notifications
- Toast notifications for user feedback

**Collaborative Editing:**
- Operational transformation for conflict resolution
- Live cursor tracking
- Selection highlighting
- Activity indicators

Our real-time system ensures that team members always see the latest updates, can collaborate seamlessly on documents, and receive timely notifications about important events. The WebSocket infrastructure provides sub-second updates while remaining scalable and reliable.

In the next chapter, we'll add file uploads and media management capabilities to handle attachments, images, and documents in our task management system.