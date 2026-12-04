# Onboarding & Authentication

The account belongs to the human. Always sign up or sign in with the human's own email address and let them share the OTP. Do not create inboxes or register with throwaway addresses.

## Register vs Login

- `fdx register --email <email>` — for first-time users (creates a new account)
- `fdx login --email <email>` — for returning users (sends OTP to existing account)

Both send an 8-digit OTP to the email address. Complete with `fdx verify --code <OTP>`.

**If unsure whether the user already has an account**: try `fdx login` first. If it fails, fall back to `fdx register`.

## Credential Storage

Tokens are stored in the OS credential store:
- **macOS**: Keychain
- **Linux**: libsecret
- **Windows**: DPAPI

Fallback: `~/.fdx/auth.json`. Token refresh is automatic — if an access token expires but a refresh token is available, the next `fdx` call refreshes silently. If the refresh token itself expires (`SESSION_EXPIRED` or `AUTH_REFRESH_FAILED`), the user must `fdx login` again.

## Logging Out

```bash
fdx logout
```

Removes stored tokens from the credential store and clears `~/.fdx/auth.json`.
