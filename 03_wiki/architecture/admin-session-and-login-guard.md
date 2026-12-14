---
type: architecture
tags: [admin-auth, login-guard, worker-api, durable-objects, http-api]
summary: How Admin sign-in works with one shared PIN, a stateless signed cookie, and a per-IP lockout kept in a separate Durable Object.
verified: 2026-12-14
updated: 2026-12-14
---

# เซสชัน Admin และตัวกันเดา PIN

ที่มา: [`../../index.md`](../../index.md) · ต้นทางเดิม: [`../../01_raw/legacy/obs-quiz-source-comments-2026-12-14.md`](../../01_raw/legacy/obs-quiz-source-comments-2026-12-14.md)

โค้ด: [`auth.ts`](../../../obs-quiz/src/auth.ts) · [`guard.ts`](../../../obs-quiz/src/guard.ts) · [`loginguard.ts`](../../../obs-quiz/src/loginguard.ts) · [`index.ts`](../../../obs-quiz/src/index.ts)

## เซสชัน

- PIN เดียวสำหรับทุกห้องและทุก Admin (`ADMIN_PIN`) เจ้าของตั้งตอน deploy เก็บที่เซิร์ฟเวอร์ ไม่อยู่ในหน้าเว็บ
- เซิร์ฟเวอร์ตรวจแล้วออกคุกกี้ `oq_admin` ค่า `<หมดอายุ ms>.<HMAC-SHA256 hex>` (กุญแจ `SESSION_SECRET`) อายุ 1 ชั่วโมง ตั้ง `HttpOnly; SameSite=Strict` และ `Secure` เมื่อเป็น https
- ไม่มีที่เก็บเซสชันฝั่งเซิร์ฟเวอร์: คุกกี้บอกแค่ "หมดอายุเมื่อไหร่" และมีลายเซ็นยืนยัน
- เทียบ PIN โดยเทียบ HMAC ของทั้งสองฝั่ง ไม่เทียบข้อความตรง ๆ เพื่อไม่ให้รั่วทางเวลา
- คุกกี้หมดอายุ (1 ชั่วโมง) = หน้า Admin ให้ใส่ PIN ใหม่ และ WebSocket ของ Admin ที่ต่อไม่ติดเพราะ PIN หมดอายุจะแจ้งหน้าเว็บแล้วหยุดต่อ

## ตัวกันเดา PIN

- ใส่ผิดครบ 5 ครั้งภายใน 15 นาทีนับจากครั้งที่ผิดครั้งแรก ต่อ 1 ที่อยู่ IP = ล็อกการล็อกอินจาก IP นั้น 15 นาที ล็อกอินสำเร็จล้างตัวนับ ความพยายามที่เก่าเกิน 15 นาทีถือว่าหมดอายุและเริ่มนับใหม่ `LoginGuard` เก็บกวาดรายการหมดอายุด้วย alarm
- ตัวกันเดา "จองสิทธิ์" ก่อนตรวจ PIN (`guard.reserve` → `LoginGuard.reserve(key)`) ในการเรียกเดียวที่ Durable Object ทำทีละคำขอ แล้วค่อยตรวจ PIN: ยิง PIN ผิดพร้อมกันกี่ครั้งก็ลองได้จริงแค่ 5 ครั้ง (e2e ยิง 60 ครั้ง ได้ 401 สี่ครั้ง ที่เหลือ 429) ครั้งที่ 5 ตอบ 429 ทันที และ PIN ถูกหลังล็อกก็ยังได้ 429
- ความพยายามขณะล็อกอยู่ถูกปฏิเสธโดยไม่ต่ออายุล็อก เหตุผลที่ออกแบบใหม่: แบบเดิมแยก "เช็ก" กับ "บันทึกผิด" เป็นสองขั้น คำขอขนานจึงผ่านเช็กพร้อมกันได้เกิน 5 ครั้ง และบันทึกผิดบนรายการที่ล็อกอยู่ไปรีเซ็ตเวลาล็อก (พบตอนไล่ตรวจ 2026-12-14 ทดสอบซ้ำได้ก่อนแก้)
- body ของ `/api/login`, `/api/drive-check` และสร้างห้องอ่านด้วย `readBody()` ที่คืน `{}` เมื่อเป็น `null` หรือไม่ใช่ object จึงไม่ 500
- ตรรกะล้วนอยู่ใน `guard.ts` (ไม่มี I/O) Durable Object `LoginGuard` ตัวเดียวทั้งระบบเก็บตัวนับ
- ที่เก็บคือแฮช SHA-256 ของ `SESSION_SECRET|ip|<IP>` ตัดเหลือ 12 ไบต์ (จาก `CF-Connecting-IP` ไม่มีหัวนี้ใช้คำว่า `local`) ไม่เก็บ IP ตรง ๆ
- `POST /api/login` ตอบ 429 พร้อม `retryAfter` และหน้า Admin แสดงจำนวนนาทีที่เหลือ

## ที่ต้องมีคุกกี้

- `POST /api/rooms`, `/api/drive-check` และ WebSocket บทบาท admin ต้องมีคุกกี้ที่ผ่านการตรวจ และ `Origin` ต้องตรงกับโฮสต์ (WebSocket admin ต้องมี `Origin` ด้วย)
- Worker ลบหัว `X-Obs-Admin` ที่ไคลเอนต์ส่งมา แล้วตั้งเองเมื่อผ่านการตรวจ ห้อง (Durable Object) เชื่อหัวนี้เท่านั้นและตอบ 403 ถ้าไม่มี
- Preview ไม่ต้องล็อกอินแต่ต้องมีโทเคนของห้อง `?k=` ดู [`../specs/preview-display-only.md`](../specs/preview-display-only.md) ส่วนผู้เล่นต่อด้วยรหัสห้องอย่างเดียวตามเดิม
- `GET /api/rooms/<รหัส>` ไม่ต้องล็อกอิน บอกแค่ว่าห้องยังอยู่หรือไม่

## ที่ยังไม่ได้ยืนยัน

- ทดสอบกับมือถือจริงและ IP จริงหลัง deploy ยังไม่ได้ทำ ใน e2e ใช้หัว `CF-Connecting-IP` ปลอมเพื่อแยก IP
- ยังไม่เคยทดสอบล็อกอินด้วย PIN จริงบน production (ผู้ช่วย AI ไม่ใส่ PIN ให้ ต้องเจ้าของล็อกอินเอง) และทดสอบ PIN ผิดบน production ด้วยหัว `CF-Connecting-IP` ปลอมไม่ได้ เพราะ Cloudflare ตอบ 403 (`error code: 1000`) ที่ขอบก่อนถึงแอป ใช้ได้เฉพาะบน dev ในเครื่อง
