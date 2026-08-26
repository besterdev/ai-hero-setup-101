# Rules: Schema

โหลดเพิ่มจาก `coding.md` เมื่องานแตะ `schema.prisma`, migration, หรือ seed data

## Prisma schema

- Single `schema.prisma` — ไม่ใช้ multi-file schema (experimental)
- Field naming: camelCase ใน Prisma; Postgres จะได้ snake_case อัตโนมัติ
- ทุก model ต้องมี `id` (CUID), `createdAt` timestamp
- Optional fields ต้องระบุ `?` อย่างชัดเจน — ไม่ปล่อย ambiguous

## Migration rules

- ทุก schema change ต้องมี migration file ที่ generate ด้วย `prisma migrate dev`
- ห้าม edit migration file หลัง commit แล้ว — สร้าง migration ใหม่แทน
- Raw SQL (เช่น trigger, index พิเศษ) เขียนใน migration file ด้วย `$executeRawUnsafe`
- Immutability trigger สำหรับ `BookingAuditLog` และ `EmailNotificationLog` อยู่ใน migration ของ ticket 11 — ห้ามแก้โดยไม่ตั้งใจ
- Migration ต้อง idempotent สำหรับ raw SQL: ใช้ `CREATE OR REPLACE` หรือ `IF NOT EXISTS`

## Uniqueness constraints

- `User.email` — unique index (DB level) + application normalise (trim + lowercase)
- `DayOff(driverId, date)` — composite unique index (DB level) + application conflict check
- `SystemConfig` — singleton; อ่านด้วย upsert เสมอ (ไม่มีการ query แบบ find + create แยกกัน)

## Seed data (`prisma/seed.ts`)

- Seed ต้อง idempotent: ใช้ `upsert` ไม่ใช้ `create` — run ซ้ำได้ไม่ duplicate
- Demo password: `Password1!` (bcrypt hash); บันทึกไว้ใน comment ของ seed file
- Demo emails: `{name}@company.example`
- ห้ามใช้ production data ใน seed

## BookingStatus enum

```
PENDING | APPROVED | PICKUP_DONE | COMPLETED
REJECTED | CANCELLED_BY_EMPLOYEE | CANCELLED_BY_DRIVER | CANCELLED_BY_SYSTEM
```

Terminal statuses (ห้าม transition ออก): `COMPLETED`, `REJECTED`, `CANCELLED_BY_EMPLOYEE`, `CANCELLED_BY_DRIVER`, `CANCELLED_BY_SYSTEM`
