# 05 — Tres sistemas de autenticación

> **Estado:** en redacción.

yaReserva sirve a tres audiencias con requisitos de seguridad radicalmente distintos: huéspedes (`ota_users`), hoteleros (`user_sessions`, canónico), y operadores internos. Cada uno tiene su propio sistema de autenticación.

## Contenido planeado

- Por qué tres sistemas y no uno
- OTA: huéspedes, fricción mínima, sin 2FA obligatorio
- Socios: hoteleros, 2FA TOTP con secreto gestionado por AWS Secrets Manager
- Admin: operadores internos, 2FA siempre obligatorio, lockout a 3 intentos
- Flujo de registro diferido (`socios_pending_registrations`) y por qué el tenant se crea al final del onboarding, no al principio
