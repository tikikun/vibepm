# Ticket: WebSocket Connection Setup

**Ticket ID**: MSG-001-TKT001  
**Epic**: [Real-Time Messaging](epic.md)  
**Status**: Todo  
**Priority**: High  
**Story Points**: 5  
**Assignee**: Unassigned

## Description
As a user, I want to establish a persistent WebSocket connection so that I can receive messages in real-time without polling.

## Requirements

### Functional Requirements
- Establish WebSocket connection on app load
- Authenticate WebSocket connection with JWT
- Auto-reconnect on disconnect (with exponential backoff)
- Heartbeat/ping-pong for connection health
- Connection state management (connecting, connected, disconnected, error)
- Handle connection errors gracefully

### Technical Requirements
- Socket.io server setup with namespace `/socket.io`
- JWT authentication middleware for WebSocket
- Reconnection logic with configurable attempts (max 10)
- Heartbeat interval (25 seconds)
- Store connection in Redis for multi-instance support
- Emit connection events to client

### WebSocket Events
**Client → Server:**
- `connection` - Initial connection
- `authenticate` - Auth with JWT token
- `ping` - Heartbeat

**Server → Client:**
- `connected` - Connection established
- `disconnect` - Server disconnect
- `reconnecting` - Attempting reconnect
- `error` - Connection error
- `pong` - Heartbeat response

## Acceptance Criteria
- [ ] WebSocket connects within 2 seconds
- [ ] Authentication rejects invalid tokens
- [ ] Auto-reconnect on disconnect (up to 10 attempts)
- [ ] Heartbeat maintains connection
- [ ] Connection state properly tracked
- [ ] Support 10,000+ concurrent connections

## Technical Notes
```javascript
// Connection Flow
const socket = io(SOCKET_URL, {
  auth: { token: accessToken },
  reconnection: true,
  reconnectionAttempts: 10,
  reconnectionDelay: 1000,
  reconnectionDelayMax: 5000,
  pingTimeout: 20000,
  pingInterval: 25000
});
```

## Related Tickets
- [Ticket: User Login](../epic-user-auth/ticket-user-login.md) - Token generation
- [Ticket: Send/Receive Messages](ticket-send-receive-messages.md) - Message handling

## Sub-tasks
- [ ] Set up Socket.io server
- [ ] Implement JWT auth middleware
- [ ] Add reconnection logic
- [ ] Implement heartbeat mechanism
- [ ] Add Redis for connection tracking
- [ ] Build frontend connection manager
- [ ] Write unit tests
- [ ] Load test concurrent connections
