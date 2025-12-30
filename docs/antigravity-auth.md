# Antigravity Authentication

This document describes the Antigravity OAuth login flow, how credentials are
stored on disk, and how access tokens are refreshed.

## Login Flow
1. The CLI launches a local OAuth callback server and opens a browser to Google
   OAuth consent.
2. After consent, the callback exchanges the authorization code for an access
   token and refresh token.
3. The login flow optionally fetches the user email and GCP project ID.
4. An auth record is returned with metadata and is persisted as a JSON file.

## Storage Location
- Files are saved under `auth-dir` from your config (e.g. `~/.cli-proxy-api`).
- The filename is `antigravity-<email>.json` when email is available, otherwise
  `antigravity.json`.

## File Format
The auth file is a JSON object containing metadata fields. Example:
```json
{
  "type": "antigravity",
  "access_token": "<token>",
  "refresh_token": "<token>",
  "expires_in": 3600,
  "timestamp": 1710000000000,
  "expired": "2025-01-01T00:00:00Z",
  "email": "user@example.com",
  "project_id": "my-project"
}
```

Field meanings:
- `expires_in`: token lifetime in seconds as returned by OAuth.
- `timestamp`: Unix milliseconds when the token was saved.
- `expired`: RFC3339 expiry time calculated from `timestamp + expires_in`.

## Refresh Behavior
Antigravity uses the stored `refresh_token` to refresh the access token:
- On every request, the executor checks whether the access token is near expiry
  and refreshes when needed.
- The service also runs a background auto-refresh loop (default 15 minutes)
  that refreshes credentials before expiry. The Antigravity refresh lead time
  is 5 minutes.

If the service is not running, tokens will not refresh until the next request
or the server restarts and the auto-refresh loop runs.

## Security Notes
- Treat auth files as secrets; do not commit them to source control.
- If a token is exposed, revoke it in Google and delete the local auth file.
