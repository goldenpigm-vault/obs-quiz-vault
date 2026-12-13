---
type: spec
tags: [preview-page, admin-page, player-page, websocket]
summary: Preview pages are display-only with no controls; where sound is controlled, what each screen may show, and how the reload-image command reaches Preview.
verified: 2026-12-14
updated: 2026-12-14
---

# หน้า Preview เป็นตัวโชว์อย่างเดียว

ที่มา: [`../../index.md`](../../index.md) · ต้นทางเดิม: [`../../01_raw/legacy/obs-quiz-source-comments-2026-12-14.md`](../../01_raw/legacy/obs-quiz-source-comments-2026-12-14.md)

โค้ด: [`lobby.html`](../../../obs-quiz/public/lobby.html) · [`game.html`](../../../obs-quiz/public/game.html) · [`player.html`](../../../obs-quiz/public/player.html) · [`admin.html`](../../../obs-quiz/public/admin.html)

## กฎ (ของผู้ใช้)

- หน้า Preview วาดตามสถานะที่เซิร์ฟเวอร์ส่งมาเท่านั้น เซิร์ฟเวอร์เป็นผู้ตัดสินทุกอย่าง ไม่มีปุ่ม ไม่มีคำสั่งใด ๆ ทั้งห้องรอ (`lobby.html`) และหน้าเกม (`game.html`)
- "เริ่มเกม" ทำที่หน้า Admin เท่านั้น
- หน้ามือถือไม่โชว์เลขข้อ ไม่โชว์คะแนนทีมอื่น ไม่โชว์อันดับของทีมตัวเอง จบเกมบอกให้ดู Leader board บนจอ
- รหัสห้องของ Preview มาจาก URL: ห้องรอ `/room/<รหัส>` เกมเริ่มแล้วเปลี่ยนไป `/game/<รหัส>` (รอ 0.9 วินาทีถ้าเริ่มที่นับ 3-2-1) ไม่มีรหัส = กลับไปหน้า Admin
- ตรวจแล้วว่า `lobby.html` กับ `game.html` ไม่มี `<button>` และไม่มี handler คลิกเลย ปลดล็อกเสียงใช้ `pointerdown` กับ `keydown` ระดับหน้าต่าง

## เสียง

- เสียงสังเคราะห์ด้วย WebAudio ไม่ต้องมีไฟล์เสียง
- เบราว์เซอร์ไม่ให้เล่นเสียงจนกว่าจะมีการแตะหรือกดแป้นบนหน้านั้นอย่างน้อย 1 ครั้ง จึงให้แตะตรงไหนของจอก็ได้ครั้งเดียวตอนตั้งจอ ไม่มีปุ่มบนจอ
- Admin เห็นคำเตือนถ้าจอ Preview ยังไม่ปลดล็อกเสียง (จอรายงานสถานะนี้กลับเซิร์ฟเวอร์)
- เปิด/ปิดเสียงทำที่หน้า Admin เท่านั้น เสียงเตือน 3-2-1 วินาทีสุดท้ายของเวลาตอบ

## สิ่งที่ Admin สั่งผ่านเซิร์ฟเวอร์

- `reloadImg`: เซิร์ฟเวอร์ส่งให้ซ็อกเก็ต Preview เท่านั้น (ผู้เล่นไม่ได้รับ) ทำได้เฉพาะตอนอยู่หน้าเกม ไม่เปลี่ยนสถานะเกม ดูรายละเอียดใน [`../architecture/drive-image-pipeline.md`](../architecture/drive-image-pipeline.md)
- ถ้า Admin หลุดระหว่างเกม Preview ขึ้นป้าย "⏸ รอผู้จัดเกมกลับมา"
- ปิดห้อง: ทุกหน้าได้รับ `closeRoom` และขึ้นว่าห้องถูกปิด (Preview ขึ้น "🚪 ห้องนี้ถูกปิดแล้ว")

## ฟอนต์

- ทั้งแอปใช้ Prompt (Cadson Demak) ลิขสิทธิ์ SIL OFL 1.1 ไฟล์อยู่ใน `public/fonts/` พร้อม `OFL-Prompt.txt` ฝังไว้กับแอป ไม่โหลดจากภายนอก
