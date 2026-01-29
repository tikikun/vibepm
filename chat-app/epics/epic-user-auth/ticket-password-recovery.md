# Ticket: Password Recovery

**Ticket ID**: AUTH-001-TKT004  
**Epic**: [User Authentication](epic.md)  
**Status**: Todo  
**Priority**: High  
**Story Points**: 3  
**Assignee**: Unassigned

## Description
As a registered user who forgot my password, I want to recover my account by resetting my password so that I can regain access.

## Requirements

### Functional Requirements
- User can request password reset with email
- Password reset token sent via email (expires in 1 hour)
- User can set new password using reset token
- Password reset invalidates all existing sessions
- Email sent confirming password change

### Technical Requirements
- POST endpoint: `/api/auth/forgot-password`
- POST endpoint: `/api/auth/reset-password`
- Generate secure reset token (crypto random)
- Store reset token hash in database with expiry
- Send reset email via email service
- Invalidate all refresh tokens on reset
- Rate limiting: 3 requests per hour per email

### UI Requirements
- "Forgot Password" link on login page
- Email input for reset request
- Reset token input and new password form
- Password strength indicator
- Success/error notifications
- Auto-redirect to login after successful reset

## Acceptance Criteria
- [ ] Reset email sent within 60 seconds
- [ ] Reset link valid for 1 hour only
- [ ] Used tokens marked as invalid
- [ ] All sessions invalidated after reset
- [ ] Confirmation email sent after reset
- [ ] Token cannot be reused

## Related Tickets
- [Ticket: User Login](ticket-user-login.md) - After password reset
- [Ticket: Email Notifications](../epic-notifications/ticket-email-notifications.md) - Email sending

## Sub-tasks
- [ ] Implement forgot password endpoint
- [ ] Implement reset password endpoint
- [ ] Add reset token generation and validation
- [ ] Implement session invalidation
- [ ] Build frontend forgot password flow
- [ ] Write unit tests
