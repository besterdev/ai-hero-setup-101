# Rules: Deploy

โหลดเพิ่มจาก `coding.md` เมื่องานแตะ Docker Compose, nginx, migration container, หรือ environment variables

## Docker Compose service order

```
db → migration → api → web
```

- `migration` service: รัน `prisma migrate deploy` แล้ว `prisma db seed`; exit หลังจบ; `depends_on: db`
- `api` service: `depends_on: { migration: { condition: service_completed_successfully } }`
- `web` service: nginx; `depends_on: api`

## nginx config

- `/api/*` → proxy ไปยัง `api` service (port 3001)
- ทุก path อื่น → `try_files $uri /index.html` (SPA fallback)
- ห้าม expose `api` port โดยตรงสู่ภายนอก — ผ่าน nginx เท่านั้น
- `db` port ไม่ expose ออก host เลย

## Environment variables

| Variable | Required | หมายเหตุ |
|---|---|---|
| `DATABASE_URL` | ✓ | Postgres connection string |
| `SESSION_SECRET` | ✓ | Session signing secret (ยาว, random) |
| `FRONTEND_URL` | ✓ | Allowed CORS origin |
| `SESSION_COOKIE_SECURE` | production | `"true"` เมื่อ HTTPS |
| `PORT` | optional | Default 3001 |
| `LOG_LEVEL` | optional | Default `info` |
| `NODE_ENV` | ✓ | `test` → in-memory session store |

- ทุกค่าอ่านจาก environment — ห้าม hardcode ใน source code
- `.env.example` ต้องมี key ครบทุกตัว (ไม่มีค่าจริง)
- ห้าม commit `.env` หรือไฟล์ที่มี secret จริง

## Session table

- `connect-pg-simple` สร้าง `sessions` table อัตโนมัติด้วย `createTableIfMissing: true` ตอน `api` boot ครั้งแรก
- ไม่จัดการ `sessions` table ใน Prisma migration
