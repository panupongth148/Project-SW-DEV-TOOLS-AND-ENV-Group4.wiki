- [Unit test](https://github.com/panupongth148/Project-SW-DEV-TOOLS-AND-ENV-Group4/wiki/Testing-for-our-project#unit-test) (not complete)
- [Component test](https://github.com/panupongth148/Project-SW-DEV-TOOLS-AND-ENV-Group4/wiki/Testing-for-our-project#component-test) (not complete)
- [End-to-end test](https://github.com/panupongth148/Project-SW-DEV-TOOLS-AND-ENV-Group4/wiki/Testing-for-our-project#end-to-end-test)

## Unit test
### Frontend
```
git clone https://github.com/panupongth148/Project-SW-DEV-TOOLS-AND-ENV-Group4.git
cd Project-SW-DEV-TOOLS-AND-ENV-Group4
cd frontend
npm run serve
.
```

### Backend
```
git clone https://github.com/panupongth148/Project-SW-DEV-TOOLS-AND-ENV-Group4.git
cd Project-SW-DEV-TOOLS-AND-ENV-Group4
cd backend
.
```

***

## Component test
### Frontend
```
git clone https://github.com/panupongth148/Project-SW-DEV-TOOLS-AND-ENV-Group4.git
cd Project-SW-DEV-TOOLS-AND-ENV-Group4
cd backend
.
```

### Backend
```
git clone https://github.com/panupongth148/Project-SW-DEV-TOOLS-AND-ENV-Group4.git
cd Project-SW-DEV-TOOLS-AND-ENV-Group4
cd frontend
npm run serve
.
```

***

## End-to-end test
1. เปิด Terminal ขึ้นมาและทำการเริ่มการทำงานของ Frontend โดยใช้คำสั่ง
```
git clone https://github.com/panupongth148/Project-SW-DEV-TOOLS-AND-ENV-Group4.git
cd Project-SW-DEV-TOOLS-AND-ENV-Group4
cd frontend
npm run serve
```
2. เปิด Terminal ใหม่ขึ้นมาแล้วเริ่มต้นการทดสอบ End-to-end โดยใช้คำสั่ง
```
cd Project-SW-DEV-TOOLS-AND-ENV-Group4
cd frontend
npm run cypress:open
```
3. เมื่อหน้า cypress เปิดขึ้นมาจะสังเกตเห็นไฟล์ `e2e.spec.js`
4. กดไฟล์ `e2e.spec.js` แล้วจะเปิดหน้าต่างเบราเซอร์ขึ้นมาและเริ่มการทดสอบ
5. รอจนการทดสอบเสร็จสิ้น และบันทึกผลการทดสอบ