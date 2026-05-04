# Security and PII — threat model (MapMySutta)

This document describes what we treat as sensitive, how clients authenticate, and what attackers typically target.

## Sensitive data

| Data | Notes |
|------|--------|
| **Device ID** (`device_id`, header `X-Device-Id`) | Opaque client-generated identifier. **Acts like a bearer secret**: anyone who can send this value can perform API actions as that device. Protect storage (same device, no logging in cleartext). |
| **Access token** (`access_token`, header `Authorization: Bearer …`) | Short-lived (configurable) signed token bound to `device_id`. Prefer sending this over exposing the raw device id in new integrations; still protect like a session credential. |
| **Username** | Pseudonymous handle; can still be personal if users choose identifying names. |
| **Latitude / longitude** | Precise coordinates are **location PII**. Query params and stored spots carry this risk. |
| **Spot name, notes** | Free text: abuse, harassment, oversized payloads; validate length server-side. |
| **Engagement `metadata`** | JSON blob; must be size-bounded and typed to avoid abuse and unbounded storage. |

## Encryption and transport

- **In transit:** All production traffic should use **HTTPS** (TLS). JSON request bodies are not “encrypted” by the application; confidentiality and integrity come from TLS.
- **At rest:** Use platform/database encryption (e.g. encrypted volumes, managed DB encryption) and least-privilege credentials.

## Client authentication flow

1. Client calls `POST /api/v1/device/identify` with `device_id` and `username` (identify path does not require `X-Device-Id`).
2. Server returns profile fields plus **`access_token`** (signed, expires after `DEVICE_ACCESS_TOKEN_MAX_AGE` seconds, default 30 days).
3. For other `/api/v1/*` calls, send **`Authorization: Bearer <access_token>`**. If the token is missing or expired, the server may fall back to **`X-Device-Id`** when it matches a registered device (migration / older clients).
4. **Do not** log `Authorization` or `X-Device-Id` values in application or access logs.

## Abuse scenarios to monitor

- **Stolen device id or token** → full account takeover for that pseudonymous device; mitigate with TLS, short token TTL, rotation on identify, and XSS hardening.
- **Oversized JSON / huge notes** → DoS; mitigate with `DATA_UPLOAD_*` limits and field max lengths.
- **Invalid lat/lng / radius** → errors or expensive queries; validate ranges and cap radius.
- **Engagement spam** → rate limits and captcha on write paths; whitelist `type` and cap `metadata` size.

## Operational checklist

- [ ] Production `DJANGO_CORS_ALLOWED_ORIGINS` set explicitly; set `DJANGO_ALLOW_TRAEFIK_ME=false` to disable the `*.traefik.me` CORS regex when not using preview tunnels.
- [ ] OpenAPI / schema UI restricted in production (`SPECTACULAR` `SERVE_PERMISSIONS`).
- [ ] HSTS increased after verifying HTTPS (`DJANGO_SECURE_HSTS_SECONDS`).
- [ ] Database and backups encrypted; access limited to ops roles.
