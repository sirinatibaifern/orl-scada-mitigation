# ORL SCADA Mitigation Tracker – Online Shared Dashboard V1.0

## ไฟล์ในแพ็กเกจ
- `index.html` — Dashboard แยกจาก Baseline 17 พร้อม Google Sign-In และ Firestore sync
- `firestore.rules` — Rules สำหรับระบบสมาชิก Admin / Editor / Viewer (ใช้หลัง bootstrap Admin แล้ว)
- `INITIAL_STATUS_2026-11-27.json` — ข้อมูลสถานะตั้งต้นจากไฟล์ที่ได้รับ

## สถานะ Firebase ที่ตั้งค่าแล้ว
- Firebase Project: `orl-scada-mitigation`
- Google Sign-in: Enabled
- Cloud Firestore: `(default)` / Spark
- Rules ปัจจุบัน: อนุญาตเฉพาะ Admin Gmail 2 บัญชีที่กำหนดไว้ชั่วคราว เพื่อ bootstrap UID
- Firebase Web config: ใส่ไว้ใน `index.html` แล้ว

## ขั้นตอนถัดไป: Deploy หน้าเว็บ
1. สร้างหรือ Sign in บัญชี GitHub
2. สร้าง repository ชื่อ `orl-scada-mitigation` (Public เพื่อใช้ GitHub Pages ฟรี)
3. แตก ZIP นี้ แล้ว Upload ไฟล์ `index.html` ที่ root ของ repository จากนั้น Commit
4. เข้า repository → Settings → Pages
5. เลือก Build and deployment: `Deploy from a branch`, Branch: `main`, Folder: `/ (root)` แล้ว Save
6. รอ GitHub Pages แสดง URL เช่น `https://YOUR-USERNAME.github.io/orl-scada-mitigation/`
7. จด GitHub Pages URL และส่งให้ผู้ดูแลตรวจสอบ

## Bootstrap Admin – ทำทีละบัญชี
1. Firebase Console → Authentication → Settings → Authorized domains ตรวจว่ามี `YOUR-USERNAME.github.io` หากไม่มีให้ Add domain
2. เปิด GitHub Pages URL แล้วกด `Sign in with Google` ด้วย `sirinat.ibaifern@gmail.com`
3. หน้าจอจะแสดง `Your Google UID: ...` แม้ยังไม่มีสิทธิ์ ให้คัดลอก UID นี้
4. Firebase Console → Firestore Database → Data → Start collection
   - Collection ID: `allowedUsers`
   - Document ID: วาง Google UID
   - Field `email` (string): `sirinat.ibaifern@gmail.com`
   - Field `role` (string): `admin`
5. ทำซ้ำขั้นตอน 2–4 ด้วย `sirinatmawan@gmail.com` และกำหนด `role` = `admin`
6. Refresh หน้า Dashboard และ Sign in ใหม่ ระบบควรตรวจพบสิทธิ์

> ระหว่าง bootstrap ให้คง Rules ปัจจุบันที่จำกัดเฉพาะ Gmail Admin สองบัญชีไว้ก่อน อย่า Publish `firestore.rules` จากแพ็กเกจจนกว่าจะสร้างเอกสาร Admin ทั้งสองรายการครบแล้ว

## เปลี่ยนเป็น Role-based Security Rules
1. หลังจากสร้าง `allowedUsers/{UID}` สำหรับ Admin ทั้งสองบัญชีแล้ว ให้เปิด Firestore → Rules
2. วางเนื้อหาจากไฟล์ `firestore.rules` ในแพ็กเกจ แล้วกด Publish
3. Rules ใหม่นี้ใช้ role ใน `allowedUsers` ควบคุมสิทธิ์: `admin`, `editor`, `viewer`
4. ทดสอบ Admin ทั้งสองบัญชีอีกครั้งก่อนเพิ่มสมาชิกอื่น

## เพิ่มสมาชิกภายหลัง
1. ให้สมาชิกเปิด Dashboard และ Sign in ด้วย Gmail ของตนเองหนึ่งครั้ง
2. ส่ง Google UID ที่แสดงให้ Admin ผ่านช่องทางที่ทีมควบคุม
3. Admin สร้าง document ใน `allowedUsers` โดยใช้ Document ID = UID และเพิ่ม fields:
   - `email` (string) = Gmail ของสมาชิก
   - `role` (string) = `editor` หรือ `viewer`
4. จำกัดจำนวนสมาชิกตามนโยบายทีม (เป้าหมายไม่เกิน 10 บัญชี)
5. เพิกถอนสิทธิ์โดยลบ document ของ UID นั้นใน `allowedUsers`

## โหลดข้อมูลตั้งต้น
1. เมื่อ Admin Login และระบบแสดงสถานะ Live แล้ว กด `Load Status File`
2. เลือก `INITIAL_STATUS_2026-11-27.json`
3. ตรวจสอบข้อมูลบน Dashboard และให้ Admin อีกบัญชีเปิดดูเพื่อยืนยัน Real-time sync
4. Backup JSON ก่อน Import ทุกครั้ง เพราะการ Import จะเขียนทับสถานะปัจจุบันทั้งชุด

## ข้อควรระวัง
- Baseline 17 ต้นฉบับไม่ถูกแก้ไข; Online Version เป็นไฟล์แยก
- ห้ามใช้ Firestore Test mode หรือ Rules แบบ public read/write
- อย่าเผยแพร่ GitHub token, Google password หรือ Firebase service-account private key
- Firebase Web config เป็น client configuration; ความปลอดภัยต้องบังคับด้วย Authentication และ Firestore Rules
- ทดสอบการ Login, การ sync พร้อมกัน, การปฏิเสธบัญชีที่ไม่อยู่ใน allowlist และการเพิกถอนสิทธิ์ก่อนใช้งานจริง
- Firebase Spark มีโควตาและข้อจำกัด โปรดตรวจสอบราคา/โควตาปัจจุบันก่อนใช้งานต่อเนื่อง
