# Ticket: User Logout

**Ticket ID**: AUTH-001-TKT003  
**Epic**: [User Authentication](epic.md)  
**Status**: Todo  
**Priority**: Medium  
**Story Points**: 2  
**Assignee**: Unassigned

## Description
As a logged-in user, I want to log out of my account so that my session is terminated securely.

## Requirements

### Functional Requirements
- User can logout from current device
- User can logout from all devices (global logout)
- Refresh token invalidated server-side
- User status updated to offline
- WebSocket connection disconnected

### Technical Requirements
- POST endpoint: `/api/auth/logout`
- POST endpoint: `/api/auth/logout-all` (global logout)
- Invalidate refresh token in database/Redis
- Clear refresh token cookie
- Update user status to offline
- Disconnect WebSocket connection
- Add to audit log

### UI Requirements
- Logout button in user menu
- Confirmation dialog for logout
- Confirmation dialog for logout from all devices
- Redirect to login page after logout
- Clear local storage (except saved preferences)

## Acceptance Criteria
- [ ] User logged out successfully from current device
- [ ] Refresh token invalidated server-side
- [ ] User status shows offline
- [ ] WebSocket disconnected
- [ ] Cannot use access token after logout
- [ ] Global logout terminates all sessions

## Related Tickets
- [Ticket: User Login](ticket-user-login.md) - Related login flow
- [Ticket: Session Management](ticket-session-management.md) - Related session handling

## Sub-tasks
- [ ] Implement logout API endpoint
- [ ] Implement global logout endpoint
- [ ] Add token invalidation logic
- [ ] Update user status handling
- [ ] Add WebSocket disconnect handling
- [ ] Build frontend logout functionality
- [ ] Write unit tests
