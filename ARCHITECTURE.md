# Chat Application Architecture

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Client Layer                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │  Web App    │  │  Mobile iOS │  │ Mobile Android│        │
│  │  (React)    │  │   (Swift)   │  │   (Kotlin)   │        │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘         │
└─────────┼────────────────┼────────────────┼─────────────────┘
          │                │                │
          └────────────────┼────────────────┘
                           │
┌──────────────────────────┼──────────────────────────┐
│                   API Gateway                        │
│              (Nginx + Load Balancing)               │
└──────────────────────────┬──────────────────────────┘
                           │
┌──────────────────────────┼──────────────────────────┐
│                   Service Layer                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │
│  │ Auth Service│  │ Chat Service│  │User Service │  │
│  │   (Node.js) │  │  (Node.js)  │  │  (Node.js)  │  │
│  └─────────────┘  └─────────────┘  └─────────────┘  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │
│  │File Service │  │Notify Service│ │Room Service │  │
│  │   (Node.js) │  │   (Node.js) │  │  (Node.js)  │  │
│  └─────────────┘  └─────────────┘  └─────────────┘  │
└──────────────────────────┬──────────────────────────┘
                           │
┌──────────────────────────┼──────────────────────────┐
│                   Data Layer                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │
│  │  MongoDB    │  │    Redis    │  │  S3 Bucket  │  │
│  │ (Messages)  │  │  (Cache)    │  │  (Files)    │  │
│  └─────────────┘  └─────────────┘  └─────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Technology Stack

### Frontend
- **Framework**: React.js with TypeScript
- **State Management**: Redux Toolkit
- **Real-time**: Socket.io-client
- **Styling**: Tailwind CSS
- **Build Tool**: Vite

### Backend
- **Runtime**: Node.js 20+
- **Framework**: Express.js
- **Real-time**: Socket.io
- **API Documentation**: Swagger/OpenAPI
- **Authentication**: JWT + OAuth 2.0

### Database
- **Primary DB**: MongoDB 6.0
- **Cache**: Redis 7.0
- **Search**: Elasticsearch (future)

### Infrastructure
- **Containerization**: Docker
- **Orchestration**: Kubernetes
- **CI/CD**: GitHub Actions
- **Cloud**: AWS (EC2, RDS, S3, CloudFront)

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `POST /api/auth/refresh` - Refresh token
- `POST /api/auth/forgot-password` - Password recovery

### Messages
- `GET /api/messages/:roomId` - Get room messages
- `POST /api/messages` - Send message
- `DELETE /api/messages/:id` - Delete message
- `PUT /api/messages/:id` - Edit message

### Rooms
- `GET /api/rooms` - List user rooms
- `POST /api/rooms` - Create room
- `GET /api/rooms/:id` - Get room details
- `PUT /api/rooms/:id` - Update room
- `DELETE /api/rooms/:id` - Delete room
- `POST /api/rooms/:id/join` - Join room
- `POST /api/rooms/:id/leave` - Leave room

### Files
- `POST /api/files/upload` - Upload file
- `GET /api/files/:id` - Download file
- `DELETE /api/files/:id` - Delete file

### Users
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update profile
- `GET /api/users/search` - Search users
- `GET /api/users/:id` - Get user by ID

## WebSocket Events

### Client to Server
- `join_room` - Join a chat room
- `leave_room` - Leave a chat room
- `send_message` - Send a message
- `typing` - User is typing
- `stop_typing` - User stopped typing
- `message_read` - Mark message as read

### Server to Client
- `new_message` - Receive new message
- `message_deleted` - Message was deleted
- `message_edited` - Message was edited
- `user_joined` - User joined room
- `user_left` - User left room
- `typing_update` - Typing status update
- `notification` - Push notification

## Database Schema

### Users Collection
```javascript
{
  _id: ObjectId,
  username: String,
  email: String,
  passwordHash: String,
  avatar: String,
  status: String, // online, offline, away
  lastSeen: Date,
  createdAt: Date,
  updatedAt: Date
}
```

### Messages Collection
```javascript
{
  _id: ObjectId,
  roomId: ObjectId,
  senderId: ObjectId,
  content: String,
  type: String, // text, image, file, audio
  attachments: [{
    url: String,
    name: String,
    size: Number,
    type: String
  }],
  replyTo: ObjectId,
  edited: Boolean,
  editedAt: Date,
  readBy: [ObjectId],
  createdAt: Date
}
```

### Rooms Collection
```javascript
{
  _id: ObjectId,
  name: String,
  type: String, // direct, group, channel
  description: String,
  avatar: String,
  members: [ObjectId],
  admins: [ObjectId],
  createdBy: ObjectId,
  lastMessage: ObjectId,
  createdAt: Date,
  updatedAt: Date
}
```
