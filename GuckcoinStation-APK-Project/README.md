# Guckcoin Station — Android APK Project

โปรเจกต์แอพ Android (WebView) สำหรับเปิดเว็บไซต์ **https://guckcoin-station.pages.dev/** แบบเต็มจอธีมชมพู-ดำ

## ฟีเจอร์ที่ตั้งค่าไว้ให้แล้ว
- รองรับ `localStorage` และ Cookies สำหรับระบบล็อกอิน PIN และผูกเครื่องเจ้าตัว (Device Binding)
- รองรับการเปิดเสียงเอฟเฟกต์ (วงล้อลุ้นโชค, เกมชักธง ฯลฯ)
- รองรับการอัปโหลดรูปภาพใน Admin Panel (`onShowFileChooser`)
- ลิงก์ภายนอก (Discord, YouTube, Twitch, Facebook, TikTok) จะเปิดด้วยแอพของระบบโดยอัตโนมัติ
- ลากลงด้านบนสุดเพื่อรีเฟรชหน้าเว็บ (Pull-to-Refresh) และกดย้อนกลับ 2 ครั้งเพื่อออกจากแอพ
- ไอคอนแอพ `GC` ธีมชมพู-ดำครบทุกความละเอียด

---

## วิธีสร้างไฟล์ `.apk` แบบไม่ต้องลงโปรแกรม (ใช้ GitHub Actions ฟรี)
1. แตกไฟล์ `GuckcoinStation-APK-Project.zip`
2. สร้าง Repository ใหม่บน [GitHub](https://github.com/new) (ตั้งชื่อเช่น `guckcoin-station-apk`)
3. อัปโหลดไฟล์และโฟลเดอร์ทั้งหมดข้างในขึ้นไปบน Repository (รวมโฟลเดอร์ `.github/workflows/build-apk.yml`)
4. ไปที่แท็บ **Actions** → เลือก **Build Guckcoin Station APK** → กด **Run workflow** (หรือระบบจะรันให้อัตโนมัติทันทีที่ push)
5. รอประมาณ 2–3 นาที เมื่อขึ้นเครื่องหมายถูกสีเขียว ให้คลิกเข้าไปที่รอบการทำงานนั้นแล้วดาวน์โหลดไฟล์ **GuckcoinStation-APK** จากส่วน **Artifacts** ด้านล่าง
6. แตกไฟล์แล้วนำ `GuckcoinStation.apk` ไปติดตั้งบนมือถือ Android (อนุญาต "ติดตั้งแอพจากแหล่งที่ไม่รู้จัก")

## วิธีสร้างไฟล์ `.apk` ด้วย Android Studio บนคอมพิวเตอร์
1. แตกไฟล์แล้วเปิดโฟลเดอร์นี้ใน **Android Studio**
2. รอ Gradle Sync เสร็จ
3. ไปที่เมนู **Build → Build Bundle(s) / APK(s) → Build APK(s)**
4. ไฟล์ APK จะอยู่ที่ `app/build/outputs/apk/debug/app-debug.apk`
