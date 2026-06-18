# Auth Service Contract Notes

## Purpose

Auth service owns authentication, credential validation, token issuing, token refresh, and role claims.

## Main APIs

| Method | Path | Purpose |
|---|---|---|
| POST | `/auth/register` | Register customer credentials |
| POST | `/auth/login` | Authenticate and issue tokens |
| POST | `/auth/refresh` | Refresh access token |
| POST | `/auth/logout` | Revoke refresh token |
| GET | `/auth/me` | Return current principal |

## Main Events

* auth.user_registered.v1
* auth.user_logged_in.v1

## Notes

* Passwords must be hashed.
* Access token lifetime should be short.
* Refresh tokens must be revocable.
