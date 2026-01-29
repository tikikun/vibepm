# Ticket: Email Verification

**Ticket ID**: AUTH-001-TKT007  
**Epic**: [User Authentication](epic.md)  
**Status**: Todo  
**Priority**: High  
**Story Points**: 3  
**Assignee**: Unassigned

## Description
As a registered user, I want to verify my email address so that I can fully activate my account and receive important notifications.

## Requirements

### Functional Requirements
- Verification email sent on registration
- Unique verification link with token (expires 24 hours)
- Resend verification email option (max 3 per day)
- Mark user as verified when link clicked
- Prevent login until email verified (optional config)
- Verification status in user profile

### Technical Requirements
- GET endpoint: `/api/auth/verify-email/:token`
- POST endpoint: `/api/auth/resend-verification`
- Generate secure verification token (crypto random)
- Store token hash with expiry in database
- Send verification email via email service
- Update user.verifiedAt on successful verification
- Rate limiting on resend (3 per day per user)

### UI Requirements
- Verification pending page after registration
- "Resend verification email" link
- Countdown for resend availability
- Success page after verification
- Verification badge in profile
- Alert for unverified email

## Acceptance Criteria
- [ ] Verification email sent on registration
- [ ] Verification link works within 24 hours
- [ ] User marked as verified after clicking link
- [ ] Used tokens marked as invalid
- [ ] Can resend verification (max 3/day)
- [ ] Proper error messages for invalid/expired tokens

## Email Template
```
Subject: Verify your Chat App account

Hi {username},

Welcome to Chat App! Please verify your email address to activate your account.

Verify Email: {verification_link}

This link expires in 24 hours.

If you didn't create an account, please ignore this email.

Best regards,
Chat App Team
```

## Related Tickets
- [Ticket: User Registration](ticket-user-registration.md) - Trigger verification
- [Ticket: Email Notifications](../epic-notifications/ticket-email-notifications.md) - Email service

## Sub-tasks
- [ ] Implement verification token generation
- [ ] Create verification API endpoint
- [ ] Implement resend verification endpoint
- [ ] Add email template
- [ ] Build frontend verification pages
- [ ] Write unit tests
