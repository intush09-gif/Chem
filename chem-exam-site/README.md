# ข้อสอบจำลองกลางภาค วิชาเคมี ว30235 (ม.6/1)

เว็บข้อสอบที่ทำออนไลน์ได้ ปรนัย 25 ข้อ + อัตนัย 5 ข้อ ตามผังข้อสอบ

- กดเลือกคำตอบ → กด "ส่งคำตอบและตรวจคะแนน" → ได้คะแนน (เต็ม 20) แยกตามหัวข้อ พร้อมเฉลยทุกข้อ
- มีตัวจับเวลา 90 นาที
- คำตอบบันทึกไว้ในเบราว์เซอร์ ปิดหน้าแล้วกลับมาทำต่อได้
- มีไฟล์ `chem-mock-exam.pdf` สำหรับพิมพ์

## วิธีขึ้นเว็บด้วย GitHub Pages (ทำบนเว็บ github.com ทั้งหมด)

1. เข้า https://github.com/new
   - Repository name: เช่น `chem-exam`
   - เลือก **Public** (GitHub Pages ฟรีต้องเป็น Public)
   - กด **Create repository**
2. ในหน้า repo ที่เพิ่งสร้าง กดลิงก์ **uploading an existing file**
3. ลากไฟล์ `index.html`, `chem-mock-exam.pdf` และ `README.md` ลงไป แล้วกด **Commit changes**
4. ไปที่ **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: **main** และโฟลเดอร์ **/ (root)** แล้วกด **Save**
5. รอประมาณ 1–2 นาที แล้วรีเฟรชหน้า Settings → Pages จะเห็นลิงก์ เช่น
   `https://<ชื่อผู้ใช้>.github.io/chem-exam/`

## แก้โจทย์

เปิด `index.html` บน GitHub แล้วกดไอคอนดินสอ (Edit) โจทย์อยู่ในตัวแปร `Q` (ปรนัย) และ `W` (อัตนัย) ในส่วน `<script>`
`a` คือคำตอบที่ถูก: 0 = ก, 1 = ข, 2 = ค, 3 = ง
