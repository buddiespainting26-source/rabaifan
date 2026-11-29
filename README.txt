ATELIER MANAGER — GitHub Pages

ในโฟลเดอร์นี้มีไฟล์ 6 ไฟล์ที่ต้องอัปโหลดไปแทนของเดิมใน Root ของ GitHub Repository:
- index.html
- manifest.webmanifest
- sw.js
- icon-192.png
- icon-512.png
- favicon.png

วิธีทำ:
1. สำรองข้อมูลจากแอปก่อน (ตั้งค่า > ส่งออกข้อมูลสำรอง JSON)
2. แตกไฟล์ ZIP นี้ในคอมพิวเตอร์
3. เปิด GitHub Repository เดิม แล้วเลือก Add file > Upload files
4. ลากไฟล์ทั้ง 6 ไฟล์จากโฟลเดอร์ที่แตกแล้วลงไป (ไม่ใช่ลาก ZIP)
5. เลื่อนลง กด Commit changes
6. รอ GitHub Pages เผยแพร่ แล้วเปิดเว็บใหม่

หมายเหตุ: sw.js ใช้ Cache v7 เพื่อให้ iPad เปลี่ยนจาก Cache รุ่นเดิม ไม่ต้องล้างข้อมูลเว็บไซต์หรือ IndexedDB
ข้อมูลแอปยังเก็บแยกตามอุปกรณ์ โปรดอย่ากด Clear Website Data
