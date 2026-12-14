# Log

Newest first. One line per vault change: `YYYY-MM-DD — <what changed and why> → <path>`.

2026-12-14 — Preview ต้องมีโทเคนของห้อง (`?k=`, `Room.pk`, `denied`) และ `points` ของ Admin ช่วงป้ายผลตัดสิน; ตัด 2 ข้อนี้ออกจาก finding ที่ยังไม่แก้ → 03_wiki/specs/preview-display-only.md, 01_raw/findings/obs-quiz-audit-unfixed-2026-12-14.md
2026-12-14 — บันทึกผลไล่ตรวจระบบที่ยังไม่แก้ (Preview ไม่ต้องยืนยันตัวตน, ไม่มี rate limit ต่อ socket, ฯลฯ) ไว้เป็น finding ยังไม่ได้ทำซ้ำทุกข้อ → 01_raw/findings/obs-quiz-audit-unfixed-2026-12-14.md
2026-12-14 — บันทึกกติกาทีมเดียวกันกดได้คนเดียวต่อครั้ง (`teammate`, `activeDev`, `pressedByYou`), มือถือสั่นเมื่อได้คิว, ล้างล็อกทุกทีมเมื่อเปลี่ยนข้อ, เช็ก `max` ไม่สนตัวพิมพ์, `driveId` ส่งให้ Admin เท่านั้น → 03_wiki/specs/room-options-and-joining.md
2026-12-14 — บันทึกกติกาย้อนการตัดสินหลังโชว์หมวด (`keepRevealed`), `migrate` ห้องเก่า และปุ่มลัด Admin ที่ไม่รับ Ctrl/Meta/Alt → 03_wiki/specs/preview-display-only.md
2026-12-14 — บันทึกตัวกันเดา PIN แบบจองสิทธิ์ก่อนตรวจ (`reserve`) เหตุผลที่แก้ช่องขนาน/รีเซ็ตล็อก, `readBody` กัน body `null` และข้อจำกัดทดสอบบน production → 03_wiki/architecture/admin-session-and-login-guard.md
2026-12-14 — เพิ่มกติกาคะแนนจากหมวด: ตอบถูกก่อนโชว์หมวด 2 คะแนน หลังโชว์ 1 คะแนน และ snapshot ย้อนการตัดสินเก็บ `modeShown` → 03_wiki/specs/preview-display-only.md
2026-12-14 — เพิ่มกฎหมวดบน Preview เป็น ???? จนกว่า Admin กดโชว์ (`revealMode`) → 03_wiki/specs/preview-display-only.md
2026-12-15 — หน้าเว็บย้ายจาก HTML/JS ล้วนใน `public/` เป็น Preact + Vite ใน `web/` อัปเดตลิงก์โค้ด วิธี build/deploy และ tag `preact`/`vite` (แทน `vanilla-js`) → CLAUDE.md, 03_wiki/
2026-12-14 — เพิ่มโน้ตวิธี deploy ขึ้น Cloudflare, ที่ตั้ง secret ที่ถูกต้อง และผลที่ยืนยันบน production → 03_wiki/operations/cloudflare-deploy-and-secrets.md
2026-12-14 — เพิ่มคำสั่ง `finish` (ปุ่ม Admin จบเกมทันที → Leader board) บันทึกพฤติกรรมไว้ในสเปก → 03_wiki/specs/room-options-and-joining.md
2026-12-14 — ไล่เช็กโน้ต wiki ทั้ง 8 เรื่องกับโค้ด แก้ข้อความที่ไม่ตรง (ค่าเริ่มต้น `sound`, ฟิลด์ `tn`, กฎล็อก PIN, การเปลี่ยนค่าแบบรอสถานะ ฯลฯ) แล้วตั้ง verified → 03_wiki/
2026-12-14 — ย้ายเหตุผลจาก comment ในซอร์ส obs-quiz เข้า vault (435 รายการ) ก่อนลบตามกฎ no-comments; โน้ต wiki 8 เรื่อง → 01_raw/legacy/obs-quiz-source-comments-2026-12-14.md, 03_wiki/

