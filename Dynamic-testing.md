# Keyword คือ Dynamic Testing

## นิยาม
> นิยามจาก [CISSP Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary#d) เเละ [ISTQB Glossary](https://glossary.istqb.org/en_US/term/dynamic-testing)

### นิยามตาม [CISSP Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary#d)
- When the system under test is executed and its behavior is observed.


### นิยามตาม [ISTQB Glossary](https://glossary.istqb.org/en_US/term/dynamic-testing)
- A test approach that involves test execution of a test item.

## คำเเปลจาก Gen Ai
> คำเเปลจาก Gemini เเละ ChatGPT

### Gemini
- เเปลความจาก [CISSP Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary#d) เป็น **การทดสอบที่เกิดขึ้นเมื่อมีการรัน (execute) ระบบที่ต้องการทดสอบจริง
และสังเกตพฤติกรรมการทำงานของระบบนั้น**
- เเปลความจาก [ISTQB Glossary](https://glossary.istqb.org/en_US/term/dynamic-testing) เป็น **แนวทางการทดสอบที่เกี่ยวข้องกับการสั่งรัน (Execute) ชิ้นงานหรือซอฟต์แวร์ที่ต้องการทดสอบ**

### ChatGPT
- เเปลความจาก [CISSP Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary#d) เป็น **การรันระบบที่ทดสอบ แล้วสังเกตพฤติกรรมของระบบ**
- เเปลความจาก [ISTQB Glossary](https://glossary.istqb.org/en_US/term/dynamic-testing) เป็น **แนวทางทดสอบที่มีการรันสิ่งที่ต้องการทดสอบ**

## ตัวอย่างในชีวิตประจำวันหรืออาจพบเจอในการทำงาน
> เปิดแอปให้ทำงาน แล้วทดลองใช้งานเพื่อดูว่าแอปตอบสนองอย่างไร (รันระบบเเล้วสังเกตพฤติกรรมของระบบ)

สถานการณ์ |	สิ่งที่ทดลอง | ผลที่ควรได้
| --- | --- | --- |
เข้าสู่ระบบ |	ป้อนรหัสผ่านผิด |	ระบบปฏิเสธการเข้าสู่ระบบ
ซื้อสินค้าออนไลน์ |	ใส่สินค้า 2 ชิ้น ราคาชิ้นละ 100 บาท	| ระบบแสดงยอดสินค้า 200 บาท
กรอกแบบฟอร์ม  |	เว้นช่องที่จำเป็นแล้วกดส่ง |	ระบบแจ้งให้กรอกข้อมูล
ใช้แอปขณะไม่มีอินเทอร์เน็ต |	ตัดการเชื่อมต่อแล้วโหลดข้อมูล |	แอปแจ้งปัญหาโดยไม่ปิดตัวเอง
ตรวจสิทธิ์เข้าถึง |	ใช้บัญชีทดสอบเปิดหน้าผู้ดูแลระบบ |	ระบบปฏิเสธบัญชีที่ไม่มีสิทธิ์