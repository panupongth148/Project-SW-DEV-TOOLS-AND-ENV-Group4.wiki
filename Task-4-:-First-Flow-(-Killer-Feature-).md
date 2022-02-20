## User Flow
![UserFlowEditBook](https://cdn.discordapp.com/attachments/936973271646220378/936995070081638400/unknown.png)
ประกอบด้วยหน้าต่าง ๆ ดังนี้

## 1. Login Page
> ผู้ใช้ทำการเข้าสู่ระบบเพื่อจะรับสิทธิ์ในการเข้าใช้งานส่วนต่าง ๆ ของหน้าเว็บไซต์ได้

## 2. Main Page
> หน้าหลักของเว็บไซต์ซึ่งประกอบไปด้วยโลโก้ แถบของเมนู ส่วนของรายการโปรโมชั่นต่าง ๆ และแสดงส่วนของรายการหนังสือแนะนำ

## 3. Manage Book Page
> หน้าซึ่งเป็นหน้าที่แสดงรายการหนังสือที่ร้านค้านั้น ๆ ลงขาย โดยเจ้าของร้านจะสามารถจัดการหนังสือได้โดย เพิ่ม และแก้ไข โดยหากทำการกดเพิ่มหนังสือ จะไปที่ Add Book Page และหากทำการกดแก้ไขหนังสือ จะไปที่ Edit Book Page แล้วจึงสามารถลบและแก้ไขได้

## 4. Edit Book Page
> ผู้ขายสามารถทำการแก้ไขข้อมูล รายละเอียด และรูปภาพของหนังสือ หรือถ้าไม่ต้องการลงขายหนังสือเล่มนั้นแล้วก็สามารถทำการลบหนังสือเล่มนั้นออกจากร้านได้

## 5. Add Book Page
> ผู้ขายสามารถทำการเพิ่มหนังสือ โดย กรอกข้อมูลรายละเอียดต่าง ๆ ของหนังสือ ใส่รูปภาพของหนังสือ และหลังจากนั้นทำการกดเพิ่มหนังสือได้

## UI Flow
### Home Page
![home](https://cdn.discordapp.com/attachments/941337231975673876/942438179347238962/unknown.png)
* เมื่อผู้ใช้เข้ามาหน้าหลักนั้นจะมีรูปโชว์ในที่นี้ได้เอาใช้จำลองโปรโมชั่น และจะมีปุ่มสมัคร account กับ login อยู่ด้านขวาบน
* หากมี account อยู่แล้วให้ผู้ใช้กดไปในปุ่ม login

### Login Page
![login](https://cdn.discordapp.com/attachments/941337231975673876/942440132001284227/unknown.png)
* เมื่อมาหน้านี้แล้วใส่ username password จากนั้นกดปุ่ม submit ในที่นี้ให้ใส่ username กับ password เป็นอะไรก็ได้ เพื่อที่จะไปที่หน้าจัดการหนังสือ
### Manage Book Page
![managebook](https://cdn.discordapp.com/attachments/941337231975673876/942434216539480115/unknown.png)
* หน้านี้จะเป็นหน้าจัดการหนังสือซึ่งจะแสดงรูปและชื่อหนังสือนั้น มีปุ่ม แก้ไข และลบตามหนังสือเล่มนั้นๆ และมีปุ่มเพิ่มหนังสืออยู่ด้านล่าง
* เมื่อผู้ใช้ click ไปที่ปุ่มแก้ไขก็จะไปยังหน้าแก้ข้อมูลหนังสือเล่มนั้น 
* เมื่อผู้ใช้นั้น click ที่ปุ่มลบจะแสดงการยืนยันการลบ เมื่อผู้ใช้คลิกตกลงจะทำการลบหนังสือนั้นออกจากร้านค้า
![confirmdelete](https://cdn.discordapp.com/attachments/941337231975673876/942444784121958461/unknown.png)
### Addbook page
![addbook](https://cdn.discordapp.com/attachments/941337231975673876/942445374327631882/unknown.png)

* เมื่อผู้ใช้กดเพิ่มสินค้านั้นก็จะมายังหน้านี้จะเป็น input ข้อมูลหนังสือ ได้แก่ ชื่อหนังสือ รายละเอียดหนังสือ ชนิดหนังสือ หมวดหมู่หนังสือ ราคาหนังสือ และรูปภาพ
* เมื่อใส่ข้อมูลเสร็จสิ้น
### Editbook page
![edit](https://cdn.discordapp.com/attachments/941337231975673876/942463704866381884/unknown.png)
* เมื่อผู้ใช้กดปุ่มแก้ไขของหนังสือนั้นๆ ก็จะนำมาสู่หน้าแก้ไขซึ่งมีข้อมูลของ หนังสือนั้นอยู่
* เมื่อผู้ใช้ทำการแก้ไขแล้วกดยืนยันจะเป็นการบันทึกข้อมูล

## Technical Feature จัดการหนังสือ
* [Feature จัดการหนังสือ](https://github.com/panupongth148/Project-SW-DEV-TOOLS-AND-ENV-Group4/wiki/Feature-%E0%B8%88%E0%B8%B1%E0%B8%94%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%AB%E0%B8%99%E0%B8%B1%E0%B8%87%E0%B8%AA%E0%B8%B7%E0%B8%AD)

## Acceptance task

 * [acceptance test](https://docs.google.com/spreadsheets/d/1d7AvdnV9hDIRJLwrzE1uoXifmAzCZJBFnNTalwbhJrA/edit?fbclid=IwAR3ktpHRet4iCkeEuB-Omha_dXzbzhBuyWVLu9_aXws5AV_NvT85E-Gbc_A#gid=1137086472)

* [Vedio Acceptance test](https://www.youtube.com/watch?v=eMZkzZPQi4M)

## List of Task

* [Trello Menegebook feture task](https://trello.com/invite/b/EIkvwtsg/a9693fd19f79517699bef8397897048f/manage-book-feature)

## Demo clip

* [vedio](https://www.youtube.com/watch?v=kl_6Hr_fWUQ)
## Deployment


 * [Book2Hand](https://book2hand-2b910.web.app/?fbclid=IwAR19qDn_S65kz4pI6SdMEC9c8g_JB_sctdxSRHcpYeWydwdRZLdP4MDy7GA)
* * *
### Firebase Hosting
![firebase logo](https://miro.medium.com/max/1200/1*5n0uJ3CTF8MiKJJhNkNJMA.png)\
Firebase Hosting เป็นบริการ Web Hosting ที่ให้พื้นที่ฟรี 10GB และ data transfer 10GB ต่อเดือน รองรับการพัฒนาเว็บไซต์ทั้งแบบ Static และ Dynamic ซึ่งมีจุดเด่นที่ความรวดเร็ว ปลอดภัย และเชื่อถือได้
**ข้อดี ของ firebase hosting **
 * ผู้ใช้สามารถเข้าถึง Content ได้รวดเร็ว
* Firebase Hosting ให้ SSL มาพร้อมใช้งาน ไม่ต้องตั้งค่าอะไรทั้งนั้น และฟรี
* จะทำเว็บที่เป็น Static หรือ Dynamic  ก็ได้
*  เชื่อมต่อบริการอื่นๆใน Firebase ได้
* customer domain

## Coding With Team

* [Commit message](https://github.com/panupongth148/Project-SW-DEV-TOOLS-AND-ENV-Group4#%E0%B8%82%E0%B9%89%E0%B8%AD%E0%B8%81%E0%B8%B3%E0%B8%AB%E0%B8%99%E0%B8%94-commit-message)
* [Branch Strategy](https://github.com/panupongth148/Project-SW-DEV-TOOLS-AND-ENV-Group4/wiki/Task-3-:-Work-Process-and-Branch#feature-branch-strategy)
* [Workflow](https://github.com/panupongth148/Project-SW-DEV-TOOLS-AND-ENV-Group4/wiki/Task-3-:-Work-Process-and-Branch#workflow)