# obs-quiz — ข้อความ comment เดิมในซอร์สก่อนลบ (2026-12-14)

ที่มา: กฎ no-comments ของ workspace ([`../../../.claude/rules/no-comments.md`](../../../.claude/rules/no-comments.md)) สั่งให้ลบ comment ทุกตัวออกจาก `obs-quiz/` ไฟล์นี้เก็บข้อความเดิมครบทุกตัว (435 รายการ) ก่อนลบ เพื่อไม่ให้เหตุผลหาย เลขบรรทัด `L<n>` คือบรรทัดในไฟล์ก่อนลบ และโค้ดในเครื่องหมาย `` ` `` คือบรรทัดที่ comment อยู่ (หรือบรรทัดถัดไป)

เหตุผลที่ยังต้องใช้ ถูกสรุปเป็นโน้ตใน `03_wiki/` แล้ว ไฟล์นี้เป็น raw: ห้ามแก้ ใช้เปิดดูเมื่อโน้ตสรุปไม่พอ

โน้ตที่สรุปจากไฟล์นี้: [`../../03_wiki/architecture/room-time-and-hibernation.md`](../../03_wiki/architecture/room-time-and-hibernation.md) · [`../../03_wiki/architecture/drive-image-pipeline.md`](../../03_wiki/architecture/drive-image-pipeline.md) · [`../../03_wiki/architecture/admin-session-and-login-guard.md`](../../03_wiki/architecture/admin-session-and-login-guard.md) · [`../../03_wiki/specs/room-options-and-joining.md`](../../03_wiki/specs/room-options-and-joining.md) · [`../../03_wiki/specs/leaderboard-ranking-layout.md`](../../03_wiki/specs/leaderboard-ranking-layout.md) · [`../../03_wiki/specs/preview-display-only.md`](../../03_wiki/specs/preview-display-only.md) · [`../../03_wiki/patterns/page-ui-conventions.md`](../../03_wiki/patterns/page-ui-conventions.md) · [`../../03_wiki/operations/dev-fixtures-and-test-overrides.md`](../../03_wiki/operations/dev-fixtures-and-test-overrides.md)

## public/admin.html

- L43 `.answer { background: repeating-linear-gradient(135deg, rgba(255, 233, 143, .13) 0 6px, rgba(255, 233, 143, .0`

```text
/* กล่องเฉลย */
```

- L48 `.team { flex: 1; align-content: center; text-align: center; }`

```text
/* กล่องทีม + ปุ่มตัดสิน */
```

- L65 `.setting { display: flex; align-items: center; justify-content: center; flex-wrap: wrap; gap: .5em .7em; color`

```text
/* ตั้งค่าเวลาล็อก */
```

- L74 `.list { grid-column: 1; grid-row: 2; align-content: start; overflow-y: auto; }`

```text
/* ห้องรอ / จบเกม */
```

- L100 `body.mobile .app { padding: 1.4vh 3vw; }`

```text
/* มือถือ: แถบหัว → แถบเฉลย → การ์ดม่วง (ไม่มีรูปโจทย์) */
```

- L121 `.center { flex: 1; min-height: 90vh; display: grid; place-items: center; padding: 2vh 1vw; }`

```text
/* ---------- สร้างห้อง / แชร์ลิงก์ Preview ---------- */
```

- L169 `.latebtn.on { background: rgba(31, 169, 113, .18); border-color: rgba(31, 169, 113, .6); color: #9ff0cd; }`

```text
/* ตัวเลือกที่เปิดอยู่ = เขียว */
```

- L170 `.latebtn:not(.on) { background: rgba(255, 140, 60, .12); border-color: rgba(255, 160, 80, .55); color: #ffb072`

```text
/* ปิดอยู่ = ส้ม */
```

- L218 `function qrSvg(url) {`

```text
// QR ของลิงก์ (SVG) ใช้กับลิงก์เชิญ Admin คนอื่น
```

- L225 `let bc = null;`

```text
// การเชื่อมต่อกับห้องนี้ (WebSocket ผ่าน net.js) เปิดหลังสร้างห้อง
```

- L229 `const ROOM_KEY = 'obs-quiz-room';`

```text
// ---------- ห้อง: create (ยังไม่มีห้อง) -> share (แชร์ลิงก์ของหน้า Preview) -> run (ควบคุมเกม) ----------
```

- L232 `let kind = 'team';`

```text
// รูปแบบการแข่ง: 'team' = แข่งเป็นทีม, 'solo' = แข่งเดี่ยว (เลือกตอนสร้างห้อง)
```

- L233 `let custom = false;`

```text
// ผู้เล่นตั้งชื่อ (ทีม/ตัวเอง) ได้ไหม: false = ระบบตั้งให้ Team N / Player N (ค่าเริ่มต้น), true = ตั้งเองได้
```

- L234 `let tn = 4;`

```text
// จำนวนทีมเริ่มต้น (ใช้เมื่อแข่งทีมและผู้เล่นตั้งชื่อเองไม่ได้: ระบบสร้าง Team 1…N รอไว้ให้ผู้เล่นเลือกเข้า)
```

- L236 `let maxDev = 0;`

```text
// จำนวนเครื่อง (มือถือ) สูงสุดต่อ 1 ทีม (แข่งเป็นทีมเท่านั้น): 0 = ไม่จำกัด (ค่าเริ่มต้น) — 1 คน = 1 เครื่อง
```

- L237 `let late = true;`

```text
// รับผู้เล่นที่สแกนเข้ามาหลังเกมเริ่มแล้วไหม (เริ่มที่ 0 คะแนน): true = รับ (ค่าเริ่มต้น); เปลี่ยนได้ตลอดจากแผงควบคุม
```

- L238 `let lateLock = 0;`

```text
// เพิ่งกดเปลี่ยนเอง (รับคนเข้าช้า / เสียง): ช่วงสั้นๆ ไม่ยึดค่าเก่าจากสถานะที่ยังไม่ทันอัปเดต
```

- L239 `let sound = true;`

```text
// เสียงบนจอ Preview
```

- L240 `let drive = null;`

```text
// โฟลเดอร์ Google Drive ของรูปโจทย์ที่ตรวจผ่านแล้ว: { url, images, cats:[{name,count}] } (ต้องมีก่อนสร้างห้อง; ชื่อไฟล์ = เฉลย, ชื่อโฟลเดอร์ย่อย = หมวด)
```

- L243 `// ต้องใส่ PIN ผู้จัดก่อนเข้า (เซิร์ฟเวอร์ตรวจ)`

```text
// ลิงก์เชิญ Admin คนอื่น: /admin/รหัสห้อง เปิดแล้วเข้าห้องเดิมที่กำลังเล่นอยู่เลย (ควบคุมเกมเดียวกันได้ทุกคน)
```

- L244 `const adminUrl = () => location.origin + '/admin/' + room;`

```text
// ต้องใส่ PIN ผู้จัดก่อนเข้า (เซิร์ฟเวอร์ตรวจ)
```

- L246 `const playerUrl = () => location.origin + '/join/' + room;`

```text
// ลิงก์เข้าร่วมของผู้เล่น (เหมือนที่ QR บนจอ Preview พาไป)
```

- L248 `if (invited) { room = invited.toUpperCase(); stage = 'run'; saveRoom(); }`

```text
// Admin ที่ถูกเชิญข้ามขั้นแชร์ลิงก์ ไปห้องควบคุมเลย   // รูปแบบ/ตัวเลือกของห้อง ดึงจากหน้า Preview เมื่อเชื่อมต่อได้
```

- L249 `const fixed = () => kind === 'team' && !custom;`

```text
// true = ทีมถูกกำหนดจำนวนไว้ล่วงหน้า
```

- L250 `const previewUrl = () => location.origin + '/room/' + room;`

```text
// ของจริง: รูปแบบการแข่ง ตัวเลือกตั้งชื่อ และจำนวนทีมเก็บที่เซิร์ฟเวอร์ของห้อง; เดโม่ส่งผ่านลิงก์ (?kind=solo&rename=0&teams=6) ให้หน้า Preview รู้
```

- L253 `const W = () => (solo() ? 'ผู้เล่น' : 'ทีม');`

```text
// คำเรียกผู้เข้าแข่ง
```

- L254 `const NM = () => (solo() ? 'Player' : 'Team');`

```text
// ชื่อที่ระบบตั้งให้ (Player 1 / Team 1)
```

- L261 `if (e.data.t === 'auth') { isAuthed = false; return showPin(); }`

```text
// PIN หมดอายุ (1 ชั่วโมง): ใส่ใหม่
```

- L262 `if (e.data.t === 'cmd' && e.data.cmd === 'closeRoom') return leaveRoom();`

```text
// ห้องถูกปิดแล้ว (Admin อีกคนปิด / ห้องหายไป)
```

- L268 `else if (S.drv && drive && (drive.images !== S.drv.images || drive.cats.length !== S.drv.cats.length)) { drive`

```text
// ห้องใช้โฟลเดอร์อื่นอยู่ (เช่น Admin อีกคนเปลี่ยน / เพิ่งเข้าห้องด้วยลิงก์เชิญ): ยึดตามห้อง
```

- L269 `if (typeof S.late === 'boolean' && S.late !== late && Date.now() > lateLock) { late = S.late; saveRoom(); pain`

```text
// ยึดตามห้อง (เช่น Admin อีกคนเปลี่ยน)
```

- L271 `if (S.fixed && S.screen === 'lobby' && S.teams.length !== tn) { tn = S.teams.length; saveRoom(); }`

```text
// Admin ที่ถูกเชิญ: จำนวนทีมที่กำหนดไว้ ดูจากห้อง
```

- L272 `if (S.kind && S.kind !== kind) { kind = S.kind; saveRoom(); lastKey = ''; lobbySig = ''; refreshKindText(); }`

```text
// ยึดตามที่ห้องจริงตั้งไว้
```

- L273 `if (stage === 'share' && S.screen === 'game') { goRun(); return; }`

```text
// อีก Admin เริ่มเกมไปแล้ว: ตามเข้าห้องควบคุมเลย
```

- L278 `if (!drive) return;`

```text
// ต้องวางลิงก์โฟลเดอร์รูปโจทย์ที่ตรวจผ่านก่อน
```

- L292 `if (bc) cmd('closeRoom');`

```text
// สร้างห้องใหม่แทนห้องเดิม: ปิดห้องเก่า (Preview/ผู้เล่นของห้องเก่าจะขึ้นว่าห้องถูกปิด)
```

- L296 `function leaveRoom() {`

```text
// ออกจากห้องนี้ กลับไปหน้าสร้างห้อง
```

- L301 `const newRoom = createRoom;`

```text
// สร้างห้องใหม่แทนห้องเดิม (ห้องเดิมถูกปิดเมื่อห้องใหม่สร้างสำเร็จ)
```

- L303 `cmd('closeRoom');`

```text
// บอก Preview และผู้เล่นว่าห้องปิดแล้ว
```

- L310 `function showInvite() {`

```text
// หน้าต่างเชิญ Admin คนอื่น (QR + ลิงก์) เปิดจากห้องรอผู้เล่น
```

- L353 `const esc = (s) => String(s).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, `

```text
// ผลตรวจโฟลเดอร์ Drive ใต้ช่องวางลิงก์ (เดโม่: เรียก /api/drive-check ที่นับรูปจริงจากโฟลเดอร์สาธารณะ)
```

- L354 `const esc = (s) => String(s).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, `

```text
// ชื่อโฟลเดอร์/ลิงก์มาจากข้างนอก: escape ก่อนใส่ HTML
```

- L374 `if (seq !== drvSeq) return;`

```text
// พิมพ์/วางใหม่แล้ว: ทิ้งผลเก่า
```

- L381 `const customLabel = () =>'ให้ตั้งชื่อทีมเอง';`

```text
// ตัวเลือกนี้มีเฉพาะแข่งเป็นทีม (แข่งเดี่ยวผู้เล่นตั้งชื่อเองเสมอ)
```

- L420 `$('custRow').style.display = solo() ? 'none' : '';`

```text
// แข่งเดี่ยว: ผู้เล่นตั้งชื่อเองเสมอ ไม่มีตัวเลือกนี้
```

- L422 `$('mxRow').style.display = solo() ? 'none' : '';`

```text
// จำกัดเครื่องต่อทีมมีเฉพาะแข่งเป็นทีม
```

- L438 `$('open').onclick = (e) => {`

```text
// เปิดหน้า Preview เป็นแท็บใหม่ (กดซ้ำจะกลับไปแท็บเดิมของห้องนี้ ไม่เปิดซ้อนหลายแท็บ)
```

- L449 `const hasTeams = S && S.teams && S.teams.length > 0;`

```text
// มีผู้เล่นเข้าห้องเดิมแล้ว: กดสองครั้งเพื่อยืนยัน
```

- L472 `const CD_MIN = 1, CD_MAX = 120;`

```text
// ---------- ตั้งค่าเวลาล็อกทีมที่ตอบผิด (ค่าเริ่มต้น 15 วินาที) ----------
```

- L474 `let cooldown = 15, cdLock = 0;`

```text
// ค่าจริงเก็บที่เซิร์ฟเวอร์ของห้อง (ตามสถานะที่ส่งมา); cdLock = เพิ่งกดเปลี่ยนเอง ช่วงสั้นๆ ไม่ยึดค่าเก่า
```

- L496 `const lateText = () => (late ? '🚪 รับ${W()}เข้าระหว่างเกม: เปิด' : '⛔ รับ${W()}เข้าระหว่างเกม: ปิด');`

```text
// รับผู้เล่นเข้าระหว่างเกม: ปุ่มสลับในห้องรอและหน้าควบคุมเกม (เปลี่ยนได้ตลอด มีผลกับคนที่สแกนเข้ามาต่อจากนี้)
```

- L504 `const soundText = () => (sound ? '🔊 เสียงบนจอ Preview: เปิด' : '🔇 เสียงบนจอ Preview: ปิด');`

```text
// เสียงบนจอ Preview (แต่ละข้อไม่มีเวลากำหนด: ข้อจบเมื่อมีคนตอบถูกหรือ Admin กดข้ามเท่านั้น)
```

- L507 `let moreOpen = false;`

```text
// กล่อง "ตั้งค่าเพิ่มเติม" ในหน้าควบคุมเกม (จำว่าเปิดค้างไว้ ไม่ปิดเองเมื่อหน้าวาดใหม่)
```

- L521 `const mq = matchMedia('(max-width: 720px)');`

```text
// ---------- มุมมอง PC / มือถือ ----------
```

- L523 `let view = 'auto';`

```text
// auto | pc | mobile
```

- L532 `function render() {`

```text
// ---------- วาดหน้าจอ (วาดใหม่เฉพาะเมื่อโครงสร้างเปลี่ยน ไม่วาดทุกครั้งที่ตัวเลขเปลี่ยน) ----------
```

- L535 `if (stage !== 'run' || !s) return;`

```text
// ยังอยู่ขั้นสร้างห้อง/แชร์ลิงก์ (สถานะที่เข้ามาใช้แค่บอกว่า Preview เชื่อมต่อแล้ว)
```

- L536 `if (s.screen === 'lobby') return renderLobby(s);`

```text
// ห้องรอ: อัปเดตเฉพาะรายชื่อ ปุ่มเริ่มเกมคงเดิม ไม่ให้คลิกพลาดตอนมีทีมเข้า
```

- L544 `if (img) {`

```text
// รูปมาจาก Drive อย่างเดียว ไม่มีรูปสำรอง: ยังไม่มีรูป = โชว์ "กำลังโหลดรูป" ในกรอบ
```

- L548 `let tries = 0; const base = img.src;`

```text
// รูปพลาด (เช่น Drive ตอบ "ขอถี่เกิน"): ลองใหม่เฉพาะรูปนี้ไม่เกิน 2 ครั้ง เว้นจังหวะ แล้วหยุด
```

- L550 `img.style.visibility = 'hidden';`

```text
// ซ่อนไอคอนรูปเสีย ให้เหลือข้อความ "กำลังโหลดรูป" ในกรอบ
```

- L555 `const rb = $('reloadImg');`

```text
// ปุ่ม "โหลดรูปใหม่": ผู้จัดกดเองเมื่อรูปไม่ขึ้น/ค้าง โหลดใหม่เฉพาะรูปนี้ (ต่อท้ายพารามิเตอร์กันแคช) และเริ่มนับลองซ้ำอัตโนมัติใหม่
```

- L560 `const sent = previewOk();`

```text
// สั่งจอ Preview ให้โหลดรูปข้อนี้ใหม่ด้วย (ถ้าไม่เจอจอ Preview โหลดเฉพาะหน้านี้)
```

- L568 `const MODE_ICON = { 'สถานที่': '📍', 'สิ่งของ': '📦' };`

```text
// ไอคอนของหมวด (ชุดเดียวกับหน้า Preview)
```

- L570 `const joinedN = (s) => (s.fixed ? s.teams.filter((t) => t.devs > 0).length : s.teams.length);`

```text
// ทีมที่กำหนดจำนวนไว้ล่วงหน้า (s.fixed): นับว่า "เข้าร่วมแล้ว" เมื่อมีมือถืออย่างน้อย 1 เครื่อง และลบทีมไม่ได้
```

- L572 `const offlineOf = (s) => (s.teams || []).filter((t) => !t.online && !(s.screen === 'lobby' && s.fixed && !t.de`

```text
// ทีม/ผู้เล่นที่มือถือหลุดอยู่ (ในห้องรอที่กำหนดทีมไว้ล่วงหน้า ทีมที่ยังไม่มีมือถือไม่นับว่าหลุด)
```

- L604 `function prepHTML(s) {`

```text
// ความคืบหน้าการเตรียมรูปโจทย์ (หน้า Preview ส่งมากับสถานะ): โหลดรูปทั้งหมดเข้าแคชระหว่างรอผู้เล่น
```

- L615 `// Admin ตรวจลิงก์ใหม่ก่อน (นับรูปจริง) แล้วกด "ใช้โฟลเดอร์นี้" → ส่งคำสั่งให้หน้า Preview เตรียมรูปชุดใหม่ แล`

```text
// ---------- เปลี่ยนโฟลเดอร์ Drive ของรูปโจทย์ตอนอยู่ห้องรอ (ก่อนเริ่มเกม) ----------
```

- L616 `const driveId = (u) => { const m = u && (/\/folders\/([\w-]+)/.exec(u) || /[?&]id=([\w-]+)/.exec(u)); return m`

```text
// Admin ตรวจลิงก์ใหม่ก่อน (นับรูปจริง) แล้วกด "ใช้โฟลเดอร์นี้" → ส่งคำสั่งให้หน้า Preview เตรียมรูปชุดใหม่ และลิงก์ Preview ที่คัดลอกจะเป็นของโฟลเดอร์ใหม่
```

- L637 `function adoptDrive(id) {`

```text
// ห้องใช้โฟลเดอร์ที่ต่างจากที่ Admin เครื่องนี้จำไว้: ตามห้อง
```

- L643 `async function driveCheck(url) {`

```text
// ตรวจโฟลเดอร์ที่เซิร์ฟเวอร์ (ต้องล็อกอินเป็นผู้จัด)
```

- L650 `let nd = null, ndSeq = 0, ndTimer = 0;`

```text
// nd = โฟลเดอร์ใหม่ที่ตรวจผ่านแล้วแต่ยังไม่กด "ใช้โฟลเดอร์นี้"
```

- L667 `if (seq !== ndSeq) return;`

```text
// พิมพ์/วางใหม่แล้ว: ทิ้งผลเก่า
```

- L676 `cmd('setDrive', { drive: adoptId });`

```text
// หน้า Preview เริ่มเตรียมรูปชุดใหม่ (รูปชุดเก่าในเครื่อง Preview ถูกลบเอง)
```

- L683 `if (!$('llist')) {`

```text
// เข้าห้องรอครั้งแรก (หรือกลับมาจากเกม): วาดทั้งหน้า
```

- L688 `const ph = prepHTML(s);`

```text
// ตัวนับรูปเปลี่ยนบ่อยกว่ารายชื่อ: อัปเดตเฉพาะข้อความนี้ ไม่วาดทั้งหน้าใหม่
```

- L690 `if (sig === lobbySig) return;`

```text
// ไม่มีอะไรเปลี่ยน ไม่วาดใหม่
```

- L699 `function endHTML(s) {`

```text
// จบเกม: Preview ขึ้น Leader board ส่วน Admin เห็นอันดับเหมือนกัน + เลือกเล่นใหม่/กลับห้องรอ
```

- L704 `.map((r) => { if (r.score !== prev) { rank++; prev = r.score; } return { ...r, rank }; });`

```text
// อันดับต่อเนื่อง (1,1,2,3) ให้ตรงกับ Leader board บน Preview
```

- L720 `const hasBar = s.hasMode !== false;`

```text
// แถบหัว: ชื่อหมวดของรูปนี้เต็มแถบ (เหมือนหน้า Preview) ไม่โชว์เลขข้อ; โฟลเดอร์ที่ไม่มีหมวดเลย (ไม่มีโฟลเดอร์ย่อย) = ไม่มีแถบนี้
```

- L761 `const sure = (id, ask, run) => {`

```text
// กดสองครั้งเพื่อยืนยัน (ปุ่มเดียวกับปิดห้อง/เล่นใหม่/กลับห้องรอ): ครั้งแรกเปลี่ยนข้อความเตือน ครั้งที่สองทำจริง ไม่กดต่อใน 3 วินาทีก็กลับเป็นเดิม
```

- L774 `on('closeRoom', () => {`

```text
// กดสองครั้งเพื่อยืนยัน (ปิดแล้วผู้เล่นทุกคนหลุดจากห้อง)
```

- L784 `document.querySelectorAll('[data-rm]').forEach((b) => (b.onclick = () => {`

```text
// ลบ${W()}: กดสองครั้งเพื่อยืนยัน
```

- L791 `setInterval(() => {`

```text
// ---------- ตัวเลขที่เปลี่ยนต่อเนื่อง ----------
```

- L793 `if (!isAuthed) return;`

```text
// ยังไม่ได้ใส่ PIN: ไม่แตะหน้าจอ
```

- L809 `addEventListener('keydown', (e) => {`

```text
// คีย์ลัดของ Admin (ไม่ทำงานตอนพิมพ์ในช่องกรอก)
```

- L817 `// PIN เป็นค่าลับ (ADMIN_PIN) ที่เจ้าของตั้งตอน deploy เก็บที่เซิร์ฟเวอร์ ไม่อยู่ในหน้าเว็บ; เซิร์ฟเวอร์ตรวจแล`

```text
// ---------- PIN ผู้จัดเกม ----------
```

- L818 `let isAuthed = false;`

```text
// PIN เป็นค่าลับ (ADMIN_PIN) ที่เจ้าของตั้งตอน deploy เก็บที่เซิร์ฟเวอร์ ไม่อยู่ในหน้าเว็บ; เซิร์ฟเวอร์ตรวจแล้วออกคุกกี้อายุ 1 ชั่วโมง
```

- L841 `async function boot() {`

```text
// ---------- เริ่มต้น ----------
```


## public/fonts/fonts.css

- L1 `@font-face {`

```text
/* Prompt (Cadson Demak) — ลิขสิทธิ์ SIL OFL 1.1 ดู OFL-Prompt.txt · ฝังไว้กับแอป ไม่โหลดจากภายนอก */
```


## public/game.html

- L21 `.bar { display: flex; align-items: center; justify-content: center; gap: 1em; background: rgba(255, 255, 255, `

```text
/* แถบหัว: แสดงเฉพาะโหมดของรูปนี้ */
```

- L24 `.mode { display: flex; flex: 1; align-items: center; justify-content: center; gap: .6em; background: linear-gr`

```text
/* ชิปโหมด (หมวดของรูปนี้): ยืดเต็มความกว้างของแถบ */
```

- L32 `.imgbox { position: relative; flex: 1; min-height: 0; border-radius: 26px; overflow: hidden; background: rgba(`

```text
/* รูปโจทย์ */
```

- L37 `.imgbox.loading .broken { display: grid; }`

```text
/* ยังไม่มีรูป (กำลังโหลด / โหลดไม่ขึ้น): โชว์ข้อความ "กำลังโหลดรูป" ในกรอบ ไม่มีรูปสำรอง */
```

- L46 `.teams { display: flex; flex-direction: row; gap: .9vw; min-height: 0; min-width: 0; overflow: hidden; }   /* `

```text
/* คอลัมน์ทีม (จำนวนทีมไม่จำกัด: ขนาดแถวย่อตามจำนวน) */
```

- L47 `.teams { display: flex; flex-direction: row; gap: .9vw; min-height: 0; min-width: 0; overflow: hidden; }`

```text
/* ไม่เลื่อน ไม่ล้นจอ: ทีมเยอะจะแบ่งเป็นหลายคอลัมน์แทน */
```

- L59 `.team.off { opacity: .5; }`

```text
/* มือถือหลุด: จางลง + ไอคอนที่ซ้ายของแถว (ไม่ทับชื่อ) */
```

- L67 `.count321 { position: fixed; inset: 0; z-index: 20; display: none; place-items: center; text-align: center; ba`

```text
/* นับ 3-2-1 */
```

- L77 `.flash { position: fixed; inset: 0; z-index: 15; display: none; place-items: center; text-align: center; backg`

```text
/* ป้ายผลตัดสิน / จบเกม */
```

- L83 `.lb { position: fixed; inset: 0; z-index: 16; display: none; grid-template-rows: auto 1fr; gap: 1.4vh; padding`

```text
/* ---------- Leader board (จบเกม) ---------- */
```

- L93 `.podium { display: flex; align-items: stretch; justify-content: center; gap: 1.4vw; min-height: 0; padding-bot`

```text
/* แท่นรับรางวัล: 1 แท่น = 1 อันดับ (ที่ 1/2/3) ทีมที่คะแนนเท่ากันอยู่แท่นเดียวกัน เรียงคู่กันไป */
```

- L95 `.grp { flex: 1 1 0; max-width: var(--mw, 26vw); min-width: 0;    display: flex; flex-direction: column; align-`

```text
/* ทุกแท่นกว้างเท่ากัน ไม่ว่าจะมีกี่ทีมเสมอกัน */
```

- L98 `.grp .medal { width: 9vh; height: 9vh; margin: 0 auto 1vh; border-radius: 50%; display: grid; place-items: cen`

```text
/* เหรียญวาดด้วย CSS (ทอง/เงิน/ทองแดง ชัดเจน ไม่ขึ้นกับฟอนต์อีโมจิของเครื่อง) */
```

- L119 `.rhead { flex: none; display: flex; align-items: center; gap: calc(var(--rfs, 2.8vh) * .5); padding: 0 calc(va`

```text
/* หัวตาราง: คอลัมน์ตรงกับแถวด้านล่าง (ใช้ขนาด --rfs เดียวกับแถวในการคำนวณความกว้าง) */
```

- L139 `.toast { position: fixed; top: 12vh; left: 50%;    transform: translateX(-50%); z-index: 25; background: #a023`

```text
/* ต่ำกว่าแถบหมวด ไม่ทับชื่อหมวด */
```

- L169 `const $ = (id) => document.getElementById(id);`

```text
// หน้า Preview เป็นตัวโชว์อย่างเดียว: วาดตามสถานะที่เซิร์ฟเวอร์ส่งมา (เซิร์ฟเวอร์เป็นผู้ตัดสินทุกอย่าง) ไม่มีปุ่ม ไม่มีคำสั่งใด ๆ
```

- L176 `const teams = [];`

```text
// { name, el, score, coolUntil, lockTotal, online }
```

- L177 `const order = { length: 0 };`

```text
// ใช้แค่จำนวนข้อ (Leader board)
```

- L180 `// เบราว์เซอร์ไม่ให้เล่นเสียงจนกว่าจะมีการแตะ/กดแป้นบนหน้านี้อย่างน้อย 1 ครั้ง (กฎของเบราว์เซอร์) → แตะตรงไหนข`

```text
// ---------- เสียงบนจอ Preview (สังเคราะห์ด้วย WebAudio ไม่ต้องมีไฟล์เสียง) ----------
```

- L181 `const AU = { ctx: null };`

```text
// เบราว์เซอร์ไม่ให้เล่นเสียงจนกว่าจะมีการแตะ/กดแป้นบนหน้านี้อย่างน้อย 1 ครั้ง (กฎของเบราว์เซอร์) → แตะตรงไหนของจอก็ได้ครั้งเดียวตอนตั้งจอ ไม่มีปุ่มบนจอ; Admin จะเห็นคำเตือนถ้ายังไม่ปลดล็อก
```

- L198 `tick: () => note(900, 0, .08, 'square', .06),`

```text
// เหลือ 3-2-1 วินาที
```

- L199 `count: () => note(520, 0, .18, 'triangle', .16),`

```text
// นับถอยหลังก่อนเริ่มเกม
```

- L200 `go: () => { note(784, 0, .12, 'triangle', .18); note(1175, .11, .32, 'triangle', .2); },`

```text
// เริ่มเกม
```

- L201 `pop: () => note(660, 0, .1, 'sine', .1, 990),`

```text
// ขึ้นรูปใหม่
```

- L202 `buzz: () => { note(988, 0, .1, 'square', .1); note(1319, .09, .22, 'square', .1); },`

```text
// มีทีมได้สิทธิ์ตอบ
```

- L205 `timeup: () => { note(300, 0, .18, 'sawtooth', .13); note(300, .24, .18, 'sawtooth', .13); note(240, .48, .4, '`

```text
// หมดเวลาตอบ 5 วินาที
```

- L206 `join: () => { note(600, 0, .08, 'sine', .12); note(900, .08, .14, 'sine', .12); },`

```text
// ผู้เล่นเข้าช้า
```

- L207 `win: () => [523, 659, 784, 1047, 784, 1047, 1319].forEach((f, i) => note(f, i * .13, .3, 'triangle', .18)),`

```text
// Leader board
```

- L212 `function paintSound() {}`

```text
// หน้า Preview เป็นตัวโชว์อย่างเดียว ไม่มีปุ่มเสียงบนจอ: เปิด/ปิดเสียงทำที่หน้า Admin เท่านั้น
```

- L217 `// แถบทีมไม่มีวันยาวเกินจอ: คอลัมน์ละไม่เกิน 10 ทีม เกินแล้วแบ่งเป็นคอลัมน์ถัดไป (11–20 ทีม = 2 คอลัมน์ แบ่งคร`

```text
// ---------- คอลัมน์ทีม ----------
```

- L218 `const GAP_VH = 0.9;`

```text
// แถบทีมไม่มีวันยาวเกินจอ: คอลัมน์ละไม่เกิน 10 ทีม เกินแล้วแบ่งเป็นคอลัมน์ถัดไป (11–20 ทีม = 2 คอลัมน์ แบ่งครึ่ง, 21–30 = 3 ...)
```

- L222 `const minRow = Math.max(30, innerHeight * 0.042);`

```text
// แถวเล็กสุดที่ยังอ่านออก
```

- L224 `const maxCols = Math.max(1, Math.min(6, Math.floor(innerWidth * 0.6 / 150)));`

```text
// คอลัมน์ละ ≥150px และทั้งแถบไม่เกิน 60% ของจอ
```

- L225 `for (let k = Math.max(1, Math.ceil(n / MAX_PER_COL)); k <= maxCols; k++) {`

```text
// คอลัมน์ละไม่เกิน 10 ทีม (ถ้าจอเตี้ยจนไม่พอ ค่อยเพิ่มคอลัมน์)
```

- L227 `if ((rows + 2.2) * minRow + (rows - 1) * gap <= H) return { cols: k, rows };`

```text
// +2.2 = แถวของทีมที่ได้คิวสูงกว่าแถวปกติ 3.2 เท่า
```

- L268 `let tickSec = -1, cnShown = 0;`

```text
// อัปเดตของที่เปลี่ยนทุกเฟรม: เลขนับถอยหลัง / แถบ cooldown / เลขนับ 3-2-1
```

- L283 `const secs = phase === 'answering' ? Math.ceil((deadline - now) / 1000) : -1;`

```text
// เสียงเตือน 3-2-1 วินาทีสุดท้ายของเวลาตอบ
```

- L286 `if (phase === 'countdown') {`

```text
// นับ 3 2 1 ตามเวลาที่เซิร์ฟเวอร์กำหนดจุดเริ่มเกม
```

- L300 `if (phase === 'open' && S && S.adminUp === false) { p.classList.add('exp'); p.textContent = '⏸ รอผู้จัดเกมกลับ`

```text
// ผู้จัดเกมหลุด: เกมหยุดรอ
```

- L307 `let picSeq = 0, shownQ = '';                       // picSeq: เลขรอบของคำสั่งโชว์รูป ถ้าขึ้นข้อใหม่ระหว่างรอโห`

```text
// ---------- รูปโจทย์ ----------
```

- L308 `let picSeq = 0, shownQ = '';`

```text
// picSeq: เลขรอบของคำสั่งโชว์รูป ถ้าขึ้นข้อใหม่ระหว่างรอโหลด ผลของข้อเก่าต้องไม่มาทับ
```

- L312 `md.parentElement.style.display = m.mode ? '' : 'none';`

```text
// ไม่มีหมวด (โฟลเดอร์ไม่มีโฟลเดอร์ย่อย): ซ่อนแถบหมวดทั้งแถบ รูปขยายขึ้นไปใช้พื้นที่
```

- L315 `// รูปที่เตรียมไว้ตอนรอที่ห้องรออยู่ในเครื่องนี้แล้ว (imgcache.js) ไม่ต้องขอ Drive ซ้ำ; ถ้ายังไม่มี โหลดตอนนี้`

```text
// รูปมาจาก Drive อย่างเดียว ไม่มีรูปสำรอง: ระหว่างยังไม่มีรูป (กำลังโหลด หรือโหลดไม่ขึ้น) กรอบโชว์ข้อความ "กำลังโหลดรูป"
```

- L316 `box.classList.add('loading'); pic.style.visibility = '';`

```text
// รูปที่เตรียมไว้ตอนรอที่ห้องรออยู่ในเครื่องนี้แล้ว (imgcache.js) ไม่ต้องขอ Drive ซ้ำ; ถ้ายังไม่มี โหลดตอนนี้ (พลาดลองใหม่เฉพาะรูปนี้)
```

- L325 `const r = await ImgCache.store(id);`

```text
// ไม่มีในเครื่อง: ขอจาก Drive (พลาดลองใหม่ตามจังหวะใน imgcache.js)
```

- L329 `if (!src) { pic.style.visibility = 'hidden'; return; }`

```text
// ยังไม่มีรูป: เหลือข้อความ "กำลังโหลดรูป" ในกรอบ ไม่มีรูปสำรอง
```

- L336 `function reloadPic() {`

```text
// Admin กด "โหลดรูปใหม่": ดึงรูปของข้อที่แสดงอยู่ใหม่จาก Drive (ทับของเดิมในเครื่องนี้) แล้วแสดงใหม่ — ตอนนับ 3-2-1 หรือหน้า Leader board ไม่ทำอะไร
```

- L344 `function ranking() {`

```text
// ---------- Leader board: เรียงคะแนนมาก→น้อย (คะแนนเท่ากัน = อันดับเท่ากัน เช่น 1,1,3) ----------
```

- L348 `let rank = 0, prev = null;`

```text
// อันดับแบบต่อเนื่อง: คะแนนเท่ากันได้อันดับเดียวกัน และอันดับถัดไปไม่ข้ามเลข (1,1,2,3 ไม่ใช่ 1,1,3) ทำให้มีที่ 2 ที่ 3 เสมอ
```

- L357 `const groups = [1, 2, 3].map((k) => rows.filter((r) => r.rank === k)).filter((g) => g.length);`

```text
// แท่นตามอันดับ: ที่ 1 / 2 / 3 (ทีมที่คะแนนเท่ากันอยู่แท่นเดียวกัน; อันดับต่อเนื่อง ไม่ข้ามเลข)
```

- L359 `const MEDAL = { 1: '★', 2: '★', 3: '★' };`

```text
// สีเหรียญมาจาก CSS (.grp.r1/r2/r3 .medal)
```

- L360 `const shown = groups.length === 3 ? [groups[1], groups[0], groups[2]] : groups.length === 2 ? [groups[1], grou`

```text
// ที่ 2 · ที่ 1 · ที่ 3
```

- L363 `const d = (0.5 + (groups.length - 1 - groups.indexOf(g)) * 1.1).toFixed(2);`

```text
// เปิดตัวจากอันดับท้ายไปหาที่ 1
```

- L376 `const REST_PER_COL = 10;`

```text
// อันดับที่ 4 ลงไป: คอลัมน์ละไม่เกิน 10 ทีม ทีมเยอะก็เพิ่มคอลัมน์ (ตัวอักษรต้องอ่านออกเสมอ ไม่ย่อจนเล็ก)
```

- L382 `const crowded = n > 20;`

```text
// ทีมเยอะ (21–50): ขยายแถบอันดับ 4+ เป็นสูงสุด 70% ของจอ ให้ชื่อยาวยังอ่านได้ (แท่นรับรางวัลย่อชื่อเองตามที่)
```

- L383 `const maxW = innerWidth * (crowded ? 0.66 : 0.62);`

```text
// ห้องเล็ก: ปล่อยที่ให้แท่นรับรางวัลอย่างน้อย ~38% ของจอ
```

- L387 `if (crowded) {`

```text
// เลือกจำนวนคอลัมน์ที่ได้ตัวอักษรใหญ่สุด (ทั้งจากความสูงแถวและความกว้างคอลัมน์ที่ชื่อยาวสุดต้องใส่ได้)
```

- L388 `const em = Math.max(...rest.map((r) => [...r.name].length)) * 0.6 + 1.5 + 1.3 + 1.7;`

```text
// ความกว้างชื่อ + ช่องอันดับ + ช่องคะแนน + ช่องไฟ (หน่วย fs)
```

- L411 `const names = [...wrap.querySelectorAll('.rrow .rn')];`

```text
// ชื่อทีมต้องอ่านครบเสมอ ไม่ถูกตัดเป็น …
```

- L416 `for (let t = 0; t < 12 && fs > 12 && clipped(); t++) setFs(fs * 0.94);`

```text
// ทีมน้อย: ย่อลงทีละน้อยถ้าชื่อยังถูกตัด
```

- L418 `const hi = fs; let lo = 9;`

```text
// ทีมเยอะ: หาขนาดตัวอักษรที่ใหญ่ที่สุดที่ชื่อยาวสุดยังอยู่ในแถวเดียวพอดี (ค้นแบบแบ่งครึ่ง)
```

- L425 `function fitGroups() {`

```text
// ชื่อทีมบนแท่นต้องอ่านครบและไม่ล้นขึ้นไปทับหัวจอ: ย่อชื่อลงทีละน้อยถ้ามีหลายทีมเสมอกัน (ความสูงที่เหลือ = ความสูงแท่นรวมลบความสูงแท่นสุดท้าย)
```

- L430 `const colH = parseFloat(getComputedStyle(g).getPropertyValue('--h')) / 100 * innerHeight;`

```text
// ความสูงแท่น (animation ยังไม่จบก็ใช้ค่าสุดท้าย)
```

- L435 `if (over()) medal.style.display = 'none';`

```text
// ยังไม่พอ: ตัดเหรียญออกก่อน
```

- L451 `function syncTeams(list) {`

```text
// ---------- วาดตามสถานะจากเซิร์ฟเวอร์ ----------
```

- L468 `if (m.screen === 'lobby') { location.replace('/room/' + ROOM); return; }`

```text
// Admin กลับห้องรอ
```

- L475 `if (p && joinedNames.length) { joinedNames.forEach((n) => toast('👋 ${n} เข้าร่วมเกม', true)); play('join'); }`

```text
// ผู้เล่นเข้าช้า
```

- L477 `$('c321').classList.toggle('show', phase === 'countdown');`

```text
// ซ่อน/โชว์ชั้นต่าง ๆ ตามเฟส
```

- L486 `if (phase === 'countdown') { shownQ = ''; $('pic').classList.remove('in'); $('pic').removeAttribute('src'); Im`

```text
// ข้อใหม่ / ย้อนกลับไปข้อเดิม: เปลี่ยนรูป
```

- L493 `if (m.nextId) ImgCache.store(m.nextId);`

```text
// เตรียมรูปถัดไปไว้ (มีในเครื่องแล้ว = ไม่ทำอะไร)
```

- L495 `if (p && p.screen === 'game') {`

```text
// เสียง/ข้อความตามการเปลี่ยนเฟส
```

- L500 `if (phase === 'open' && (pp === 'answering' || pp === 'expired') && m.idx === p.idx && p.active) {`

```text
// Admin ตัดสินว่าผิด: ล็อกทีมนั้น
```

- L513 `const net = Net.open({ room: ROOM, role: 'preview' });`

```text
// ---------- เชื่อมกับห้อง ----------
```

- L521 `let sentAudio = null;`

```text
// บอกเซิร์ฟเวอร์ว่าจอนี้ปลดล็อกเสียงแล้วหรือยัง (Admin จะเห็นคำเตือนถ้ายัง)
```


## public/imgcache.js

- L1 `// รูปมาจาก Drive อย่างเดียว ไม่มีรูปสำรอง: โหลดมาครั้งเดียวแล้วเก็บไว้ในเครื่อง ตอนเล่นไม่ต้องขอ Drive ซ้ำ`

```text
// ตัวช่วยเก็บรูปโจทย์ไว้ในเครื่องที่แสดงผล (Cache Storage ของเบราว์เซอร์) — ไม่เก็บอะไรที่เซิร์ฟเวอร์
```

- L2 `// รูปที่โหลดพลาด (เช่น Drive ตอบ 429 ขอถี่เกิน) ลองใหม่เฉพาะรูปนั้น ไม่เกิน RETRIES ครั้ง โดยเว้นจังหวะ`

```text
// รูปมาจาก Drive อย่างเดียว ไม่มีรูปสำรอง: โหลดมาครั้งเดียวแล้วเก็บไว้ในเครื่อง ตอนเล่นไม่ต้องขอ Drive ซ้ำ
```

- L3 `// ใช้ลิงก์ปลายทางของ Drive (lh3.googleusercontent.com/d/<รหัสไฟล์>=w1200 ซึ่งเป็นที่ที่ลิงก์ thumbnail ของ Dr`

```text
// รูปที่โหลดพลาด (เช่น Drive ตอบ 429 ขอถี่เกิน) ลองใหม่เฉพาะรูปนั้น ไม่เกิน RETRIES ครั้ง โดยเว้นจังหวะ
```

- L4 `// ลิงก์ drive.google.com/thumbnail เองดึงด้วย fetch ไม่ได้ (ไม่มีหัว CORS) จึงเก็บลงแคชไม่ได้`

```text
// ใช้ลิงก์ปลายทางของ Drive (lh3.googleusercontent.com/d/<รหัสไฟล์>=w1200 ซึ่งเป็นที่ที่ลิงก์ thumbnail ของ Drive ส่งต่อไป):
```

- L5 `(() => {`

```text
// ลิงก์ drive.google.com/thumbnail เองดึงด้วย fetch ไม่ได้ (ไม่มีหัว CORS) จึงเก็บลงแคชไม่ได้
```

- L8 `const RETRIES = 2;`

```text
// ลองใหม่สูงสุดกี่ครั้งหลังพลาดครั้งแรก
```

- L9 `const WAIT = [2500, 7000];`

```text
// เว้นก่อนลองครั้งที่ 1, 2 (มิลลิวินาที) ถ้า Drive บอก Retry-After ใช้ค่านั้นแทน (สูงสุด 10 วินาที)
```

- L11 `const urlOf = (id) => (/^fx\d+_testimg$/.test(id) ? location.origin + '/fx/${id}.svg' : 'https://lh3.googleuse`

```text
// fx… = รูปตัวอย่างโหมดทดสอบ (เซิร์ฟเวอร์ที่เปิด DRIVE_FIXTURE=1)
```

- L13 `const objUrls = new Map();`

```text
// รหัสไฟล์ -> blob URL ที่สร้างไว้แล้ว (ใช้ซ้ำ ไม่สร้างใหม่ทุกครั้ง)
```

- L20 `async function objectUrl(id) {`

```text
// blob URL ของรูปที่อยู่ในแคช (ไม่มี = null)
```

- L30 `async function store(id, opt = {}) {`

```text
// โหลดรูปเข้าแคช (มีอยู่แล้ว = ไม่ขอ Drive เลย) คืน { ok, tries, status }
```

- L54 `async function refresh(id, opt = {}) {`

```text
// โหลดรูปนี้ใหม่จาก Drive ทับของเดิมในแคช (Admin สั่งเมื่อรูปมีปัญหา) — ถ้าโหลดใหม่ไม่สำเร็จ คืนรูปเดิมกลับเข้าแคช
```

- L61 `const u = objUrls.get(id); if (u) { objUrls.delete(id); setTimeout(() => URL.revokeObjectURL(u), 3000); }`

```text
// blob URL เดิมเลิกใช้ (เว้นนิดให้ภาพที่กำลังแสดงอยู่ไม่กระตุก)
```

- L64 `async function prune(ids) {`

```text
// ลบรูปที่ไม่ได้อยู่ในชุดปัจจุบัน (ไม่ให้แคชโตขึ้นเรื่อยๆ เมื่อเปลี่ยนโฟลเดอร์ Drive หรือเปลี่ยนห้อง)
```


## public/lobby.html

- L18 `.orb { position: fixed; border-radius: 50%; filter: blur(70px); opacity: .35; animation: drift 18s ease-in-out`

```text
/* พื้นหลังมีลูกแสงลอย */
```

- L25 `header { position: fixed; top: 0; left: 0; right: 0; text-align: center; padding-top: 3.2vh; z-index: 3; }`

```text
/* ชื่อเกม (บน) */
```

- L33 `.center { position: fixed; inset: 0; display: grid; place-items: center; z-index: 2; pointer-events: none; }`

```text
/* QR (กลาง) */
```

- L43 `footer { position: fixed; bottom: 0; left: 0; right: 0; display: grid; justify-items: center; gap: 1.4vh; padd`

```text
/* ล่าง: จำนวนทีม + ปุ่มเริ่ม */
```

- L47 `.count.prep { font-size: clamp(.8rem, 1.9vh, 1.2rem); color: #d6d0f5; transition: opacity .8s; }`

```text
/* ตัวนับการเตรียมรูปโจทย์ (แสดงอย่างเดียว) เล็กกว่าตัวนับผู้เล่น และจางหายไปเมื่อเตรียมครบโดยไม่มีรูปที่โหลดไม่ขึ้น */
```

- L54 `/* ชื่อทีมลอยรอบจอ */`

```text
/* Preview เป็นหน้าโชว์: ไม่มีปุ่ม ผู้จัดกด "เริ่มเกม" จากหน้า Admin */
```

- L56 `#field { position: fixed; inset: 0; z-index: 1; pointer-events: none; }`

```text
/* ชื่อทีมลอยรอบจอ */
```

- L73 `#go { position: fixed; inset: 0; z-index: 20; display: none; place-items: center; text-align: center; backgrou`

```text
/* ตอนกด "เริ่มเกม" (เดโม่) */
```

- L79 `#netbar { position: fixed; top: 1.2vh; left: 50%; transform: translateX(-50%); z-index: 40; background: #a0233`

```text
/* สถานะการเชื่อมต่อ (แสดงอย่างเดียว) */
```

- L112 `// รหัสห้องมาจาก URL ที่ Admin สร้างให้: /room/K7QM (ไม่มีรหัส = กลับไปหน้า Admin)`

```text
// หน้า Preview เป็นตัวโชว์อย่างเดียว: วาดตามสถานะที่เซิร์ฟเวอร์ส่งมา ไม่มีปุ่ม ไม่มีคำสั่งใด ๆ
```

- L113 `const ROOM = ((/^\/room\/([A-Za-z0-9]{4})/.exec(location.pathname) || [])[1] || '').toUpperCase();`

```text
// รหัสห้องมาจาก URL ที่ Admin สร้างให้: /room/K7QM (ไม่มีรหัส = กลับไปหน้า Admin)
```

- L119 `const teams = [];`

```text
// { label, el, online, devs, box }
```

- L121 `const joinUrl = location.origin + '/join/' + ROOM;   // ของจริงจะเป็นลิงก์เข้าเกมบนโดเมน Cloudflare`

```text
// ---------- QR ----------
```

- L122 `const joinUrl = location.origin + '/join/' + ROOM;`

```text
// ของจริงจะเป็นลิงก์เข้าเกมบนโดเมน Cloudflare
```

- L133 `function scaleFor(n) { return Math.max(0.5, Math.min(1, 1 - (n - 8) * 0.025)); }`

```text
// ---------- จำนวนทีม (ไม่จำกัด) ----------
```

- L135 `const rect = (el) => el.getBoundingClientRect();`

```text
// ---------- ชื่อทีมลอย: สุ่มตำแหน่ง ไม่ทับ QR / ชื่อเกม / ปุ่ม / ชื่อทีมอื่น ----------
```

- L141 `return [[document.querySelector('header'), 18], [$('qrwrap'), 52], [$('foot'), 18]].map(([el, m]) => inflate(r`

```text
// QR เว้นกว้างกว่าเพราะมีวงแสงขยายออกไปรอบๆ
```

- L189 `function paintDevs(t) {`

```text
// ป้ายจำนวนมือถือที่มุมชื่อทีม (ขึ้นเมื่อมีมากกว่า 1 เครื่อง; ไม่เปลี่ยนความกว้างของชื่อ จึงไม่ทับกับชื่ออื่น)
```

- L191 `t.el.classList.toggle('idle', FIXED && t.devs === 0);`

```text
// ทีมที่กำหนดไว้ล่วงหน้าแต่ยังไม่มีมือถือ: จางไว้
```

- L200 `let going = false;`

```text
// ---------- วาดตามสถานะจากเซิร์ฟเวอร์ ----------
```

- L203 `if (m.screen === 'game') {`

```text
// เกมเริ่มแล้ว (หรือเปิดหน้านี้ตอนเกมเล่นอยู่): ไปหน้าเกม
```

- L211 `teams.filter((t) => !names.includes(t.label)).forEach(removeChip);`

```text
// ถูก Admin เอาออก
```

- L220 `// โหลดรูปทุกรูปจาก Drive เข้าเครื่อง Preview เอง (Cache Storage ผ่าน imgcache.js) ตอนเริ่มเกมจะได้ไม่ต้องรอ`

```text
// ---------- เตรียมรูปโจทย์ล่วงหน้าระหว่างรอผู้เล่น ----------
```

- L221 `// ไม่เก็บสำเนาที่เซิร์ฟเวอร์ ไม่มีรูปสำรอง · รูปที่พลาดลองใหม่เฉพาะรูปนั้น (ไม่เกิน 2 ครั้ง) ถ้ายังไม่ขึ้นนับ`

```text
// โหลดรูปทุกรูปจาก Drive เข้าเครื่อง Preview เอง (Cache Storage ผ่าน imgcache.js) ตอนเริ่มเกมจะได้ไม่ต้องรอ
```

- L222 `const PREP_PAR = 4;                // โหลดพร้อมกันกี่รูป (ไม่ยิงรวดเดียวทั้งโฟลเดอร์)`

```text
// ไม่เก็บสำเนาที่เซิร์ฟเวอร์ ไม่มีรูปสำรอง · รูปที่พลาดลองใหม่เฉพาะรูปนั้น (ไม่เกิน 2 ครั้ง) ถ้ายังไม่ขึ้นนับแยกไว้ให้เห็น
```

- L223 `const PREP_PAR = 4;`

```text
// โหลดพร้อมกันกี่รูป (ไม่ยิงรวดเดียวทั้งโฟลเดอร์)
```

- L225 `function reportPrep(force) {`

```text
// บอกเซิร์ฟเวอร์ (ให้ Admin เห็นตัวนับ) ไม่ถี่เกินไป
```

- L245 `if (sig === prepSig) return;`

```text
// รายการรูปเหมือนเดิม: ไม่ต้องเริ่มใหม่ (Admin เปลี่ยนโฟลเดอร์ = รายการเปลี่ยน = เริ่มรอบใหม่)
```

- L252 `await ImgCache.prune(ids).catch(() => {});`

```text
// ทิ้งรูปของโฟลเดอร์/ห้องอื่นที่เคยเก็บไว้
```

- L256 `const r = await ImgCache.store(ids[next++]);`

```text
// อยู่ในเครื่องแล้ว = ไม่ขอ Drive · พลาด = ลองใหม่เฉพาะรูปนั้นตามจังหวะใน imgcache.js
```

- L265 `function closedScreen() {`

```text
// ผู้จัดปิดห้อง
```


## public/net.js

- L1 `// หน้าตา API เหมือน BroadcastChannel ที่ใช้ตอนทำเดโม่ (postMessage / onmessage / close) หน้าเว็บจึงแก้น้อยที่`

```text
// ตัวเชื่อมต่อกับห้องเกม (WebSocket → Durable Object ของห้อง) ใช้ร่วมกันทุกหน้า (Admin / Preview / ผู้เล่น)
```

- L2 `// - ส่ง "ping" ทุก 1.5 วินาที: เซิร์ฟเวอร์ตอบ "pong" เอง (ไม่ปลุกห้อง) และใช้ตัดสินว่าเครื่องนี้ยังออนไลน์`

```text
// หน้าตา API เหมือน BroadcastChannel ที่ใช้ตอนทำเดโม่ (postMessage / onmessage / close) หน้าเว็บจึงแก้น้อยที่สุด
```

- L3 `// - หลุดแล้วต่อใหม่เอง (หน่วงเพิ่มทีละนิด) · ต่อไม่ได้ → ถามเซิร์ฟเวอร์ว่าห้องยังอยู่ไหม / PIN หมดอายุไหม แล้`

```text
// - ส่ง "ping" ทุก 1.5 วินาที: เซิร์ฟเวอร์ตอบ "pong" เอง (ไม่ปลุกห้อง) และใช้ตัดสินว่าเครื่องนี้ยังออนไลน์
```

- L4 `// - เวลาในสถานะที่เซิร์ฟเวอร์ส่งมาเป็น "อีกกี่ ms" (…In) → แปลงเป็นเวลาของเครื่องนี้ (deadline, countAt, team`

```text
// - หลุดแล้วต่อใหม่เอง (หน่วงเพิ่มทีละนิด) · ต่อไม่ได้ → ถามเซิร์ฟเวอร์ว่าห้องยังอยู่ไหม / PIN หมดอายุไหม แล้วแจ้งหน้าเว็บ
```

- L5 `(() => {`

```text
// - เวลาในสถานะที่เซิร์ฟเวอร์ส่งมาเป็น "อีกกี่ ms" (…In) → แปลงเป็นเวลาของเครื่องนี้ (deadline, countAt, teams[].coolUntil) กันนาฬิกาเครื่องเพี้ยน
```

- L8 `const isFixture = (id) => /^fx\d+_testimg$/.test(id);`

```text
// รหัสรูปตัวอย่างของโหมดทดสอบ (เซิร์ฟเวอร์ที่เปิด DRIVE_FIXTURE=1 เท่านั้น)
```

- L23 `function open({ room, role, dev = '' }) {`

```text
/** open({ room, role: 'admin'|'preview'|'player', dev }) → { up, postMessage(m), close(), onmessage({data}), onstatus(up) } */
```

- L40 `if (m.t === 'roomfull') closed = true;`

```text
// ห้องเต็ม: ไม่ต้องต่อซ้ำ
```

- L52 `async function probe() {`

```text
// ต่อไม่ติด: ห้องถูกปิด/ไม่มีอยู่ หรือ (Admin) PIN หมดอายุ → บอกหน้าเว็บแล้วหยุดต่อ; นอกนั้น (เน็ตหลุด) ลองใหม่
```

- L61 `} catch {  }`

```text
/* เซิร์ฟเวอร์ถึงไม่ได้: ลองใหม่ */
```

- L64 `if (m.t === 'hello' || m.t === 'ping') return false;`

```text
// เดโม่ใช้ แต่ของจริงไม่ต้อง
```

- L72 `if (Date.now() - lastRx > STALE_MS) { try { ws.close(); } catch {} return; }`

```text
// เงียบเกินไป (เน็ตค้าง/เครื่องหลับ): ตัดแล้วต่อใหม่
```


## public/player.html

- L19 `.phone { height: 100dvh; display: flex; flex-direction: column; gap: 1.6dvh; padding: max(2dvh, env(safe-area-`

```text
/* บนจอใหญ่: แสดงเป็นกรอบมือถือ 390 กว้าง ให้เห็นหน้าตาจริง */
```

- L26 `.head { display: grid; gap: 1.2dvh; }`

```text
/* หัว: Team N + แถวคะแนน */
```

- L28 `.team { justify-self: stretch; text-align: center; background: var(--yellow); color: var(--ink); font-weight: `

```text
/* กว้างเท่าแถว Point */
```

- L34 `.pick { display: none; flex: 1; min-height: 0; width: 100%; flex-direction: column; gap: 1.4dvh; padding: 2.4d`

```text
/* แข่งทีม: เลือกทีมหลังสแกน QR (แทนโซนม่วงจนกว่าจะเข้าทีมแล้ว) */
```

- L53 `.zone { flex: 1; min-height: 0; width: 100%; border-radius: 30px; display: flex; flex-direction: column; align`

```text
/* โซนสีม่วงใหญ่ = กดเพื่อตอบ */
```

- L57 `.zone .ttl { font-size: clamp(1.7rem, 5.6dvh, 2.8rem); font-weight: 900; line-height: 1.15; text-wrap: balance`

```text
/* ตัดบรรทัดให้สมดุล ไม่ตัดกลางคำ/ไม่เหลือคำเดียวตกบรรทัด */
```

- L82 `.modal { position: absolute; inset: 0; z-index: 20; display: none; align-items: center; justify-content: cente`

```text
/* popup "กดตอบยังไม่ทัน" */
```

- L97 `.net { flex: none; background: rgba(160, 35, 52, .92); border: 1px solid rgba(255, 255, 255, .2); border-radiu`

```text
/* แถบเตือนหลุดการเชื่อมต่อ: กว้างเท่าแถว Point (อยู่ในแนวเดียวกัน) ดันเนื้อหาลง ไม่ทับป้ายทีม */
```

- L110 `<div class="pick" id="pick">`

```text
<!-- แข่งทีม: หลังสแกน QR เลือกว่าจะสร้างทีมใหม่ หรือเข้าทีมที่มีอยู่ (มือถือกี่เครื่องก็เข้าทีมเดียวกันได้) -->
```

- L119 `<form class="pick" id="nameBox" autocomplete="off">`

```text
<!-- แข่งเดี่ยว: หลังสแกน QR ต้องใส่ชื่อตัวเองเสมอ (เว้นว่าง = เตือน ไปต่อไม่ได้) -->
```

- L148 `const ROOM = ((/^\/join\/([A-Za-z0-9]+)/.exec(location.pathname) || [])[1] || new URLSearchParams(location.sea`

```text
// รหัสห้องมาจากลิงก์ใน QR: /join/K7QM
```

- L150 `const KEY = 'obs-quiz-team-' + ROOM;`

```text
// จำทีมของเครื่องนี้ไว้ในแท็บ (รีเฟรชแล้วกลับเข้าทีมเดิม)
```

- L154 `let lastBuzz = '', lastAuto = 0, wasRemoved = false;   // wasRemoved: ผู้จัดเอาเครื่องนี้ออกจากห้องรอ → ไม่ขอเ`

```text
// รูปแบบการแข่งมาจากห้อง (S.kind): solo = แข่งเดี่ยว, ไม่ใช่ = แข่งเป็นทีม
```

- L155 `let lastBuzz = '', lastAuto = 0, wasRemoved = false;`

```text
// wasRemoved: ผู้จัดเอาเครื่องนี้ออกจากห้องรอ → ไม่ขอเข้าเกมกลับเอง รอผู้เล่นแตะเอง
```

- L159 `// DEV = รหัสของมือถือเครื่องนี้ (แข่งทีม: ทีมเดียวมีหลายเครื่องได้ ใช้นับจำนวนเครื่องในทีม)`

```text
// ---------- เข้าร่วมทีม (สแกน QR) ----------
```

- L160 `const DEV = sessionStorage.getItem(KEY + '-dev') || (() => { const d = Math.random().toString(36).slice(2); se`

```text
// DEV = รหัสของมือถือเครื่องนี้ (แข่งทีม: ทีมเดียวมีหลายเครื่องได้ ใช้นับจำนวนเครื่องในทีม)
```

- L162 `function join(forget, how) {`

```text
// how: ไม่ระบุ = ขอทีมเดิม/รับทีมให้อัตโนมัติ (แข่งเดี่ยว) | { fresh: true } = สร้างทีมใหม่ | { pick: 'Team 2' } = เข้าทีมที่เลือก
```

- L169 `net.onstatus = (up) => { if (up && name) join(); render(); };`

```text
// ต่อ/ต่อใหม่ติด (รวมตอนรีเฟรชหน้า): ขอทีมเดิมกลับมา
```

- L177 `else if (m.t === 'roomfull' && !m.req) { roomFull = true; render(); }`

```text
// เครื่องเต็มทั้งห้อง: เข้าไม่ได้
```

- L179 `else if (m.t === 'full' && m.req === req) popup('ทีมนี้เต็มแล้ว', '${m.name} มีครบ ${m.max} เครื่องแล้ว กรุณาเ`

```text
// ระหว่างที่แตะเลือก มีเครื่องอื่นเข้าเต็มพอดี
```

- L180 `else if (m.t === 'buzzResult' && m.req === lastBuzz) {`

```text
// เฉพาะผลของการกดจากเครื่องนี้ (เพื่อนร่วมทีมกดไม่ทำให้เด้ง popup ที่เครื่องเรา)
```

- L188 `const canLateJoin = () => !!S && S.screen === 'game' && S.late !== false && S.phase !== 'end' && !S.teams.some`

```text
// เกมเริ่มแล้วแต่ Admin เปิดรับผู้เล่นเพิ่ม (และเกมยังไม่จบ): เครื่องที่ยังไม่อยู่ในเกมเข้าร่วมได้ด้วยวิธีเดียวกับตอนห้องรอ
```

- L191 `function compute() {`

```text
// ---------- แปลงสถานะเกม -> สิ่งที่โซนม่วงต้องแสดง ----------
```

- L206 `const joinedN = S.fixed ? S.teams.filter((t) => t.devs > 0).length : names.length;`

```text
// ทีมที่กำหนดไว้ล่วงหน้า: นับเฉพาะทีมที่มีคนเข้าแล้ว
```

- L209 `if (!me) {                                                   // ยังไม่อยู่ในเกม (สแกนเข้ามาหลังเกมเริ่ม)`

```text
// หน้าเกม
```

- L210 `if (!me) {`

```text
// ยังไม่อยู่ในเกม (สแกนเข้ามาหลังเกมเริ่ม)
```

- L211 `if (wasRemoved && canLateJoin()) return { k: 'removed', ico: '🚪', ttl: solo() ? 'คุณถูกนำออกจากห้อง' : 'ทีมขอ`

```text
// ผู้จัดเอาออกตอนห้องรอ: ไม่เข้าเกมกลับเองเงียบๆ
```

- L239 `function render() {`

```text
// ---------- วาด ----------
```

- L249 `$('team').parentElement.style.display = S && S.screen === 'game' && !closed && name && S.teams.some((t) => t.n`

```text
// แถบชื่อทีม + คะแนน (Point): ไม่แสดงจนกว่าเกมจะเริ่ม (ห้องรอ/เลือกทีม/ยังไม่เจอจอเกม = ซ่อน) และแสดงเฉพาะเครื่องที่อยู่ในเกมแล้ว
```

- L251 `const choosing = !!S && (S.screen === 'lobby' || canLateJoin()) && !name && !closed && net.up;`

```text
// ยังไม่ได้เข้าร่วม: แข่งทีมให้เลือกทีม / แข่งเดี่ยวให้ใส่ชื่อ
```

- L252 `const custom = solo() || !S || S.custom !== false;`

```text
// แข่งเดี่ยวตั้งชื่อเองเสมอ; แข่งทีมที่ Admin ปิดการตั้งชื่อเอง: ไม่มีช่องพิมพ์ชื่อ
```

- L253 `const autoJoin = choosing && solo() && !custom;`

```text
// แข่งเดี่ยวที่ระบบตั้งชื่อให้: ไม่ต้องทำอะไร เข้าห้องเลย
```

- L257 `const fx = !!S && S.fixed === true;`

```text
// Admin กำหนดจำนวนทีมไว้แล้ว: เลือกเข้าทีมที่มีอยู่เท่านั้น สร้างทีมใหม่ไม่ได้
```

- L264 `if (name && !wasRemoved && canLateJoin() && Date.now() - lastAuto > 1500) { lastAuto = Date.now(); join(); }`

```text
// เคยมีชื่อไว้ (จำจากรอบก่อน/รีเฟรช) แต่ยังไม่อยู่ในเกมที่กำลังเล่น: ขอเข้าด้วยชื่อเดิม (ถ้าห้องรับ) — ถ้าไม่สำเร็จ (เช่นทีมที่กำหนดไว้ไม่มีชื่อนี้) ก็แค่ลองซ้ำเบาๆ
```

- L276 `let pickSig = '';`

```text
// รายชื่อทีมที่เลือกเข้าได้ (วาดใหม่เฉพาะเมื่อรายชื่อเปลี่ยน ไม่ให้คลิกพลาด)
```

- L279 `const list = (S.teams || []).concat((S.slots || []).map((n) => ({ name: n, devs: 0 })));`

```text
// ตอนเกมเริ่มแล้ว: ทีมที่กำหนดไว้แต่ยังไม่อยู่ในเกม (slots) เลือกเข้าได้ด้วย
```

- L280 `const mx = S.max || 0;`

```text
// Admin จำกัดจำนวนเครื่องต่อทีม (0 = ไม่จำกัด)
```

- L281 `const isFull = (t) => !!mx && t.devs >= mx && t.name !== name;`

```text
// ทีมเต็ม (ทีมของเครื่องนี้เองไม่นับว่าเต็ม)
```

- L288 `const tn = b.dataset.t;`

```text
// กดทีมที่มีอยู่: ถามยืนยันก่อน ไม่เข้าทันที
```

- L293 `$('pkNew').onclick = () => {`

```text
// สร้างทีมใหม่: ถามยืนยันก่อนเหมือนการเข้าทีมที่มีอยู่
```

- L302 `if (!nick) { popup('กรุณาใส่ชื่อของคุณ', 'ต้องมีชื่อก่อนจึงจะเข้าร่วมเกมได้', '✍️'); return; }`

```text
// แข่งเดี่ยวบังคับใส่ชื่อ: เว้นว่างไปต่อไม่ได้
```

- L306 `function tick() {`

```text
// เลขนับถอยหลังและแถบเวลา (อัปเดตถี่)
```

- L315 `if (left <= -300) render();`

```text
// ล็อกหมดแล้ว กลับมากดได้
```

- L320 `// ป๊อปอัป: popup(หัวข้อ, ข้อความ, อีโมจิ) = มีปุ่ม ok ปุ่มเดียว · ใส่ onYes = ถามยืนยัน (ปุ่ม ยกเลิก / ยืนยัน`

```text
// ---------- กดโซนม่วง ----------
```

- L321 `let onYes = null;`

```text
// ป๊อปอัป: popup(หัวข้อ, ข้อความ, อีโมจิ) = มีปุ่ม ok ปุ่มเดียว · ใส่ onYes = ถามยืนยัน (ปุ่ม ยกเลิก / ยืนยัน)
```

- L323 `var info = null;                                       // null = ไม่ใช่ popup แจ้งข้อมูล · { sig: null (ยังไม่`

```text
// popup แจ้งว่า "ทีมอื่นได้สิทธิ์ไปแล้ว": เป็นแค่ข้อมูล ไม่ใช่สิ่งที่ผู้เล่นต้องตัดสินใจ → ปิดเองเมื่อข้อเปลี่ยน / ผู้ได้สิทธิ์เปลี่ยน / เปิดให้กดใหม่ (ไม่งั้นจะบังโซนกดของข้อถัดไป)
```

- L324 `var info = null;`

```text
// null = ไม่ใช่ popup แจ้งข้อมูล · { sig: null (ยังไม่จำสถานการณ์) | 'ข้อ|ทีมที่ได้สิทธิ์' }
```

- L329 `if (info.sig === null) { if (S.phase !== 'open') info.sig = infoSig(); return; }`

```text
// ผลกดมาถึงก่อนสถานะใหม่: รอสถานะที่มีผู้ได้สิทธิ์แล้วค่อยจำ
```


## src/auth.ts

- L1 `// ไม่มีที่เก็บเซสชันฝั่งเซิร์ฟเวอร์: คุกกี้บอกแค่ "หมดอายุเมื่อไหร่" และมีลายเซ็นยืนยัน`

```text
// เซสชัน Admin: คุกกี้ที่เซ็นด้วย HMAC-SHA256 (อายุ 1 ชั่วโมง) — PIN เดียวสำหรับทุกห้อง/ทุก Admin
```

- L2 `export const COOKIE = 'oq_admin';`

```text
// ไม่มีที่เก็บเซสชันฝั่งเซิร์ฟเวอร์: คุกกี้บอกแค่ "หมดอายุเมื่อไหร่" และมีลายเซ็นยืนยัน
```

- L20 `export async function checkPin(input: string, pin: string, secret: string): Promise<boolean> {`

```text
/** เทียบ PIN แบบไม่รั่วเวลา (เทียบ HMAC ของทั้งสองฝั่ง ไม่เทียบข้อความตรง ๆ) */
```


## src/drive.ts

- L1 `// ชื่อไฟล์ = เฉลย · ชื่อโฟลเดอร์ย่อย = หมวด · ใช้ทุกหมวดรวมเป็นชุดเดียว`

```text
// อ่านรายการรูปจากโฟลเดอร์ Google Drive (เฉพาะ "รายการไฟล์" — ไม่โหลด ไม่เก็บ ไม่ proxy ตัวรูป)
```

- L2 `//`

```text
// ชื่อไฟล์ = เฉลย · ชื่อโฟลเดอร์ย่อย = หมวด · ใช้ทุกหมวดรวมเป็นชุดเดียว
```

- L3 `// จุดสลับ: ทุกอย่างที่แตะ Drive อยู่ในไฟล์นี้ที่เดียว (ฟังก์ชัน listFolder)`

```text
//
```

- L4 `//   ตอนนี้อ่านหน้าแชร์สาธารณะ 'embeddedfolderview' (ไม่ใช่ API ทางการ Google เปลี่ยนเมื่อไหร่ก็พังได้)`

```text
// จุดสลับ: ทุกอย่างที่แตะ Drive อยู่ในไฟล์นี้ที่เดียว (ฟังก์ชัน listFolder)
```

- L5 `//   ถ้าจะใช้ Drive API key ทางการ: เขียน listFolder ใหม่ให้เรียก files.list (q="'<id>' in parents", fields=id`

```text
//   ตอนนี้อ่านหน้าแชร์สาธารณะ `embeddedfolderview` (ไม่ใช่ API ทางการ Google เปลี่ยนเมื่อไหร่ก็พังได้)
```

- L6 `import type { Env } from './env.ts';`

```text
//   ถ้าจะใช้ Drive API key ทางการ: เขียน listFolder ใหม่ให้เรียก files.list (q="'<id>' in parents", fields=id,name,mimeType) ด้วยคีย์จาก env ส่วนอื่นไม่ต้องแก้
```

- L15 `const MAX_SUBFOLDERS = 30;`

```text
// Worker แผนฟรีเรียกภายนอกได้ 50 ครั้งต่อคำขอ: 1 (ชั้นบน) + 30 (โฟลเดอร์ย่อย) ยังต่ำกว่าเพดาน
```

- L18 `export function folderIdOf(url: string): { id: string } | { error: 'notfolder' | 'file' } {`

```text
/** ดึงรหัสโฟลเดอร์จากลิงก์ Drive (หรือรหัสล้วน) */
```

- L29 `async function listFolder(id: string): Promise<Entry[] | null> {`

```text
/** รายการในโฟลเดอร์เดียว: null = เข้าไม่ได้ (ไม่ได้แชร์ / ไม่มีโฟลเดอร์นี้), throw = เครือข่ายมีปัญหา */
```

- L41 `const FIXTURE_CATS: Record<string, string[]> = { 'ของกินได้': ['กล้วย', 'มะม่วง', 'ส้ม', 'องุ่น'], 'สัตว์': ['`

```text
/** รายการตัวอย่างสำหรับพัฒนา/ทดสอบ (เปิดด้วย DRIVE_FIXTURE=1 เท่านั้น) ไม่แตะ Google */
```


## src/env.ts

- L8 `ADMIN_PIN: string;`

```text
/** PIN ของผู้จัดเกม (secret) — ใช้ PIN เดียวกันทุกห้อง/ทุก Admin */
```

- L10 `SESSION_SECRET: string;`

```text
/** กุญแจเซ็นคุกกี้เซสชัน Admin (secret) */
```

- L12 `DRIVE_FIXTURE?: string;`

```text
/** ตั้งเป็น "1" เฉพาะตอนพัฒนา/ทดสอบ: ใช้รายการรูปตัวอย่างแทนการอ่าน Google Drive จริง (ห้ามตั้งบน production) */
```

- L14 `ROOM_IDLE_MS?: string;`

```text
/** ทดสอบเท่านั้น: เปลี่ยนเวลาที่ห้องไม่มีการใช้งานแล้วถูกลบ (ms) ปกติ 24 ชั่วโมง */
```


## src/game.ts

- L1 `// ใช้กับ Durable Object: ฟังก์ชันที่รับ 'now' เป็นพารามิเตอร์ทั้งหมด และแก้ไขออบเจ็กต์ห้องตรง ๆ (ผู้เรียกเป็น`

```text
// ตรรกะเกม Obs Quiz แบบฟังก์ชันล้วน (ไม่มี I/O) — ย้ายมาจากเดโม่ (lobby.html + game.html)
```

- L2 `// เวลาทุกอย่างเก็บเป็น timestamp (ไม่ใช้ setTimeout) เพราะ Durable Object ที่หลับ (hibernate) จะลืมตัวจับเวลา`

```text
// ใช้กับ Durable Object: ฟังก์ชันที่รับ `now` เป็นพารามิเตอร์ทั้งหมด และแก้ไขออบเจ็กต์ห้องตรง ๆ (ผู้เรียกเป็นคนบันทึกลง storage)
```

- L3 `export type Kind = 'team' | 'solo';`

```text
// เวลาทุกอย่างเก็บเป็น timestamp (ไม่ใช้ setTimeout) เพราะ Durable Object ที่หลับ (hibernate) จะลืมตัวจับเวลาในหน่วยความจำ
```

- L10 `custom: boolean;`

```text
// ผู้เล่นตั้งชื่อทีมเองได้ไหม (แข่งเดี่ยวตั้งเองเสมอ)
```

- L11 `tn: number;`

```text
// จำนวนทีมที่กำหนดไว้ล่วงหน้า (ใช้เมื่อ custom = false และแข่งเป็นทีม)
```

- L12 `max: number;`

```text
// เครื่องสูงสุดต่อทีม (0 = ไม่จำกัด; แข่งเดี่ยวเป็น 0)
```

- L13 `late: boolean;`

```text
// รับผู้เล่นเข้าระหว่างเกมไหม
```

- L14 `sound: boolean;`

```text
// เสียงบนจอ Preview
```

- L15 `lockMs: number;`

```text
// เวลาล็อกทีมที่ตอบผิด
```

- L16 `driveId: string;`

```text
// รหัสโฟลเดอร์ Google Drive ของรูปโจทย์
```

- L18 `export interface PoolItem { id: string; answer: string; mode: string }`

```text
// id = รหัสไฟล์ใน Drive · answer = ชื่อไฟล์ (เฉลย) · mode = ชื่อโฟลเดอร์ย่อย (หมวด)
```

- L27 `seq: number;`

```text
// เลขที่แจกให้ Team N / Player N แล้ว (ลบแล้วเลขไม่ซ้ำ)
```

- L28 `order: number[];`

```text
// ลำดับรูป (ดัชนีใน pool) ที่สลับแล้วตอนเริ่มเกม
```

- L31 `active: number | null;`

```text
// ดัชนีทีมที่ได้สิทธิ์ตอบ
```

- L32 `deadline: number;`

```text
// ครบเวลาตอบ 5 วินาที
```

- L33 `phaseEnd: number;`

```text
// จบนับ 3-2-1 / จบป้ายผลตัดสิน
```

- L37 `lastActive: number;`

```text
// เวลาที่มีคนทำอะไรกับห้องล่าสุด (ห้องที่ไม่มีการใช้งาน 24 ชั่วโมงถูกลบเอง)
```

- L40 `export const COUNTDOWN_START_MS = 3000;`

```text
// นับ 3-2-1 ก่อนเริ่มเกม
```

- L41 `export const ANSWER_MS = 5000;`

```text
// เวลาตอบหลังได้สิทธิ์ (ตอบออกเสียง)
```

- L42 `export const FLASH_MS = 2400;`

```text
// ป้ายผลตัดสินก่อนขึ้นรูปถัดไป
```

- L47 `export const MAX_PLAYER_DEVICES = 200;`

```text
// มือถือผู้เล่นสูงสุดต่อห้อง
```

- L48 `export const ROOM_IDLE_MS = 24 * 60 * 60 * 1000;`

```text
// ห้องที่ไม่มีการใช้งานครบนี้ถูกลบ
```

- L49 `export const teamCap = (c: Config) => (c.kind === 'solo' ? MAX_PLAYER_DEVICES : MAX_TEAMS_CAP);`

```text
/** จำนวนทีมสูงสุดต่อห้อง: แข่งทีม 50 ทีม · แข่งเดี่ยวผู้เล่น 1 คน = 1 รายการ จึงเท่ากับจำนวนเครื่อง */
```

- L56 `export function sanitizeConfig(i: Partial<Config> & Record<string, unknown>): Config {`

```text
/** ตรวจ/จำกัดค่าตั้งห้องที่มาจากภายนอก (Admin) */
```

- L59 `const custom = kind === 'solo' ? true : i.custom === true;`

```text
// ค่าเริ่มต้น = ปิด (ผู้ใช้ตัดสินใจแล้ว)
```

- L84 `export const slots = (r: Room) => fixedNames(r).filter((n) => !has(r, n));`

```text
/** ทีมที่กำหนดไว้แต่ยังไม่อยู่ในเกม (เลือกเข้าได้ตอนเกมเริ่มแล้ว) */
```

- L86 `function fillFixed(r: Room) {`

```text
// ห้องรอที่กำหนดทีมไว้: Team 1…N ต้องมีครบเสมอ (ไม่มีเครื่องก็จางไว้)
```

- L92 `export const devCount = (_r: Room, t: Team, live: ReadonlySet<string>) => t.devs.filter((d) => live.has(d)).le`

```text
/** จำนวนเครื่องของทีมที่ใช้ตัดสินว่าเต็มไหม: นับเฉพาะเครื่องที่ยังเชื่อมต่ออยู่ (เครื่องที่หลุดไปแล้วไม่กินที่) */
```

- L94 `export const isOnline = (t: Team, live: ReadonlySet<string>) => (t.devs.length === 0 ? true : t.devs.some((d) `

```text
/** ทีมที่กำหนดไว้ล่วงหน้าและยังไม่มีเครื่องเลย ถือว่า "ไม่ออฟไลน์" (แสดงจาง ๆ) */
```

- L97 `export interface JoinMsg { name?: string; nick?: string; fresh?: boolean; dev?: string; hb?: boolean; req?: st`

```text
// ---------- เข้าร่วม ----------
```

- L101 `export function join(r: Room, m: JoinMsg, live: ReadonlySet<string>): JoinReply {`

```text
/** มือถือสแกน QR / เลือกทีม / รีเฟรชกลับเข้าทีมเดิม — ห้องรอและตอนเล่น (เข้าช้า) ใช้ฟังก์ชันเดียวกัน */
```

- L105 `if (t && cfg.max && dev && !t.devs.includes(dev) && devCount(r, t, live) >= cfg.max) {`

```text
// ทีมเต็ม: เครื่องใหม่เข้าไม่ได้ (เครื่องที่อยู่ในทีมแล้วกลับเข้ามาได้)
```

- L109 `if (m.hb) return null;`

```text
// สัญญาณ "ยังอยู่": ถ้าทีมถูกลบไปแล้วไม่สร้างกลับ
```

- L113 `if (m.name && fixedNames(r).includes(m.name)) label = m.name;`

```text
// ทีมที่กำหนดไว้ สร้างเพิ่มไม่ได้ (ห้องรอมี Team 1…N อยู่แล้ว; ตอนเล่น = ทีมที่ยังไม่ได้อยู่ในเกม)
```

- L115 `label = cleanName(m.name);`

```text
// รีเฟรช/กลับเข้าด้วยชื่อเดิม
```

- L118 `label = nk ? uniqueLabel(r, nk) : cfg.kind === 'solo' ? '' : freeLabel(r);`

```text
// แข่งเดี่ยวต้องมีชื่อเสมอ
```

- L123 `if (r.teams.length >= teamCap(cfg)) return { t: 'roomfull', req: m.req };`

```text
// ห้องเต็ม สร้างทีมเพิ่มไม่ได้
```

- L129 `r.teams.forEach((o) => { if (o !== t) o.devs = o.devs.filter((d) => d !== dev); });`

```text
// เครื่องย้ายไปอยู่ทีมนี้
```

- L135 `export type BuzzResult = 'ok' | 'late' | 'locked' | 'unknown' | 'paused';   // paused = ผู้จัดเกมหลุดอยู่ เกมห`

```text
// ---------- กดตอบ ----------
```

- L136 `export type BuzzResult = 'ok' | 'late' | 'locked' | 'unknown' | 'paused';`

```text
// paused = ผู้จัดเกมหลุดอยู่ เกมหยุดรอ (ตัดสินที่ห้อง room.ts)
```

- L140 `if (r.phase === 'answering' && r.active === i) return 'ok';`

```text
// เพื่อนร่วมทีมกดซ้ำ ไม่ถือว่าช้า
```

- L147 `function showQuestion(r: Room) { r.active = null; r.phase = 'open'; r.undone = false; r.flash = null; }`

```text
// ---------- เริ่ม / เดินเกม ----------
```

- L159 `r.teams = [...joined];`

```text
// ทีมที่กำหนดไว้แต่ไม่มีเครื่องเลย ไม่เข้าเกม (เข้าทีหลังได้ถ้า Admin เปิดรับ)
```

- L192 `t.lockTotal = r.cfg.lockMs;`

```text
// ค่าที่ใช้ตอนถูกล็อก (เปลี่ยนค่ากลางคันไม่กระทบทีมที่ล็อกอยู่)
```

- L212 `if (!sameQ) showQuestion(r);`

```text
// ย้อนกลับไปข้อเดิม (รูปขึ้นใหม่)
```

- L213 `if (l.kind === 'skip' && l.active === null) { r.active = null; r.phase = 'open'; }`

```text
// ข้ามตอนยังไม่มีใครกด → กลับไปรอกด
```

- L214 `else { r.active = l.active; r.phase = 'expired'; r.undone = true; }`

```text
// ถูก/ผิด/ข้ามตอนมีทีมตอบอยู่ → กลับไปรอตัดสินทีมนั้นใหม่
```

- L223 `if (r.screen !== 'lobby' || isFixed(r.cfg) || !r.teams[i]) return false;`

```text
// ทีมที่กำหนดไว้ลบไม่ได้
```

- L228 `export function tick(r: Room, now: number): boolean {`

```text
/** เวลาผ่านไป: ขยับเฟสที่ครบกำหนด (นับ 3-2-1 / หมดเวลาตอบ / จบป้ายผลตัดสิน) คืน true ถ้ามีอะไรเปลี่ยน */
```

- L239 `export function nextWake(r: Room): number | null {`

```text
/** ครั้งถัดไปที่ต้องปลุกห้อง (null = ไม่มีเวลารออยู่) */
```

- L246 `export type Cmd = { cmd: string; team?: number; sec?: number; on?: boolean; drive?: string };`

```text
// ---------- คำสั่ง Admin ----------
```

- L248 `export function command(r: Room, c: Cmd, now: number, rng: () => number = Math.random): boolean {`

```text
/** คืน true ถ้าคำสั่งมีผล (ใช้ตัดสินว่าต้องบันทึก/ประกาศสถานะไหม) คำสั่งที่เกี่ยวกับ Drive/ปิดห้อง/ลบ ฯลฯ ที่ต้อง I/O ให้ห้อง (room.ts) จัดการเอง */
```

- L266 `export type Role = 'admin' | 'preview' | 'player';`

```text
// ---------- สถานะที่ส่งให้ไคลเอนต์ ----------
```

- L269 `export function view(r: Room, role: Role, x: ViewExtra) {`

```text
/** เวลาส่งเป็น "อีกกี่มิลลิวินาที" (…In) เพื่อไม่ให้นาฬิกาเครื่องไคลเอนต์ที่เพี้ยนทำให้นับถอยหลังผิด; ไคลเอนต์แปลงเป็นเวลาในเครื่องตัวเอง (net.js) */
```

- L281 `imgs: role === 'preview' ? r.pool.map((p) => p.id) : undefined,`

```text
// Preview เตรียมรูปไว้ในเครื่องล่วงหน้า
```


## src/guard.ts

- L1 `export const MAX_FAILS = 5;`

```text
// กันเดา PIN: ผิด 5 ครั้งติดกัน (ต่อ 1 ที่อยู่ IP) ล็อกการล็อกอินจาก IP นั้น 15 นาที — ตรรกะล้วน ไม่มี I/O
```

- L11 `export function recordFail(a: Attempt | undefined, now: number): Attempt {`

```text
/** บันทึกการใส่ผิด 1 ครั้ง คืนสถานะใหม่ (ความพยายามเก่าเกินเวลาล็อกถือว่าหมดอายุ เริ่มนับใหม่) */
```


## src/index.ts

- L1 `import type { Env } from './env.ts';`

```text
// Worker: เสิร์ฟหน้าเว็บ (static assets) + API ล็อกอิน/สร้างห้อง/ตรวจ Drive + ส่งต่อ WebSocket เข้า Durable Object ของห้อง
```

- L11 `const CODE_CHARS = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';`

```text
// ไม่มี I O 0 1 กันอ่านสลับ
```

- L15 `async function ipKey(req: Request, secret: string): Promise<string> {`

```text
/** กุญแจนับครั้งที่ผิด: แฮชของ IP (ไม่เก็บ IP ตรง ๆ) */
```

- L24 `function fixtureImage(id: string): Response {`

```text
/** รูปตัวอย่างสำหรับทดสอบ (เฉพาะเมื่อ DRIVE_FIXTURE=1): SVG ที่เขียนชื่อรหัสรูปไว้ ไม่แตะ Google */
```

- L37 `if (p === '/api/login' && req.method === 'POST') {`

```text
// ---------- API ----------
```

- L43 `if (st.locked) return lockedReply(st.retryMs);`

```text
// ผิดครบ 5 ครั้ง: ล็อก 15 นาที (ไม่ตรวจ PIN แม้ใส่ถูก)
```

- L55 `if (p === '/api/drive-check' && req.method === 'POST') {`

```text
// ตรวจโฟลเดอร์ (ผู้จัดเท่านั้น: กันคนนอกใช้เซิร์ฟเวอร์เราไปเรียก Google)
```

- L62 `const ex = /^\/api\/rooms\/([A-Za-z0-9]{4})$/.exec(p);`

```text
// ห้องนี้ยังอยู่ไหม (มือถือ/จอที่ต่อ WebSocket ไม่ติดใช้ถามว่า "ห้องถูกปิดแล้ว" หรือแค่เน็ตหลุด)
```

- L83 `const ws = /^\/ws\/([A-Za-z0-9]{4})$/.exec(p);`

```text
// ---------- WebSocket: /ws/<CODE>?role=admin|preview|player&dev=… ----------
```

- L90 `headers.delete('X-Obs-Admin');`

```text
// กันไคลเอนต์ปลอมหัวข้อนี้เอง
```

- L99 `const page = (file: string) => env.ASSETS.fetch(new Request(new URL(file, url), req));`

```text
// ---------- หน้าเว็บ ----------
```


## src/loginguard.ts

- L1 `import { DurableObject } from 'cloudflare:workers';`

```text
// Durable Object ตัวเดียวทั้งระบบ เก็บจำนวนครั้งที่ใส่ PIN ผิดแยกตาม IP (เก็บเฉพาะค่าแฮชของ IP ไม่เก็บ IP ตรง ๆ)
```

- L14 `await this.ctx.storage.setAlarm(now + 15 * 60 * 1000 + 1000);`

```text
// เก็บกวาดรายการที่หมดอายุ
```


## src/room.ts

- L1 `// - WebSocket แบบ Hibernation: ตัวห้องหลับได้ระหว่างไม่มีใครทำอะไร ความจำหาย → ทุกอย่างที่สำคัญเก็บใน storage`

```text
// ห้องเกม 1 ห้อง = Durable Object 1 ตัว (ชื่อ = รหัสห้อง)
```

- L2 `// - เวลาทั้งหมดเก็บเป็น timestamp แล้วตรวจตอนมีข้อความเข้า (G.tick) + alarm เป็นตัวปลุกสำรอง ไม่ใช้ setTimeou`

```text
// - WebSocket แบบ Hibernation: ตัวห้องหลับได้ระหว่างไม่มีใครทำอะไร ความจำหาย → ทุกอย่างที่สำคัญเก็บใน storage
```

- L3 `// - ping/pong ของมือถือ/จอใช้ auto-response (ไม่ปลุกห้อง) ใช้ timestamp ของมันตัดสินว่า "ยังออนไลน์"`

```text
// - เวลาทั้งหมดเก็บเป็น timestamp แล้วตรวจตอนมีข้อความเข้า (G.tick) + alarm เป็นตัวปลุกสำรอง ไม่ใช้ setTimeout
```

- L4 `import { DurableObject } from 'cloudflare:workers';`

```text
// - ping/pong ของมือถือ/จอใช้ auto-response (ไม่ปลุกห้อง) ใช้ timestamp ของมันตัดสินว่า "ยังออนไลน์"
```

- L14 `export const PRESENCE_MS = 7000;`

```text
// ไม่ได้ยิน ping เกินนี้ = หลุด (มือถือ/จอส่งทุก 1.5 วินาที)
```

- L15 `const PRESENCE_TICK_MS = 4000;`

```text
// ตรวจ presence ทุกกี่ ms ขณะมีเครื่องเชื่อมอยู่ (ping ไม่ปลุกห้อง จึงต้องมี alarm คอยดู)
```

- L23 `private savedActive = 0;`

```text
// lastActive ที่บันทึกลง storage ล่าสุด (ไม่เขียนทุกข้อความ)
```

- L41 `private touch(now: number) {`

```text
/** มีคนใช้ห้องอยู่ (ต่อเข้ามา / ส่งข้อความ): ต่ออายุไม่ให้ถูกลบ — เขียนลง storage ไม่ถี่ (ทุก 10 นาที หรือพร้อมการบันทึกสถานะอื่น) */
```

- L47 `private async destroy() {`

```text
/** ปิดห้อง: บอกทุกเครื่อง ตัดการเชื่อมต่อ ลบข้อมูลทั้งหมด (ผู้จัดกดปิด / ห้องไม่มีการใช้งานครบกำหนด) */
```

- L50 `for (const s of this.ctx.getWebSockets()) { try { s.send(msg); s.close(1000, 'room closed'); } catch {  } }`

```text
/* ignore */
```

- L56 `async fetch(req: Request): Promise<Response> {`

```text
// ---------- HTTP จาก Worker ----------
```

- L65 `await this.rearm();`

```text
// ตั้งนาฬิกาลบห้องที่ไม่มีใครใช้
```

- L79 `if (role === 'player') {`

```text
// ห้องเต็ม: มือถือผู้เล่นสูงสุด 200 เครื่อง (เครื่องเดิมที่ต่อใหม่ไม่นับซ้ำ)
```

- L86 `await this.afterChange(false);`

```text
// ส่งสถานะให้ทุกคน (รวมเครื่องที่เพิ่งต่อ) และจัด alarm
```

- L92 `private fresh(ws: WebSocket, att: Att, now: number) {`

```text
// ---------- presence ----------
```

- L113 `private broadcast(now = Date.now(), only?: Role) {`

```text
/** ส่งสถานะล่าสุดให้ทุกเครื่อง (แต่ละบทบาทเห็นข้อมูลไม่เท่ากัน) */
```

- L121 `try { ws.send(msg); } catch {  }`

```text
/* เครื่องหลุดไปแล้ว */
```

- L127 `private async afterChange(persist: boolean, withPool = false) {`

```text
/** หลังสถานะเปลี่ยน: บันทึก (ถ้าต้อง) → ปลุกครั้งถัดไป → ประกาศ */
```

- L146 `if (now >= this.r.lastActive + this.idleMs) return this.destroy();`

```text
// ไม่มีการใช้งานครบ 24 ชั่วโมง: ลบห้อง
```

- L154 `async webSocketMessage(ws: WebSocket, data: string | ArrayBuffer) {`

```text
// ---------- ข้อความจากเครื่อง ----------
```

- L164 `const ticked = G.tick(r, now);`

```text
// เวลาที่ครบกำหนดแล้ว (หมดเวลาตอบ / ขึ้นรูปถัดไป) ต้องมีผลก่อนประมวลผลข้อความนี้
```

- L177 `const result: G.BuzzResult = r.screen === 'game' && !this.scan(now).adminUp ? 'paused' : G.buzz(r, att.name, n`

```text
// ผู้จัดเกมหลุดการเชื่อมต่อ: เกมหยุดรอ ไม่รับการกดตอบจนกว่า Admin จะกลับมา
```

- L187 `if (!this.r) return;`

```text
// ปิดห้องไปแล้ว
```

- L195 `if (cmd === 'reloadImg') {`

```text
// Admin สั่งให้จอ Preview โหลดรูปข้อนี้ใหม่ (ไม่เปลี่ยนสถานะเกม)
```

- L198 `for (const { ws, att } of this.scan(now).socks) if (att.role === 'preview') { try { ws.send(msg); } catch {  }`

```text
/* หลุดไปแล้ว */
```

- L201 `if (cmd === 'setDrive') {`

```text
// เปลี่ยนโฟลเดอร์รูปได้เฉพาะตอนอยู่ห้องรอ
```

- L204 `if (!this.r || this.r.screen !== 'lobby') return false;`

```text
// ระหว่างรอ Drive สถานะอาจเปลี่ยน
```

- L205 `if (!res.ok) { ws.send(JSON.stringify({ t: 'driveResult', ok: false, error: res.error })); this.broadcast(now,`

```text
// ส่งสถานะจริงกลับไปให้ Admin ยึดตามห้อง
```

- L217 `try { ws.close(); } catch {  }`

```text
/* ปิดไปแล้ว */
```

- L218 `if (this.r) await this.ctx.storage.setAlarm(Date.now() + 200);`

```text
// เครื่องที่ปิดไปจะยังอยู่ใน getWebSockets() จนกว่า handler นี้จบ → ประกาศหลังจบด้วยการตั้ง alarm เร็ว ๆ
```


## test/e2e.mjs

- L1 `// รัน: node test/e2e.mjs   (ต้องเปิดเซิร์ฟเวอร์ dev ไว้ก่อน)`

```text
// ทดสอบ end-to-end กับ `npm run dev` (127.0.0.1:8787, DRIVE_FIXTURE=1): ล็อกอิน → สร้างห้อง → ต่อ WebSocket หลายบทบาท → แย่งกดพร้อมกัน
```

- L2 `import assert from 'node:assert/strict';`

```text
// รัน: node test/e2e.mjs   (ต้องเปิดเซิร์ฟเวอร์ dev ไว้ก่อน)
```

- L16 `this.ping = setInterval(() => { if (this.ws.readyState === 1) this.ws.send('ping'); }, 1500);`

```text
// เหมือนหน้าเว็บจริง: ส่ง ping ทุก 1.5 วินาที (เซิร์ฟเวอร์ใช้ตัดสินว่ายังออนไลน์)
```

- L26 `let r = await http('/api/login', { method: 'POST', body: JSON.stringify({ pin: 'wrong' }) });`

```text
// ---------- ล็อกอิน ----------
```

- L39 `r = await http('/api/rooms', { method: 'POST', body: JSON.stringify({ drive: 'https://drive.google.com/drive/f`

```text
// ---------- ไม่มีคุกกี้ = สร้างห้อง/เข้า Admin ไม่ได้ ----------
```

- L44 `r = await http('/api/rooms', { method: 'POST', headers: { Cookie: cookie }, body: JSON.stringify({ drive: 'htt`

```text
// ---------- สร้างห้อง (โหมดทดสอบ: รายการรูปตัวอย่าง 12 รูป) ----------
```

- L60 `admin.send({ t: 'cmd', cmd: 'reloadImg' });`

```text
// ในห้องรอยังไม่มีรูปโจทย์: ต้องไม่ส่งต่อให้จอ Preview (เช็กที่ท้ายเกม)
```

- L62 `const N = 12;`

```text
// ---------- ผู้เล่นเข้าห้อง ----------
```

- L76 `admin.send({ t: 'cmd', cmd: 'start' });`

```text
// ---------- เริ่มเกม ----------
```

- L86 `players.forEach((p, i) => p.send({ t: 'buzz', req: 'b' + i }));`

```text
// ---------- แย่งกดพร้อมกัน: ต้องมีผู้ชนะ 1 คนเท่านั้น ----------
```

- L102 `const tA = Date.now();`

```text
// ---------- หมดเวลา 5 วินาที (ผ่าน alarm) → expired ----------
```

- L109 `admin.send({ t: 'cmd', cmd: 'accept' });`

```text
// ---------- ถูก → ป้ายผล → ขึ้นรูปถัดไปเอง (alarm) ----------
```

- L119 `players.forEach((p, i) => p.send({ t: 'buzz', req: 'c' + i }));`

```text
// ---------- ตอบผิด → ล็อกทีม ----------
```

- L130 `admin.send({ t: 'cmd', cmd: 'undo' });`

```text
// ย้อน
```

- L135 `const phaseBefore = admin.state.phase, idxBefore = admin.state.idx;`

```text
// ---------- Admin กด "โหลดรูปใหม่" → จอ Preview ได้รับคำสั่ง (ผู้เล่นไม่ได้รับ) สถานะเกมไม่เปลี่ยน ----------
```

- L147 `admin.close();`

```text
// ---------- Admin หลุด → เกมหยุดรอ (ไม่รับกดตอบ) → Admin กลับมา เล่นต่อได้ ----------
```

- L157 `players[5].close();`

```text
// ---------- presence: ปิดเครื่อง → ออฟไลน์ ----------
```

- L163 `const again = new Client(CODE, 'player', { dev: 'dev5' });`

```text
// ---------- รีเฟรชผู้เล่น: ต่อใหม่ด้วยชื่อเดิม ได้ทีมเดิม ----------
```

- L171 `admin.send({ t: 'cmd', cmd: 'closeRoom' });`

```text
// ---------- ปิดห้อง ----------
```

- L178 `r = await http('/api/rooms', { method: 'POST', headers: { Cookie: cookie }, body: JSON.stringify({ drive: 'abc`

```text
// ---------- ห้องเต็ม: มือถือสูงสุด 200 เครื่อง ----------
```

- L191 `const ip = '203.0.113.' + (1 + Math.floor(Math.random() * 250));`

```text
// ---------- ล็อกอินผิดครบ 5 ครั้ง → ล็อก 15 นาที (แยกตาม IP) ----------
```


## test/game.test.ts

- L6 `const seqRng = () => 0.999;`

```text
// ไม่สลับเลย (j = i ทุกรอบ) ลำดับรูป = 0,1,2,…
```

- L10 `function started(c: Partial<G.Config> = {}, n = 5) {`

```text
/** สร้างห้องเกมที่เริ่มแล้ว: ทีม A,B,C (ทีมละ 1 เครื่อง) เปิดรูปแรกแล้ว */
```

- L20 `const T = 10_000;`

```text
// เวลาอ้างอิงหลังเปิดรูปแรก
```

- L36 `assert.equal(G.join(r, { fresh: true, nick: 'x', dev: 'd1' }, none), null);`

```text
// สร้างใหม่ไม่ได้
```

- L37 `assert.equal(G.join(r, { name: 'Team 9', dev: 'd1' }, none), null);`

```text
// ชื่อที่ไม่มีในรายการ
```

- L40 `assert.equal(G.removeTeam(r, 0), false);`

```text
// ลบไม่ได้
```

- L47 `assert.equal((G.join(r, { fresh: true, nick: 'redb', dev: 'c' }, none) as { name: string }).name, 'redb 2');`

```text
// ซ้ำกับ Redb (ไม่สนตัวพิมพ์เล็กใหญ่)
```

- L51 `assert.equal(G.join(s, { fresh: true, dev: 'a' }, none), null);`

```text
// ไม่มีชื่อ = ไม่รับ
```

- L61 `G.join(r, { name: 'B', dev: 'd1' }, none);`

```text
// d1 ย้ายไปทีม B
```

- L73 `assert.equal(G.join(r, { name: 'A', dev: 'd3', hb: true }, on), null);`

```text
// heartbeat ที่เต็ม: เงียบ
```

- L74 `assert.equal((G.join(r, { name: 'A', dev: 'd1' }, on) as { t: string }).t, 'joined');`

```text
// เครื่องที่อยู่แล้วเข้าซ้ำได้
```

- L76 `assert.equal((G.join(r, { name: 'A', dev: 'd3' }, live('d1')) as { t: string }).t, 'joined');`

```text
// d2 หลุดไปแล้ว = มีที่ว่าง
```

- L87 `assert.equal(G.command(r, { cmd: 'start' }, 0), false);`

```text
// ยังไม่มีใคร
```

- L90 `assert.equal(G.command(e, { cmd: 'start' }, 0), false);`

```text
// ไม่มีรูป
```

- L96 `assert.equal((G.join(f, { name: 'Team 3', dev: 'd2' }, none) as { t: string }).t, 'joined');`

```text
// เข้าช้าได้
```

- L104 `G.startGame(r, 100, () => 0);`

```text
// rng=0 → ลำดับกลับด้านแบบ Fisher–Yates
```

- L118 `assert.equal(G.buzz(r, 'A', 10), 'late');`

```text
// ยังนับถอยหลัง
```

- L122 `assert.equal(G.buzz(r, 'B', T + 2), 'ok');`

```text
// ทีมเดียวกันกดซ้ำ
```

- L134 `assert.equal(G.buzz(r, 'B', T + 6000), 'late');`

```text
// หมดเวลาแล้วยังไม่เปิดให้คนอื่นกด
```

- L150 `assert.equal(r.teams[0].lockTotal, 15000);`

```text
// ทีมที่ถูกล็อกไปแล้วไม่กระทบ
```

- L182 `G.tick(r, T + 1 + G.FLASH_MS);`

```text
// ขึ้นข้อ 2 แล้ว
```

- L186 `assert.equal(G.canUndo(r), false);`

```text
// รอตัดสินใหม่
```

- L190 `assert.equal(r.teams[0].coolUntil, 0);`

```text
// ปลดล็อกคืน
```

- L192 `assert.ok(G.canUndo(r));`

```text
// ย้อนระหว่างป้ายผลตัดสินได้
```

- L201 `assert.equal(G.undo(s), false);`

```text
// มีคนกดข้อใหม่แล้ว ย้อนไม่ได้
```

- L225 `assert.deepEqual(f.teams.map((t) => [t.name, t.devs.length]), [['Team 1', 1], ['Team 2', 0], ['Team 3', 0]]);`

```text
// ทีมที่กำหนดไว้กลับมาครบ
```

- L240 `assert.equal(G.join(e, { fresh: true, nick: 'Z', dev: 'z' }, none), null);`

```text
// จบเกมแล้ว
```

- L283 `assert.equal((G.join(r, { name: 'T3', dev: 'd3b' }, none) as { t: string }).t, 'joined');`

```text
// เข้าทีมที่มีอยู่แล้วยังได้
```

