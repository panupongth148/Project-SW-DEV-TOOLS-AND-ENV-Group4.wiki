# User Flow

![UserFlowBuyBook](https://cdn.discordapp.com/attachments/936973271646220378/936992623690924082/unknown.png)

ประกอบด้วยหน้าต่าง ๆ ดังนี้

### 1. Login Page
> ผู้ใช้ทำการเข้าสู่ระบบเพื่อจะรับสิทธิ์ในการเข้าใช้งานส่วนต่าง ๆ ของหน้าเว็บไซต์ได้

### 2. Main Page
> หน้าหลักของเว็บไซต์ซึ่งประกอบไปด้วยโลโก้ แถบของเมนู ส่วนของรายการโปรโมชั่นต่าง ๆ และแสดงส่วนของรายการหนังสือแนะนำ

### 3. Book Info Page
> แสดงรายละเอียดของหนังสือหนึ่งเล่มที่เลือก ได้แก่ รูปภาพ ชื่อ คำอธิบาย ราคา และจำนวนของหนังสือ

### 4. Cart Page
> หน้าตะกร้าใส่หนังสือของผู้ซื้อ เก็บรายการของหนังสือที่ผู้ใช้เพิ่มเข้าตะกร้าเพื่อเตรียมพร้อมที่จะซื้อและจะแสดงอยู่ที่หน้านี้ โดยจะมีการแสดงราคารวมของสินค้าทั้งหมดในตะกร้า และผู้ซื้อสามารถเพิ่มหรือลบหนังสือออกจากตะกร้าได้

### 5. Payment Page
> ในหน้านี้ผู้ชื้อต้องทำการกรอกรายละเอียดต่าง ๆ ได้แก่ ชื่อ-นามสกุล ที่อยู่ เบอร์โทรศัพท์ และตัวเลือกการจัดส่ง เพื่อทำการสั่งซื้อสินค้า คำสั่งซื้อจะสำเร็จเมื่อกรอกรายละเอียดและชำระเงินเรียบร้อย

### 6. Bill Page
> เป็นหน้าที่จะแสดงรายละเอียดสินค้าที่ออเดอร์ที่ลูกค้าชำระเงิน


# UI Flow

![buybuukIU](https://cdn.discordapp.com/attachments/936973271646220378/936973998355525733/unknown.png)

# Acceptance test

![Acceptance test](https://media.discordapp.net/attachments/936973271646220378/943878432255787018/unknown.png?width=720&height=190)

* [ลิงค์สำหรับ Acceptance test ของ feature นำหนังสือลงตะกร้า](https://docs.google.com/spreadsheets/d/1d7AvdnV9hDIRJLwrzE1uoXifmAzCZJBFnNTalwbhJrA/edit?fbclid=IwAR3ktpHRet4iCkeEuB-Omha_dXzbzhBuyWVLu9_aXws5AV_NvT85E-Gbc_A#gid=83336244)


# Technical

### Frontend
![fronbuy](https://cdn.discordapp.com/attachments/936973271646220378/936974450694447144/unknown.png)

### Backend
![backbuy](https://cdn.discordapp.com/attachments/936973271646220378/937361257999245312/unknown.png)
#### API DESIGN
- create New Book
```
put //
Request body:

{
    "bookName":"",
    "bookPrice":"",
    "bookType":"",
    "bookCount":"",
    "bookDescription":"",
    "bookCategory":"",
    "bookImage":"",
}
Response Status 200:

{
  "success": true
}
```

### Database
![DataBuy](https://cdn.discordapp.com/attachments/936973271646220378/937339806202089512/unknown.png)

[Back to Task 2](https://github.com/panupongth148/Project-SW-DEV-TOOLS-AND-ENV-Group4/wiki/Task-2-:-Flow-Book2Hand)