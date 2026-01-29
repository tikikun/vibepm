# Ticket: User Login

**Ticket ID**: AUTH-001-TKT002  
**Epic**: [User Authentication](epic.md)  
**Status**: Todo  
**Priority**: High  
**Story Points**: 3  
**Assignee**: Unassigned

## Description
As a registered user, I want to log into my account so that I can access the chat application.

## Requirements

### Functional Requirements
- User can login with email/username and password
- Successful login returns JWT access and refresh tokens
- Login attempts tracked (failed attempts lock account after 5)
- Account locked for 15 minutes after 5 failed attempts
- "Remember me" option for extended session

### Technical Requirements
- POST endpoint: `/api/auth/login`
- Validate credentials against database
- Generate JWT access token (15-min expiry)
- Generate refresh token (7-day expiry, stored in HTTP-only cookie)
- Track login attempts in Redis
- Update last login timestamp
- Return user profile data

### UI Requirements
- Login form with email/username and password fields
- "Remember me" checkbox
- "Forgot Password" link
- Error messages for invalid credentials
- Loading state during submission
- Redirect to dashboard on success

## Acceptance Criteria
- [ ] Valid credentials return tokens and user data
- [ ] Invalid credentials show error (no specific details)
- [ ] Account locked after 5 failed attempts
- [ ] Tokens stored securely (HTTP-only cookie for refresh)
- [ ] Login recorded in audit log
- [ ] User online status updated

## Technical Notes
```javascript
// Request Body
{
  "identifier": "user@example.com",
  "password": "SecurePass123!",
  "rememberMe": false
}

// Response (200 OK)
{
  "success": true,
  "data": {
    "user": {
      "id": "507f1f77bcf86cd799439011",
      "username": "johndoe",
      "email": "user@example.com",
      "avatar": ".example.com/avatars/default.png"
    },
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 900
  }
}

// Refresh Token Cookie
Set-Cookie: refreshToken=eyJhbGciOiJIUzIhttps://cdn1NiIs...; HttpOnly; Secure; SameSite=Strict; Max-Age=604800
```

## Testing Requirements
- Unit tests for credential validation
- Integration tests for login flow
- Test account lockout mechanism
- Test token generation and validation

## Related Tickets
- [Ticket: User Registration](ticket-user-registration.md) - Prerequisite
- [Ticket: Session Management](ticket-session-management.md) - Related session handling

## Sub-tasks
- [ ] Implement login API endpoint
- [ ] Add credential validation
- [ ] Implement JWT token generation
- [ ] Add login attempt tracking
- [ ] Build frontend login form
- [ ] Write unit tests
- [ ] Write integration tests
