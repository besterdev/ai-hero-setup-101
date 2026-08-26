# Rules: Coding

กฎเหล่านี้ใช้กับทุกงาน implement ในโปรเจกต์นี้

## TypeScript

- `strict: true` เสมอ; ห้ามใช้ `any` — ใช้ `unknown` + type guards แทน
- ทุก exported/public function ต้องมี explicit return type
- ห้ามใช้ `@ts-ignore`; ใช้ `@ts-expect-error` พร้อมอธิบายเหตุผลกำกับ
- `z.infer<typeof schema>` เป็น source of truth สำหรับ DTO types — ไม่เขียน interface ซ้ำ

## Module structure (backend)

- แต่ละ feature module มี `router.ts` · `service.ts` · `repository.ts`
- `router.ts` — parse request, validate (Zod), เรียก service, return response; ไม่มี business logic
- `service.ts` — business logic, ownership check, state machine guard, เรียก repository
- `repository.ts` — Prisma queries เท่านั้น; ไม่มี business logic
- Shared infrastructure อยู่ใน `api/src/lib/` (AppError, middleware, logger)

## Error handling

- โยน `AppError` subclass ที่ถูกต้องเสมอ: `NotFoundError` · `ForbiddenError` · `ValidationError` · `ConflictError` · `UnauthorizedError`
- `ValidationError` ต้องมี `errors: [{field, message}]`
- ห้าม expose stack trace หรือ query detail ใน response body
- Unhandled error → log full details server-side + return unique CSPRNG error ID

## Code style

- Comment เฉพาะ "why" ที่ไม่ชัดเจน — ห้าม comment อธิบายว่า code ทำอะไร
- ห้าม hardcode secrets — อ่านจาก environment variables เท่านั้น
- ห้าม add feature, refactor, หรือ abstraction เกินกว่าที่ ticket กำหนด
- ไม่ต้องเขียน error handling สำหรับ scenario ที่เป็นไปไม่ได้

## Imports

- Import จาก `@company/shared` สำหรับ Zod schemas และ TypeScript types ที่ใช้ร่วมกัน
- ห้าม import types จาก `web/` ใน `api/` หรือกลับกัน — ใช้ `packages/shared` เสมอ

## Logging

- ใช้ structured JSON logger (`api/src/lib/logger.ts`)
- Log events ตาม NFR §4.2 — ดู `docs/SPEC.md` section Logging
- ห้าม log: passwords, session IDs, signing keys, full request body ที่มี PII

## Commit Message Convention

Prefix every commit subject with a [Gitmoji](https://gitmoji.dev/) that matches the change's intent, followed by a short imperative summary: `<emoji> <summary>`. Use the literal emoji character (not the `:shortcode:`), lower-case the summary, and don't end it with a period.

```
✨ add: product filter to listing page
🐛 fix: cart total not updating on quantity change
♻️ refactor: checkout form into smaller components
📝 update: README with setup steps
💄 restyle: product card hover state
✅ add tests: for cart store actions
⚡️ reduce: bundle size on product detail page
🔧 update: eslint config
```

| Emoji | Use for |
|---|---|
| ✨ | A new feature |
| 🐛 | A bug fix |
| 📝 | Documentation |
| 💄 | UI and style changes |
| ♻️ | Refactoring without behavior change |
| ⚡️ | Performance improvements |
| ✅ | Adding or updating tests |
| 🔧 | Configuration files |
| 💚 | Fixing CI |
| 🔒️ | Fixing security issues |
| ⬆️ | Upgrading dependencies |
| ⬇️ | Downgrading dependencies |
| 📦️ | Build system or package changes |
| 🔥 | Removing code or files |
| 🚧 | Work in progress, not ready for review |
| 💥 | Breaking changes |
| ♿️ | Accessibility improvements |
| 🌐 | Internationalization and localization |

This is not the full list — see [gitmoji.dev](https://gitmoji.dev/) for the complete set. If a commit spans multiple intentions, pick the emoji for its primary intent rather than stacking several.
