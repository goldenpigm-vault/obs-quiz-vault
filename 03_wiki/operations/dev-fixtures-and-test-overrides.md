---
type: operation
tags: [cloudflare-workers, drive-import, websocket, http-api]
summary: Local-only switches for development and tests: DRIVE_FIXTURE sample images, the ROOM_IDLE_MS override, the dev PIN, and what the e2e clients must do to stay online.
verified: 2026-12-14
updated: 2026-12-14
---

# สวิตช์สำหรับพัฒนาและทดสอบ

ที่มา: [`../../index.md`](../../index.md) · เรื่อง production: [`cloudflare-deploy-and-secrets`](cloudflare-deploy-and-secrets.md) · ต้นทางเดิม: [`../../01_raw/legacy/obs-quiz-source-comments-2026-12-14.md`](../../01_raw/legacy/obs-quiz-source-comments-2026-12-14.md)

โค้ด: [`env.ts`](../../../obs-quiz/src/env.ts) · [`index.ts`](../../../obs-quiz/src/index.ts) · [`e2e.mjs`](../../../obs-quiz/test/e2e.mjs)

- **`DRIVE_FIXTURE=1`** (เฉพาะ `.dev.vars`) ใช้รายการรูปตัวอย่าง 12 รูปแทนการอ่าน Google Drive จริง เซิร์ฟเวอร์ตอบ SVG ที่เขียนรหัสรูปไว้ที่ `/fx/<ชื่อ>.svg` ไม่แตะ Google ห้ามตั้งบน production รหัสรูปรูปแบบ `fx<ตัวเลข>_testimg` (เช่น `fx00_testimg`) ใน `imgcache.ts` และ `net.ts` คือรูปตัวอย่างของโหมดนี้ และ `/fx/<อะไรก็ได้>.svg` ตอบ 200 เสมอ จึงใช้จำลองรูปเสียไม่ได้ ต้องชี้ไป URL ที่ไม่ใช่รูป
- **`ROOM_IDLE_MS`** (ทดสอบเท่านั้น) เปลี่ยนเวลาที่ห้องไม่มีการใช้งานแล้วถูกลบ ปกติ 24 ชั่วโมง ส่งด้วย `wrangler dev --var ROOM_IDLE_MS:5000`
- **PIN `0000`** ใช้ในเครื่องเท่านั้น ตอน deploy ตั้ง `ADMIN_PIN` และ `SESSION_SECRET` ด้วย `wrangler secret put`
- **ไคลเอนต์ของ `e2e.mjs`** ต้องส่ง `ping` ทุก 1.5 วินาทีเหมือนหน้าเว็บจริง เซิร์ฟเวอร์ใช้ ping ตัดสินว่ายังออนไลน์ ไม่ส่งก็ถูกมองว่าหลุดและเทสต์ล้มแบบอธิบายยาก
- **การทดสอบ PIN lockout** ใช้หัว `CF-Connecting-IP` ปลอมเพื่อไม่ให้ล็อก IP ที่เทสต์อื่นใช้อยู่
- ขั้นตอนเต็มของการรันอยู่ใน [`../../../.claude/project/e2e-test.md`](../../../.claude/project/e2e-test.md)
