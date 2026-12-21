[README.md](https://github.com/user-attachments/files/36637334/README.md)
# คู่มือการติดตั้งและใช้งาน: ทำเนียบผู้ประสานงาน ปศุสัตว์อำเภอ จ.เชียงใหม่ (25 อำเภอ)

ชุดไฟล์นี้ประกอบด้วยเว็บแอปแบบ **PWA (Progressive Web App)** ที่เชื่อมต่อฐานข้อมูลกับ **Google Sheets** ผ่าน **Google Apps Script** และนำขึ้น **GitHub Pages** เพื่อให้ติดตั้งเป็นแอปใช้งานบนคอมพิวเตอร์, Android และ iPhone ได้ทันที

---

## ขั้นตอนที่ 1: ตั้งค่า Google Sheet และ Google Apps Script

1. เปิดไฟล์ Google Sheet: **ฐานข้อมูลผู้ประสานงาน ปศุสัตว์อำเภอ จ.เชียงใหม่ (25 อำเภอ)** (ที่มีแท็บ `Offices`, `Contacts`, `Summary`)
2. ไปที่เมนู **ส่วนขยาย (Extensions) > Apps Script**
3. ลบโค้ดเดิมทั้งหมด แล้วคัดลอกโค้ดจากไฟล์ `google-apps-script/Code.gs` ไปวางแทน จากนั้นกด **บันทึก (Ctrl+S)**
4. กดปุ่ม **ทำให้ใช้งานได้ (Deploy) > การทำให้ใช้งานได้รายการใหม่ (New deployment)**
5. เลือกประเภทเป็น **เว็บแอป (Web app)** และตั้งค่าดังนี้:
   - **ดำเนินการในฐานะ (Execute as):** ฉัน (Me)
   - **ผู้ที่มีสิทธิ์เข้าถึง (Who has access):** ทุกคน (Anyone)
6. กด **ทำให้ใช้งานได้ (Deploy)** และกดอนุญาตสิทธิ์ (Authorize access) จากนั้นคัดลอก **Web app URL** (`https://script.google.com/macros/s/.../exec`) เก็บไว้

---

## ขั้นตอนที่ 2: นำขึ้น GitHub Pages

1. สร้าง Repository ใหม่ใน [GitHub](https://github.com) (ตั้งเป็น **Public**) เช่น `chiangmai-livestock-directory`
2. อัปโหลดไฟล์ต่อไปนี้ไว้ที่โฟลเดอร์หลัก (Root) ของ Repository:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
3. ไปที่แท็บ **Settings > Pages**
4. ในหัวข้อ **Build and deployment > Branch** เลือก `main` และโฟลเดอร์ `/ (root)` แล้วกด **Save**
5. รอประมาณ 1–2 นาที จะได้ลิงก์เว็บแอป เช่น `https://<username>.github.io/chiangmai-livestock-directory/`
6. เปิดลิงก์เว็บแอป กดปุ่ม **เชื่อมต่อ Google Sheet** มุมขวาบน วาง **Web app URL** จากขั้นตอนที่ 1 แล้วกด **บันทึกและเชื่อมต่อ**

---

## ขั้นตอนที่ 3: วิธีติดตั้งเป็นแอปบนมือถือและคอมพิวเตอร์

- **Android (Chrome):** เปิดลิงก์ GitHub Pages > แตะเมนูจุดสามจุด (⋮) > เลือก **ติดตั้งแอป (Install app)** หรือ **เพิ่มลงในหน้าจอหลัก**
- **iPhone / iPad (Safari):** เปิดลิงก์ GitHub Pages ใน Safari > แตะปุ่ม **แชร์ (Share)** ด้านล่าง > เลือก **เพิ่มไปยังหน้าจอโฮม (Add to Home Screen)** > กด **เพิ่ม**
- **คอมพิวเตอร์ (Windows / Mac — Chrome หรือ Edge):** เปิดลิงก์ GitHub Pages > คลิกไอคอน **ติดตั้ง (Install)** ที่มุมขวาของแถบที่อยู่เว็บ (URL bar)
