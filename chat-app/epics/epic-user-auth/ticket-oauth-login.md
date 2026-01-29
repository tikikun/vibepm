# Ticket: OAuth Social Login

**Ticket ID**: AUTH-001-TKT005  
**Epic**: [User Authentication](epic.md)  
**Status**: Todo  
**Priority**: Medium  
**Story Points**: 5  
**Assignee**: Unassigned

## Description
As a user, I want to sign in using my Google or GitHub account so that I can access the chat app without creating a new password.

## Requirements

### Functional Requirements
- OAuth 2.0 login with Google
- OAuth 2.0 login with GitHub
- Auto-create account if not exists (social signup)
- Link existing account to social provider
- Revoke social account connection

### Technical Requirements
- GET endpoint: `/api/auth/google` - Google OAuth flow
- GET endpoint: `/api/auth/github` - GitHub OAuth flow
- Callback endpoints for each provider
- Store provider ID and access token
- JWT token generation after successful OAuth
- Revoke token endpoint for unlinking

### UI Requirements
- "Continue with Google" button on login page
- "Continue with GitHub" button on login page
- OAuth consent screen (handled by provider)
- Account linking confirmation dialog
- Connected accounts section in settings

## Acceptance Criteria
- [ ] Google OAuth login works correctly
- [ ] GitHub OAuth login works correctly
- [ ] New users auto-registered via OAuth
- [ ] Existing users can link accounts
- [ ] Unlink removes provider connection
- [ ] User profile synced from provider data

## Technical Notes
```javascript
// OAuth Flow
1. User clicks "Continue with Google"
2. Redirect to Google OAuth consent
3. Google redirects to /auth/google/callback?code=xxx
4. Exchange code for access token
5. Get user profile from Google
6. Find or create user in database
7. Generate JWT tokens
8. Redirect to app with tokens
```

## Related Tickets
- [Ticket: User Registration](ticket-user-registration.md) - Base registration
- [Ticket: User Profile](../epic-user-profile/ticket-profile-settings.md) - Account linking UI

## Sub-tasks
- [ ] Set up Google OAuth credentials
- [ ] Set up GitHub OAuth credentials
- [ ] Implement Google OAuth flow
- [ ] Implement GitHub OAuth flow
- [ ] Add account linking logic
- [ ] Build frontend OAuth buttons
- [ ] Write unit tests
