# Waterwork — เอกสารส่งต่อโปรเจกต์ (Handoff) และเช็กลิสต์ศึกษาโค้ด

เอกสารนี้สรุปสถานะการตั้งค่าโปรเจกต์ **ระบบรายงานท่อประปาแตก (การประปาส่วนภูมิภาคสาขาลพบุรี)** บน **Vite + React + TypeScript** พร้อมเช็กลิสต์สำหรับศึกษาการทำงานของโค้ดต้นแบบก่อนย้ายเข้าสู่โครงสร้าง React

---

## คำสั่งรันโปรเจกต์เบื้องต้น

> **หมายเหตุสำหรับ PowerShell บน Windows**: หากระบบบล็อกการรันสคริปต์ `npm.ps1` ให้ใช้ `npm.cmd` แทน `npm`

```powershell
cd "C:\Users\INTER XEON\Documents\Waterwork"
npm.cmd run dev      # เปิดเซิร์ฟเวอร์พัฒนา (http://localhost:5173)
npm.cmd run build    # ตรวจสอบ TypeScript และสร้างไฟล์ Production ใน dist/
npm.cmd run preview  # พรีวิวผลลัพธ์จากไฟล์ Production
```

---

## 0. สถานะการตั้งค่าและแพ็กเกจที่ติดตั้งแล้ว

- [x] **โครงสร้าง Vite + React + TypeScript**: สร้างเทมเพลต `react-ts` เรียบร้อย (`vite ^8.4.0`, `react ^19.3.1`, `typescript ~7.0.2`)
- [x] **Tailwind CSS**: ติดตั้ง `tailwindcss ^4.3.5` และ `@tailwindcss/vite ^4.3.5` แล้ว
- [x] **Leaflet และ TypeScript Types**: ติดตั้ง `leaflet ^1.9.4` และ `@types/leaflet ^1.9.23` แล้ว
- [x] **Lucide Icons**: ติดตั้ง `lucide-react ^1.84.0` แล้ว (ใช้แทน CDN `lucide` สำหรับ React)
- [ ] **ฟอนต์ Google Fonts (`Prompt` และ `Sarabun`)**: เพิ่ม `<link>` ใน `index.html` หรือ `@import` ใน CSS เมื่อเริ่มย้ายโค้ดต้นแบบ
- [ ] **ตั้งค่า Vite และ CSS**: เชื่อมต่อ `@tailwindcss/vite` ใน `vite.config.ts` และนำเข้า Tailwind CSS / Leaflet CSS

---

## 1. โครงสร้างส่วนหัวและการโหลดไลบรารี (`<head>`)

- [ ] **HTML5 และภาษาหลัก**: `<html lang="th" class="scroll-smooth">` กำหนดภาษาไทยและการเลื่อนหน้าแบบนุ่มนวลสำหรับลิงก์ภายในหน้า (`#report-section`, `#track-section`, `#announce-section`)
- [ ] **Tailwind CSS CDN & Config**: โหลด Tailwind ผ่าน CDN และกำหนดค่า `tailwind.config` เพิ่มเติม ได้แก่:
  - ชุดสี `colors.water` (`50`–`900`), `colors.ink` (`primary`, `secondary`, `muted`), `colors.line` (`soft`, `medium`)
  - ฟอนต์ `fontFamily.prompt` และ `fontFamily.sarabun`
  - เงา `boxShadow.civic`, `civic-hover` และ `civic-modal`
- [ ] **Google Fonts**: โหลดฟอนต์ `Prompt` (หัวข้อและ UI) และ `Sarabun` (ข้อความอธิบาย)
- [ ] **Leaflet.js (`1.9.4`)**: โหลด `leaflet.css` และ `leaflet.js` เพื่อสร้างแผนที่แบบโต้ตอบ (`#user-map` และ `#admin-map`)
- [ ] **Lucide Icons**: โหลด `lucide@latest` และแปลงแท็ก `<i data-lucide="...">` เป็น SVG เมื่อเรียก `lucide.createIcons()`
- [ ] **สไตล์ CSS กำหนดเอง (`<style>`)**:
  - ตัวแปร CSS ใน `:root` (`--surface-base`, `--surface-card` ฯลฯ)
  - คลาส `.photo-toned` และ `.photo-wash` สำหรับปรับโทนสีภาพถ่ายให้กลมกลืน
  - การปรับแต่ง `.leaflet-*` ให้เข้ากับธีมสีฟ้าและขอบมนของระบบ
  - การปรับแต่งแถบเลื่อน (`::-webkit-scrollbar`)

