# Prompt สำหรับ Claude Code — สร้างเว็บ "GWNG Frontier · Bounty Office"

> ไฟล์นี้คือ prompt ฉบับเต็มสำหรับสร้างเว็บจัดการค่าหัวธีมคาวบอยแบบไฟล์เดียว (`index.html`) ให้เหมือนกับผลงานต้นแบบใน repo นี้
> วิธีใช้: เปิด Claude Code ในโฟลเดอร์ว่าง → เตรียมไฟล์รูปตามหัวข้อ 0 → คัดลอกทุกอย่างตั้งแต่หัวข้อ **"PROMPT เริ่มที่นี่"** ลงไปวางเป็นข้อความเดียว

---

## 0. สิ่งที่ต้องเตรียมก่อนวาง prompt

| ไฟล์ | รายละเอียด |
|---|---|
| `assets/gwng-logo-src.png` | โลโก้ GWNG (ดาวชมพู + ตัวอักษร GWNG/GENWEB NEXTGEN CONTEST 2026 สีขาว) พื้นหลังโปร่งใส ขนาดใดก็ได้ |
| `assets/gwng-mascot-src.png` | มาสคอตวัวคาวบอยขี่ม้าถือแล็ปท็อปพร้อมป้าย GWNG พื้นหลังโปร่งใส |
| Python 3 + Pillow, Node + Playwright | ใช้แปลงรูปและทดสอบ (Claude Code ติดตั้งเองได้) |

---

# PROMPT เริ่มที่นี่

คุณคือ senior front-end engineer + product designer จงสร้างเว็บแอป **"GWNG Frontier · Bounty Office"** — ระบบจัดการค่าหัวธีมคาวบอยตะวันตก สำหรับงานประกวด **GenWeb NextGen Contest 2026** ตามสเปกด้านล่างนี้ **ให้ครบทุกข้อ** แล้วทดสอบตามหัวข้อ 14 ก่อนส่งงาน

## 1. ผลลัพธ์ที่ต้องได้

- **ไฟล์เดียว** `index.html` ที่ root: HTML + CSS + JavaScript อยู่ข้างในทั้งหมด เปิดด้วยการดับเบิลคลิกได้เลย ไม่ต้องมี server หรือ build ตอนใช้งาน
- **Vanilla JS** เท่านั้น (ห้าม React/Vue/framework/CDN script) — ภายนอกอนุญาตเฉพาะ Google Fonts
- รูปทั้งหมด (โลโก้, ดาว favicon, มาสคอต) **ฝังเป็น base64 data URI แบบ WebP** — ใส่แต่ละรูปเป็นค่าคงที่ JS ครั้งเดียว (`LOGO`, `MASCOT`) แล้วอ้างจากตัวแปร ห้ามฝังซ้ำ
- ขนาดไฟล์รวมประมาณ ≤ 420 KB
- เก็บข้อมูลใน `localStorage` key `gwng-frontier-v1` (ทุกการอ่าน/เขียนต้องอยู่ใน `try/catch`)
- ภาษา UI: **ไทยเป็นหลัก** หัวข้อใหญ่/คำแนวตะวันตกเป็นอังกฤษ (WANTED, REWARD, DEAD OR ALIVE, Most Wanted…) เงินแสดงเป็น `$12,500`
- ระหว่างพัฒนาให้เขียนแยกไฟล์ใน `src/` แล้วรวมด้วยสคริปต์ `build.py` (หัวข้อ 13) ส่งมอบทั้ง `index.html`, `src/`, `build.py`, `assets/`, `README.md`

## 2. หลักการออกแบบ (ห้ามละเมิด)

1. **Wild West meets NextGen**: ไม้, กระดาษเก่า, หนังเย็บด้าย, ทองเหลือง + สีชมพูแบรนด์ GWNG เป็นสีสดสีเดียว
2. **จำกัดจานสี**: ครีม/กระดาษ · น้ำตาลไม้ · ทองเหลือง/ทอง · ชมพู GWNG (+ แดงสนิม/เขียว sage สำหรับสถานะเท่านั้น) **ห้าม**ใช้หลายสีแข่งกัน, ห้ามไล่สีรุ้ง, ห้ามเรืองแสงนีออนทั่วหน้า, ห้าม gradient ม่วง-น้ำเงินแบบ "AI", ห้ามการ์ดแบบเส้นซ้ายสี, **ห้าม emoji ทุกที่**
3. **กระดาษคือพระเอก**: ผู้ร้ายทุกคนคือโปสเตอร์ WANTED บนผนังไม้ ข้อมูลอยู่บนกระดาษ เมนูอยู่บนไม้
4. **สถานะคือตราประทับยาง** (CAPTURED/DECEASED/ESCAPED/PARDONED/ON THE HUNT/DELIVERED) ไม่ใช้การเปลี่ยนสีทั้งการ์ด
5. **Accessibility**: semantic HTML, `<button>`/`<a>` จริง, `aria-label` ทุกปุ่มไอคอน, focus ring ชัด, modal มี focus trap + Esc, toast ใช้ `aria-live`, คอนทราสต์ตัวอักษร ≥ 4.5:1 ทั้งสองธีม, ทุก animation ปิดเมื่อ `prefers-reduced-motion: reduce`
6. **ความปลอดภัย**: ทุกข้อความจากผู้ใช้ต้องผ่าน `esc()` ก่อนใส่ HTML (ทดสอบด้วยชื่อ `<script>alert(1)</script>`)
7. **Responsive**: ไม่มี horizontal scroll ที่ 390px, มือถือใช้ bottom nav

