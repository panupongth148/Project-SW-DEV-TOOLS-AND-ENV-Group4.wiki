# User Flow
![UserFlowEditCart](https://cdn.discordapp.com/attachments/936973271646220378/936990978038988820/unknown.png)

ประกอบด้วยหน้าต่าง ๆ ดังนี้

### 1. Login Page
> ผู้ใช้ทำการเข้าสู่ระบบเพื่อจะรับสิทธิ์ในการเข้าใช้งานส่วนต่าง ๆ ของหน้าเว็บไซต์ได้

### 2. Main Page
> หน้าหลักของเว็บไซต์ซึ่งประกอบไปด้วยโลโก้ แถบของเมนู ส่วนของรายการโปรโมชั่นต่าง ๆ และแสดงส่วนของรายการหนังสือแนะนำ

### 3. Cart Page
> หน้าตะกร้าใส่หนังสือของผู้ซื้อ เก็บรายการของหนังสือที่ผู้ใช้เพิ่มเข้าตะกร้าเพื่อเตรียมพร้อมที่จะซื้อและจะแสดงอยู่ที่หน้านี้ โดยจะมีการแสดงราคารวมของสินค้าทั้งหมดในตะกร้า และผู้ซื้อสามารถเพิ่มหรือลบหนังสือออกจากตะกร้าได้

# UI Flow
![UIEditCart](https://cdn.discordapp.com/attachments/936973271646220378/936991297242267718/unknown.png)

# Acceptance test
* [ลิงค์สำหรับ Acceptance test ของ feature จัดการตะกร้าสินค้า](https://docs.google.com/spreadsheets/d/1d7AvdnV9hDIRJLwrzE1uoXifmAzCZJBFnNTalwbhJrA/edit?fbclid=IwAR3ktpHRet4iCkeEuB-Omha_dXzbzhBuyWVLu9_aXws5AV_NvT85E-Gbc_A#gid=258051936)

### Frontend
![FrontEditCart](https://cdn.discordapp.com/attachments/936973271646220378/936986072414560326/unknown.png)

### Backend
![BackEditCart](https://cdn.discordapp.com/attachments/936973271646220378/936992153144533092/unknown.png)
#### API DESIGN
- Add To Cart
```
post /cart/addbook/:id
Request body:

{
    "_id":"object(id)",
    "book_name":"book name",
    "book_price":100,
    "book_count":1
}
Response Status 200:

{
  "success": true
}
```

### Database
![DataEditCart](https://cdn.discordapp.com/attachments/930023382894915657/937326843558768660/unknown.png)

[Back to Task 2](https://github.com/panupongth148/Project-SW-DEV-TOOLS-AND-ENV-Group4/wiki/Task-2-:-Flow-Book2Hand)