---

## 2. โครงหน้าหลัก แถบนำทาง และการแจ้งเตือน (`<body>`)

- [ ] **แถบนำทางด้านบน (`<header>`)**: ใช้ `sticky top-0 z-40 bg-white/95 backdrop-blur-md` เพื่อตรึงไว้ด้านบนระหว่างเลื่อนหน้า
- [ ] **ตัวสลับโหมด (`switchMode('user' | 'admin')`)**:
  - สลับการแสดงผล (คลาส `hidden`) ระหว่าง `#view-user` (+ `#user-subnav`) กับ `#view-admin`
  - อัปเดตสีปุ่ม `#btn-mode-user`, `#btn-mode-admin` และป้ายตัวเลข `#nav-pending-badge`
  - เรียก `invalidateSize()` บน `userMap` หรือ `adminMap` หลังเปิดแสดงเพื่อให้ Leaflet คำนวณขนาดแผนที่ใหม่ได้ถูกต้อง
- [ ] **การแจ้งเตือนแบบ Toast (`#notification-toast`)**:
  - ควบคุมด้วย `showToast(label, msg, subtext)` และ `hideToast()`
  - ใช้ `toastTimer` ร่วมกับ `clearTimeout` และ `setTimeout(..., 5000)` เพื่อซ่อนอัตโนมัติใน 5 วินาที
- [ ] **ส่วนท้าย (`<footer>`)**: แสดงข้อมูลหน่วยงานและโครงงาน โดยใช้ `mt-auto` ภายใน `body` ที่เป็น `min-h-screen flex flex-col`

---

## 3. มุมมองประชาชน (`#view-user`)

### ส่วนหัว Hero Section
- [ ] **แบนเนอร์แบบซ้อนเลเยอร์**: ผสานภาพพื้นหลัง `<img>` กับ Gradient Overlay, ปุ่มลัดไปยัง `#report-section` และ `#track-section` รวมถึงการ์ดสรุปช่องทางติดต่อเร่งด่วน (`1662`, `036-411-536`, พื้นที่บริการ 7 ตำบล)

### ส่วนที่ 1: แบบฟอร์มแจ้งเหตุท่อแตก (`#report-section`)
- [ ] **ตัวเลือกระดับความรุนแรง (Radio Cards)**: ใช้คลาส `peer sr-only` บน `<input type="radio" name="severity">` คู่กับ `hidden peer-checked:block` บนกรอบไฮไลต์ โดยไม่ต้องเขียน JS เพิ่ม
- [ ] **เลือกตำบลและพิกัด**:
  - `<select id="subdistrict">` เรียก `panToSubdistrict(this.value)` เมื่อเปลี่ยนตำบล
  - `#input-lat` และ `#input-lng` เป็นช่อง `readonly` ที่อัปเดตผ่าน `updateCoordinateInputs(lat, lng)`
- [ ] **อัปโหลดภาพและภาพตัวอย่าง**:
  - `selectSampleImage(url, label, element)` อัปเดต `#selected-image-url`, `#active-photo-preview`, `#active-photo-label` และกรอบภาพที่เลือก
  - `handleLocalPhotoUpload(event)` อ่านไฟล์ภาพจากเครื่องด้วย `FileReader.readAsDataURL(file)` เพื่อแสดงตัวอย่างและเก็บข้อมูล
