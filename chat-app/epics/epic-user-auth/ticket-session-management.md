# Ticket: Session Management

**Ticket ID**: AUTH-001-TKT006  
**Epic**: [User Authentication](epic.md)  
**Status**: Todo  
**Priority**: High  
**Story Points**: 5  
**Assignee**: Unassigned

## Description
As a user, I want to manage my sessions across devices so that I can control where I'm logged in and maintain security.

## Requirements

### Functional Requirements
- View all active sessions
- See session details (device, location, last activity)
- Revoke specific sessions
- Revoke all other sessions (except current)
- Automatic session expiry on inactivity (30 minutes)
- Current session detection

### Technical Requirements
- GET endpoint: `/api/auth/sessions` - List all sessions
- DELETE endpoint: `/api/auth/sessions/:id` - Revoke specific session
- DELETE endpoint: `/api/auth/sessions` - Revoke all other sessions
- Store session data in Redis with TTL
- Session includes: device info, IP, location, last activity
- Token refresh mechanism with rotation
- Invalidate session on revocation

### UI Requirements
- Sessions list in account settings
- Show current session indicator
- "Revoke" button for each session
- "Revoke All Other Sessions" button
- Session card with device/browser info
- Last activity timestamp
- Confirmation dialogs for revocation

## Acceptance Criteria
- [ ] All active sessions listed
- [ ] Current session clearly marked
- [ ] Can revoke individual sessions
- [ ] Can revoke all other sessions
- [ ] Revoked sessions immediately lose access
- [ ] Inactive sessions auto-expire
- [ ] Token refresh rotates refresh token

## Technical Notes
```javascript
// Session Schema
{
  _id: ObjectId,
  userId: ObjectId,
  refreshToken: String,
  device: {
    type: String, // mobile, desktop, tablet
    browser: String,
    os: String
  },
  ip: String,
  location: {
    country: String,
    city: String
  },
  lastActivity: Date,
  createdAt: Date,
  expiresAt: Date
}
```

## Related Tickets
- [Ticket: User Login](ticket-user-login.md) - Session creation
- [Ticket: User Logout](ticket-user-logout.md) - Session termination

## Sub-tasks
- [ ] Design session schema
- [ ] Implement session storage in Redis
- [ ] Create sessions API endpoints
- [ ] Implement token refresh with rotation
- [ ] Add session revocation logic
- [ ] Build frontend sessions management UI
- [ ] Write unit tests
