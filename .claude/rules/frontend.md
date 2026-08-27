# Rules: Frontend

โหลดเพิ่มจาก `coding.md` เมื่องานแตะ React component, hook, i18n, calendar, หรือ responsive UI

## Prototype UI — ถ้ามีโฟลเดอร์ `prototype/`

- `prototype/` คือ **แหล่งความจริงของ UI design** (หน้าจอ, layout, visual language, interaction)
- ทำให้ UI ของโปรดักต์ตรงกับ prototype — ห้ามคิดหน้าตาใหม่เอง
- Implement ใหม่บน stack ของโปรดักต์ — ห้าม copy โค้ดจาก prototype เข้าแอป

## Component conventions

- ใช้ TypeScript สำหรับทุก component — ไม่มี `.jsx`
- Props interfaces ต้องมี explicit type; ห้ามใช้ `any` สำหรับ props
- Import Zod schemas และ types จาก `@company/shared` — ไม่เขียน type ซ้ำในฝั่ง frontend
- ใช้ `react-hook-form` + `@company/shared` Zod schema สำหรับ form validation

## i18n — บังคับทุก string ที่แสดงต่อ user

- ห้ามมี hardcoded string ภาษาอังกฤษใน JSX — ใช้ `useTranslation()` เสมอ
- Key ต้องมีอยู่ทั้งใน `en.json` และ `th.json`
- Thai string ที่ยังไม่แปล ให้ใช้ English value เป็น fallback (ห้ามปล่อย key ว่าง)

## Calendar rendering

- Time grid: CSS Grid, แกน Y = เวลา 08:00–18:00 (10 rows)
- Booking block: `grid-row: span (endHour - startHour)` — ห้ามใช้ absolute positioning
- Breakpoints ผ่าน `useBreakpoint` hook (`window.matchMedia`):
  - `xs` < 480 px → single-day
  - `sm` 480–767 px → 3-day
  - `md` 768–1023 px → compact rail
  - `lg` ≥ 1024 px → full week
- Navigation step size คำนวณจาก breakpoint token — ไม่ hard-code จำนวนวัน
- "Now" line update ด้วย `setInterval` ทุก 1 นาที; ต้อง `clearInterval` เมื่อ unmount

## State persistence

- Language preference → `localStorage` key `lang`
- Weekend toggle → `localStorage` key `weekend`
- ไม่มี state อื่นที่ persist ใน localStorage (ข้อมูล booking อยู่ใน server เท่านั้น)

## Focus View

- Booking count badge: โหลดครั้งเดียวตอน mount — ไม่มี polling หรือ WebSocket ใน v1
- Refresh count เมื่อ: tab switch หรือ page focus event

## Accessibility

- Action buttons ต้องมี `aria-label` ที่ชัดเจน
- Form fields ต้องมี `<label>` ที่ associate กัน
- Modal ต้องปิดได้ด้วย Escape key
- Copy-to-clipboard control ต้องแสดง feedback visual หลัง copy สำเร็จ