- [ ] **แผนที่ปักหมุดสำหรับประชาชน (`#user-map`)**:
  - `initUserMap()` สร้างแผนที่ Leaflet ศูนย์กลางที่ลพบุรี (`[14.7995, 100.6534]`) พร้อมหมุดลากได้ `userMarker` ที่สร้างจาก `createWaterPinIcon('#005A9C')`
  - จับเหตุการณ์ `userMarker.on('dragend')` และ `userMap.on('click')` เพื่อส่งค่าพิกัดกลับไปยังฟอร์ม
  - `setMapStyle('user', 'street' | 'satellite')` สลับเลเยอร์แผนที่ถนน/ดาวเทียม และสลับคลาส `.map-toned`
  - `locateUserPosition()` ใช้ `navigator.geolocation.getCurrentPosition(...)` พร้อมค่าสำรองเป็นศูนย์กลางอำเภอเมืองลพบุรีหากผู้ใช้ไม่อนุญาต
- [ ] **การส่งฟอร์ม (`handleFormSubmit(e)`)**:
  - เรียก `e.preventDefault()` อ่านค่าจากฟอร์ม สร้างรหัสเรื่อง (`LB-2569-00...`) แล้วเพิ่มเข้าด้านหน้าอาร์เรย์ `incidents`
  - เรียก `saveState()`, `renderIncidentTable()`, `updateDashboardCounters()` และ `renderAdminMarkers()`
  - แสดง Toast นำรหัสใหม่ไปใส่ใน `#track-code-input` และเลื่อนหน้าไปยัง `#track-section` ผ่าน `trackReportStatus(true)`

### ส่วนที่ 2: ติดตามสถานะงานซ่อม (`#track-section`)
- [ ] **ค้นหาสถานะด้วยรหัส (`trackReportStatus(shouldScroll)`)**:
  - ค้นหาข้อมูลใน `incidents` จาก `#track-code-input` แบบไม่สนตัวพิมพ์เล็ก/ใหญ่ (หากไม่พบจะใช้ `incidents[0]`)
  - `quickTrack(code)` ใส่รหัสตัวอย่างลงในช่องค้นหาและแสดงผลทันที
  - แสดงผลแบบยกเลิก (`status === 'ยกเลิกข้อมูล'`) หรือไทม์ไลน์ 3 ขั้นตอน (`รอรับเรื่อง` -> `กำลังดำเนินการ` -> `ซ่อมแซมเสร็จสิ้น`) ใน `#track-result-card`

### ส่วนที่ 3: ประกาศหยุดจ่ายน้ำ (`#announce-section`)
- [ ] **แสดงการ์ดประกาศ (`renderAnnouncements()`)**:
  - วนลูปอาร์เรย์ `announcements` เพื่อสร้าง `<article>` ลงใน `#announcements-grid`
  - อัปเดตจำนวนประกาศทั้งหมดที่ `#announcement-count-label`

---

## 4. มุมมองเจ้าหน้าที่ / ผู้ดูแลระบบ (`#view-admin`)

- [ ] **ปุ่มคำสั่งส่วนหัว Admin**:
  - `openAnnouncementModal()` เปิดหน้าต่างเพิ่มประกาศหยุดจ่ายน้ำ
  - `triggerSimulatedReport()` จำลองการรับแจ้งเหตุใหม่แบบสุ่มใน 3 ตำบลเพื่อทดสอบการอัปเดตข้อมูลแบบทันที
- [ ] **การ์ดสรุปตัวเลข KPI 5 ใบ (`updateDashboardCounters()`)**:
  - คำนวณยอดรวม, `รอรับเรื่อง`, `กำลังดำเนินการ`, `ซ่อมแซมเสร็จสิ้น` และ `ยกเลิกข้อมูล` จาก `incidents`
  - อัปเดตค่าไปยัง `#stat-total`, `#stat-pending`, `#stat-active`, `#stat-completed`, `#stat-cancelled` และ `#nav-pending-badge`
- [ ] **ตารางรายการ ค้นหา และตัวกรองสถานะ**:
  - `setAdminFilter(status, btn)` เปลี่ยนค่า `activeAdminFilter` และสไตล์ปุ่มตัวกรอง
  - `renderIncidentTable()` กรอง `incidents` ตาม `activeAdminFilter` และข้อความค้นหา `#admin-search` แล้วสร้างแถว `<tr>` ใน `#incident-tbody`
  - คลิกที่แถวใดก็ได้เพื่อเรียก `openDetailModal(item)`
