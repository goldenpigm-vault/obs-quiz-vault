---
type: operation
tags: [cloudflare-workers, admin-auth, login-guard, drive-import, worker-api]
summary: How production deploys (a push to main builds the Worker), where ADMIN_PIN and SESSION_SECRET must be set so the app sees them, and what was confirmed on production.
verified: 2026-12-14
updated: 2026-12-14
---

# deploy ขึ้น Cloudflare และการตั้ง secret

ที่มา: [`../../index.md`](../../index.md) · เกี่ยวข้อง: [`admin-session-and-login-guard`](../architecture/admin-session-and-login-guard.md) · [`dev-fixtures-and-test-overrides`](dev-fixtures-and-test-overrides.md) · [`drive-image-pipeline`](../architecture/drive-image-pipeline.md)

โค้ด: [`wrangler.jsonc`](../../../obs-quiz/wrangler.jsonc) · [`env.ts`](../../../obs-quiz/src/env.ts) · [`drive.ts`](../../../obs-quiz/src/drive.ts)

## วิธีที่ production ขึ้น

- Worker ชื่อ `obs-quiz` เชื่อมกับ repo GitHub ของแอปผ่านส่วน Builds ของ Cloudflare push ขึ้น `main` แล้ว Cloudflare build และ deploy เอง (เห็นใน Deployments ว่า build ล่าสุดมาจาก `main`) ไม่ต้องรัน `wrangler deploy` เอง หน้าเว็บถูก build จาก `web/` ไป `dist/` โดย `"build"` ใน `wrangler.jsonc` (`npm run build` = `vite build`) ซึ่ง `wrangler deploy` เรียกก่อนเสมอ ส่วน Builds ของ Cloudflare ต้องติดตั้ง devDependencies (ค่าเริ่มต้นของ `npm ci`) เพื่อให้ Vite รัน
- URL แรกคือ `obs-quiz.<ชื่อบัญชี>.workers.dev` ป้าย "workers.dev Disabled" ในแดชบอร์ดอาจค้างเก่า ยิง `/api/session` จริงแล้วตอบ 200
- binding ที่ต้องมีคือ `ROOMS` (`GameRoom`), `GUARD` (`LoginGuard`), `ASSETS` migrations สองรุ่นเป็น `new_sqlite_classes` ทั้งคู่ ทดสอบ build ก่อนได้ด้วย `npx wrangler deploy --dry-run`

## secret ต้องอยู่ที่ไหน (กับดักที่เจอจริง)

- `ADMIN_PIN` และ `SESSION_SECRET` ต้องตั้งที่ **Settings → Variables and Secrets ของ Worker** ชนิด **Secret** ไม่ใช่ **Build variables and secrets** ของส่วน Builds ซึ่งมีผลตอน build เท่านั้น แอปที่รันอยู่มองไม่เห็น
- อาการเมื่อตั้งผิดที่หรือขาดตัวใดตัวหนึ่ง: หน้า `/admin` ตอบ "PIN ไม่ถูกต้อง" ทุกครั้งแม้ใส่ถูก (ไม่มี PIN ให้เทียบ) ไม่มี error อื่น
- `ADMIN_PIN` ที่ตั้งเป็นชนิด Text ใช้งานได้ แต่คนที่เปิดแดชบอร์ดอ่านค่าได้ ควรเปลี่ยนเป็น Secret
- **ห้ามตั้ง `DRIVE_FIXTURE` บน production** ถ้าตั้ง แอปจะใช้รูปตัวอย่างแทน Drive จริง ตรวจได้ว่า `/fx/x.svg` ต้องตอบ 404
- `0000` ใช้เฉพาะ `.dev.vars` ในเครื่อง ไม่ใช้บน production

## ตรวจโดยไม่เปิดค่า

อ่านรายการ binding ของ Worker ผ่าน API (ชื่อกับชนิดเท่านั้น): `GET /accounts/<id>/workers/scripts/obs-quiz/settings` ต้องเห็น `ADMIN_PIN` และ `SESSION_SECRET` เป็น `secret_text` และต้องไม่มี `DRIVE_FIXTURE` secret ที่ตั้งผ่านแดชบอร์ดหรือ API จะสร้าง deployment ใหม่เอง

อย่ากดลองใส่ PIN ผิดเพื่อเช็กว่าตั้งแล้วหรือยัง ผิดครบ 5 ครั้งใน 15 นาทีแล้ว IP นั้นถูกล็อก 15 นาที (ดูโน้ต login guard)

## ที่ยืนยันบน production แล้ว (2026-12-14)

- ล็อกอิน PIN ได้ สร้างห้องได้
- Google ยอมให้เซิร์ฟเวอร์ Cloudflare อ่านโฟลเดอร์แบบ `embeddedfolderview`: โฟลเดอร์จริง 61 รูป 7 หมวด ตรวจผ่านในหน้าเดียวกัน
- หน้า Preview เตรียมรูปครบ 61/61 ภายในราว 10 วินาที ไม่มี 429 ไม่มี error ใน console
- ลำดับรูปสุ่มจริงทุกครั้งที่เริ่มเกม (วัดจาก `startGame` 20,000 รอบ รูปแรกกระจายสม่ำเสมอ)

## ยังไม่ได้ยืนยัน

- ซ้อมกับมือถือจริงหลายเครื่องบนเครือข่ายหน้างาน
- ปริมาณโควตาแผนฟรีขณะมีห้องเปิดอยู่ (presence alarm ทุก 4 วินาที) ต้องดูแท็บ Metrics หลังซ้อม
- ตัวเลข "50 subrequests" ของแผนฟรีที่เคยอยู่ใน comment เดิม ยังไม่ได้เทียบกับเอกสาร Cloudflare ปัจจุบัน