## 3. ฟอนต์ (Google Fonts)

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Rye&family=Special+Elite&family=IBM+Plex+Sans+Thai:wght@300;400;500;600&display=swap">
```

| ตัวแปร | ฟอนต์ | ใช้กับ |
|---|---|---|
| `--font-display` | `Rye, "Special Elite", Georgia, serif` | WANTED, หัวข้ออังกฤษ, ตัวเลขเงิน, ยศ |
| `--font-type` | `"Special Elite", "Courier New", monospace` | eyebrow, timestamp, ID, ตัวเลขในตาราง, โทรเลข |
| `--font-thai-head` / `--font-body` | `"IBM Plex Sans Thai", system-ui, sans-serif` | ภาษาไทยทั้งหมด (minimal) น้ำหนัก 400/500/600 |

## 4. Design tokens (CSS custom properties)

ตั้งธีมด้วย `<html data-theme="day|night">` ค่าเริ่มต้นตาม `prefers-color-scheme` ของเครื่อง แล้วจำค่าที่ผู้ใช้เลือก

### 4.1 สี — ธีมกลางวัน `:root, [data-theme="day"]`

```css
--surface-100:#efdcb6; --surface-200:#e4cb98; --surface-300:#d6b67a;
--paper:#f6e8c8; --paper-edge:#b98a4a; --ink:#2b1a0e; --ink-muted:#5c4329;
--poster-ink:#2b1a0e; --poster-ink-muted:#5c4329;
--wood-900:#1f130a; --wood-700:#3b2414; --wood-500:#5a3a20; --on-wood:#f6e8c8; --on-wood-muted:#cdb48a;
--gwng-pink:#ec4899; --gwng-pink-soft:#f9a8d4;
--action:#be185d; --action-hover:#9d174d; --on-action:#fff6fa;
--rust:#a3301f; --on-rust:#fff3ea; --brass:#c9973a; --brass-ink:#7a5514;
--sage:#46602f; --dust:#7c6a58; --danger-1:#6f7f4a; --danger-3:#c47d1a; --danger-5:var(--rust);
--hairline:#b8955f; --focus:#be185d;
--accent:#d9822b;            /* สีเน้นเดียวของ stat tile / panel */
--bg-grad:linear-gradient(170deg,#f8eedf 0%,#f3e2c7 38%,#efd6b9 70%,#ecd3bd 100%);
--bg-tint:radial-gradient(1000px 560px at 85% -10%,rgba(236,140,100,.20),transparent 70%),
          radial-gradient(900px 600px at 0% 110%,rgba(201,151,58,.14),transparent 70%);
--grad-flow:linear-gradient(90deg,#c9973a,#e0a24a,#ec4899,#e0a24a,#c9973a);
```

### 4.2 สี — ธีมกลางคืน "ตะเกียง" `[data-theme="night"]`

```css
--surface-100:#17151f; --surface-200:#211e2c; --surface-300:#2d2939;
--paper:#dcc596; --paper-edge:#8a6230; --ink:#f3e6cb; --ink-muted:#bcab8c; --poster-ink-muted:#4a3420;
--wood-900:#0e0c14; --wood-700:#1f1b2a; --wood-500:#2f2a3e; --on-wood:#f3e6cb; --on-wood-muted:#a99cbc;
--action:#f472b6; --action-hover:#f9a8d4; --on-action:#2a0716;
--rust:#e8644f; --on-rust:#2a0a05; --brass:#e0b35a; --brass-ink:#e0b35a;
--sage:#a3c487; --dust:#8c84a0; --danger-1:#9fb97b; --danger-3:#e3a54a;
--hairline:#3d3850; --focus:#f472b6; --accent:#e8a24f;
--bg-grad:linear-gradient(170deg,#1b1820 0%,#211b26 42%,#291f27 75%,#2b2224 100%);
--bg-tint:radial-gradient(1000px 560px at 85% -10%,rgba(232,140,100,.12),transparent 70%),
          radial-gradient(900px 600px at 0% 110%,rgba(224,179,90,.08),transparent 70%);
--grad-flow:linear-gradient(90deg,#e0b35a,#e8a24f,#f472b6,#e8a24f,#e0b35a);
```

กระดาษโปสเตอร์ใช้ `--poster-ink` (#2b1a0e) เสมอ ไม่เปลี่ยนตามธีม (กลางคืน = กระดาษต้องแสงตะเกียง)

### 4.3 อื่น ๆ

```css
--space-1:4px; --space-2:8px; --space-3:12px; --space-4:16px; --space-6:24px; --space-8:32px; --space-12:48px;
--radius-paper:2px; --radius-leather:8px; --radius-panel:14px; --radius-round:999px;
--shadow-pin:0 2px 0 rgba(0,0,0,.35),0 10px 18px -6px rgba(20,10,4,.55);
--shadow-lift:0 4px 0 rgba(0,0,0,.25),0 30px 40px -14px rgba(20,10,4,.7);
--shadow-burn:inset 0 0 0 1px rgba(120,70,20,.35),inset 0 0 38px rgba(120,70,20,.38);
--shadow-panel:0 1px 0 rgba(255,255,255,.25) inset,0 8px 24px -12px rgba(20,10,4,.45);
--shadow-glow:0 0 0 1px rgba(236,72,153,.55),0 0 24px rgba(236,72,153,.45);   /* ใช้น้อยมาก */
--ease-out:cubic-bezier(.2,.9,.3,1); --ease-spring:cubic-bezier(.2,1.4,.4,1);
```

### 4.4 พื้นผิว (CSS ล้วน ห้ามใช้ไฟล์รูป texture)

- `body`: `background: var(--bg-tint), var(--bg-grad); background-attachment: fixed;` (ไล่เฉดนุ่ม ไม่เคลื่อนไหว) กลางคืนเพิ่มดาว 4–5 จุดด้วย `radial-gradient(1px 1px at x% y%, rgba(255,255,255,.6), transparent)`
- `body::before`: grain ทั้งจอด้วย SVG `feTurbulence` (data URI) opacity .35 (กลางคืน .18)
- `body::after`: แสงตะเกียงตามเมาส์ `radial-gradient(420px at var(--cx) var(--cy), var(--lantern), transparent)` — `--lantern` = โปร่งใสตอนกลางวัน, `rgba(255,190,110,.10)` ตอนกลางคืน
- `.paper`: สี `--paper` + vignette radial + noise SVG + `--shadow-burn`
- `.wood`: ลายไม้ `repeating-linear-gradient` แนวนอน 46px + เส้นละเอียดแนวตั้ง
- `.wall`: ผนังกระดานไม้ (ไล่ `--wood-500 → --wood-700 → --wood-900`) + เส้นแบ่งแผ่นไม้ทุก 140px + spotlight ตามเมาส์ (`--sx`, `--sy`)

## 5. สถาปัตยกรรมโค้ด

ห่อทั้งหมดใน IIFE `(() => { 'use strict'; const LOGO='data:…'; const MASCOT='data:…'; … })();` เรียงโมดูลตามนี้:

| ไฟล์ใน `src/` | เนื้อหา |
|---|---|
| `core.js` | utils (`$`, `$$`, `esc`, `uid`, `money`, `fmtDate`, `fmtTime`, `ago`, `hash` FNV-1a, `clamp`, `reduceMotion`), ไอคอน SVG `I`, `TUMBLE`, `MAN`, ค่าคงที่ domain, `seed()`, store (`loadState`, `validState`, `save` debounce 120ms), derived (`purse`, `liability`, `paidOut`, `hunterStats`, `addLog`, `addTx`, `expireWarrants`) |
| `fx.js` | `Snd` (WebAudio), `Ambient` (ฝุ่น/หิ่งห้อย canvas), `Burst` (เหรียญ/ฝุ่น/หมวก canvas), `sparks`, `bigStamp`, `tumbleweed`, `countUp`, `toast`, `openModal`/`confirmModal`, `loadImg`, `resizeImage`, `download`, `silhouette`, `photoHTML`, `renderPosterCanvas` |
| `views.js` | `UI` state, `NAV`, ชิ้นส่วน (`posterHTML`, `dangerHTML`, `statusHTML`, `stampHTML`, `stat`, `avatar`, `rankHTML`, `thumb`), `renderChrome`, router `route()`, `commit()`, `VIEWS.board/outlaw/map/hunters/ledger/office/settings` |
| `actions.js` | ฟอร์มและ dialog ทั้งหมด, `duel`, `palette`, `tour`, `splash`, `setRole`, `setTheme`, `toggleSetting`, import/export, ตาราง dispatcher `A`, `boot()` |
| `styles.css` | tokens + ทุก component |
| `vivid.css` | ชั้นสีพระอาทิตย์ตก/ปรับจานสี + landing + hero + responsive overrides (โหลดหลัง styles.css) |
| `template.html` | โครงหน้า + placeholder `__CSS__`, `__JS__`, `__LOGO__`, `__MASCOT__`, `__FAV__` |

**Router**: hash-based `#/board` (ค่าเริ่ม), `#/outlaw/:id`, `#/map`, `#/hunters`, `#/ledger`, `#/office`, `#/settings` — เปลี่ยนหน้าแล้วเล่น animation `page-in` (fade+เลื่อนขึ้น 14px, 0.5s) เฉพาะเมื่อ route เปลี่ยนจริง, scroll ขึ้นบนสุด, ตั้ง `document.title` เป็น `<ชื่อหน้า> · GWNG Frontier`

**Event delegation**: ทุกปุ่มใช้ `data-action="<name>"` + `data-id`/`data-v`/`data-t`/`data-k` ตัวดักคลิกเดียวที่ `document` เรียก `A[name](dataset, el, e)` แถว `<tr data-href>` คลิกแล้วไปหน้านั้น

**`commit()`** = `save()` → `renderChrome()` → `route()` → เล่น animation `bump` ที่ตัวเลขคลังเงิน

### 5.1 โครงหน้า (`template.html`)

```
<div class="sky" hidden>            (ไม่ใช้แล้ว ซ่อนไว้)
<canvas id="fx-canvas">             ฝุ่น/หิ่งห้อย (fixed, z 2)
<div class="app">
  <a class="sr-only" href="#view">ข้ามไปยังเนื้อหา</a>
  <header class="hdr wood">  โลโก้ | nav#nav | ปุ่มธีม · เสียง · ทัวร์ · ตั้งค่า | role switch #role | #purse
  <main class="view" id="view">
  <nav class="bnav wood" id="bnav">  (มือถือ)
  <button class="fab" id="fab">      (มือถือ, ออกหมายจับ)
</div>
<div id="modal-root"> <div class="toasts" id="toasts" aria-live="polite">
<canvas id="burst-canvas"> (z 120) <div class="print-sheet" id="print-sheet">
```

### 5.2 ไอคอน (SVG 24×24, stroke 1.75, round caps — วาดเอง ห้ามใช้ไลบรารี)

ต้องมี: `board, map, hat, ledger, office, cog, plus, search, x, check, trash, edit, coin, rope, star(ดาวนายอำเภอ), print, image, eye, alert, gun, pin, bell, sun, moon, help, back, upload, download, sound, mute, sparkle, target, user, clock`
ตัวอย่าง path: `board` = `<rect x="3" y="4" width="18" height="16" rx="1"/><path d="M7 8h4v5H7zM14 8h3M14 11h3M7 16h10"/>`, `hat` = `<path d="M2 15c3 3 17 3 20 0"/><path d="M6 15.5c0-5 1.5-9 3.5-9 1 0 1.5 1 2.5 1s1.5-1 2.5-1c2 0 3.5 4 3.5 9"/>`, `star` = `<path d="M12 2.5l2.6 5.6 6.1.6-4.6 4.1 1.3 6-5.4-3.1-5.4 3.1 1.3-6L3.3 8.7l6.1-.6z"/><circle cx="12" cy="12" r="1.4"/>`
นอกจากนี้: `TUMBLE` (ต้นหญ้ากลิ้ง วงกลมเส้นประ + เส้นโค้งพันกัน viewBox 100) และ `MAN(fill)` (เงาคาวบอยถือปืน viewBox 70×130: หมวก, หัว r9, ลำตัว+ขา, แขนยื่นปืน)

**เงาผู้ร้าย (กรณีไม่มีรูป)** viewBox 100×100: พื้นจาก `['#c9ad78','#bfa06a','#d1b57e','#c4a571','#cdb083']`, หมวก `M20 38c4-2 56-2 60 0-2-4-8-6-12-6-1-10-6-16-18-16S33 22 32 32c-4 0-10 2-12 6z`, หัว `ellipse 50,52 rx15 ry17`, ตัว `M14 100c2-20 16-30 36-30s34 10 36 30z`, ผ้าพันคอ `M36 56h28v10c-4 4-24 4-28 0z` สีจาก `['#a3301f','#46602f','#c47d1a','#5a3a20','#3f5f7a','#7c6a58']` — เลือกด้วย `hash(id) % n`

## 6. Data model

```ts
Outlaw {
  id, name /*ไทย*/, alias /*อังกฤษ*/, gangId|null, danger 1..5, reward number,
  status 'wanted'|'hunted'|'delivered'|'captured'|'dead'|'escaped'|'pardoned',
  crimes string[], aliveOnly bool, photo dataURL|null, description,
  traits {height, mark, horse}, lastSeen {territoryId, at},
  assignedHunterId|null, capturedBy|null, deliveredAlive?: bool,
  createdAt, updatedAt, closedAt|null, expiresAt|null, duelWon bool
}
Hunter { id, name, th, color, specialty, active, bonusRep, joined }
Gang { id, name, color }
Sighting { id, outlawId, territoryId, reporter, note, credibility 1..3, at, verified }
Transaction { id, type 'post'|'raise'|'payout'|'refund'|'fund', outlawId|null, hunterId|null, amount, at, note }
Log { id, at, actor /*UPPERCASE*/, detail, targetId|null }
State { v:1, start:150000, gangs, hunters, outlaws, tx, sightings, log,
        settings {role:'sheriff'|'hunter', hunterId, theme, sound:false, fx:true, boardView:'grid'|'table'} }
```

`validState(d)` = `d.v===1` + ทุก array ครบ + `typeof d.start==='number'` + มี `settings`

**สถานะ** (`STATUS`): wanted=ประกาศจับ (ไม่มีตรา), hunted=กำลังล่า (ON THE HUNT), delivered=รอยืนยัน (DELIVERED), captured=จับเป็นแล้ว (CAPTURED), dead=เสียชีวิต (DECEASED), escaped=หลบหนี (ESCAPED), pardoned=อภัยโทษ (PARDONED) — `OPEN = wanted|hunted|delivered`

**กติกาการเงิน**
- คลังเมือง `purse() = start + Σ(fund, refund) − Σ(post, raise)` (payout ไม่หักซ้ำ เพราะกันเงินไว้ตอนออกหมายแล้ว)
- ภาระคงค้าง `liability() = Σ reward ของคดีที่ OPEN`
- ออกหมาย → `post`, เพิ่มค่าหัว → `raise`, ลดค่าหัวตอนแก้ไข → `refund`, อภัยโทษ/หลบหนี/ลบคดีที่ยังเปิด/หมดอายุ → `refund`, ยืนยันการจับ → `payout` (มี hunterId), เติมงบ → `fund`
- ห้ามออกหมาย/เพิ่มค่าหัวเกินเงินในคลัง

**ชื่อเสียงและยศ**: `rep = Σ(danger×60 + (จับเป็น?40:0)) ของคดีที่นักล่าปิด + bonusRep` (แจ้งเบาะแส +10, ชนะดวล +30 ครั้งแรกต่อผู้ร้าย)
ยศ: GREENHORN มือใหม่ 0 · TRACKER นักแกะรอย 250 · GUNSLINGER มือปืน 500 · MARSHAL มาร์แชล 800 · LEGEND ตำนาน 1200
เหรียญ: First Blood (ปิดคดีแรก), Clean Catch (จับเป็น 5 ครั้ง), Big Game (ค่าหัว ≥ $10,000), Gang Buster (แก๊งเดียว 3 คน)

**ค่าหัวแนะนำ** `suggestReward(d,c) = max(100, round(520 × d^1.6 × (1 + 0.35×max(0,c−1)) / 100) × 100)`

**หมดอายุอัตโนมัติ**: ตอน boot ถ้า `status==='wanted' && expiresAt < now` → escaped + refund + log จาก actor `SYSTEM` + toast แจ้ง

## 7. ข้อมูลตัวอย่าง (seed) — วันที่สัมพัทธ์กับเวลาปัจจุบัน (`d(n,h)` = n วัน h ชม.ที่แล้ว)

**แก๊ง**: g1 Crimson Coyotes `#a3301f` · g2 Iron Rail Boys `#3f5f7a` · g3 Dust Devils `#c47d1a`

**เมือง** (พิกัดบนแผนที่ 900×600):
t1 NextGen Gulch (450,330 เมืองหลวง) · t2 Dusty Spur (260,380) · t3 Copper Creek (300,220) · t4 Iron Ridge (640,120) · t5 Coyote Mesa (760,470) · t6 Silver Hollow (150,120) · t7 Fort Ember (640,400) · t8 Tumbleweed Jct. (110,420) — แต่ละเมืองมีคำบรรยายไทยสั้น ๆ
ทางรถไฟ `RAIL = 'M40 420 L110 420 L260 380 L450 330 L640 400 L860 380'`

**นักล่า** (bonusRep): h1 Rosa “Lasso” Vega/โรซา เวกา `#9d174d` จับเป็น·บ่วงบาศ (360) · h2 Eli “Doc” Mason/อีไล เมสัน `#5a3a20` ยิงแม่น·ติดตามรอย (140) · h3 Hank Thorne/แฮงค์ ทอร์น `#46602f` สุนัขล่าเนื้อ (90) · h4 Mei Lin “Whisper”/เหมย หลิน `#3f5f7a` สายลับในเมือง (80) · h5 Bo “Ox” Callahan/โบ แคลลาแฮน `#7a5514` กำลังมหาศาล (30) · h6 Clementine Ash/เคลเมนไทน์ แอช `#7c6a58` ขี่ม้าเร็ว (40)

**ผู้ร้าย 15 คน**

| id | ชื่อ / ฉายา | แก๊ง | ★ | ค่าหัว | สถานะ | อื่น ๆ |
|---|---|---|---|---|---|---|
| o1 | ไซลัส โครว์ / The Crow | g1 | 5 | 12,500 | wanted | ปล้นรถไฟ·ปล้นธนาคาร·ขโมยม้า, ประกาศ 41 วันก่อน (ฐาน 8,000 + เพิ่ม 2,000 เมื่อ 24 วัน + 2,500 เมื่อ 6 วัน), พบที่ t2 3 ชม.ก่อน, รายละเอียด+รูปพรรณครบ (6 ฟุต 1 นิ้ว, แผลเป็นที่คิ้วซ้าย, ม้าดำ “Midnight”) |
| o2 | มาร์ธา คอลลินส์ / Black Mare | g2 | 5 | 9,800 | wanted | ปล้นรถม้า·ฆาตกรรม, t4 |
| o3 | ฮวน โดราโด / Dorado | g3 | 4 | 7,400 | delivered (h1) | aliveOnly, ปล้นรถม้า·ลักลอบขนทอง, t3 |
| o4 | จีโด้ ราเมเรซ / Two-Fingers | g3 | 2 | 2,800 | hunted (h3) | โกงไพ่·ขโมยม้า, t8 |
| o5 | เบลล์ แฮโลแรน / Bad Belle | g1 | 3 | 4,200 | wanted | ปลอมเงิน·โกงไพ่, **หมดอายุใน 3 วัน**, t2 |
| o6 | แจ็ค มอร์ลีย์ / Snake-Eye | g2 | 4 | 6,000 | captured by h1 (4 วันก่อน) | aliveOnly |
| o7 | ไวแอต โบนส์ / Bones | — | 3 | 3,300 | dead by h2 (8 วัน) | |
| o8 | ลู ฟินช์ / Lucky Lou | — | 1 | 1,500 | pardoned (12 วัน) | |
| o9 | อีซีเคียล สโตน / Preacher | g1 | 4 | 8,200 | hunted (h2) | ปล้นธนาคาร·วางเพลิง, t5 |
| o10 | รูบี้ แอชฟอร์ด / Red | — | 2 | 2,200 | wanted | ขโมยม้า, t7 |
| o11 | พีคอส พีท / Pecos Pete | g3 | 2 | 3,900 | escaped (17 วัน) | |
| o12 | เรย์ แรตเลอร์ / Rattler Ray | g2 | 3 | 5,200 | captured by h1 (31 วัน) | |
| o13 | คาร์ล แคคตัส / Cactus Carl | g3 | 3 | 5,600 | captured by h2 (20 วัน) | |
| o14 | วิกเตอร์ เวลเวต / Velvet Vic | — | 2 | 3,100 | captured by h4 (12 วัน) | |
| o15 | โม คิกเกอร์ / Mule-Kick Moe | — | 2 | 2,400 | captured by h3 (16 วัน) | |

สร้าง transaction ให้สอดคล้อง (post ทุกคดี, raise ของ o1, payout ของคดี captured/dead, refund ของ pardoned/escaped), **เบาะแส 7 รายการ** (2 รายการยังไม่ยืนยัน, 3 รายการภายใน 24 ชม.) และ **log ~12 บรรทัด** เช่น `ROSA VEGA — ส่งตัว DORADO — รอนายอำเภอยืนยัน` เพื่อให้กราฟ, อันดับ และฟีดมีข้อมูลตั้งแต่เปิดครั้งแรก ผลลัพธ์ที่ควรได้: คลังเหลือ ~$77,300, Rosa = MARSHAL (860), Eli = GUNSLINGER, Hank = TRACKER

## 8. สเปกแต่ละหน้า

### 8.1 Landing / Splash (แสดงครั้งแรกต่อ session — `sessionStorage['gwng-splash']`)
- fixed เต็มจอ z 200 พื้นหลัง **ท้องฟ้ายามโพล้เพล้** `linear-gradient(180deg,#140d26 0%,#2b1640 26%,#5a2350 48%,#a63e5c 66%,#e0705e 80%,#f4a46a 92%,#f6b77a 100%)`
- SVG ฉากหลัง viewBox 1600×900 `preserveAspectRatio="xMidYMax slice"`: ดาว 70 ดวงกะพริบ (ตำแหน่งจาก `hash`), แสงอาทิตย์ radial ขนาดใหญ่ + ดวงอาทิตย์ r150 ที่ (1120,700) ค่อย ๆ ขึ้น, ภูเขาโต๊ะ 2 ชั้น (`#5a2348` opacity .85, `#2c1030`), พื้น `#1c0a1f`, กระบองเพชร 2 ต้น
- เลย์เอาต์ **2 คอลัมน์** (max 1240px): ซ้าย = โลโก้ GWNG (300px) → เส้นทอง "PRESENTS" → `h1` "Frontier" (Rye 56–96px สีครีม เงาเข้ม) + บรรทัด "Bounty Office" สีทอง → คำบรรยาย "ระบบจัดการค่าหัวแห่งเมือง NextGen Gulch — ออกหมายจับ ล่าค่าหัว และดวลปืนกลางทะเลทราย" → ป้ายฟีเจอร์ 3 อัน (กระดานประกาศจับ / แผนที่ชายแดน / ดวลปืน พร้อมไอคอน) → ปุ่ม **เข้าสู่สำนักงาน** (primary) + **ทัวร์แนะนำ 5 ขั้น** (leather); ขวา = **มาสคอต** (กว้าง ≤640px, วิ่งเข้าจากขวา 1.1s แล้วลอยขึ้นลง 4.5s, เงาวงรีด้านล่างขยับตาม)
- องค์ประกอบโผล่ทีละส่วน (rise 0.8s หน่วง 0.5–1.15s) ข้อความล่างสุด "กด ENTER หรือคลิกที่ใดก็ได้เพื่อเข้าสู่ระบบ"
- คลิก/Enter/Esc/Space → จาง+ขยาย+เบลอหายไป (0.8s) แล้วปล่อยต้นหญ้ากลิ้ง 1 ครั้ง; ปุ่มทัวร์ → เริ่ม tour
- **มือถือ (≤860px): ไม่แสดงมาสคอต** คอลัมน์เดียวจัดกลาง โลโก้ 220px h1 52px, ภาพภูเขาอยู่เฉพาะ 34% ล่างของจอ, ซ่อนข้อความ ENTER

### 8.2 Header / Nav / Role / Purse
- `header.hdr.wood` sticky สูง ≥74px เส้นล่าง 3px `--grad-flow` เลื่อนไหลช้า (10s) — ใช้สีทอง/ชมพูเท่านั้น
- โลโก้สูง 44px (hover: ขยาย 1.04 เอียง −1°) · เมนู 5 รายการ (กระดานประกาศ/แผนที่/นักล่า/บัญชี/สำนักงาน) ไอคอนหมุนเด้งตอน hover, เส้นใต้ชมพูขยายจากซ้าย (active เต็ม)
- ปุ่มไอคอนวงกลม: สลับธีม (moon/sun), เสียง (sound/mute), ทัวร์ (?), ตั้งค่า (cog)
- **Role switch** แคปซูล 2 ปุ่ม "นายอำเภอ" / "นักล่า" มี pill สีทองเลื่อนไปตามปุ่มที่เลือก (spring 0.35s) ข้อความห้ามตัดบรรทัด
- **Purse**: นายอำเภอ = `TOWN PURSE` + คลังเงิน, นักล่า = `<ชื่อ> · EARNED` + รายได้ ตัวเลข Rye สีทองเหลือง เด้งเมื่อเปลี่ยน
- มือถือ: ซ่อน nav, purse, ปุ่มเสียง, ปุ่มทัวร์ → ใช้ bottom nav 5 ไอคอน + FAB ชมพู (เฉพาะนายอำเภอ)

### 8.3 กระดานประกาศ `#/board` (หน้าแรก)
1. **Hero แถบพระอาทิตย์ตก** (`.ph.hero`): radius 14, `linear-gradient(180deg,#ffd9a0,#ffb070 35%,#f4846b 65%,#de5f7a 88%,#b2416a)`, SVG ฉาก viewBox 1200×260 (`xMidYMax slice`): เมฆ 2 ก้อนลอยช้า, นก 2 ตัว, ภูเขาโต๊ะ 2 ชั้น (`#8f2d58` .7, `#4a1d3a`), พระอาทิตย์+รัศมี (ซ่อนบนเดสก์ท็อปเพราะมีมาสคอต)
   - ซ้าย: eyebrow "NextGen Gulch · Sheriff's bounty board · Est. 1886", `h1` **Most Wanted**, "กระดานประกาศจับ — N หมายจับ · ค้างจับ M", ปุ่ม **ค้นหาด่วน `Ctrl K`** (ghost บนพื้นขาวโปร่ง) + **ออกหมายจับ** (นายอำเภอ) หรือ **งานของฉัน (n)** (นักล่า)
   - ขวา: **มาสคอต** สูง 300px ชิดขวาล่าง ลอยขึ้นลง (≤1100px สูง 240px) — **มือถือซ่อนมาสคอต** และแสดงดวงอาทิตย์แทน
   - กลางคืน: ฟ้า `#151026 → #2a1a48 → #5c2358 → #a8406a` ภูเขาเข้มเกือบดำ ดวงอาทิตย์เป็นพระจันทร์สีครีม
2. **Stat tiles 4 ใบ** (grid auto-fit min 210px): ค้างจับ · ค่าหัวคงค้าง (เงิน, ภาระคลัง %) · นักล่าพร้อมงาน · เบาะแส 24 ชม. (n รายการรอตรวจสอบ) — การ์ดทุกใบสีเน้นเดียว `--accent` (แถบบน 3px + ไล่สีจาง 10%), ไอคอนมุมขวาบน, ตัวเลข Rye นับขึ้น 1.1s, hover ยก + แสงวาบทองพาดผ่าน + ไอคอนหมุน 360°
3. **Toolbar**: ช่องค้นหา (ไอคอนแว่น, placeholder "ค้นหาชื่อ ฉายา ข้อหา แก๊ง หรือเมือง… ( / )", debounce 140ms) · chip สถานะ ทั้งหมด/ประกาศจับ/กำลังล่า/ปิดคดี (+งานของฉัน สำหรับนักล่า) พร้อมตัวนับ · select แก๊ง (รวม "ไร้สังกัด") · select เรียง (ค่าหัวสูง→ต่ำ, ต่ำ→สูง, อันตรายที่สุด, ประกาศล่าสุด) · segmented โปสเตอร์/ตาราง — ค้นหาจาก name, alias, crimes, ชื่อแก๊ง, ชื่อเมือง; คดีเปิดขึ้นก่อนเสมอ
4. **ผนังไม้** `.wall.board` + **ธงราวสามเหลี่ยม** (SVG data URI repeat-x 200×46, สลับ ชมพู `#ec4899` / ทอง `#e3b45a`, แกว่งเบา ๆ 6s) แล้ว grid โปสเตอร์ `repeat(auto-fill,minmax(240px,1fr))` gap 36/28px
5. **Poster WANTED** (`a.poster.paper` ลิงก์ไปแฟ้ม): สีกระดาษสุ่มตาม hash จาก `['#f6e8c8','#f8e2cf','#efe7c8','#f5dcc9','#ece4c4','#f7e7bd']`, เอียง `((hash%50)/10−2.5)deg`, ตะปูทองเหลืองบนสุด, `BY ORDER OF THE SHERIFF`, **WANTED** Rye 44px, เส้นคู่, รูป 1:1 กรอบดำ 3px (sepia .55), ชื่อไทย 19px/600, “ฉายา”, `DEAD OR ALIVE`/`ALIVE ONLY` สีสนิม, `REWARD`, ค่าหัว Rye 32px, แถวล่าง ชื่อแก๊ง (หรือ LONE WOLF) + ดาวอันตราย 5 ดวง
   - ริบบิ้นชมพู **MOST WANTED** (top 3 ค่าหัวของ wanted/hunted) ที่มุมขวาบนของรูป
   - ตราประทับตามสถานะ: ขอบ double 4px หมุน −14°, ฟอนต์ Rye 26px, mask ลายหมึกด้วย feTurbulence, `mix-blend-mode:multiply`; CAPTURED แดงสนิม, DECEASED ดำ, ESCAPED/PARDONED เทา (รูปเป็นขาวดำ), ON THE HUNT ชมพู 18px หมุน 8°, DELIVERED เขียว
   - นักล่า: โปสเตอร์ที่ตัวเองรับงานมีขอบชมพู 3px
   - เข้าหน้าครั้งแรก: โปสเตอร์ร่วงลงทีละใบ (หน่วง 55ms × index)
6. **ตาราง** (มุมมองตาราง): รูปย่อ 40px, ผู้ร้าย, แก๊ง, สถานะ (จุดสี+ข้อความ; wanted กะพริบ), ดาว, พบล่าสุด+เวลาที่ผ่านมา, ค่าหัว (คลิกแถว = เปิดแฟ้ม)
7. ว่างเปล่า: ต้นหญ้ากลิ้งหมุน + "Nobody here, partner" + ปุ่มล้างตัวกรอง
8. Footer: คีย์ลัด + "GWNG FRONTIER · GENWEB NEXTGEN CONTEST 2026"
9. การกรอง/เรียงใช้ **FLIP animation** โปสเตอร์ที่ยังอยู่ไหลไปตำแหน่งใหม่ (0.55s spring)

### 8.4 แฟ้มผู้ร้าย `#/outlaw/:id`
- ลิงก์ "← กลับกระดานประกาศ" · ซ้าย: โปสเตอร์ใหญ่ 360px (WANTED 64px, ค่าหัว 48px, `#ID` + `EXPIRES DD MON`) · ขวา: eyebrow `Dossier #ID · แก๊ง`, ชื่อ 34px + ฉายา Rye, สถานะ+ดาว+อัปเดตเมื่อ
- **ปุ่มตามบทบาท/สถานะ** (ทุกกรณีมี **พิมพ์**, **PNG**, และ **แจ้งเบาะแส** ถ้าคดีเปิด):
  - นายอำเภอ: wanted/hunted → แก้ไข, เพิ่มค่าหัว; wanted → มอบหมายนักล่า; delivered → ส่งกลับไปล่าต่อ, **ยืนยันการจับกุม**; เปิดและไม่ใช่ delivered → อภัยโทษ, หลบหนี; ทุกสถานะ → ลบ
  - นักล่า: wanted → **รับงานล่า**; hunted และเป็นงานของตัวเอง → **ดวลปืน**, **ส่งตัวผู้ร้าย**
- แถบผู้รับงาน (avatar + "คุณรับงานนี้อยู่"/"กำลังถูกล่าโดย"/"ส่งตัวแล้ว รอนายอำเภอยืนยัน" + ป้าย "ชนะดวลแล้ว") หรือแถบปิดคดี ("จับเป็นโดย/วิสามัญโดย …, ปิดคดีวันที่ …, รับรางวัล $")
- Stat 3 ใบ: ค่าหัวปัจจุบัน (เพิ่มกี่ครั้ง +$), เบาะแส (ล่าสุดที่ไหน), หลบหนีมาแล้ว/ระยะเวลาคดี (หมดอายุใน n วัน — ≤7 วันขึ้นเตือน)
- 2 panel: **ประวัติและรูปพรรณ** (คำบรรยาย, dl ส่วนสูง/ตำหนิ/พาหนะ/พบล่าสุด, แท็กข้อหา) · **ประวัติค่าหัว** (กราฟขั้นบันได SVG 400×160 จาก tx post/raise, เส้นวาดตัวเอง 1.8s, จุดสุดท้ายชมพู พร้อมป้ายจำนวน)
- **เบาะแสจากชาวเมือง**: กระดาษโทรเลข แต่ละแถว = เวลา + `เมือง — ข้อความ · ผู้แจ้ง · ★` + `● NEW` (<24 ชม.) + ✓ หรือ (รอตรวจสอบ)

### 8.5 ฟอร์มออกหมายจับ / แก้ไข (modal กว้าง 1120px)
- eyebrow `FORM 7-A · WARRANT OF ARREST · NEXTGEN GULCH` (แก้ไข: `FORM 7-B · AMEND WARRANT #ID`)
- ฟิลด์ (grid 2 คอลัมน์): ชื่อผู้ร้าย* · ฉายา · แก๊ง (มี "ไร้สังกัด") · พบล่าสุดที่ · ข้อหา (chip toggle จาก CRIMES 10 รายการ + ช่องเพิ่มเอง Enter) · ระดับอันตราย (chip ★–★★★★★) · เงื่อนไข (Dead or alive / Alive only) · ค่าหัว* (number step 100 + "แนะนำ $X (อันตราย d × c ข้อหา) · ใช้ค่านี้") · หมดอายุ (date ค่าเริ่ม +45 วัน) · รูปพรรณ (textarea) · ส่วนสูง · ตำหนิ · รูปถ่าย (เลือกไฟล์/ลากวาง → crop กลางเป็นสี่เหลี่ยม 320px JPEG .82, ปุ่มลบรูป)
- คอลัมน์ขวา: **LIVE PREVIEW** โปสเตอร์อัปเดตทุกการพิมพ์ + กล่องเช็คคลัง "คลังเมือง $A → หลังกันเงิน $B ✓ เพียงพอ / ✗ ไม่พอ"
- Validation: ชื่อว่าง → "กรุณาใส่ชื่อ", ค่าหัว < 100 → "ค่าหัวต้องอย่างน้อย $100", เกินคลัง → "คลังเมืองไม่พอ — เติมงบในหน้าบัญชีก่อน" (ช่องสั่น + เสียง error)
- ปุ่ม: ยกเลิก / **ประทับตราและประกาศ** (แก้ไข: บันทึกการแก้ไข) · `Ctrl+Enter` = บันทึก
- บันทึกใหม่: ไปกระดาน → ตรายักษ์ "WANTED" สีชมพู → เลื่อนไปที่โปสเตอร์ใหม่แล้วไฮไลต์ 2.6s → toast

### 8.6 แผนที่ชายแดน `#/map`
- หัวข้อ "Frontier Map แผนที่ชายแดน" eyebrow "Territory of NextGen · surveyed 1885"
- กระดาษแผนที่ + SVG 900×600: กรอบคู่, แม่น้ำโค้ง (สีฟ้าหม่น + เส้นประไหล), ภูเขาสามเหลี่ยม 7 ลูก, กระบองเพชรเส้น, ราง (เส้นทึบ + หมอนประ + เส้นทองประวิ่ง), **รถไฟ** เคลื่อนตามรางด้วย `<animateMotion>` 26s พร้อมควันลอย, เข็มทิศแกว่งเบา ๆ, เมือง (จุด + ชื่อ Special Elite; เมืองหลวงจุดชมพู ชื่อ Rye) คลิกเลือกได้ (hover/selected จุดขยาย ชื่อเป็นสีชมพู), `SCALE · 1 INCH = 10 MILES`
- **หมุด** ผู้ร้ายที่เปิดคดีตามเมืองที่พบล่าสุด (หลายคนในเมืองเดียวเลื่อนห่าง 30px), สีตามอันตราย (≥4 `#a3301f`, 3 `#c47d1a`, ≤2 `#6f7f4a`), ร่วงลงทีละอัน, เบาะแส <24 ชม. มีวงชมพูเต้น, hover ขยาย + tooltip กระดาษ (ชื่อ, ฉายา, ค่าหัว, ดาว, SEEN …), คลิกไปแฟ้ม
- Panel ขวา: SELECTED TERRITORY ชื่อเมือง (Rye 28px) + คำบรรยาย + จำนวน, รายการผู้ร้ายในเมือง (hover เลื่อนขวา), เบาะแส 3 รายการล่าสุด, ปุ่ม **แจ้งเบาะแสที่นี่** · Legend สี
- ค่าเริ่มต้นเลือกเมืองที่มีผู้ร้ายมากที่สุด

### 8.7 ทำเนียบนักล่า `#/hunters`
- **Podium** 3 การ์ด (ลำดับ II · I · III สูง 315/350/290px) ด้านหน้ากระดาษ: เลขโรมันสีเหรียญ (เงิน `#8c9aa6` / ทอง `#d4a017` / ทองแดง `#b5652e`, ขอบบน 6px), avatar วงกลม initials สีประจำตัว กรอบทองเหลือง, ชื่อ, ป้ายยศ, "HOVER TO FLIP ↻" · **hover/focus พลิกการ์ด 3D** ด้านหลังเป็นไม้: ความถนัด, EARNED, CAPTURES, REPUTATION/ALIVE, เหรียญ 4 อัน
- **Leaderboard** ตาราง: #, นักล่า (avatar), ยศ, ความถนัด, งานค้าง, จับได้, ชื่อเสียง, รายได้
- **เหรียญเกียรติยศ** ของนักล่าที่สวมบทบาท (หรืออันดับ 1): 4 เหรียญ (ที่ยังไม่ได้เป็นสีเทา, hover หมุน 360°) + progress bar ไปยศถัดไป
- **ทะเบียนนักล่า** การ์ด (avatar, ชื่อ, ชื่อไทย·ยศ) ปุ่มแก้ไข (นายอำเภอ) + **สวมบทบาท** · ปุ่ม **ขึ้นทะเบียนนักล่า** (ชื่อ*, ชื่อไทย, ความถนัด, สี 7 สี, สถานะปฏิบัติงาน)

### 8.8 สมุดบัญชีคลังเมือง `#/ledger`
- Stat: คลังคงเหลือ (การ์ดไม้), ค่าหัวคงค้าง (เงินกันไว้), จ่ายนักล่าแล้ว, คืนเงินเข้าคลัง
- Chip กรองประเภท (ทั้งหมด/ออกหมาย/เพิ่มค่าหัว/จ่ายรางวัล/คืนเงิน/เติมงบ), ตาราง: วันที่, เลขที่ (8 ตัวท้าย), รายการ (+หมายเหตุ), ผู้ร้าย, นักล่า, สถานะคดี, จำนวน (− แดง, + เขียว, → ทองสำหรับ payout), คงเหลือในคลังสะสม — ใหม่สุดก่อน, หน้าละ 12 แถว มีปุ่ม ← →
- ปุ่ม **CSV** (มี BOM รองรับภาษาไทยใน Excel), **JSON**, **เติมงบประมาณ** (preset +5k/+10k/+25k, ช่องที่มา) → เหรียญโปรย

### 8.9 สำนักงานนายอำเภอ `#/office` (dashboard)
- eyebrow ทักทายตามเวลา `GOOD MORNING/AFTERNOON/EVENING, SHERIFF · วันที่ · เวลา` + segmented ธีม กลางวัน / กลางคืน · ตะเกียง
- Stat: ค้างจับ (n รายอันตรายสูง), ค่าหัวคงค้าง, ปิดคดี 30 วัน, อัตราสำเร็จ (จับได้ ÷ คดีที่ปิด)
- กราฟ 3 อัน: **ค่าหัวที่จ่ายรายสัปดาห์** (เส้น 6 สัปดาห์ SVG 440×200 พื้นที่ใต้เส้นจาง, เส้นวาดตัวเอง, จุด NOW ชมพู) · **ผู้ร้ายค้างจับตามระดับอันตราย** (bar แนวนอน ★5→★1 ยืดออกทีละแท่ง) · **สถานะคดีทั้งหมด** (donut 3 ส่วน)
- **Wire Telegraph · LIVE**: log 7 รายการล่าสุด บรรทัดแรกพิมพ์ทีละตัวอักษร (26ms/ตัว + เสียง tick) จำนวนเงินเป็นสีแดง
- **ต้องดำเนินการ**: คดีรอยืนยัน (ไฮไลต์ ปุ่มตรวจสอบ), เบาะแสรอตรวจสอบ (เปิด modal ยืนยัน/ทิ้ง), หมายจับใกล้หมดอายุ ≤7 วัน (ต่ออายุ 14 วัน), คลัง < 15% (เติมงบ) — ไม่มีงาน: "ไม่มีงานค้าง — ไปนั่งจิบกาแฟที่ร้านเหล้าได้เลย"

### 8.10 ตั้งค่า `#/settings`
- บทบาท, เลือกนักล่าที่สวมบทบาท, ธีม, toggle เสียงประกอบ, toggle ลูกเล่นภาพเคลื่อนไหว
- ข้อมูล: สำรอง JSON, กู้คืนจากไฟล์ (validate + confirm), รีเซ็ตเป็นข้อมูลตัวอย่าง, ล้างคดีทั้งหมด (confirm 2 ชั้น เก็บนักล่าไว้)
- การนำเสนอ: เล่นหน้าเปิดตัวอีกครั้ง, ทัวร์แนะนำ, ปล่อยต้นหญ้ากลิ้ง, คำใบ้ easter egg `yeehaw`
- ตารางคีย์ลัด

## 9. Workflow และ dialog

```
wanted ──รับงาน(นักล่า)/มอบหมาย(นายอำเภอ)──▶ hunted ──ส่งตัว(นักล่า)──▶ delivered
   │                                           │                         │
   ├─อภัยโทษ→ pardoned (+refund)               ├─หลบหนี→ escaped         ├─ส่งกลับไปล่าต่อ → hunted
   ├─หลบหนี→ escaped (+refund)                 └─อภัยโทษ                 └─ยืนยัน → captured | dead (+payout)
   └─หมดอายุ→ escaped (+refund, อัตโนมัติ)
```

| Dialog | รายละเอียด |
|---|---|
| เพิ่มค่าหัว | preset +500/+1,000/+2,500/+5,000, ช่องจำนวน, "ค่าหัวใหม่ $X", ตรวจคลัง → เหรียญโปรย 30 |
| มอบหมายนักล่า | รายการนักล่าที่ active (avatar, ความถนัด, ยศ, งานค้าง) คลิกเพื่อเลือก → เสียงกระดิ่ง |
| ส่งตัวผู้ร้าย | เลือก จับเป็น (+40 ชื่อเสียง) / วิสามัญ (ถ้า aliveOnly แสดง "หมายนี้ต้องจับเป็นเท่านั้น") → toast มีปุ่ม "สลับบทบาท" |
| ยืนยันการจับกุม | `FORM 7-C · CONFIRM ARREST` รูป + ข้อความ + "ยืนยันและจ่ายเงิน" → ตรายักษ์ CAPTURED/DECEASED + จอสั่น + ฝุ่น → เหรียญโปรย 80 → ถ้าเลื่อนยศ หมวกปลิว + toast "เลื่อนยศเป็น …!" |
| แจ้งเบาะแส | `TELEGRAM · SIGHTING REPORT` เลือกผู้ร้าย/เมือง, รายละเอียด*, ความน่าเชื่อถือ ★ข่าวลือ/★★พยาน/★★★เห็นกับตา → อัปเดต lastSeen; นักล่า +10 ชื่อเสียง; นายอำเภอแจ้ง = ยืนยันแล้ว |
| ตรวจสอบเบาะแส | รายการรอตรวจ ปุ่ม ทิ้ง / ยืนยัน |
| อภัยโทษ/หลบหนี/ลบ | confirm modal; ลบ = เก็บ snapshot JSON แล้ว toast 6s มีปุ่ม **เลิกทำ** |
| Confirm ทั่วไป | eyebrow `PLEASE CONFIRM` ปุ่มยกเลิก + ปุ่มยืนยัน (danger เป็นสีสนิม) |

Modal = กระดาษบน scrim มืดเบลอ 3px เข้าแบบเด้ง (เลื่อนขึ้น 30px หมุน −2°) มี eyebrow typewriter + หัวข้อไทย + ปุ่มปิด X + footer เส้นประ ปุ่มชิดขวา (primary ท้ายสุด)

## 10. ลูกเล่นและเอฟเฟกต์ (ทั้งหมดปิดได้ด้วย setting `fx` และ reduced-motion)

| เอฟเฟกต์ | สเปก |
|---|---|
| **Poster hover** | ตั้ง `--rx/--ry/--mx/--my` จาก pointermove (rAF): `rotateY = (x−.5)×18deg`, `rotateX = (.5−y)×14deg`, `perspective(900px) translateY(-10px) scale(1.035)`; glare radial 260×220 ตามเมาส์ (`soft-light`); เป้าเล็งชมพูหมุนเข้ากลางรูป (ไม่แสดงในคดีปิด); รูปซูม 1.08 + sepia ลดลง; มุมกระดาษม้วน 38px; ตะปูหมุน 200°; WANTED letter-spacing ขยาย; ดาวเด้งทีละดวง; ค่าหัวขยาย 1.12 เปลี่ยนเป็นสีทอง; แถบ "เปิดแฟ้ม →" เลื่อนขึ้นใต้โปสเตอร์ (นักล่า: "งานของคุณ · เปิดแฟ้ม →") |
| Wall spotlight | radial 520×380 สีอุ่นตามเมาส์บนผนังไม้ |
| Lantern | แสงตามเมาส์ทั้งหน้าเฉพาะกลางคืน |
| Ambient canvas | 38 อนุภาค: กลางวัน = ฝุ่นน้ำตาลลอยช้า, กลางคืน = หิ่งห้อยสีอำพันกะพริบ (shadowBlur) หยุดเมื่อแท็บถูกซ่อน |
| Tumbleweed | กลิ้ง+กระเด้งข้ามจอ 9s ทุก 40–80 วินาที (เริ่มหลัง 25s) + เสียงลม |
| Big stamp | ตรากลางจอ 44–110px กระแทกจาก scale 4 → 0.95 → 1 แล้วจาง (1.5s) + เสียงตรา + จอสั่น .45s + ฝุ่นฟุ้ง 46 อนุภาค |
| Coin shower | เหรียญทอง radial gradient มี "$" หมุนแบบพลิก (ความกว้าง = \|cos rot\|) ตกด้วยแรงโน้มถ่วง |
| Hats | หมวกคาวบอย 4 สีพุ่งจากล่างกลางจอแล้วตก |
| Sparks | คลิกปุ่ม primary/โปสเตอร์/chip → ดาว 4 แฉก 7–12 อันแตกออก (ทอง) |
| Count-up | `[data-count]` + `data-fmt="int|money|pct"` ease-out cubic 1.1s |
| ปุ่ม | หนังเย็บด้าย (ขอบประด้านใน inset 3px), hover ยก 2px + แสงขาวพาดผ่าน, ไอคอนเอียงขยาย; primary = `--action` ทึบ |
| Toast | กล่องไม้ล่างกลาง สูงสุด 3 อัน มีแถบเวลานับถอยหลัง, ไอคอนวงกลม (สำเร็จ = sage, อันตราย = สนิม) |
| **ดวลปืน** | modal ฉาก high noon (ฟ้าส้มแดง, ดวงอาทิตย์, คาวบอยเงาดำ 2 ตัว) → "READY…" สุ่ม 1.4–4.0s → "DRAW!" + แฟลชขาว + เสียง; ศัตรูชักใน `560 − danger×45 + rand(0..90)` ms; ผู้เล่นคลิก/Space ก่อน = ชนะ (ศัตรูล้ม, เสียงปืน, +30 ชื่อเสียงครั้งแรก, ตั้ง `duelWon`), ช้า = "TOO SLOW", ยิงก่อนสัญญาณ = "FOUL!"; แสดงเวลาตอบสนองเป็น ms |
| **Command palette** | `Ctrl/⌘+K`: ไปหน้าต่าง ๆ, ออกหมายจับ, เติมงบ, สลับบทบาท, สลับธีม, เปิด/ปิดเสียง, ทัวร์, แจ้งเบาะแส, สำรอง JSON + ผู้ร้ายทุกคน (ค้นหาสด, ↑↓ Enter) |
| **Tour 5 ขั้น** | spotlight (box-shadow 9999px + ขอบชมพู) เลื่อนไปที่ โลโก้ → role switch → ผนังโปสเตอร์ → ปุ่มออกหมายจับ → คลัง พร้อมการ์ดคำอธิบาย ถัดไป/ข้าม (→ / Enter / Esc) ข้ามองค์ประกอบที่มองไม่เห็น |
| คีย์ลัด | `/` ค้นหา, `N` ออกหมายจับ, `T` ธีม, `R` บทบาท, `?` ทัวร์, `Esc` ปิด modal (ไม่ทำงานขณะพิมพ์ในช่อง) |
| Easter egg | พิมพ์ `yeehaw` → หมวก 40 ใบ + เสียงปืน + toast |
| เสียง (WebAudio สังเคราะห์, ปิดเป็นค่าเริ่ม) | click (square 1400Hz 35ms), stamp (sine 140→38Hz + noise), coin (3 sine ไล่ระดับ), shot (noise 0.5s + saw), bell (square 1320Hz ×2), whoosh (bandpass noise), tick, error |

## 11. พิมพ์ / PNG ใบประกาศ
`renderPosterCanvas(o)` บน canvas 1200×1700 (รอ `document.fonts.load` ก่อน): กระดาษ + จุด noise 9000 + vignette → `TERRITORY OF NEXTGEN · BY ORDER OF THE SHERIFF` → **WANTED** Rye 240px → DEAD OR ALIVE/ALIVE ONLY สีสนิม → เส้นคู่ → รูป 540×540 กรอบ 10px (sepia หรือขาวดำถ้าปิดคดี; ไม่มีรูปวาดเงาด้วย `Path2D`) → “ฉายา” Rye 84px → ชื่อไทย IBM Plex Sans Thai 600 50px → ข้อหา → REWARD → ค่าหัว Rye 160px → แถบไม้ล่างพร้อมโลโก้ GWNG + `#ID · ISSUED DD MON YYYY` + `REPORT TO THE SHERIFF'S OFFICE` → ตราประทับถ้ามี; ทุกข้อความย่อให้พอดีความกว้าง
- PNG: `canvas.toBlob` → ดาวน์โหลด `wanted-<alias>.png`
- พิมพ์: ใส่ภาพลง `#print-sheet` แล้ว `window.print()` (CSS `@media print` แสดงเฉพาะ sheet)

## 12. Responsive breakpoints
- **≤1100px**: แดชบอร์ด 3 คอลัมน์ → 2, ฟอร์มหมายจับเป็นคอลัมน์เดียว, มาสคอต hero สูง 240px
- **≤860px (มือถือ)**: ซ่อน nav/purse/ปุ่มเสียง/ปุ่มทัวร์, แสดง bottom nav (ไอคอน 22px, active เรืองชมพูเบา ๆ) + FAB, padding หน้า 16px (ล่าง 110px), stat 2 คอลัมน์ (ตัวเลข 22px, ซ่อนไอคอน), โปสเตอร์ 2 คอลัมน์ (WANTED 28px ซ่อน eyebrow/ฉายา/เงื่อนไข/CTA), ผนังโปสเตอร์ชิดขอบจอ, ทุก grid เป็นคอลัมน์เดียว, แฟ้มผู้ร้ายโปสเตอร์กว้าง 300px กลางจอ, **ซ่อนมาสคอตทั้ง landing และ hero**
- **≤420px**: ปุ่มไอคอน header 34px, role switch 12px, โลโก้ 30px

## 13. Build script และการเตรียมรูป

```python
# tools/prepare_assets.py — แปลงรูปต้นฉบับเป็น WebP สำหรับฝัง
from PIL import Image
logo = Image.open('assets/gwng-logo-src.png').convert('RGBA'); logo = logo.crop(logo.getchannel('A').getbbox())
logo.resize((720, round(logo.height*720/logo.width)), Image.LANCZOS).save('assets/gwng-logo.webp', 'WEBP', quality=88, method=6)
star = logo.crop((0, 0, int(logo.height*0.95), logo.height))          # ส่วนดาวชมพูด้านซ้าย
star.resize((64, 68), Image.LANCZOS).save('assets/fav.png', optimize=True)
m = Image.open('assets/gwng-mascot-src.png').convert('RGBA'); m = m.crop(m.getchannel('A').getbbox())
m.resize((800, round(m.height*800/m.width)), Image.LANCZOS).save('assets/mascot.webp', 'WEBP', quality=78, method=6)
```

```python
# build.py — รวมทุกอย่างเป็น index.html ไฟล์เดียว
import base64, pathlib
R = pathlib.Path(__file__).parent
b64 = lambda p, m: f"data:{m};base64,{base64.b64encode((R/p).read_bytes()).decode()}"
t   = (R/'src/template.html').read_text()
css = (R/'src/styles.css').read_text() + (R/'src/vivid.css').read_text()
js  = '\n'.join((R/'src'/f).read_text() for f in ['core.js','fx.js','views.js','actions.js'])
out = (t.replace('__CSS__', css).replace('__JS__', js)
        .replace('__LOGO__', b64('assets/gwng-logo.webp','image/webp'))
        .replace('__MASCOT__', b64('assets/mascot.webp','image/webp'))
        .replace('__FAV__', b64('assets/fav.png','image/png')))
(R/'index.html').write_text(out); print(len(out), 'bytes')
```

ใน `template.html` วาง `const LOGO = '__LOGO__'; const MASCOT = '__MASCOT__';` ไว้บนสุดของ `<script>` และให้ `<img class="hdr__logo">` ตั้ง `src = LOGO` ตอน boot (ไม่ฝังซ้ำ)

**ลำดับการทำงานที่แนะนำ**
1. เตรียมรูป → 2. tokens + base CSS + textures → 3. core (utils, constants, seed, store) → 4. shell + router + header → 5. Board + poster → 6. Dossier + dialogs + workflow → 7. Warrant form → 8. Map → 9. Hunters → 10. Ledger → 11. Office → 12. Settings + import/export → 13. Landing + effects + sound + palette + tour + duel → 14. Responsive → 15. Build + ทดสอบ (หัวข้อ 14) → 16. README

## 14. Checklist ทดสอบ (ใช้ Playwright เขียนสคริปต์และรันจริง ห้ามข้าม)

- [ ] เปิด `file://…/index.html` ที่ 1440×900 และ iPhone 13 (390px) — **ไม่มี console error / pageerror**
- [ ] `document.documentElement.scrollWidth === 390` บนมือถือทุกหน้า
- [ ] Landing แสดง → กด Enter เข้า → กระดานมี 15 โปสเตอร์, คลังเริ่ม $77,300
- [ ] กด `N` → กรอกชื่อ `<script>alert(1)</script>บิลลี่`, ฉายา The Kid, เลือกข้อหา + ★4 → บันทึก → โปสเตอร์ใหม่ปรากฏ, คลังลดตามค่าหัว, `#view script` = 0
- [ ] ค้นหา "kid" เหลือ 1 ใบ
- [ ] สลับเป็นนักล่า → เปิด o2 → รับงานล่า → แจ้งเบาะแส → ดวลปืน (รอ DRAW! แล้วคลิก) → ส่งตัว
- [ ] สลับเป็นนายอำเภอ → ยืนยันการจับ → status = captured, มีตรา CAPTURED, เหรียญโปรย
- [ ] ลบ → เลิกทำ → ข้อมูลกลับมา
- [ ] PNG ดาวน์โหลดได้ชื่อ `wanted-the-crow.png` และภาพถูกต้อง
- [ ] reload แล้วข้อมูลยังอยู่; สำรอง JSON → รีเซ็ต → กู้คืนครบ
- [ ] กด `T` สลับกลางคืน: ตัวอักษรทุกช่อง (รวม input/placeholder) อ่านออก
- [ ] `Ctrl+K` พิมพ์ "crow" Enter → ไป `#/outlaw/o1`
- [ ] แคปภาพทุกหน้าทั้งสองธีม ตรวจด้วยตาว่าไม่มีองค์ประกอบทับกัน (โดยเฉพาะ landing/hero บนมือถือ)

## 15. README.md ที่ต้องเขียน
อธิบายสั้น ๆ เป็นภาษาไทย: เว็บนี้คืออะไร, เปิดใช้งานอย่างไร (เปิด `index.html`), ฟีเจอร์หลักเป็น bullet, ข้อมูลเก็บที่ไหน, วิธี build ใหม่ (`python3 tools/prepare_assets.py && python3 build.py`)

# PROMPT จบที่นี่

---

## หมายเหตุสำหรับผู้ใช้ prompt
- ถ้าอยากให้ Claude Code ทำทีละช่วง ให้สั่งเพิ่มท้าย prompt ว่า "ทำตามลำดับในหัวข้อ 13 และหยุดให้ฉันดูหลังขั้น 5, 8 และ 13"
- ถ้าไม่มีรูปมาสคอต ให้ลบส่วนมาสคอตออก (หัวข้อ 8.1 ขวา และ 8.3 ข้อ 1 ขวา) แล้วให้ hero แสดงดวงอาทิตย์แทน
- ค่าทั้งหมดในไฟล์นี้ดึงจากผลงานต้นแบบใน repo (`index.html`) เปิดไฟล์นั้นเทียบได้ตลอด
