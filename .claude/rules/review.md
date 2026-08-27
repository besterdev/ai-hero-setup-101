# Rules: Review

ใช้เป็น checklist เมื่อ review code changes ก่อน merge

## Correctness

- [ ] State machine transitions ถูกต้องตาม spec (ดู `docs/SPEC.md` §5.1)
- [ ] Ownership check อยู่ใน service method (`booking.driverId === callerId` ฯลฯ)
- [ ] ทุก endpoint มี precondition guard (status check ก่อน transition)
- [ ] Driver availability check: `existing.start < endHour AND existing.end > startHour`
- [ ] Address Lock เกิดขึ้นที่ pickup และ complete เท่านั้น — ไม่ใช่ที่อื่น
- [ ] DayOff cascade: commit DayOff ก่อน, process booking ทีละตัว, skip PICKUP_DONE

## Security

- [ ] ไม่มี password หรือ secret ใน response, log, หรือ error message
- [ ] ทุก endpoint ที่ต้องการ auth มี auth middleware ครอบ
- [ ] ทุก endpoint ที่ต้องการ role มี role middleware ครอบ
- [ ] ไม่มี hardcoded secret ใน code ที่ commit
- [ ] `BookingAuditLog` และ `EmailNotificationLog` มีแต่ INSERT — ไม่มี UPDATE/DELETE

## Code quality

- [ ] `npm run lint` ผ่าน zero warnings
- [ ] `npm run type-check` ผ่าน zero errors
- [ ] ไม่มี `any` type ที่ไม่ได้รับอนุญาต
- [ ] ไม่มี hardcoded string ใน JSX (ต้องผ่าน i18n)
- [ ] ทุก `en.json` key มีคู่ใน `th.json`

## Tests

- [ ] Unit test pass 100%
- [ ] Integration test pass 100%
- [ ] Coverage ≥ 80% (critical logic ≥ 90%)
- [ ] Test ตรวจ behaviour ไม่ใช่ implementation detail
- [ ] ไม่มี real I/O ใน unit tests

## Domain vocabulary

- [ ] ใช้คำจาก `CONTEXT.md` เท่านั้น — ไม่มี Reservation, Trip request, Leave day ฯลฯ

## Spec compliance

- [ ] ทุก acceptance criterion ใน ticket file ถูก tick แล้ว
- [ ] ไม่มี feature เกินกว่าที่ ticket กำหนด (no gold plating)
- [ ] ถ้ามีโฟลเดอร์ `prototype/` — UI ที่ implement ตรงกับ prototype (หน้าจอ, layout, visual language, interaction) ไม่คิดหน้าตาใหม่เอง
