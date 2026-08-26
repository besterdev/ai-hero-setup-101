# Rules: Security

โหลดเพิ่มจาก `coding.md` เมื่องานแตะ auth, session, bcrypt, CORS, headers, หรือ audit log

## Authentication

- Passwords เก็บเป็น bcrypt hash เท่านั้น (minimum 10 rounds) — ห้ามเก็บ plaintext
- Passwords ห้ามปรากฏใน: API response, log, error message, seed file (ยกเว้น demo hash)
- Email normalise (trim + lowercase) ก่อน lookup และก่อน store ทุกครั้ง
- Session ต้อง regenerate ทุกครั้งที่ login สำเร็จ (ป้องกัน session fixation)

## Session cookie

- ชื่อ cookie: `sid`
- `HttpOnly: true` — ห้าม JavaScript อ่าน
- `SameSite: lax`
- `Secure: true` เมื่อ `SESSION_COOKIE_SECURE=true`
- Max age: 8 ชั่วโมง
- `saveUninitialized: false` — ไม่สร้าง cookie จนกว่าจะเขียน session
- Store: `connect-pg-simple` (production) · in-memory (`NODE_ENV=test`)

## Authorization — fail-closed

- Auth middleware ต้อง reject ก่อนที่ route handler จะทำงาน (ไม่มีกรณีที่ผ่านไปได้โดยไม่ผ่าน middleware)
- Role middleware ต้อง reject ก่อน route handler เช่นกัน
- "Own only" check อยู่ใน service method — fetch resource → assert `resource.ownerId === callerId` → throw `ForbiddenError` ถ้าไม่ตรง
- Unauthenticated → 401 (ไม่ใช่ redirect ใน API layer)
- Wrong role → 403

## CORS

- Allowed origin: exact value ของ `FRONTEND_URL` env var เท่านั้น
- ห้ามใช้ wildcard `*` เมื่อ credentials (cookie) ถูกส่งมาด้วย
- Preflight `OPTIONS` ต้องได้รับการ handle ถูกต้อง

## Security headers (ทุก response)

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Strict-Transport-Security` เมื่อ HTTPS
- `Content-Security-Policy` (restrictive default-src)

## Audit log

- `BookingAuditLog` และ `EmailNotificationLog` เป็น append-only — ห้ามมี UPDATE/DELETE ใน application code
- ความ immutability บังคับด้วย PL/pgSQL trigger ที่ DB layer (ticket 11)
- Address Lock: snapshot `pickupLocation` → `BookingAuditLog.pickupAddress` ณ เวลา pickup เท่านั้น
- Address Lock: snapshot `dropoffLocation` → `BookingAuditLog.dropoffAddress` ณ เวลา complete เท่านั้น

## Rate limiting

- `POST /auth/login` ต้องมี rate limiter
- Exceeded → HTTP 429