- [ ] **แผนที่ภาพรวมสำหรับเจ้าหน้าที่ (`#admin-map`)**:
  - `initAdminMap()` สร้าง `adminMap` และ `adminMarkerLayer` (`L.layerGroup()`) แบบ Lazy เมื่อสลับเข้าสู่โหมดเจ้าหน้าที่ครั้งแรก
  - `renderAdminMarkers()` ล้างหมุดเดิมและวาด `L.circleMarker` ใหม่ตามสีจาก `getSeverityColor(item.severity)` พร้อม Popup รายละเอียด

---

## 5. หน้าต่างโต้ตอบย่อย (Modals)

- [ ] **หน้าต่างรายละเอียดและอัปเดตสถานะ (`#detail-modal`)**:
  - `openDetailModal(item)` เก็บรายการที่เลือกไว้ใน `selectedIncident` แสดงรายละเอียด/ภาพ และตั้งลิงก์นำทาง Google Maps (`https://www.google.com/maps?q=lat,lng`) ที่ `#modal-nav-link`
  - `updateIncidentStatus(newStatus)` อัปเดต `selectedIncident.status` บันทึกลง `localStorage` รีเฟรชตาราง/ตัวเลข/แผนที่/ตัวติดตาม แสดง Toast และปิดหน้าต่าง
- [ ] **หน้าต่างเผยแพร่ประกาศ (`#announcement-modal`)**:
  - `handleAddAnnouncement(e)` เพิ่มประกาศใหม่ไว้บนสุดของ `announcements` เรียก `saveState()` และ `renderAnnouncements()` ล้างค่าฟอร์ม และปิดหน้าต่าง

---

## 6. การจัดการ State, การบันทึกข้อมูล และฟังก์ชันช่วยเหลือ (`<script>`)

- [ ] **ชุดข้อมูลอ้างอิงและข้อมูลตั้งต้น**: `SUBDISTRICT_COORDS` เก็บพิกัด `[lat, lng]` ของทั้ง 7 ตำบลในลพบุรี ส่วน `incidents` และ `announcements` เก็บข้อมูลตัวอย่างเริ่มต้น
- [ ] **ตัวสร้างเลเยอร์แผนที่และระบบสำรอง (`createTileLayer(style)`)**: ใช้แผนที่จาก Google Maps (`lyrs=m` สำหรับถนน, `lyrs=y` สำหรับดาวเทียม) และสลับไปใช้ ArcGIS `World_Street_Map` อัตโนมัติเมื่อเกิด `tileerror`
- [ ] **การจัดเก็บข้อมูลในเบราว์เซอร์ (`saveState()` / `loadState()`)**:
  - บันทึก/โหลด `incidents` ผ่านคีย์ `pwa_lopburi_incidents_v1` และ `announcements` ผ่าน `pwa_lopburi_announcements_v1` ใน `localStorage`
  - ครอบด้วย `try/catch` เพื่อป้องกันข้อผิดพลาดกรณีพื้นที่จัดเก็บเต็ม (เช่น อัปโหลดภาพ Base64 ขนาดใหญ่)
- [ ] **ฟังก์ชันช่วยเหลือด้าน UI**:
  - `createWaterPinIcon(hexColor)` สร้างหมุด SVG กำหนดเองด้วย `L.divIcon`
  - `getStatusBadgeClass(status)` คืนค่าคลาส Tailwind ของป้ายสถานะทั้ง 4 แบบ
  - `getSeverityColor(severity)` คืนค่าโค้ดสี (`#A83B4A`, `#B87324`, `#2B82C9`)
- [ ] **การทำงานเมื่อโหลดหน้าเว็บ (`DOMContentLoaded`)**: เรียก `loadState()`, `lucide.createIcons()`, `initUserMap()`, `renderAnnouncements()`, `renderIncidentTable()`, `updateDashboardCounters()` และ `trackReportStatus(false)` ตามลำดับ
