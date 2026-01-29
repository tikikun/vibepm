# Ticket: Send/Receive Messages

**Ticket ID**: MSG-001-TKT002  
**Epic**: [Real-Time Messaging](epic.md)  
**Status**: Todo  
**Priority**: High  
**Story Points**: 8  
**Assignee**: Unassigned

## Description
As a user, I want to send and receive text messages in real-time so that I can communicate instantly with other users.

## Requirements

### Functional Requirements
- Send text messages to rooms/users
- Receive messages in real-time
- Message delivery confirmation
- Message queue for offline users
- Message preview in notifications
- Draft message saving

### Technical Requirements
- Socket event: `send_message` (client → server)
- Socket event: `new_message` (server → client)
- Message stored in MongoDB
- Delivered status tracked in Redis
- Queue offline messages in Redis
- Max message length: 4096 characters

### Message Structure
```javascript
{
  id: ObjectId,
  roomId: ObjectId,
  senderId: ObjectId,
  content: String,
  type: 'text',
  status: 'sending' | 'sent' | 'delivered' | 'read',
  createdAt: Date,
  tempId: String // for optimistic updates
}
```

## Acceptance Criteria
- [ ] Messages sent and received in under 100ms
- [ ] Optimistic UI updates (message shows immediately)
- [ ] Delivery confirmation shown
- [ ] Offline messages delivered on reconnect
- [ ] Message status updates in real-time
- [ ] Support 100+ messages per second

## Related Tickets
- [Ticket: WebSocket Setup](ticket-websocket-setup.md) - Connection required
- [Ticket: Read Receipts](ticket-read-receipts.md) - Message status
- [Ticket: Message History](ticket-message-history.md) - History loading

## Sub-tasks
- [ ] Implement message model
- [ ] Create send message handler
- [ ] Create message broadcast logic
- [ ] Add delivery tracking
- [ ] Implement offline message queue
- [ ] Build frontend message component
- [ ] Write unit tests
