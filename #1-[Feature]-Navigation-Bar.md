# User Flow
ผู้ใช้งาน ใช้งานในรูปแบบของ <ins>Anonymous User</ins> โดยมี Flow ดังนี้
1. Main Page: เมื่อเข้าสู่หน้านี้จะแสดงตัวนำทางของเว็บไซต์ `Navigation Bar`
2. Main Page: ถ้าเข้าไม่สำเร็จจะนำไปสู่หน้า Offline Page ของสำหรับเว็บนี้

![user_flow](https://user-images.githubusercontent.com/56548759/167569025-1abc3d56-21bd-46c1-9f8c-d9d99c7f4de9.png)

# UI Flow
จะประกอบไปด้วย 3 component ใหญ่ๆ
1.`Top Navbar` สีขาวติดกับด้านบนจะเป็นตัวนำทาง
- มี 3 ขีดที่เมื่อกดออกมาจะเป็น Component `Side Navbar`
- Logo KMITL ที่กดเพื่อไปหน้าแรก
- ปุ่มที่จะพาไปที่ หน้าของการลงชื่อเข้าใช้
- ปุ่มเปลี่ยนภาษาระหว่าง อังกฤษ/ไทย
- `และจะติดอยู่ข้างบนหน้้าจอผู้ใช้เสมอ`

2.`Side Navbar` สีดำจางๆที่จะโผล่ออกมาด้านซ้าย
- จะประกอบไปด้วย หกจุดหมาย "ตามภาพ" เมื่อกดแล้วจะไปในหน้าเหล่านั้น
- div จะสีเข้มขึ้นเมื่ออยู่ที่หน้านั้น "ตามภาพ"

3. `floater` จะอยู่ล่างสุดของหน้า
- เป็น text แสดงช่องทางการติดต่อ
- เป็น text แสดงชื่อเว็บไซต์ สถาบัน

![ui_flow](https://user-images.githubusercontent.com/56548759/167569985-62c91043-a045-4951-9cbb-1f7bac8ab45f.png)

# Acceptance Test

| No. | Case | Description | Expect output |
|---|---|---|---|
| 1 |  |  |  |
| 2 | ตัวหนังสือมีความถูกต้อง | ตัวหนังสือต้องสะกดถูกต้องทั้งภาษาไทยและภาษาอังกฤษ | PHD Admission System |
# Technical
## Front-End
## Back-End
## Database