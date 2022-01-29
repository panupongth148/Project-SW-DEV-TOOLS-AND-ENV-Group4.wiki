- [Workflow](https://github.com/panupongth148/Project-SW-DEV-TOOLS-AND-ENV-Group4/wiki/Task-2-:-Flow-Book2Hand)
- [Commit message](https://github.com/panupongth148/Project-SW-DEV-TOOLS-AND-ENV-Group4#readme)
- [Branch Process](https://github.com/panupongth148/Project-SW-DEV-TOOLS-AND-ENV-Group4/wiki/Task-3-:-Work-Process-and-Branch)

# Git Branching Strategy

### Git Branch
> เป็นการทำงานโดยแบ่งย่อยออกเป็นสาขา เพื่อป้องกันการเกิดปัญหาต่าง ๆ จากการทำงานหลายคน


![Branching](https://cdn.discordapp.com/attachments/936973271646220378/936996826899443712/1q_w5pcaH7WT1larRd631jQ.png)

เมื่อทำงานจนกระทั่งโปรเจคใหญ่ขึ้นจะพบกับปัญหา คือ Branch มีเยอะมาก ไม่สามารถแยก Branch แต่ละอันได้อย่างแม่นยำ จึงต้องมีการแยกชนิดของ Branch ออกมาตามหน้าที่ ได้แก่

### Branch Main
> เป็น Branch หลักที่ถูกสร้างขึ้นมาตั้งแต่แรก โดยจะเป็นศูนย์กลางของตัวโปรเจค และเป็น Branch ที่จะใช้ในการ Deploy โปรเจคขึ้น Server

### Branch Integration
> เป็น Branch ที่แตกออกมาจาก Branch Main 

### Branch Develop
> เป็น Branch ที่แตกออกมาจาก Branch Integration โดยเมื่อ Developer ทำการพัฒนา Code เสร็จแล้วจะนำมาเก็บไว้ แล้วทำการทดสอบหา Bug และ Error แก้ไข แล้วจึงทำการส่ง Pull Request เพื่อที่จะรวมเข้าไปที่ Branch Integration และ Branch Main

### Branch Feature
> เป็น Branch ที่แตกออกมาจาก Branch Develop โดยใช้สำหรับการพัฒนา Feature แต่ละส่วน ซึ่งจะไม่มีการนำ Feature อื่นที่ไม่เกี่ยวข้องมาทำในนี้ หลังจากทำ Feature แต่ละตัวเสร็จก็จะทำการรวมกลับไปที่ Branch Develop และลบ Branch Feature ที่เสร็จแล้วทิ้งไป

### Branch Release
> เป็น Branch ที่แตกออกมาจาก Branch Develop โดยจะใช้สำหรับให้ Tester ตรวจสอบงานจาก Branch Develop ก่อนที่จะออกมาเป็น Product และหลังจากตรวจสอบเสร็จสิ้นก็จะทำการรวมกลับไปที่ Branch Develop เป็น Version ล่าสุด และรวมไปที่ Branch Main เป็นงานที่เสร็จแล้วสำหรับส่งมอบให้ลูกค้า

