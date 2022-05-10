# User Flow
ผู้ใช้งาน ใช้งานในรูปแบบของ <ins>Anonymous User</ins> โดยมี Flow ดังนี้
1. Main Page: เมื่อเข้าสู่หน้านี้จะแสดงตัวค้นหาหลักสูตร `Curriculum Search`
2. Main Page: ถ้าโหลด Component `Curriculum Search` ไม่สำเร็จ Reload เพื่อเรียก component อีกครั้ง

![user-flow](https://user-images.githubusercontent.com/56548759/167577776-27f0bb5b-7354-4b67-8879-f0e96dfbcfe4.png)

# UI Flow
![ui-flow](https://user-images.githubusercontent.com/56548759/167578874-bf0fcf4e-4dc6-4f21-af16-2aa04b964737.png)

ประกอบไปด้วย 4 Component หลัก

1.`CSHeader` Text หัวข้อเฉยๆ

![1](https://user-images.githubusercontent.com/56548759/167579352-f12af6d7-f58b-410c-9941-e179cbf2698b.png)

2.`CurriculumClass` เป็นตัว call component ตัวอื่นมาเช่น เอก call โท **แต่ไม่ใช่การเปลี่ยนหน้า PAGE**

![2](https://user-images.githubusercontent.com/56548759/167579368-89e8874d-074c-444d-8fa2-33c91e1d866b.png)

3.`CSearch` สำหรับการค้นหาหลักสูตรที่ต้องการเป็น input รับค่าสำหรับ feature ที่ 3

![3](https://user-images.githubusercontent.com/56548759/167579402-b583a228-af30-469a-b8fb-800aa06f64ac.png)

4.`ReloadButton` จะเป็นแค่พื้นหลังสีขาวและวงกลม Reload ไว้ตรงกลางไว้จุดที่โหลด Backend ไม่ขึ้น

![4](https://user-images.githubusercontent.com/56548759/167579689-ed25e3f8-49e3-4ed3-97eb-091146951296.png)

# Acceptance Test

| No. | Case | Description | Expect output |
|---|---|---|---|
| 1 | ตัวหนังสือมีความถูกต้อง | ตัวหนังสือทั้งภาษาไทยและภาษาอังกฤษนั้นสะกดถูกต้องตามบัญญัติ | ระบบรับสมัคร |
| 2 | `CurriculumClass` ทำงานถูกต้อง | `CurriculumClass` เมื่อกดแล้วต้องทำงานการ call component อื่นมาแทนที่ตามที่ชื่อบอกไว้ |  |
| 3 | `CSearch` จัดระเบียบถูกต้อง | `CSearch` มีการจัดวางที่ตรงตามการออกแบบ | |
| 4 | `CSearch` ทำงานได้ถูกต้อง | `CSearch` มีการรับค่าเมื่อตัวเลือกนั้นได้ทำการถูกเลือก | |
| 5 | `CSearch` มีความเป็นจริง | `CSearch` มีตัวเลือกที่พิสูจน์แล้วว่ามีตัวตนจริงในสถาบันลาดกระบัง | |
| 6 | `ReloadButton` ทำงานได้ถูกต้อง| `ReloadButton` จะเกิดขึ้นเมื่อไม่ได้สถานะ 200 จาก backend และเมื่อกดจะทำการ call component มาได้สำเร็จ |  |



